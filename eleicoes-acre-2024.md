---
theme: "white"
transition: "slide"
title: "Eleições Municipais de 2024 no Acre"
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
.reveal img.matriz { max-height: 510px; max-width: 95%; width: auto; height: auto; margin: 0 auto; }
.reveal .grande { font-size: 1.6em; font-weight: 700; margin: .2em 0 .3em; }
.reveal .troca { display: inline-grid; }
.reveal .troca > * { grid-area: 1 / 1; }
.reveal .merge { display: flex; align-items: center; justify-content: center; gap: .3em; margin-top: .4em; }
.reveal .tab { border: .08em solid #111; border-radius: .2em; padding: .4em .5em; font-size: .8em; min-width: 5.2em; }
.reveal .tab small { display: block; font-size: .5em; color: #555; letter-spacing: .08em; }
.reveal .tab b { display: block; font-size: 1.1em; }
.reveal .chave { font-family: monospace; font-size: .55em; border-bottom: .2em solid #1f4e9c; padding: 0 .2em; }
.reveal .seta { font-size: .9em; }
.reveal .resultado { font-size: .8em; margin-top: .9em; }
.reveal .achados { display: flex; justify-content: center; gap: 1.2em; margin-top: .4em; }
.reveal .achado { flex: 1; }
.reveal .achado b { display: block; font-size: 1.8em; }
.reveal .achado span { display: block; font-size: .65em; }
.reveal .achado small { display: block; font-size: .45em; color: #555; margin-top: .5em; }
.reveal .lista { font-size: .75em; }
.reveal .funil { font-size: .6em; color: #555; margin-bottom: .8em; }
.reveal .slide-number { left: 50%; right: auto; bottom: 14px; transform: translateX(-50%); font-family: inherit; font-size: 18px; color: #555; background: none; padding: 0; }
</style>

<script>
document.addEventListener("DOMContentLoaded", function () { Reveal.configure({ slideNumber: "c/t" }); });
</script>

### Eleições Municipais de 2024 no Acre

_Tratamento e integração dos dados do TSE: eleições municipais de 2024 no Acre_

<p class="autor">Luís Antônio Lima Santiago<br>PPGCC/UFAC · Mineração de Dados<br>Prof. Dr. Manoel Limeira de Lima Júnior</p>

<aside class="notes tex2jax_ignore">

**[0:00 – 0:35] Capa e promessa**

Professor Manoel, colegas.

Em dez minutos, vocês vão ver como quatro arquivos do TSE viram uma linha por candidato no Orange.

Vou mostrar o tratamento de cada arquivo, os três merges e dois achados sobre a qualidade dos dados.

A ideia central: antes de cada Merge, a outra tabela precisa ter uma linha por chave.

*Pontuação verbal:* "Primeiro, de onde vêm os dados."

</aside>

---

<p class="faixa"><span class="ativo">Fontes</span> · Tratamento · Merge · Achados</p>

### Quatro arquivos do TSE

<div class="caixas">
<div class="caixa"><b>2.311</b><span>Candidatos</span></div>
<div class="caixa"><b>2.884</b><span>Bens declarados</span></div>
<div class="caixa"><b>66</b><span>Vagas</span></div>
<div class="caixa"><b>156.259</b><span>Boletins de urna</span></div>
</div>

<aside class="notes tex2jax_ignore">

**[0:35 – 1:15] Fontes**

Os quatro arquivos vêm do Portal de Dados Abertos do TSE, no recorte do Acre:

- [Candidatos 2024](https://dadosabertos.tse.jus.br/dataset/candidatos-2024): candidatos, bens declarados e vagas
- [Resultados 2024 – Boletim de Urna](https://dadosabertos.tse.jus.br/dataset/resultados-2024-boletim-de-urna): votos por seção

Os números são as linhas que o Orange lê.

Cada arquivo tem um grão diferente:

- Candidatos: 1 linha por candidato
- Bens: 1 linha por bem
- Vagas: 1 linha por cargo em cada município
- Boletins: 1 linha por votável em cada seção (votável é quem recebe voto: candidato ou partido)

O trabalho é levar tudo para o mesmo grão: uma linha por candidato.

*Cerca:* esta etapa é pré-processamento e integração no Orange. Ainda não é modelagem e não traz resultado de pesquisa.

Guardem o número 2.884. Ele volta no fim.

*Pontuação verbal:* "Bloco 2: o tratamento de cada arquivo. Começo pelos candidatos."

</aside>

---

<p class="faixa">Fontes · <span class="ativo">Tratamento</span> · Merge · Achados</p>

### Candidatos

![Edit Domain: Adequa Candidatos](./images/eleicoes-acre-2024/01-candidatos-edit-domain.png){.print}

<p class="fluxo"><b>2.311 × 50</b> → tipagem → filtro −177 → <b>2.134 × 50</b></p>

<p class="nota">tipagem: 7 → categórico · 5 → temporal · 22 → texto</p>

<aside class="notes tex2jax_ignore">

**[1:15 – 2:10] Candidatos**

O arquivo chega com 2.311 linhas e 50 colunas.

O primeiro passo é a tipagem, no Edit Domain: 34 colunas mudam de tipo.

- ① Código vira categórico: `SQ_CANDIDATO`, `SG_UE`, `CD_CARGO`. Código não é número: a média de um código não existe.
- ② Data vira temporal: `DT_ELEICAO` e `DT_NASCIMENTO`.
- ③ CPF e e-mail viram texto, como os nomes. O Orange guarda texto como meta e não usa meta nos modelos.

Em Candidatos não sobra coluna numérica. O tipo numérico aparece nos bens, nas vagas e nos votos.

No Orange, "Discrete" quer dizer categórico, não número inteiro.

Depois, um filtro tira 177 candidatos sem resultado no turno: 112 com `#NULO` e 65 vazios. Guardem o 65.

No fluxo, esse filtro roda depois do primeiro merge. O resultado é o mesmo.

As 50 colunas continuam: nenhuma sai.

*Pontuação verbal:* "Agora, os bens."

</aside>

---

<p class="faixa">Fontes · <span class="ativo">Tratamento</span> · Merge · Achados</p>

### Bens declarados

<p class="grande">47 bens → <span class="troca"><span class="fragment fade-out" data-fragment-index="1">? linhas</span><span class="fragment" data-fragment-index="1">1 linha</span></span></p>

<div class="fragment" data-fragment-index="2">

![Group by por SQ_CANDIDATO](./images/eleicoes-acre-2024/02-bens-group-by.png){.print style="max-height:300px"}

<p class="fluxo"><b>2.884</b> linhas → Group by → <b>1.206</b> candidatos · valor em 5 faixas</p>

</div>

<aside class="notes tex2jax_ignore">

**[2:10 – 3:15] Bens declarados**

**Pergunta para a turma:** "Um candidato de Rio Branco declarou 47 bens. Quantas linhas ele deve ter na base final?"

Espere 5 segundos. Ouça uma ou duas respostas.

*(avance)* Uma linha. A base final tem uma linha por candidato.

*(avance)* Quem faz isso é o Group by. Ele agrupa pelo identificador do candidato.

- ① A chave do agrupamento: `SQ_CANDIDATO`.
- ② O valor do bem vira soma (Sum). O valor é numérico: este é o quarto tipo.
- ③ O número de bens vira contagem (Count), e as descrições viram um texto só (Concatenate).

As 2.884 linhas viram 1.206 candidatos. As colunas vão de 19 para 20: 19 resumos e a chave.

Depois do primeiro merge, o Discretize divide a soma em 5 faixas com o mesmo número de candidatos. Os cortes ficam em 25, 61,5 mil, 149,5 mil e 300,9 mil reais.

*Pontuação verbal:* "Agora, as vagas."

</aside>

---

<p class="faixa">Fontes · <span class="ativo">Tratamento</span> · Merge · Achados</p>

### Vagas

<p class="grande">15 colunas → 3</p>

![Select Columns: Vagas](./images/eleicoes-acre-2024/03-vagas-select-columns.png){.print style="max-height:320px"}

<p class="nota">22 municípios × 3 cargos = 66 linhas</p>

<aside class="notes tex2jax_ignore">

**[3:15 – 3:45] Vagas**

Vagas tem 66 linhas: 22 municípios vezes 3 cargos (prefeito, vice-prefeito e vereador).

- ① O Select Columns deixa 3 das 15 colunas: `SG_UE`, `CD_CARGO` e `QT_VAGA`.
- ② As outras 12 repetem colunas que já estão em Candidatos.

`SG_UE` e `CD_CARGO` viram categóricos, porque são chaves. `QT_VAGA` é numérico: Rio Branco tem 21 vagas de vereador.

*Pontuação verbal:* "Último arquivo: os boletins de urna."

</aside>

---

<p class="faixa">Fontes · <span class="ativo">Tratamento</span> · Merge · Achados</p>

### Boletins de urna

<p class="fluxo"><b>156.259</b> → <b>140.812</b> nominais → <b>2.094</b> grupos</p>

![Group by: Agrupa BUs](./images/eleicoes-acre-2024/04-boletins-group-by.png){.print style="max-height:330px"}

<p class="nota">colunas: 45 → 5</p>

<aside class="notes tex2jax_ignore">

**[3:45 – 4:35] Boletins de urna**

No boletim, cada linha é um votável numa seção: 156.259 linhas.

Primeiro, um filtro deixa só o voto nominal: 140.812 linhas. Saem legenda (7.895), nulo (4.027) e branco (3.525). Só o voto nominal traz o número de um candidato.

O Select Columns deixa 5 das 45 colunas: município, cargo, número do votável, turno e votos.

O número do votável vira texto, no mesmo formato do número do candidato. Município e cargo viram categóricos.

- ① O Group by agrupa por 4 colunas: turno, votável, município e cargo.
- ② A coluna `QT_VOTOS` vira soma (Sum).

Resultado: 2.094 grupos, um por candidato votado.

*Pontuação verbal:* "Fim do bloco 2: as quatro tabelas têm o grão certo. Bloco 3: os três merges."

</aside>

---

<p class="faixa">Fontes · Tratamento · <span class="ativo">Merge</span> · Achados</p>

### Merge 1: Candidatos + Bens

<div class="merge">
<div class="tab"><small>DATA</small>Candidatos<b>2.311</b></div>
<div class="seta">←</div>
<div class="chave">SQ_CANDIDATO</div>
<div class="seta">←</div>
<div class="tab"><small>EXTRA DATA</small>Bens<b>1.206</b></div>
</div>

<p class="resultado fragment"><b>1.206</b> com bens · <b>1.105</b> sem bens (<code>?</code>)</p>

<p class="nota">Append columns from Extra data · 1 : 0..1</p>

<aside class="notes tex2jax_ignore">

**[4:35 – 5:20] Merge 1**

O Merge Data tem duas entradas:

- **Data** é a tabela principal. Todas as linhas dela ficam.
- **Extra Data** empresta colunas para a Data.

O modo é "Append columns from Extra data": um left join.

A chave é `SQ_CANDIDATO`, dos dois lados.

Regra do Orange: o Extra Data não pode repetir uma chave que casa. Por isso o Group by veio antes. É a resposta dos 47 bens.

*(avance)* Resultado: 1.206 candidatos com bens e 1.105 com interrogação, sem bens declarados.

Entram 19 colunas: a base vai de 50 para 69.

*Pontuação verbal:* "Segundo merge: as vagas."

</aside>

---

<p class="faixa">Fontes · Tratamento · <span class="ativo">Merge</span> · Achados</p>

### Merge 2: + Vagas

<div class="merge">
<div class="tab"><small>DATA</small>Candidatos<b>2.134</b></div>
<div class="seta">←</div>
<div class="chave">SG_UE + CD_CARGO</div>
<div class="seta">←</div>
<div class="tab"><small>EXTRA DATA</small>Vagas<b>66</b></div>
</div>

<p class="resultado fragment"><b>2.134</b> com vagas (100 %)</p>

<p class="nota">chave composta · N : 1</p>

<aside class="notes tex2jax_ignore">

**[5:20 – 5:45] Merge 2**

Aqui a chave tem duas colunas: município e cargo.

Muitos candidatos disputam o mesmo cargo no mesmo município. A relação é N para 1.

Vagas já tem uma linha por chave. Não precisa de Group by.

*(avance)* Os 2.134 candidatos filtrados recebem `QT_VAGA`. Entra 1 coluna: a base vai para 70.

*Pontuação verbal:* "Terceiro merge: os votos."

</aside>

---

<p class="faixa">Fontes · Tratamento · <span class="ativo">Merge</span> · Achados</p>

### Merge 3: + Votos

![Merge Data: Candidatos + Votos](./images/eleicoes-acre-2024/05-merge-votos.png){.print}

<p class="fluxo"><b>2.037</b> com votos · <b>97</b> sem · base: <b>2.134 × 71</b></p>

<aside class="notes tex2jax_ignore">

**[5:45 – 6:35] Merge 3**

O último merge usa quatro pares de chave. Os nomes mudam, mas o sentido é o mesmo:

- ① `SG_UE` = `CD_MUNICIPIO`: município
- ② `CD_CARGO` = `CD_CARGO_PERGUNTA`: cargo
- ③ `NR_CANDIDATO` = `NR_VOTAVEL`: número na urna
- ④ `NR_TURNO` = `NR_TURNO`: turno

2.037 candidatos recebem votos. 97 ficam sem: 58 vice-prefeitos, porque o voto vai para a chapa do prefeito, e 39 vereadores sem voto nominal.

A base final tem 2.134 linhas e 71 colunas: 50 de candidatos, 19 de bens, 1 de vagas e 1 de votos.

*Ciclo:* quatro arquivos, quatro grãos, três merges: uma linha por candidato.

*Pontuação verbal:* "Bloco 4: o que os dados mostraram."

</aside>

---

<p class="faixa">Fontes · Tratamento · Merge · <span class="ativo">Achados</span></p>

### Achados

<div class="achados tex2jax_ignore">
<div class="achado"><b>R$ 125 mi</b><span>sumiram quando o CSV passou pelo Excel</span><small>encontrado · 61 candidatos fora da base</small></div>
<div class="achado fragment"><b>47,8 %</b><span>dos candidatos sem bens declarados</span><small>1.105 de 2.311 · dado do TSE</small></div>
</div>

<aside class="notes tex2jax_ignore">

**[6:35 – 7:35] Achados**

Primeiro achado. Comparei os CSVs com os arquivos originais do TSE.

O TSE publica cada campo entre aspas, separado por ponto e vírgula, em Latin 1, com vírgula decimal.

Os arquivos passaram pelo Excel antes do Orange. O Excel usou a vírgula como divisor. Cada texto foi cortado na primeira vírgula, e o resto do registro ficou vazio.

Exemplo: "Veículo automotor terrestre: caminhão, automóvel, moto, etc." virou "Veículo automotor terrestre: caminhão", sem descrição e sem valor.

- Bens: 1.407 dos 2.853 valores sumiram. O total cai de 386,7 para 261,5 milhões de reais.
- Lembram do 2.884? São os 2.853 bens mais 31 pedaços de descrição.
- 348 candidatos ficam com soma zero e enchem a primeira faixa do Discretize.
- Lembram do 65? São candidatos que perderam o resultado do turno. O filtro tirou 61 candidatos válidos, 5 deles eleitos.
- Vagas e boletins estão iguais ao TSE. O merge de votos está certo.

Este achado está encontrado, ainda não corrigido.

*(avance)* Segundo achado: 1.105 dos 2.311 candidatos, 47,8 %, não têm nenhum bem declarado. Esse dado é do TSE: conferi no arquivo original.

*Pontuação verbal:* "Antes de fechar, uma amostra para visualização."

</aside>

---

### Amostra para visualização

![Matriz de correlação (Pearson) dos eleitos em Rio Branco](./images/eleicoes-acre-2024/06-matriz-correlacao-rio-branco.png){.matriz}

<p class="nota">23 eleitos em Rio Branco · Pearson · só visualização</p>

<aside class="notes tex2jax_ignore">

**[7:35 – 8:25] Amostra para visualização**

Para visualizar, separei uma amostra: os 23 eleitos de Rio Branco (21 vereadores, o prefeito e o vice).

O Select Columns "Votos x Bens" escolhe 8 atributos. Um Python Script calcula a correlação de Pearson e desenha o mapa.

Os maiores valores:

- faixa de bens × estado civil: 0,54
- votos × UF de nascimento: 0,52
- votos × faixa de bens: 0,38

As células em branco não têm variação: os 14 eleitos com bens declarados são todos homens com ensino superior completo.

*Se perguntarem:* Pearson usa o código de cada categoria. Em partido ou UF, a ordem dos códigos é alfabética, e outra ordem muda o valor. Com 23 linhas, nada aqui é conclusão. Por isso é só visualização. Uma alternativa melhor: Cramér's V para pares categóricos e Spearman para as faixas.

*Pontuação verbal:* "Para fechar, o que foi construído."

</aside>

---

### Contribuições

<p class="funil">Candidatos · Bens · Vagas · Boletins → <b>1 linha por candidato</b></p>

<div class="lista tex2jax_ignore">

- 4 arquivos do TSE com tipos revisados no Orange
- 3 merges: chave simples, composta e de 4 colunas
- Base: **2.134 candidatos × 71 colunas**
- Achado: o Excel apagou R$ 125 mi em bens

</div>

<p class="nota">Próximos passos: reimportar do TSE sem Excel · amostra de Rio Branco só para visualização · depois, modelagem</p>

<aside class="notes tex2jax_ignore">

**[8:25 – 9:25] Contribuições**

Recapitulando: quatro arquivos do TSE, quatro grãos diferentes.

O tratamento deu o tipo certo a cada coluna e levou cada tabela ao grão certo. Três merges juntaram tudo: uma linha por candidato.

Se vocês guardarem uma ideia, que seja esta: antes de cada Merge, a outra tabela precisa ter uma linha por chave.

O achado do Excel mostra que o pré-processamento começa no download, antes do Orange.

Próximo passo: reimportar os arquivos do TSE sem Excel e refazer as somas dos bens. Depois, a modelagem.

Professor Manoel, colegas: a base está neste ponto. As perguntas de vocês decidem o próximo tratamento. Vamos à discussão.

*Deixe este slide na tela durante as perguntas.*

</aside>
