# Modelagem de Software Orientada a Serviços

### 1. Modelo ASIS

![ASIS](https://github.com/phcosta2/ColetaAgil/blob/main/ASIS-ASIS.drawio.png)

### 2. Modelo TOBE

![TOBE](https://github.com/phcosta2/ColetaAgil/blob/main/TOBE(1.0.0).png)

### 3. Diagrama de Casos de Uso

![CASOS DE USO](https://github.com/phcosta2/ColetaAgil/blob/main/CASOSDEUSO(1.0.0).png)


### 4. Tarefas

| Identificação | TAREFA-01: Enviar requisição de Coleta |
| -- | -- |
| **Função**| Enviar parâmetros de coleta para o modelo |
| **Atores** | Governo , Modelo (Sistema) |
| **Pré-condição** |  |
| **Pós-condição** | Modelo realizará uma geração de rota |
| Fluxo Principal | 1- O governo define parâmetros de coleta (região, tipo de lixo, volume de lixo coletado, posto de descarte do lixo, etc..).<br>2- O governo envia esses parametrôs de coleta para o sistema através de linha de código. |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

| Identificação | TAREFA-02: Gerar rota otimizada de coleta |
| -- | -- |
| **Função**| Gerar uma rota de coleta otimizada |
| **Atores** | Governo , Modelo (Sistema) |
| **Pré-condição** | Receber parâmetros de coleta do governo  |
| **Pós-condição** | Envio de rota aos coletores |
| Fluxo Principal | 1- O modelo interpreta os parametros recebidos.<br>2- O modelo aplica algoritmos de colônia de formigas e busca Tabu com base nos parametros recebidos. <br> 3 - O modelo gera uma rota genérica. <br> 4 - o modelo reexecuta ciclos de treinamento em um intervalo de 30segundos e escolher a melhor rota |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

| Identificação | TAREFA-03: Recebimento de rota de coleta pelo waze |
| -- | -- |
| **Função**| Mostrar ao coletor a rota de coleta |
| **Atores** | Coletor , Modelo (Sistema), API (Waze) |
| **Pré-condição** | Gerar uma rota de coleta |
| **Pós-condição** | Envio de rota aos coletores |
| Fluxo Principal | 1- O modelo envia a rota de coleta para a API do waze.<br> 2- A API do waze recebe a rota e encaminha para o condutor <br> 3 - O modelo gera uma rota genérica.<br> 4 - o modelo reexecuta ciclos de treinamento em um intervalo de 30segundos e escolher a melhor rota |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |


### 5. Regras de Negocio

RN01 - OS feedbacks serão fornecidos apenas por usuários logados no aplicativo

RN02 - O modelo poderá conduzir treinamento apenas nos momentos livre, isto é, quando feita uma solicitação de coleta ele deve parar seu treinamento e continuar

RN03 - O modelo deve gerar um caminho seguindo todas as otimizações enviadas pelo governo (região, lixo, rota, finalidade)

### 6. Requisitos não funcionais

RNF01 - O modelo será realizado usando os algoritmos de colônia de formigas e busca Tabu (Restrição de algoritmo)

RNF02 - O aplicativo deve suportar o trafego de pelo menos 1000 usuários simultâneos sem apresentar instabilidade (Desempenho e Escalabilidade)

RNF03 - O modelo e o aplicativo devem estar disponível 99% do tempo (Confiabilidade)

RNF04 - O aplicativo deve se comunicar com a API gov.br para realização de login (Interoperabilidade)