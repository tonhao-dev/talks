---
theme: "white"
transition: "slide"
title: "Quem se elege vereador em Rio Branco?"
enableMenu: true
enableSearch: false
enableChalkboard: true
slideNumber: true
---

<style>
.reveal .faixa { font-size: .42em; color: #888; letter-spacing: .04em; margin: 0 0 .9em; }
.reveal .faixa .ativo { color: #111; font-weight: 700; border-bottom: .18em solid #1f4e9c; }
.reveal .nota { font-size: .55em; color: #555; }
.reveal .autor { font-size: .6em; line-height: 1.5; margin-top: 1.4em; }
.reveal .caixas { display: flex; justify-content: center; gap: .4em; margin-top: .6em; }
.reveal .caixa { flex: 1; border: .08em solid #111; border-radius: .2em; padding: .7em .2em; }
.reveal .caixa b { display: block; font-size: 1.15em; }
.reveal .caixa span { display: block; font-size: .55em; margin-top: .3em; }
.reveal .fluxo { font-size: .7em; margin: .5em 0 0; }
.reveal img.print { max-height: 380px; max-width: 88%; width: auto; height: auto; margin: .2em auto; box-shadow: 0 0 0 1px #ccc; }
.reveal .grande { font-size: 1.6em; font-weight: 700; margin: .2em 0 .3em; }
.reveal .tabela { font-size: .5em; margin: .4em auto; border-collapse: collapse; }
.reveal .tabela th, .reveal .tabela td { border-bottom: 1px solid #ccc; padding: .25em .6em; }
.reveal .tabela th { border-bottom: 2px solid #111; }
.reveal .tabela td.foco { font-weight: 700; color: #1f4e9c; }
.reveal .tabela.amostra { font-size: .3em; }
.reveal .tabela.amostra th { font-family: monospace; }
.reveal .integra { display: flex; flex-direction: column; align-items: center; gap: .15em; font-size: .55em; }
.reveal .integra .linha { display: flex; align-items: center; gap: .5em; }
.reveal .tab { border: .08em solid #111; border-radius: .2em; padding: .35em .5em; min-width: 9em; }
.reveal .tab small { display: block; font-size: .7em; color: #555; }
.reveal .tab b { display: block; font-size: 1.1em; }
.reveal .chave { font-family: monospace; font-size: .85em; border-bottom: .2em solid #1f4e9c; padding: 0 .2em; }
.reveal .passo { font-size: .85em; color: #555; }
.reveal .achados { display: flex; justify-content: center; gap: 1.2em; margin-top: .4em; }
.reveal .achado { flex: 1; }
.reveal .achado b { display: block; font-size: 1.8em; }
.reveal .achado span { display: block; font-size: .65em; }
.reveal .achado small { display: block; font-size: .45em; color: #555; margin-top: .5em; }
.reveal .barras { width: 85%; margin: .5em auto 0; font-size: .5em; }
.reveal .barra { display: flex; align-items: center; gap: .6em; margin: .25em 0; }
.reveal .barra span { width: 7em; text-align: right; }
.reveal .barra i { display: block; height: 1.1em; background: #1f4e9c; }
.reveal .barra.base i { background: #bbb; }
.reveal .barra em { font-style: normal; font-weight: 700; }
.reveal .lista { font-size: .75em; }
.reveal .funil { font-size: .6em; color: #555; margin-bottom: .8em; }
.reveal pre.erro { font-size: .4em; width: 90%; }
.reveal .formulas { display: flex; justify-content: center; gap: 1em; margin-top: .4em; }
.reveal .formula { flex: 1; border: .08em solid #111; border-radius: .2em; padding: .5em .4em; font-size: .55em; }
.reveal .formula > b { display: block; font-size: 1.3em; margin-bottom: .3em; }
.reveal .formula p { margin: .5em 0; }
.reveal .formula small { display: block; color: #555; }
.reveal .frac { display: inline-flex; flex-direction: column; vertical-align: middle; text-align: center; }
.reveal .frac > span:first-child { border-bottom: .06em solid #111; padding: 0 .2em; }
.reveal .frac .destaque { color: #1f4e9c; font-weight: 700; }
.reveal .slide-number { left: 50%; right: auto; bottom: 14px; transform: translateX(-50%); font-family: inherit; font-size: 18px; color: #555; background: none; padding: 0; }
</style>

<script>
document.addEventListener("DOMContentLoaded", function () { Reveal.configure({ slideNumber: "c/t" }); });
</script>

### Quem se elege vereador em Rio Branco?

_Classificação ELEITO / NÃO ELEITO com os dados do TSE de 2024_

<p class="autor">Luís Antônio Lima Santiago<br>PPGCC/UFAC · Mineração de Dados<br>Prof. Dr. Manoel Limeira de Lima Júnior</p>

<aside class="notes tex2jax_ignore">

**[0:00 – 0:30] Capa e promessa**

Professor Manoel, colegas.

Em dez minutos, vocês vão ver por que um modelo com 92,9 % de acerto não sabe nada.

Vou mostrar a base de vereadores de Rio Branco, a exploração dos dados, 19 modelos e o resultado.

A ideia central: com poucos eleitos, a acurácia engana. A métrica certa aqui é a PR-AUC.

*Pontuação verbal:* "Primeiro, a base."

</aside>

---

<p class="faixa"><span class="ativo">Base</span> · Exploração · Modelos · Resultados</p>

### Quatro bases, um recorte

<table class="tabela">
<tr><th>Base</th><th>Linha</th><th>TSE (Acre)</th><th>Rio Branco · vereador</th></tr>
<tr><td>Candidatos</td><td>1 candidato</td><td>2.311 × 50</td><td class="foco">297 × 11</td></tr>
<tr><td>Bens declarados</td><td>1 bem</td><td>2.884 × 19</td><td class="foco">421 bens → 136 candidatos</td></tr>
<tr><td>Vagas</td><td>1 cargo por município</td><td>66 × 15</td><td class="foco">1 × 2 (21 vagas)</td></tr>
<tr><td>Boletins de urna</td><td>1 votável por seção</td><td>156.259 × 45</td><td class="foco">295 × 2</td></tr>
</table>

<p class="nota">linhas × colunas · as colunas da direita são as que ficam depois do pré-processamento</p>

<aside class="notes tex2jax_ignore">

**[0:30 – 1:30] Quatro bases, um recorte**

Os dados vêm do Portal de Dados Abertos do TSE. Na última aula, a base cobria o Acre inteiro.

Agora o recorte é um só: vereador em Rio Branco. Assim, todos disputam as mesmas 21 vagas.

Cada base fica com poucas colunas:

- Candidatos: 297 linhas e 11 colunas. São 7 atributos e 4 identificadores: nome, número, sequencial e município.
- Bens: os 421 bens dos vereadores somam valores de 136 candidatos. A saída é a faixa de bens e o sequencial.
- Vagas: uma linha, com 21 vagas.
- Boletins: 295 linhas, com o número do votável e a soma dos votos.

*Pontuação verbal:* "Agora, como as quatro bases viram uma tabela."

</aside>

---

<p class="faixa"><span class="ativo">Base</span> · Exploração · Modelos · Resultados</p>

### Integração

<div class="integra">
<div class="tab"><small>DATA</small>Candidatos<b>297</b></div>
<div class="linha"><span>↑</span><span class="chave">SIGLA_UNIDADE_ELEITORAL</span><div class="tab"><small>EXTRA DATA</small>Vagas<b>1</b></div><span class="passo">→ VAGAS_POR_CANDIDATO = 21 / 297</span></div>
<div class="linha"><span>↑</span><span class="chave">SQ_CANDIDATO</span><div class="tab"><small>EXTRA DATA</small>Bens<b>136</b></div><span class="passo">→ Impute: ausente = Sem bens</span></div>
<div class="linha"><span>↑</span><span class="chave">NUMERO_CANDIDATO = NUMERO_VOTAVEL</span><div class="tab"><small>EXTRA DATA</small>Boletins<b>289</b></div><span class="passo">→ Impute: ausente = 0 votos</span></div>
<div class="tab"><small>BASE FINAL</small><b>297 × 9</b><small>7 atributos · Y_ALVO · nome</small></div>
</div>

<aside class="notes tex2jax_ignore">

**[1:30 – 2:40] Integração**

A tabela principal é Candidatos. Ela recebe as outras três por Merge Data, em modo left join.

- ① Vagas entra pelo município. Um Group by conta 297 candidatos. A Formula cria `VAGAS_POR_CANDIDATO`: 21 dividido por 297.
- ② Bens entra pelo sequencial do candidato. 155 candidatos não aparecem na planilha de bens. O Impute coloca esses candidatos na faixa "Sem bens".
- ③ Boletins entra pelo número de urna. 2 candidatos não têm voto. O Impute coloca 0.

A base final tem 297 linhas: 7 atributos, o alvo `Y_ALVO` e o nome como meta.

Os 7 atributos: partido, gênero, cor ou raça, estado civil, escolaridade numérica, faixa de bens e vagas por candidato.

*Ponto fraco:* com um só município, `VAGAS_POR_CANDIDATO` é igual para todos. Essa coluna não ajuda nenhum modelo.

*Pontuação verbal:* "Assim fica a base final."

</aside>

---

<p class="faixa"><span class="ativo">Base</span> · Exploração · Modelos · Resultados</p>

### A base final: 297 × 9

<table class="tabela amostra">
<tr><th>SIGLA_PARTIDO</th><th>DS_COR_RACA</th><th>DS_GENERO</th><th>ESCOLARIDADE_NUMERICA</th><th>DS_ESTADO_CIVIL</th><th>VAGAS_POR_CANDIDATO</th><th>FAIXA_BEM_CANDIDATO</th><th>Y_ALVO</th><th>NOME_COMPLETO_CANDIDATO</th></tr>
<tr><td>MDB</td><td>PARDA</td><td>MASCULINO</td><td>7</td><td>CASADO(A)</td><td>0,071</td><td>Alto</td><td class="foco">ELEITO</td><td>EDVALDO ALMEIDA DE OLIVEIRA</td></tr>
<tr><td>REPUBLICANOS</td><td>BRANCA</td><td>MASCULINO</td><td>7</td><td>SOLTEIRO(A)</td><td>0,071</td><td>Alto</td><td class="foco">ELEITO</td><td>JOSÉ LOPES JUNIOR</td></tr>
<tr><td>MDB</td><td>PARDA</td><td>FEMININO</td><td>7</td><td>SOLTEIRO(A)</td><td>0,071</td><td>Baixo</td><td>NÃO ELEITO</td><td>SIRLENE PEREIRA LUZ</td></tr>
<tr><td>Outros</td><td>BRANCA</td><td>MASCULINO</td><td>3</td><td>DIVORCIADO(A)</td><td>0,071</td><td>Sem bens declarados</td><td>NÃO ELEITO</td><td>JOSÉ CLEUDON CARDOSO</td></tr>
<tr><td>MDB</td><td>PARDA</td><td>FEMININO</td><td>5</td><td>SOLTEIRO(A)</td><td>0,071</td><td>Sem bens declarados</td><td>NÃO ELEITO</td><td>MARIA CLARISSE DO NASCIMENTO FRANCA</td></tr>
</table>

<aside class="notes tex2jax_ignore">

**[2:40 – 3:10] A base final**

Cada linha é um candidato a vereador em Rio Branco. A tabela mostra 2 eleitos e 3 não eleitos.

- As 7 primeiras colunas são os atributos. Os modelos aprendem com elas.
- `Y_ALVO` é a resposta: ELEITO ou NÃO ELEITO.
- O nome é meta. Ele só identifica a linha.

Dois detalhes:

- `ESCOLARIDADE_NUMERICA` vai de 1 a 7. O 7 é o nível mais alto.
- `VAGAS_POR_CANDIDATO` vale 21 ÷ 297 = 0,071 em todas as linhas. Com um só município, essa coluna não ajuda nenhum modelo.

*Pontuação verbal:* "Antes de modelar, a faixa de bens."

</aside>

---

<p class="faixa"><span class="ativo">Base</span> · Exploração · Modelos · Resultados</p>

### Faixas de bens declarados

<table class="tabela">
<tr><th>Baixo</th><th>Médio</th><th>Alto</th><th>Sem bens</th></tr>
<tr><td class="foco">23,4 %</td><td class="foco">23,4 %</td><td class="foco">24,0 %</td><td class="foco">29,2 %</td></tr>
<tr><td>36</td><td>36</td><td>37</td><td>45</td></tr>
<tr><td>&lt; R$ 103 mil</td><td>R$ 103 mil a 255 mil</td><td>≥ R$ 255 mil</td><td>soma = 0</td></tr>
</table>

![Faixas de bens declarados](./images/eleicoes-acre-2024-classificacao/04-boxplot-bens.png){.print style="max-height:150px"}

<p class="nota">154 candidatos na planilha de bens · Discretize em tercis (mesma frequência)</p>

<aside class="notes tex2jax_ignore">

**[2:40 – 3:30] Faixas de bens declarados**

A barra mostra quantos candidatos da planilha de bens caem em cada faixa. São 154 candidatos.

- Baixo, Médio e Alto têm quase a mesma largura, cerca de 23 % cada. O Discretize usou frequência igual: 3 tercis, com cortes em 103 mil e 255 mil reais.
- "Sem bens" tem 29,2 %: são os candidatos com soma zero.

Na base final, quem não aparece na planilha de bens também entra em "Sem bens".

Próximo passo: trocar os tercis pelos quartis do boxplot da soma de bens, só com valores acima de zero:

- Q1: 80 mil reais
- mediana: 198 mil reais
- Q3: 329 mil reais

Com "Sem bens", ficam 5 faixas.

*Atenção:* esses valores vêm do CSV que passou pelo Excel. Na última aula, vimos que o Excel apagou parte dos valores.

*Pontuação verbal:* "Agora, a escolaridade."

</aside>

---

<p class="faixa"><span class="ativo">Base</span> · Exploração · Modelos · Resultados</p>

### Escolaridade dos candidatos

<table class="tabela">
<tr><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th></tr>
<tr><td>Lê e escreve</td><td>Fund. incompleto</td><td>Fund. completo</td><td>Médio incompleto</td><td>Médio completo</td><td>Superior incompleto</td><td>Superior completo</td></tr>
<tr><td class="foco">5,1 %</td><td class="foco">4,0 %</td><td class="foco">7,7 %</td><td class="foco">3,4 %</td><td class="foco">24,6 %</td><td class="foco">4,7 %</td><td class="foco">50,5 %</td></tr>
<tr><td>15</td><td>12</td><td>23</td><td>10</td><td>73</td><td>14</td><td>150</td></tr>
<tr><td>0 eleitos</td><td>0 eleitos</td><td>2 eleitos</td><td>1 eleito</td><td>1 eleito</td><td>1 eleito</td><td><b>16 eleitos</b></td></tr>
</table>

![Distribuição de ESCOLARIDADE_NUMERICA](./images/eleicoes-acre-2024-classificacao/06-escolaridade.png){.print style="max-height:120px"}

<p class="nota">297 candidatos · ESCOLARIDADE_NUMERICA vem de DS_GRAU_INSTRUCAO (1 a 7)</p>

<aside class="notes tex2jax_ignore">

**[3:30 – 4:10] Escolaridade dos candidatos**

A barra mostra quantos candidatos estão em cada nível de escolaridade. São 297 candidatos.

`ESCOLARIDADE_NUMERICA` troca o grau de instrução por um número de 1 a 7. A ordem vai de "lê e escreve" até "superior completo".

- Metade dos candidatos tem superior completo: 150 de 297.
- O segundo grupo é o médio completo: 73 candidatos, 24,6 %.
- Os outros cinco níveis somam só 25 %.

Os eleitos se concentram no topo: 16 dos 21 têm superior completo. Mesmo assim, só 16 dos 150 candidatos com superior se elegeram: 10,7 %. Por isso a correlação entre escolaridade e eleição é fraca.

*Pontuação verbal:* "Bloco 2: a exploração."

</aside>

---

<p class="faixa">Base · <span class="ativo">Exploração</span> · Modelos · Resultados</p>

### Normalidade e correlação

<table class="tabela">
<tr><th>Shapiro-Wilk</th><th>W</th><th>p</th><th></th></tr>
<tr><td>QT_VOTOS - Sum</td><td>0,63</td><td>6 × 10⁻²⁵</td><td class="foco">não normal</td></tr>
<tr><td>ESCOLARIDADE_NUMERICA</td><td>0,77</td><td>6 × 10⁻²⁰</td><td class="foco">não normal</td></tr>
</table>

<table class="tabela">
<tr><th>Par (297 candidatos)</th><th>Pearson</th><th>Spearman</th></tr>
<tr><td>votos × eleito</td><td>0,77</td><td class="foco">0,44</td></tr>
<tr><td>escolaridade × votos</td><td>0,23</td><td class="foco">0,36</td></tr>
<tr><td>escolaridade × eleito</td><td>0,12</td><td class="foco">0,13</td></tr>
</table>

<aside class="notes tex2jax_ignore">

**[3:30 – 4:30] Normalidade e correlação**

O teste de Shapiro-Wilk rejeita a normalidade das duas colunas numéricas. O p fica muito abaixo de 0,05.

Sem normalidade, Pearson perde a base. Por isso, refiz a correlação com Spearman, em todas as 297 instâncias.

- Votos e eleito: Spearman 0,44. Mais votos, mais chance de eleição, como esperado.
- Escolaridade e votos: Pearson dava 0,23. Spearman dá 0,36. A relação existe, mas não é uma reta.
- Escolaridade e eleito: só 0,13.

*Se perguntarem:* no Orange, a correlação com o alvo saiu −0,77. O sinal veio da ordem dos valores: ELEITO tem índice 1 e NÃO ELEITO tem índice 2. Com a ordem certa, o valor é +0,77.

*Pontuação verbal:* "Agora, os casos extremos."

</aside>

---

<p class="faixa">Base · <span class="ativo">Exploração</span> · Modelos · Resultados</p>

### Outliers, sem tirar da base

<div class="achados tex2jax_ignore">
<div class="achado"><b>39</b><span>candidatos acima de 1.671 votos</span><small>Q3 + 1,5 × IQR · todos os 21 eleitos estão aqui</small></div>
<div class="achado fragment"><b>3.774 &gt; 2.106</b><span>não eleito mais votado × eleito menos votado</span><small>PP × MDB · voto proporcional</small></div>
<div class="achado fragment"><b>10</b><span>candidatos com bens acima de R$ 702 mil</span><small>o maior: R$ 10,9 mi</small></div>
</div>

<aside class="notes tex2jax_ignore">

**[4:30 – 5:30] Outliers, sem tirar da base**

Os outliers ficam na base. Eles mostram os casos extremos.

- Votos: a regra de Q3 + 1,5 × IQR marca 39 candidatos acima de 1.671 votos: os 21 eleitos e 18 não eleitos. Todo eleito é outlier. Ser eleito já é um caso extremo.

*(avance)* O caso mais curioso: um candidato do PP teve 3.774 votos e não se elegeu. Um candidato do MDB teve 2.106 e se elegeu. A eleição de vereador é proporcional: a vaga vai primeiro para o partido, depois para o candidato.

Os 5 mais votados são todos do PP.

*(avance)* Bens: 10 candidatos passam de 702 mil reais. O maior declara 10,9 milhões.

*Pontuação verbal:* "Bloco 3: os modelos."

</aside>

---

<p class="faixa">Base · Exploração · <span class="ativo">Modelos</span> · Resultados</p>

### Duas decisões

<div class="achados tex2jax_ignore">
<div class="achado"><b>QT_VOTOS fora</b><span>o voto só existe depois da eleição</span><small>como atributo, ele entrega a resposta</small></div>
<div class="achado"><b>Leave one out</b><span>297 treinos por modelo</span><small>cada candidato é testado uma vez</small></div>
</div>

<aside class="notes tex2jax_ignore">

**[5:30 – 6:00] Duas decisões**

Primeira decisão: a coluna de votos sai dos atributos. Os votos só existem depois da eleição. Com eles, o modelo só copia a resposta: isso é vazamento.

Segunda decisão: o teste é Leave one out. Cada modelo treina 297 vezes, e cada candidato fica fora uma vez. Com só 21 eleitos, essa forma usa todos os dados.

*Pontuação verbal:* "Agora, os 19 modelos."

</aside>

---

<p class="faixa">Base · Exploração · <span class="ativo">Modelos</span> · Resultados</p>

### 16 modelos e 3 stacks

<table class="tabela">
<tr><th>Grupo</th><th>kNN</th><th>Tree</th><th>SVM</th><th>RF</th><th>GB</th><th>NB</th></tr>
<tr><td><b>Stack 1</b></td><td>k=1</td><td>prof. 3</td><td>Linear</td><td>10</td><td>50</td><td>NB</td></tr>
<tr><td><b>Stack 2</b></td><td>k=3</td><td>prof. 5</td><td>RBF</td><td>50</td><td>100</td><td>NB</td></tr>
<tr><td><b>Stack 3</b></td><td>k=5</td><td>sem limite</td><td>Polinomial</td><td>100</td><td>200</td><td>NB</td></tr>
</table>

![Fluxo no Orange](./images/eleicoes-acre-2024-classificacao/01-fluxo.png){.print style="max-height:300px"}

<aside class="notes tex2jax_ignore">

**[6:00 – 6:40] 16 modelos e 3 stacks**

São seis famílias de modelos. Cada família tem três variações, menos o Naive Bayes, que não tem parâmetros.

Cada linha da tabela é um Stack: ele junta uma variação de cada família, mais o Naive Bayes. Uma Regressão Logística combina as respostas.

- RF e GB: o número é a quantidade de árvores.
- Tree: a profundidade máxima.

No fluxo, todos recebem os mesmos dados e mandam o learner para o Test and Score.

*Pontuação verbal:* "Bloco 4: o resultado. Começo pela armadilha."

</aside>

---

<p class="faixa">Base · Exploração · Modelos · <span class="ativo">Resultados</span></p>

### A armadilha da acurácia

<p class="grande">92,9 %</p>

<p class="fluxo">acerto de quem responde sempre <b>NÃO ELEITO</b> · 276 de 297</p>

<p class="nota fragment">7 dos 19 modelos ficam exatamente aqui: CA 92,9 % e MCC 0 · Stacks 1, 2 e 3 · SVM Linear · SVM RBF · Tree prof. 3 · kNN k=5</p>

<aside class="notes tex2jax_ignore">

**[6:40 – 7:30] A armadilha da acurácia**

**Pergunta para a turma:** "Um modelo acerta 92,9 % dos candidatos. Ele é bom?"

Espere 5 segundos.

Só 21 dos 297 candidatos se elegem: 7,1 %. Quem responde sempre "NÃO ELEITO" acerta 276 de 297. Isso dá 92,9 %, sem aprender nada.

*(avance)* Sete modelos ficam exatamente nesse ponto. O MCC deles é zero: nunca apontam um eleito. Os três Stacks estão nessa lista.

A acurácia não separa um modelo bom de um modelo que só repete a maioria.

*Se perguntarem:* no Test and Score, F1, precisão e recall estão na média das duas classes. Por isso o recall é igual à acurácia. Esses números não medem a classe ELEITO.

*Pontuação verbal:* "Então, qual métrica usar? Primeiro, as fórmulas."

</aside>

---

<p class="faixa">Base · Exploração · Modelos · <span class="ativo">Resultados</span></p>

### AUC × PR-AUC: as fórmulas

<div class="formulas">
<div class="formula">
<b>AUC (ROC)</b>
<p>TPR = <span class="frac"><span>VP</span><span>VP + FN</span></span> &nbsp; FPR = <span class="frac"><span>FP</span><span class="destaque">FP + VN</span></span></p>
<p>AUC = ∫₀¹ TPR d(FPR)</p>
<small>acaso = 0,5</small>
</div>
<div class="formula">
<b>PR-AUC</b>
<p>Precisão = <span class="frac"><span>VP</span><span class="destaque">VP + FP</span></span> &nbsp; Recall = <span class="frac"><span>VP</span><span>VP + FN</span></span></p>
<p>PR-AUC = Σₙ (Rₙ − Rₙ₋₁) · Pₙ</p>
<small>acaso = eleitos ÷ candidatos = 0,071</small>
</div>
</div>

<aside class="notes tex2jax_ignore">

**[7:30 – 8:30] AUC × PR-AUC: as fórmulas**

As duas métricas usam a mesma tabela de acertos e erros. VP é o eleito que o modelo aponta. FP é o não eleito que o modelo aponta por engano. FN é o eleito que o modelo não vê. VN é o não eleito que o modelo descarta.

- AUC: a curva ROC cruza o recall (TPR) com a taxa de falso positivo (FPR). A AUC é a área sob essa curva.
- PR-AUC: a curva cruza a precisão com o recall da classe ELEITO. O scikit-learn soma a precisão em cada degrau de recall: é a fórmula da *average precision*.

A diferença está no denominador marcado em azul:

- A FPR divide os erros por todos os não eleitos: 276. Esse número é grande e fixo.
- A precisão divide os erros só pelos candidatos que o modelo aponta.

*(avance)* Exemplo: o modelo aponta 20 candidatos e acerta 5. São 15 erros. A FPR fica em 0,05: quase nada. A precisão cai para 0,25: três em cada quatro alertas estão errados.

Por isso escolhemos a PR-AUC. Com 7 % de eleitos, ela mostra cada erro na classe que importa. O acaso dela também muda: é a proporção de eleitos, 0,071. Na AUC, o acaso é sempre 0,5.

*Se perguntarem:* a AUC mede a ordem entre um eleito e um não eleito sorteados. A pergunta aqui é outra: dos candidatos que o modelo aponta, quantos se elegem?

*Pontuação verbal:* "Agora, as duas curvas do melhor modelo."

</aside>

---

<p class="faixa">Base · Exploração · Modelos · <span class="ativo">Resultados</span></p>

### As duas curvas do GB 50

![Curvas ROC e Precisão × Recall do GB 50](./images/eleicoes-acre-2024-classificacao/05-roc-pr.png){.print style="max-height:400px"}

<p class="nota fragment">GB 50: AUC 0,65 (+0,15 sobre o acaso) · PR-AUC 0,19 (2,7 × o acaso)</p>

<aside class="notes tex2jax_ignore">

**[8:30 – 9:00] As duas curvas do GB 50**

O Test and Score do Orange mostra a AUC da curva ROC. Ele não mostra a PR-AUC. Calculei a PR-AUC num Python Script, com o scikit-learn.

À esquerda, a ROC fica pouco acima da diagonal do acaso. À direita, a precisão começa alta, cai para perto de 0,25 e desce até a linha do acaso.

*(avance)* Exemplo, o melhor modelo, GB 50: a AUC de 0,65 parece fraca. A PR-AUC de 0,19 é 2,7 vezes o acaso. Ela mostra quanto o modelo acha os eleitos.

*Pontuação verbal:* "Agora, o ranking pela PR-AUC."

</aside>

---

<p class="faixa">Base · Exploração · Modelos · <span class="ativo">Resultados</span></p>

### Ranking por PR-AUC

<div class="barras">
<div class="barra"><span>GB 50</span><i style="width:75%"></i><em>0,188</em></div>
<div class="barra"><span>GB 100</span><i style="width:71%"></i><em>0,177</em></div>
<div class="barra"><span>Stack 2</span><i style="width:68%"></i><em>0,170</em></div>
<div class="barra"><span>RF 10</span><i style="width:63%"></i><em>0,159</em></div>
<div class="barra"><span>Tree prof. 5</span><i style="width:61%"></i><em>0,153</em></div>
<div class="barra"><span>SVM Polinomial</span><i style="width:60%"></i><em>0,149</em></div>
<div class="barra"><span>Naive Bayes</span><i style="width:49%"></i><em>0,123</em></div>
<div class="barra base"><span>acaso</span><i style="width:28%"></i><em>0,071</em></div>
</div>

<p class="nota">os 3 Stacks têm AUC abaixo de 0,5 (0,37 a 0,38)</p>

<aside class="notes tex2jax_ignore">

**[9:00 – 9:40] Ranking por PR-AUC**

O Gradient Boosting com 50 árvores fica em primeiro, com PR-AUC 0,188.

Mais árvores não ajudam: 100 dá 0,177 e 200 cai para 0,144. Com 21 eleitos, mais árvores decoram os dados.

O Stack 2 fica em terceiro, com 0,170. Ele não passa o GB 50, que é um dos modelos dentro dele.

Os três Stacks têm uma contradição: a PR-AUC fica acima do acaso, mas a AUC fica abaixo de 0,5. Os Stacks acertam os primeiros eleitos do topo da lista e erram a ordem no resto. Metade dos modelos de base só responde "NÃO ELEITO", e a Regressão Logística do Stack recebe pouca informação.

Os últimos: kNN de 0,08 a 0,10 e SVM RBF com 0,095.

*Pontuação verbal:* "O que a árvore aprendeu."

</aside>

---

<p class="faixa">Base · Exploração · Modelos · <span class="ativo">Resultados</span></p>

### O que a árvore aprendeu

![Tree prof. 5](./images/eleicoes-acre-2024-classificacao/03-tree.png){.print}

<p class="fluxo">primeiro corte: <b>DS_GENERO</b> · 2 de 99 mulheres eleitas · 19 de 198 homens</p>

<aside class="notes tex2jax_ignore">

**[9:00 – 9:30] O que a árvore aprendeu**

A raiz da árvore é o gênero.

Das 99 mulheres, só 2 se elegeram: 2,0 %. Dos 198 homens, 19 se elegeram: 9,6 %. A folha das mulheres diz "NÃO ELEITO" com 98,0 %: 97 de 99.

Nos homens, a árvore usa partido, escolaridade, faixa de bens e estado civil. A folha mais forte de eleitos tem só 2 candidatos: homens de MDB, PL ou União, com escolaridade acima de 6 e bens na faixa Baixo.

A árvore mostra um padrão real dos dados. Mesmo assim, a PR-AUC dela é baixa.

*Pontuação verbal:* "Uma curiosidade do caminho."

</aside>

---

<p class="faixa">Base · Exploração · Modelos · <span class="ativo">Resultados</span></p>

### Achado: o Tree Viewer quebrava

<pre class="erro"><code>owtreeviewer.py, line 375, in set_node_labels
TypeError: '>' not supported between instances of
'StringVariable' and 'StringVariable'</code></pre>

<p class="fluxo">3 metas de texto com 297 valores cada → empate → <b>No tree.</b></p>

<p class="nota">correção: deixar só NOME_COMPLETO_CANDIDATO como meta</p>

<aside class="notes tex2jax_ignore">

**[9:30 – 10:00] Achado: o Tree Viewer quebrava**

O Tree Viewer ficou vazio, com a mensagem "No tree.". O erro é do próprio Orange 3.40, não dos dados.

- ① A base tinha três metas de texto: nome, número e sequencial do candidato.
- ② O Tree Viewer escolhe o meta com mais valores diferentes para rotular os nós.
- ③ Os três têm 297 valores. No empate, o código compara duas variáveis entre si e falha.

Correção: mover número e sequencial para Ignored. Com um só meta, a árvore aparece.

Reproduzi o erro fora do Orange, com dados no mesmo formato.

*Pontuação verbal:* "Para fechar, o que foi construído."

</aside>

---

### Contribuições

<p class="funil">297 candidatos · 21 eleitos → <b>a acurácia engana</b></p>

<div class="lista tex2jax_ignore">

- Base de vereadores de Rio Branco: 4 bases, 3 merges, 297 × 9
- Exploração: dados não normais, Spearman, outliers mantidos
- 19 modelos: o melhor é o GB 50, com PR-AUC 2,7 × o acaso
- Stacking não passou o GB 50: AUC abaixo de 0,5

</div>

<aside class="notes tex2jax_ignore">

**[10:00 – 10:45] Contribuições**

Recapitulando: 297 candidatos a vereador em Rio Branco, 21 eleitos.

Se vocês guardarem uma ideia, que seja esta: com 7 % de eleitos, um modelo que nunca aponta um eleito acerta 92,9 %. A PR-AUC mostra o que a acurácia esconde.

O Gradient Boosting com 50 árvores foi o melhor, com PR-AUC 2,7 vezes o acaso. O melhor Stack ficou em terceiro, abaixo do GB 50.

Próximos passos: a faixa de bens por quartis, os bens reimportados sem Excel e a saída de `VAGAS_POR_CANDIDATO`, que é igual para todos.

Professor Manoel, colegas: os modelos estão neste ponto. As perguntas de vocês decidem a próxima rodada. Vamos à discussão.

*Deixe este slide na tela durante as perguntas.*

</aside>
