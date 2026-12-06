# Zuber — corridas de táxi em Chicago

**Objetivo:** entender as preferências dos passageiros e o impacto do clima nas corridas, para uma nova empresa de compartilhamento de caronas.

**O que foi feito:**
- Coleta dos dados meteorológicos com web scraping (requests + BeautifulSoup).
- Consultas SQL: corridas por empresa, filtros por período e por nome, categorização do clima com CASE, junção de corridas e clima.
- Análise exploratória das principais empresas de táxi e dos bairros de destino.
- Teste de hipótese: a duração das corridas do Loop até o aeroporto O'Hare muda em sábados chuvosos? (sim, ~7 minutos a mais).

**Ferramentas:** SQL (PostgreSQL), pandas, Matplotlib, SciPy, BeautifulSoup.
