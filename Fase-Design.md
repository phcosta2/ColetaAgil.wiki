# Fase de Design dos Serviços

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

## Serviço: Gestão de Coleta

### 1. Esquemas de Mensagens


Requisição
```json
{
  "tipoLixo": "orgânico",
  "regiao": "Zona Oeste",
  "destino": "Unidade de Reciclagem A",
  "coletorTelefone": "+5511988887777"
}
```
Resposta
```json
{
  "status": "formulario_enviado",
  "idSolicitacao": "COL-2025-001"
}
```

### 2. Interface do Serviço

| **Campo**         | **Descrição**                                                                 |
|-------------------|-------------------------------------------------------------------------------|
| **Endpoint**       | `/api/solicitar-coleta`                                                                 |
| **Método HTTP**    | `POST`                                                                       |
| **Autenticação**   | Sim                                                    |
| **Parâmetros**     | JSON                                                     |
| **Códigos de Resposta** | `200 OK` – sucesso<br>`400 Unauthorized` – credenciais inválidas<br>`500 Internal Server Error` – erro inesperado |

### 3. Políticas e SLA

Tempo máximo de resposta: 800ms

Validação automática de campos

Disponibilidade: 99,5%

Retorno 400 para campos inválidos

### 4. Diagrama de Realização
Usuário (Governo) → API Solicitação → Valida formulário → Compila parâmetros → Envia ao serviço de Geração de Rota

## Serviço: Geração de Rota

### 1. Esquemas de Mensagens

Requisição
```json
{
  "idSolicitacao": "COL-2025-001",
  "filtros": {
    "regiao": "Zona Oeste",
    "tipoLixo": "orgânico"
    "telefoneCondutor": "+5511999998888"
  }
}
```
Resposta
```json
{
  "rotaId": "ROTA-011",
  "pontos": [
    { "latitude": -23.547, "longitude": -46.636 },
    { "latitude": -23.549, "longitude": -46.639 }
  ],
  "tempoEstimado": "00:42:00"
}
```

### 2. Interface do Serviço

| **Campo**         | **Descrição**                                                                 |
|-------------------|-------------------------------------------------------------------------------|
| **Endpoint**       | `/api/gerar-rota`                                                                 |
| **Método HTTP**    | `POST`                                                                       |
| **Autenticação**   | Sim                                                    |
| **Parâmetros**     | JSON                                                     |
| **Códigos de Resposta** | `200 OK` – sucesso<br>`500 Internal Server Error` – erro inesperado |

### 3. Políticas e SLA

Tempo máximo: 1s

Algoritmo: ACO + Busca Tabu

Disponibilidade: 99,9%

Cache por 10 minutos

### 4. Diagrama de Realização

Serviço de Coleta → Geração de Rota → Processa dados → Gera rota → Retorna rota otimizada

## Serviço: Mapeamento de Rota

### 1. Esquemas de Mensagens

Requisição
```json
{
  "idSolicitacao": "COL-2025-001",
  "filtros": {
    "regiao": "Zona Oeste",
    "tipoLixo": "orgânico"
    "telefoneCondutor": "+5511999998888"
  }
}
```
Resposta
```json
{
  "status": "rota_enviada",
  "pushNotification": true
}
```

### 2. Interface do Serviço

| **Campo**         | **Descrição**                                                                 |
|-------------------|-------------------------------------------------------------------------------|
| **Endpoint**       | `/api/mapear-rota`                                                                 |
| **Método HTTP**    | `POST`                                                                       |
| **Autenticação**   | Sim                                                    |
| **Parâmetros**     | JSON                                                     |
| **Códigos de Resposta** | `200 OK` – sucesso<br>`499 Invalid number` – número inválido/inexistente<br>`500 Internal Server Error` – erro inesperado |

### 3. Políticas e SLA

Integração com API do Waze

Tempo máximo: 1.5s

Fallback para rota padrão

Envia push para o condutor

### 4. Diagrama de Realização

Geração de Rota → Mapeamento de Rota → API Waze → Push notification → Condutor

## Serviço: Gestão de Feedback

### 1. Esquemas de Mensagens

Requisição
```json
{
  "usuarioId": "CID-123",
  "regiao": "Zona Sul",
  "comentário": "Lixo acumulado na praça central da Liberdade n° 124",
  "tipo": "acúmulo"
  }
}
```
Resposta
```json
{
  "status": "feedback_recebido",
  "idFeedback": "FB-2025-003"
}
```
### 2. Interface do Serviço

| **Campo**         | **Descrição**                                                                 |
|-------------------|-------------------------------------------------------------------------------|
| **Endpoint**       | `/api/enviar-feedback`                                                                 |
| **Método HTTP**    | `POST`                                                                       |
| **Autenticação**   | Sim                                                    |
| **Parâmetros**     | JSON                                                     |
| **Códigos de Resposta** | `200 OK` – sucesso<br>`400 Unauthorized Credentials` – formulário com campos faltando <br>`500 Internal Server Error` – erro inesperado |

### 3. Políticas e SLA

Resposta rápida: < 500ms

Classificação automática com palavras-chave

Tolerância a erro de preenchimento leve

### 4. Diagrama de Realização

Cidadão → API Feedback → Valida e classifica → Armazena → Retorna ID