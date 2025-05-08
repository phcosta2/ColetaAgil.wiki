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






## 3 Análise de Gaps - Serviços e Operações Candidatas


| **Tipo de Gap**                       | **Descrição**                                                                                          | **Impacto**                              | **Recomendação**                                                                 |
|--------------------------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------|----------------------------------------------------------------------------------|
| Falta de orquestração central        | Nenhum serviço de orquestração geral (tipo *Controller* ou *Gateway*) foi definido.                    | Baixa escalabilidade e alto acoplamento. | Criar um serviço de orquestração para coordenar chamadas entre os serviços.     |
| Validação de dados descentralizada   | A validação de formulários aparece pulverizada entre operações isoladas.                               | Inconsistência de regras de negócio.     | Centralizar em um **Serviço de Validação de Formulários**.                      |
| Falta de feedback e tratamento de erros | Ausência de serviço para tratar erros de APIs, entradas inválidas e falhas no fluxo.                   | Sistema menos robusto e menos confiável. | Criar **Serviço de Tratamento de Erros e Monitoramento**.                       |
| Duplicidade ou indefinição de serviços | "Interface de atualização de status" aparece em várias camadas sem definição clara de responsabilidade. | Ambiguidade e sobreposição de funções.   | Especificar papéis e integrar em um único serviço bem definido.                 |
| Aprendizado contínuo subutilizado    | O modelo de aprendizado não está conectado a fontes de dados úteis como formulários e rotas.            | Menor qualidade de previsão e adaptação. | Integrar com coleta de dados reais para alimentar o modelo de forma dinâmica.   |
| Falta de serviços utilitários        | Não há logging, autenticação interna entre serviços, cache ou fallback definidos.                      | Dificuldade de escalar e dar manutenção. | Criar **Serviços Utilitários** como logging, segurança, fallback, cache.        |
| Integração com API sem fallback      | Falta de tratamento para falha na comunicação com API externa (Waze, gov.br).                          | Alto risco de interrupção do processo.   | Adicionar fallback e cache de dados para rotas ou autenticação.                 |

---

## 📌 Exemplos de Gaps Mapeados

| **Operação BPMN**                | **Gap**                                                                                      |
|----------------------------------|-----------------------------------------------------------------------------------------------|
| Enviar formulário                | Não está claro onde e como ocorre a validação dos dados enviados.                           |
| Informar rota de coleta          | Não define como se integra com status e visualização.                                       |
| Treinar modelo                   | Está isolado, sem vínculo com entrada de dados dos formulários ou execução real.            |
| Receber formulário do cidadão    | Poderia ser unificado com tratamento e categorização em um mesmo serviço lógico.            |
| Obter login / Validar credenciais| Falta controle de sessão, logout e tratamento de falhas na autenticação gov.br.            |

---

## ✅ Recomendações Finais

- **Criar serviços de suporte técnico**: logging, monitoramento, segurança e fallback.
- **Separar melhor as responsabilidades dos serviços principais**.
- **Definir uma camada de orquestração explícita** para coordenar os serviços e evitar acoplamento direto.
- **Documentar contratos de serviço (input/output, regras, exceções)** para cada serviço candidato.
