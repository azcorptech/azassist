# AZ Assistant — Manual do Usuário

Bem-vindo ao manual do usuário do **AZ Assistant**. Este guia descreve as funcionalidades da aplicação e orienta como utilizá-la no dia a dia para o monitoramento de chamados no sistema OTRS.

---

## 1. Apresentação do AZ Assistant

O **AZ Assistant** é um assistente de produtividade desktop desenvolvido para auxiliar analistas de suporte e NOC (Network Operations Center). Ele monitora ativamente as filas do OTRS e gera alertas instantâneos (visuais e sonoros) sempre que eventos críticos ocorrem, como novos chamados na fila, atribuições de chamados a você ou novas interações de clientes.

Com o AZ Assistant, você não precisa atualizar constantemente a página web do OTRS, diminuindo o tempo de resposta e evitando violações de SLA de incidentes críticos.

---

## 2. Configurações Iniciais

Antes de iniciar a aplicação, verifique se o arquivo `.env` na raiz do diretório `AZAssistant/src/` está preenchido com as configurações do servidor OTRS:
- `OTRS_HOST`: Endereço da API do OTRS (ex: `https://servicedesk.azcorp.tech/otrs`).
- `OTRS_WEBSERVICE`: Nome do webservice cadastrado (padrão: `ZabbixIntegrator`).
- `INTERVAL_SEC`: Tempo padrão de contagem para cada checagem automática (ex: 60 segundos).

---

## 3. Tela de Login e Autenticação

Ao iniciar a aplicação, a tela de login será exibida. Insira suas credenciais corporativas do OTRS para acessar a dashboard.

![Tela de Login](imgs/tela_login.png)

### Elementos da tela:
1. **Usuário OTRS:** Insira seu e-mail corporativo ou nome de usuário do OTRS (ex: `usuario@azcorp.tech`).
2. **Senha:** Digite a senha do OTRS.
3. **Lembrar credenciais:** Se marcado, o aplicativo salvará seu usuário e sua senha criptografada de forma segura no Windows. No próximo início, o login será realizado de forma automática e silenciosa.
4. **Mostrar senha:** Exibe os caracteres digitados no campo de senha.
5. **Botão Entrar:** Valida as credenciais na API do OTRS e abre o painel principal.

---

## 4. Painel Principal (Dashboard)

Após realizar o login com sucesso, você terá acesso à dashboard principal do AZ Assistant. Esta tela exibe a listagem de chamados ativos nas filas monitoradas e painéis de controle rápido.

![Dashboard Principal (Home)](imgs/home.png)

### Principais seções e controles:
- **Cabeçalho:** Mostra o usuário logado e o temporizador de checagem automática ("Checagem em: X s").
- **Ajuste de Intervalo:** Use os botões `-` e `+` ao lado do contador para diminuir ou aumentar a frequência de checagem automática (presets disponíveis: 15s, 30s, 1m, 2m, 3m, 5m, 10m).
- **Cards Estatísticos Superiores:**
  - **Total nas Filas Selecionadas:** Quantidade total de chamados ativos (novos, abertos ou pendentes) nas filas que você está monitorando.
  - **Desbloqueados Pendentes:** Quantidade de chamados que estão livres para captura (`lock == "unlock"`) e que ainda não foram visualizados/clicados por você.
  - **Meus Chamados (Atribuídos):** Quantidade de chamados bloqueados para o seu usuário.
- **Barra de Pesquisa:** Digite texto para filtrar chamados rapidamente por ID, número do ticket, título, atendente ou fila de forma local.
- **Filtros Segmentados:** Alterne a visualização entre:
  - **Todos:** Exibe a listagem completa de chamados carregados.
  - **Desbloqueados:** Mostra apenas chamados sem atendente que ainda não foram visualizados.
  - **Meus Chamados:** Exibe apenas os chamados atribuídos ao seu usuário.
  - **Visualizados:** Exibe os chamados que você já visualizou (silenciados).
- **Botão Atualizar:** Força a sincronização instantânea dos chamados com o OTRS.
- **Botão Sair:** Efetua o logout do usuário, limpando credenciais salvas e retornando à tela de login.

### Cores de SLA nos Cards (Em desenvolvimento)
A barra fina na lateral esquerda de cada card de chamado indica a severidade do SLA baseada na idade (tempo decorrido desde a criação) do ticket no OTRS:
- 🟢 **Verde:** SLA normal (idade inferior a 4 horas).
- 🟡 **Laranja:** Atenção (idade entre 4 e 24 horas).
- 🔴 **Vermelho:** Crítico ou SLA estourado (chamados com mais de 24 horas de idade).

---

## 4.1 Seleção de Filas OTRS

Clicando no botão **Filas** no topo do painel, você abrirá a modal de seleção de filas de chamados.

![Seleção de Filas](imgs/Selecao_de_Filas.png)

Aqui você pode:
- Marcar ou desmarcar checkboxes individuais para monitorar apenas as filas de seu interesse.
- Usar os botões de atalho **Marcar Todas** ou **Desmarcar Todas**.
- Clicar em **Salvar e Atualizar Filas** para aplicar as alterações na dashboard imediatamente.

---

## 5. Detalhes do Chamado e Histórico

Para examinar as informações completas de um chamado sem abrir o navegador, clique no botão **+ Detalhes** no card do chamado correspondente.

![Detalhes do Chamado](imgs/Detalhes_dos_Chamados.png)

A janela de detalhes exibe as propriedades operacionais estruturadas (Fila, Estado, Lock, Atendente, Idade e Cliente).

### Aba "Notas & Histórico (OTRS)":
Esta aba permite que você leia de forma organizada todas as notas, e-mails e respostas contidas no histórico do chamado:
- **Minimizar/Abrir:** Cada nota possui um botão individual para expandir ou recolher seu corpo de texto.
- **Expandir Todos / Minimizar Todos:** Botões rápidos no topo para expandir ou recolher todas as notas da lista de uma vez só.
- **Recarregar:** Atualiza as notas diretamente do OTRS.

![Detalhes com Nota Expandida](imgs/Detalhes_dos_Chamados_com_Nota_Expandida.png)

### Links de Incidentes Zabbix / AZMon
O aplicativo formata automaticamente links de incidentes de monitoramento no corpo das notas, transformando-os em botões de destaque amarelos: **🚨 Clique para ver o incidente (Zabbix)**. Clicar no botão abre o alerta no seu navegador padrão.

---

## 6. Alertas e Notificações

O AZ Assistant gera notificações sonoras e alertas visuais temporários (Corner Toast) no canto inferior esquerdo da tela para quatro eventos principais:

### 6.1 Novo Chamado na Fila (`NEW_TICKET`)
Ocorre quando um chamado sem atendente (`lock == "unlock"`) entra em uma das filas monitoradas.

![Notificação de Novo Chamado](imgs/Novo_Chamado.png)

### 6.2 Chamado Atribuído a Você (`OWNER_CHANGED`)
Ocorre quando um chamado é bloqueado para o seu usuário (atribuído a você).

![Alerta de Chamado Atribuído](imgs/Chamado_Atribuido_a_Voce.png)

### 6.3 Nova Interação do Cliente (`CUSTOMER_INTERACTION`)
Disparada quando o cliente adiciona uma nota ou envia um e-mail de resposta em um chamado que está na sua interseção (desbloqueado ou atribuído a você). Este evento anula o silenciamento local do chamado, forçando uma nova leitura.

![Alerta de Chamado com interação recente](imgs/nova_interacao.png)

### 6.4 Chamado Inativo (`TICKET_IDLE`)
Disparado para chamar sua atenção quando um ticket de sua responsabilidade está ocioso há muito tempo:
- O primeiro alerta ocorre ao atingir **15 minutos** sem novas interações de trabalho.
- O segundo alerta e subsequentes ocorrem a partir de **45 minutos** em intervalos de 15 minutos (45m, 60m, 75m, etc.), pulando o limite de 30 minutos.

> ⚠️ **IMPORTANTE (Diferença entre Visualizar e Interagir):**
> Apenas abrir o chamado no aplicativo (visualizar) silencia alertas imediatos, mas **não reinicia a contagem de ociosidade**. Para reiniciar o contador de inatividade e evitar novos alertas `TICKET_IDLE`, você deve realizar uma **ação de trabalho real no OTRS**, como mudar o estado do lock ou registrar uma nota de agente no chamado.

---

## 7. Funcionamento em Segundo Plano (Bandeja do Sistema)

Ao clicar no botão de fechar (`X`) da janela principal, o aplicativo não é encerrado. Ele se minimiza de forma automática para continuar o monitoramento em segundo plano.

![Notificação ao Minimizar](imgs/AzMinimizado.png)

### Ícone da Bandeja (System Tray):
O ícone do AZ Assistant permanecerá visível na área de notificações do Windows:
- 🔵 **Badge Azul:** Sem chamados pendentes imediatos.
- 🔴 **Badge Vermelho:** Existem novos chamados desbloqueados pendentes de visualização.

![Notificação de ícone na bandeja](imgs/Notificacao_Bandeira.png)

### Menu de Acesso Rápido:
Clique com o **botão direito** sobre o ícone do AZ Assistant na bandeja para abrir as opções rápidas:

![Menu Rápido da Bandeja](imgs/Menu_Pomodoro.png)

- **Abrir AZ Assistant:** Restaura e exibe a tela principal do aplicativo.
- **Checar Fila Agora:** Força uma sincronização instantânea em segundo plano.
- **Sair da Conta:** Efetua o logout do usuário atual.
- **Fechar Aplicação:** Encerra definitivamente o AZ Assistant e finaliza todos os processos do sistema.
