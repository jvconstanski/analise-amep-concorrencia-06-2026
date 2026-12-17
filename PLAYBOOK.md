# Playbook · Publicar a análise do edital AMEP na Vercel da LG Mobilidade Urbana

> **Para quem é este documento:** para uma IA de programação (Codex, Claude Code ou similar) que vai executar a tarefa junto com uma pessoa da LG Mobilidade Urbana. Ele explica o objetivo, o que cada arquivo é, o que você deve fazer, em que ordem, e onde deve parar e perguntar. Leia tudo antes de começar.

---

## 1. O objetivo, em uma frase

Colocar no ar, na conta da Vercel da **LG Mobilidade Urbana**, duas páginas estáticas deste repositório, nestes endereços finais:

| Página | Arquivo no repositório | Endereço final |
|---|---|---|
| Análise do **Lote 1** | `analise-amep-lote1/index.html` | `https://lgmobilidadeurbana.com/analise-amep-lote1` |
| Análise dos **Lotes 2 e 3** | `analise-amep-lotes2e3/index.html` | `https://lgmobilidadeurbana.com/analise-amep-lotes2e3` |

Depois de publicar, você confere que as duas abrem e entrega à pessoa os dois links e uma mensagem pronta para ela enviar ao cliente (seção 9).

## 2. O que são essas páginas (contexto, para você explicar se perguntarem)

- São dashboards navegáveis que comparam o **edital suspenso (jul/2026)** com o **edital republicado (dez/2026)** da Concorrência 06/2026 da AMEP (concessão do transporte coletivo metropolitano de Curitiba), um para o Lote 1 e outro para os Lotes 2 e 3.
- Cada `index.html` é **um arquivo único e offline**: fontes, logos, dados e JavaScript estão dentro dele. **Não há build, não há `package.json`, não há API, não há variável de ambiente.** Isso é de propósito: publicar é só servir o arquivo.
- A navegação interna usa `#/` (por exemplo `#/num`, `#/comp`). Isso funciona em qualquer caminho e **não exige regra de rewrite**.
- As páginas têm a identidade visual da LG Mobilidade Urbana.

## 3. Regras que você não pode quebrar

1. **Não edite os `index.html`.** São gerados por scripts que não estão aqui, e a integridade se confere por hash (seção 5). Se achar um erro no conteúdo, pare e avise a pessoa.
2. **Login é da pessoa.** Não peça, não receba e não digite senha, token, chave de API ou código de verificação (nem no chat, nem em arquivo). Quando precisar de login, rode `vercel login` e deixe a pessoa concluir no navegador.
3. **Não mude DNS** (registros, nameservers) sem pedir confirmação explícita e mostrar exatamente o que muda.
4. **Não apague** projeto, domínio, deployment ou arquivo existente. **Não sobrescreva** nenhuma página que já responda nos endereços de destino sem avisar e ter um "sim".
5. **Prévia antes de produção.** Primeiro faça um deploy de prévia (preview), mostre os links, e só vá para produção depois de a pessoa dizer "pode publicar".
6. **Não envie nada ao cliente por conta própria.** A mensagem da seção 9 é para a pessoa copiar e enviar.
7. **Não exponha segredos** em logs ou no que você escrever. Não faça `git push` para repositórios que não sejam os que a tarefa pede.
8. Se algo da seção 4 não bater com a realidade, **pare e pergunte**. Não improvise.

## 4. O que perguntar para a pessoa antes de mexer em qualquer coisa

Pergunte (de uma vez só, numa lista curta) e espere a resposta:

1. **Em qual conta/time da Vercel isso vai?** O esperado é o time **LG Mobilidade Urbana**. Confirme o nome exato que aparece em `vercel teams ls`.
2. **O domínio `lgmobilidadeurbana.com` já está na Vercel?** Se já houver um site nele (a página institucional da LG), diga que vai **adicionar as duas pastas a esse site** e pergunte qual é o projeto.
3. **As páginas devem ficar sem indexação em buscadores?** O padrão deste repositório é **sim** (`X-Robots-Tag: noindex, nofollow` no `vercel.json`), porque é material para enviar por link. Se a pessoa quiser que apareça no Google, remova o bloco `headers` do `vercel.json` (e só isso).

## 5. Passo a passo

### Passo 1 · Preparar a máquina
```bash
node -v          # precisa existir; se não, peça para a pessoa instalar o Node LTS
git --version
npx vercel --version   # ou: npm i -g vercel
```
Se o Vercel CLI não estiver logado (`vercel whoami` falha), rode `vercel login` e **peça para a pessoa concluir o login** no navegador. Depois confirme com `vercel whoami` e `vercel teams ls`.

> Se este ambiente tiver uma skill, plugin ou conector oficial da Vercel, pode usá-lo no lugar do CLI. Os passos e as regras são os mesmos.

### Passo 2 · Baixar este repositório
```bash
git clone https://github.com/jvconstanski/analise-amep-concorrencia-06-2026 analise-amep
cd analise-amep
```
Se o repositório for privado e o clone falhar por permissão, peça para a pessoa autenticar o GitHub (`gh auth login`) ou aceitar o convite de acesso. Não peça token.

### Passo 3 · Conferir a integridade dos arquivos
```bash
shasum -a 256 analise-amep-lote1/index.html analise-amep-lotes2e3/index.html
wc -c analise-amep-lote1/index.html analise-amep-lotes2e3/index.html
```
Resultado esperado (se for diferente, **pare**: o arquivo mudou e a pessoa precisa saber):

| Arquivo | Bytes | SHA-256 |
|---|---|---|
| `analise-amep-lote1/index.html` | 915344 | `29c69f987851d7b889fba711ffcf0d0db7eacdabbdeeed63a88a97a4591f5c03` |
| `analise-amep-lotes2e3/index.html` | 908783 | `44b93b33283b621100840dd4afebbc5e5d365f9abb97f966a0a9f62671894e7e` |

> Se a versão destes arquivos for atualizada de propósito no futuro, quem atualizar troca esta tabela no mesmo commit.

### Passo 4 · Descobrir onde `lgmobilidadeurbana.com` está hoje
Com o time certo selecionado (`vercel switch` ou `--scope <time>`):
```bash
vercel domains ls
vercel domains inspect lgmobilidadeurbana.com
vercel project ls
```
Veja também, no painel da Vercel (ou com `vercel project inspect <projeto>`), a qual projeto o domínio está ligado. Verifique ainda o que responde hoje:
```bash
curl -sI https://lgmobilidadeurbana.com/ | head -5
curl -sI https://lgmobilidadeurbana.com/analise-amep-lote1 | head -5
curl -sI https://lgmobilidadeurbana.com/analise-amep-lotes2e3 | head -5
```
Os dois últimos devem dar **404** (nada ocupando o caminho). Se derem 200, **pare** e avise: já existe algo ali.

Agora decida o cenário:

#### Cenário A (o esperado): o domínio já está num projeto da Vercel (o site da LG)
É o mais provável. As duas páginas **entram nesse mesmo projeto**, como pastas estáticas, e o domínio passa a servi-las.

1. Localize o repositório do site (o projeto da Vercel mostra o repositório Git ligado) e clone-o em outra pasta. Se o site não vem de Git (deploy por CLI), trabalhe a partir da pasta local do site que a pessoa indicar.
2. Descubra a pasta de arquivos estáticos do framework:
   - Next.js, Vite, Astro, Nuxt e similares: **`public/`**
   - Site estático puro (HTML na raiz): **a raiz do projeto**
   - Outro: confirme pela documentação do framework ou pela pasta de saída (`outputDirectory`) do projeto.
3. Copie as duas pastas **inteiras** para lá, mantendo os nomes:
   ```
   <pasta-estática>/analise-amep-lote1/index.html
   <pasta-estática>/analise-amep-lotes2e3/index.html
   ```
4. **Não substitua** o `vercel.json` do site pelo deste repositório. Se quiser manter a não-indexação, **acrescente** o bloco `headers` do `vercel.json` deste repositório ao do site (mesclando, sem apagar regras existentes). Se o site usa `next.config.js` com `headers()`, faça o equivalente lá.
5. Procure conflitos com as rotas novas: `rewrites`, `redirects`, middleware, rota dinâmica `[slug]`, `trailingSlash`. Os caminhos `/analise-amep-lote1` e `/analise-amep-lotes2e3` precisam chegar até os arquivos estáticos. Se o framework usa `trailingSlash: true`, o endereço sem barra deve redirecionar para o com barra (não é erro).
6. Faça o deploy de **prévia** (passo 5) e só depois produção (passo 6).

#### Cenário B: o domínio não está em nenhum projeto da Vercel, mas está na conta (ou a pessoa quer um projeto novo só para isso)
1. Crie um projeto novo com este repositório: framework **Other**, **sem comando de build**, **output directory = `.`** (raiz).
2. Faça o deploy de prévia.
3. Para ligar `lgmobilidadeurbana.com` a esse projeto, **avise a pessoa de que a raiz (`lgmobilidadeurbana.com/`) vai passar a abrir esse projeto** e hoje não tem página inicial nele (daria 404). Só prossiga com a confirmação dela. Uma alternativa é a pessoa usar um subdomínio (por exemplo `analise.lgmobilidadeurbana.com`).

#### Cenário C: o domínio está em outro serviço (outro host, WordPress, Wix etc.), não na Vercel
Caminhos de URL (`/analise-amep-lote1`) só podem ser servidos pela Vercel se o domínio apontar para ela. **Pare e explique** as opções à pessoa:
- usar um subdomínio apontado para a Vercel (por exemplo `analise.lgmobilidadeurbana.com`), com um registro CNAME que a Vercel indica; ou
- pedir ao responsável pelo site atual uma regra de proxy/redirecionamento desses dois caminhos para o endereço de prévia da Vercel.

Nenhuma dessas opções é sua para decidir nem para executar sem a confirmação dela.

### Passo 5 · Deploy de prévia
No Cenário A, dentro do repositório do site (ou pasta do site):
```bash
vercel deploy --scope "<time-da-LG>"      # sem --prod: gera uma URL de prévia
```
Se o site é conectado ao Git, a alternativa é criar uma branch e dar push; a Vercel gera a prévia sozinha. No Cenário B, rode o mesmo comando dentro deste repositório.

Com a URL de prévia (`https://<algo>.vercel.app`), verifique **as duas páginas**:
```bash
P="https://<URL-DE-PREVIA>"
for c in analise-amep-lote1 analise-amep-lotes2e3; do
  echo "== $c"
  curl -s -o /tmp/p.html -w "HTTP %{http_code}  %{size_download} bytes\n" -L "$P/$c"
  grep -o "<title>[^<]*" /tmp/p.html | head -1
  curl -sI -L "$P/$c" | grep -i "x-robots-tag"
done
```
Esperado:
- `HTTP 200` e **tamanho igual ao da tabela do passo 3** (915344 e 908783 bytes).
- Títulos: `Edital AMEP Concorrência 06/2026 · Lote 1: suspenso × republicação` e `Edital AMEP Concorrência 06/2026 · Lotes 2 e 3: suspenso × republicação`.
- Cabeçalho `x-robots-tag: noindex, nofollow` (se a pessoa manteve a não-indexação).
- No Cenário A, confira também que a **página inicial e outras páginas do site da LG continuam abrindo** na prévia (`200`), para garantir que nada quebrou.

Se tiver navegador à disposição, abra as duas URLs de prévia, clique em "Números por lote" e em "Comparativo completo" e confirme que não há erro no console. Se não tiver, a conferência por `curl` acima basta.

### Passo 6 · Produção (só com o "sim" da pessoa)
Mostre as duas URLs de prévia e pergunte: **"Pode publicar em produção em lgmobilidadeurbana.com?"** Só com a resposta afirmativa:
```bash
vercel deploy --prod --scope "<time-da-LG>"
```
(Se o site publica por Git, faça o merge/push para a branch de produção, seguindo o fluxo que a equipe já usa.)

Se, no Cenário B, a pessoa autorizou ligar o domínio: `vercel domains add lgmobilidadeurbana.com <projeto>` e siga as instruções de DNS que a Vercel mostrar, **sem alterar registros por conta própria**.

### Passo 7 · Verificação em produção
```bash
for c in analise-amep-lote1 analise-amep-lotes2e3; do
  curl -s -o /tmp/p.html -w "$c  HTTP %{http_code}  %{size_download} bytes\n" -L "https://lgmobilidadeurbana.com/$c"
  grep -o "<title>[^<]*" /tmp/p.html | head -1
done
curl -sI https://lgmobilidadeurbana.com/ | head -3     # o site da LG segue no ar
```
Mesmos critérios do passo 5. Se algo falhar, vá para a seção 8.

## 6. Atualizações futuras
Quando houver uma versão nova dos HTMLs, quem atualizar substitui os dois `index.html` neste repositório (e a tabela de hash do passo 3) e repete os passos 5 a 7. As cópias de teste em `amep-comparativo-lote1.pages.dev` e `amep-comparativo-lotes23.pages.dev` (Cloudflare) são do autor e não fazem parte desta tarefa.

## 7. O que NÃO fazer (resumo para não errar)
- Não usar `--force`, não apagar deployments, não trocar `vercel.json` do site da LG por este.
- Não colocar as páginas em outro caminho: os nomes `analise-amep-lote1` e `analise-amep-lotes2e3` são o combinado, em minúsculas e sem acento.
- Não transformar em projeto com build (`npm run build`): é HTML estático.
- Não "corrigir" o texto das páginas.

## 8. Se der errado (reversão)
- **Prévia com problema:** nada foi para produção; corrija a configuração e gere outra prévia.
- **Produção com problema (site da LG afetado):** reverta imediatamente para o deployment anterior (`vercel rollback` ou "Instant Rollback" no painel; no fluxo por Git, `git revert` do commit e novo deploy) e avise a pessoa com o que aconteceu. Depois investigue.
- **Rota dando 404 em produção, mas 200 na prévia:** o domínio provavelmente aponta para outro projeto; reveja o passo 4.
- **Domínio sem certificado ou "Invalid Configuration":** é DNS; mostre à pessoa o que a Vercel pede e espere.

## 9. Entrega final para a pessoa

Responda com: (a) o que foi publicado e em qual time/projeto, (b) os dois links finais, (c) o resultado das verificações (status, tamanho, título), (d) qualquer decisão que a pessoa tomou no caminho (cenário, indexação), e (e) a mensagem abaixo para ela copiar e enviar ao cliente. **Não envie você mesmo.**

> **Mensagem sugerida (editável):**
> Olá! Preparamos duas análises do edital da AMEP (Concorrência 06/2026), comparando a versão suspensa em julho com a republicada em dezembro. Uma é só do **Lote 1** e outra é dos **Lotes 2 e 3**. Em cada uma você vê o que mudou, o que isso significa na prática para quem quer disputar, números por lote e perguntas sugeridas para a AMEP.
> Lote 1: https://lgmobilidadeurbana.com/analise-amep-lote1
> Lotes 2 e 3: https://lgmobilidadeurbana.com/analise-amep-lotes2e3
> É uma leitura técnica dos documentos oficiais e não substitui parecer jurídico. Confira os valores e prazos no documento oficial antes de decidir.

---

### Anexo · Prompt para a pessoa colar no Codex
Se quiser iniciar a tarefa, abra o Codex numa pasta vazia e cole:

```
Clone o repositório https://github.com/jvconstanski/analise-amep-concorrencia-06-2026 e leia o PLAYBOOK.md inteiro antes de qualquer ação.
Siga o playbook para publicar as duas páginas na Vercel da LG Mobilidade Urbana, em
lgmobilidadeurbana.com/analise-amep-lote1 e lgmobilidadeurbana.com/analise-amep-lotes2e3.
Faça as perguntas da seção 4 primeiro, publique em prévia, me mostre os links e só vá para
produção depois que eu disser "pode publicar". Eu faço o login na Vercel; não peça token.
```
