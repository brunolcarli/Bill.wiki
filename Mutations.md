Mutations são operações enviadas à API para realizar **procedimentos de escrita**, ou seja, envia-se uma mutation quando se possui o interesse de criar, atualizar ou excluir objetos.


# Mutations disponíveis

As seguintes mutations estão atualmente disponíveis no serviço:

- [createLeague](#createLeague)
- [createTrainer](#createTrainer)
- [createLeader](#createLeader)
- [leagueRegistration](#leagueRegistration)
- [leaderRegistration](#leaderRegistration)
- [battleRegistration](#battleRegistration)
- [autoCreateBadges](#autoCreateBadges)
- [addBadgeToTrainer](#addBadgeToTrainer)

## createLeague

Esta operação cria uma novo objeto do tipo **Liga**.

**Inputs**:

- `reference`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Campo que informa uma referência ou nome que identifique a liga.

- `startDate`:
    + Tipo: `Date`
    + Obrigatório: `False`
    + Descrição:
        - Campo que informa a data de início da liga no formato "AAAA-MM-DD"

- `endDate`:
    + Tipo: `Date`
    + Obrigatório: `False`
    + Descrição:
        - Campo que informa a data de término da liga no formato "AAAA-MM-DD"

- `description`:
    + Tipo: `Text`
    + Obrigatório: `False`
    + Descrição:
        - Campo que de texto para informar uma descrição mais detalhada a respeito desta liga.


Exemplo de requisição:

```js
mutation{
  createLeague(input: {
    reference: "Liga 2020"
    startDate: "2020-03-01"
    endDate: "2020-12-01"
    description: "Temporada Sword and Shield"
  }){
    league{
      id
      reference
      startDate
      endDate
    }
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "createLeague": {
      "league": {
        "id": "TGVhZ3VlVHlwZToy",
        "reference": "Liga 2020",
        "startDate": "2020-03-01",
        "endDate": "2020-12-01"
      }
    }
  }
}
```