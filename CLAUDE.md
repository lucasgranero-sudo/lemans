# FUNILARIA - ORÇAMENTOS

Aplicação web mobile-first para uma funilaria (oficina de lataria e pintura de
veículos) registrar orçamentos de reparo que hoje são feitos no papel.
Usuários: o dono (pai do cliente do projeto) + ajudantes.

## Premissas (não quebrar)

1. **Arquivo único, sem build.** Todo o app vive em `index.html` (HTML + CSS + JS
   inline). Dependências externas só via CDN: `@supabase/supabase-js` e `jspdf`.
   Não introduzir React, bundler, npm ou build step sem pedido explícito.
2. **Mobile-first.** O uso principal é no celular, em pé, no meio da oficina.
   Botões grandes, poucos campos por tela, funciona com uma mão.
3. **Backend = Supabase.** Postgres + Auth (e-mail/senha) + Storage (bucket `fotos`).
   Schema completo em `supabase-setup.sql`. A chave `anon` fica no `index.html`
   (é pública por design; o banco é protegido por RLS).
4. **RLS simples e real.** Qualquer usuário autenticado tem acesso total; ninguém
   sem login enxerga nada. Sign-up público desativado — usuários criados no painel.
5. **Nunca inventar números.** Total = soma dos itens (qtd × valor unitário) − desconto.
   Sem estimativa, sem arredondamento "esperto".
6. **Config no topo do index.html.** `SUPABASE_URL` e `SUPABASE_ANON_KEY` como
   constantes claramente marcadas.

## Modelo de dados (ver supabase-setup.sql)

- `clientes` — nome, telefone, documento, observações
- `servicos` — catálogo: nome, tipo (servico/peca/mao_de_obra), preço padrão, ativo
- `orcamentos` — numero (identity), cliente (+ snapshot nome/telefone), veículo
  (placa/marca/modelo/cor/ano), status (aberto/aprovado/recusado/concluido),
  observações, desconto, total, validade_dias, data, criado_por (+ nome)
- `orcamento_itens` — descricao, tipo, quantidade, valor_unitario, ordem
- `orcamento_fotos` — storage_path (bucket `fotos`)

### Decisões de cálculo

- Total exibido e salvo = `Σ(quantidade × valor_unitario) − desconto`.
- Snapshot do cliente no orçamento: nome/telefone são copiados para o orçamento no
  momento em que ele é salvo, para o PDF antigo não mudar se o cadastro do cliente mudar.
- `numero` do orçamento é sequencial do banco (identity), exibido como `#0001`.

## Formatos

- **Entrada de valores: padrão brasileiro** (`1.234,56`). Função `parseNum()` trata
  ponto como milhar e vírgula como decimal.
- Exibição sempre pt-BR via `toLocaleString('pt-BR')` / `fmtBRL()`.
- Placa: aceitar formato antigo (ABC-1234) e Mercosul (ABC1D23), sempre em MAIÚSCULA.

## Funcionalidades

### Login
Tela única de e-mail/senha (Supabase Auth). Sessão persiste. Botão "Sair".

### Orçamentos
- Novo: cliente (busca ou cadastra) → veículo → itens (do catálogo ou digitados) →
  desconto → observações → salvar.
- Itens: linha com descrição, tipo, qtd, valor unitário, subtotal, `×` para remover.
- Lista/busca por nº, nome do cliente ou placa; filtro por status.
- Editar / duplicar / mudar status / excluir.

### Fotos
Upload para o bucket `fotos`, caminho `orcamento/<id>/<uuid>.<ext>`. Miniaturas na
tela do orçamento. Compressão no cliente antes do upload (canvas, máx ~1600px).

### PDF e WhatsApp
- **PDF**: gerado no cliente com jsPDF — cabeçalho da oficina, dados do cliente e
  veículo, tabela de itens, total, validade, observações.
- **WhatsApp**: no celular usa `navigator.share({files:[pdf]})` (compartilha o PDF
  direto pro contato). Sem suporte a share de arquivo → abre `wa.me/<tel>?text=` com
  resumo em texto + total, e baixa o PDF à parte.

### Catálogo de serviços
CRUD simples de `servicos` (nome, tipo, preço, ativo). Usado como fonte dos itens.

### Configuração da oficina
Nome, telefone, endereço, CNPJ da funilaria para o cabeçalho do PDF.
Guardado em `localStorage` (não é dado sensível nem multiusuário crítico) —
chave `funilaria_config`.

## Identidade visual

Oficina se chama **LE MANS – Tecnologia em Reparos Automotivos**.
- `--accent: #d81f2a` (vermelho), `--accent-2: #1c2128` (grafite, botão "Novo"),
  fundo claro `--bg:#f4f6f9`. Preto / branco / vermelho.
- Logo = **JPG real do cliente**, 150x150, embutido em base64 na var CSS `--logo`
  (`:root`). Usado como `background` em `.login-card .brand` (170px, tela de login)
  e `.topbar .logo` (chip branco 44px sobre o vermelho). Self-contained, sem arquivo.
  Se vier versão maior/PNG transparente, trocar o base64 da var `--logo`.
- `CFG_PADRAO.nome` já vem preenchido com o nome da oficina para o cabeçalho do PDF.
- Se o cliente mandar o arquivo real do logo (PNG/SVG), trocar por base64 embutido.

## Armadilhas

- IDs de orçamento (`numero`) são `bigint` — ok para número, mas o `id` é uuid.
- Placa como string sempre; nunca parsear.
- `navigator.share` com arquivos só existe em HTTPS e nem todo desktop suporta —
  sempre ter fallback.
- Supabase Storage: URL de bucket privado precisa de `createSignedUrl` (expira).
  Para miniaturas, gerar signed URLs sob demanda.
- Sessão expirada: interceptar erro 401 e mandar pro login.

## Deploy

Site estático — `index.html` na raiz. **GitHub Pages** ligado:
- Repo: `github.com/lucasgranero-sudo/lemans` (público), Pages = branch `main` / root.
- URL: **https://lucasgranero-sudo.github.io/lemans/**
- Funciona em subpath porque tudo é relativo/hash-routing e a única dependência
  externa (supabase-js CDN) é URL absoluta. HTTPS ok (Pages já dá).
- Fluxo de atualização: commitar em `main` e `git push` — Pages rebuilda sozinho (~1 min).
- Git local: branch `master`, empurra pra `main` (`git push origin master:main`).
  Push/publish é bloqueado pelo classificador do agente — o usuário roda o push.

## Ambiente Supabase (já provisionado)

- Projeto: `funilaria`, ref `aeyvfjbcrrnwjdxceovi`, região São Paulo, plano free.
- URL: `https://aeyvfjbcrrnwjdxceovi.supabase.co`
- Chave no index.html: **publishable key** novo formato (`sb_publishable_...`), não o
  JWT `anon` legado. `@supabase/supabase-js@2` do CDN aceita as duas.
- Signup público e "Confirm email" **desligados**. Usuários criados à mão no painel.
- Primeiro usuário criado: `rgbailao66@gmail.com`.
- **Gotcha:** o Google Tradutor do Chrome trava o dashboard do Supabase (erro
  `removeChild`). O modal "operação destrutiva" + tradução = crash na hora de rodar SQL.
  Para rodar SQL pelo navegador: desligar tradução, ou injetar o valor direto no
  editor Monaco e clicar Run.

## Estado atual / próximos passos

- [x] Parte 1: login + clientes + orçamentos + itens + catálogo + busca
- [x] Supabase provisionado (banco + auth + storage + 1 usuário)
- [x] Identidade visual LE MANS (vermelho/grafite + logo SVG)
- [ ] Testar login no app de verdade (pendente)
- [ ] Trocar logo SVG pelo arquivo real, se o cliente mandar
- [ ] Parte 2: fotos + PDF + WhatsApp
- [ ] Parte 3: PWA (manifest + service worker) + deploy Netlify
- [ ] Criar os demais usuários (ajudantes)
