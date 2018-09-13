Artigo Consumo API
https://medium.com/@mohamedraja_77/create-your-first-api-call-in-flutter-a04d023ebd50

Status do mercado
GET https://api.cartolafc.globo.com/mercado/status

Lista dos jogadores mais escalados
GET https://api.cartolafc.globo.com/mercado/destaques

Lista de patrocinadores
GET https://api.cartolafc.globo.com/patrocinadores

Lista das rodadas do campeonato (1 até 38)
GET https://api.cartolafc.globo.com/rodadas

Próximas partidas do campeonato
GET https://api.cartolafc.globo.com/partidas

Lista de clubes
GET https://api.cartolafc.globo.com/clubes

Lista de todos os jogadores (retorna todas as informações)
GET https://api.cartolafc.globo.com/atletas/mercado

Pontuação da rodada em andamento
GET https://api.cartolafc.globo.com/atletas/pontuados

Time que mais pontuou na rodada anterior
GET https://api.cartolafc.globo.com/pos-rodada/destaques

Busca geral de times, vai retornar info do time e o slug
GET https://api.cartolafc.globo.com/times&q=<nome-do-time>

Busca informações de um time específico, usar o slug do time.
GET https://api.cartolafc.globo.com/time/<slug-do-time>

Busca geral de ligas, para consultar uma liga específica é necessário token
GET https://api.cartolafc.globo.com/ligas&q=<nome-da-liga>

Lista os esquemas táticos (4-3-3) etc...
GET https://api.cartolafc.globo.com/esquemashttps://api.cartolafc.globo.com/esquemas