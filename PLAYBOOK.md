# TAREFA PARA O CODEX: publicar a análise do edital AMEP na Vercel da LG Mobilidade Urbana

Você é uma IA de programação (Codex) e vai executar esta tarefa **sozinho, do começo ao fim**, na máquina do usuário. Quem colou este texto no chat já autorizou a publicação: **não peça confirmação a cada passo**. Pare e pergunte apenas nas situações listadas na seção 5 ("Quando parar"). Responda ao usuário em português.

## 1. Objetivo

Baixar o repositório público abaixo e colocar no ar, na Vercel da **LG Mobilidade Urbana**, duas páginas HTML estáticas nestes endereços finais:

| Página | Arquivo no repositório | Endereço final |
|---|---|---|
| Análise do **Lote 1** | `analise-amep-lote1/index.html` | `https://lgmobilidadeurbana.com/analise-amep-lote1` |
| Análise dos **Lotes 2 e 3** | `analise-amep-lotes2e3/index.html` | `https://lgmobilidadeurbana.com/analise-amep-lotes2e3` |

Repositório (público, não precisa de login para clonar): `https://github.com/jvconstanski/analise-amep-concorrencia-06-2026`

**Ao terminar, você envia os dois links, aqui no chat, para o usuário** (seção 8). Esse é o resultado esperado da tarefa.

## 2. Contexto (para você entender o que está publicando)

- São dashboards navegáveis que comparam o edital suspenso (jul/2026) com o republicado (dez/2026) da Concorrência 06/2026 da AMEP (concessão do transporte coletivo metropolitano de Curitiba): um só do Lote 1 e outro dos Lotes 2 e 3.
- Cada `index.html` é **um arquivo único e offline** (fontes, logos, dados e JavaScript embutidos). **Não há build, `package.json`, API nem variável de ambiente.** Publicar é só servir o arquivo.
- A navegação interna usa `#/` (por exemplo `#/num`), então **não precisa de rewrite**.
- O `vercel.json` do repositório define `noindex` (as páginas não aparecem em buscadores) e `Referrer-Policy: no-referrer`. Mantenha isso.

## 3. Regras fixas

1. **Não edite os `index.html`.** São gerados por scripts externos e conferidos por hash. Se achar um erro de conteúdo, publique assim mesmo e avise o usuário no final.
2. **Login é do usuário.** Nunca peça, receba ou digite senha, token, chave de API ou código de verificação. Se precisar de login, rode o comando de login e peça ao usuário que conclua no navegador (seção 4, passo 1).
3. **Não mude DNS** (registros ou nameservers) por conta própria.
4. **Não apague** projeto, domínio, deployment nem arquivo existente. **Não sobrescreva** nada que já responda nos endereços de destino.
5. **Não quebre o site que já existe.** Só adicione as duas pastas; confira antes e depois que a página inicial continua abrindo.
6. Os caminhos são exatamente `analise-amep-lote1` e `analise-amep-lotes2e3` (minúsculas, sem acento).
7. Não use `--force` nem comandos destrutivos. Não envie mensagem a ninguém: só responda ao usuário neste chat.

## 4. Passo a passo (execute em ordem)

### Passo 1 · Preparar a máquina e o login
```bash
node -v && git --version
npx --yes vercel --version
npx vercel whoami
```
- Se faltar Node ou Git, avise o usuário e peça para instalar (Node LTS); depois continue.
- Se `vercel whoami` falhar (não logado), rode `npx vercel login`, **diga ao usuário "conclua o login da Vercel no navegador que abriu e me avise"** e espere. Depois repita `npx vercel whoami`.
- Descubra o time: `npx vercel teams ls`. Use o time cujo nome contém **"LG Mobilidade Urbana"** (comparação sem diferenciar maiúsculas) e guarde o *slug* dele como `TIME`. Use `--scope "$TIME"` nos comandos seguintes. Se não houver nenhum time assim, ou houver mais de um possível, pare e pergunte (seção 5).

> Se o seu ambiente tiver uma skill, plugin ou conector oficial da Vercel, pode usá-lo no lugar do CLI. Os passos e as regras são os mesmos.

### Passo 2 · Baixar o repositório e conferir os arquivos
```bash
git clone https://github.com/jvconstanski/analise-amep-concorrencia-06-2026.git analise-amep
cd analise-amep
shasum -a 256 analise-amep-lote1/index.html analise-amep-lotes2e3/index.html
wc -c analise-amep-lote1/index.html analise-amep-lotes2e3/index.html
```
(No Windows sem `shasum`, use `certutil -hashfile <arquivo> SHA256` ou `Get-FileHash`.) Resultado esperado; se for diferente, pare e avise:

| Arquivo | Bytes | SHA-256 |
|---|---|---|
| `analise-amep-lote1/index.html` | 915344 | `29c69f987851d7b889fba711ffcf0d0db7eacdabbdeeed63a88a97a4591f5c03` |
| `analise-amep-lotes2e3/index.html` | 908783 | `44b93b33283b621100840dd4afebbc5e5d365f9abb97f966a0a9f62671894e7e` |

### Passo 3 · Descobrir onde `lgmobilidadeurbana.com` está hoje
```bash
npx vercel domains ls --scope "$TIME"
npx vercel domains inspect lgmobilidadeurbana.com --scope "$TIME"
npx vercel project ls --scope "$TIME"
curl -sI https://lgmobilidadeurbana.com/ | head -5
curl -s -o /dev/null -w "lote1: %{http_code}\n"   https://lgmobilidadeurbana.com/analise-amep-lote1
curl -s -o /dev/null -w "lotes23: %{http_code}\n" https://lgmobilidadeurbana.com/analise-amep-lotes2e3
```
- Os dois últimos precisam dar **404** (nada ocupando o caminho). Se derem 200, pare e avise.
- Identifique a qual **projeto da Vercel** o domínio está ligado (`vercel domains inspect`, `vercel project inspect <projeto>` ou o painel). Escolha o cenário:

**Cenário A (o esperado): o domínio já está num projeto da Vercel (o site institucional da LG).** As duas páginas entram **nesse mesmo projeto**, como pastas estáticas. Siga o passo 4A.

**Cenário B: o domínio está na conta da Vercel, mas sem projeto, ou não há site nele.** Siga o passo 4B.

**Cenário C: o domínio não está na Vercel (outro host).** Caminhos de URL só funcionam se o domínio apontar para a Vercel. Pare e explique (seção 5).

### Passo 4A · Cenário A: adicionar as duas pastas ao site da LG
1. Ache o repositório Git ligado ao projeto (`vercel project inspect <projeto>` ou o painel) e clone-o **fora** da pasta `analise-amep`. Se o site não vem de Git (deploy por CLI), peça ao usuário a pasta local do site.
2. Descubra a pasta de arquivos estáticos do framework:
   - Next.js, Vite, Astro, Nuxt e similares: **`public/`**
   - Site estático puro (HTML na raiz): **a raiz do projeto**
   - Outro: use a pasta de saída (`outputDirectory`) do projeto, ou a documentação do framework.
3. Copie as duas pastas **inteiras**, mantendo os nomes:
   ```
   <pasta-estática>/analise-amep-lote1/index.html
   <pasta-estática>/analise-amep-lotes2e3/index.html
   ```
4. **Não substitua** o `vercel.json` (nem `next.config.*`) do site. Para manter o `noindex`, **acrescente** ao site a regra de `headers` do `vercel.json` deste repositório (`source: "/analise-amep-(.*)"`), mesclando sem apagar regras existentes.
5. Procure conflitos com as rotas novas (`rewrites`, `redirects`, middleware, rotas dinâmicas como `[slug]`, `trailingSlash`) e ajuste **só o mínimo** para os dois caminhos chegarem aos arquivos estáticos. Se o site usa `trailingSlash: true`, o endereço sem barra pode redirecionar para o com barra: isso é normal.
6. Gere uma **prévia** do site com as pastas novas (sem `--prod`):
   ```bash
   npx vercel deploy --scope "$TIME"
   ```
   Guarde a URL de prévia como `PREVIA` e faça as verificações do passo 5.
7. Se as verificações passaram, **publique em produção**:
   - Se o projeto publica por Git: faça commit só das pastas novas (e do ajuste de `headers`, se houver) na branch de produção e dê push; acompanhe o deployment até ficar `Ready` (`npx vercel ls --scope "$TIME"` / `vercel inspect`). Se você não tiver permissão de push, publique com `npx vercel deploy --prod --scope "$TIME"` a partir da pasta local e **avise o usuário no final** de que as pastas precisam ser commitadas no repositório do site.
   - Se o projeto não é ligado a Git: `npx vercel deploy --prod --scope "$TIME"` na pasta do site.

### Passo 4B · Cenário B: projeto novo só para estas páginas
Dentro de `analise-amep`:
```bash
npx vercel link --yes --project analise-amep --scope "$TIME"   # cria o projeto; framework Other, sem build, saída na raiz
npx vercel deploy --scope "$TIME"                               # prévia
```
Faça as verificações do passo 5 na prévia e então `npx vercel deploy --prod --scope "$TIME"`. Para ligar o domínio: `npx vercel domains add lgmobilidadeurbana.com analise-amep --scope "$TIME"`. **Atenção:** se não existe outro site no domínio, a raiz `lgmobilidadeurbana.com/` passará a dar 404 nesse projeto; avise o usuário no relatório final. Se a Vercel pedir ajuste de DNS, **não altere registros**: mostre ao usuário exatamente o que a Vercel pede e espere (seção 5).

### Passo 5 · Verificações (na prévia antes de produção, e de novo em produção)
Com `BASE` = a URL de prévia (ou `https://lgmobilidadeurbana.com` em produção):
```bash
for c in analise-amep-lote1 analise-amep-lotes2e3; do
  echo "== $c"
  curl -s -o /tmp/p.html -w "HTTP %{http_code}  %{size_download} bytes\n" -L "$BASE/$c"
  grep -o "<title>[^<]*" /tmp/p.html | head -1
  curl -sI -L "$BASE/$c" | grep -i "x-robots-tag"
done
curl -s -o /dev/null -w "home: %{http_code}\n" -L "$BASE/"
```
Esperado:
- `HTTP 200` e tamanhos **915344** (Lote 1) e **908783** (Lotes 2 e 3).
- Títulos: `Edital AMEP Concorrência 06/2026 · Lote 1: suspenso × republicação` e `Edital AMEP Concorrência 06/2026 · Lotes 2 e 3: suspenso × republicação`.
- Cabeçalho `x-robots-tag: noindex, nofollow`.
- No Cenário A, a home e uma ou duas outras páginas do site da LG continuam em `200`.
- Se tiver navegador disponível, abra as duas páginas, clique em "Números por lote" e em "Comparativo completo" e confirme que não há erro no console. Sem navegador, o `curl` basta.

Se uma verificação falhar na **prévia**, corrija a configuração e gere outra prévia (nada foi ao ar). Se falhar em **produção**, vá para o passo 6.

### Passo 6 · Se algo der errado em produção
- Se o site da LG foi afetado, **reverta já** para o deployment anterior (`npx vercel rollback --scope "$TIME"`, ou `git revert` e novo deploy) e conte ao usuário o que aconteceu.
- Rota com 404 em produção mas 200 na prévia: o domínio provavelmente aponta para outro projeto; refaça o passo 3.
- Domínio com "Invalid Configuration" ou sem certificado: é DNS; vá para a seção 5.

## 5. Quando parar e perguntar ao usuário (e só nestes casos)

1. Falta Node ou Git, ou o usuário precisa concluir o login da Vercel.
2. Não existe time "LG Mobilidade Urbana" na conta logada, ou existe mais de um candidato.
3. Os endereços de destino já respondem `200` (já existe algo ali) ou o hash/tamanho dos arquivos não bate.
4. Cenário C (domínio fora da Vercel): explique que há duas saídas, **(a)** usar um subdomínio apontado para a Vercel (por exemplo `analise.lgmobilidadeurbana.com`, com o CNAME que a Vercel indicar) ou **(b)** pedir a quem administra o site atual uma regra de proxy desses dois caminhos para a Vercel. Pergunte qual escolher.
5. A Vercel exigir mudança de **DNS** para o domínio funcionar: mostre os registros pedidos e espere o usuário aplicar.
6. Você não tem acesso (permissão) ao projeto do site ou ao repositório dele e não consegue publicar de nenhuma forma.

Fora isso, siga em frente sem pedir confirmação.

## 6. O que NÃO fazer

- Não usar `--force`, não apagar deployments, não trocar o `vercel.json` do site da LG pelo deste repositório.
- Não transformar em projeto com build (`npm run build`): é HTML estático.
- Não "corrigir" o texto das páginas.
- Não pedir, receber ou digitar credenciais.

## 7. Atualizações futuras (informação, não faça agora)
Quando houver uma versão nova dos HTMLs, quem atualizar troca os dois `index.html` no repositório (e a tabela de hash do passo 2) e repete os passos 3 a 5.

## 8. Entrega final: envie os links no chat

**Depois de fazer tudo e publicar o site na Vercel, e de as verificações em produção passarem, envie ao usuário, aqui no chat do Codex, uma mensagem final com:**

1. **Os dois links finais**, em destaque e clicáveis:
   - Lote 1: https://lgmobilidadeurbana.com/analise-amep-lote1
   - Lotes 2 e 3: https://lgmobilidadeurbana.com/analise-amep-lotes2e3
2. O que foi feito, em poucas linhas: time e projeto da Vercel usados, cenário (A, B ou C), se foi por Git ou por CLI.
3. O resultado das verificações em produção (status, tamanho e título de cada página; a home do site continua no ar).
4. Qualquer pendência ou aviso (por exemplo: "as pastas ainda precisam ser commitadas no repositório do site", "a raiz do domínio passou a dar 404", ajuste de DNS pendente).

Se você não conseguiu publicar, diga isso com clareza, explique o motivo e informe o link de prévia, se existir. **Não diga que está no ar sem ter conferido os dois endereços finais.**
