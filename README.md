# Painel de Senhas — Parque Chimanski

Site estático (HTML puro, sem build). Funciona na Vercel como está.

## Estrutura
- `index.html` — o painel (configurações no topo do `<script>`, objeto `CONFIG`)
- `media/video1.mp4` — vídeo do parque (sem áudio)
- `media/logo.png` — logo
- `media/chamada.mp3` — som da chamada
- `vercel.json` — cache dos arquivos de mídia

## Subir
1. Crie o repositório no GitHub e envie o conteúdo desta pasta na raiz.
2. Na Vercel: Add New → Project → importe o repositório.
3. Framework Preset: **Other** · Build Command: vazio · Output Directory: vazio (raiz) → Deploy.

## Uso na TV
- Abra a URL no Chrome e pressione **F11** (ou `chrome --kiosk URL`).
- Para o som liberar sem tocar numa tecla: `--autoplay-policy=no-user-gesture-required`.
- Teclado: números + **Enter** chamam · **Backspace** apaga · **Esc** cancela · **\*** chama de novo · **Delete** desfaz · **Ctrl+Alt+R** zera · **F1** ajuda.
- As senhas ficam salvas no navegador daquele computador (localStorage).
