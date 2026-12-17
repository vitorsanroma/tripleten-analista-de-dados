# Projetos — Analista de Dados (TripleTen)

Projetos desenvolvidos durante o curso **Analista de Dados** da TripleTen (jan–dez/2026). Cada pasta traz o notebook Jupyter com o código, os gráficos e as conclusões.

**Projeto em destaque — [CallMeMaybe: operadores ineficientes](sprint-14-projeto-final):** a gestão de um serviço de telefonia virtual queria saber quais operadores eram ineficientes. Na base analisada (cerca de 54 mil registros), 52,6% das chamadas recebidas foram perdidas, 99,5% delas sem operador atribuído; 153 de 749 operadores avaliados (20,4%) foram classificados como ineficientes. Entregas: notebook, [relatório (PDF)](sprint-14-projeto-final/relatorio_callmemaybe.pdf) e [dashboard no Tableau Public](https://public.tableau.com/app/profile/vitor.sanrom./viz/CallMeMaybe-Operadoresineficientes_17969425206060/CallMeMaybe-Operadoresineficientes).

| Sprint | Projeto | Principais temas |
|---|---|---|
| 3 | [Instacart — comportamento de compra](sprint-03-instacart) | Pré-processamento (duplicados, ausentes, tipos), análise exploratória, gráficos com pandas/Matplotlib |
| 4 | [Megaline — qual é o melhor plano?](sprint-04-megaline) | Agregação de dados, cálculo de receita, estatística descritiva, teste t |
| 5 | [Painel de anúncios de carros (app web)](sprint-05-vehicles-app) | Streamlit, Plotly, Git/GitHub, deploy no Render — [app online](https://vehicles-app-bbts.onrender.com) |
| 6 | [Vendas de videogames](sprint-06-vendas-videogames) | Análise exploratória, perfis regionais, testes de hipótese |
| 7 | [Zuber — corridas de táxi em Chicago](sprint-07-zuber-sql) | Web scraping, SQL, teste de hipótese |
| 8 | [Y.Afisha — métricas de marketing](sprint-08-yafisha-marketing) | DAU/WAU/MAU, coortes, retenção, LTV, CAC, ROMI |
| 9 | [Priorização de hipóteses e teste A/B](sprint-09-teste-ab) | ICE, RICE, métricas acumuladas, Mann-Whitney |
| 10 | [Restaurantes em Los Angeles](sprint-10-restaurantes-la) | Pesquisa de mercado, seaborn, storytelling com dados |
| 11 | [App de alimentos — funil e teste A/A/B](sprint-11-funil-teste-aab) | Funil de eventos, teste A/A/B, correção de Bonferroni |
| 12 | [Dashboard de tendências do YouTube](sprint-12-dashboard-youtube) | Automação, Tableau Public — [dashboard](https://public.tableau.com/app/profile/vitor.sanrom./viz/YouTubeTrendingDashboard_17966595425190/TendnciasYouTube) |
| 13 | [Model Fitness — previsão de rotatividade](sprint-13-churn-model-fitness) | Regressão logística, floresta aleatória, K-means |
| 14 | [Projeto final — CallMeMaybe, teste A/B e SQL](sprint-14-projeto-final) | Operadores ineficientes, testes de hipóteses, relatório CAR, Tableau Public — [dashboard](https://public.tableau.com/app/profile/vitor.sanrom./viz/CallMeMaybe-Operadoresineficientes_17969425206060/CallMeMaybe-Operadoresineficientes) |

**Ferramentas:** Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib, seaborn, Plotly, Streamlit, SQL (PostgreSQL), BeautifulSoup, Tableau Public, Git.

> Os conjuntos de dados pertencem à plataforma TripleTen e não estão incluídos neste repositório.

## Como executar os notebooks

1. **Ambiente.** Os notebooks das sprints 11, 13 e 14 (CallMeMaybe) foram executados com Python 3.13 e as versões listadas em [`requirements.txt`](requirements.txt). Crie um ambiente virtual e instale as dependências:
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # no Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Dados.** Os conjuntos de dados são da plataforma TripleTen e não estão no repositório. Os notebooks procuram os arquivos em `/datasets/` (caminho da plataforma) e, se não encontrarem, na mesma pasta do notebook. Arquivos esperados:
   - Sprint 11: `logs_exp_us.csv`
   - Sprint 13: `gym_churn_us.csv`
   - Sprint 14 (CallMeMaybe): `telecom_dataset_us.csv` e `telecom_clients_us.csv` em `/datasets/`; para rodar fora da plataforma, salve-os na pasta do notebook como `telecom_dataset_new.csv` e `telecom_clients.csv`
   - Sprint 14 (teste A/B): `final_ab_events_upd_us.csv`, `final_ab_new_users_upd_us.csv`, `final_ab_participants_upd_us.csv` e `ab_project_marketing_events_us.csv`
3. **Ordem de execução.** Abra o notebook no Jupyter (`jupyter notebook`) e use *Kernel → Restart & Run All*. No projeto final, leia primeiro `decomposicao_callmemaybe.ipynb` (plano de análise) e depois `projeto_final_callmemaybe.ipynb`.
4. **Exceções.** O teste A/B e a análise SQL do Sprint 14 foram executados na plataforma da TripleTen, que fornece os dados e o banco de dados PostgreSQL; a senha do banco foi removida do notebook de SQL. O Sprint 12 é entregue como dashboard e apresentação em PDF.
