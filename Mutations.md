<!-- ############################################################################# -->
<!--                                 Header                                        -->
<!-- ############################################################################# -->


Mutations são operações enviadas à API para realizar **procedimentos de escrita**, ou seja, envia-se uma mutation quando se possui o interesse de criar, atualizar ou excluir objetos.


<!-- ############################################################################# -->
<!--                                 Index                                         -->
<!-- ############################################################################# -->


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


<!-- ############################################################################# -->
<!--                                 Create League                                 -->
<!-- ############################################################################# -->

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

<!-- ############################################################################# -->
<!--                                 Create Trainer                                
<!-- ############################################################################# -->


## createTrainer

Cria um novo objeto do tipo **Treinador**.

**Inputs**:

- `name`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Referente ao nome do jogador, treinador, usuário...

Exemplo de requisição:

```js
mutation{
  createTrainer(input:{
    name: "Red"
  }){
    trainer{
      id
      name
      joinDate
      battleCounter
      badgeCounter
      leaguesCounter
      winPercentage
      loosePercentage
    }
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "createTrainer": {
      "trainer": {
        "id": "VHJhaW5lclR5cGU6MQ==",
        "name": "Red",
        "joinDate": "2020-01-25T03:10:48.106627+00:00",
        "battleCounter": 0,
        "badgeCounter": 0,
        "leaguesCounter": 0,
        "winPercentage": 0,
        "loosePercentage": 0
      }
    }
  }
}
```

### Detalhes adicionais:

Ao criar um novo Treinador, sua data de registro será a data e hora de criação do objeto no banco de dados, além do mais, este começará com seus stats inicializados em zero, dentre eles:

- `battleCounter` : Valor que representa o número total de batalhas disputadas pelo jogador em todas as ligas que este tenha participado;
- `badgeCounter` : Valor que representa o número total de insígnias que o jogador tenha conquistado ao longo de todas as ligas que este tenha participado;
- `leagueCounter`: Valor que representa o número total de ligas que o jogador tenha sido registrado;
- `winPercentage`: Número real indicando a porcentagem de vitórias do jogador sobre todas as batalhas que tenha disputado em todas as ligas que tenha participado;
- `loosePercentage`: Número real indicando a porcentagem de derrotas do jogador sobre todas as batalhas que tenha disputado em todas as ligas que tenha participado;


<!-- ############################################################################# -->
<!--                                 Create Leader                                
<!-- ############################################################################# -->






<!-- ############################################################################# -->
<!--                                 League Register                              
<!-- ############################################################################# -->




<!-- ############################################################################# -->
<!--                                 Leader Register                                
<!-- ############################################################################# -->



<!-- ############################################################################# -->
<!--                                 Battle Register
<!-- ############################################################################# -->



<!-- ############################################################################# -->
<!--                                 Auto create Badges                                
<!-- ############################################################################# -->



<!-- ############################################################################# -->
<!--                                 Add Badge to trainer                                
<!-- ############################################################################# -->