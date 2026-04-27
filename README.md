# Manuel Massunguna — Link in Bio

Página de links pessoais pronta para deploy na Vercel.

## 🚀 Deploy na Vercel

### Opção 1 — Via GitHub (recomendado)
1. Faz upload desta pasta para um repositório GitHub
2. Vai a [vercel.com](https://vercel.com) → "New Project"
3. Importa o repositório
4. A Vercel detecta o Vite automaticamente
5. Clica em "Deploy" — pronto!

### Opção 2 — Via Vercel CLI
```bash
npm install -g vercel
npm install
vercel
```

## ✏️ Personalizar

### Mudar os links das redes sociais
Abre `src/App.jsx` e edita os URLs na lista `links`:
```js
url: 'https://instagram.com/SEU_USUARIO'
url: 'https://tiktok.com/@SEU_USUARIO'
url: 'https://facebook.com/SEU_USUARIO'
url: 'https://wa.me/244XXXXXXXXX'  // teu número Angola
```

### Adicionar a tua foto
No ficheiro `src/App.jsx`, substitui o bloco `avatar-placeholder` por:
```jsx
<img src="/foto.jpg" alt="Manuel Massunguna" className="avatar-img" />
```
E coloca a tua foto na pasta `public/` com o nome `foto.jpg`.

No CSS (`src/App.css`), usa a classe `.avatar-placeholder` para estilizar a imagem.

## 🛠️ Desenvolvimento local
```bash
npm install
npm run dev
```
