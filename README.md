# Google Tradutor Clone

Este projeto é um clone simplificado do Google Tradutor, desenvolvido com [React](https://react.dev/) e [Vite](https://vitejs.dev/). Ele permite traduzir textos entre diferentes idiomas utilizando a API pública [MyMemory](https://mymemory.translated.net/doc/).

## Funcionalidades

- Tradução automática de textos entre os idiomas disponíveis.
- Seleção de idioma de origem e destino.
- Troca rápida entre idiomas de origem e destino.
- Feedback visual de carregamento durante a tradução.
- Exibição de mensagens de erro em caso de falha na tradução.
- Interface responsiva e moderna com TailwindCSS.

## Idiomas Suportados

- Português
- Inglês
- Espanhol
- Francês
- Alemão
- Italiano

## Estrutura do Projeto

```
├── public/
│   └── vite.svg
├── src/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── assets/
│       └── react.svg
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
├── .gitignore
└── README.md
```

## Como funciona

O componente principal [`App`](src/App.jsx) utiliza React Hooks para gerenciar estados e efeitos:

- **Estados:** Idioma de origem (`sourceLang`), idioma de destino (`targetLang`), texto de origem (`sourceText`), texto traduzido (`translatedText`), estado de carregamento (`isLoading`) e mensagens de erro (`error`).
- **Efeito:** Sempre que o texto de origem ou os idiomas mudam, uma requisição é feita à API para obter a tradução.
- **Troca de idiomas:** O botão entre os selects permite inverter rapidamente os idiomas e os textos.

## Instalação

1. **Clone o repositório:**

   ```sh
   git clone https://github.com/seu-usuario/google_tradutor.git
   cd google_tradutor
   ```

2. **Instale as dependências:**

   ```sh
   npm install
   ```

3. **Inicie o servidor de desenvolvimento:**

   ```sh
   npm run dev
   ```

4. **Acesse no navegador:**
   ```
   http://localhost:5173
   ```

## Scripts Disponíveis

- `npm run dev` — Inicia o servidor de desenvolvimento.
- `npm run build` — Gera a versão de produção.
- `npm run preview` — Visualiza a versão de produção localmente.
- `npm run lint` — Executa o ESLint para análise de código.

## Customização

- **Adicionar novos idiomas:** Basta incluir novos objetos no array `languages` em [`App.jsx`](src/App.jsx).
- **Estilos:** Os estilos principais estão em [`App.css`](src/App.css) e [`index.css`](src/index.css), utilizando TailwindCSS.

## Dependências Principais

- [React](https://react.dev/)
- [React DOM](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [TailwindCSS](https://tailwindcss.com/)
- [MyMemory API](https://mymemory.translated.net/doc/)

## Observações

- A API utilizada possui limitações de uso gratuito.
- Este projeto é apenas para fins educacionais e não está afiliado ao Google.

## Licença

Este projeto está sob a licença MIT.

---

Desenvolvido por Maycon Mikael
