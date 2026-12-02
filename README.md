# Análise de Corridas de Táxi de Nova York: quando e onde o tempo rende
Análise Completa de Dados — NYC Taxi 🚕do dado bruto ao Dashboard, com recomendações de negócio.

# Sobre o projeto
Este projeto analisa corridas de táxi amarelo de Nova York publicadas pela NYC TLC (a comissão de táxis da cidade). A base completa tem 3.837.248 corridas. A limpeza (Step 1) foi feita sobre toda a base e deixou 3.646.729 corridas válidas.
A análise (Step 2) e o dashboard (Step 3) usam uma amostra legível de 80.000 corridas, com colunas em português, valores em US$ e unidades escritas por extenso. Essa amostra cobre um único dia: segunda-feira, 01/06/2026. Por isso, o projeto não afirma nada sobre dia útil vs fim de semana nem sobre sazonalidade.
O foco é análise: entender o que os dados dizem, testar se cada conclusão resiste a controles e transformar o resultado em recomendações práticas, deixando explícito o que os dados não permitem concluir.

# Objetivo
Responder, com dados, à pergunta central: onde e quando uma corrida de táxi em Nova York realmente compensa, e o que a gorjeta revela sobre o comportamento do passageiro?
Para isso, o projeto:

1. Limpa a base com regras explicadas e sem inventar dados onde a fonte não informou.
2. Descreve a base (tamanho, período, distribuições) e diagnostica por que os números são como são.
3. Testa cada achado com controles, para separar efeito real de efeito de composição.
4. Entrega um dashboard e recomendações priorizadas, com nível de confiança e limitações.

Créditos
([Website](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page))

Tecnologias
(Python, Excel, Power BI)

Perguntas de negócio
#	Pergunta 
1	Em que horário o tempo do motorista rende mais?	
2	Quanto o trânsito custa?	
3	Os aeroportos pesam e compensam?	
4	O que explica a gorjeta?	
5	Quanto do valor pago é corrida e quanto é taxa?	
6	A demanda está onde se rende mais?	
7	Os dados são confiáveis para decidir?	

# Step 1: Limpeza dos dados
Nesta etapa, carreguei a base bruta e apliquei regras de qualidade antes de qualquer análise. O objetivo foi uma base confiável para volume, tarifa, tempo e gorjeta, e não "encolher" o dataset à força.
      Antes       Depois
Linhas 3.837.248	3.646.729
Colunas 21	      +1(duração)
Idioma e formato	inglês, valores "crus"	regras de qualidade aplicadas
Linhas removidas		190.519 (~5%)




