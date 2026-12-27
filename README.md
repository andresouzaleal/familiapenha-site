# Site da Família Penha

Site da Igreja Cristã da Família Penha — `familiapenha.com.br`.
Publicação automática na Cloudflare (Workers Builds) a cada push na branch `main`.

## Estrutura

- `public/index.html` — página principal (por enquanto, o rascunho aprovado)
- `public/casais/` — futuro endereço do curso de casais

## Como publicar

O deploy é automático: alterou, fez commit e push na `main`, a Cloudflare
publica uma nova versão. Pull requests geram endereço de preview para revisar
antes de aprovar.

Configuração na Cloudflare (Workers & Pages → projeto → Settings → Builds):

- Build command: (vazio)
- Deploy command: `npx cf deploy ./public`
- Preview command: `npx cf previews deploy ./public`

## Domínio

O domínio `familiapenha.com.br` só é ligado ao projeto depois da aprovação
final (Settings → Domains & Routes). Até lá, o site vive no endereço
`*.workers.dev` de teste e o DNS principal não muda.
