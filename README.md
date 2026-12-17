# Análise AMEP · Concorrência 06/2026

Dois dashboards em HTML único e offline, que comparam o edital suspenso (jul/2026) com o republicado (dez/2026) da AMEP (transporte coletivo metropolitano de Curitiba), com o texto "o que isso significa na prática" escrito para quem quer entrar na licitação.

| Pasta | O que é | Endereço de destino |
|---|---|---|
| `analise-amep-lote1/index.html` | Só o Lote 1 (247 achados) | `lgmobilidadeurbana.com/analise-amep-lote1` |
| `analise-amep-lotes2e3/index.html` | Só os Lotes 2 e 3 (248 achados) | `lgmobilidadeurbana.com/analise-amep-lotes2e3` |

Cada `index.html` é autossuficiente (fontes, logos, dados e script embutidos): não tem build, não chama API e não precisa de internet para abrir.

**Para publicar na Vercel da LG Mobilidade Urbana, siga o [PLAYBOOK.md](PLAYBOOK.md)** (escrito para uma IA, como o Codex, executar sozinha: basta colar o conteúdo dele no chat).

Os dois já estão no ar, como cópia de teste, em `amep-comparativo-lote1.pages.dev` e `amep-comparativo-lotes23.pages.dev` (Cloudflare Pages, sem indexação).

Não edite os HTMLs à mão: são gerados por scripts que não estão neste repositório. Para mudar conteúdo, peça uma nova versão a quem gerou.
