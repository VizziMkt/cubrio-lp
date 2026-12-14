# Cubrio — Landing page de homologação

Versão HTML estática com identidade oficial e calculadora de cobertura.

## GitHub e Vercel
1. Extraia o ZIP e envie todo o conteúdo para a raiz de um repositório novo.
2. Na Vercel, importe o repositório em Add New > Project.
3. Framework Preset: Other. Root Directory: raiz do repositório (`./`). Build Command: vazio. Output Directory: `public`.
4. Deploy e teste a URL gerada.

## Teste local
Abra `public/index.html` no navegador. Não há dependências npm. A fonte Inter é solicitada ao Google Fonts; há fallback local.

## Antes da campanha
Esta versão é de homologação: não possui formulário de envio, CRM/webhook, Pixel ou GTM. A calculadora funciona no navegador e não transmite dados. Integrar e testar captação e tracking; confirmar oferta e preços; retirar os avisos de prévia e a meta robots noindex após aprovação para produção. Não apontar campanhas para esta versão.
