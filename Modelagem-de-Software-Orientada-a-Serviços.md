# Modelagem de Software Orientada a Serviços

### 1. Modelo ASIS

![ASIS](https://github.com/phcosta2/ColetaAgil/blob/main/ASIS-ASIS.drawio.png)

### 2. Modelo TOBE

![TOBE](https://github.com/phcosta2/ColetaAgil/blob/main/TOBE(1.1.0).png)

### 3. Diagrama de Casos de Uso

![CASOS DE USO](https://github.com/phcosta2/ColetaAgil/blob/main/CASOSDEUSO(1.0.0).png)


### 4. Tarefas
------------------------------------------------------------
| Identificação | TAREFA-01: Acessar o aplicativo (Governo) |
| -- | -- |
| **Função**| Acessar o aplicativo com as credenciais governamentais |
| **Atores** | Governo , Aplicativo |
| **Pré-condição** | Possuir uma conta gov.br com credenciais governamentais |
| **Pós-condição** | Acesso ao aplicativo com a interface de coleta |
| Fluxo Principal | 1- O usuário governamental instala e acessa o aplicativo. <br> 2 - O aplicativo solicitará o login através do gov.br. <br> 3 - O usuário governamental clica no botão gov.br e acessara a API do gov.br <br> 4 - O usuário governamental será redirecionado para uma janela da API gov.br e inserirá suas credenciais. <br> 5 - Após inserir login e senha a API validará com o servidor gov.br <br> 6 - Assim que validado a API gov.br fornecerá informações ao aplicativo (nome, sobrenome , CPF). <br> 7- O sistema providenciará acesso ao usuário governamental apenas para a interface de realizar coleta.  <br> |
| Fluxo Alternativo | - |
| Fluxo de Exceção | 5.1 - A API gov.br não encontrou essas credenciais na base de dados governamentais ou as credenciais não são de usuário governamental |

------------------------------------------------------------
| Identificação | TAREFA-02: Solicitar coleta |
| -- | -- |
| **Função**| Realizar uma solicitação customizada de coleta de lixo |
| **Atores** | Governo , Aplicativo |
| **Pré-condição** | Acesso ao aplicativo com credenciais governamentais  |
| **Pós-condição** | - |
| Fluxo Principal | 1 - O usuário governamental acessa a interface " solicitar coleta ". <br> 2 - O aplicativo enviará um formulário de coleta com alternativas de customização (tipo de lixo, região, destino , etc...) e número de celular do coletor . <br> 3 - O usuário governamental preenche e envia o formulário. <br> 4 - O aplicativo verifica se todos os dados foram inseridos. <br> |
| Fluxo Alternativo | 4.1 - O aplicativo verifica que há campos faltando no formulário e não permite o envio o formulário até que o usuário governamental preencha todos os campos |
| Fluxo de Exceção | - |
------------------------------------------------------------
| Identificação | TAREFA-03: Compilar parâmetros |
| -- | -- |
| **Função**| Compilar e interpretar os parâmetros recebido do usuário governamental pelo aplicativo para o modelo |
| **Atores** | Aplicativo , Modelo (Sistema) |
| **Pré-condição** | Receber parâmetros de coleta do usuário governamental |
| **Pós-condição** | Conversão dos parâmetros para uma linguagem que o modelo entende |
| Fluxo Principal | 1- O aplicativo converte os parâmetros recebidos da interface gráfica do mesmo para linguagem python. <br> 2 - O aplicativo empacota a mensagem compilada. <br> 3 - O aplicativo envia o pacote pela rede para o modelo. |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |
------------------------------------------------------------

| Identificação | TAREFA-04: Gerar rota otimizada de coleta |
| -- | -- |
| **Função**| Gerar uma rota de coleta otimizada. |
| **Atores** | Modelo, Waze, Aplicativo  |
| **Pré-condição** | Recebimento de parâmetros compilados pelo aplicativo |
| **Pós-condição** | Geração de rota otimizada |
| Fluxo Principal | 1 - O modelo recebe o pacote de dados do aplicativo com os parâmetros desejados. <br> 2 - O modelo interpreta os dados de coleta e aplica o algoritmo de colônia de formigas e busca tabo para esses filtros. <br> 3 - O modelo gera uma rota otimizada de coleta. <br> 4 - O modelo comunica a rota para a API do Waze e repassa o número de celular do condutor. |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

------------------------------------------------------------

| Identificação | TAREFA-05: Mapear rota |
| -- | -- |
| **Função**| Mapear a rota de coleta no waze |
| **Atores** | Modelo, Waze, Condutor |
| **Pré-condição** | Receber informações a API do waze |
| **Pós-condição** | Geração de mapa no Waze |
| Fluxo Principal | 1 - O Waze recebe requisição de mensagem pela sua API. <br> 2 - O Waze interpreta a mensagem recebida. <br> 3 - O Waze monta o mapa e envia para o celular do condutor uma _push notification_. |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

------------------------------------------------------------

| Identificação | TAREFA-06: Realizar rota de coleta |
| -- | -- |
| **Função**| Executar a rota de coleta de lixo conforme indicado pelo modelo. |
| **Atores** | Coletor,  Waze. |
| **Pré-condição** | O condutor recebe o caminho a ser percorrido em seu celular por uma _push notification_. |
| **Pós-condição** | A coleta de lixo é realizada nos pontos designados, e o trajeto finaliza no local de descarte.  |
| Fluxo Principal | 1- O condutor recebe a rota de coleta em seu aplicativo Waze.<br> 2- O condutor segue o trajeto indicado pelo Waze. <br>3 - Os pontos de coleta de lixo são marcados no mapa, e o destino final é o local de descarte dos resíduos. 4 - Durante a etapa de coleta rastreadores no mapa retornarão o local do caminhão atualmente e os pontos já coletados.<br> |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

| Identificação | TAREFA-05: Realizar rota de coleta |
| -- | -- |
| **Função**| Coletar o lixo nos pontos designados ao longo da rota de coleta. |
| **Atores** | Coletor, API Waze |
| **Pré-condição** | O veículo de coleta deve estar na rota designada, e os coletores devem estar preparados para realizar a coleta. |
| **Pós-condição** | O lixo é coletado corretamente e transportado até o local de descarte.  |
| Fluxo Principal | 1- O veículo de coleta chega ao ponto designado conforme indicado na rota.<br> 2- Os coletores recolhem os resíduos dos recipientes (lixeiras, contêineres, sacos). <br> 3 - O lixo é depositado no caminhão de coleta. <br>4 - O veículo segue para o próximo ponto de coleta até completar a rota.<br> 5 - Após a finalização da rota, o lixo é transportado ao local de descarte apropriado. |
| Fluxo Alternativo |  2.1 - Caso um ponto de coleta não tenha lixo disponível, a equipe segue para o próximo ponto sem interrupções. |
| Fluxo de Exceção | - |

| Identificação | TAREFA-06: Atualizar em Tempo Real a Área Coletada |
| -- | -- |
| **Função**| Registrar automaticamente as áreas onde a coleta de lixo já foi realizada. |
| **Atores** | Coletor, Modelo (Sistema), Governo. |
| **Pré-condição** | O sistema deve estar conectado ao sensor de GPS do veículo de coleta |
| **Pós-condição** | A área coletada é atualizada em tempo real no sistema, permitindo monitoramento e otimização da rota.  |
| Fluxo Principal | 1- O veículo de coleta inicia a rota seguindo as direções do sistema de navegação.<br> 2- À medida que a equipe realiza a coleta nos pontos designados, o sistema identifica automaticamente os locais concluídos via GPS. |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

| Identificação | TAREFA-07: Acompanhamento da Coleta de Lixo |
| -- | -- |
| **Função**| Monitorar em tempo real o andamento da coleta de lixo e registrar o status da operação. |
| **Atores** | Coletor, Modelo (Sistema), Governo. |
| **Pré-condição** | O sistema deve estar conectado ao sensor de GPS do veículo de coleta |
| **Pós-condição** | - |
| Fluxo Principal | 1- O governo receberá atualizações (prompt do modelo) as áreas que o caminhão de coleta passou. |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

| Identificação | TAREFA-08: Acessar o aplicativo |
| -- | -- |
| **Função**| Acessar o aplicativo |
| **Atores** | Cidadão  (Aplicativo), Aplicativo |
| **Pré-condição** | - |
| **Pós-condição** | Acesso ao aplicativo |
| Fluxo Principal | 1- O usuário instala e acessa o aplicativo. <br> 2 - O aplicativo solicitará o login através do gov.br. <br> 3 - O usuário clica no botão gov.br e acessara a API do gov.br <br> 4 - O usuário será redirecionado para uma janela da API gov.br e inserirá suas credenciais. <br> 5 - Após inserir login e senha a API validará com o servidor gov.br <br> 6 - Assim que validado a api gov.br fornecerá informações ao aplicativo (nome, sobrenome , CPF). <br> 7- O sistema providenciará acesso ao usuário.  <br> |
| Fluxo Alternativo | - |
| Fluxo de Exceção | 4.1 - O usuário forneceu um login e sena incorretos para a API gov.br |

| Identificação | TAREFA-09: Enviar formulário |
| -- | -- |
| **Função**| Enviar feedbacks da coleta na região |
| **Atores** | Cidadão  (Aplicativo), Aplicativo |
| **Pré-condição** | Acesso ao aplicativo |
| **Pós-condição** | - |
| Fluxo Principal | 1- O usuário acessa a opção "enviar feedback". <br> 2 - O aplicativo mostrará um formulário para o usuário preencher. <br> 3 - O usuáio preenche o formulário e envia <br> |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

| Identificação | TAREFA-10: Receber formulário |
| -- | -- |
| **Função**| Receber a validar formulário |
| **Atores** | Cidadão  (Aplicativo), Aplicativo |
| **Pré-condição** | Receber formulário |
| **Pós-condição** | - |
| Fluxo Principal | 1- Recebe o formulário do usuário. <br> 2 - Valida se há campos faltando. <br> 3 - Verifica contexto do formulário (região que foi enviada, local da ocorrência , etc.) |
| Fluxo Alternativo | - |
| Fluxo de Exceção | 2.1 - Se há campos faltando no formulário, o mesmo é descartado. <br> 3.1 - Se o contexto do formulário for inválido, o mesmo é descartado. |

| Identificação | TAREFA-11: Treinar modelo |
| -- | -- |
| **Função**| Treinar o modelo |
| **Atores** | Modelo, Aplicativo , Governo |
| **Pré-condição** | - |
| **Pós-condição** | - |
| Fluxo Principal | 1- O modelo realizará treinamento constante com base nas possibilidades de rota . |
| Fluxo Alternativo | 1- O modelo realizará treinamento constante com base nas possibilidades de rota .<br> 2- O modelo recebe dados do aplicativo. <br> 3 - O modelo adiciona essas variáveis e continua seu treinamento.. <br>  |
| Fluxo de Exceção | 1.1 - O modelo recebe requisição de coleta do governo. <br> 2.1 - O modelo para seu treinamento e realiza o subfluxo de coleta de lixo. |

| Identificação | TAREFA-12: Tratar dados do cliente |
| -- | -- |
| **Função**| Tratar dados do cliente  |
| **Atores** | Modelo, Aplicativo |
| **Pré-condição** | Recebimento do formulário do aplicativo |
| **Pós-condição** | - |
| Fluxo Principal | 1- O modelo recolherá dados do report do aplicativo e fará uma classificação da informação (muito lixo, pouco lixo acumulado) . 2 - O modelo incorporará essa variável para seus futuros treinamentos. |
| Fluxo Alternativo |  - |
| Fluxo de Exceção | - |


### 5. Regras de Negocio

1. RN01 - Restrição de Feedback
* Os feedbacks sobre a coleta de lixo e o sistema só podem ser fornecidos por usuários que estejam logados no aplicativo.

* Caso um usuário tente enviar feedback sem estar autenticado, o sistema deverá exibir uma mensagem informando a necessidade de login.

2. RN02 - Prioridade do Modelo para Coletas
* O modelo de inteligência do sistema poderá conduzir treinamentos apenas nos momentos livres, isto é enquanto não estiver no processo de coleta, assim como comtemplado no fluxo.

* Sempre que uma nova solicitação de coleta for feita, o treinamento será interrompido imediatamente para que o modelo retome a execução da rota de coleta.

* Após a conclusão da coleta, o treinamento será retomado.

3. RN03 - Otimização de Rotas com Diretrizes Governamentais

* O modelo de rotas deve considerar todas as otimizações enviadas pelos órgãos governamentais (região, tipo de lixo, rota, finalidade)

* Caso novas otimizações sejam adicionadas pelo governo, o sistema deve ser capaz de incorporá-las.

4. RN04 - Acesso ao Waze e Recebimento da Rota de Coleta
* O condutor deve ter acesso ao Waze para visualizar a rota de coleta.

* A rota deve ser previamente definida e enviada ao aplicativo do condutor.

5. RN05 - Integração com GPS para Atualização da Área Coletada
* O sistema deve estar conectado ao GPS do veículo para atualizar automaticamente a área coletada.

* Em caso de falha na atualização automática, o condutor deve ter a opção de marcar manualmente os pontos de coleta no sistema.

6. RN06 - Monitoramento em Tempo Real da Coleta
* O sistema deve permitir o acompanhamento em tempo real da coleta de lixo por meio da integração com o Waze.

* O governo terá acesso progresso da rota.

* Em caso de atrasos, bloqueios ou desvios, o sistema deve permitir intervenções para ajuste da rota.

### 6. Requisitos não funcionais

RNF01 - O modelo será realizado usando os algoritmos de colônia de formigas e busca Tabu (Restrição de algoritmo)

RNF02 - O aplicativo deve suportar o trafego de pelo menos 1000 usuários simultâneos sem apresentar instabilidade (Desempenho e Escalabilidade)

RNF03 - O modelo e o aplicativo devem estar disponível 99% do tempo (Confiabilidade)

RNF04 - O aplicativo deve se comunicar com a API gov.br e Waze para realização de login e enviar percurso respectivamente (Interoperabilidade)