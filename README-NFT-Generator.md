# NFT Generator Web — Guia de Configuração

## O que é

Um único arquivo HTML que roda no seu browser.
Cole o link de uma pasta do Google Drive, ajuste os pesos,
clique em Gerar e baixe um ZIP com todas as imagens e metadatas.

**Sem servidor. Sem instalação. Sem backend.**

---

## Passo 1 — Criar projeto no Google Cloud

1. Acesse https://console.cloud.google.com
2. Clique em **"Selecionar projeto" → "Novo projeto"**
3. Nome: `nft-generator` → Criar

---

## Passo 2 — Ativar a Google Drive API

1. Menu lateral → **APIs e Serviços → Biblioteca**
2. Pesquise **"Google Drive API"** → Ativar
3. Pesquise **"Identity Services"** (não precisa ativar, já vem)

---

## Passo 3 — Tela de Consentimento OAuth

1. **APIs e Serviços → Tela de Consentimento OAuth**
2. Tipo: **Externo** → Criar
3. Nome do app: `NFT Generator`
4. E-mail de suporte: seu e-mail
5. **Escopos** → Adicionar:
   - `https://www.googleapis.com/auth/drive.readonly`
   - `https://www.googleapis.com/auth/userinfo.email`
   - `https://www.googleapis.com/auth/userinfo.profile`
6. **Usuários de teste**: adicione seu e-mail (enquanto o app não for publicado)
7. Salvar

---

## Passo 4 — Criar credenciais OAuth

1. **APIs e Serviços → Credenciais**
2. **+ Criar Credenciais → ID do cliente OAuth**
3. Tipo: **Aplicativo da Web**
4. Nome: `NFT Generator Web`
5. **Origens JavaScript autorizadas** (adicione TODAS onde vai usar):
   ```
   http://localhost
   http://localhost:8080
   http://127.0.0.1:8080
   https://seu-dominio.com
   ```
   > Se abrir o HTML direto como arquivo (`file://`), adicione `null` (não recomendado, use um servidor local)

6. **URIs de redirecionamento**: deixar em branco (não é necessário para este fluxo)
7. **Criar** → copie o **Client ID**

---

## Passo 5 — Configurar no HTML

Abra o arquivo `nft-generator-web.html` em qualquer editor de texto e encontre:

```javascript
const GOOGLE_CLIENT_ID = 'SEU_CLIENT_ID_AQUI.apps.googleusercontent.com';
```

Substitua pelo Client ID copiado:

```javascript
const GOOGLE_CLIENT_ID = '123456789-abcdefgh.apps.googleusercontent.com';
```

Salve o arquivo.

---

## Passo 6 — Rodar localmente

**Opção A — Python (mais simples):**
```bash
# Na pasta onde está o HTML:
python3 -m http.server 8080
# Acesse: http://localhost:8080/nft-generator-web.html
```

**Opção B — Node.js:**
```bash
npx serve .
# Acesse: http://localhost:3000/nft-generator-web.html
```

**Opção C — VS Code:**
Instale a extensão "Live Server" e clique em "Go Live"

> ⚠️ Não abra o HTML diretamente via `file://` — o Google OAuth não funciona sem um servidor HTTP.

---

## Estrutura esperada da pasta no Drive

```
📁 Minha Coleção/                ← cole este link
├── 📁 Background/
│   ├── 🖼 orange.png
│   ├── 🖼 blue.png
│   └── 🖼 gold#5.png            ← #5 = 5% de chance
├── 📁 Fur/
│   ├── 🖼 black.png
│   └── 🖼 white.png
├── 📁 Hat/
│   ├── 🖼 magic hat.png
│   ├── 🖼 purrs hat.png
│   └── 🖼 none#60.png           ← sem chapéu = 60% de chance
└── 📁 Filter/                   ← trait fixo (use só 1 arquivo)
    └── 🖼 filter.png
```

**Convenção de peso no nome do arquivo:**
- `blue.png` → peso igual a todos sem sufixo
- `gold#5.png` → 5% de chance
- `none#60.png` → 60% de chance
- `rare#2.png` → 2% de chance

---

## Compartilhamento da pasta

Para que o app consiga ler a pasta, você tem duas opções:

**Opção A (recomendada):** Faça login com a mesma conta Google dona da pasta.
A pasta pode ser privada — o token OAuth dará acesso.

**Opção B (pasta pública):** Compartilhe a pasta como
"Qualquer pessoa com o link pode ver", cole o link e faça login com qualquer conta.

---

## Output — o que vem no ZIP

```
MinhaColecao_collection.zip
├── images/
│   ├── 1.png
│   ├── 2.png
│   └── ... (todas as imagens compostas)
├── metadata/
│   ├── 1.json
│   ├── 2.json
│   └── ... (metadata individual de cada NFT)
└── metadata.json  ← arquivo unificado (toda a coleção)
```

**Formato do metadata (padrão OpenSea):**
```json
{
  "name": "MFButters #1",
  "description": "...",
  "image": "ipfs://SEU_CID/1.png",
  "edition": 1,
  "attributes": [
    { "trait_type": "Background", "value": "Orange" },
    { "trait_type": "Fur",        "value": "Black"  },
    { "trait_type": "Hat",        "value": "None"   },
    { "trait_type": "Filter",     "value": "Filter" }
  ]
}
```

---

## Publicar online (opcional)

Se quiser hospedar o app para outros usarem:

**GitHub Pages (grátis):**
1. Crie um repositório no GitHub
2. Faça upload do HTML
3. Vá em Settings → Pages → Deploy from branch
4. Acesse `https://seu-usuario.github.io/repo/nft-generator-web.html`
5. Adicione essa URL nas **Origens JavaScript autorizadas** nas credenciais do Google Cloud

**Netlify (grátis):**
1. Arraste a pasta para https://app.netlify.com
2. Adicione a URL do Netlify nas origens autorizadas

---

## Troubleshooting

**"redirect_uri_mismatch" ou "Not a valid origin"**
→ Adicione `http://localhost:8080` (ou a URL que está usando) nas
Origens JavaScript autorizadas nas credenciais OAuth

**"Access blocked: This app's request is invalid"**
→ Verifique se o Client ID está correto no HTML

**"This app isn't verified"**
→ Clique em "Advanced" → "Go to NFT Generator (unsafe)" — só aparece
enquanto o app estiver em modo de teste (não publicado)

**Imagens não carregam / 403 no download**
→ Verifique se está logado com a conta dona da pasta, ou se a pasta
está compartilhada publicamente

**Geração muito lenta**
→ Normal para canvas no browser. Cada imagem leva 0.5–3s dependendo
do número de camadas e tamanho. Para coleções grandes (+500), reduza
o tamanho da imagem para 800×800px.
