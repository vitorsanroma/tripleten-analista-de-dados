# Projeto Final (Sprint 14)

O Sprint 14 reúne quatro trabalhos, todos aprovados.

**1. CallMeMaybe — identificação de operadores ineficientes (projeto principal)**
- `decomposicao_callmemaybe.ipynb`: decomposição das tarefas e plano de análise.
- `projeto_final_callmemaybe.ipynb`: análise completa (limpeza, métricas por operador, classificação e quatro testes de hipóteses).
- `relatorio_callmemaybe.pdf`: relatório final no formato CAR (Contexto, Ações, Resultados).
- Dashboard no Tableau Public: https://public.tableau.com/app/profile/vitor.sanrom./viz/CallMeMaybe-Operadoresineficientes_17969425206060/CallMeMaybe-Operadoresineficientes
- Resultados: 52,6% das chamadas recebidas foram perdidas, 99,5% delas sem operador atribuído; 153 de 749 operadores avaliados (20,4%) são ineficientes; o plano B concentra mais ineficientes (26,2% contra 14,6% no A).

**2. Teste A/B `recommender_system_test` (`projeto_ab_test.ipynb`)**
- O teste não seguiu a especificação (amostra menor, grupos desbalanceados, interferência de outro teste e de campanha de Natal).
- O grupo B não alcançou o aumento esperado de 10% em nenhuma etapa do funil. Recomendação: não implementar e repetir o teste.

**3. Análise SQL de um serviço de leitura (`projeto_sql.ipynb`)**
- Consultas sobre livros, autores, editoras, notas e resenhas. A senha do banco de dados da plataforma foi removida do notebook.

**Observação:** os notebooks do teste A/B e da análise SQL foram executados na plataforma da TripleTen, que tem os dados e o banco de dados; aqui eles aparecem sem as saídas.

**Ferramentas:** pandas, SciPy, Matplotlib, SQL (PostgreSQL), Tableau Public.
