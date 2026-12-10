# Roteiro de fala — Defesa do TCC

Meta: **14 min**, com folga até 15. Ritmo de referência: ~130 palavras/min.

- **🖥️ Na tela** = qual slide deve estar projetado enquanto você fala.
- **[0:00]** = tempo **acumulado** ao terminar aquele trecho.
- Slides 22 e 23 (Referências) passam direto, sem fala.
- ✂️ = ponto de corte se estiver atrasado.

| Ao chegar em | Relógio ideal |
|---|---|
| Slide 8 (Arquitetura) | 3:20 |
| Slide 13 (Resultados) | 7:50 |
| Slide 18 (Demonstração) | 10:00 |
| Slide 24 (Obrigado) | 14:00 |

---

## 🖥️ Slide 1 de 24 — Capa  [0:15]

Boa noite a todos. Agradeço à banca e ao meu orientador, professor Pedro
Henrique. Meu trabalho é uma arquitetura ELT que junta, num lugar só, os
dados de anúncios do Google Ads e do Meta Ads.

## 🖥️ Slide 2 de 24 — Introdução  [1:00]

Uma agência de tráfego pago gasta quase todo o dinheiro de mídia em duas
plataformas: Meta e Google. Só que cada uma guarda os dados do seu jeito.

Isso cria dois problemas.

O primeiro é **estrutural**: os dados estão separados. Para ver tudo junto,
alguém precisa copiar e consolidar à mão. É lento e dá erro.

O segundo é **semântico**, ou seja, de significado. Duas métricas podem ter
o mesmo nome e medir coisas diferentes. Então só colocar tudo na mesma
tabela não resolve. Pode até piorar, porque parece comparável e não é.

## 🖥️ Slide 3 de 24 — Problema de pesquisa  [1:40]

A pergunta do trabalho é: *como juntar essas métricas de forma automática
e confiável, sem esconder que elas significam coisas diferentes?*

A hipótese é que uma arquitetura bem organizada resolve o problema
estrutural. Mas só resolve o semântico se o significado for tratado desde o
começo do projeto, e não remendado depois.

## 🖥️ Slide 4 de 24 — Objetivos  [2:10]

O objetivo geral foi construir esse pipeline: das APIs das plataformas até
um banco pronto para análise.

Os objetivos específicos seguem o caminho do dado: entender a necessidade
da agência, extrair, guardar o dado original, organizar, tratar o
significado, automatizar e testar, e por fim mostrar os dados sem expor os
clientes.

## 🖥️ Slide 5 de 24 — Revisão de literatura  [2:30]

A base teórica cobre integração de dados, ETL e ELT, data warehouse,
modelagem dimensional, orquestração e proteção de dados. Os autores estão
no slide; volto a eles na discussão.

## 🖥️ Slide 6 de 24 — Metodologia  [3:00]

É uma pesquisa aplicada: eu construí um software e avaliei se ele funciona
corretamente.

Importante: eu avalio se o **sistema está certo**. Não avalio se as
campanhas foram boas por causa disso ou daquilo.

As ferramentas são Python, PostgreSQL, dbt, Airflow e Docker. O painel é em
Streamlit.

## 🖥️ Slide 7 de 24 — Requisitos  [3:20]

Cada linha dessa tabela é uma necessidade real da agência ligada a uma
solução técnica. Vou mostrar cada uma delas no próximo slide.

## 🖥️ Slide 8 de 24 — Arquitetura ELT  [4:40]

Lendo da esquerda para a direita.

Primeiro, a **extração**: um código em Python busca os dados nas APIs. Cada
arquivo extraído ganha um **manifesto**, que é um recibo: diz de onde veio,
de qual execução e prova que o arquivo não foi alterado.

Depois os dados entram no banco, em três camadas:

- **Bronze** guarda o dado exatamente como veio da API. Nada ali é apagado
  ou alterado.
- **Silver** coloca Meta e Google no mesmo formato.
- **Gold** é a versão final, organizada para análise.

Por que ELT, e não ETL? Porque eu guardo o dado bruto primeiro. Se eu
descobrir um erro numa regra, corrijo e reprocesso, sem buscar tudo de novo
na API.

Em cima disso, o **Airflow** roda tudo sozinho, todo dia às seis da manhã,
pegando os últimos sete dias. Sete dias porque o Meta continua ajustando os
números depois que o dia passa.

E à direita, a **fronteira de exposição**: tudo que sai para fora passa por
pseudonimização. O nome do cliente vira um código, mas os números continuam
reais.

## 🖥️ Slide 9 de 24 — Modelagem dimensional  [5:35]

O modelo segue a mesma hierarquia das plataformas: plataforma, conta,
campanha, conjunto de anúncios e anúncio. Esse formato em cadeia se chama
**Snowflake Schema**.

Cada linha da tabela principal representa **um anúncio em um dia**. Se eu
reprocessar um dia, a linha é substituída, nunca duplicada.

E usei **SCD Tipo 2** para guardar histórico. Na prática: se uma campanha
muda de nome, o sistema guarda o nome antigo e o novo, cada um com a sua
data. Isso importa porque a API sempre devolve só o nome atual — o
histórico só existe porque o pipeline guardou.

## 🖥️ Slide 10 de 24 — Tratamento semântico  [6:35]

Esse é o centro do trabalho: **juntar no mesmo formato não é o mesmo que
ter o mesmo significado.**

Três exemplos rápidos:

- **Conversão**: no Meta, aqui, é um lead. No Google, é um cálculo da
  própria plataforma, que pode até ser fracionado. Por isso um vira CPL e o
  outro vira CPA.
- **Alcance** conta pessoas diferentes. Não dá para somar dois dias, porque
  a mesma pessoa seria contada duas vezes.
- **Vídeo**: o Meta conta a partir de 3 segundos; o Google, a partir de 30.

E uma regra de cálculo: custo é sempre o total gasto dividido pelo total de
resultados. Nunca a média dos custos de cada dia.

## 🖥️ Slide 11 de 24 — Classificação relativa  [7:25]

Para dizer se uma campanha está indo bem, eu não crio uma nota. Comparo ela
só com campanhas parecidas: mesmo cliente e mesmo tipo de custo.

Ordeno os custos e divido em quatro faixas, os **quartis**. O quarto mais
barato é "excelente", o mais caro é "ruim". Usei quartis porque não são
distorcidos por valores extremos.

E se não houver dados suficientes, o sistema diz isso. "Dados
insuficientes" e "não comparável" **não** significam desempenho ruim.

## 🖥️ Slide 12 de 24 — Execução e validação  [8:05]

À esquerda, o fluxo: se o recibo da extração não confere, ou se algum teste
falha, a execução para. Dado errado não chega ao final.

À direita, as formas de verificação. Destaco duas. Se a API trouxer um
campo novo que eu não trato, o sistema **para e avisa**. E a **paridade**
compara os totais com um resultado já aprovado, centavo por centavo, sem
margem de erro.

## 🖥️ Slide 13 de 24 — Resultados: conjunto consolidado  [8:40]

O banco reuniu 11.326 registros de anúncio por dia, em 32 datas: 910
anúncios, 217 campanhas e 65 contas. Dois terços vêm do Google.

Um detalhe: 46 registros têm conversão com casas decimais. Se eu tivesse
arredondado para número inteiro, esse valor teria se perdido.

## 🖥️ Slide 14 de 24 — Resultados: histórico preservado  [9:10]

Onze itens mudaram de nome durante a coleta. Sem o histórico, cada mudança
apagaria o nome anterior, e os números antigos apareceriam com um nome que
nem existia na época.

O limite: só tenho histórico a partir do dia em que comecei a coletar.

## 🖥️ Slide 15 de 24 — Resultados: limites semânticos  [9:40]

Três provas de que juntar não é igualar. Menos da metade dos registros do
Meta traz o "Result", e o tipo dele muda conforme a campanha. Vídeos: quase
500 mil no Meta contra 16 mil no Google, medidos de jeitos diferentes. E
três métricas o Google simplesmente não fornece: isso é falta de dado, não
desempenho zero.

## 🖥️ Slide 16 de 24 — Resultados: classificação relativa  [10:05]

De 173 campanhas, 58 puderam ser classificadas. Nos anúncios, cerca de 10%.

✂️ *Se atrasado, pare aqui e avance.*

Esse número baixo é proposital: o método prefere dizer "não sei" a dar uma
nota sem base.

## 🖥️ Slide 17 de 24 — Resultados: verificação do artefato  [10:35]

Para fechar: são quase 1.100 testes automáticos, entre dbt e Python. Zero
diferença na paridade. E o arquivo que sai para fora tem 24 colunas, sem
nenhum nome real nem identificador de cliente.

E a soma por plataforma bate com o total geral: nenhum número foi
duplicado no caminho.

## 🖥️ Slide 18 de 24 — Demonstração  [12:20]

*(trocar para o navegador — abas abertas antes da apresentação)*

**🖥️ Na tela: Airflow.** Aqui está a última execução completa. Cada caixa é
uma etapa: extração do Meta e do Google, carga e transformação. Se uma
etapa falha, só ela é refeita.

**🖥️ Na tela: painel Streamlit.** Este é o painel. Ele só lê o arquivo
pseudonimizado, não tem acesso ao banco. Os clientes aparecem como código,
mas os números são os reais. Aqui está a classificação, com os casos sem
dados aparecendo como tal.

*(voltar aos slides)*

## 🖥️ Slide 19 de 24 — Discussão dos resultados  [13:00]

Os resultados conversam com a literatura em quatro pontos. Um: juntar não é
igualar, como dizem Menolli e Ribeiro. Dois: guardar o dado bruto permitiu
reprocessar sem chamar a API de novo, como defendem Hübner e Reis e
Housley.

✂️ *Se atrasado, resuma os pontos 3 e 4 numa frase.*

Três: o histórico funciona, mas só a partir da primeira coleta. Quatro: a
pseudonimização reduz o risco, mas não é anonimização total, como alerta
Pavão.

## 🖥️ Slide 20 de 24 — Conclusão  [13:30]

O objetivo foi atingido: o pipeline está funcionando e os números batem.

O problema estrutural foi resolvido: o que era feito à mão agora é
automático e verificável. Já o problema de significado não se resolve só
com arquitetura.

A contribuição do trabalho é essa: deixar a diferença visível. Não somar o
que não pode ser somado, e mostrar a falta de dado como falta de dado.

## 🖥️ Slide 21 de 24 — Limitações e trabalhos futuros  [13:50]

As principais limitações são o período curto, de 32 datas, e não ter
testado com os usuários da agência. Os próximos passos são coletar por mais
tempo, medir quanto o Meta ajusta os números depois, e avaliar o sistema
com a equipe.

## 🖥️ Slide 24 de 24 — Obrigado  [14:00]

*(pular slides 22 e 23)*

Obrigado. Fico à disposição da banca.

---

## Notas de preparação

- **Demo é o maior risco de tempo.** Abrir Airflow e Streamlit antes de
  começar, nas abas certas. Ter screenshots de reserva — não consertar ao
  vivo.
- **Ensaiar com cronômetro** e anotar onde caiu cada marco da tabela do
  topo. Os cortes ✂️ economizam ~40 s.
- **Não ler o slide.** Os números estão na tela; a fala explica o que eles
  significam.
- **Frase-âncora** se perder o fio: *"juntar no mesmo formato não é o mesmo
  que ter o mesmo significado."*

## Cola de termos (se a banca pedir definição)

| Termo | Em uma frase |
|---|---|
| ELT | Extrai, carrega bruto no banco e só depois transforma. |
| Bronze / Silver / Gold | Dado bruto / dado padronizado / dado pronto para análise. |
| Manifesto | Recibo de cada extração: origem, execução e hash que prova que o arquivo não mudou. |
| Grão | O que uma linha da tabela representa: um anúncio em um dia. |
| Snowflake Schema | Tabelas de descrição ligadas em cadeia, como a hierarquia das plataformas. |
| SCD Tipo 2 | Guarda cada versão de um nome com a data em que valeu. |
| Paridade | Comparar os totais com um resultado aprovado, sem margem de erro. |
| HMAC / pseudonimização | Troca o nome por um código fixo, gerado com chave secreta. |
| Quartis | Divisão dos valores ordenados em quatro faixas iguais. |
