# 🤖 Chat_N8N – Chatbot em n8n

Este repositório contém o workflow `chatbot.json`, um chatbot criado no **n8n** para responder dúvidas de forma amigável, educada e humanizada, com uso de emojis nas respostas. 

---

## ✨ O que o chatbot faz

- Atende o usuário como um **assistente de suporte geral**, em português do Brasil.  
- Responde dúvidas de forma:
  - Clara e objetiva.
  - Educada e empática.
  - Mais leve e humana, usando emojis sem exagero. 
- Pode ser integrado a canais como:
  - Webhook / front-end.
  - WhatsApp, Telegram, ou outros canais (via integrações do n8n).

*(Os canais exatos dependem de como você conectar o workflow no seu ambiente.)*

---

## 🛠️ Tecnologias e ferramentas

- **n8n** – Plataforma de automação e orquestração do fluxo do chatbot. 
- **Nós de lógica do n8n** – Nodes como:
  - Webhook (entrada de mensagens).
  - IF / Switch (decisão de fluxo).
  - Function / Code (transformações, se usados). 
- **Integrações externas** (opcional):
  - APIs de IA / LLM (como OpenAI ou similares) para gerar respostas mais inteligentes.  
  - Conectores de mensagem (WhatsApp, Telegram, etc.), se configurados. 

---

## 🔄 Funcionamento (visão geral)

1. O usuário envia uma mensagem para o chatbot (via webhook ou canal conectado).   
2. O n8n recebe essa mensagem, processa o conteúdo e decide como responder.  
3. O fluxo gera uma resposta:
   - Em português.
   - Com tom amigável.
   - Com emojis adequados ao contexto.   
4. A resposta é devolvida ao canal de origem (site, chat, WhatsApp, etc.).  

---

## 🚀 Como usar este projeto

1. **Importar o workflow no n8n**  
   - No editor do n8n, use a opção **Importar** e selecione o arquivo `chatbot.json`.  

2. **Configurar as credenciais e conexões**  
   - Se usar IA, configure a credencial da API correspondente.  
   - Configure o nó de entrada (Webhook ou conector de chat) de acordo com o canal onde o bot vai rodar.  

3. **Personalizar o comportamento**  
   - Ajuste textos, mensagens padrão, emojis e regras de atendimento dentro do workflow conforme o seu estilo.  

4. **Ativar o workflow**  
   - Ative o fluxo no n8n para deixar o chatbot disponível para uso.  

---

## 🔧 Melhorias futuras

- Adicionar memória de conversas (contexto por usuário).  
- Logs de conversas para análise de uso.   
- Mais integrações (CRM, banco de dados, outros sistemas).  

---

## 📬 Contato

Sugestões, melhorias ou ideias de novas automações com n8n são bem-vindas.  
Sinta-se à vontade para abrir uma issue ou enviar um pull request. 😄


-----

## 🛠️ Tecnologias utilizadas

- **n8n** – Plataforma de automação e orquestração dos fluxos. [web:151]  
- **Webhook Node (n8n)** – Recebe as mensagens enviadas ao chatbot. [web:151]  
- **IF / Switch Nodes (n8n)** – Controlam a lógica de decisão das respostas. [web:151]  
- **Function / Code Node (n8n)** – Tratamento e formatação de dados, quando necessário. [web:153]  
- **HTTP Request Node (n8n)** – Integração com APIs externas (como serviços de IA). [web:127]  
- **APIs de IA / LLM** (ex.: OpenAI ou similares, se configurado no fluxo). [web:148]  
- **Integrações de canais** (WhatsApp, Telegram, Webchat, etc., via nós do n8n). [web:151]

