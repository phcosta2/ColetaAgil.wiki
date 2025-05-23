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
