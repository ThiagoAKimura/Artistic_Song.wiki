### 1 Objetivo do Documento 

O objetivo do documento é identificar, definir e analisar serviços candidatos em um projeto, com foco na transformação e otimização dos processos de negócio. O documento detalha as operações que podem ser convertidas em serviços, descreve a camada de serviços e analisa lacunas que precisam ser preenchidas para garantir uma implementação eficiente.

### 2 Definição de Serviços Candidatos

### 2. 1 Identificação de Operações Candidatas: To Be

****Nome do Processo: Postar Mídia****
| Operação Candidata | 
| ------------- | 
| Fazer Upload  | 
| Exibir Post  | 

****Nome do Processo: Curtir e Repostar****
| Operação Candidata | 
| ------------- | 
| Exibir Post  | 
| Repostar Post  | 
| Obter comando do ouvinte* |
* Obter comando do ouvinte = Perguntar se o ouvinte quer repostar o post e obter a resposta.

****Nome do Processo: Buscar Música/Artista****
| Operação Candidata | 
| ------------- | 
| Encontrar conteúdo *  | 
| Exibir lista de resultados  | 
* Encontrar conteúdo = Encontrar conteúdo semelhante a busca

****Nome do Processo: Seguir Artistas****
| Operação Candidata | 
| ------------- | 
| Disponibilizar itens relacionados  | 
| Inserir perfil na lista de seguidores  | 

### 2.2 Identificação de Operações Candidatas: Casos de Uso

****Caso de Uso: Postar vídeo/foto****
| Operação Candidata - Fluxo Principal e Alternativo| 
| ------------- | 
| Fazer upload | 
| Exibir post  | 

****Caso de Uso: Curtir posts****
| Operação Candidata - Fluxo Principal e Alternativo| 
| ------------- | 
| Exibir post | 
| Obter comando do ouvinte  | 
| Atualizar número de curtidas |

****Caso de Uso: Repostar post****
| Operação Candidata - Fluxo Principal e Alternativo| 
| ------------- | 
| Exibir post | 
| Repostar post  | 
| Obter comando do ouvinte |
| Validar curtida |

****Caso de Uso: Buscar por nome de artista ou música****
| Operação Candidata - Fluxo Principal e Alternativo| 
| ------------- | 
| Exibir lista de resultados | 
| Retornar mensagem de erro  | 

_*Retornar mensagem de erro = O sistema mostra a mensagem "elemento da busca não existe"_

****Caso de Uso: Escolher opções de músicas ou perfis****
| Operação Candidata - Fluxo Principal e Alternativo| 
| ------------- | 
| Exibir lista de resultados | 
| Exibir detalhes do resultado*  | 

_*Exibir detalhes do resultado = O sistema exibe perfil de usuário escolhido ou aba da música escolhida_

****Caso de Uso: Seguir a conta de algum artista****
| Operação Candidata - Fluxo Principal e Alternativo| 
| ------------- | 
| Exibir perfil relacionado | 
| Adicionar na lista de seguidores*  | 

_*Adicionar na lista de seguidores = O sistema adiciona perfil na lista de "seguindo" do ouvinte, e o perfil do ouvinte na lista de "seguidores" do artista_

### 2.3 Operações Candidatas do Projeto

| Operação Candidata | 
| ------------- | 
| Fazer upload |
| Exibir post |
| Confirmar ação do ouvinte |
| Atualizar curtidas |
| Repostar post |
| Validar curtida |
| Exibir lista de resultados |
| Retornar mensagem erro |
| Exibir detalhes do resultado |
| Exibir perfil relacionado |
| Adicionar na lista de seguidores |

### 2.4 Serviços Candidatos

### 2.5 Identificados
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20An%C3%A1lise/Identificados%20.png)

### 2.6 Camada de Serviços
![](https://github.com/ThiagoAKimura/Artistic_Song/blob/main/Fase%20de%20An%C3%A1lise/Camada%20de%20Servi%C3%A7o.png)

### 2.7 Análise de Gaps

| Serviços candidato | Operação candidata | Cenário de Reuso |
| :---         |     :---:      |          ---: |
| Serviço de Artista   | Fazer upload     |               |
| Serviço de Mostrar Conteúdo     | Exibir post       |               |
| Serviço de Ouvinte     | Obter comando do ouvinte       |               |
| Serviço de Curtir Post     | Atualizar número de curtidas    |            |
| Serviço de Repostar     | Repostar post       |               |
| Serviço de Pesquisar Conteúdo    | Encontrar conteúdo     |               |
| Serviço de Pesquisar Conteúdo    | Exibir lista de resultados     |               |
| Serviço de Mostrar Conteúdo    | Retornar mensagem de erro       |               |
| Serviço de Seguir Artista    | Adicionar na lista de seguidores       |               |