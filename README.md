## Diretriz de Comportamento do Notebook
- **Diretriz aplicada na curadoria e consulta:** responder com base nas fontes adicionadas ao caderno, priorizando síntese executiva, comparação entre abordagens, identificação de falhas de qualidade/especificação e clareza comunicacional (evitando achismo ou "efeito HiPPO").
- **Observação de transparência:** este caderno não teve uma instrução de sistema customizada salva via API nesta sessão; a diretriz foi aplicada operacionalmente por meio de prompts de auditoria, síntese e validação de evidências.

## Fontes que Entraram e Critério de Confiança
O caderno reúne **23 fontes** (artigos técnicos, relatórios de consultoria, PDFs, vídeos e estudos de caso). Para defender a entrega com rigor, vale separar o nível de confiança por tipo de fonte:

- **Alta confiança (documentos institucionais, acadêmicos e obras de referência):**
  - *Mars Climate Orbiter Mishap Investigation Board - Phase I Report - NASA Lessons Learned* (`https://llis.nasa.gov/lesson/641`) — relatório oficial de lições aprendidas.
  - *The Knight Capital Algorithmic Trading Failure - PRMIA* (`https://prmia.org/common/Uploaded%20files/eAI/PRMIA%20Case%20study%20-%20Knight%20Trading.pdf`) — estudo de caso estruturado.
  - *The Rapid Adoption of Data-Driven Decision-Making - DSpace@MIT* (`https://dspace.mit.edu/entities/publication/e089d8c3-30cf-4230-86db-69f76ad7e899`) e *Why You Should Move to Data-Driven Decision Making | MIT Sloan* (`https://www.youtube.com/watch?v=4TPnpr5mmD0`).
  - *Storytelling com Dados (Cole Nussbaumer Knaflic)* — referência consolidada em comunicação visual.
  - *Metric/Imperial Conversion Errors - Chemistry LibreTexts* (`https://chem.libretexts.org/Bookshelves/Analytical_Chemistry/Supplemental_Modules_(Analytical_Chemistry)/Quantifying_Nature/Units_of_Measure/Metric_Imperial_Conversion_Errors`).
- **Confiança moderada (consultorias, guias setoriais e sínteses internas):**
  - *Data & Analytics: Decisões Baseadas em Dados - KPMG Portugal* (`https://kpmg.com/pt/pt/servicos/advisory/consulting/technology/data-and-analytics.html?utm_source=google-ads&utm_medium=cpc&utm_campaign=dsadrivetraffic2026&gad_source=1`).
  - *Análise de dados: o que é, vantagens, tipos e como fazer - TOTVS* (`https://www.totvs.com/blog/negocios/analise-de-dados/`).
  - *Guia completo sobre análise de dados | Universidade Europeia* (`https://www.europeia.pt/blog/analise-de-dados/`).
  - *O Valor Estratégico e a Arquitetura da Análise de Dados: Governança, Economia Visual e Salvaguardas Sistêmicas* (documento em Markdown no caderno).
  - *Data Integration Statistics - Peliqan* (`https://peliqan.io/blog/data-integration-stats/`), *Data Readiness Blocks AI - Datasumi* (`https://www.datasumi.com/blog/data-readiness-ai-bottleneck`), *From Projects to Platforms* (`https://www.total-applications.com/from-projects-to-platforms-the-operating-model-that-makes-technology-investments-compound/`), *How a Software Bug Destroyed a $400M Firm in 45 Minutes - Quantt* (`https://www.quantt.co.uk/resources/how-a-software-bug-destroyed-a-400m-firm-in-45-minutes`), *The Messy-Data Money Pit - AI ORA* (`https://aiora.co.uk/insights/messy-data-money-pit/`), *The Economic Fallacy of AI - MindCTO* (`https://mindcto.com/insights/ai-economic-fallacy-zillow`), *The Mars Climate Orbiter Failure - NoonPi* (`https://noonpi.com/mars-climate-orbiter-failure-may-2026/`), *Strength in Numbers - SciSpace* (`https://scispace.com/pdf/strength-in-numbers-how-does-data-driven-decision-making-4fh5ai3yhu.pdf`).
- **Apoio / verificação cruzada (enciclopédias, registros e fóruns — não usar isoladamente como prova única):**
  - *Mars Climate Orbiter - Wikipedia* (`https://en.wikipedia.org/wiki/Mars_Climate_Orbiter`).
  - *Most expensive metric-imperial conversion error | Guinness World Records* (`https://www.guinnessworldrecords.com/world-records/101255-most-expensive-metric-imperial-conversion-error`).
  - *140+ Data Quality Statistics - Gitnux* (`https://gitnux.org/data-quality-statistics/`).
  - *A importância da análise de dados para a tomada de decisões para a educação* (`https://www.youtube.com/watch?v=J3ramzloN20`).
  - *Mars Climate Orbiter didn't fail because of a unit conversion... - Reddit r/spaceshuttle* (`https://www.reddit.com/r/spaceshuttle/comments/1vhz9h5/mars_climate_orbiter_didnt_fail_because_of_a_unit/`).

## Perguntas Feitas, Respostas e Fontes de Origem

### 1. Importância, tipos de análise e boas práticas de execução
- **Resposta resumida:** Dados isolados não geram valor sem tratamento, foco e integração. O caderno diferencia análises descritiva (o que aconteceu), preditiva (o que pode acontecer) e prescritiva (qual ação tomar), além de reforçar planejamento, definição de foco e validação antes de concluir.
- **Fontes:** *TOTVS*, *Universidade Europeia*, *KPMG Portugal*.

### 2. Custo da má qualidade de dados, governança e viés estatístico
- **Resposta resumida:** Falhas de higiene, integração e estratificação geram retrabalho, queda de conversão e perdas financeiras relevantes. O material destaca o efeito HiPPO (decisão por cargo/intuição), a necessidade de governança e o Paradoxo de Simpson (quando tendências se invertem ao agregar subgrupos).
- **Fontes:** *O Valor Estratégico e a Arquitetura da Análise de Dados*, *KPMG Portugal*, *Storytelling com Dados*.

### 3. Falhas de interface e conversão de unidades (caso *Mars Climate Orbiter*)
- **Resposta resumida:** A perda da sonda em 1999 não foi apenas um "esqueceu de converter", mas uma falha de verificação entre software e especificação de interface (saída em unidades imperiais onde o sistema esperava SI, acumulando erro na trajetória).
- **Fontes:** *NASA Lessons Learned*, *Chemistry LibreTexts*, *NoonPi*, *Wikipedia*, *Guinness World Records*, *Reddit (r/spaceshuttle)*.

### 4. Comunicação visual (exploratória vs. explanatória)
- **Resposta resumida:** Apresentar todo o trabalho exploratório sobrecarrega o decisor; a comunicação eficaz remove distrações e destaca apenas o que sustenta a decisão.
- **Fontes:** *Storytelling com Dados (Cole Nussbaumer Knaflic)*, *O Valor Estratégico e a Arquitetura da Análise de Dados*.
