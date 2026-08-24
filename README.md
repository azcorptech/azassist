# AZ Assistant — Assistente NOC e Monitoramento OTRS

O **AZ Assistant** é um assistente de produtividade desktop e daemon CLI projetado para otimizar o acompanhamento de chamados ativos no sistema de suporte **OTRS** em tempo real, auxiliando analistas a evitarem violações de SLA de incidentes críticos.

A aplicação monitora filas específicas e emite alertas visuais e sonoros instantâneos sempre que novos chamados entram nas filas monitoradas, quando chamados são atribuídos ao atendente ou quando há novas mensagens de clientes.

---

> 📖 **Links Rápidos para Documentação:**
> - [Manual do Usuário (Passo a Passo)](AZAssistant/docs/manual_do_usuario.md)
> - [Documentação Técnica (Regras de Negócio)](AZAssistant/docs/documentacao_tecnica.md)

---

## 🚀 Funcionalidades Principais

- **Monitoramento em Tempo Real:** Sincronização automática em segundo plano das filas selecionadas no OTRS.
- **Alertas Inteligentes:** Notificações em formato Corner Toast e avisos acústicos baseados em eventos operacionais específicos (`NEW_TICKET`, `OWNER_CHANGED`, `CUSTOMER_INTERACTION`, `TICKET_IDLE`).
- **Detecção de Ociosidade (Re-alarme):** Alertas recorrentes quando um chamado sob responsabilidade permanece ativo por mais de 15 minutos sem novas interações de trabalho.
- **Funcionamento em Segundo Plano:** Minimização para a bandeja do sistema (System Tray) com badges coloridos e tooltips resumidos.
- **Exibição de Notas & Artigos:** Visualização cronológica assíncrona do histórico de interações do ticket diretamente na aplicação.
- **Destaque de Incidentes Zabbix:** Conversão automática de links de incidentes em botões de fácil acesso na modal de detalhes.
- **Criptografia Segura:** Armazenamento de credenciais locais protegidas pela API DPAPI do Windows.![Seleção de Filas](imgs/Seleção de Filas.png)
- **Daemon CLI & REST API:** Interfaces alternativas em CLI (`listener.py`) e REST API (`server.py`) para monitoramento complementar.

---

## 📂 Estrutura do Projeto

O projeto adota uma arquitetura modular baseada em camadas dentro do diretório `AZAssistant/`:

```
AZAssistant/
├── docs/                       # Manual do usuário, PDFs e especificações
│   ├── imgs/                   # Capturas de tela do manual
│   ├── manual_do_usuario.md    # Guia passo a passo ilustrado
│   ├── manual_do_usuario.pdf   # Versão para impressão do manual
│   └── documentacao_tecnica.md # Especificações e regras de negócio
├── scripts/
│   └── sentinel.py             # Script de linting e auditoria de segredos
├── src/
│   ├── app/
│   │   ├── config/             # Configurações globais e segurança (DPAPI)
│   │   ├── core/               # Utilitários e funções auxiliares
│   │   ├── models/             # Dataclasses de dados (Tickets, Config)
│   │   ├── repositories/       # Leitura/escrita de estados e preferências locais JSON
│   │   ├── services/           # Lógica central da API OTRS e Notificações
│   │   └── ui/                 # Interfaces visuais CustomTkinter (Views, Modais, Widgets)
│   ├── listener.py             # Daemon CLI para monitoramento no terminal
│   ├── main.py                 # Ponto de entrada da aplicação Desktop
│   └── server.py               # Servidor local REST API Flask (legado)
└── tests/                      # Casos de testes da aplicação
```

---

## 🛠️ Instalação e Configuração

### Pré-requisitos
- Python 3.10 ou superior.
- Sistema operacional Windows (recomendado para uso nativo da API DPAPI de criptografia e winsound).

### Instalação das dependências
Crie um ambiente virtual e instale os pacotes necessários:
```bash
# Criar ambiente virtual
python -m venv .venv

# Ativar ambiente virtual (PowerShell)
.venv\Scripts\Activate.ps1

# Instalar pacotes requeridos
pip install customtkinter pillow requests pystray flask pyinstaller reportlab
```

### Configuração do Arquivo `.env`
Crie ou configure o arquivo `AZAssistant/src/.env` com as definições básicas da API:
```env
OTRS_HOST=https://servicedesk.azcorp.tech/otrs
OTRS_WEBSERVICE=ZabbixIntegrator
INTERVAL_SEC=60
SHOW_ALL=False
APP_DEVELOPER=Equipe de NOC
APP_VERSION=1.1.0
```

---

## 🚦 Como Executar

### 1. Aplicação Desktop (Interface Gráfica)
Inicie a dashboard gráfica principal por meio de:
```bash
python AZAssistant/src/main.py
```

### 2. Monitor CLI (Daemon de Console)
Para acompanhar e visualizar logs de novos chamados diretamente no terminal de comandos:
```bash
python AZAssistant/src/listener.py
```

### 3. Servidor de API (Flask)
Caso queira subir o servidor de serviços local em Flask:
```bash
python AZAssistant/src/server.py
```

---

## 🛡️ Auditoria e Qualidade
O script `AZAssistant/scripts/sentinel.py` realiza auditoria automatizada em busca de segredos expostos (como chaves AWS e tokens de API) e executa ferramentas de integridade do código:
```bash
python AZAssistant/scripts/sentinel.py
```

---

## 📖 Documentações de Referência

Abaixo estão listados os links de apoio para uso e manutenção técnica do sistema:
- 📑 **Manual do Usuário Ilustrado:** [manual_do_usuario.md](AZAssistant/docs/manual_do_usuario.md)
- 🖨️ **Manual do Usuário em PDF:** [manual_do_usuario.pdf](AZAssistant/docs/manual_do_usuario.pdf)
- 🛠️ **Documentação Técnica & Regras de Negócio:** [documentacao_tecnica.md](AZAssistant/docs/documentacao_tecnica.md)
