# Fase de Design


# 📐 Fase de Design dos Serviços

---

##  Serviço: Autenticação e Identificação

### 1. Esquemas de Mensagens

Requisição
```json
{
  "cpf": "12345678900",
  "senha": "senhaSegura123"
}
```
Resposta
```json
{
  "status": "autenticado",
  "usuario": {
    "nome": "Maria Oliveira",
    "cpf": "12345678900",
    "tipo": "governamental"
  },
  "token": "JWT-STRING"
}
```

### 2. Interface do Serviço

| **Campo**         | **Descrição**                                                                 |
|-------------------|-------------------------------------------------------------------------------|
| **Endpoint**       | `/api/login`                                                                 |
| **Método HTTP**    | `POST`                                                                       |
| **Autenticação**   | Não (primeiro acesso)                                                        |
| **Parâmetros**     | JSON com `cpf`, `senha`                                                      |
| **Content-Type**   | `application/json`                                                           |
| **Códigos de Resposta** | `200 OK` – sucesso<br>`401 Unauthorized` – credenciais inválidas<br>`500 Internal Server Error` – erro inesperado |

### 3. Políticas e SLA
Autenticação: Não exige token inicial, mas gera JWT para os demais serviços.

Tempo máximo de resposta: 500ms

Disponibilidade esperada: 99,9%

Retry automático: até 2x em falha de rede

Rate limit: 10 requisições/minuto por IP

### 4. Diagrama de Realização
Usuário → [POST /api/login] → API Gateway<br>
API Gateway → [Verifica gov.br] → API gov.br<br>
API gov.br → [Retorna dados] → API Gateway → Usuário (JWT + perfil)<br>

