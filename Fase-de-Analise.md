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