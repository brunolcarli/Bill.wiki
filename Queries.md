<!-- ############################################################################# -->
<!--                                 Header                                
<!-- ############################################################################# -->


As queries são requisições enviadas à API com intenção de realização de **operação de leitura** de dados!


<!-- ############################################################################# -->
<!--                                 Index                                
<!-- ############################################################################# -->


# Queries disponíveis

As queries atualmente disponíveis para consulta na API são:

- [leagues](#leagues)
- [trainers](#trainers)
- [leaders](#leaders)
- [scores](#scores)
- [battles](#battles)


<!-- ############################################################################# -->
<!--                                 Leagues                                
<!-- ############################################################################# -->

## leagues

A query **leagues** retorna todas as ligas que foram registradas na API. A Liga possui dados de início e fim da liga assim como disponibiliza informações dos treinadores que estão registrados como competidores, os líderes de ginásio, elite four, campeão e o vencedor da liga (no caso de ligas ja encerradas).

**Filtros**:
- `id`:
    + Tipo: `ID` (`string`)
    + Descrição: Filtra ligas pelo ID base64 da liga

- `reference_Icontains`:
    + Tipo: `String`
    + Descrição: Filtra as ligas que possuem o valor fornecido em seu campo `reference`

Exemplo de requisição:

```js
query{
  leagues{
    edges{
      node{
        id
        reference
        startDate
        endDate
        description
        gymLeaders{
          edges{
            node{
              id
              name
              pokemonType
            }
          }
        }
        eliteFour{
          edges{
            node{
              id
              name
              pokemonType
            }
          }
        }
        champion{
          id
          name
	  pokemonType
        }
        competitors{
          edges{
            node{
              id
              name
              joinDate
            }
          }
        }
        winner{
          id
          name
        }
      }
    }
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "leagues": {
      "edges": [
        {
          "node": {
            "id": "TGVhZ3VlVHlwZTox",
            "reference": "Liga 2020",
            "startDate": "2020-03-01",
            "endDate": "2020-12-01",
            "description": "Temporada Sword and Shield",
            "gymLeaders": {
              "edges": []
            },
            "eliteFour": {
              "edges": [
                {
                  "node": {
                    "id": "TGVhZGVyVHlwZToy",
                    "name": "Lance",
                    "pokemonType": "DRAGON"
                  }
                }
              ]
            },
            "champion": null,
            "competitors": {
              "edges": [
                {
                  "node": {
                    "id": "VHJhaW5lclR5cGU6MQ==",
                    "name": "Red",
                    "joinDate": "2020-01-25T18:56:14.313719+00:00"
                  }
                }
              ]
            },
            "winner": null
          }
        }
      ]
    }
  }
}
```

Exemplo de consulta utilizando filtro por referência:

```js
query leagues{
  leagues(reference_Icontains: "League A"){
    edges{
      node{
        reference
      }
    }
  }
}
```

### Detalhes adicionais:

Os objetos aninhados `gymLeaders`, `eliteFour`, `champion`, `competitors` e `winner` pode retornar todos os campos disponíveis dos objetos [trainer](#trainer) e [leader](#leader), os campos do exemplo acima foram resumidos para fins de exemplificação.



<!-- ############################################################################# -->
<!--                                 Trainers                                
<!-- ############################################################################# -->

## trainers

A query **trainers** retorna todos os treinadores que foram registrados na API. O treinador apresenta dados de desempenho (como número de batalhas disputadas, ligas que participou, total de insignias conquistadas, porcentagens de vitórias e derrotas), seus placares referentes à ligas em que este tenha participado, contendo as batalhas e especificação das insígnias conquistadas em determinada liga.

**Filtros**:

- `id`:
    + Tipo: `ID` (`string`)
    + Descrição: Filtra treinadores pelo ID base64 do treinador

- `name_Icontains`:
    + Tipo: `String`
    + Descrição: Filtra treinadores que contenham o valor solicitado no campo `name`

- `battleCounter_Gte`:
    + Tipo: `Int`
    + Descrição: Filtra treinadores cujo total de batalhas seja maior ou igual ao valor fornecido

- `battleCounter_Lte`:
    + Tipo: `Int`
    + Descrição: Filtra treinadores cujo total de batalhas seja menor ou igual ao valor fornecido

- `badgeCounter_Gte`:
    + Tipo: `Int`
    + Descrição: Filtra treinadores cujo total de insígnias seja maior ou igual ao valor fornecido

- `badgeCounter_Lte`:
    + Tipo: `Int`
    + Descrição: Filtra treinadores cujo total de insígnias seja menor ou igual ao valor fornecido

- `leaguesCounter_Gte`:
    + Tipo: `Int`
    + Descrição: Filtra treinadores cujo total de ligas participadas seja maior ou igual ao valor fornecido

- `leaguesCounter_Lte`:
    + Tipo: `Int`
    + Descrição: Filtra treinadores cujo total de ligas participadas seja menor ou igual ao valor fornecido

- `winPercentage_Gte`:
    + Tipo: `Float`
    + Descrição: Filtra treinadores cujo percentual de vitórias seja maior ou igual ao valor fornecido

- `loosePercentage_Lte`:
    + Tipo: `Float`
    + Descrição: Filtra treinadores cujo percentual de derrotas seja menor ou igual ao valor fornecido

- `discordId`:
    + Tipo: `String`
    + Descrição: Filtra treinadores pelo id do discord


Exemplo de requisição:

```js
query{
  trainers{
    edges{
      node{
        id
        lv
        exp
        nextLv
        fc
        sdId
        name
        joinDate
        battleCounter
        badgeCounter
        leaguesCounter
        winPercentage
        loosePercentage
        leagues{
          edges{
            node{
              id
              reference
            }
          }
        }
        scores{
          edges{
            node{
              id
              league{
                reference
              }
              wins
              losses
              battles{
                edges{
                  node{
                    id
                    battleDatetime
                    leader{
                      name
                    }
                    winner
                  }
                }
              }
              badges
            }
          }
        }
      }
    }
  }
}
```

Exemplo re resposta:

```json
{
  "data": {
    "trainers": {
      "edges": [
        {
          "node": {
            "id": "VHJhaW5lclR5cGU6MQ==",
            "lv": 7,
            "exp": 217,
            "nextLv": 275,
            "fc": null,
            "sdId": null,
            "name": "Red",
            "joinDate": "2020-01-25T18:56:14.313719+00:00",
            "battleCounter": 8,
            "badgeCounter": 1,
            "leaguesCounter": 1,
            "winPercentage": 50,
            "loosePercentage": 50,
            "leagues": {
              "edges": [
                {
                  "node": {
                    "id": "TGVhZ3VlVHlwZTox",
                    "reference": "Liga 2020"
                  }
                }
              ]
            },
            "scores": {
              "edges": [
                {
                  "node": {
                    "id": "U2NvcmVUeXBlOjE=",
                    "league": {
                      "reference": "Liga 2020"
                    },
                    "wins": 4,
                    "losses": 4,
                    "battles": {
                      "edges": [
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZTox",
                            "battleDatetime": "2020-01-25T18:58:23.665794+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Red"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZTo1",
                            "battleDatetime": "2020-01-30T01:00:30.305715+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Lance"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZTo2",
                            "battleDatetime": "2020-01-30T01:00:51.209543+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Red"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZTo3",
                            "battleDatetime": "2020-01-30T01:01:43.122074+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Lance"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZTo4",
                            "battleDatetime": "2020-01-30T01:01:51.745942+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Lance"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZTo5",
                            "battleDatetime": "2020-01-30T01:01:58.764400+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Lance"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZToxMA==",
                            "battleDatetime": "2020-01-30T01:02:09.386250+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Red"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZToxMQ==",
                            "battleDatetime": "2020-01-30T01:02:11.996209+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Red"
                          }
                        }
                      ]
                    },
                    "badges": [
                      "Dragon"
                    ]
                  }
                }
              ]
            }
          }
        },
        {
          "node": {
            "id": "VHJhaW5lclR5cGU6Mg==",
            "lv": 7,
            "exp": 176,
            "nextLv": 275,
            "fc": null,
            "sdId": null,
            "name": "Lance",
            "joinDate": "2020-01-25T18:56:29.410193+00:00",
            "battleCounter": 11,
            "badgeCounter": 0,
            "leaguesCounter": 0,
            "winPercentage": 54.54545454545454,
            "loosePercentage": 45.45454545454545,
            "leagues": {
              "edges": []
            },
            "scores": {
              "edges": []
            }
          }
        },
        {
          "node": {
            "id": "VHJhaW5lclR5cGU6Mw==",
            "lv": 1,
            "exp": 0,
            "nextLv": 5,
            "fc": null,
            "sdId": null,
            "name": "Green",
            "joinDate": "2020-01-28T23:40:57.085786+00:00",
            "battleCounter": 3,
            "badgeCounter": 0,
            "leaguesCounter": 1,
            "winPercentage": 33.33333333333333,
            "loosePercentage": 66.66666666666666,
            "leagues": {
              "edges": [
                {
                  "node": {
                    "id": "TGVhZ3VlVHlwZTox",
                    "reference": "Liga 2020"
                  }
                }
              ]
            },
            "scores": {
              "edges": [
                {
                  "node": {
                    "id": "U2NvcmVUeXBlOjI=",
                    "league": {
                      "reference": "Liga 2020"
                    },
                    "wins": 1,
                    "losses": 2,
                    "battles": {
                      "edges": [
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZToy",
                            "battleDatetime": "2020-01-28T23:44:41.680942+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Lance"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZToz",
                            "battleDatetime": "2020-01-28T23:44:45.815938+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Lance"
                          }
                        },
                        {
                          "node": {
                            "id": "QmF0dGxlVHlwZTo0",
                            "battleDatetime": "2020-01-28T23:44:52.758992+00:00",
                            "leader": {
                              "name": "Lance"
                            },
                            "winner": "Green"
                          }
                        }
                      ]
                    },
                    "badges": []
                  }
                }
              ]
            }
          }
        }
      ]
    }
  }
}
```

Exemplo de filtro: Retorna treinadores que fizeram entre 1 e 10 batalhas ao todo

```js
query trainers{
  trainers(
    battleCounter_Lte: 10
    battleCounter_Gte: 1
  ){
    edges{
      node {
        name
        battleCounter
      }
    }
  }
}
```

<!-- ############################################################################# -->
<!--                                 Leaders                                
<!-- ############################################################################# -->

## leaders

A query **leaders** retorna todos os líderes registrados na API. O líder é um objeto que, em termos de programação, herda do objeto **Trainer**, logo, o mesmo possui os mesmos atributos, além de atributos específicos como o `role` que informa o papel do líder na liga (Líder de Ginásio, membro da Elite dos quatro ou Campeão da liga) e o `pokemonType` que indica qual tipo de Pokémon o líder utiliza.

**Filtros**:

- `id`:
    + Tipo: `ID` (`string`)
    + Descrição: Filtra líderes pelo ID base64 do líder

- `name_Icontains`:
    + Tipo: `String`
    + Descrição: Filtra líderes que contenham o valor solicitado no campo `name`

- `battleCounter_Gte`:
    + Tipo: `Int`
    + Descrição: Filtra líderes cujo total de batalhas seja maior ou igual ao valor fornecido

- `battleCounter_Lte`:
    + Tipo: `Int`
    + Descrição: Filtra líderes cujo total de batalhas seja menor ou igual ao valor fornecido

- `winPercentage_Gte`:
    + Tipo: `Float`
    + Descrição: Filtra líderes cujo percentual de vitórias seja maior ou igual ao valor fornecido

- `loosePercentage_Lte`:
    + Tipo: `Float`
    + Descrição: Filtra líderes cujo percentual de derrotas seja menor ou igual ao valor fornecido


Exemplo de requisição:

```js
query{
  leaders{
    edges{
      node{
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
}
```

Exemplo de resposta:

```json
{
  "data": {
    "leaders": {
      "edges": [
        {
          "node": {
            "id": "TGVhZGVyVHlwZToy",
            "name": "Lance",
            "role": "ELITE_FOUR",
            "pokemonType": "DRAGON",
            "joinDate": "2020-01-25T03:22:05.004096+00:00",
            "battleCounter": 1,
            "winPercentage": 0,
            "loosePercentage": 100
          }
        }
      ]
    }
  }
}
```

Exemplo de filtro: Líderes cujo percentual de vitórias seja maior ou igual a 75%

```js
query leaders{
  leaders(winPercentage_Gte: 75){
    edges{
      node{
        id
        name
        role
        pokemonType
        winPercentage
      }
    }
  }
}
```


<!-- ############################################################################# -->
<!--                                 Scores                                
<!-- ############################################################################# -->

## scores

A query **scores** retorna todos os placares que foram criados na API. Um placar é criado ao registrar um treinador em uma liga. Quando um treinador é registrado em determinada liga, automaticamente é criado um placar que relaciona ambos. O placar contém dados de vitórias e derrotas do treinador em determinada liga, as insígnias conquistadas em determinada liga e as batalhas disputadas em determinada liga.

**Filtros**:

- `trainer_Id_In`:
    + Tipo: `List` of `ID`s
    + Descrição: Filtra os scores que contenham os treinadores fornecidos

- `league_Id_In`:
   + Tipo: `List` of `ID`s
   + Descrição: Filtra os scores que pertençam às ligas fornecidas

Exemplo de requisição:

```js
query{
  scores{
    edges{
      node{
        id
        league{
          id
          reference
        }
        trainer{
          id
          name
        }
        wins
        losses
        badges
        battles{
          edges{
            node{
              id
              battleDatetime
              winner
              trainer{
                name
              }
              leader{
                name
              }
            }
          }
        }
      }
    }
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "scores": {
      "edges": [
        {
          "node": {
            "id": "U2NvcmVUeXBlOjE=",
            "league": {
              "id": "TGVhZ3VlVHlwZTox",
              "reference": "Liga 2020"
            },
            "trainer": {
              "id": "VHJhaW5lclR5cGU6MQ==",
              "name": "Red"
            },
            "wins": 1,
            "losses": 0,
            "badges": [
              "Dragon"
            ],
            "battles": {
              "edges": [
                {
                  "node": {
                    "id": "QmF0dGxlVHlwZTox",
                    "battleDatetime": "2020-01-25T18:58:23.665794+00:00",
                    "winner": "Red",
                    "trainer": {
                      "name": "Red"
                    },
                    "leader": {
                      "name": "Lance"
                    }
                  }
                }
              ]
            }
          }
        }
      ]
    }
  }
}
```

Exemplo de filtro: Filtra somente os scores do treinador fornecido

```js
query scores{
  scores(trainer_Id_In: ["VHJhaW5lclR5cGU6MQ=="]){
    edges{
      node{
        id
        league{
          reference
        }
        trainer{
          name
        }
        wins
        losses
      }
    }
  }
}
```

<!-- ############################################################################# -->
<!--                                 Battles                                
<!-- ############################################################################# -->

## battles

A query **battles** retorna todas as batalhas que foram registradas na API. A batalha contém a data e hora de registro da batalha, o nome do vencedor da batalha, o treinador que disputou a batalha e o líder contra quem o treinador batalhou.

**Filtros**:

- `trainer_Id_In`:
    + Tipo: `List` of `ID`s
    + Descrição: Filtra as batalhas que contenham os treinadores fornecidos

- `leader_Id_In`:
   + Tipo: `List` of `ID`s
   + Descrição: Filtra as batalhas que contenham os líderes fornecidos


Exemplo de requisição:

```js
query{
  battles{
    edges{
      node{
        id
        battleDatetime
        winner
        trainer{
          id
          name
        }
        leader{
          id
          name
          role
          pokemonType
        }
      }
    }
  }
}
```

Exemplo de resposta:

```json
{
  "data": {
    "battles": {
      "edges": [
        {
          "node": {
            "id": "QmF0dGxlVHlwZTox",
            "battleDatetime": "2020-01-25T18:58:23.665794+00:00",
            "winner": "Red",
            "trainer": {
              "id": "VHJhaW5lclR5cGU6MQ==",
              "name": "Red"
            },
            "leader": {
              "id": "TGVhZGVyVHlwZToy",
              "name": "Lance",
              "role": "ELITE_FOUR",
              "pokemonType": "DRAGON"
            }
          }
        }
      ]
    }
  }
}
```

Exemplo de filtro: Batalhas de um líder específico

```js
query battles{
  battles(leader_Id_In: ["TGVhZGVyVHlwZToy"]) {
    edges {
      node {
        id
        winner
        trainer {
          id
          name
        }
      }
    }
  }
}
```
