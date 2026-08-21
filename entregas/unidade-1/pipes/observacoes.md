# Observações — Experimento 1.3 Pipes and Filters

## Condição Alterada

**Arquivo 1:** `main.py` — Ordem do pipeline

**Antes:**
```python
pipeline = (
    Pipeline()
    .adicionar(LeitorDeCurriculos(CURRICULOS_BRUTOS))
    .adicionar(ValidadorDeCurriculo())
    .adicionar(NormalizadorDeCampos())
    .adicionar(FiltroPorExperienciaMinima(vaga))
    .adicionar(FiltroPorPretensaoSalarial(vaga))  # ← Salarial antes
    .adicionar(CalculadorDeScore(vaga))           # ← Score depois
    .adicionar(RelatorioDeTriagem())
)
```

**Depois:**
```python
pipeline = (
    Pipeline()
    .adicionar(LeitorDeCurriculos(CURRICULOS_BRUTOS))
    .adicionar(ValidadorDeCurriculo())
    .adicionar(NormalizadorDeCampos())
    .adicionar(FiltroPorExperienciaMinima(vaga))
    .adicionar(CalculadorDeScore(vaga))            # ← Score ANTES
    .adicionar(FiltroPorPretensaoSalarial(vaga))  # ← Salarial DEPOIS
    .adicionar(RelatorioDeTriagem())
)
```

**Arquivo 2:** `filtros/testers.py` — Adaptação de FiltroPorPretensaoSalarial

O filtro foi modificado para aceitar tanto `Curriculo` quanto `ResultadoTriagem`, detectando o tipo do objeto para extrair `curriculo.pretensao_salarial`.

## O que Mudou na Saída

### Linha 12 — Representação do Pipeline
- **Antes:** `FiltroPorPretensaoSalarial → CalculadorDeScore`
- **Depois:** `CalculadorDeScore → FiltroPorPretensaoSalarial`

### Ordem de Habilidades no Ranking (linhas 24, 30)
- **Antes:** `[python, docker, postgresql, rest]`
- **Depois:** `[docker, python, postgresql, rest]`

Esta diferença ocorre porque:
1. O `CalculadorDeScore` usa `set(c.habilidades) & self._requeridas`
2. A intersecção de sets não garante ordem determinística em Python < 3.7
3. Movendo CalculadorDeScore para antes, a ordem de processamento muda

### Impacto Operacional
- **Antes:** Candidatos rejeitados por salário NÃO têm score calculado (economia de CPU)
- **Depois:** Candidatos rejeitados por salário TÊM score calculado antes da rejeição (processamento desnecessário)

Exemplo: Clara Mendes (pretensão R$22k > máximo R$18k)
- **Antes:** Rejeitada no filtro de salário SEM calcular score
- **Depois:** Score é calculado (mesmo que não apareça no relatório), depois é rejeitada

## Responsabilidade Arquitetural Afetada

**Padrão:** Pipes and Filters
**Responsabilidade violada:** **Otimização de fluxo**

### O Problema
Em arquitetura de Pipes and Filters, a **ordem importa** não apenas para lógica, mas para **eficiência**:
- Filtros que **descartam** (Testers) devem vir **antes** de filtros que **transformam** (Transformers)
- Assim, não se gasta CPU transformando dados que serão descartados

### O que foi violado
Mover `CalculadorDeScore` (Transformer) **antes de** `FiltroPorPretensaoSalarial` (Tester) força:
1. Cálculo de score para candidatos que serão rejeitados
2. Conversão de tipo (Curriculo → ResultadoTriagem) antes da filtragem
3. Necessidade de adaptar Testers para aceitar tipos múltiplos

### Conclusão
Este experimento demonstra que **Pipes and Filters não é apenas sobre lógica sequencial, mas sobre eficiência de fluxo**. A ordem correta reduz processamento desnecessário e mantém a **responsabilidade clara de cada filtro**: Testers rejeitam primeiro, Transformers (Scorers) processam depois.

**Lição arquitetural:** Em pipelines, respeitar a sequência de tipos de filtros (Producers → Testers → Transformers → Consumers) não é uma opção, é uma **necessidade estrutural** para clareza e desempenho.

