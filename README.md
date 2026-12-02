# Análise de Corridas de Táxi de Nova York: quando e onde o tempo rende
Análise Completa de Dados — NYC Taxi 🚕do dado bruto ao Dashboard, com recomendações de negócio.
Sobre o projeto

Este projeto analisa corridas de táxi amarelo de Nova York publicadas pela NYC TLC (a comissão de táxis da cidade). A base completa tem 3.837.248 corridas. A limpeza (Step 1) foi feita sobre toda a base e deixou 3.646.729 corridas válidas.
A análise (Step 2) e o dashboard (Step 3) usam uma amostra legível de 80.000 corridas, com colunas em português, valores em US$ e unidades escritas por extenso. Essa amostra cobre um único dia: segunda-feira, 01/06/2026. Por isso, o projeto não afirma nada sobre dia útil vs fim de semana nem sobre sazonalidade.
O foco é análise: entender o que os dados dizem, testar se cada conclusão resiste a controles e transformar o resultado em recomendações práticas, deixando explícito o que os dados não permitem concluir.
Objetivo

Responder, com dados, à pergunta central: onde e quando uma corrida de táxi em Nova York realmente compensa, e o que a gorjeta revela sobre o comportamento do passageiro?
Para isso, o projeto:

1. Limpa a base com regras explicadas e sem inventar dados onde a fonte não informou.
2. Descreve a base (tamanho, período, distribuições) e diagnostica por que os números são como são.
3. Testa cada achado com controles, para separar efeito real de efeito de composição.
4. Entrega um dashboard e recomendações priorizadas, com nível de confiança e limitações.

Créditos
([preencher](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page))

Tecnologias
(Python, Excel, Power BI)

Perguntas de negócio
#	Pergunta                                        Resposta Curta
1	Em que horário o tempo do motorista rende mais?	De madrugada: ~US$ 108 por hora ocupada, contra ~US$ 64 entre 10h e 15h.
2	Quanto o trânsito custa?	A mesma corrida de 1 a 3 mi leva ~1,9× mais tempo ao meio-dia e rende 29% menos por minuto.
3	Os aeroportos pesam e compensam?	São 12,9% das corridas e 33% do valor, mas parte da vantagem vem de serem corridas longas.
4	O que explica a gorjeta?	Só existe no cartão e o percentual cai com a distância (32% para 23%).
5	Quanto do valor pago é corrida e quanto é taxa?	64% é tarifa; as taxas fixas equivalem a 55% da tarifa nas corridas de até 1 mi.
6	A demanda está onde se rende mais?	Não: as zonas mais cheias rendem menos por minuto que JFK e LaGuardia.
7	Os dados são confiáveis para decidir?	Em geral sim, com cuidados: a coluna Total subestima o valor do dia em 1,8%.
