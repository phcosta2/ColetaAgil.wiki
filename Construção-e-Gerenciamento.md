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

##  Serviço: Autenticação e Identificação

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
Mais de 5 requisições com resposta > 500ms em sequência

Pico de latência acima de 800ms por mais de 1 minuto

Falha no retorno do JWT em 5% das autenticações do dia

**Incidente:**
API indisponível por mais de 5 minutos

Erros 500 recorrentes durante o login

Falha na comunicação com a API do gov.br por 3 tentativas

**Ações Corretivas:**
Reiniciar o serviço de autenticação

Verificar conexão e chave OAuth com gov.br

Consultar logs de fallback e autenticação e aplicar mitigação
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
3 ou mais formulários válidos com tempo > 800ms

Aumento na taxa de erros de validação acima de 10%

Formulário rejeitado por falha estrutural em dois ciclos

**Incidente:**
Falha contínua na submissão do formulário por mais de 10 minutos

Dados não chegam ao serviço de roteirização

Falha no empacotamento da mensagem para o modelo

**Ações Corretivas:**
Verificar logs de entrada e resposta da API

Reavaliar estrutura e regras de validação automática

Reiniciar o serviço e testar caminho completo do fluxo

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
2 ou mais rotas com tempo de geração > 1s

Algoritmo retorna rota incompleta (≤ 2 pontos)

Cache de rota expirando antes do esperado

**Incidente:**
Algoritmo ACO+Tabu falha ou não retorna rota válida

Dados de entrada incompletos (ex: sem coordenadas)

API do Waze recusa entrada por formato incorreto

**Ações Corretivas:**
Executar fallback heurístico imediato

Validar estrutura de entrada com log

Reprocessar rota com parâmetros simplificados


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
Sem atualização de status em 3 coletas consecutivas

5+ chamadas com resposta acima de 1.5s

Ponto de coleta marcado como “pendente” por mais de 15 minutos

**Incidente:**
Status da coleta não atualizado em tempo real

Falha no envio da rota para o condutor

API do Waze retorna erro 400/500 em 2 tentativas
**Ações Corretivas:**
Revalidar conectividade com a API do Waze

Reenviar rota armazenada via push

Ativar fallback para rota padrão e alertar condutor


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
Taxa de sucesso abaixo de 95% por 30 minutos

Feedback com campos vazios chegando ao backend

Falha no reconhecimento de palavras-chave no processamento

**Incidente:**
Nenhum feedback processado em 1 hora

Campos obrigatórios ausentes aceitos indevidamente

Classificação automática retorna “erro” em 10% dos casos

**Ações Corretivas:**
Verificar logs de entrada e regras de validação

Reexecutar classificações em lote

Atualizar dicionário de classificação automática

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
2 ciclos consecutivos interrompidos antes da conclusão

Tempo de execução > 2x da média histórica

Modelo processando dados desatualizados (>7 dias)

**Incidente:**
Perda de dados de entrada no meio do treinamento

Falha na incorporação de novas variáveis

Ciclo travado em estado intermediário por >2h

**Ações Corretivas:**
Restaurar backup mais recente e retreinar

Validar integridade dos dados e variáveis recebidas

Reiniciar ciclo com parâmetros mínimos e monitorar

---


##  Monitoração de Atividades de Negócio 

###  Redução no Custo Operacional da Coleta
**Descrição:** Mede a variação no custo médio por rota de coleta antes e depois da implementação do sistema.  
**Objetivo:** Alinhar com a meta de reduzir os custos operacionais em 20% nos próximos 10 meses, conforme declarado no objetivo SMART do projeto.

---

###  Redução da Ocorrência de Acúmulo de Resíduos em Pontos Críticos
**Descrição:** Mede a frequência de ocorrências registradas por acúmulo de lixo em regiões historicamente problemáticas.  
**Objetivo:** Avaliar a eficiência do sistema na mitigação de problemas de saúde pública e proliferação de doenças.

---

###  Redução na Contaminação de Lençóis Freáticos e Rios
**Descrição:** Mede a quantidade de incidentes ambientais relacionados ao descarte incorreto ou excesso de resíduos sólidos urbanos.  
**Objetivo:** Demonstrar o impacto ambiental positivo da coleta inteligente e planejada.

---

###  Aumento da Eficiência das Rotas com IA
**Descrição:** Avalia o percentual de rotas otimizadas que resultaram em menor tempo, menor custo e maior cobertura urbana.  
**Objetivo:** Comprovar que o uso de IA (ACO + busca tabu) contribui para uma coleta mais eficiente e uma cidade mais limpa.