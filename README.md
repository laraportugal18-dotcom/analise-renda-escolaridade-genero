Retorno Financeiro da Escolaridade por Gênero no Brasil (Censo IBGE 2022)

Análise quantitativa sobre a relação entre nível de instrução, rendimento nominal médio mensal e disparidade salarial de gênero no mercado de trabalho brasileiro, desenvolvida em Python.

Problema de Pesquisa

O avanço na escolaridade reduz ou amplia a desigualdade salarial entre homens e mulheres no Brasil?

Base de Dados e Metodologia

• Fonte: Censo Demográfico 2022 — Tabela 10281 (SIDRA / IBGE).
• Ferramentas: Python (pandas, matplotlib, seaborn).
• Métricas calculadas: Diferença salarial absoluta (R$), Gap Salarial (%) e Razão de Rendimento (Mulher/Homem) por faixa de escolaridade.

Principais Achados

• Assimetria em todos os níveis: O rendimento médio feminino permanece inferior ao masculino em todas as faixas educacionais analisadas.
• Ampliação no topo: A disparidade começa em 25,4% entre pessoas sem instrução/fundamental incompleto e atinge 37,5% no ensino superior completo (diferença média de R$ 2.755,73/mês).
• Nota metodológica: Os dados refletem médias agregadas do Censo; recortes futuros podem controlar variáveis como jornada semanal, setor econômico, ocupação e raça/cor.

Arquivos do Repositório

• analise_renda_genero.py — Script completo de tratamento, cálculo das métricas e geração da visualização.
• Tabela_10281_PHNB6B.xlsx — Base de dados extraída do SIDRA/IBGE.
• gap_salarial_censo2022_python.png — Visualização final em alta resolução.
