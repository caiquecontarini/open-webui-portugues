# 🚀 Open WebUI: Guia Definitivo em Português
> **Transforme seu computador em uma central de Inteligência Artificial poderosa, privada e totalmente offline.**

![Open WebUI Banner](https://raw.githubusercontent.com/open-webui/open-webui/main/banner.png)

## 🧠 O que é o Open WebUI?
O **Open WebUI** (antigamente Ollama WebUI) é uma interface gráfica avançada, estilo ChatGPT, mas que roda inteiramente no seu hardware. Ele permite que você gerencie e converse com modelos de linguagem (LLMs) como Llama 3, Mistral, e modelos da OpenAI, tudo em um só lugar.

### 🌟 Principais Recursos
- **Totalmente Offline:** Sua privacidade em primeiro lugar.
- **Suporte a RAG:** "Converse" com seus documentos (PDF, Docx, TXT).
- **Integração com Ollama:** Instalação e uso simplificado de modelos locais.
- **Geração de Imagens:** Crie artes incríveis com DALL-E 3 ou ComfyUI.
- **Pesquisa na Web:** Suas IAs com acesso à internet em tempo real.
- **Multilíngue:** Interface 100% traduzida para o Português.

---

## 🛠️ Como Instalar (Passo a Passo)

### 1. Pré-requisitos
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado.
- [Ollama](https://ollama.com/) instalado (para modelos locais).

### 2. Instalação via Docker
Abra o seu terminal (PowerShell ou Terminal do Mac/Linux) e rode o comando:

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main
```

### 3. Acesso
Após rodar o comando, abra seu navegador e acesse:
👉 **[http://localhost:3000](http://localhost:3000)**

---

## 🚀 Dicas de Uso "Pro"

> [!TIP]
> **Use o comando `#` no chat** para anexar documentos ou links de sites e fazer perguntas sobre eles!

1. **Crie seus próprios Agentes:** Na aba "Workspace", você pode criar personas específicas (ex: "Especialista em Marketing" ou "Revisor de Código").
2. **Explore a Comunidade:** Baixe prompts e modelos customizados em [openwebui.com](https://openwebui.com).
3. **Modo Noturno:** A interface é linda, mas o modo Dark é outro nível. Ative nas configurações!

---

## 🛡️ Licença
Este guia está sob a licença MIT. O software Open WebUI é de propriedade de seus respectivos desenvolvedores.

---

## 🤝 Créditos
Este tutorial foi criado e estruturado para a comunidade brasileira como parte do ecossistema **Virtual Brain**.

- **Projeto Original:** [Open WebUI GitHub](https://github.com/open-webui/open-webui)
- **Documentação:** [docs.openwebui.com](https://docs.openwebui.com)
- **Idealização:** [Caique] (Virtual Brain)
- **Assistente Técnico:** [Antigravity (Google DeepMind Team)]

---
*Feito com ❤️ por mentes curiosas.*
