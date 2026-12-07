# Análise de Corridas de Táxi de Nova York: quando e onde o tempo rende
 
Análise Completa de Dados — NYC Taxi 🚕, do dado bruto ao dashboard, com recomendações de negócio.
 
## Sumário
 
* [Sobre o projeto](#sobre-o-projeto)
* [Principais achados](#principais-achados)
* [Objetivo](#objetivo)
* [Créditos](#créditos)
* [Tecnologias](#tecnologias)
* [Perguntas de negócio](#perguntas-de-negócio)
* [Passo a passo](#passo-a-passo)
  * [Etapa 1: Limpeza dos dados](#etapa-1-limpeza-dos-dados)
    * [1.1 Diagnóstico antes de limpar](#11-diagnóstico-antes-de-limpar)
    * [1.2 Regras aplicadas](#12-regras-aplicadas)
    * [1.3 Resultado: como ficou a base limpa](#13-resultado-como-ficou-a-base-limpa)
  * [Etapa 2: Análise exploratória (descritiva e diagnóstica)](#etapa-2-análise-exploratória-descritiva-e-diagnóstica)
    * [2.1 Carga e conversão de tipos](#21-carga-e-conversão-de-tipos)
    * [2.2 Análise descritiva](#22-análise-descritiva)
    * [2.3 Análise diagnóstica](#23-análise-diagnóstica)
    * [2.4 Controles adicionais](#24-controles-adicionais-testando-se-os-achados-resistem)
    * [2.5 Resumo da análise](#25-resumo-da-análise)
  * [Etapa 3: Dashboard e recomendações](#etapa-3-dashboard-e-recomendações)
    * [3.1 O dashboard](#31-o-dashboard)
    * [3.2 Recomendações: o que fazer](#32-recomendações-o-que-fazer)
    * [3.3 O que NÃO fazer agora](#33-o-que-não-fazer-agora)
    * [3.4 Limitações](#34-limitações)
    * [3.5 O que eu faria com mais tempo](#35-o-que-eu-faria-com-mais-tempo)
 
## Sobre o projeto
 
Este projeto analisa corridas de táxi amarelo de Nova York publicadas pela NYC TLC (a comissão de táxis da cidade). A base completa tem 3.837.248 corridas, referentes a **[período da base completa, ex.: junho/2026]**. A **limpeza (Etapa 1)** foi feita sobre toda a base e deixou 3.646.729 corridas válidas.
 
A **análise (Etapa 2) e o dashboard (Etapa 3)** usam uma **amostra legível de 80.000 corridas**, com colunas em português, valores em US$ e unidades escritas por extenso. Optei por ela porque **[motivo, ex.: é a versão já formatada que tenho disponível / facilita a leitura e o uso no dashboard]**. Não sei como a amostra foi selecionada, e ela cobre **um único dia: segunda-feira, 01/06/2026**. Por isso, o projeto não afirma nada sobre dia útil vs fim de semana nem sobre sazonalidade.
 
O foco é **análise**: entender o que os dados dizem, testar se cada conclusão resiste a controles e transformar o resultado em recomendações práticas, deixando explícito o que os dados não permitem concluir.
 
## Principais achados
 
* **O trânsito muda o jogo.** Na mesma corrida de 1 a 3 mi, o ganho por minuto cai 29% ao meio-dia, enquanto o passageiro paga 47% mais por milha.
* **Receita total não é rendimento.** As horas com mais receita (17h e 18h) não são as horas em que o tempo rende mais.
* **Aeroportos:** 12,9% das corridas e 33% do valor, mas parte da vantagem vem de serem corridas longas.
* **Gorjeta** só é registrada no cartão, e o percentual cai com a distância (de ~32% para ~23%).
* **Qualidade dos dados:** a coluna `Total` subestima o valor do dia em 1,8%, e a análise cobre apenas **um dia** (sem conclusões sobre sazonalidade ou fim de semana).
 
## Objetivo
 
Responder, com dados, à pergunta central: **onde e quando uma corrida de táxi em Nova York realmente compensa, e o que a gorjeta revela sobre o comportamento do passageiro?**
 
Para isso, o projeto:
 
1. Limpa a base com regras explicadas e sem inventar dados onde a fonte não informou.
2. Descreve a base (tamanho, período, distribuições) e diagnostica por que os números são como são.
3. Testa cada achado com controles, para separar efeito real de efeito de composição.
4. Entrega um dashboard e recomendações priorizadas, com nível de confiança e limitações.
 
## Créditos
 
Dados: NYC TLC Trip Record Data, publicados pela Comissão de Táxis e Limusines de Nova York: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
 
## Tecnologias
 
Python, Excel e Power BI.
 
## Perguntas de negócio
 
| # | Pergunta | Resposta curta |
|---|---|---|
| 1 | Em que horário o tempo do motorista rende mais? | De madrugada: ~US$ 108 por hora ocupada, contra ~US$ 64 entre 10h e 15h, para a mesma corrida de 1 a 3 mi e sem contar tempo ocioso. |
| 2 | Quanto o trânsito custa? | A mesma corrida de 1 a 3 mi leva ~1,9× mais tempo ao meio-dia e rende 29% menos por minuto. |
| 3 | Os aeroportos pesam e compensam? | São 12,9% das corridas e 33% do valor, mas parte da vantagem vem de serem corridas longas. |
| 4 | O que explica a gorjeta? | Só existe no cartão e o percentual cai com a distância (32% para 23%). |
| 5 | Quanto do valor pago é corrida e quanto é taxa? | 64% é tarifa; as taxas fixas equivalem a 55% da tarifa nas corridas de até 1 mi. |
| 6 | A demanda está onde se rende mais? | Não: as zonas mais cheias rendem menos por minuto que JFK e LaGuardia. |
| 7 | Os dados são confiáveis para decidir? | Em geral sim, com cuidados: a coluna `Total` subestima o valor do dia em 1,8%. |
 
---
 
## Passo a passo
 
### Etapa 1: Limpeza dos dados
 
Nesta etapa, carreguei a base bruta e apliquei regras de qualidade antes de qualquer análise. O objetivo foi uma base confiável para volume, tarifa, tempo e gorjeta, e não "encolher" o dataset à força.
 
Link do script de limpeza: **[adicionar link do script/notebook de limpeza]**
 
| | Antes | Depois |
|---|---|---|
| Linhas | 3.837.248 | 3.646.729 |
| Colunas | 21 | +1 (duração) |
| Idioma e formato | inglês, valores "crus" | regras de qualidade aplicadas |
| Linhas removidas | | 190.519 (~5%) |
 
> Na versão legível em português (amostra), também removi a coluna `request_source`, quase toda vazia, por isso o número de colunas difere entre as versões.
 
**O que mudou, em uma frase:** tirei corridas inválidas (tarifa negativa, distância zero, tempo absurdo, duplicatas) e não inventei dado onde a fonte não informou (por exemplo, passageiros nulos).
 
**Por que isso importa:** com ~5% a menos de linhas, a base continua grande o bastante para análise, mas média, mediana e volume de corridas deixam de ser puxados por erro de sistema, estorno ou GPS quebrado.
 
#### 1.1 Diagnóstico antes de limpar
 
Limpar sem medir o problema é chute. O diagnóstico define o que cortar e o que manter.
 
| Problema | Quantidade (aprox.) | Interpretação |
|---|---|---|
| `passenger_count` nulo | 1.013.500 (~26%) | Campo muitas vezes vazio; a corrida ainda pode ser válida |
| `RatecodeID` nulo | ~mesmo volume | Mesmo padrão |
| `request_source` nulo | 2.824.068 (~74%) | Quase inútil para análise |
| Tarifa (`fare`) negativa | 13.648 | Provável estorno ou ajuste |
| Total negativo | 14.312 | Idem |
| Gorjeta negativa | 119 | Valor inválido |
| Distância ≤ 0 | 128.106 | Sem deslocamento registrado |
 
A tabela mostra os principais problemas. Uma mesma corrida pode ter mais de um, por isso as quantidades não somam as 190.519 linhas removidas.
 
#### 1.2 Regras aplicadas
 
**1. Datas e duração da corrida**
* Converti `pickup` e `dropoff` para data e hora de verdade.
* Criei `trip_duration_min` = (desembarque − embarque) em minutos.
 
*Por quê:* sem duração não dá para achar horário invertido (chegada antes da saída), corrida de 10 horas (erro de registro) nem calcular tempo médio ou velocidade.
*Efeito:* nenhuma linha removida ainda; só prepara os filtros seguintes.
 
**2. Remover valores monetários negativos**
*Regra:* `fare`, `total` e `tip` ≥ 0.
*Por quê:* na prática de análise de faturamento, negativo costuma ser estorno ou correção. Deixar isso na base puxa média e total para baixo e mistura operação com ajuste contábil.
*Efeito:* sai o bloco de ~13 a 14 mil tarifas e totais negativos, além das gorjetas inválidas.
 
**3. Distância entre 0 e 100 milhas**
*Regra:* `0 < trip_distance ≤ 100`.
*Por quê:* distância ≤ 0 não tem deslocamento mensurável e distorce qualquer "receita por milha". Acima de 100 mi é extremo demais para táxi amarelo urbano e costuma ser erro de GPS ou odômetro. O teto corta o absurdo e ainda permite viagens longas legítimas (por exemplo, aeroporto).
*Efeito:* remove as ~128 mil corridas com distância zero e os outliers altos.
 
**4. Duração entre 0 e 180 minutos**
*Regra:* `0 < duração < 180`.
*Por quê:* duração ≤ 0 é timestamp inconsistente, e 3 horas ou mais é raro no táxi amarelo e quase sempre falha de registro.
*Efeito:* remove corridas "impossíveis" e melhora qualquer cálculo que use tempo.
 
**5. Teto de tarifa e total**
*Regra:* `fare ≤ 500` e `total ≤ 600` (dólares).
*Por quê:* poucos valores absurdos destroem a média. O teto é de negócio: um limite alto, para não "apertar" corridas caras legítimas.
*Efeito:* poucas linhas, mas alto impacto se fossem mantidas na média.
 
**6. Passageiros: nulo permitido, absurdo não**
*Regra:* `passenger_count` é nulo ou está entre 0 e 6.
*Por quê:* apagar todas as corridas sem essa informação eliminaria ~26% da base, e muitas têm tarifa, distância e tempo válidos. Não preenchi o nulo com média ou mediana, porque seria inventar um dado que a TLC não enviou.
*Efeito:* preserva volume; só sai a contagem absurda (> 6).
 
**7. Duplicatas**
*Regra:* `drop_duplicates()` na linha inteira, além da checagem de chaves de negócio no fluxo.
*Por quê:* a mesma corrida contada duas vezes infla volume e receita.
*Efeito:* pequeno em percentual, mas necessário para a contagem de viagens.
 
**8. Versão legível em português (amostra em CSV)**
* Nomes das colunas em português.
* Dinheiro como `US$ 16,30`, distância como `2,90 mi` e duração como `16,0 min`.
* Tipo de pagamento por extenso (`1` → Cartão de crédito, `2` → Dinheiro, etc.).
* Remoção da coluna "origem da solicitação" (`request_source`), quase toda vazia.
 
#### 1.3 Resultado: como ficou a base limpa
 
| Indicador | Média | Mediana |
|---|---|---|
| Distância | 3,39 mi | 1,90 mi |
| Tarifa (fare) | US$ 21,38 | US$ 15,60 |
| Total | US$ 30,59 | US$ 23,84 |
| Gorjeta | US$ 3,04 | US$ 2,35 |
| Duração | 17,6 min | 14,3 min |
 
A limpeza reduziu a base de 3.837.248 para 3.646.729 linhas (−5%), removendo tarifas negativas, distâncias nulas ou extremas, durações impossíveis e duplicatas, sem imputar valores onde a fonte estava vazia.
 
Base limpa (amostra legível): [`Projeto_passo_a_passo (NY limpa).csv`](Projeto_passo_a_passo%20(NY%20limpa).csv)
 
> As médias e medianas acima são da base completa limpa. Os números da Etapa 2 vêm da amostra de 80.000 corridas de um dia e por isso diferem um pouco.
 
---
 
### Etapa 2: Análise exploratória (descritiva e diagnóstica)
 
Nesta etapa conheci a base antes de responder qualquer pergunta de negócio. São duas partes:
 
* **Descritiva:** *o que* tem nos dados (tamanho, período, distribuições, categorias).
* **Diagnóstica:** *por que* os números são assim (inconsistências, anomalias, o que explica velocidade, receita e gorjeta).
 
Regra que segui: **cada decisão vem com o motivo**, e **não apago dados sem medir o impacto**. Para cada passo descrevo o que fiz, por quê e o que encontrei.
 
Notebook com todo o código: [`EDA_Step2.ipynb`](EDA_Step2.ipynb)
 
#### 2.1 Carga e conversão de tipos
 
**O que fiz:** converti os textos formatados (`US$ 16,30`, `2,90 mi`, `16,0 min`) em números e as datas em formato de data e hora, e criei a coluna `hora` a partir do horário de embarque.
 
**Por quê:** a versão legível foi formatada para leitura em português. Para calcular, preciso de números.
 
#### 2.2 Análise descritiva
 
##### Visão geral: tamanho, nulos, duplicados e período
 
**O que fiz:** conferi o tamanho da base, nulos, duplicados e o intervalo de datas.
 
**Por quê:** o período define o que posso afirmar. Se a base cobre poucos dias, não faz sentido falar de sazonalidade ou de fim de semana.
 
**O que encontrei:** 80.000 corridas, sem nulos e sem duplicados, de **um único dia (segunda-feira, 01/06/2026)**, mais uma corrida de 31/05 às 23h46. Consequência: as perguntas "dia útil vs fim de semana" e sazonalidade saem do projeto e viram limitação.
 
##### Estatísticas e distribuições
 
**O que fiz:** calculei média, mediana, percentis e assimetria de distância, duração, tarifa, gorjeta e total, e plotei os histogramas.
 
**Por quê:** se a média é bem maior que a mediana, há cauda longa (poucas corridas enormes puxando a média), e isso decide se uso média ou mediana depois.
 
![Distribuições de distância, duração e tarifa](img/01_distribuicoes.png)
 
**O que encontrei:** a mediana da distância é **1,65 mi** e a da tarifa **US$ 13,50**, mas o máximo é **81 mi** e **US$ 474**. A distribuição é assimétrica à direita (assimetria ≈ 3). **Decisão:** uso **mediana** para falar de "corrida típica" e **soma ponderada** para falar de receita. Os gráficos foram cortados no percentil 99 apenas para visualização; os dados não foram alterados.
 
##### Variáveis categóricas
 
**O que fiz:** calculei o peso de cada categoria (fornecedor, passageiros, código de tarifa, forma de pagamento).
 
**Por quê:** ver o peso de cada categoria evita tirar conclusão de um grupo minúsculo.
 
**O que encontrei:** 94% das corridas usam tarifa padrão (código 1), 84% têm 1 passageiro, **87% pagam no cartão e 12% em dinheiro**, e o fornecedor 2 responde por 81%. Os códigos 3, 4, 5 e 99 têm poucas corridas, então qualquer conclusão sobre eles exige cuidado.
 
#### 2.3 Análise diagnóstica
 
##### Teste 1: o `Total` fecha com a soma dos componentes?
 
**O que fiz:** somei `Tarifa + Extra + Taxas + Gorjeta + Pedágios` e comparei com a coluna `Total`.
 
**Por quê:** se não fecha, qualquer análise de receita que use `Total` está errada.
 
**O que encontrei:** **18% das corridas** têm `Total` menor que a soma dos componentes, e quase todas são do fornecedor 1 (98% das corridas dele). As diferenças (US$ 2,50 / 3,25 / 5,25 / 2,00) batem com as taxas de congestionamento, CBD e aeroporto: esse fornecedor não as inclui no `Total`. **Decisão:** criei `valor_total` somando os componentes e nunca uso `Total` direto. Assumi que os componentes estão certos e o `Total` errado, o que precisa ser confirmado com o fornecedor.
 
##### Teste 2: a duração é consistente com as datas?
 
**O que fiz:** comparei a `Duracao` com `destino − coleta`.
 
**Por quê:** confirmar que a coluna criada na Etapa 1 está correta.
 
**O que encontrei:** diferença máxima menor que 1 minuto (as datas não têm segundos). A coluna está consistente.
 
##### Teste 3: corridas suspeitas
 
**O que fiz:** **marquei** (flag) em vez de apagar, para medir o impacto. Regras:
 
| Flag | Regra | Por quê |
|---|---|---|
| Distância zero | distância < 0,1 mi | corrida que não saiu do lugar |
| Duração curta | duração < 1 min | cancelada ou erro |
| Tarifa zero | tarifa = 0 | sem cobrança real |
| Velocidade impossível | velocidade > 80 mph | impossível em táxi na cidade |
 
**Por quê:** os tetos da Etapa 1 são amplos de propósito. Aqui verifico o que sobrou.
 
**O que encontrei:** só **~0,5% das corridas (372)** são suspeitas e as médias quase não mudam (tarifa média de US$ 20,37 para US$ 20,27). O que mais ganha com o filtro é a velocidade: havia corridas a mais de 6.000 mph.
 
**O que NÃO removi, e por quê:**
* **Corridas longas e caras** (por exemplo, 75 mi e US$ 474 para fora de NYC, com tarifa negociada): são raras, mas reais. Outlier não é sempre erro.
* **0 passageiros (325 corridas):** campo preenchido pelo motorista; trato como "não informado".
* **Gorjetas muito altas (82 acima de 100% da tarifa no cartão):** não removo da receita; na análise de gorjeta uso a mediana, que não é afetada por elas.
 
##### Teste 4: o volume por hora é confiável?
 
**O que fiz:** contei as corridas por hora de embarque.
 
**Por quê:** antes de comparar horários, preciso saber se todas as horas estão completas.
 
![Corridas por hora de coleta](img/02_corridas_por_hora.png)
 
**O que encontrei:** o volume cai de ~5.300 corridas às 21h para ~1.800 às 22h e apenas 2 às 23h, e a última coleta é às 23:00. Isso parece corte na amostra, não comportamento real da cidade. **Decisão:** nas análises por hora uso só **0h às 21h** (77.825 corridas) e registro 22h e 23h como limitação.
 
##### Diagnóstico A: por que a receita por minuto muda ao longo do dia?
 
**O que fiz:** calculei, por hora, a velocidade mediana, a **tarifa por minuto** e a **tarifa por milha**, usando `soma(tarifa) / soma(minutos)`.
 
**Por quê:** a receita total por hora só reflete quantas corridas houve. Para saber quando o tempo "rende" mais, comparo ganho por minuto e por milha. Uso a média ponderada, e não a média de razões, para que corridas curtas não distorçam.
 
![Velocidade mediana e tarifa por minuto e por milha, por hora](img/03_velocidade_e_tarifa_por_hora.png)
 
**O que encontrei:** a velocidade mediana cai de **15 a 17 mph na madrugada** para **~7 mph ao meio-dia**. A **tarifa por minuto cai de ~US$ 1,80 a 2,00 (madrugada) para ~US$ 1,05 (meio do dia)**, enquanto a **tarifa por milha sobe** de ~US$ 4,5 para ~US$ 6,4. Hipótese: o taxímetro cobra por distância quando o carro anda rápido e por tempo quando está lento (regra a confirmar no site da NYC TLC). Consequência: a hora com mais receita total (17h e 18h) **não é** a hora em que o tempo rende mais.
 
##### Diagnóstico B: o que explica a gorjeta?
 
**O que fiz:** separei por forma de pagamento e, no cartão, calculei a gorjeta como % da tarifa por faixa de distância, passageiros e código de tarifa.
 
**Por quê:** gorjeta é o campo mais fácil de interpretar errado.
 
![Gorjeta por faixa de distância e distribuição do percentual](img/04_gorjeta.png)
 
**O que encontrei:**
* Em **100%** das corridas em dinheiro a gorjeta é US$ 0, e só ~4% das de cartão ficam sem gorjeta. Isso não significa que quem paga em dinheiro não dá gorjeta: ela **não é registrada**. **Decisão:** toda análise de gorjeta usa **apenas cartão**.
* A mediana no cartão é de ~27% da tarifa e **cai com a distância**: ~32% até 1 mi, ~23% acima de 10 mi, embora o valor em dólar suba (de US$ 2,50 para US$ 15).
* O número de passageiros praticamente não muda o percentual (26% a 27%), e tarifas negociadas ou Nassau (códigos 4 e 5) têm gorjeta menor (~20%).
 
##### Diagnóstico C: aeroportos pesam mais do que a quantidade de corridas sugere?
 
**O que fiz:** identifiquei aeroporto pelas zonas 132 (JFK), 138 (LaGuardia) e 1 (Newark) e comparei o % de corridas com o % do valor total.
 
**Por quê:** corridas de aeroporto são poucas e caras. Nos dados, a taxa de aeroporto aparece quase só nas coletas 132 e 138, o que confirma a escolha das zonas.
 
![Aeroporto: % das corridas vs % do valor total](img/05_aeroporto.png)
 
**O que encontrei:** aeroportos são **12,9% das corridas e 33% do valor total**. A tarifa média é **US$ 57** (contra US$ 15 na cidade) e a tarifa por minuto também é maior (~US$ 1,36 vs ~US$ 1,05).
 
##### Diagnóstico D: concentração geográfica
 
**O que fiz:** agrupei as corridas por zona de embarque e calculei a participação de cada uma.
 
**Por quê:** a base não tem latitude e longitude, só IDs de zona (1 a 265). Primeiro vejo se a demanda é concentrada.
 
**O que encontrei:** **10 zonas concentram 46%** das corridas e **20 zonas, 70%**. A zona 237 lidera em número de corridas, mas a 132 (JFK) lidera em **valor** (~US$ 420 mil com cerca de 5 mil corridas). Limitação: sem os nomes das zonas, a análise fica por ID.
 
##### Composição do valor e correlações
 
**O que fiz:** calculei quanto do valor pago é tarifa, gorjeta e taxas, e a correlação de Spearman entre as variáveis numéricas.
 
**Por quê:** saber quanto do valor final é corrida de verdade e quais variáveis andam juntas. Usei Spearman porque a base tem cauda longa.
 
![Matriz de correlação de Spearman](img/06_correlacao.png)
 
**O que encontrei:** só **64%** do valor pago é tarifa, **13%** é gorjeta e **~23%** são taxas e extras (congestionamento 7,4%, extra 5,9%, melhoria 3,2%, pedágios 2,2%, CBD 1,7%, MTA 1,6%, aeroporto 0,7%). A tarifa tem correlação muito forte com a **duração (0,97)** e a **distância (0,92)**. O **número de passageiros quase não se relaciona com nada (≤ 0,09)**.
 
#### 2.4 Controles adicionais: testando se os achados resistem
 
Uma comparação só é justa se eu comparar coisas parecidas. De madrugada as corridas são mais longas (~3 mi) que ao meio-dia (~1,5 mi), então a diferença de velocidade poderia ser só tamanho de corrida e não trânsito. Por isso **controlei** esses fatores antes de concluir.
 
##### Controle 1: a mesma corrida (1 a 3 milhas) em horários diferentes
 
**O que fiz:** fixei a faixa de distância (mediana de 1,6 mi) e comparei duração, tarifa por minuto e tarifa por milha entre os períodos do dia.
 
![A mesma corrida de 1 a 3 mi por período do dia](img/07_mesma_corrida_por_periodo.png)
 
**O que encontrei:** a duração vai de **7,8 min (0h às 5h)** para **14,6 min (10h às 15h)**, **~1,9× mais tempo** pela mesma distância. O passageiro paga **47% a mais por milha** (US$ 6,20 para US$ 9,11), mas o ganho **por minuto cai 29%** (US$ 1,33 para US$ 0,95). Em **US$ por hora ocupada**: ~US$ 108 (0h às 5h) contra ~US$ 64 (10h às 15h). O efeito do trânsito resiste ao controle. Para dimensionar o peso desse período: 10h às 15h concentra **37%** das corridas de 0h às 21h.
 
##### Controle 2: aeroporto vs cidade, no mesmo horário e com corridas longas
 
**O que fiz:** comparei a tarifa por minuto de aeroporto e cidade em cada período, e depois só entre corridas de 10 mi ou mais.
 
**Por quê:** corridas de aeroporto são longas. A vantagem pode ser do aeroporto ou só de ser corrida longa.
 
![US$ por minuto: aeroporto vs cidade, por período](img/08_aeroporto_por_periodo.png)
 
**O que encontrei:** em **todos** os períodos o aeroporto rende mais por minuto (de **1,1× a 1,6×** a cidade, mais na madrugada e à noite). Porém, entre corridas longas (10 mi ou mais), as que **não** são de aeroporto rendem igual ou mais (US$ 1,47 vs US$ 1,35 por minuto). Boa parte da vantagem vem de **ser corrida longa**. Ressalva: são só 581 corridas longas fora de aeroporto.
 
##### Controle 3: o peso das taxas fixas depende do tamanho da corrida?
 
**O que fiz:** somei as taxas fixas (MTA, melhoria, congestionamento, CBD e aeroporto) e calculei o percentual sobre a tarifa por faixa de distância.
 
**Por quê:** valor fixo pesa mais em corrida barata.
 
![Taxas fixas como percentual da tarifa, por distância](img/09_taxas_por_distancia.png)
 
**O que encontrei:** as taxas custam ~US$ 4,4 a 5,1 por corrida em qualquer faixa, mas equivalem a **55% da tarifa nas corridas de até 1 mi** e a só **7,6% nas de mais de 10 mi**.
 
##### Controle 4: onde há mais demanda é onde rende mais?
 
**O que fiz:** calculei a correlação entre o volume de cada zona e a tarifa por minuto, só com zonas de 100 corridas ou mais (54 zonas).
 
**Por quê:** se zonas movimentadas também rendessem mais, um único ranking bastaria. O mínimo de corridas evita concluir com amostra minúscula.
 
**O que encontrei:** a correlação é levemente **negativa (−0,17; −0,30 sem aeroportos)**. As zonas mais movimentadas (237, 236, 161, 162) rendem ~US$ 1,06 a 1,10 por minuto, enquanto JFK e LaGuardia rendem US$ 1,36 e 1,28. A zona 186 é a que menos rende (US$ 0,97). Evidência moderada: 54 zonas e 1 dia.
 
##### Controle 5: quanto o erro do `Total` custa em dinheiro?
 
**O que encontrei:** usar `Total` direto **subestimaria o valor do dia em ~US$ 45,6 mil (1,8%)**. É pouco, mas é um viés sistemático, concentrado em um fornecedor, e distorce qualquer comparação entre fornecedores.
 
#### 2.5 Resumo da análise
 
| # | Descoberta | Decisão |
|---|---|---|
| 1 | A base cobre 1 dia (segunda, 01/06/2026) | Tirar "dia útil vs fim de semana" e sazonalidade; registrar como limitação |
| 2 | Cauda longa em distância e tarifa | Usar mediana e médias ponderadas |
| 3 | `Total` não inclui taxas no fornecedor 1 (18% das linhas) | Criar `valor_total` somando os componentes |
| 4 | ~0,5% de corridas suspeitas | Flag e medição de impacto, sem apagar outliers legítimos |
| 5 | Horas 22 e 23 incompletas | Análise por hora só de 0h às 21h |
| 6 | Gorjeta só existe no cartão | Análise de gorjeta só com cartão |
| 7 | Trânsito reduz US$/min e aumenta US$/milha | Achado central, confirmado com controle |
| 8 | Aeroporto = 13% das corridas e 33% do valor, em parte por serem corridas longas | Recomendar com ressalva |
| 9 | Taxas fixas = 55% da tarifa em corridas de até 1 mi | Insight de preço e comunicação |
 
---
 
### Etapa 3: Dashboard e recomendações
 
#### 3.1 O dashboard
 
Transformei os achados em um painel interativo de página única. O gráfico principal fica no canto superior esquerdo: **corridas por hora (barras) e ganho em US$ por minuto (linha)**, que mostra o ganho caindo justamente nas horas de mais corridas. Ao lado, quatro indicadores (corridas, valor total, US$ por hora ocupada e gorjeta mediana) que respondem ao **filtro por período do dia**. Abaixo, o mapa de zonas, a mesma corrida de 1 a 3 mi por período, aeroporto vs cidade, gorjeta por distância e taxas por distância.
 
![Dashboard](img/10_dashboard.png)
 
Arquivo: [`dashboard_ny_taxi.html`](dashboard_ny_taxi.html) · **[Ver dashboard ao vivo](https://SEU-USUARIO.github.io/NOME-DO-REPO/dashboard_ny_taxi.html)**
 
Decisões de design:
* Só 0h às 21h, porque 22h e 23h estão incompletas.
* O **mapa é um esquema**, não um mapa real: a base só tem o ID da zona. As 8 zonas mais cheias aparecem em posições aproximadas sobre o contorno de Manhattan, e os aeroportos à parte. Os nomes das zonas devem ser confirmados na tabela oficial `taxi_zone_lookup` da TLC.
 
#### 3.2 Recomendações: o que fazer
 
Escritas para um gestor de operações de frota. A coluna de confiança diz o quanto os dados sustentam cada uma.
 
| # | Recomendo | Porque os dados mostram | Confiança | Como validar |
|---|---|---|---|---|
| 1 | Medir produtividade em **US$ por minuto** (ou por hora ocupada), não só receita total ou US$/milha | A mesma corrida rende 29% menos por minuto ao meio-dia, enquanto o passageiro paga 47% mais por milha | Média-alta | Repetir com vários dias |
| 2 | Testar um **incentivo por tempo em trânsito** entre 10h e 15h | Esse período concentra 37% das corridas e tem o pior rendimento (~US$ 64 por hora ocupada) | Média (hipótese) | Piloto com grupo de controle |
| 3 | Priorizar a **cobertura de JFK e LaGuardia**, de madrugada e das 19h às 21h | 13% das corridas, 33% do valor e até 1,6× o rendimento da cidade nesses períodos | Média | Medir o tempo de espera na fila do aeroporto |
| 4 | Não alocar a frota por um **único ranking de zonas**: separar "zonas de volume" de "zonas de rendimento" | Volume e US$ por minuto têm correlação levemente negativa | Média-baixa | Mais dias e nomes de zona |
| 5 | Mostrar o **preço total esperado**, com taxas, em corridas curtas | Taxas fixas equivalem a 55% da tarifa até 1 mi | Média (efeito no cliente não medido) | Cruzar com cancelamentos |
| 6 | **Não avaliar motoristas pela gorjeta** sem filtrar cartão e distância | Em dinheiro é sempre zero e o percentual cai de 32% para 23% com a distância | Alta | Comparar gorjeta só entre corridas de cartão, por faixa de distância |
| 7 | **Padronizar a receita** como soma dos componentes e auditar o `Total` do fornecedor 1 | Erro de ~US$ 45,6 mil (1,8%) concentrado em 98% das corridas dele | Alta | Confirmar com o fornecedor |
 
#### 3.3 O que NÃO fazer agora
 
* **Não extrapolar um dia** para a semana ou o ano (por exemplo, "receita anual = dia × 365").
* **Não usar `Total` direto**, média de razões nem as horas 22h e 23h.
* **Não remover corridas longas** só por serem outliers: são raras, mas reais.
* **Não afirmar que "quem paga em dinheiro não dá gorjeta"**: ela só não é registrada.
* **Não mandar toda a frota para o aeroporto** sem dado de tempo de espera, já que parte da vantagem vem de serem corridas longas.
* **Não usar o número de passageiros** para explicar receita (correlação ≤ 0,09).
* **Não tratar o trânsito como causa provada**: é a explicação mais provável, mas o estudo é observacional.
* **Não usar ranking de zonas por ID** sem nomes e sem um mínimo de corridas.
 
#### 3.4 Limitações
 
1. **Um dia só** (segunda-feira): sem fim de semana, sazonalidade ou tendência. Não sei como a amostra foi cortada e as horas 22h e 23h estão incompletas.
2. **Sem tempo ocioso:** US$ por minuto é por minuto *pago*, não por hora trabalhada. A recomendação de madrugada vale como hipótese, pois pode haver mais espera entre corridas.
3. **Sem custos** (combustível, comissão, aluguel) e sem saber o que é receita do motorista. Tratei a `Tarifa` como "receita da corrida".
4. **Estudo observacional:** mostra associação, não causa.
5. **Zonas sem nome**, sem clima e sem eventos.
6. Assumi que os componentes do valor estão certos e o `Total` errado. Não tenho como auditar qual dos dois está certo.
 
#### 3.5 O que eu faria com mais tempo
 
1. Um mês ou mais de dados, para comparar dia útil e fim de semana, ver tendência e calcular **intervalos de confiança** nos principais achados.
2. Juntar a tabela oficial `taxi_zone_lookup` (nomes e boroughs), clima e feriados, e fazer um **mapa real** com o arquivo de formas das zonas.
3. Estimar o **tempo ocioso** (exigiria ID de motorista ou veículo) para chegar a US$ por hora trabalhada.
4. Um **modelo** que controle hora, distância e zona ao mesmo tempo para tarifa por minuto e gorjeta.
5. Confirmar a regra de tarifa com a TLC e o `Total` com o fornecedor 1.
 
