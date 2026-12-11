# Comportamento de usuários e teste A/A/B — app de alimentos

**Objetivo:** estudar o funil de vendas de um aplicativo de uma startup de alimentos e avaliar, com um teste A/A/B, se a troca das fontes do app muda o comportamento dos usuários.

**O que foi feito:**
- Preparação dos logs (duplicados, conversão de datas) e definição do período com dados completos.
- Funil de eventos: tela principal → ofertas → carrinho → pagamento.
- Teste A/A/B com dois grupos de controle e um grupo com as fontes novas, com correção de Bonferroni.

**Principais resultados:**
- A maior perda está entre a tela principal e as ofertas (só ~62% avançam); ~48% dos usuários chegam ao pagamento.
- Os grupos de controle não diferem entre si, e o grupo com as fontes novas não difere dos controles em nenhuma etapa: a troca de fontes não afetou o comportamento.

**Ferramentas:** pandas, SciPy (teste z de proporções), Plotly/Matplotlib.
