O sistema BILL é uma API que rodará no backend, realizando processamento de requisições enviadas por um client. A API armazenará e processará dados referentes à jogadores e ligas organizadas pela [ABP](https://www.facebook.com/groups/abpbr/) (Arena de Batalhas Pokémon), automatizando desta forma as tarefas de registro e organização dos eventos realizados pela ABP.

## Interface de comunicação

A interface de comunicação entre cliente e servidor se dará pelo envio de requisições para esta API. O envio, a princípio, será realizado por um [bot](https://github.com/brunolcarli/Oak-Discord-Bot) alocado em um [servidor ABP do Discord](https://discord.gg/aKftge). O usuário deve enviar um comando para interface do discord, que será processado pelo bot que se comunicará com a API, devolvendo a resposta da requisição na interface do Discord para o usuário que solicitou o comando.

`TODO`: Inserir diagrama de caso de uso

