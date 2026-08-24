# AZ Assistant — Manual e Documentação Técnica do Produto

Este documento detalha as especificações técnicas, arquitetura de software, fluxos operacionais, regras de negócio e requisitos funcionais da aplicação **AZ Assistant**, baseada no mapeamento e engenharia reversa do código-fonte.

---

## 1. Informações do Produto

- **Nome do Produto:** AZ Assistant
- **Público-Alvo:** Analistas de suporte, analistas de NOC (Network Operations Center) e equipes de Service Desk da AZ TECH.
- **Objetivo:** Fornecer monitoramento ativo e em tempo real de chamados pendentes no sistema OTRS, gerando notificações sonoras e visuais instantâneas para evitar violações de acordos de nível de serviço (SLA) de incidentes críticos.
- **Visão Geral:** O AZ Assistant é um assistente de produtividade desktop com interface gráfica integrada a daemons CLI e API REST Flask. Ele se conecta de forma segura à API do OTRS, obtendo a listagem de chamados sob responsabilidade ou abertos nas filas monitoradas. Ao rastrear o estado dos chamados localmente em arquivos de cache JSON, a aplicação notifica os analistas sobre novos chamados, chamados atribuídos, inatividade e novas mensagens de clientes. O aplicativo minimiza-se para a bandeja do sistema (System Tray) para manter sua operação contínua e silenciosa em segundo plano.

---

## 2. Escopo

### 2.1 O sistema abrange
- Autenticação de usuários analistas contra a API do OTRS.
- Sincronização em tempo real das filas de atendimento selecionadas em ciclos de temporizador configuráveis.
- Mecanismo de identificação automática de chamados de interesse direto do analista (zona de "interseção").
- Alertas visuais flutuantes temporários ([CornerToast](AZAssistant/src/app/ui/popups/corner_toast.py)) e acústicos em transições e novos eventos de chamados.
- Reset de status de visualização local ao receber novas respostas ou notas de clientes (forçando nova leitura).
- Carregamento assíncrono e exibição do histórico de notas (artigos) associado a cada chamado.
- Destacamento automático de links de incidentes gerados por ferramentas de monitoramento como Zabbix e AZMon.
- Criptografia local de credenciais do usuário utilizando a API nativa DPAPI do Windows com fallback base64.
- Minimização forçada para a bandeja do sistema (System Tray) com atualização dinâmica de badges de status no ícone e descrições rápidas de tooltip.
- Filtragem local ágil baseada em texto livre e segmentação pré-definida.
- Daemon CLI ([listener.py](AZAssistant/src/listener.py)) para monitoramento e impressão de eventos diretamente no terminal de comandos.

### 2.2 O sistema não abrange
- **Apontamento e gerenciamento de tempo de atendimento (cronômetro):** Funcionalidades de gravação de tempo de sessões e histórico de apontamento são declaradas **fora de escopo** para este produto e não são cobertas na documentação.
- Criação de novos chamados no OTRS a partir da interface do AZ Assistant.
- Alteração direta de propriedades cadastrais do chamado (como alteração de filas, status de encerramento ou transferência de atendente) de dentro da interface do aplicativo.
- Interações de escrita no banco de dados corporativo do OTRS (a aplicação atua em nível estritamente de leitura em relação ao servidor do OTRS).

---

## 3. Documento de Requisitos do Produto

### 3.1 Objetivo do produto
Centralizar a vigilância de incidentes abertos sob filas NOC no OTRS, garantindo que novos chamados e interações com clientes recebam atenção imediata da equipe de suporte sem a necessidade de atualizar páginas web manualmente.

### 3.2 Requisitos Funcionais
- **RF-001 — Login e Conexão OTRS:** O sistema deve validar as credenciais informadas no OTRS conectando-se ao host via HTTPS.
- **RF-002 — Memorização Criptografada de Credenciais:** O sistema deve salvar o nome de usuário, a lista de filas e a senha (utilizando Windows DPAPI) em arquivo JSON no disco local.
- **RF-003 — Configuração Interativa de Filas:** O sistema deve permitir que o analista selecione quais filas monitorar por meio de checkboxes em uma janela modal de configurações.
- **RF-004 — Sincronização Periódica de Chamados:** O sistema deve buscar e atualizar de forma concorrente chamados ativos em laço temporal em segundo plano.
- **RF-005 — Classificação de Atendimento (Interseção):** O sistema deve mapear se os chamados estão na interseção do atendente (unlocked ou atribuídos ao próprio usuário logado).
- **RF-006 — Notificação Sonora e Visual de Eventos:** O sistema deve jogar sons nativos e exibir toasts visuais na tela para novos chamados ou chamados atribuídos.
- **RF-007 — Notificação de Mensagem de Cliente:** O sistema deve identificar novos artigos anexados por clientes e notificar o atendente com aviso destacado.
- **RF-008 — Re-alarme de Inatividade:** O sistema deve disparar novos alarmes visuais e sonoros para chamados monitorados inativos por mais de 15 minutos.
- **RF-009 — Silenciamento de Alerta (Clique de Visualização):** O sistema deve suspender alertas ativos e re-alarmes temporariamente assim que o analista interagir e abrir o chamado no app.
- **RF-010 — Exibição do Histórico de Notas:** O modal de detalhes do chamado deve listar em uma aba dinâmica o histórico de notas e e-mails associados ao ticket, carregados assincronamente da API do OTRS.
- **RF-011 — Acesso Rápido a Incidentes:** O sistema de renderização de artigos deve varrer o corpo de texto por expressões regulares de URLs. Caso contenham palavras-chave ligadas a alertas Zabbix ou AZMon, renderiza um botão de incidente para fácil acesso.
- **RF-012 — Execução Persistente em Background:** Ao fechar a janela principal, o aplicativo deve se minimizar para a bandeja do sistema de forma silenciosa.
- **RF-013 — Busca e Filtragem:** O analista deve conseguir realizar filtros rápidos sobre a listagem de chamados, digitando texto livre na barra de pesquisa e selecionando opções segmentadas de visualização.

### 3.3 Requisitos Não Funcionais
- **RNF-001 — Framework de Interface Gráfica:** A interface gráfica deve ser desenvolvida em Python 3 utilizando a biblioteca CustomTkinter para renderização de telas em modo escuro (Dark Mode).
- **RNF-002 — Persistência Sem Banco de Dados:** O sistema deve manter configurações e controle de notificações em formato JSON gravados em disco local.
- **RNF-003 — Segurança no Armazenamento:** A senha do OTRS deve ser protegida com criptografia em nível de sistema operacional (DPAPI) sob a DLL `crypt32.dll` do Windows.
- **RNF-004 — Otimização de Conexões de Rede:** O carregamento concorrente dos dados detalhados de múltiplos chamados deve utilizar threads concorrentes limitadas a 12 workers.
- **RNF-005 — Portabilidade Standalone:** O sistema deve ser compilado e executado como um executável binário empacotado (`.exe`) via PyInstaller.
- **RNF-006 — Tratamento de Contingência de Áudio e Bandeja:** Caso o sistema seja iniciado em plataformas sem `winsound` ou `pystray`, deve executar rotinas de fallback sem interromper o fluxo da aplicação.

### 3.4 Premissas e Restrições
- O analista deve possuir acesso à rede corporativa/VPN onde reside a API do OTRS.
- O webservice `ZabbixIntegrator` deve estar corretamente configurado no servidor OTRS.
- **Restrição de Carga:** A sincronização detalhada é limitada aos 60 chamados ativos mais recentes para evitar sobrecarga no servidor OTRS e gargalos na rede local.

---

## 4. Regras de Negócio

### RN-001 — Consulta de Chamados Ativos
- **Identificador:** RN-001
- **Nome:** Consulta de Chamados Ativos
- **Descrição:** O sistema busca chamados ativos para fins de exibição e controle de alertas.
- **Condição para execução:** Disparada automaticamente a cada ciclo temporal ou de forma manual via botão "Atualizar".
- **Comportamento esperado:** Executa busca no endpoint `TicketSearch` do OTRS para as filas monitoradas, filtrando chamados nos estados `new`, `open`, `pending auto` e `pending reminder`. Mapeia os dados detalhados paralelos utilizando `ThreadPoolExecutor` limitado aos primeiros 60 chamados retornados.
- **Exceções:** Falhas de rede ou credenciais inválidas suspendem a busca, atualizando o rótulo de status com mensagem de erro.
- **Componentes envolvidos:** [OTRSService](AZAssistant/src/app/services/otrs_service.py), [AZNocAssistApp](AZAssistant/src/app/ui/app.py).

### RN-002 — Detecção de Chamados na Interseção
- **Identificador:** RN-002
- **Nome:** Detecção de Chamados na Interseção
- **Descrição:** Classifica se o chamado pertence à área de ação direta do analista.
- **Condição para execução:** Avaliado a cada retorno de dados da busca do OTRS.
- **Comportamento esperado:** Define que um chamado está na interseção se a sua propriedade `Lock` for `'unlock'` **OU** se a propriedade `Owner` / `OwnerID` for compatível com o e-mail ou prefixo de usuário do analista logado.
- **Exceções:** Nenhuma.
- **Componentes envolvidos:** [OTRSService](AZAssistant/src/app/services/otrs_service.py), [utils.py](AZAssistant/src/app/core/utils.py) (função `is_owned_by_user`).

### RN-003 — Alerta de Novo Chamado na Monitorada
- **Identificador:** RN-003
- **Nome:** Alerta de Novo Chamado na Monitorada
- **Descrição:** Dispara notificação ao analista para chamados que acabam de ficar disponíveis.
- **Condição para execução:** Um chamado que não constava no registro local de monitoramento ou que não estava na interseção é identificado na interseção de monitoramento.
- **Comportamento esperado:** Define a razão de notificação como `NEW_TICKET` (se desbloqueado) ou `OWNER_CHANGED` (se atribuído ao analista). Marca a flag de silenciamento local `is_clicked = False`, zera `cycles = 0` e `idle_alert_level = 0`. Dispara o som `SystemExclamation` e renderiza um popup Toast.
- **Exceções:** Se o recurso de áudio falhar, emite um bipe de contingência de 1000Hz por 400ms.
- **Componentes envolvidos:** [OTRSService](AZAssistant/src/app/services/otrs_service.py), [NotificationService](AZAssistant/src/app/services/notification_service.py), [CornerToast](AZAssistant/src/app/ui/popups/corner_toast.py).

### RN-004 — Alerta de Nova Interação de Cliente
- **Identificador:** RN-004
- **Nome:** Alerta de Nova Interação de Cliente
- **Descrição:** Notifica o analista quando o cliente envia mensagens em chamados sob monitoramento.
- **Condição para execução:** O chamado está na interseção, e a ID do último artigo cujo remetente seja do tipo `'customer'` ou o artigo seja `'webrequest'`/`'phone'` é superior ao valor histórico persistido em `tickets_state.json`.
- **Comportamento esperado:** Atualiza a ID máxima do cliente no estado local, marca a flag `has_unread_interaction = True` e redefine `is_clicked = False` (interrompe o silenciamento). Dispara som de alerta e exibe toast com a razão `CUSTOMER_INTERACTION`.
- **Exceções:** Caso a ID local seja zero, realiza inicialização silenciosa na primeira leitura para evitar falsos positivos.
- **Componentes envolvidos:** [OTRSService](AZAssistant/src/app/services/otrs_service.py), [NotificationService](AZAssistant/src/app/services/notification_service.py), [CornerToast](AZAssistant/src/app/ui/popups/corner_toast.py).

### RN-005 — Silenciamento por Visualização (Clique do Analista)
- **Identificador:** RN-005
- **Nome:** Silenciamento por Visualização (Clique do Analista)
- **Descrição:** Permite que o analista registre que tomou conhecimento do chamado, silenciando alertas sonoros de novas notificações.
- **Condição para execução:** O analista clica em "Abrir" no card de chamado ou abre a janela de detalhes do ticket.
- **Comportamento esperado:** Define no estado local `clicked = True` e `clicked_at = agora`. Também inicializa localmente a marcação `last_interaction_at = agora` e `idle_alert_level = 0`. Remove o ticket da fila segmentada de "Desbloqueados Pendentes" e suspende alertas de notificações anteriores.
- **Diferença Conceitual Crítica:** Esta ação é puramente local e serve apenas para o analista indicar que visualizou a notificação. **Não representa uma ação de trabalho (interação real) no OTRS**. O temporizador de inatividade começará a contar a partir deste momento.
- **Exceções:** Nenhuma.
- **Componentes envolvidos:** [AZNocAssistApp](AZAssistant/src/app/ui/app.py), [TicketStateRepository](AZAssistant/src/app/repositories/ticket_state_repository.py).

### RN-006 — Re-alarme por Ociosidade (Inatividade do Chamado)
- **Identificador:** RN-006
- **Nome:** Re-alarme por Ociosidade (Inatividade do Chamado)
- **Descrição:** Monitora o tempo sem ações reais do atendente ou novas interações de clientes no OTRS.
- **Condição para execução:** Chamado na interseção, silenciado (`is_clicked == True`), e o tempo decorrido desde `last_interaction_at` excede os limites definidos.
- **Comportamento esperado:** Se o tempo decorrido sem interação atingir 15 minutos, dispara o primeiro alerta (`idle_alert_level = 15`). Após isso, a verificação passa a disparar a partir de 45 minutos em incrementos de 15 minutos (45m, 60m, 75m, etc.), pulando a marca de 30 minutos.
- **Fator de Inatividade:** Se o analista apenas visualizou o chamado (RN-005) mas não registrou uma nota ou alteração no OTRS, ele será alertado por inatividade ao final de 15 minutos, pois "visualizar" não reinicia o tempo de interação de trabalho real.
- **Exceções:** Nenhuma.
- **Componentes envolvidos:** [OTRSService](AZAssistant/src/app/services/otrs_service.py), [NotificationService](AZAssistant/src/app/services/notification_service.py).

### RN-007 — Reset de Ociosidade por Ação de Trabalho (Interação Real)
- **Identificador:** RN-007
- **Nome:** Reset de Ociosidade por Ação de Trabalho (Interação Real)
- **Descrição:** Detecta atividades de suporte reais feitas pelo analista no OTRS para reiniciar o cronômetro de inatividade.
- **Condição para execução:** Sincronização periódica ativa (RN-001).
- **Comportamento esperado:** O sistema verifica se o chamado teve alguma ação real do analista. Reinicia o contador `idle_alert_level = 0` e redefine `last_interaction_at` para a data da ação caso seja detectada alguma das seguintes atividades de trabalho:
  1. Mudança de `Lock` (ex: de unlocked para locked) ou mudança de `Owner` (atribuição de proprietário) no OTRS.
  2. Criação de um novo artigo/nota no OTRS assinado por um analista (onde `SenderType == "agent"`) que possua data de criação posterior ao `last_interaction_at` localmente registrado.
- **Diferença Conceitual Crítica:** Apenas estas ações reais de trabalho no OTRS impedem novos re-alarmes por inatividade. Visualizar ou manter a tela aberta sem ações no OTRS não reinicia o ciclo de inatividade.
- **Exceções:** Nenhuma.
- **Componentes envolvidos:** [OTRSService](AZAssistant/src/app/services/otrs_service.py).

---

## 5. Fluxos de Negócio

O ciclo de vida de um chamado monitorado pelo AZ Assistant baseia-se na detecção de eventos de interesse, na sinalização de avisos e no rastreamento de ações locais e de rede. 

### 5.1 Diagrama de Fluxo Operacional (Workflow)

```mermaid
flowchart TD
    A[Novo Chamado no OTRS] --> B{Na Interseção? lock=unlock ou owner=analista}
    B -- NÃO --> C[Ignorar Alertas / Aguardar atualizações]
    B -- SIM --> D[Disparar NEW_TICKET / OWNER_CHANGED]
    D --> E[Aba de Chamados Pendentes]
    E --> F[Analista clica em Visualizar / Abrir no App]
    F --> G[Cria clicked_at / Inicia Temporizador de Ociosidade]
    
    G --> H{Sincronização detecta novo evento?}
    
    H -- "Mensagem de Cliente" --> I[Disparar CUSTOMER_INTERACTION]
    I --> F
    
    H -- "Ação no OTRS (Agent Note / Lock)" --> J[Reset de Ociosidade (RN-007)]
    J --> G
    
    H -- "Sem novas ações (Ociosidade)" --> K{Tempo ocioso >= 15 min?}
    K -- SIM --> L[Disparar TICKET_IDLE (15m)]
    L --> M{Ação realizada no OTRS?}
    M -- SIM --> J
    M -- NÃO --> N{Tempo ocioso >= 45 min?}
    N -- SIM --> O[Disparar TICKET_IDLE (45m, 60m, 75m...)]
    O --> M
    N -- NÃO --> H
    K -- NÃO --> H
```

### 5.2 Narrativa dos Estados Operacionais

1. **Descoberta do Chamado:** O chamado ativo entra nas filas do OTRS. Se estiver livre para captura (`Lock == "unlock"`) ou for designado ao analista logado, o app emite alertas sonoros e notifica via popup Corner Toast.
2. **Visualização Inicial (Snooze):** O analista clica no card. O chamado sai do painel de pendências imediatas e entra em modo de observação silencioso. Localmente, o sistema define `clicked = True` e inicia a contagem de tempo de ociosidade a partir deste carimbo temporal (`clicked_at`).
3. **Controle de Ociosidade (15 minutos):** O analista tem até 15 minutos para registrar uma nota de atendimento ou mudar o bloqueio no OTRS. Se não o fizer, o app assume inatividade e re-alarma via popup `TICKET_IDLE`. O mesmo ocorre se passar mais de 45 minutos (com novos alarmes subsequentes a cada 15m) sem ações de trabalho.
4. **Interação do Cliente:** Se o cliente responder ao chamado, o aplicativo detecta o novo artigo de forma transparente e anula o silenciamento (`is_clicked = False`). O chamado volta a figurar como pendente imediato e dispara novos alertas de prioridade.
5. **Encerramento do Ciclo Local:** O chamado só deixa de ser monitorado pelo AZ Assistant se for fechado no OTRS (mudando o estado para resolvido/fechado), retirado das filas configuradas no app ou se outro analista bloquear o chamado para si.

---

## 6. Diagrama de Classes de Projeto

### 6.1 Identificação das Classes

- **[AZNocAssistApp](AZAssistant/src/app/ui/app.py):** Classe principal da aplicação (Tkinter/ctk). Gerencia o ciclo de vida do aplicativo, os menus da bandeja do sistema e o dashboard principal.
- **[OTRSService](AZAssistant/src/app/services/otrs_service.py):** Serviço responsável por realizar as chamadas HTTP (POST/GET) à API do OTRS e executar as regras de interseção, interações de clientes e inatividade (re-alarme).
- **[NotificationService](AZAssistant/src/app/services/notification_service.py):** Serviço responsável por reproduzir alertas sonoros do Windows e criar dinamicamente as imagens com badges do ícone na bandeja.
- **[UserConfigRepository](AZAssistant/src/app/repositories/user_config_repository.py):** Persistência de configurações e senhas do atendente no arquivo local JSON.
- **[TicketStateRepository](AZAssistant/src/app/repositories/ticket_state_repository.py):** Persistência de estado local dos tickets (notificações, timestamps de cliques e silenciamento).
- **[UserConfig](AZAssistant/src/app/models/config_model.py):** Dataclass mapeadora das propriedades de configuração do atendente.
- **[Ticket](AZAssistant/src/app/models/ticket.py):** Dataclass que armazena os atributos mapeados de um chamado do OTRS.
- **[TicketArticle](AZAssistant/src/app/models/ticket.py):** Dataclass que descreve propriedades de notas individuais de um chamado.
- **[LoginView](AZAssistant/src/app/ui/windows/login_view.py):** Componente visual do formulário de autenticação.
- **[TicketCardWidget](AZAssistant/src/app/ui/widgets/ticket_card_widget.py):** Componente visual que exibe informações resumidas e cores de SLA de um chamado na dashboard.
- **[DetailAndTimerModal](AZAssistant/src/app/ui/dialogs/detail_modal.py):** Janela detalhada para exibição assíncrona do histórico de artigos do chamado.
- **[CornerToast](AZAssistant/src/app/ui/popups/corner_toast.py):** Pop-up de notificação temporária sem decorações posicionada no canto inferior esquerdo.
- **[QueueSelectorModal](AZAssistant/src/app/ui/dialogs/queue_selector_modal.py):** Modal com seleção de checkboxes de filas monitoradas.

### 6.2 Relacionamento de Dependências (Diagrama Mermaid)

```mermaid
classDiagram
    class AZNocAssistApp {
        +tickets: List~Ticket~
        +user_config: UserConfig
        +state_data: dict
        +otrs_service: OTRSService
        +notification_service: NotificationService
        +user_config_repo: UserConfigRepository
        +state_repo: TicketStateRepository
        +login_view: LoginView
        +trigger_refresh()
        +on_click_ticket()
        +_on_data_loaded()
    }

    class OTRSService {
        +host: str
        +webservice: str
        +test_credentials(user, passw)
        +fetch_tickets(user, passw, queues, state_data)
        +fetch_articles(user, passw, ticket_id)
    }

    class NotificationService {
        +has_sound: bool
        +has_tray: bool
        +play_alert_sound()
        +create_tray_image(count, running_count)
    }

    class UserConfigRepository {
        +file_path: str
        +load() UserConfig
        +save(config)
    }

    class TicketStateRepository {
        +file_path: str
        +load() dict
        +save(state)
    }

    class UserConfig {
        +user: str
        +password: str
        +remember: bool
        +selected_queues: List~str~
    }

    class Ticket {
        +ticket_id: int
        +ticket_number: str
        +title: str
        +state: str
        +lock: str
        +owner: str
        +is_clicked: bool
        +is_my_ticket: bool
        +has_unread_interaction: bool
    }

    class TicketArticle {
        +article_id: int
        +sender: str
        +body: str
        +create_time: str
    }

    class DetailAndTimerModal {
        +ticket: dict
        +otrs_service: OTRSService
        +articles: List~TicketArticle~
        +_load_articles_async()
        +_render_articles()
    }

    class TicketCardWidget {
        +ticket: Ticket
    }

    class CornerToast {
        +title_text: str
        +msg_text: str
    }

    AZNocAssistApp --> OTRSService : utiliza
    AZNocAssistApp --> NotificationService : utiliza
    AZNocAssistApp --> UserConfigRepository : carrega/salva
    AZNocAssistApp --> TicketStateRepository : carrega/salva
    AZNocAssistApp --> DetailAndTimerModal : abre
    AZNocAssistApp --> TicketCardWidget : renderiza
    AZNocAssistApp --> CornerToast : notifica

    UserConfigRepository --> UserConfig : mapeia
    OTRSService --> Ticket : gera
    Ticket --> TicketArticle : possui
    DetailAndTimerModal --> OTRSService : busca artigos
    DetailAndTimerModal --> TicketArticle : exibe
    TicketCardWidget --> Ticket : exibe
```

---

## 7. Decisões de Design

| Decisão | Motivo Aparente | Componente Afetado | Benefício | Possíveis Impactos | Observações |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Limitação de Fila (Cap de 60 IDs)** | Prevenir sobrecarga na API de webservices do OTRS e mitigar gargalos locais de banda. | [`OTRSService.fetch_tickets`](AZAssistant/src/app/services/otrs_service.py) | Estabilidade e agilidade no processamento, tempo de sincronização curto e previsível. | Chamados que fiquem fora da marca dos primeiros 60 retornos não serão avaliados para alertas. | A ordenação padrão da API OTRS dita quais chamados são processados. |
| **Criptografia de Credenciais locais (Windows DPAPI)** | Garantir a guarda segura de credenciais locais contra roubo simples. | [security.py](AZAssistant/src/app/config/security.py) | Elimina a necessidade de gerenciar chaves de criptografia adicionais na aplicação. | Incompatibilidade nativa com outras plataformas, exigindo fallback base64. | O código de fallback do `decrypt_password` possui uma falha (usa encode ao invés de decode) que deve ser corrigida. |
| **Minimização para bandeja (`System Tray`)** | Garantir que o monitoramento de incidentes graves não seja desligado acidentalmente. | [`AZNocAssistApp`](AZAssistant/src/app/ui/app.py) | Continuidade nos alertas e resposta ágil a falhas. | A aplicação só pode ser finalizada explicitamente através do menu de bandeja. | Essencial para operadores de monitoramento 24x7. |
| **Detecção Automática de links (Regex Parser)** | Acelerar o tempo médio de triagem de incidentes críticos pelo analista. | [`DetailAndTimerModal._render_articles`](AZAssistant/src/app/ui/dialogs/detail_modal.py) | Interface limpa e acionável com botões destacados. | Mudanças estruturais de formato da URL no OTRS desativam os destaques automáticos. | Prioriza URLs Zabbix e AZMon. |
| **ThreadPoolExecutor (12 Workers)** | Sincronizar dados detalhados de múltiplos chamados de forma ágil. | [`OTRSService.fetch_tickets`](AZAssistant/src/app/services/otrs_service.py) | Atualização do dashboard e verificação de regras em poucos segundos. | Elevado número de requisições HTTP paralelas disparadas contra o servidor do OTRS. | O servidor do OTRS deve ser capaz de suportar esse nível de concorrência. |

---

## 8. Glossário

| Termo | Significado |
| :--- | :--- |
| **OTRS** | Open-source Ticket Request System. Sistema corporativo de gerenciamento de chamados e helpdesk integrado. |
| **Interseção** | Região lógica de chamados de responsabilidade do atendente: chamados liberados (`lock == "unlock"`) ou associados ao seu próprio usuário. |
| **`NEW_TICKET`** | Razão de notificação emitida quando um chamado desbloqueado aparece pela primeira vez nas filas monitoradas. |
| **`OWNER_CHANGED`** | Razão de notificação disparada quando o proprietário de um chamado é alterado para o analista logado. |
| **`CUSTOMER_INTERACTION`** | Razão de notificação disparada quando o cliente inclui uma nova nota ou e-mail de resposta no OTRS. |
| **`TICKET_IDLE`** | Razão de notificação acionada quando o chamado permanece sem interações reais de trabalho pelo atendente. |
| **`Lock`** | Propriedade de bloqueio de chamados do OTRS, indicando se estão em atendimento exclusivo (`lock`) ou livres para captura (`unlock`). |
| **`Article`** | Artigos, e-mails, notas ou interações anexadas ao histórico de um chamado OTRS. |
