# Qualidade do Ar — Frontend

Frontend moderno para o projeto de qualidade do ar (React + Vite + Tailwind). Pronto para integrar com sua API (FastAPI, etc.).

## Requisitos
- Node.js 18+
- npm ou pnpm ou yarn

## Começar
```bash
# dentro da pasta
npm install
npm run dev
```

Crie um arquivo `.env` na raiz com a URL do backend:
```
VITE_API_BASE_URL=http://localhost:8000
```

## Build
```bash
npm run build
npm run preview
```

## Estrutura
- `src/services/api.js`: helpers para chamar o backend (ajuste caminhos conforme sua API real).
- `src/pages/*`: páginas principais.
- `src/components/*`: componentes reutilizáveis (cards, gráficos, métricas).

## Integrações sugeridas
- Substitua os dados simulados por chamadas reais (ex.: `api.latestReadings()`).
- Conecte o upload de datasets a um endpoint `POST /datasets/upload` usando `FormData`.
- Adapte rotas conforme seu backend existir (ex.: `/stations`, `/predict`, `/health`).

## Design
- Layout sóbrio e tecnológico, com ênfase em legibilidade e performance.
- Tailwind usado para acelerar a estilização.
