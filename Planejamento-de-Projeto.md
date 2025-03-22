# Planejamento de Projeto

## 1. Backlog de Produto

1. Histórias de usuário

* HU01 - Como governo, eu quero enviar requisições de coleta para o sistema com dados sobre a localização e quantidade de lixo para receber uma rota otimizada de coleta.
* HU02 - Como condutor da coleta de lixo, eu quero receber a rota de coleta via aplicativo Waze, para realizar o meu trabalho de forma eficiente.
* HU03 - Como coletor de lixo, eu quero coletar o lixo nas áreas designadas para cumprir minhas tarefas e receber minha remuneração.
* HU04 -  Como governo, eu quero acompanhar o progresso da coleta de lixo através do prompt, para me manter informado sobre o andamento da operação.
* HU05 -  Como usuário do aplicativo, eu quero acessar o aplicativo para fornecer feedbacks da coleta de lixo na minha região.
* HU06 -  Como usuário do aplicativo eu quero preencher o formulário do aplicativo para contribuir na melhora da coleta na minha região

2. Critérios de aceitação


| **Criterios de Aceitação** | HU01 - Como governo, eu quero enviar requisições de coleta para o sistema com dados sobre a localização e quantidade de lixo para receber uma rota otimizada de coleta. |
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

| **Criterios de Aceitação** | HU03 - Como coletor de lixo, eu quero coletar o lixo nas áreas designadas para cumprir minhas tarefas e receber minha remuneração. |
| -- | -- |
| **Critério 1** | O coletor deve receber a rota de coleta via aplicativo ou sistema com informações detalhadas, como localização e horário. |
| **Critério 2** |A rota de coleta deve ser atualizada em tempo real, caso haja alterações ou imprevistos. |
| **Critério 3** | O coletor pode visualizar a rota em formato de mapa, com indicação clara dos pontos de coleta.  |
| **Critério 4** | O coletor pode confirmar o recebimento da rota e iniciar a coleta. |
| **Critério 5** | Caso a rota não seja recebida, o coletor deve ser notificado de erro e ter a opção de tentar novamente. |


## 2. Estimativa de Complexidade

1. Calcular os Pontos não ajustados (PNA)

| **Especificação** | **HU01 - Como governo, eu quero enviar requisições de coleta para o sistema com dados sobre a localização e quantidade de lixo para receber uma rota otimizada de coleta.** | **Valor**|
| -- | -- | -- |
| **Tipos de interação** | O governo serializa o pacote com as requisições de para o prompt do sistema, não há interface gráfica  | 2 |
| **Regras de negócio** |RN03 - Otimização de Rotas com Diretrizes Governamentais , | 1 |
| **Número de entidades manipuladas** | Governo e Sistema  | 2 |
| **Dados a serem lidos, criados, atualizados e excluídos (CRUD create, read, update e
delete)** | Seriam apenas criadas rotas uma única vez | 2 |




## 3. Estimativa de esforço, prazo e custo

## 4. Riscos do Projeto