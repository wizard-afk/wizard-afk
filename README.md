<p align="center"><img src="assets/banner.svg" width="100%" alt="Sara Gibmaier. Dados, automação e desenvolvimento web."></p>

<p align="center"><a href="https://www.linkedin.com/in/saragibmaier"><img src="assets/linkedin.svg" height="52" alt="LinkedIn"></a></p>

<p align="center"><img src="assets/sobre.svg" width="100%" alt="Formada em Ciência da Computação pela Unoesc Videira. Afinidade com análise de dados, automação e desenvolvimento web."></p>

<h1 align="center">Projetos</h1>

<p align="center">
<a href="https://github.com/wizard-afk/Compiladores_meme"><img src="assets/meme.svg" width="49%" alt="Compiladores_meme: uma linguagem feita de memes brasileiros que é transpilada para Python. Ver projeto."></a>
<a href="https://github.com/wizard-afk/dio-lab-assistente-investimentos-rpa-n8n"><img src="assets/assistente.svg" width="49%" alt="Assistente de investimentos em n8n e Python: cruza perfis e escreve mensagens sob medida. Ver projeto."></a>
</p>

<p align="center"><a href="https://wizard-afk.github.io/the-enchanted-library/"><img src="assets/biblioteca.svg" width="98.6%" alt="The Enchanted Library: jogo de navegador em que você decide qual livro cada morador da vila pode ler. Jogar agora."></a></p>

<p align="center"><a href="https://wizard-afk.github.io/the-enchanted-library/">Jogar The Enchanted Library</a> · <a href="https://github.com/wizard-afk/the-enchanted-library">Ver o código</a></p>

<p align="center"><a href="https://wizard-afk.github.io/orbita/"><img src="assets/orbita.svg" width="98.6%" alt="Órbita: galeria com 20 efeitos de site em tema espacial, feitos em código. Ver os efeitos."></a></p>

<p align="center"><a href="https://wizard-afk.github.io/orbita/">Ver os efeitos da Órbita</a> · <a href="https://github.com/wizard-afk/orbita">Ver o código</a></p>

<h1 align="center">Pesquisa</h1>

<details>
<summary><h2>TCC - Previsão de séries temporais</h2></summary>

<h2 align="center">COMPARAÇÃO DE MODELOS PREDITIVOS PARA MÉTRICAS DE MARKETING DIGITAL: um estudo baseado em séries temporais de ROAS e CPA</h2>

<h3>Qual modelo prevê melhor ROAS e CPA diários: ARIMA, Prophet ou XGBoost?</h3>

<p>Foi isso que a Nicole Tomazoni Pelentir e eu buscamos investigar no nosso TCC, orientadas pela Dra. Luciana Menon.</p>

<p align="center"><img src="assets/tcc.svg" width="75%" alt="Erro médio (MAE) em relação ao baseline. CPA: Prophet 43,0% menor, XGBoost 26,5% menor, ARIMA 4,5% menor. ROAS: XGBoost 38,5% menor, Prophet 33,9% menor, ARIMA sem ganho."></p>

<p>Com o estudo, concluímos que o Prophet teve o menor erro no CPA e o XGBoost, no ROAS. Nos dois casos, a diferença entre esses dois modelos não foi significativa no teste de Nemenyi.</p>

<h3>Como treinamos os modelos (Python, estatística e machine learning)</h3>

<p align="center"><img src="assets/treino.svg" width="75%" alt="Validação walk-forward: o modelo treina com os dados até ontem, prevê o dia seguinte, a janela avança um dia e o treino recomeça."></p>

<p>Tudo foi implementado em <b>Python</b>, com 608 dias de dados reais de uma empresa de cosméticos (mídia paga e vendas offline). Cada modelo fez 92 previsões fora da amostra de treino inicial, de junho a agosto de 2026.</p>

<table>
<tr><th></th><th>ARIMA</th><th>Prophet</th><th>XGBoost</th></tr>
<tr><td><b>Abordagem</b></td><td>Estatística clássica</td><td>Modelo aditivo decomponível</td><td>Machine learning, com árvores de decisão</td></tr>
<tr><td><b>Biblioteca</b></td><td>Statsmodels</td><td>Prophet</td><td>XGBoost</td></tr>
<tr><td><b>Janela de treino</b></td><td>21 dias</td><td>ROAS: 50 dias<br>CPA: 365 dias</td><td>21 dias</td></tr>
<tr><td><b>O que o modelo recebe</b></td><td>Histórico da própria métrica<br>ROAS: (0,1,2)<br>CPA: (0,1,1)</td><td>Até 23 regressores: ciclo comercial, dias da semana, feriados e histórico</td><td>21 defasagens da métrica<br>CPA: também ciclo e calendário</td></tr>
</table>

<p>Configurações completas na <a href="https://github.com/nicoletoazonipelentir/Documenta-o-Tcc">documentação pública do estudo</a>. O código e a base ficam em repositório privado.</p>

<h3>Gráficos: valores reais e previstos</h3>

<p>Clique em um gráfico para ampliar.</p>

<p align="center">
<a href="assets/grafico-cpa.png"><img src="assets/grafico-cpa.png" width="46%" alt="CPA de junho a agosto de 2026: valor real e previsões de cada método, e MAE por mês. O Prophet tem o menor erro em julho e agosto; o XGBoost, em junho."></a>
<a href="assets/grafico-roas.png"><img src="assets/grafico-roas.png" width="46%" alt="ROAS de junho a agosto de 2026: valor real e previsões de cada método, e MAE por mês. O XGBoost tem o menor erro em junho e julho; o Prophet, em agosto."></a>
</p>

<h3>A diferença é estatisticamente significativa?</h3>

<p>Usamos os testes de Friedman e Nemenyi, com 13 blocos de 7 dias e α = 0,05. Houve diferença entre os métodos nas duas métricas (p &lt; 0,001).</p>

<ul>
<li><b>CPA:</b> o Prophet superou o baseline e o ARIMA, sem diferença significativa para o XGBoost.</li>
<li><b>ROAS:</b> XGBoost e Prophet superaram os demais, empatados estatisticamente entre si.</li>
</ul>

<p align="center"><img src="assets/grafico-nemenyi.png" width="60%" alt="Rankings médios do teste de Nemenyi. CPA: Prophet 1,2, XGBoost 2,2, baseline 3,2, ARIMA 3,4. ROAS: XGBoost 1,5, Prophet 1,8, baseline 3,3, ARIMA 3,4."></p>

<p>Quanto menor o ranking, menor o erro. As barras ligam modelos sem diferença significativa.</p>

<hr>

</details>

<details>
<summary><h2>Publicação no SIEPE - Segurança no desenvolvimento</h2></summary>

<h2 align="center">INTEGRAÇÃO DE MODELOS OWASP: uma abordagem complementar para segurança no desenvolvimento de software</h2>

<p align="center">
<img src="assets/siepe-texto.svg" width="49%" alt="O estudo compara três referências de segurança da OWASP e mostra que, sozinha, cada uma deixa lacunas. Juntas, elas formam um ciclo completo: diagnóstico, verificação técnica e evolução da organização. Método: pesquisa qualitativa, com análise documental comparativa. Resultado: cerca de 70% das vulnerabilidades do Top 10 têm cobertura direta por requisitos do ASVS.">
<a href="https://periodicos.unoesc.edu.br/siepe/article/view/37869"><img src="assets/owasp.svg" width="49%" alt="Publicado no SIEPE, Unoesc, 2025. ISSN 2237-6593. Integração de modelos OWASP: Top 10 para conscientizar, ASVS para verificar e SAMM para amadurecer. Ler publicação."></a>
</p>

</details>

<h1 align="center">Tecnologias</h1>

<p align="center"><img src="assets/tecnologias.svg" width="100%" alt="Python, SQL, pandas, NumPy, Google Planilhas, Looker, HTML, CSS, JavaScript, TypeScript, React, PHP, n8n, Git, GitHub, Claude Code, VS Code e Visual Studio"></p>

<h1 align="center">Competências</h1>

<p align="center"><img src="assets/competencias.svg" width="70%" alt="Soft skills: autonomia, capacidade analítica, foco na entrega, visão de negócio e trabalho em equipe. Do código ao negócio: mapeamento de processos, integração de sistemas, gestão de projetos, planejamento estratégico e relatórios de dados."></p>

<p align="center"><img src="assets/faixa.svg" width="100%" alt=""></p>
