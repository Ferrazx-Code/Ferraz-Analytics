# Ferraz Analytics
Painel administrativo com **dados de demonstração** (React, TypeScript, Vite, React Router, Recharts).

## Executar (Node 18+)
    npm install
    npm run dev      # http://localhost:5173
    npm test
    npm run build && npm run preview

## Estrutura
- `src/services/api.ts`: dados mockados e ponto de integração com API real
- `src/lib/logic.ts`: filtros, ordenação, paginação, indicadores, CSV e validação (testados)
- `src/components/ui.tsx`: componentes reutilizáveis
- `src/pages/`: um arquivo por módulo

## Observações
- Edições ficam no localStorage; limpe os dados do site para restaurar.
- O estado de erro pode ser testado em Configurações.
- Os testes cobrem as regras de negócio, não a interface.
- Autenticação não está incluída. Em produção, configure o servidor para devolver `index.html` em todas as rotas.
