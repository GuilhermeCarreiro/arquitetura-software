# Oficina de Ferramentas — do primeiro contêiner ao rollback em Kubernetes

Exercício do **Módulo 6 (Nuvem)** da disciplina de Arquitetura de Software, seguindo o roteiro
[Oficina de Ferramentas](https://marco-mendes.github.io/arquitetura-software/modulo-6-nuvem/oficina-de-ferramentas/).

A ideia é sair de um contêiner simples no Docker, empacotar uma API própria, subir essa API num cluster
Kubernetes local (kind), provocar uma falha de propósito e voltar para a versão saudável com rollback.

A evidência completa, com as capturas de cada passo, está em
[`evidencias/evidencia-oficina.pdf`](evidencias/evidencia-oficina.pdf).

## Estrutura

```
app.py                      API FastAPI (hospital-api)
requirements.txt            dependências Python
Dockerfile                  imagem da API
infra/kind/cluster.yaml     cluster kind de 1 nó, porta 18080 do host -> NodePort 30080
infra/k8s/namespace.yaml    namespace "hospital"
infra/k8s/configmap.yaml    variável APP_ENV
infra/k8s/deployment.yaml   2 réplicas, rolling update seguro, probes e limites
infra/k8s/service.yaml      Service NodePort 30080
infra/k8s/hpa.yaml          autoscaling de 2 a 5 réplicas por CPU
evidencias/                 PDF com a evidência da execução
```

## A aplicação

`hospital-api` é uma API mínima em FastAPI com três rotas:

| Rota | Retorno |
|---|---|
| `GET /health/live` | `{"status": "live"}` — usada pela liveness probe |
| `GET /health/ready` | `{"status": "ready"}` — usada pela readiness probe |
| `GET /elegibilidades/{numero}` | número consultado, `elegivel: true` e o ambiente (`APP_ENV`) |

A imagem usa `python:3.12-slim` e roda como usuário não-root (uid 10001) na porta 8000.

## Ambiente usado

- Windows 11 + WSL 2
- Docker Desktop 4.91.0 (Engine 29.8.0)
- kind v0.33.0 (nó `kindest/node:v1.37.0`)
- kubectl v1.37.1

kind e kubectl foram instalados com `winget`. O Docker Desktop precisou de reinicialização para ativar
Hyper-V, Plataforma de Máquina Virtual e WSL 2.

## O que foi feito, passo a passo

### 1. Primeiro contêiner, sem Kubernetes

```powershell
docker run hello-world
docker run --name web -d -p 8080:80 nginx:1.27
curl.exe http://localhost:8080
docker rm -f web
```

Confirma que o Docker funciona sozinho: baixa imagens, publica portas e remove contêineres.

### 2. Imagem da aplicação

```powershell
docker build -t hospital-api:1.0.0 .
docker run --name api -d -p 8000:8000 hospital-api:1.0.0
curl.exe http://localhost:8000/health/ready   # {"status":"ready"}
docker rm -f api
```

A API é testada isolada no Docker antes de ir para o cluster.

### 3. Cluster local com kind

```powershell
kind create cluster --name hospital-local --config infra/kind/cluster.yaml
kind load docker-image hospital-api:1.0.0 --name hospital-local
kubectl config current-context                 # kind-hospital-local
kubectl wait --for=condition=Ready node --all --timeout=120s
```

Não há registry: `kind load` copia a imagem local para dentro do nó, e o Deployment usa
`imagePullPolicy: IfNotPresent` para não tentar baixá-la do Docker Hub.

### 4. Validação e aplicação dos manifestos

```powershell
kubectl apply --dry-run=client -f infra/k8s/namespace.yaml
kubectl apply --dry-run=client -f infra/k8s/configmap.yaml -f infra/k8s/deployment.yaml -f infra/k8s/service.yaml -f infra/k8s/hpa.yaml
kubectl apply -f infra/k8s/namespace.yaml
kubectl apply -f infra/k8s/configmap.yaml -f infra/k8s/deployment.yaml -f infra/k8s/service.yaml -f infra/k8s/hpa.yaml
kubectl rollout status deployment/hospital-api -n hospital
kubectl get deployment,pods,service,hpa -n hospital -o wide
curl.exe http://127.0.0.1:18080/health/ready
```

O `--dry-run=client` valida o YAML antes de qualquer mudança real. Depois do apply, os 2 Pods ficam
`Running` e a API responde pelo host em `127.0.0.1:18080` (host 18080 → NodePort 30080 → Pods).

### 5. Reconciliação

```powershell
kubectl delete pod -n hospital <nome-de-um-pod>
kubectl get pods -n hospital
```

O Pod apagado é recriado automaticamente e o Deployment volta a ter 2 réplicas.

### 6. Falha provocada

```powershell
kubectl set image deployment/hospital-api hospital-api=hospital-api:imagem-propositalmente-ausente -n hospital
kubectl rollout status deployment/hospital-api -n hospital --timeout=20s
kubectl describe pod -n hospital <pod-novo>
```

A imagem não existe, então o Pod novo fica em `ErrImagePull` / `ImagePullBackOff` e o rollout estoura o
timeout. Como o Deployment usa `maxUnavailable: 0` e `maxSurge: 1`, os dois Pods antigos continuam
`Running` e o serviço não cai.

### 7. Rollback

```powershell
kubectl rollout undo deployment/hospital-api -n hospital
kubectl rollout status deployment/hospital-api -n hospital
kubectl rollout history deployment/hospital-api -n hospital
curl.exe http://127.0.0.1:18080/health/live   # {"status":"live"}
```

O Deployment volta para a versão saudável e o Pod com defeito é encerrado.

### 8. Limpeza

```powershell
kind delete cluster --name hospital-local
kind get clusters                              # No kind clusters found.
```

## Conclusões

**O que ficou demonstrado**

- A imagem é reproduzível e funciona antes de chegar ao cluster.
- O Kubernetes mantém o estado desejado: Pod apagado é recriado sozinho.
- Uma versão com defeito não derruba o serviço quando o rolling update é configurado com `maxUnavailable: 0`.
- O rollback é rápido e verificável pelo histórico e pelas probes.
- O ambiente local é descartável: um comando cria o cluster, outro remove.

**O que não foi provado**

- Autoscaling: o kind não traz metrics-server, então o HPA mostra `cpu: <unknown>` e não escala.
- Falha de nó: o cluster tem um nó só.
- Registry real, `imagePullSecrets`, carga/desempenho, Ingress, TLS, Secrets e persistência ficaram fora do escopo.

## Como reproduzir

Com Docker Desktop, kind e kubectl instalados, rode os comandos das seções acima, na ordem, a partir da
raiz do repositório.
