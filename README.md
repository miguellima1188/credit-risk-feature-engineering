## Evolução Semana 2: Refinamento e Engenharia de Features

**Problema Identificado na V1:** Baixo Recall (0.34). O modelo ignorava o risco real porque as variáveis estavam em escalas diferentes e a relação Dívida/Renda não estava explícita.

**Melhorias Implementadas:**
1.  **Feature Engineering:** Criação da variável `razao_divida_renda` (`valor_emprestimo` / `renda`).
    * *Resultado:* Tornou-se a feature de maior peso no modelo (Feature Importance #1).
2.  **Padronização (Scaling):** Aplicação de `StandardScaler`.
3.  **Ajuste de Threshold:** Redução do ponto de corte de 0.5 para **0.1**.

**Resultados Finais (Semana 2):**
| Métrica | V1 (Baseline) | V2 (Final) | Impacto de Negócio |
| :--- | :---: | :---: | :--- |
| **Recall (Inadimplentes)** | 34% | **>80%** | Detectamos a grande maioria dos riscos. Perda financeira drásticamente reduzida. |
| **Precision** | 48% | **34%** | Aumentamos falsos positivos. Estamos negando crédito para ~66% de bons pagadores dentro do grupo de risco. |

**Próximos Passos (Semana 3):**
Investigar novas hipóteses para melhorar a **Precision** sem sacrificar o Recall. Precisamos diferenciar o "falso risco" do "risco real" usando análise multivariada.