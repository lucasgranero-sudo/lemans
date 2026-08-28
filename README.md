# Funilaria - Orçamentos

App web (mobile-first) para registrar orçamentos de reparo de veículos.
Página única (`index.html`), banco e login no **Supabase**.

---

## Passo a passo para colocar no ar

### 1. Criar o projeto no Supabase (grátis)

1. Acesse https://supabase.com e crie uma conta (pode usar login do GitHub/Google).
2. **New project** → dê um nome (`funilaria`), defina uma senha de banco (guarde),
   escolha a região **South America (São Paulo)**.
3. Espere ~2 minutos o projeto subir.

### 2. Criar as tabelas

1. No projeto: menu lateral **SQL Editor** → **New query**.
2. Abra o arquivo [`supabase-setup.sql`](supabase-setup.sql), copie tudo, cole e clique **Run**.
3. Deve aparecer "Success. No rows returned".

### 3. Desligar cadastro público

1. Menu **Authentication** → **Sign In / Providers** → **Email**.
2. Desligue **Allow new users to sign up** (só você cria usuários).
3. Salve.

### 4. Criar os usuários (pai + ajudantes)

1. Menu **Authentication** → **Users** → **Add user** → **Create new user**.
2. Preencha e-mail e senha de cada pessoa. Marque **Auto Confirm User**.
3. Repita para cada ajudante.

> Dica: o e-mail não precisa ser real (ex.: `pai@funilaria.local`), mas precisa
> ter formato de e-mail. Anote as senhas.

### 5. Pegar as chaves e colocar no app

1. Menu **Settings** (engrenagem) → **API**.
2. Copie **Project URL** e a chave **anon public**.
3. Abra `index.html`, no topo do `<script>` tem:

   ```js
   const SUPABASE_URL      = "COLE_AQUI";
   const SUPABASE_ANON_KEY = "COLE_AQUI";
   ```

   Cole os dois valores. A chave `anon` **pode** ficar pública — o banco é
   protegido por RLS (só quem tem login acessa).

### 6. Testar localmente

Abra `index.html` no navegador (duplo clique já funciona). Faça login com um dos
usuários criados.

### 7. Publicar (Netlify)

1. Acesse https://app.netlify.com → **Add new site** → **Deploy manually**.
2. Arraste a pasta `funilaria` inteira para a área indicada.
3. Pronto: você recebe um endereço tipo `https://algo.netlify.app`.
4. Em **Site configuration → Change site name** dá para trocar para algo como
   `funilaria-do-seu-pai.netlify.app`.

> HTTPS é obrigatório (o Netlify já dá de graça). Sem HTTPS o login e o
> compartilhamento de PDF no WhatsApp não funcionam.

### 8. Ícone na tela inicial do celular (Parte 3)

Depois de publicado, abrir o site no Chrome/Safari do celular → menu →
**Adicionar à tela de início**. Vira um "app".

---

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O app inteiro |
| `supabase-setup.sql` | Script que cria o banco (rodar 1 vez no Supabase) |
| `CLAUDE.md` | Notas técnicas do projeto |
| `README.md` | Este guia |

## Custo

Supabase free: 500 MB de banco, 1 GB de fotos, 50k logins/mês. Netlify free:
100 GB de tráfego/mês. Uma funilaria não chega perto disso. **R$ 0/mês.**
