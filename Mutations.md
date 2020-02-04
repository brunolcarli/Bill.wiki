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

- `discordId`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Referente ao id discord do jogador

Exemplo de requisição:

```js
mutation{
  createTrainer(input:{
    discordId: "@Fulano"
  }){
    trainer{
      id
      discordId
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
        "discordId": "@Fulano"
        "name": null,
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

## createLeader

Cria um novo objeto do tipo **Líder**, sendo **Líder** uma abstração genérica que poderá representar um **Líder de Ginásio**, um membro da **Elite 4** ou o **Campeão da Liga**.

**Inputs**:

- `name`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Referente ao nome do jogador, treinador, usuário que representará o líder

- `pokemonType`:
    + Tipo: `Enum`
        - Opções: [NORMAL, FIRE, WATER, GRASS, ELECTRIC, ICE, FIGHTING, POISON, GROUND, FLYING, PSYCHIC, BUG, ROCK, GHOST, DARK, DRAGON, STEEL, FAIRY, ALL]
    + Obrigatório: `True`
    + Descrição:
        - Referente ao tipo de Pokémon utilizado pelo Líder. É muito comum que o líder utilize apenas um tipo de Pokémon. O tipo `ALL` indica que o Líder poderá estar utilizando todos os tipos de Pokémon, é muito o Campeão da Liga utilizar todos os tipos de Pokémon.

- `role`:
    + Tipo: `Enum`
        - Opções: [GYM_LEADER, ELITE_FOUR, CHAMPION]
    + Obrigatório: `True`
    + Descrição:
        - Referente ao papel desempenhado pelo Líder na liga, podendo ser um dentre os possíveis papéis, desde que respeito o modelo da liga. É muito comum que as ligas possuam pelo menos 8 líderes de ginásio, 4 elite fours e 1 campeão, mas esta não é uma regra escrita em tábuas de pedra, podendo ser flexibilizado de acordo com as regras estabelecidas pelos organizadores de uma determinada liga.


Exemplo de requisição:

```js
mutation{
  createLeader(input:{
    name: "Lance"
    pokemonType: DRAGON
    role: ELITE_FOUR
  }){
    leader{
      id
      name
      role
      pokemonType
      joinDate
      battleCounter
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
    "createLeader": {
      "leader": {
        "id": "TGVhZGVyVHlwZToy",
        "name": "Lance",
        "role": "ELITE_FOUR",
        "pokemonType": "DRAGON",
        "joinDate": "2020-01-25T03:22:05.004096+00:00",
        "battleCounter": 0,
        "winPercentage": 0,
        "loosePercentage": 0
      }
    }
  }
}
```

### Detalhes adicionais:

Pelo fato de que o modelo de Líder herda de Treinador (Líderes também são treinadores ora), este possui os mesmo atributos que demonstram seus indicadores de desempenho, como:

- `battleCounter` : Valor que representa o número total de batalhas disputadas pelo líder;
- `winPercentage`: Número real indicando a porcentagem de vitórias do líder;
- `loosePercentage`: Número real indicando a porcentagem de derrotas do líder;


<!-- ############################################################################# -->
<!--                                 League Register                              
<!-- ############################################################################# -->

## leagueRegistration

Registra um treinador cadastrado no sistema em uma liga cadastrada no sistema.

**Inputs**:

- `trainer`:
    + Tipo: `ID`
    + Obrigatório: `True`
    + Descrição:
        - ID do treinador a ser registrado. O ID é retornado ao [criar um Treinador](#createTrainer) ou consultar os treinadores cadastrados.

- `league`:
    + Tipo: `ID`
    + Obrigatório: `True`
    + Descrição:
        - ID da liga em que o treinador será registrado como participante. O ID é retornado ao [criar uma Liga](#createLeague) ou consultar as ligas cadastradas.


Exemplo de requisição:

```js
mutation{
  leagueRegistration(input:{
    trainer: "VHJhaW5lclR5cGU6MQ=="
    league: "TGVhZ3VlVHlwZToy"
  }){
    registration
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "leagueRegistration": {
      "registration": "Red registration at Liga 2020 complete!"
    }
  }
}
```

### Detalhes adicionais

A resposta retorna uma `String` informando que o treinador foi cadastrado na liga fornecida.

<!-- ############################################################################# -->
<!--                                 Leader Register                                
<!-- ############################################################################# -->

## leaderRegistration

Registra um líder cadastrado no sistema em uma liga cadastrada no sistema.

**Inputs**:

- `leader`:
    + Tipo: `ID`
    + Obrigatório: `True`
    + Descrição:
        - ID do líder a ser registrado. O ID é retornado ao [criar um Líder](#createLeader) ou consultar os líderes cadastrados.

- `league`:
    + Tipo: `ID`
    + Obrigatório: `True`
    + Descrição:
        - ID da liga em que o líder será registrado como participante. O ID é retornado ao [criar uma Liga](#createLeague) ou consultar as ligas cadastradas.


Exemplo de requisição:

```js
mutation{
  leaderRegistration(input:{
    league: "TGVhZ3VlVHlwZToy"
    leader: "TGVhZGVyVHlwZToy"
  }){
    response
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "leaderRegistration": {
      "response": "The leader Lance has been registered at league Liga 2020"
    }
  }
}
```

### Detalhes adicionais

A resposta retorna uma `String` informando que o líder foi cadastrado na liga fornecida. O líder é automaticamente associado à linha da tabela **League** a qual seu papel foi designado. Isto é, se o `role` do líder é GYM_LEADER ele será associado aos `gymleaders` da liga.

<!-- ############################################################################# -->
<!--                                 Battle Register
<!-- ############################################################################# -->

## battleRegister

Registra uma batalha entre um treinador e um líder de uma mesma liga em que ambos sejam participantes.

**Inputs**:

- `league`:
    + Tipo: `ID`
    + Obrigatório: `True`
    + Descrição:
        - ID da liga a qual a batalha é referente. O ID é retornado ao [criar uma liga](#createLeague) ou consultar as ligas cadastradas.

- `trainerName`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Nome do treinador que batalhou. O nome deve ser exatamente o nome de cadastro do Treinador.

- `leaderName`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Nome do líder que batalhou. O nome deve ser exatamente igual ao nome de cadastro do líder.

- `winnerName`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Nome do vencedor da batalha. O nome deve ser o mesmo nome de um dentre os batalhantes fornecidos no input desta requisição.

Exemplo de requisição:

```js
mutation{
  battleRegister(input:{
    league:"TGVhZ3VlVHlwZToy"
    trainerName: "Red"
    leaderName: "Lance"
    winnerName: "Red"
  }){
    battle{
      id
      battleDatetime
      winner
    }
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "battleRegister": {
      "battle": {
        "id": "QmF0dGxlVHlwZTox",
        "battleDatetime": "2020-01-25T03:57:58.298080+00:00",
        "winner": "Red"
      }
    }
  }
}
```

### Detalhes adicionais

O registro da batalha automaticamente inclui a data e hora da batalha. Este valor pode ser utilizado para identificar os treinadores que ficaram de molho caso percam uma batalha para o líder.


<!-- ############################################################################# -->
<!--                                 Auto create Badges                                
<!-- ############################################################################# -->

## autoCreateBadges

Cria automaticamente todas as possíveis insígnias, sendo representadas pelos tipos de Pokémon. Esta mutation pode ser enviada ao iniciar a API pela primeira vez.

**Inputs**:
- Não há.

Exemplo de requisição:

```js
mutation{
  autoCreateBadges(input:{}){
    response
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "autoCreateBadges": {
      "response": [
        "Normal",
        "Fire",
        "Water",
        "Grass",
        "Electric",
        "Ice",
        "Fighting",
        "Poison",
        "Ground",
        "Flying",
        "Psychic",
        "Bug",
        "Rock",
        "Ghost",
        "Dark",
        "Dragon",
        "Steel",
        "Fairy"
      ]
    }
  }
}
```

### Detalhes adicionais:

Caso as insígnias ja tenham sido registradas e esta mutation ocorra, um set vazio será retornado:

```json
{
  "data": {
    "autoCreateBadges": {
      "response": []
    }
  }
}
```


<!-- ############################################################################# -->
<!--                                 Add Badge to trainer                                
<!-- ############################################################################# -->

## addBadgeToTrainer

Adiciona uma insígnia à um treinador.

**Inputs**:

- `league`:
    + trainerName: `String`
    + Obrigatório: `True`
    + Descrição:
        - Nome do treinador que receberá a insígnia.

- `badge`:
    + Tipo: `String`
    + Obrigatório: `True`
    + Descrição:
        - Nome da insígnia a ser entregue ao treinador.

- `league`:
    + Tipo: `ID`
    + Obrigatório: `True`
    + Descrição:
        - ID da liga a qual o direito de recebimento da insígnia é referente. O ID é retornado ao [criar uma liga](#createLeague) ou consultar as ligas cadastradas.

Exemplo de requisição:

```js
mutation{
  addBadgeToTrainer(input:{
    trainerName: "Red"
    badge: "Dragon"
    league: "TGVhZ3VlVHlwZToy"
  }){
    response
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "addBadgeToTrainer": {
      "response": "Red received Dragon badge!"
    }
  }
}
```

### Detalhes adicionais

A resposta da requisição devolve uma `String` informando que o treinador recebeu a insígnia!