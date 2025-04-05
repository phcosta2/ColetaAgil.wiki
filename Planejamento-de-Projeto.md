# Planejamento de Projeto

## 1. Backlog de Produto

1. Histórias de usuário <br>

| **Id da história** | **Tipo da História** | Prioridade |
| -- | -- | -- |
| HU01 | Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta. | Alta |
| HU02 | Como governo, eu quero iniciar o fluxo de coleta de lixo pelo aplicativo para cumprir a regulação do país. | Alta |
| HU03 | Como condutor da coleta de lixo, eu quero receber a rota de lixo mapeada em meu celular para se deslocar até a região e realizar a coleta de lixo. | Alta |
| HU05 | Como governo, eu quero acompanhar o status da coleta de lixo para assegurar que a coleta foi devidamente realizada. | Média |
| HU06 | Como usuário do aplicativo eu acessar o aplicativo para contribuir com feedbacks sobre a coleta em minha região. | Baixa |
| HU07 | Como usuário do aplicativo, eu quero enviar um formulário preenchido para o aplicativo para que contribua na melhora continua da coleta em minha região. | Baixa |

2. Critérios de aceitação

| **Criterios de Aceitação** | HU01 - Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta. |
| -- | -- |
| **Critério 1** | **Dado** que sou um usuário do governo com credenciais governamentais acabei de abrir o aplicativo. |
| **Critério 2** | **Quando** eu inserir minhas credenciais governamentais e acessar o aplicativo. |
| **Critério 3** | **Então** eu devo ser redirecionado para a tela principal do aplicativo e devo ter a opção de realizar uma coleta de lixo ou acompanhar uma coleta.  |


| **Criterios de Aceitação** | HU02 - Como governo, eu quero iniciar o fluxo de coleta de lixo pelo aplicativo para cumprir a regulação do país. |
| -- | -- |
| **Critério 1** | **Dado** que sou um usuário com credenciais governamentais e realizei o login no aplicativo |
| **Critério 2**  | **Quando** eu selecionar a opção "Iniciar coleta de lixo". |
| **Critério 3** |  **Então** o fluxo de coleta de lixo deve ser iniciado e eu devo receber atualizações na opção de "Acompanhar Coleta"  |

| **Criterios de Aceitação**| HU03 -  Como condutor da coleta de lixo, eu quero receber a rota de lixo mapeada em meu celular para se deslocar até a região e realizar a coleta de lixo. |
| -- | -- | 
| **Critério 1** | **Dado** que o condutor coletor está em seu turno de expediente e tem acesso ao seu celular |
| **Critério 2** | **Quando** ele receber uma notificação de coleta de lixo em seu dispositivo |
| **Critério 3** | **Então** o coletor condutor se deslocará na área tracejada e os demais coletores coletarão o lixo  |


## 2. Estimativa de Complexidade

1. Calcular os Pontos não ajustados (PNA)

| **Especificação** | **HU01 - Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta..** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica pode realizar uma coleta ou acompanhar uma já existente | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário.<br> | Simples | 1 |
| **Número de entidades manipuladas** | Governo e Aplicativo  | Média | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | leitura de dados passados pela API do gov.br | Simples | 1 |
| **Pontos Totais** |  |  | 10 |

| **Especificação** | **HU02 - Como governo, eu quero iniciar o fluxo de coleta de lixo pelo aplicativo para cumprir a regulação do país.** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica inicia o fluxo de coleta | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário.<br> RN07 – Mediante a realização de coleta deve ser preenchido um formulário <br> O treinamento do modelo será interrompido imediatamente sempre que houver uma requisição de coleta do governo, priorizando a execução do fluxo de coleta antes de retomar o treinamento. | Complexa | 3 |
| **Número de entidades manipuladas** | Governo e Aplicativo  | Média | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | Escolher parêmtros de coletas suportados pelo aplicativo (Criar) | Média | 2 |
| **Pontos Totais** |  |  | 7 |

| **Especificação** | **HU03 - Como governo, eu quero acompanhar o status da coleta de lixo para assegurar que a coleta foi devidamente realizada.** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica inicia o fluxo de coleta | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário.<br> RN07 – Mediante a realização de coleta deve ser preenchido um formulário <br> O treinamento do modelo será interrompido imediatamente sempre que houver uma requisição de coleta do governo, priorizando a execução do fluxo de coleta antes de retomar o treinamento. | Complexa | 3 |
| **Número de entidades manipuladas** | Governo e Aplicativo  | Média | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | Escolher parêmtros de coletas suportados pelo aplicativo (Criar) | Média | 2 |
| **Pontos Totais** |  |  | 10 |
 -------------------------
| **Especificação** | **UC01 - Acessar o aplicativo (Governo)** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica acessa o aplicativo | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário do aplicativo tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário. | Simples | 1 |
| **Número de entidades manipuladas** | Governo e Aplicativo  | Média | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | Leitura de dados sobre o usuário pela API gov.br | Simples | 1 |
| **Pontos Totais** |  |  | 7 |


2. Calcular o fator de ajuste levando em consideração as dimensões ambientais.

| **Especificação** | **Valor** |
| -- | -- |
|**Dimensão Organizacional (0-6)**| 3 |
|**Dimensão de infraestrutura de desenvolvimento (0-6)** | 3 |
|**Dimensão da equipe (0-6)**| 3 |
|**Dimensão da tecnologia (0-6)**| 3 |
|**Dimensão de processo (0-6)**| 3 |
|**Dimensão de negócio (0-6)**| 3 |
|**Total**| 18 |

**Nota**: O seguinte diagrama foi feito com base no diagrama fornecida pela professora em sala de aula, no qual todos o grupos devem ultilizar em seu trabalho, a soma da pontuação resultante é 18, revelando o coeficiente de complexidade 1 e que o ambiente não dificulta o trabalho da equipe

3. Estimar os Pontos Ajustados (PA)

4. Calcular os Pontos por casos de uso (PUC)



## 3. Estimativa de esforço, prazo e custo

## 4. Riscos do Projeto

## 3. Estimativa de esforço, prazo e custo

## 4. Riscos do Projeto