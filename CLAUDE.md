# apofenia7/apofenia7

Repositório de perfil do GitHub. Contém um `README.md` e as imagens em `assets/`.
Não é um produto — não adicione build, CI, framework ou
documentação de arquitetura aqui.

## Invariantes

- **Nomes.** O perfil mostra só o que é do autor. Em texto público ele aparece
  como «médico». Clínica e sistemas clínicos não entram aqui.
- **Este repo não é fonte de verdade sobre o ecossistema.** Os protocolos
  transversais vivem fora daqui. Não replique doutrina.
- **Sem conteúdo de fachada.** Nenhum título, card ou seção sem destino ou texto
  real. Seção vazia sai da página; volta quando houver o que mostrar.
- **Links.** Todo projeto com destino público linka do próprio card. Os privados
  ficam sem link, cobertos pela nota "private repositories by design".

## Prancha e registro (desde 25/10/2026)

- O topo é a **Pl. 0 — le Fou**: a figura (silhueta do avatar no ar, asas de
  mariposa, a luz, o globo das capas le Fou Records) com a camada de anotação em
  magenta `#d4007a`. O texto público usa *le Fou* e "a figura do avatar, no ar".
- **"What is running"** é o registro dos sistemas na régua de 7 estados (proposed →
  generated → verified → integrated → deployed → observed → operable). Estado
  muda só com evidência e com data. Sistemas privados: nome + estado, sem link,
  sem descrição. Os estados de 25/10/2026 foram confirmados por Mateus.
- Para mudar um estado: troque `scale-N.svg` e o rótulo `N/7 · estágio` da
  linha, e atualize a data em "AS OF". Os `scale-1…7.svg` já existem.
- le Fou Records é selo **em preparação**: não escrever que está lançado.

## Pl. 1 (desde 29/12/2026)

- A Pl. 1 mostra o campo 10, sem linha plantada. Ao mudar o método ou os
  pontos, refaça a pergunta, a figura da resposta e a contagem de 451 em 999.
- Música e arte ficam em seções separadas.

## Imagens

- `assets/plate0/pl0-{light,dark}.svg`: prancha 880×628 com fundo opaco
  (`#ffffff` / `#0d1117`), para continuar legível quando o tema do GitHub
  diverge do tema do sistema. Figura embutida como PNG de paleta (960 px,
  6 níveis); textos convertidos em contorno (sem fontes externas).
- `scale-*.svg` e `tile-*.svg`: neutros (cinza `#6e7781` + magenta), um arquivo
  para os dois temas.
- Capas `lefou-*.jpg`: 440 px, JPEG progressivo, `quality=82`, `optimize=True`.
- Todo `<img>` precisa de `alt` descritivo — descreve a imagem, não o projeto.
- Peso: alvo de até 500 KB **por visita** (uma tiragem da prancha + capas +
  glifos; hoje ~500 KB, sem folga). `assets/` soma ~715 KB porque guarda as duas
  tiragens. Até 25/10/2026 o alvo era `assets/` < 500 KB no total; mudou por
  decisão de Mateus, porque nenhuma visita baixa as duas tiragens. Os 7 JPGs do
  layout anterior foram removidos em 25/10/2026 (estão no histórico do git).

## Layout

O registro usa `<table>` porque é o que o GitHub renderiza. Em mobile a tabela
vira scroll horizontal — limitação conhecida e aceita. Não troque por outro
esquema sem testar no app do GitHub. `<picture>` com `prefers-color-scheme`
escolhe a prancha clara ou escura; escreva `<picture>`/`<source>` numa linha só.

## Pendência conhecida

O link "website" aponta para `mateusabreu.vercel.app`, o endereço canônico que o
próprio site declara (o antigo `mateus-site-ebon.vercel.app` redireciona para
ele). Ainda é subdomínio autogerado ao lado de domínio próprio. Substituir quando houver domínio
próprio para o site pessoal.
