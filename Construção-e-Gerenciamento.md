Estratégias de Teste e Métricas de Gerenciamento de Serviços – Projeto ColetaAgil


## 1. Estratégia de Teste

Esta seção detalha as estratégias de teste utilizadas para validar os serviços do ColetaAgil, garantindo a integridade e confiabilidade da solução orientada a serviços.

| Tipo de Teste       | Objetivo                                                                                   | Técnica                                           | Critério de Finalização                                                       |
|---------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------|---------------------------------------------------------------------------------|
| Teste de Integração | Verificar a comunicação entre os serviços REST do ColetaAgil.                              | Testes automatizados com Postman e Newman.       | Todas as chamadas devem retornar status `200 OK` com o payload esperado.       |
| Teste de Contrato   | Assegurar que os serviços respeitam os contratos definidos em seus esquemas JSON.         | Testes com Swagger/OpenAPI Validator.            | 100% de conformidade com os contratos especificados.                           |
| Teste End to End    | Simular a jornada do usuário desde o login até a avaliação da coleta.                      | Testes com Jest e SuperTest.                     | Três fluxos completos executados com sucesso.                                  |
| Teste de Segurança  | Garantir proteção contra XSS, SQL Injection e acessos não autorizados.                     | OWASP ZAP e testes manuais com usuários inválidos| Nenhuma vulnerabilidade crítica detectada.                                     |

---
## 2. Manutenção de Serviços

**Operações Agregadas:**
- Obter login via gov.br
- Validar credenciais
- Obter dados do usuário

**Políticas e SLA:**
- Tempo máximo de resposta: 500ms
- Disponibilidade: 99,9%
- Retry automático: até 2x em caso de falha de rede
- Rate limit: 10 requisições/minuto por IP

**Métrica Monitorada:**
- Tempo médio de resposta da autenticação

**Alerta:**
- Quando houver mais de 5 requisições com tempo de resposta acima de 500ms em sequência

**Incidente:**
- API indisponível por mais de 5 minutos

**Ações Corretivas:**
- Reiniciar o serviço de autenticação
- Verificar conexão e chave OAuth com gov.br
- Consultar logs de fallback e autenticação
---

##  Serviço: Gestão de Coleta

**Operações Agregadas:**
- Enviar formulário de coleta
- Validar formulário de coleta
- Converter parâmetros
- Empacotar e enviar para o modelo

**Políticas e SLA:**
- Tempo máximo de resposta: 800ms
- Disponibilidade: 99,5%
- Validação automática de campos obrigatórios
- Retorno com `400 Bad Request` para campos inválidos

**Métrica Monitorada:**
- Tempo médio de processamento do formulário de coleta

**Alerta:**
- Quando 3 ou mais formulários válidos apresentarem resposta acima de 800ms em sequência

**Incidente:**
- Falha contínua no envio ou validação de formulários por mais de 10 minutos

**Ações Corretivas:**
- Verificar logs de entrada e respostas da API
- Reavaliar regras de validação e conversão de parâmetros
- Reiniciar serviço de coleta se necessário

---

##  Serviço: Geração de Rota

**Operações Agregadas:**
- Receber pacote de dados
- Interpretar parâmetros
- Executar algoritmos de otimização (ACO + Busca Tabu)
- Comunicar rota à API do Waze

**Políticas e SLA:**
- Tempo máximo de resposta: 1 segundo
- Algoritmo principal: ACO + Busca Tabu
- Disponibilidade: 99,9%
- Cache de rotas por 10 minutos

**Métrica Monitorada:**
- Tempo médio de execução dos algoritmos de roteirização

**Alerta:**
- Quando 2 ou mais rotas consecutivas excederem o tempo de 1s de processamento

**Incidente:**
- Algoritmo retorna rota nula, vazia ou com falha crítica de cálculo

**Ações Corretivas:**
- Executar fallback com heurística básica
- Revisar parâmetros de entrada e normalização
- Verificar logs e reiniciar instância do serviço


---

##  Serviço: Mapeamento de Rota

**Operações Agregadas:**
- Solicitar rota à API do Waze
- Exibir mapa para o condutor
- Atualizar status da coleta em tempo real

**Políticas e SLA:**
- Integração com API externa do Waze
- Tempo máximo de resposta: 1.5 segundos
- Envio de push notification ao condutor
- Fallback para rota padrão em caso de falha na API

**Métrica Monitorada:**
- Frequência e pontualidade na atualização do status de coleta

**Alerta:**
- Falta de atualização em mais de 3 coletas consecutivas
- Respostas acima de 1.5s em 5 ou mais chamadas em sequência

**Incidente:**
- Status da coleta não atualizado por mais de 5 minutos

**Ações Corretivas:**
- Revalidar conectividade com a API do Waze
- Verificar buffer de mensagens e sincronização
- Ativar rota padrão e reiniciar serviço de mapeamento


---

##  Serviço: Gestão de Feedback

**Operações Agregadas:**
- Receber formulário do cidadão
- Validar campos e contexto
- Tratar e categorizar os dados

**Políticas e SLA:**
- Tempo de resposta: inferior a 500ms
- Classificação automática por palavras-chave
- Tolerância a erros leves de preenchimento

**Métrica Monitorada:**
- Taxa de sucesso de submissão e processamento de feedbacks

**Alerta:**
- Quando a taxa de sucesso cair abaixo de 95% durante 30 minutos consecutivos

**Incidente:**
- Nenhum feedback processado ou salvo por mais de 1 hora

**Ações Corretivas:**
- Verificar logs de entrada e persistência
- Validar integridade do banco de dados de feedback
- Reprocessar feedbacks em lote e reiniciar o serviço se necessário

---

##  Serviço: Aprendizado Contínuo

**Operações Agregadas:**
- Treinar o modelo com novos dados
- Incorporar variáveis
- Gerenciar interrupções de treinamento

**Políticas e SLA:**
- Execução assíncrona dos ciclos de treinamento
- Tolerância a interrupções programadas ou emergenciais
- Atualização incremental contínua baseada em dados de coleta e feedback

**Métrica Monitorada:**
- Tempo de execução e conclusão dos ciclos de treinamento

**Alerta:**
- Quando dois ciclos consecutivos forem interrompidos antes da conclusão

**Incidente:**
- Perda de dados de entrada ou falha ao iniciar processo de treinamento

**Ações Corretivas:**
- Executar recuperação de backups e checkpoints
- Revalidar variáveis e parâmetros de entrada
- Reagendar e reiniciar o processo de treinamento

---


🎯 Métrica de Negócio 1: Tempo Médio entre Solicitação e Execução da Coleta
Descrição: Mede o intervalo de tempo entre o envio do formulário de solicitação de coleta pelo cidadão e a efetiva realização da coleta.
Revista Núcleo do Conhecimento
+1
Academia
+1

Objetivo: Avaliar a eficiência operacional do sistema e a capacidade de resposta às demandas dos cidadãos.

Meta Esperada: Reduzir o tempo médio para menos de 24 horas.

📈 Métrica de Negócio 2: Taxa de Participação Cidadã no Envio de Feedbacks
Descrição: Calcula o percentual de usuários ativos que enviam feedbacks sobre o serviço de coleta por meio do aplicativo.

Objetivo: Mensurar o engajamento dos cidadãos e a efetividade dos canais de comunicação disponibilizados.

Meta Esperada: Alcançar uma taxa de participação superior a 60%.

🔄 Métrica de Negócio 3: Taxa de Sucesso na Geração de Rotas Otimizadas
Descrição: Avalia o percentual de solicitações de coleta que resultam na geração bem-sucedida de rotas otimizadas pelo sistema.

Objetivo: Verificar a eficácia dos algoritmos de otimização implementados e a integração com sistemas externos, como a API do Waze.

Meta Esperada: Manter uma taxa de sucesso superior a 95%.

🛠️ Métrica de Negócio 4: Disponibilidade do Sistema
Descrição: Mede o tempo em que o sistema permanece operacional e acessível aos usuários, incluindo o aplicativo e os serviços de backend.

Objetivo: Garantir a confiabilidade do sistema e minimizar interrupções no serviço.

Meta Esperada: Manter uma disponibilidade igual ou superior a 99,5%.