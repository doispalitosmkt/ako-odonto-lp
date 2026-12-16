# AKO ODONTO — Onepage

Página estática em HTML, CSS e JavaScript, com hero editorial, formulário de avaliação, quatro tratamentos em destaque, catálogo dos 13 serviços com fotografias ilustrativas, antes e depois com quatro casos reais, fachada, história da Dra. Elza Nara, carrossel de depoimentos e seção de localização com mapa.

## Prévia local

Na pasta do projeto:

```powershell
python -m http.server 5173 --bind 127.0.0.1
```

Abra http://127.0.0.1:5173/. A interface não precisa de dependências para funcionar localmente.

Publicação de produção: https://lp.akoodonto.com/ . O código principal está em `doispalitosmkt/ako-odonto-lp`; o repositório de preview não participa da publicação na Cloudflare.

O subdomínio está configurado na zona DNS Cloudflare de `akoodonto.com`, com certificado HTTPS gerenciado pela plataforma. Requisições HTTP redirecionam para HTTPS preservando o caminho e os parâmetros da URL. A publicação desta LP não substitui o site institucional em `akoodonto.com`.

## Publicação na Cloudflare

Cloudflare Workers Static Assets, Worker `ako-odonto-lp`, domínio personalizado `lp.akoodonto.com`. O site é servido por arquivos estáticos, sem script de servidor, banco ou bindings.

Configuração do deploy automático pelo GitHub: branch `main`, raiz `/`, build `npm run build`, deploy `npx wrangler deploy`. Não são necessárias variáveis de aplicação. Node `24.19.0` e Wrangler `4.151.0`.

```sh
npm ci
npm run build
npm run deploy:check
```

O build apenas copia `index.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, `assets/`, `css/` e `js/` para `dist/`. Ao mudar o FAQ ou os serviços, atualize também o JSON-LD no `index.html` e o `llms.txt`. Arquivos de configuração, README e pasta Git não são publicados. Credenciais ficam nas configurações de build da Cloudflare, nunca nos arquivos da LP.

## Compartilhamento social

Open Graph e Twitter Card usam uma imagem 1200 × 630 px criada a partir da fotografia real da Dra. Elza com o bebê. A imagem é servida pelo próprio domínio `lp.akoodonto.com`, assim como as URLs de compartilhamento e a canonical da LP.

## Formulário

Apenas interface, máscara de telefone e validação local. Não envia dados, não gera conversão de lead e não redireciona automaticamente. A integração do formulário com WhatsApp, RD Station ou ambos será definida depois pelo usuário. Ao tentar enviar dados válidos, a interface informa a indisponibilidade do agendamento e permite contato manual com a clínica. Os botões verdes de WhatsApp abrem diretamente a conversa com a equipe, sem transmitir os dados digitados no formulário.

Dados pessoais não são salvos em storage nem incluídos nos eventos de interface enviados ao dataLayer. O Google Tag Manager original permanece configurado para a versão pública; nas prévias em localhost e GitHub Pages, fica inativo para os testes não entrarem na medição da clínica.

## Interações

- Menu e navegação por âncoras, incluindo menu mobile com fechamento por Escape.
- Tratamentos encaminham ao formulário, sugerindo o assunto sem apagar texto escrito pelo visitante.
- Catálogo completo em três grupos de serviços, com 13 fotografias ilustrativas em WebP e carregamento sob demanda.
- Carrossel com 15 trechos de avaliações reais do Google e links individuais para a fonte. Mostra um cartão e metade do próximo, com arraste, botões, contador e navegação por setas, Home e End; sem reprodução automática.
- Comparadores de antes e depois independentes, com arraste, teclado e foco visível. Quatro casos reais da AKO; dois pares novos fornecidos pelo usuário foram convertidos para WebP sem retoque, e os outros dois pares permanecem nas fotografias originais.
- FAQ em acordeão.
- CTA verde de WhatsApp fixo no celular depois do hero, com botões de contato ao fim das seções principais. O formulário continua acessível no hero, no menu e nos links individuais dos serviços.
- Animação Lottie de dente, local, pausada fora de tela e compatível com redução de movimento.
- Links de localização, avaliações, Instagram, telefone e contato manual.
- Mapa incorporado do Google, estações de acesso, bairros atendidos e link para abrir a rota até a clínica. O mapa carrega sob demanda ao se aproximar da seção; endereço e link de rota permanecem visíveis sem ele.
- Crédito do rodapé com “2P Growth Lab” em VT323, carregada localmente com licença OFL.

Fontes e arquivos de interface são auto-hospedados. As imagens de uso são WebP, exceto dois pares originais de antes e depois em JPG. Consulte [assets/CREDITS.md](assets/CREDITS.md) para origens, licenças e créditos. A verificação visual e funcional está documentada no relatório local `design-qa.md`, mantido fora do GitHub conforme a política existente do projeto.
