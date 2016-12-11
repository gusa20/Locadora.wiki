> GET /api/Filmes

Pega uma listinha com todos os filmes.
Exemplo de resposta:
```json
// http://localhost:59512/api/Filmes
[
  {
    "id": 1,
    "nome": "A sarrada mais triste de MC Gorilla",
    "dataEstreia": "2016-01-12T00:00:00",
    "numPremios": 3,
    "_genero": 0,
    "estudioId": 1,
    "diretorId": 1
  },
  {
    "id": 2,
    "nome": "O AMV mais triste do fofao",

    "dataEstreia": "2015-01-06T00:00:00",
    "numPremios": 5,
    "_genero": 1,
    "estudioId": 1,
    "diretorId": 1
  }
]
```

***
> GET /api/Filmes/{id}

Devolve informações sobre um filme específico.
Exemplo de resposta:
```json
// http://localhost:59512/api/Filmes/1

{
  "id": 1,
  "nome": "A sarrada mais triste de MC Gorilla",
  "dataEstreia": "2016-01-12T00:00:00",
  "numPremios": 3,
  "_genero": 0,
  "estudioId": 1,
  "diretorId": 1
}
```
