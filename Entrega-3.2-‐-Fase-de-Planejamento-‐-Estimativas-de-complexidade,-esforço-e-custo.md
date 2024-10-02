### 2.3 Estimar Complexidade: Métrica Pontos por Casos de Uso – PUC
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/Casos%20de%20Uso%20PUC.jpg)
<br>
<br>
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/PUCS.png)
<br>
<br>

***
#### UC 1: Cadastrar Usuário
* Tipo de interação: Complexa
* Regras de Negócio: Simples - Usuário não pode existir na base de dados.
* Entidades: Simples - Conta.
* Tipo de manipulação: Média.

***

#### UC 2: Logar
* Tipo de interação: Complexa
* Regras de Negócio: Média - Usuário deve existir na base de dados e credenciais devem estar corretas.
* Entidades: Simples - Conta.
* Tipo de manipulação: Simples.

***

#### UC 3: Buscar músicas/usuários
* Tipo de interação: Média e Complexa - Busca usuários e músicas na base de dados.
* Regras de Negócio: Simples - Música ou Artista deve existir.
* Entidades: Média - Música e Conta.
* Tipo de manipulação: Simples.

***

#### UC 4: Compra Online
* Tipo de interação: Simples e Complexa - Sistema acessa a API do Hostinger para venda de produtos.
* Regras de Negócio: Complexa - Loja online deve ter um catálogo, saldo suficiente por parte do ouvinte
e endereço deve estar na área de entrega.
* Entidades: Média - Produtos e compra.
* Tipo de manipulação: Média.

***
#### UC 5: Seguir usuários
* Tipo de interação: Complexa
* Regras de Negócio: Simples - Usuários ainda não estão conectados como seguidores.
* Entidades: Simples - Conta.
* Tipo de manipulação: Complexa.

***

#### UC 6: Postar mídia
* Tipo de interação: Média e Complexa - Fazer upload do conteúdo na rede
* Regras de Negócio: Média - O usuário deve escolher o tipo de mídia e estar dentro do limite de tamanho
do upload.
* Entidades: Média - Post e mídia.
* Tipo de manipulação: Média.

***

#### UC 7: Curtir e repostar posts
* Tipo de interação: Simples
* Regras de Negócio: Simples - Post não pode estar curtido ou repostado.
* Entidades: Complexa - Post.
* Tipo de manipulação: Complexa.

***

#### UC 8: Visualizar videoclipes e Ouvir músicas
* Tipo de interação: Simples e Complexa - O sistema acessa a API do Youtube e Spotify para visualização
de videoclipes e músicas.
* Regras de Negócio: Simples - Música ou videoclipe devem estar postados no Youtube ou Spotify.
* Entidades: Média- Músicas e Videoclipes.
* Tipo de manipulação: Simples.

***

| Descrição     | Valor |
| ---      | ---       |
| PUC total | 42,5         |
| Capacidade da equipe por dia     | 3 x 8 = 24horas/dia|        |
| Prazo | 850 horas / 24 horas p/ dia = 36 dias        |
| Custo | 850 horas x 80,00 = 68.000,00        |

