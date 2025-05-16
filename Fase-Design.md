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
    "nome": "Pedro Costa",
    "cpf": "12345678900",
    "tipo": "comum"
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

|**Operações Agregadas:**|
|-------------------|
| 1. Obter login via gov.br|
| 2. Validar credenciais |
| 3. Obter dados do usuário|

#### 1. Obter login via gov.br
#### Request
```json
{
  "redirect_uri": "https://app.coletaagil.gov.br/auth/callback"
}
```
#### Reply
```json
{
  "url_autenticacao": "https://sso.gov.br/oauth2/authorize?...",
  "client_id": "coletaagil"
}
```
#### 2. Validar credenciais
#### Request
```json
{
  "authorization_code": "abc123xyz456",
  "redirect_uri": "https://app.coletaagil.gov.br/auth/callback"
}
```
#### Reply
```json
{
  "access_token": "eyJhbGciOiJIUzI1...",
  "token_type": "JWT",
  "expires_in": 3600
}
```
#### 3. Obter dados do usuário
#### Request
```json
{
 "authorization": "JWT eyJhbGciOiJIUzI1..."
}
```
#### Reply
```json
{
  "nome": "Pedro Costa",
  "cpf": "12345678900",
  "tipo_usuario": "comum",
  "email": "unifpcosta@fei.edu.br"
}
```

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

|**Operações Agregadas:**|
|-------------------|
| 1. Enviar formulário de coleta|
| 2. Validar formulário de coleta|
| 3. Converter parâmetros |
| 4. Empacotar e enviar para o modelo|

#### 1. Enviar formulário de coleta
#### Request
```json
{
  "tipoLixo": "orgânico",
  "regiao": "Zona Oeste",
  "destino": "Unidade de Reciclagem A",
  "coletorTelefone": "+5511988887777"
}
```
#### Reply
```json
{
  "status": "formulario_enviado",
  "idSolicitacao": "COL-2025-001"
}
```
#### 2. Validar formulário de coleta
#### Request
```json
{
  "tipoLixo": "orgânico",
  "regiao": "",
  "destino": "Unidade A",
  "coletorTelefone": "+5511988887777"
}
```
#### Reply
```json
{
  "status": "valido",
  "mensagem": {
  "tipoLixo": "orgânico",
  "regiao": "",
  "destino": "Unidade A",
  "coletorTelefone": "+5511988887777"
  }
}
```
#### 3. Converter parâmetros
#### Request
```json
{
"mensagem": {
  "tipoLixo": "orgânico",
  "regiao": "Zona Oeste",
  "destino": "Unidade de Reciclagem A"
  }
}
```
#### Reply
```json
{
  "status": "convertida",
  "mensagem": "01100000111 010101010  0001111 0110110"
}
```
#### 4. Empacotar e enviar para o modelo
#### Request
```json
{
"mensagem": "01100000111 010101010  0001111 0110110"
}
```
#### Reply
```json
{
  "status": "enviado",
  "mensagem": "01100000111 010101010  0001111 0110110"
  "key": "01100"
  "checksum": "Ok"
}
```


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

| **Operações Agregadas:**                           |
|---------------------------------------------------|
| 1. Receber pacote de dados                         |
| 2. Interpretar parâmetros                          |
| 3. Executar algoritmos de otimização (ACO + Tabu) |
| 4. Comunicar rota à API do Waze                    |

#### 1. Receber pacote de dados  
#### Request
```json
{
  "idSolicitacao": "COL-2025-001",
  "parametros": {
    "regiao": "Zona Oeste",
    "tipoLixo": "orgânico",
    "destino": "Unidade de Reciclagem A"
  }
}
```
#### Reply
```json
{
  "status": "pacote_recebido",
  "idProcessamento": "PROC-2025-1001"
}
```

#### 2. Interpretar parâmetros 
#### Request
```json
{
  "idProcessamento": "PROC-2025-1001"
}
```
#### Reply
```json
{
  "status": "parametros_interpretados",
  "dadosParaOtimizar": {
    "zona": "ZN-OE",
    "tipoColeta": "organic",
    "destinoCodigo": "URA-001"
  }
}
```
#### 3. Executar algoritmos de otimização (ACO + Tabu)
#### Request
```json
{
  "dadosParaOtimizar": {
    "zona": "ZN-OE",
    "tipoColeta": "organic",
    "destinoCodigo": "URA-001"
  }
}
```
#### Reply
```json
{
  "status": "rota_gerada",
  "rota": {
    "rotaId": "ROTA-001",
    "pontos": [
      {"latitude": -23.547, "longitude": -46.636},
      {"latitude": -23.549, "longitude": -46.639}
    ],
    "tempoEstimado": "00:42:00"
  }
}
```

#### 3. 4. Comunicar rota à API do Waze
#### Request
```json
{
  "rotaId": "ROTA-001",
  "pontos": [
    {"latitude": -23.547, "longitude": -46.636},
    {"latitude": -23.549, "longitude": -46.639}
  ],
  "telefoneCondutor": "+5511999998888"
}
```
#### Reply
```json
{
  "status": "rota_enviada_waze",
  "pushNotification": true
}
```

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

| **Operações Agregadas:**                        |
|------------------------------------------------|
| 1. Solicitar rota à API do Waze                 |
| 2. Exibir mapa para condutor                    |
| 3. Atualizar status da coleta em tempo real     |

#### 1. Solicitar rota à API do Waze 
#### Request
```json
{
  "rotaId": "ROTA-001",
  "pontos": [
    {"latitude": -23.547, "longitude": -46.636},
    {"latitude": -23.549, "longitude": -46.639}
  ]
}
```
#### Reply
```json
{
  "status": "rota_enviada_waze",
  "tempoEstimado": "00:42:00"
}
```
#### 2. Exibir mapa para condutor 
#### Request
```json
{
  "rotaId": "ROTA-001",
  "pontos": [
    {"latitude": -23.547, "longitude": -46.636},
    {"latitude": -23.549, "longitude": -46.639}
  ],
  "tempoEstimado": "00:42:00"
}
```
#### Reply
 Não temos pois é uma ação do cliente 
```
#### 3. Atualizar status da coleta em tempo real
#### Request
```json
{
  "rotaId": "ROTA-001",
  "pontoAtual": {
    "latitude": -23.548,
    "longitude": -46.637
  },
  "status": "ponto_coletado",
  "timestamp": "2025-05-16T10:30:00Z"
}
```
#### Reply
```json
{
  "status": "atualizacao_recebida",
  "proximoPonto": {
    "latitude": -23.549,
    "longitude": -46.639
  }
}
```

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

| **Operações Agregadas:**           |
|-----------------------------------|
| 1. Receber formulário do cidadão  |
| 2. Validar campos e contexto      |
| 3. Tratar e categorizar os dados  |

#### 1. Receber formulário do cidadão
#### Request
```json
{
  "usuarioId": "CID-123",
  "regiao": "Zona Sul",
  "comentario": "Lixo acumulado na praça central",
  "tipo": "acúmulo"
}
```
#### Reply
```json
{
  "status": "feedback_recebido",
  "idFeedback": "FB-2025-003"
}
```
#### 2. Validar campos e contexto
#### Request
```json
{
  "usuarioId": "CID-123",
  "regiao": "",
  "comentario": "Lixo acumulado na praça central",
  "tipo": "acúmulo"
}
```
#### Reply
```json
{
  "status": "erro_validacao",
  "mensagem": "Campo 'regiao' é obrigatório."
}
```
#### 3. Tratar e categorizar os dados

#### Request
```json
{
  "usuarioId": "CID-123",
  "regiao": "Zona Sul",
  "comentario": "Lixo acumulado na praça central",
  "tipo": "acúmulo"
}
```
#### Reply
```json
{
  "status": "feedback_processado",
  "categoria": "Acúmulo excessivo",
  "prioridade": "Alta"
}
```



### 3. Políticas e SLA

Resposta rápida: < 500ms

Classificação automática com palavras-chave

Tolerância a erro de preenchimento leve

### 4. Diagrama de Realização

Cidadão → API Feedback → Valida e classifica → Armazena → Retorna ID

## Serviço: Aprendizado Contínuo

### 1. Esquemas de Mensagens

Requisição
```json
{
  "dadosTreinamento": [
    {
      "regiao": "Zona Sul",
      "tipo": "acúmulo",
      "intensidade": "alta",
      "timestamp": "2025-05-16T10:00:00Z"
    },
    {
      "regiao": "Zona Norte",
      "tipo": "reciclável",
      "intensidade": "média",
      "timestamp": "2025-05-16T09:00:00Z"
    }
  ]
}
```
Resposta
```json
{
  "status": "treinamento_iniciado",
  "idProcesso": "TRAIN-2025-1001"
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

| **Operações Agregadas:**           |
|-----------------------------------|
| 1. Treinar o modelo com novos dados  |
| 2. Incorporar variáveis      |
| 3. Gerenciar interrupções de treinamento  |

#### 1. Treinar o modelo com novos dados
#### Request
```json
{
  "dadosTreinamento": [
    {
      "regiao": "Zona Sul",
      "tipo": "acúmulo",
      "intensidade": "alta",
      "timestamp": "2025-05-16T10:00:00Z"
    }
  ]
}
```
#### Reply
```json
{
  "status": "treinamento_iniciado",
  "idProcesso": "TRAIN-2025-1001"
}
```
#### 2. Incorporar variáveis
#### Request
```json
{
  "variaveis": {
    "tempoColeta": 35,
    "volumeLixo": 120,
    "condicoesClimaticas": "chuva"
  }
}
```
#### Reply
```json
{
  "status": "variaveis_incorporadas",
  "detalhes": "Variáveis integradas com sucesso."
}
```
#### 3. Gerenciar interrupções de treinamento
#### Request
```json
{
  "variaveis": {
    "tempoColeta": 35,
    "volumeLixo": 120,
    "condicoesClimaticas": "chuva"
  }
}
```
#### Reply
```json
{
  "status": "treinamento_pausado",
  "mensagem": "O treinamento foi pausado devido a Manutenção programada."
}
```

### 3. Políticas e SLA

Execução assíncrona

Tolerância a interrupção

Atualização incremental baseada em feedbacks e coletas

Serviço de Feedback / Coleta → Aprendizado Contínuo → Atualiza modelo interno → Log de atualização