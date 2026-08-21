# Observações — Experimento 1.4 Microkernel

## Condição Alterada

**Arquivo:** `plugins/impostos_sp.py` — Classe `ImpostoSPPlugin`

**Antes:**
```python
class ImpostoSPPlugin:
    """ICMS paulista com alíquotas diferenciadas por categoria de produto."""
    
    ALIQUOTAS = {
        "eletronico": 0.12,
        "servico":    0.05,
        "alimentacao": 0.07,
    }
    ALIQUOTA_PADRAO = 0.18
```

**Depois:**
```python
class ImpostoSPPlugin:
    """ICMS paulista com alíquotas diferenciadas por categoria de produto.
    [MODIFICADO] Alíquotas reduzidas para 0% (simulando isenção fiscal)."""
    
    ALIQUOTAS = {
        "eletronico": 0.0,   # [ISENÇÃO] Era 0.12
        "servico":    0.0,   # [ISENÇÃO] Era 0.05
        "alimentacao": 0.0,  # [ISENÇÃO] Era 0.07
    }
    ALIQUOTA_PADRAO = 0.0  # [ISENÇÃO] Era 0.18
```

## O que Mudou na Saída

### Fatura #1001 (SP — TechCorp Ltda)
| Campo | Antes | Depois | Mudança |
|-------|-------|--------|---------|
| **ICMS-SP** | R$1.300,00 | R$0,00 | **−100%** |
| **Email notificação** | R$13.400,00 | R$12.100,00 | −R$1.300,00 |
| **TOTAL** | R$13.400,00 | R$12.100,00 | −9,7% |

**Detalhamento:**
- Valor bruto: R$12.000,00 (2× R$5k eletrônico + 10× R$200 serviço)
- ICMS-SP antes: (R$10k × 12%) + (R$2k × 5%) = R$1.200 + R$100 = R$1.300
- ICMS-SP depois: 0% em tudo = R$0,00
- ISS-SP: R$100,00 (mantido — não foi alterado)
- Frete: R$0,00 (R$12k ≥ R$5k)
- **Nova faturação: R$12.100,00**

### Fatura #1003 (SP — InfraCo SA, valor alto)
| Campo | Antes | Depois | Mudança |
|-------|-------|--------|---------|
| **ICMS-SP** | R$9.000,00 | R$0,00 | **−100%** |
| **Email notificação** | R$84.000,00 | R$75.000,00 | −R$9.000,00 |
| **TOTAL** | R$84.000,00 | R$75.000,00 | −10,7% |

**Detalhamento:**
- Valor bruto: R$75.000,00 (3× R$25k eletrônico)
- ICMS-SP antes: R$75k × 12% = R$9.000,00
- ICMS-SP depois: 0% = R$0,00
- Frete: R$0,00 (R$75k ≥ R$5k)
- **Nova faturação: R$75.000,00**

### Fatura #1002 (RJ — Distribuidora Rio) — SEM ALTERAÇÃO
- ICMS-RJ: R$1.680,00 (mantido — é plugin diferente)
- Total: R$10.080,00 (inalterado)

**Conclusão:** O impacto é isolado apenas a SP, validando que plugins são independentes.

## Responsabilidade Arquitetural Afetada

**Padrão:** Microkernel
**Responsabilidades observadas:**

### 1. Núcleo — Orquestração (PERMANECEU ESTÁVEL)
- `CoreFaturamento.emitir()` continua idêntico
- `PluginRegistry` continua funcionando sem mudanças
- **ORDEM_CATEGORIAS = ["impostos", "frete", "notificacao"]** não precisou ser alterada
- **Conclusão:** O núcleo é de fato **imune a mudanças de plugin**

### 2. Plugin — Implementação (MUDOU APENAS A LÓGICA INTERNA)
- Apenas `ImpostoSPPlugin.ALIQUOTAS` foi alterado
- Contrato `PluginFaturamento` não mudou
- Assinatura `processar(fatura, resultado)` permaneceu igual
- **Conclusão:** Plugins podem evoluir sem quebrar o contrato

### 3. Apresentação — Formatação (AFETADA, MAS CORRETAMENTE)
- Email agora mostra totais reduzidos (R$13.400 → R$12.100)
- NotificacaoEmailPlugin usa `resultado.valor_total` calculado pelo núcleo
- **Conclusão:** A camada de apresentação não conhece impostos; apenas consome o resultado

## Lição Arquitetural

Este experimento demonstra que **o Microkernel é um padrão de extensibilidade**:

✅ **O que funciona bem:**
- Alterar a lógica de um plugin (ICMS-SP 0%) NÃO afeta o núcleo
- Outros plugins (ISS-SP, ICMS-RJ) continuam funcionando
- Novos cálculos de frete e notificação funcionam corretamente
- A mudança é **localizável e reversível**

❌ **O que seria difícil:**
- Se a regra de cálculo fosse hardcoded no núcleo (`CoreFaturamento.calcular_icms_sp`)
- Seria necessário modificar o núcleo, testá-lo integralmente, e redeploy

## Conclusão

**Plugin responsável:** `ImpostoSPPlugin`
**Núcleo responsável:** Orquestração neutra (não sabe que impostos mudaram)
**Impacto:** Apenas faturas de SP tiveram ICMS zerado; RJ, MG e notificação seguem normalmente

O Microkernel provou sua promessa: **extensibilidade sem modificação do núcleo**.

