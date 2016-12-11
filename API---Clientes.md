> GET /api/Clientes

Pega uma listinha com todos os clientes.
Exemplo de resposta:
```json
// http://localhost:59512/api/Clientes

[
  {
    "id": 1,
    "cpf": "78918506317",
    "nome": "Josias Prado",
    "dataAdesao": "2013-01-12T00:00:00",
    "_statusCliente": 1
  },
  {
    "id": 2,
    "cpf": "46965801050",
    "nome": "Jair Pinguim",
    "dataAdesao": "2014-11-12T00:00:00",
    "_statusCliente": 0
  },
  {
    "id": 3,
    "cpf": "64681206598",
    "nome": "Elias Batman",
    "dataAdesao": "2010-10-09T00:00:00",
    "_statusCliente": 1
  }
]
```

***
> GET /api/Clientes/{id}

Devolve informações sobre um cliente específico.
Exemplo de resposta:
```json
// http://localhost:59512/api/Clientes/1

{
  "id": 1,
  "cpf": "78918506317",
  "nome": "Josias Prado",
  "dataAdesao": "2013-01-12T00:00:00",
  "_statusCliente": 1
}
```
