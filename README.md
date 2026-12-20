# Agent Virtual Umoni

Agente de IA virtual com partículas formando um rosto falante, janela sem borda e transparente, entrada e saída de voz, com LLM local via freellmapi.

## Características

- 🪟 Janela sem borda, sem título, ~400x300 px no canto inferior direito da área de trabalho
- ✨ Partículas que formam um rosto (olhos + boca) que se move e fala
- 🎤 Reconhecimento de voz (entrada) com botão invisível para ativar
- 🔊 Síntese de voz (saída) para a IA falar as respostas
- 🧠 LLM local via `http://127.0.0.1:31415/v1` (freellmapi)
- 💫 Animações suaves entre estados (descanso, falando, ouvindo)

## Tecnologias

- **Electron** — Janela de desktop real (frameless, transparent, alwaysOnTop)
- **HTML5 Canvas** — Sistema de partículas formando um rosto
- **Web Speech API** — Entrada e saída de voz
- **freellmapi** — LLM local compatível OpenAI

## Instalação

```bash
# 1. Instalar dependências
npm install

# 2. Executar em modo de desenvolvimento
npm start

# 3. Gerar instalador (Windows)
npm run build
```

## Configuração da IA

A IA é local via freellmapi. Certifique-se de que o serviço está rodando em:

```
http://127.0.0.1:31415/v1
```

A chave da API é configurada no código:

```
Authorization: Bearer freellmapi-4beeb629b43f06266f245fd877613b68116db65a544d9732
```

## Uso

1. Certifique-se de que o freellmapi está rodando localmente
2. Execute `npm start`
3. O agente aparece no canto inferior direito da tela
4. Clique na área invisível (onde o agente está) para ativar o áudio
5. Fale sua mensagem — o rosto responde com partículas e voz

## Estrutura do Projeto

```
agent-virtual-umoni/
├── package.json
├── electron-builder.json
├── README.md
├── src/
│   ├── main.js       # Processo principal Electron
│   ├── preload.js    # Bridge main ↔ renderer
│   └── index.js      # Entry renderer
├── renderer/
│   ├── index.html    # HTML + canvas de partículas + interface de voz
│   └── llm-client.js # Cliente para freellmapi (criar se necessário)
└── assets/           # Ícones e recursos estáticos
```

## Desenvolvido por

Eder Moraes — 2026