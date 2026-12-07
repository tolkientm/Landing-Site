# Landing Page — Direito à Saúde | David Passos Advocacia

Landing page estática (HTML, CSS e JavaScript puros) para campanha no Google Ads.

## Estrutura

```
index.html
style.css
script.js
images/
  logo.webp      ← logo do escritório
  david.webp     ← foto profissional do Dr. David
  favicon.webp   ← ícone da aba
```

## Configuração

- **WhatsApp:** número e mensagem automática ficam no topo do `script.js` (objeto `CONFIG`).
- **Google Ads / GTM:** cole o snippet do Google Tag Manager no `<head>` do `index.html`.
  Cada clique em botão de WhatsApp envia o evento `whatsapp_click` (com `botao_origem`) ao `dataLayer`.

## Publicação no GitHub Pages

1. Suba os arquivos para o repositório.
2. Em *Settings → Pages*, selecione a branch `main` e a pasta `/root`.
3. (Opcional) Configure um subdomínio, ex.: `saude.davidpassosadvocacia.com.br`.
