# Sistema de Rodízio CCB — PWA v3.3

## Publicar no GitHub Pages

1. Extraia o arquivo ZIP.
2. Envie **todos os arquivos e a pasta `icons`** para a raiz do repositório. O `index.html` precisa ficar na raiz.
3. No GitHub, abra **Settings → Pages** e publique a branch principal usando a pasta `/ (root)`.
4. Acesse o endereço HTTPS publicado. No Chrome/Edge, use **Instalar aplicativo** (ou o menu do navegador). No celular, escolha **Instalar app** ou **Adicionar à tela inicial**.

O pacote é um PWA, não um APK. O arquivo `index.html` sozinho não instala o aplicativo: o manifesto, o service worker e os ícones também precisam ser publicados.

## Notificações

O service worker está pronto para exibir notificações push recebidas, mas o envio ainda não está integrado. O GitHub Pages hospeda arquivos estáticos e não agenda nem envia mensagens. Para avisos com o aplicativo fechado, será necessário conectar um serviço de push e um backend para guardar inscrições e programar os lembretes. O WhatsApp atual somente abre uma conversa com o texto preenchido; alguém precisa tocar em **Enviar**.
