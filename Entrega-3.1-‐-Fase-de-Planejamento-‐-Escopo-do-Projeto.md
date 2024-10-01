### 1 Objetivo do Documento
Este documento tem como objetivo demonstrar o plano do projeto
### 2 Atividades do Planejamento do Projeto
### 2.1 Coletar Requisitos do Projeto

#### HISTÓRIAS DE USUÁRIO
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/Hist%C3%B3ria%20de%20usuarios%20.png)

#### CRITÉRIOS DE ACEITE DAS HISTÓRIAS
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/Crit%C3%A9rios%201.png)
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/Criterio%202.png)
<br>
<br>
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/Requisitos%20nao%20funcionais%20.png)

### 2.2 Definir Escopo do Projeto
#### BACKLOG INICIAL DO PRODUTO
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/backlog%20.png)
<br>
### 2.3 Estimar Complexidade: Métrica Pontos por Casos de Uso – PUC
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20Planejamento%20-%20Escopo%20de%20Projeto/Caso%20de%20Uso%20.png)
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