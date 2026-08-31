# Dashboard LibertCar - Painel Operacional

## Como rodar

1. Instale as dependências:
   npm install

2. Rode em modo desenvolvimento:
   npm run dev

3. Abra o navegador no endereço mostrado (geralmente http://localhost:5173)

## Como gerar versão de produção (para hospedar)

   npm run build

Isso cria a pasta `dist/` com os arquivos estáticos prontos para subir em
qualquer host (Vercel, Netlify, GitHub Pages, etc).

## Estrutura

- src/Dashboard.jsx  -> componente principal (todo o dashboard + dados embutidos)
- src/main.jsx       -> ponto de entrada React
- src/index.css      -> Tailwind CSS
