# Chatbot de Clima no Telegram com n8n

Este projeto implementa um **chatbot de clima no Telegram**, desenvolvido no **n8n**, que consulta a **OpenWeather API** para retornar a temperatura atual de uma cidade brasileira informada pelo usuário.

O bot valida o formato da entrada, consulta a API de clima e responde automaticamente no Telegram sempre que o usuário enviar uma nova mensagem.

### 📌 Funcionalidades

* Integração com **Telegram Bot**
* Consulta de clima em tempo real via **OpenWeather**
* Busca de coordenadas geograficas a partir da cidade informada
* Respostas automáticas e contínuas (workflow publicado)
* Tratamento de erro para cidades inválidas

### 📁 Estrutura do Workflow

Fluxo principal do workflow:

1.  **Telegram Trigger**: Recebe mensagens enviadas ao bot.
2.  **Entrada (cidade/UF)**: Normaliza e prepara a entrada do usuário.
3.  **Consulta coordenadas geograficas**: Busca as cordenadas da cidade informada pelo usuário.
4.  **Cidade encontrada?**: Verifica se alguma cidade foi encontrada na consulta.
5.  **Cidade encontrada - Consultar OpenWeather**: Realiza a chamada HTTP para a OpenWeather API.
6.  **Telegram - Responde com temperatura**: Envia a resposta final com a temperatura para o usuário.
7.  **Cidade não encontrada - Responde cidade não encontrada**: Monta a resposta dizendo que a cidade não foi encontrada e informando o formato correto para consulta.

---

### 🚀 Como importar o workflow no n8n

1.  Acesse o painel do n8n.
2.  Vá em **Workflows** → **Import from file**.
3.  Selecione o arquivo JSON do workflow.
4.  Salve o workflow.

---

### 🔐 Configuração das credenciais

#### 1️⃣ Telegram Bot

**Criar o bot:**
1.  No Telegram, converse com o **@BotFather**.
2.  Crie um novo bot usando `/newbot`.
3.  Copie o **Bot Token** fornecido.

**Configurar no n8n:**
1.  Vá em **Credentials** → **New**.
2.  Escolha **Telegram API**.
3.  Preencha o campo **Bot Token**.
4.  Salve a credencial.
5.  No workflow, associe essa credencial aos nós: **Telegram Trigger** e **Telegram - Enviar mensagem**.

#### 2️⃣ OpenWeather API

**Obter a API Key:**
1.  Crie uma conta em [https://openweathermap.org/](https://openweathermap.org/)
2.  Gere uma **API Key** no painel da conta.

**Configurar no n8n:**
* **Opção A — Variável de ambiente (recomendado):** Defina no ambiente onde o n8n está rodando (ex.: Docker): `OPENWEATHER_API_KEY=seu_token_aqui`. Reinicie o n8n após adicionar.
* **Opção B — Credencial do n8n:** Vá em **Credentials** → **New**, escolha **OpenWeatherMap API**, insira a Key e associe ao nó **Consultar OpenWeather**.

---

### ⚙️ Variáveis esperadas

| Variável | Descrição |
| :--- | :--- |
| `OPENWEATHER_API_KEY` | Chave da OpenWeather API |
| `TELEGRAM_BOT_TOKEN` | Token do bot do Telegram |

---

### ▶️ Publicar o workflow (obrigatório)

Para que o bot funcione continuamente:
1.  Abra o workflow no n8n.
2.  Clique em **Publish / Publicar** no topo da tela.
3.  Após publicado, o webhook é registrado e o bot passa a responder sempre.

⚠️ **Nota:** Se você reiniciar a máquina ou usar ngrok, será necessário publicar novamente.

---

### 🧪 Como usar o chatbot

No Telegram, envie mensagens no formato:
`Cidade,UF`

**Exemplos:**
* `Curitiba,PR`
* `São Paulo,SP`
* `Rio de Janeiro,RJ`

**Resposta de sucesso:**
☁️ A temperatura em Curitiba é de 24°C

**Resposta de erro:**
❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).

---

### ✅ Observações finais

* O workflow responde **indefinidamente** a novas mensagens.
* Cada mensagem gera uma nova execução no n8n.
* Ideal para uso educacional e desafios com n8n + APIs.