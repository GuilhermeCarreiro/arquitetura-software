# Observações — Experimento 1.2 Estilo em Camadas

## Condição Alterada
**Arquivo:** `dominio.py` — Método `Horario.conflita_com()`

**Antes:**
```python
def conflita_com(self, outro: Horario) -> bool:
    """Retorna True se os dois horários se sobrepõem."""
    return self.inicio < outro.fim and self.fim > outro.inicio
```

**Depois:**
```python
def conflita_com(self, outro: Horario) -> bool:
    """[MODIFICADO]: Validação DESATIVADA - permite sobreposição."""
    return False  # Sempre False = nunca há conflito
```

## O que Mudou na Saída

### Teste 2 — Tentativa de Agendamento com Conflito
- **Antes:** `HTTP 409 CONFLICT → {'erro': 'Dr(a). Dra. Ana Silva já tem consulta das 09:00 às 09:30.'}`
- **Depois:** `HTTP 201 CREATED → {'id': 4, 'medico': 'Dra. Ana Silva', 'paciente': 'Lúcia Ferreira', 'horario': '09:15–09:45', 'status': 'agendada'}`

A consulta que DEVERIA ter sido rejeitada (horário 09:15–09:45 sobrepõe 09:00–09:30) agora é **aceita com HTTP 201**.

### Teste 3 — Agenda Diária
- **Antes:** 2 consultas agendadas para Dra. Ana no dia
- **Depois:** 3 consultas agendadas (incluindo a que se sobrepõe)

### Teste 7 — Agenda após Alterações
- **Antes:** Lista vazia (ID 2 foi cancelado, ID 1 foi realizado)
- **Depois:** Lista contém ID 4 (a consulta com sobreposição, que não foi realizada/cancelada)

## Responsabilidade Arquitetural Afetada

**Camada afetada:** **Domínio** (regra de negócio)

A regra de **invariante de negócio** foi violada:
- O value object `Horario` é responsável por expressar a **regra de não-conflito** através do método `conflita_com()`
- A camada de negócios (`AgendamentoServico`) **confia** neste contrato para validar antes de salvar
- Ao desativar a validação, a **responsabilidade de garantir consistência dos dados** foi quebrada

**Impacto:**
- A apresentação (controller) continua formatando respostas corretamente (HTTP 201)
- O repositório continua armazenando sem verificação
- Mas a **integridade do domínio** foi comprometida — consultórios agora terão médicos com horários sobrepostos

**Conclusão:** Este experimento demonstra que o **contrato do domínio é crítico**. A camada de negócios é tão eficaz quanto as regras que o domínio garante. Remover a validação do domínio transfere a responsabilidade para camadas superiores, violando o princípio de que **regras de negócio devem estar no domínio, não na apresentação**.

