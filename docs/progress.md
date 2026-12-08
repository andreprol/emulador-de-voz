# Progresso — Emulador de Voz

## Sessão 1 — 07/12/2026

### Objetivo
André quer enviar notas de voz pelo WhatsApp Business (desktop, sempre a mesma
voz, diferente da própria) — falar normal, sair convertido em tempo real.

### Decisão de abordagem
RVC (Retrieval-based Voice Conversion) real-time + VB-Cable (cabo de áudio
virtual), em vez de TTS por texto — André quer falar normal, não digitar.

### Ferramentas escolhidas
- **VB-Cable** (vb-audio.com) — driver de áudio virtual, grátis/donationware.
  Baixado: `VBCABLE_Driver_Pack46.zip` (nov/2026, última versão no site oficial).
- **w-okada/voice-changer** — real-time voice changer open-source, suporta RVC,
  MMVC, so-vits-svc, Beatrice v2. Build escolhido: `vcclient_win_cuda_2.0.78-beta.zip`
  (Windows + CUDA, pra aproveitar a RTX 3070 Ti do André). Fonte: Hugging Face
  `wok000/vcclient000` (link oficial no README do repo GitHub).
  - Existe versão mais nova `2.1.4-alpha` — ficou de fora por ser alpha, usar beta
    estável primeiro.

### Problemas reais enfrentados (pra não repetir)
1. **Download de 3.73GB truncado em 18%** — usei `nohup curl ... &` dentro do Bash
   tool com `run_in_background: true`; o `&`/`nohup` não destacou direito nesse
   ambiente (Git Bash on Windows), processo morreu quando o wrapper retornou.
   **Fix**: rodar o `curl` direto como comando do `run_in_background: true` da
   tool (sem `&`/`nohup` manual) — aí sim o processo persiste de verdade.
2. **Resume (`curl -C -`) corrompeu o arquivo** — reiniciar o download retomando
   do byte onde parou resultou num zip de 5.09GB em vez de 3.73GB (dados
   duplicados/sobrepostos). `ZipFile.OpenRead` do .NET abriu normal (só lê o
   central directory, que fica no fim do arquivo e sobreviveu), mas
   `Expand-Archive` falhou no meio com "Tipo de bloco desconhecido" (stream
   corrompido). **Fix**: nunca confiar em `-C -` pra validar depois — sempre
   testar o zip inteiro (`unzip -t arquivo.zip`, testa cada entry, não só a
   central directory) antes de extrair. Zip ruim → apagar e baixar limpo do
   zero, sem resume.
3. **`unzip` trava em zip com paths com barra invertida** — dava só o warning
   "appears to use backslashes as path separators" e saía com exit 1 sem
   extrair nada (provável prompt interativo esperando confirmação, sem TTY no
   ambiente). **Fix**: usar `Expand-Archive` do PowerShell pra esse tipo de
   zip (Windows-native, lida bem com backslash), `unzip` só pra testar
   integridade (`-t`) que funciona sem esse problema.
4. **`cmd /c start_http.bat` não executava nada** — Git Bash converteu o `/c`
   (flag do `cmd`) pra path `C:\` (regra de auto-conversão POSIX→Windows do
   Git Bash em argumentos). `cmd` abria interativo, sem TTY fechava na hora,
   sem rodar o `.bat`. `MSYS_NO_PATHCONV=1 cmd //c` também não resolveu nesse
   ambiente específico. **Fix que funcionou**: não usar `cmd` nenhum — chamar
   o `.exe` direto via PowerShell (`& '.\main.exe' cui --https false --no_cui True`).
   Mesmo padrão já documentado em memória pra `az` CLI (MSYS mangla paths que
   começam com `/`), mas aqui é com flags de uma letra só (`/c`) — vale pra
   qualquer flag de 1 letra de programa Windows chamado de dentro do Git Bash.
5. **Mover a pasta `voicechanger` falhava com "item em uso"** mesmo depois de
   matar os processos (`main.exe`, 5x `voice-changer-native-client.exe`
   órfãos da GUI). Causa real: o próprio shell do Bash tool tinha `cd`ado pra
   dentro da pasta (`dist/main`) numa chamada anterior — Windows trava
   diretório que é CWD de um processo vivo contra rename/move, mesmo sem
   nenhum arquivo aberto dentro dele. **Fix**: `cd` pra fora da pasta
   (`cd F:/RichClub`) antes de mover/renomear qualquer diretório que o shell
   tenha visitado.

### Estado funcional confirmado (testado ao vivo, print do André)
- Voice Changer abre, GUI nativa ("Voice Changer Client Demo"), já com modelos
  RVC prontos pra escolher (ex: `黄琴海月(onnx)`, `あみたろ(onnx)`, Beatrice v2 JVS
  Corpus x2).
- Start/Stop/Gain/Pitch/Index funcionam na interface.
- **Pendente ajustar**: campo `Gpu` tava em `cpu[-1]` — precisa trocar pra GPU
  CUDA (RTX 3070 Ti) na próxima sessão, senão latência alta.
- **Pendente**: campos `Audio in` / `Audio out` em "none" — só populam depois
  de instalar o VB-Cable.

### Não feito ainda
- VB-Cable **não instalado** — precisa o André clicar "Install Driver" +
  confirmar UAC + reiniciar o PC (driver de kernel, não dá pra automatizar
  via terminal sem supervisão).
- Nenhum teste real de ponta a ponta no WhatsApp Business ainda.

### Próxima sessão — retomar daqui
1. André instala VB-Cable (`tools/vbcable/VBCABLE_Setup_x64.exe`, como admin) +
   reinicia o PC.
2. Abrir o voice-changer de novo: `tools/voicechanger/dist/main/main.exe cui --https false --no_cui True`
   (via PowerShell direto, não via `.bat`/`cmd` — ver problema 4 acima).
3. Configurar: `Audio in` = microfone físico, `Audio out` = "CABLE Input",
   `Gpu` = CUDA (não `cpu`).
4. Escolher modelo de voz definitivo (testar 2-3 dos que já vêm prontos).
5. Configurar `CABLE Output` como microfone padrão do WhatsApp Business (ou do
   Windows, se o WhatsApp Business não deixar escolher por app).
6. Teste real: gravar nota de voz no WhatsApp Business, ouvir antes de mandar
   pra alguém de verdade.
