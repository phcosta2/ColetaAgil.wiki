# Planejamento de Projeto

## 1. Backlog de Produto

1. Histórias de usuário <br>

| **Id da história** | **Tipo da História** | Prioridade |
| -- | -- | -- |
| HU01 | Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta. | Alta |
| HU02 | Como governo, eu quero iniciar o fluxo de coleta de lixo pelo aplicativo para cumprir a regulação do país. | Alta |
**Tirar**| HU03 | Como condutor da coleta de lixo, eu quero receber a rota de lixo mapeada em meu celular para se deslocar até a região e realizar a coleta de lixo. | Alta |
 **Tirar**| HU04 | Como coletor de lixo, eu quero realizar a coleta de lixo, para receber minha remuneração e sobreviver. | Alta |
| HU05 | Como governo, eu quero acompanhar o status da coleta de lixo para assegurar que a coleta foi devidamente realizada. | Média |
| HU06 | Como usuário do aplicativo eu acessar o aplicativo para contribuir com feedbacks sobre a coleta em minha região. | Baixa |
| HU07 | Como usuário do aplicativo, eu quero enviar um formulário preenchido para o aplicativo para que contribua na melhora continua da coleta em minha região. | Baixa |

2. Critérios de aceitação


| **Criterios de Aceitação** | HU01 - Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta. |
| -- | -- |
| **Critério 1** | O sistema deve permitir ao governo inserir dados como localização e quantidade de lixo para cada ponto de coleta. |
| **Critério 2** | O sistema deve processar os dados e retornar uma rota otimizada, considerando tempo e recursos. |
| **Critério 3** | A rota deve ser exibida de forma clara e compreensível para o governo.  |
| **Critério 4** | O governo pode editar a requisição antes de enviá-la ao sistema. |
| **Critério 5** | A requisição de coleta deve ser registrada no sistema com um número de identificação único. |

| **Criterios de Aceitação** | HU02 - Como condutor da coleta de lixo, eu quero receber a rota de coleta via aplicativo Waze, para realizar o meu trabalho de forma eficiente. |
| -- | -- |
| **Critério 1** | O coletor deve receber a rota de coleta via aplicativo ou sistema com informações detalhadas, como localização e horário. |
| **Critério 2** |A rota de coleta deve ser atualizada em tempo real, caso haja alterações ou imprevistos. |
| **Critério 3** | O coletor pode visualizar a rota em formato de mapa, com indicação clara dos pontos de coleta.  |
| **Critério 4** | O coletor pode confirmar o recebimento da rota e iniciar a coleta. |
| **Critério 5** | Caso a rota não seja recebida, o coletor deve ser notificado de erro e ter a opção de tentar novamente. |

| **Criterios de Aceitação** | HU03 - Como governo, eu quero acompanhar o status da coleta de lixo para assegurar que a coleta foi devidamente realizada. |
| -- | -- |
| **Critério 1** | O coletor deve receber a rota de coleta via aplicativo ou sistema com informações detalhadas, como localização e horário. |
| **Critério 2** |A rota de coleta deve ser atualizada em tempo real, caso haja alterações ou imprevistos. |
| **Critério 3** | O coletor pode visualizar a rota em formato de mapa, com indicação clara dos pontos de coleta.  |
| **Critério 4** | O coletor pode confirmar o recebimento da rota e iniciar a coleta. |
| **Critério 5** | Caso a rota não seja recebida, o coletor deve ser notificado de erro e ter a opção de tentar novamente. |


## 2. Estimativa de Complexidade

1. Calcular os Pontos não ajustados (PNA)

| **Especificação** | **HU01 - Como governo, eu quero acessar o aplicativo com as credenciais governamentais para realizar coleta de lixo ou acompanhar um coleta..** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica pode realizar uma coleta ou acompanhar uma já existente | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário.<br> | Simples | 1 |
| **Número de entidades manipuladas** | Governo e Aplicativo  | Média | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | leitura de dados passados pela API do gov.br | Média | 1 |

| **Especificação** | **HU02 - Como governo, eu quero iniciar o fluxo de coleta de lixo pelo aplicativo para cumprir a regulação do país.** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica inicia o fluxo de coleta | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário.<br> RN07 – Mediante a realização de coleta deve ser preenchido um formulário <br> O treinamento do modelo será interrompido imediatamente sempre que houver uma requisição de coleta do governo, priorizando a execução do fluxo de coleta antes de retomar o treinamento. | Complexa | 3 |
| **Número de entidades manipuladas** | Governo e Aplicativo  | Média | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | Escolher parêmtros de coletas suportados pelo aplicativo (Criar) | Média | 2 |

| **Especificação** | **HU03 - Como governo, eu quero acompanhar o status da coleta de lixo para assegurar que a coleta foi devidamente realizada.** |**Tipo** | **Valor** |
| -- | -- | -- | -- |
| **Tipos de interação** | O governo através de uma interface gráfica inicia o fluxo de coleta | Complexa | 3 |
| **Regras de negócio** |RN03 - o usuário tem acesso ao conteúdo personalizado de acordo com seu tipo de usuário.<br> RN07 – Mediante a realização de coleta deve ser preenchido um formulário <br> O treinamento do modelo será interrompido imediatamente sempre que houver uma requisição de coleta do governo, priorizando a execução do fluxo de coleta antes de retomar o treinamento. | Complexa | 3 |
| **Número de entidades manipuladas** | Governo e Aplicativo  | Média | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e delete)** | Escolher parêmtros de coletas suportados pelo aplicativo (Criar) | Média | 2 |



## 3. Estimativa de esforço, prazo e custo

## 4. Riscos do Projeto

## 3. Estimativa de esforço, prazo e custo

## 4. Riscos do Projeto