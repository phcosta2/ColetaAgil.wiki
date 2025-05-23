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

### Serviço: Autenticação e Identificação
- **Operações**: Obter login via gov.br, Validar credenciais, Obter dados do usuário
- **SLA**: Resposta em até 2 segundos; disponibilidade ≥ 99,5%
- **Métrica**: Tempo médio de resposta da autenticação
- **Alerta**: 10 ou mais requisições acima de 2s em sequência
- **Incidente**: API indisponível por mais de 10 minutos
- **Ações Corretivas**: Reiniciar serviço; revisar integração com gov.br

---

### Serviço: Gestão de Coleta
- **Operações**: Enviar e validar formulário de coleta, Converter parâmetros, Empacotar e enviar ao modelo
- **SLA**: Processamento total da solicitação em até 3s
- **Métrica**: Taxa de erros na submissão de formulários
- **Alerta**: Mais de 5% de formulários com falha de envio em 1 hora
- **Incidente**: Falha geral de envio por mais de 15 minutos
- **Ações Corretivas**: Revalidar regras de negócio; monitorar logs e filas

---

### Serviço: Geração de Rota
- **Operações**: Executar ACO + busca tabu, Interpretar parâmetros, Enviar para Waze
- **SLA**: Geração de rota em até 5s; precisão mínima 90%
- **Métrica**: Tempo de execução dos algoritmos
- **Alerta**: 3 rotas consecutivas fora do padrão esperado
- **Incidente**: Algoritmo retorna rota nula ou inválida
- **Ações Corretivas**: Reajustar pesos do modelo; executar fallback com heurística simples

---

### Serviço: Mapeamento de Rota
- **Operações**: Solicitar rota ao Waze, Exibir mapa ao condutor, Atualizar status da coleta
- **SLA**: Atualização de status a cada 10s; tempo máximo de mapa < 1,5s
- **Métrica**: Frequência de atualização por coleta
- **Alerta**: Falta de atualização em mais de 3 coletas seguidas
- **Incidente**: Status desatualizado por mais de 5 minutos
- **Ações Corretivas**: Sincronizar cache local; reiniciar comunicação com Waze

---

### Serviço: Gestão de Feedback
- **Operações**: Receber formulário, Validar, Categorizar dados
- **SLA**: Processamento da avaliação ≤ 2s; taxa de aceitação mínima de 97%
- **Métrica**: Percentual de feedbacks salvos com sucesso
- **Alerta**: Queda abaixo de 95% de sucesso por mais de 30min
- **Incidente**: Nenhum feedback salvo em 1h
- **Ações Corretivas**: Verificar persistência e logs; notificar equipe de dados

---

### Serviço: Aprendizado Contínuo
- **Operações**: Treinar modelo, Incorporar variáveis, Gerenciar interrupções
- **SLA**: Treinamento programado concluído em 24h; integridade dos dados ≥ 99%
- **Métrica**: Tempo de execução de ciclos de treinamento
- **Alerta**: Interrupções inesperadas em 2 ciclos consecutivos
- **Incidente**: Perda de dados de treinamento ou rollback
- **Ações Corretivas**: Executar backup; reiniciar rotina com parâmetros mínimos