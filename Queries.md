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
- [badges](#badges)

<!-- ############################################################################# -->
<!--                                 Leagues                                
<!-- ############################################################################# -->

## league

A query **league** retorna todas as ligas que foram registradas na API. A Liga possui dados de início e fim da liga assim como disponibiliza informações dos treinadores que estão registrados como competidores, os líderes de ginásio, elite four, campeão e o vencedor da liga (no caso de ligas ja encerradas).

**Filtros**:
-`TODO`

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
            "reference": "Liga teste A",
            "startDate": null,
            "endDate": null,
            "description": "Teste de desenvovlimento",
            "gymLeaders": {
              "edges": []
            },
            "eliteFour": {
              "edges": []
            },
            "champion": null,
            "competitors": {
              "edges": []
            },
            "winner": null
          }
        },
        {
          "node": {
            "id": "TGVhZ3VlVHlwZToy",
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
                    "joinDate": "2020-01-25T03:10:48.106627+00:00"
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

### Detalhes adicionais:

Os objetos aninhados `gymLeaders`, `eliteFour`, `champion`, `competitors` e `winner` pode retornar todos os campos disponíveis dos objetos [trainer](#trainer) e [leader](#leader), os campos do exemplo acima foram resumidos para fins de exemplificação.



<!-- ############################################################################# -->
<!--                                 Trainers                                
<!-- ############################################################################# -->

## trainer

A query **trainers** retorna todos os treinadores que foram registrados na API. O treinador apresenta dados de desempenho (como número de batalhas disputadas, ligas que participou, total de insignias conquistadas, porcentagens de vitórias e derrotas), seus placares referentes à ligas em que este tenha participado, contendo as batalhas e especificação das insígnias conquistadas em determinada liga.

**Filtros**:
- `TODO`

Exemplo de requisição:

```js
query{
  trainers{
    edges{
      node{
        id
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
            "name": "Red",
            "joinDate": "2020-01-25T03:10:48.106627+00:00",
            "battleCounter": 1,
            "badgeCounter": 1,
            "leaguesCounter": 1,
            "winPercentage": 100,
            "loosePercentage": 0,
            "leagues": {
              "edges": [
                {
                  "node": {
                    "id": "TGVhZ3VlVHlwZToy",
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
                    "wins": 1,
                    "losses": 0,
                    "battles": {
                      "edges": []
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
            "name": "Lance",
            "joinDate": "2020-01-25T03:22:05.004096+00:00",
            "battleCounter": 1,
            "badgeCounter": 0,
            "leaguesCounter": 0,
            "winPercentage": 0,
            "loosePercentage": 100,
            "leagues": {
              "edges": []
            },
            "scores": {
              "edges": []
            }
          }
        }
      ]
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
- `TODO`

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


<!-- ############################################################################# -->
<!--                                 Scores                                
<!-- ############################################################################# -->

## scores

A query **scores** retorna todos os placares que foram criados na API. Um placar é criado ao registrar um treinador em uma liga. Quando um treinador é registrado em determinada liga, automaticamente é criado um placar que relaciona ambos. O placar contém dados de vitórias e derrotas do treinador em determinada liga, as insígnias conquistadas em determinada liga e as batalhas disputadas em determinada liga.

**Filtros**:
`TODO`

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

<!-- ############################################################################# -->
<!--                                 Battles                                
<!-- ############################################################################# -->

## battles

A query **battles** retorna todas as batalhas que foram registradas na API. A batalha contém a data e hora de registro da batalha, o nome do vencedor da batalha, o treinador que disputou a batalha e o líder contra quem o treinador batalhou.

**Filtros**:
- `TODO`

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
