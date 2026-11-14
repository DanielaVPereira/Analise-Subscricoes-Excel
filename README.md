# Análise de Subscrições e Receita Recorrente (SaaS)

Projeto de limpeza de dados, modelação e construção de dashboard executivo desenvolvido em **Microsoft Excel** e **Power Query** a partir de uma base bruta de **15.000 registos** de subscrições.

## Painel Executivo
![Dashboard Executivo](dashboard.png)

## Principais Indicadores (KPIs)
* **MRR (Receita Mensal Recorrente):** 937 572,05 €
* **Ticket Médio (Clientes Ativos):** 76,05 €
* **Churn Rate (Taxa de Cancelamento):** 15,84%

## Etapas Desenvolvidas
1. **Tratamento e Limpeza (Power Query):** Remoção de registos duplicados (redução de 15.000 para 14.650 subscrições válidas), padronização de texto, tratamento de valores nulos na coluna de descontos e conversão de tipos de dados.
2. **Enriquecimento de Dados (Excel):** Cruzamento com tabela auxiliar de preços via `PROCV` para cálculo da receita líquida (`Valor_Final_Mensal`) e segmentação de antiguidade (`Fidelizado` vs. `Recente`) via função lógica `SE`.
3. **Visualização e Análise Dinâmica:** Construção de tabelas dinâmicas, gráficos de desempenho por **País**, **Plano** e **Canal de Aquisição**, e filtros interativos (*Slicers*) para exploração executiva.

## Principais Conclusões de Negócio
* **Portugal** e **Espanha** concentram a maior fatia da receita mensal recorrente.
* O plano **Enterprise** representa quase metade do MRR total, apesar de ter menor volume de subscrições face ao plano *Starter*.
* O canal **Orgânico** lidera a geração de receita recorrente, seguido de perto pelo **Google Ads**.
