# OpenClaw Cloud Agent

Este é um workflow do GitHub Actions que executa um agente de inteligência artificial (OpenClaw) para analisar repositórios de código e gerar relatórios técnicos.

## Configuração

### Segredos Necessários

Para que o workflow funcione corretamente, você precisa configurar os seguintes segredos no seu repositório GitHub:

1. `GITHUB_TOKEN` - Token padrão do GitHub (já disponível automaticamente)
2. `TELEGRAM_BOT_TOKEN` - Token do bot do Telegram (opcional)
3. `TELEGRAM_CHAT_ID` - ID do chat do Telegram (opcional)
4. `DISCORD_WEBHOOK` - Webhook do Discord (opcional)

### Para configurar os segredos:

1. Vá até o repositório no GitHub
2. Clique em "Settings"
3. Na barra lateral esquerda, clique em "Secrets and variables"
4. Clique em "Actions"
5. Adicione os segredos conforme necessário

## Como Usar

O workflow é ativado em:

- Push para as branches `main` e `master`
- Pull Requests abertos ou sincronizados
- Manualmente através da opção "Run workflow" na aba Actions

Ao executar manualmente, você pode especificar:

- Um prompt personalizado para o agente
- O modelo LLM a ser utilizado (GPT-4o, GPT-4o-mini, Llama 3.3, DeepSeek R1)

## Funcionalidades

- Análise de código com IA
- Notificações por Telegram e Discord (opcionais)
- Comentários em Pull Requests
- Criação de issues com relatórios
- Armazenamento de artefatos

## Arquitetura

O workflow executa as seguintes etapas:

1. Checkout do código
2. Setup do Node.js
3. Instalação do OpenClaw
4. Configuração do OpenClaw
5. Execução de inferência com IA
6. Processamento da resposta
7. Envio de notificações (condicional)
8. Comentários em PRs
9. Criação de issues (para pushes em main)
10. Upload de artefatos