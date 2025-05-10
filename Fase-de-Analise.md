> Página em manutenção.

## 1. Liste as operações candidatas a serviços (analise o modelo tobe e os fluxos dos casos de uso)
| **Operação Candidata** | **Casos de Uso** |
| -- | -- |
| Obter Login através do gov.br. <br>Validar credenciais. <br>Obter informações do aplicativo. | Acessar o Aplicativo (Governo).<br>Acessar o aplicativo (usuário). |
| Enviar formulário.<br>Validar formulário. | Solicitar Coleta. | 
| Enviar mensagem para API do Waze mapear a rota | Mapear Rota. | 
| Exibir rota de coleta. |Informar Rota de Coleta. | 
| Receber Formulário. | Validar formulário. |

| **Operação Candidata** | **Modelo To Be** |
| -- | -- |
| Tratar informações do formulário. <br> Categorizar informações do formulário.  | Receber formulário |
| Conversão de parâmetros recebidos.<br>Empacotamento de mensagem.<br> Envio da mensagem. | Compilar parâmetros. | 
| Receber o pacote de dados.<br> Interpreta os dados de coleta e aplica o algoritmos de aprendizado<br> Comunicar a rota para a API do Waze | Gerar rota otimizada de coleta | 
|  Receber informações dos pontos e exibe um fluxo do mesmo | Informar Rota de Coleta. |


## 2. Liste as operações candidatas a serviços (analise o modelo tobe e os fluxos dos casos de uso)

| **Nome do Serviço**                   | **Operações Agregadas**                                                                                                                                             | **Entidades Relacionadas**               | **Casos de Uso Relacionados**            |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|-------------------------------------------|
| Serviço de Autenticação e Identificação | - Obter login via gov.br<br>- Validar credenciais<br>- Obter dados do usuário                                                                                     | Usuário (governamental e comum)          | UC-01, UC-06                               |
| Serviço de Gestão de Coleta           | - Enviar formulário de coleta<br>- Validar formulário de coleta<br>- Converter parâmetros<br>- Empacotar e enviar para o modelo                                   | Coleta, Formulário, Parâmetros           | UC-02, UC-03                               |
| Serviço de Geração de Rota           | - Receber pacote de dados<br>- Interpretar parâmetros<br>- Executar algoritmos de otimização (ACO + busca tabu)<br>- Comunicar rota à API do Waze                | Modelo, Rota                             | TAREFA-04                                  |
| Serviço de Mapeamento de Rota        | - Solicitar rota à API do Waze<br>- Exibir mapa para condutor<br>- Atualizar status da coleta em tempo real                                                      | Rota, API Waze                            | UC-04, UC-05                               |
| Serviço de Gestão de Feedback        | - Receber formulário do cidadão<br>- Validar campos e contexto<br>- Tratar e categorizar os dados                                                                 | Formulário, Feedback                      | UC-09, TAREFA-10, TAREFA-12                |
| Serviço de Aprendizado Contínuo      | - Treinar o modelo com novos dados<br>- Incorporar variáveis<br>- Gerenciar interrupções de treinamento                                                          | Modelo de otimização                      | TAREFA-11                                  |

## 3. Classifique os serviços candidatos e apresente as camadas de serviços.

![image](https://github.com/user-attachments/assets/88230ac4-ce58-4ae5-84c0-c9981f309c5a)



## 4 Análise de Gaps - Serviços e Operações Candidatas



### 🧩 Análise de Gaps Unificada – ICS + Gaps Técnicos + Recomendação

| **Operações Candidatas**                  | **ICS (Informações Críticas do Sistema)**                                      | **Código ICS** | **Casos de Uso** | **Serviço Relacionado**                    | **Tipo de Gap**                           | **Descrição do Gap**                                                                                         | **Impacto**                               | **Recomendação**                                                               |
|------------------------------------------|--------------------------------------------------------------------------------|----------------|------------------|---------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------------|
| Obter login via gov.br                   | Obter login via gov.br; Validar credenciais; Obter dados do usuário           | ICS-01         | UC-01, UC-06     | Autenticação e Identificação                | Reaproveitamento de autenticação           | Cada serviço executa autenticação individual, sem gerenciamento de sessão                             | Redundância e risco de falhas              | Criar controle de sessão e autorização centralizada (JWT, OAuth, etc.)         |
| Criar conta                              | Inserir dados pessoais e de acesso                                             | ICS-02         | UC-01, UC-02     | Gerenciamento de Usuário                    | -                                          | -                                                                                                              | -                                         | -                                                                               |
| Enviar formulário de coleta              | Informar tipo de coleta, endereço e horário preferencial                       | ICS-03         | UC-02, UC-03     | Gestão de Coleta                            | Validação de dados descentralizada         | A validação de formulários acontece de forma isolada                                                  | Inconsistência nas regras de negócio       | Centralizar validação em componente compartilhado ou serviço auxiliar          |
| Calcular rota otimizada                  | Receber parâmetros de coleta; Calcular melhor trajeto; Retornar trajeto        | ICS-04         | UC-04            | Roteirização Otimizada                      | Falta de orquestração                      | Não há um serviço que coordene o fluxo entre os demais                                               | Fluxo fragmentado, difícil manutenção      | Criar um **serviço de orquestração** ou camada intermediária para orquestrar chamadas |
| Visualizar coletas agendadas             | Recuperar coletas por localização/usuário; Filtrar status                      | ICS-05         | UC-05            | Visualização de Coletas                     | Ambiguidade na "atualização de status"     | A responsabilidade de atualizar o status da coleta está mal definida                                  | Falta de rastreabilidade clara             | Unificar controle de status em um único ponto de decisão                       |
| Avaliar coleta realizada                 | Enviar feedback do usuário; Associar coleta avaliada; Armazenar nota/comentário| ICS-06         | UC-06            | Gestão de Feedback                          | Feedback isolado do modelo                 | Feedbacks dos usuários não alimentam o modelo de forma automática                                     | Perda de valor do dado                     | Integrar serviço de feedback com serviço de aprendizado                        |
| Execução de coleta e retorno de dados    | Coletar dados de execução em campo; retornar para o sistema                    | (implícito)    | UC-03, UC-04     | Gestão de Coleta, Aprendizado Contínuo      | Coleta sem loop de aprendizado             | Dados de coleta e execução não voltam para o modelo                                                   | Modelo desatualizado                       | Criar integração direta entre coleta e aprendizado do modelo                   |
| Uso geral do sistema                     | -                                                                              | -              | -                | Todos                                       | Falta de serviços técnicos de apoio        | Logging, auditoria, cache, métricas não estão previstos                                               | Dificuldade de escalar e dar manutenção    | Incluir camada de serviços utilitários (infra) como suporte                    |
| Integrações externas (ex: gov.br, Waze)  | -                                                                              | -              | UC-01, UC-04     | Autenticação, Roteirização                  | Ausência de tratamento de falhas           | Falta de controle para falhas de APIs (ex: gov.br, timeout, login inválido)                     | Baixa robustez e confiabilidade            | Implementar tratamento de exceções, fallback e logging                         |

