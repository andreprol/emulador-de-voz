# Emulador de Voz

Converte voz em tempo real pra enviar notas de voz pelo **WhatsApp Business desktop**
com voz diferente da do André — sempre a mesma voz, não precisa trocar.

## Como funciona

```
Microfone físico → RVC (voice-changer, GPU) → VB-Cable (áudio virtual) → WhatsApp Business
```

1. **VB-Cable** — driver de áudio virtual, cria um "cabo" que recebe áudio e expõe
   como dispositivo de entrada ("CABLE Output").
2. **Voice Changer (w-okada/voice-changer)** — app de conversão de voz em tempo real
   via RVC. Pega o microfone físico, converte pra voz-alvo, manda pro VB-Cable.
3. No Windows/WhatsApp Business: define "CABLE Output" como microfone de entrada.
   Grava nota de voz normalmente — já sai com a voz convertida.

## Status (07/12/2026)

- ✅ VB-Cable baixado e extraído (`tools/vbcable/`) — **falta instalar** (driver de
  kernel, precisa clique manual do André em "Install Driver" + UAC + reboot).
- ✅ Voice Changer (w-okada, build CUDA pra GPU, v2.0.78-beta) baixado, extraído e
  testado — abre, interface funciona, já vem com modelos RVC prontos (`tools/voicechanger/dist/main/`).
- ⬜ Instalar VB-Cable.
- ⬜ Configurar roteamento de áudio (in = mic físico, out = CABLE Input).
- ⬜ Trocar GPU de `cpu[-1]` pra CUDA (RTX 3070 Ti) na interface.
- ⬜ Escolher/validar modelo de voz definitivo.
- ⬜ Testar nota de voz de ponta a ponta no WhatsApp Business.

Detalhe completo da sessão: [docs/progress.md](docs/progress.md).

## Pasta `tools/`

Não entra no git (binários grandes, `.gitignore`). Fica só local:
- `tools/vbcable/` — instalador VB-Cable (`VBCABLE_Setup_x64.exe`)
- `tools/voicechanger/dist/main/` — app pronto (`main.exe`, `start_http.bat`)

## Requisitos

- Windows, GPU Nvidia (recomendado, senão roda em CPU mais lento)
- Sem instalação via pip/conda — o build do voice-changer já vem com tudo embutido
