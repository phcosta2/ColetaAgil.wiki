# Planejamento de Projeto

## 1. Backlog de Produto

1. Histórias de usuário <br>

| **Id da história** | **Tipo da História** | Prioridade |
| -- | -- | -- |
| HU01 | Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta. | Alta |
| HU02 | Como governo, eu quero iniciar o fluxo de coleta de lixo pelo aplicativo para cumprir a regulação do país. | Alta |
| HU03 | Como condutor da coleta de lixo, eu quero receber a rota de lixo mapeada em meu celular para se deslocar até a região e realizar a coleta de lixo. | Alta |
| HU04 | Como governo, eu quero acompanhar o status da coleta de lixo para assegurar que a coleta foi devidamente realizada. | Média |
| HU05 | Como usuário do aplicativo eu acessar o aplicativo para contribuir com feedbacks sobre a coleta em minha região. | Baixa |
| HU06 | Como usuário do aplicativo, eu quero enviar um formulário preenchido para o aplicativo para que contribua na melhora continua da coleta em minha região. | Baixa |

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

| **Criterios de Aceitação**| HU04 -  Como governo, eu quero acompanhar o status da coleta de lixo para assegurar que a coleta foi devidamente realizada. |
| -- | -- | 
| **Critério 1** | **Dado** eu acessei o aplicativo com minhas credenciais governamentais |
| **Critério 2** | **Quando** eu selecionar a opção "Acompanhar Coleta". |
| **Critério 3** | **Então** o aplicativo deverá exibir o status da coleta em andamento  |

| **Criterios de Aceitação**| HU05 -  Como usuário do aplicativo eu acessar o aplicativo para contribuir com feedbacks sobre a coleta em minha região. |
| -- | -- | 
| **Critério 1** | **Dado** que sou um usuário comum com e acabei de abrir o aplicativo. |
| **Critério 2** | **Quando** eu inserir minhas credenciais e acessar o aplicativo. |
| **Critério 3** | **Então** eu devo ser redirecionado para a tela principal do aplicativo e devo ter a opção de " Enviar feedbacks"  |

| **Criterios de Aceitação**| HU06 -  Como usuário do aplicativo, eu quero enviar um formulário preenchido para o aplicativo para que contribua na melhora continua da coleta em minha região. |
| -- | -- | 
| **Critério 1** | **Dado** que sou um usuário comum com e realizei o login no aplicativo |
| **Critério 2** | **Quando** eu selecionar a opção "Enviar feedbacks". |
| **Critério 3** | **Então** eu devo ser redirecionado para a tela de feedbacks e devo preencher e enviar o feedback  |


## 2. Estimativa de Complexidade

1. Calcular os Pontos não ajustados (PNA)
<!--
| **Especificação** | **HU01 - Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta..** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica pode realizar uma coleta ou acompanhar uma já existente | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário.<br> | Simples | 1 |
| **Número de entidades manipuladas** | Governo | Simples | 1 |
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
-->
 -------------------------
| **Especificação** | **UC01 - Acessar o aplicativo (Governo)** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica acessa o aplicativo | Complexa | 3 |
| **Regras de negócio** |RN02 – O sistema possui dois estados iniciais: Treinar modelo e acessar o aplicativo. <br>RN03 - o usuário do aplicativo tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário. | Média | 2 |
| **Número de entidades manipuladas** | Governo | Simples | 1 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | Leitura de dados sobre o usuário pela API gov.br | Simples | 1 |
| **Pontos Totais** |  |  | 7 |

| **Especificação** | **UC02 - Solicitar Coleta** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica realiza a solicitação de coleta de lixo | Complexa | 3 |
| **Regras de negócio** |RN01: O treinamento do modelo será interrompido imediatamente sempre que houver uma requisição de coleta do governo, priorizando a execução do fluxo de coleta antes de retomar o treinamento. <br> RN03 - o usuário do aplicativo tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário. <br>RN07 – Mediante a realização de coleta deve ser preenchido um formulário. | Complexa | 3 |
| **Número de entidades manipuladas** | Governo  | Simples | 1 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | criação de dados pelo governo para enviar no formulário | Média | 2 |
| **Pontos Totais** |  |  | 9 |

| **Especificação** | **UC03 - Compilar Parâmetros** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O aplicativo se comunica através da rede os parâmetros para o modelo | Média| 2 |
| **Regras de negócio** |RN09 - O aplicativo compila os parâmetros da coleta e envia esses dados para o modelo | Simples | 1 |
| **Número de entidades manipuladas** | Governo  | Simples | 1 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | criação de dados pelo governo para enviar no formulário | Média | 2 |
| **Pontos Totais** |  |  | 6 |

| **Especificação** | **UC04 - Mapear Rota** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O Waze monta um mapa e enviar para o celular do condutor ter acesso (interface) | Complexa | 3 |
| **Regras de negócio**| RN11 - O aplicativo envia uma notificação push para o celular do condutor, informando-o sobre a rota do Waze com o mapa renderizado. | Simples | 1 |
| **Número de entidades manipuladas** | Coletor  | Simples | 1 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | criação de mapa  | Média | 2 |
| **Pontos Totais** |  |  | 7 |

| **Especificação** | **UC05 - Informar rota de coleta** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | É enviado ao aplicativo através do Waze e sua API uma atualizção de status ao governo dos ponto que o caminhão passou (Interface)   | Complexa | 3 |
| **Regras de negócio**| RN12 - Durante o percurso, o aplicativo acompanha a rota percorrida. | Simples | 1 |
| **Número de entidades manipuladas** | Governo  | Simples | 1 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | criação e atualização de caminho percorrido pelos coletores no aplicativo  | Complexa | 3 |
| **Pontos Totais** |  |  | 8 |

| **Especificação** | **UC06 - Acessar o aplicativo (usuário comum)** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O usuário através de uma interface gráfica acessa o aplicativo | Complexa | 3 |
| **Regras de negócio** |RN02 – O sistema possui dois estados iniciais: Treinar modelo e acessar o aplicativo. <br>RN03 - o usuário do aplicativo tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário. | Média | 2 |
| **Número de entidades manipuladas** | Cidadão (Aplicativo) | Simples | 1 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | Leitura de dados sobre o usuário pela API gov.br | Simples | 1 |
| **Pontos Totais** |  |  | 7 |

| **Especificação** | **UC07 - Enviar Formulário** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O usuário através de uma interface gráfica envia o formulário | Complexa | 3 |
| **Regras de negócio** | RN03 - o usuário do aplicativo tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário. <br> RN04 - O cidadão pode enviar feedback a qualquer momento pelo aplicativo. <br> RN05 - O aplicativo deve coletar feedback por meio de um formulário.| Complexa | 3 |
| **Número de entidades manipuladas** | Cidadão (Aplicativo) | Simples | 1 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | ciração de daos no formulário por parte do usuário| Média | 2 |
| **Pontos Totais** |  |  | 9 |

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

Seguindo a formula mostrada em sala de aula Pontos Ajustados (PA) = PNA x C temos.

| **Casos de Uso** | **Especificação** |**PNAs Totais** | **Multiplicador C** | **PA** |
| -- | -- | -- | -- | -- |
| UC01 | Acessar o aplicativo (Governo) | 7 | 1 | 7 |
| UC02 | Solicitar Coleta | 9 | 1 | 9 |
| UC03 | Compilar Parâmetros | 6 | 1 | 6 |
| UC04 | Mapear Rota | 7 | 1 | 7 |
| UC05 | Informar rota de coleta | 8 | 1 | 8 |
| UC06 | Acessar o aplicativo (usuário comum) | 7 | 1 | 7 |
| UC07 | Enviar Formulário | 9 | 1 | 9 |


4. Calcular os Pontos por casos de uso (PUC)

PUC = (PA x DA )/36

| **Casos de Uso** | **Especificação** | **PA** | **DA** | **PUC** |
| -- | -- | -- | -- | -- |
| UC01 | Acessar o aplicativo (Governo) | 7 | 18 | 3,5 |
| UC02 | Solicitar Coleta | 9 | 18 | 4,5 |
| UC03 | Compilar Parâmetros | 6 | 18 | 3 |
| UC04 | Mapear Rota | 7 | 18 | 3,5 |
| UC05 | Informar rota de coleta | 8 | 18 | 4 |
| UC06 | Acessar o aplicativo (usuário comum) | 7 | 18 | 3,5 |
| UC07 | Enviar Formulário | 9 | 18 | 4,5 |
| Total |  |  |  | 26,5 
<!--
> Consideração de Casos de Uso x Histórias de usuário para PUC:<br>
> Para a HU01 foi utilizado os PUCS de UC01 e uma parte de UC02<br>
> Para a HU02 foi utilizado os PUCS referentes a UC03 e uma parte de UC02<br>
> Para a HU03 foi utilizado os PUCS referentes a UC04<br>
> Para a HU04 foi utilizado os PUCS referentes a UC05<br>
> Para a HU05 foi utilizado os PUCS referentes a UC06<br>
> Para a HU06 foi utilizado os PUCS referentes a UC07<br>
-->


## 3. Estimativa de esforço, prazo e custo

PUC = 20h/puc
TOTAL DE HORAS = 530 HORAS

Jornada = 8 horas\dia
TOTAL DE DIAS =  67 (66.25) DIAS + 20% de riscos (13,25) = 80 (79,5)dias

> Há também mais 1 dia para reunião de kickoff e 2 para a a reunião de planejamento, considerando eles temos 83 dias.

Valor hora = R$ 70,00
TOTAL DE HORAS = R$ 44800

> levando em consideração o cisto da reunião de kickoff e planejamento temos 46480.

## 4. Riscos do Projeto

1. Especificação dos Riscos

|ID | Descrição | Fonte |
|-- | -- | -- |
|Risco01 | Indisponibilidade do modelo | Tecnologia - hardware |
|Risco02 | API estar em manutenção/indisponível | Tecnologia - software |
|Risco03 | Indisponibilidade do aplicativo | Tecnologia - hardware |
|Risco04 | Não terminar o projeto a tempo por falta de mão de obra | Projeto - cronograma |
|Risco05 | Reestruturação de requisitos para aperfeiçoamento do projeto | Projeto - requisitos |
|Risco06 | Necessidade de pesquisa para elaboração das entregas | Projeto - entregas |
|Risco07 | Falta de adesão ao aplicativo para enviar feedbacks | Pessoa - colaborador |
|Risco08 | Indisponibilidade de um membro do grupo | Pessoa - equipe |
|Risco09 | Não adesão do governo | Pessoa - cliente |


2. Impactos dos Riscos


|ID | Descrição | Probabilidade | Impacto | Importância |
|-- | -- | -- |  -- |  -- |
|Risco01 | Indisponibilidade do modelo | Baixa | Alta | Média |
|Risco02 | API estar em manutenção/indisponível | Baixa | Alta | Média|
|Risco03 | Indisponibilidade do aplicativo | **Média** | **Alta** | **Alta** |
|Risco04 | Não terminar o projeto a tempo por falta de mão de obra  | **Média** | **Alta** | **Alta** |
|Risco05 | Reestruturação de requisitos para aperfeiçoamento do projeto | Média | Média | Média |
|Risco06 | Necessidade de pesquisa para elaboração das entregas | Média | Média | Média|
|Risco07 | Falta de adesão ao aplicativo para enviar feedbacks | Baixa | Média | Média |
|Risco08 | Indisponibilidade de um membro do grupo | Baixa | Alta | Média |
|Risco09 | Não adesão do governo | Baixa | Alta | Média |

3. Planos de Mitigação e Contingência de Riscos

|ID | Descrição | Ação de Mitigação (redução de probabilidade) | Ação de Mitigação (redução de impacto) | Ação de Contingência |
|-- | -- | -- |  -- |   -- | 
| Risco01 | Indisponibilidade do modelo | Verificação constante do estado do modelo | Realização de backups regularmente | - |
| Risco02 | APIs estarem em manutenção/indisponível | Verificação constante do estado de funcionamento da API | - | - |
| Risco03 | Indisponibilidade do aplicativo | Verificação constante do estado do aplicativo | Manter pelo menos 2 servidores com o código do aplicativo | Trocar o servidor sendo utilizado |
| Risco04 | Não terminar o projeto a tempo por falta de mão de obra  | Contratar funcionários para elaboração do projeto | Usar métodos ágeis para fechamento das sprint em um determinado prazo | Renegociar o prazo de entrega |
| Risco05 | Reestruturação de requisitos para aperfeiçoamento do projeto | Contratar uma Mentoria para revisões periódicas |  | - |
| Risco06 | Necessidade de pesquisa para elaboração das entregas | Revisão dos conteúdos das entregas | Realizar pesquisas rápidas e objetivas na internet | - |
|Risco07 | Falta de adesão ao aplicativo para enviar feedbacks | Fazer uma propaganda do aplicativo | - | - |
|Risco08 | Indisponibilidade de um membro do grupo por acidentes | Proporcionar uma infraestrutura adequada de trabalho | Contratar mais funcionários qualificados | - |
|Risco09 | Não adesão do governo | Realizar entrevista regulares com os Stakeholders | Fazer um projeto que o governo consigo reutilizar para outra finalidade | - |

## cronograma e o quadro kanban

![](https://github.com/phcosta2/ColetaAgil/blob/main/Entrega%203%20(GP)/gantttabela(4.0.0).png)

> Por algum motivo não estava conseguindo inserir na tabela de custo nem de custo fixo, tive que calcular na calculadora e editar a imagem

![](https://github.com/phcosta2/ColetaAgil/blob/main/Entrega%203%20(GP)/ganttgrafico(1.0.0).png)


![](https://github.com/phcosta2/ColetaAgil/blob/main/Entrega%203%20(GP)/SPRINT1(2.0.0).png)

![](https://github.com/phcosta2/ColetaAgil/blob/main/Entrega%203%20(GP)/SPRINT2(3.0.0).png)

![](https://github.com/phcosta2/ColetaAgil/blob/main/Entrega%203%20(GP)/SPRINT3(3.0.0).png)

![](https://github.com/phcosta2/ColetaAgil/blob/main/Entrega%203%20(GP)/SPRINT4(2.0.0).png)
