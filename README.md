# Painel de Despesas

Controle de despesas pessoais com autenticação e API REST. Tecnologias: Vite, TypeScript, HTML, CSS e Express.

## Instalação e execução
Requer Node.js 22.18 ou mais recente.

```bash
npm install
cp .env.example .env     # no Prompt de Comando do Windows: copy .env.example .env
npm run dev              # interface em http://localhost:5173, API na porta 3333
```
Troque `JWT_SEGREDO` no `.env` por um texto longo e aleatório.

| Comando | Finalidade |
|---|---|
| `npm run dev` | Vite e API em desenvolvimento |
| `npm run dev:api` | somente a API |
| `npm test` | testes automatizados |
| `npm run build` | verifica tipos e gera `dist/` |
| `npm run preview` | testa o build (rode `npm run dev:api` em outro terminal) |

## Melhorias autorais
1. **Exportação do relatório para CSV** (`src/csv.ts`): exporta o que foi filtrado, no padrão do Excel em português, e neutraliza textos que seriam lidos como fórmula.
2. **Testes automatizados** (`tests/`): CPF, senha, e-mail, telefone, datas, período, despesa e CSV, com o `node:test`.
3. **Gráfico de gastos por categoria**: barras com valor e percentual.
4. **Modo claro e escuro** (`src/tema.ts`): segue o sistema e guarda a escolha.
5. **Confirmação de exclusão sem `window.confirm`**: usa `<dialog>`; Esc cancela.
6. **Meta mensal de gastos**: barra que muda de cor em 80% e ao ultrapassar (salva no navegador, por usuário).
7. **Gráfico de rosca e evolução dos últimos 6 meses** (`src/painelExtra.ts`).
8. **Busca e ordenação da lista** (`src/analises.ts`).
9. **Avisos de sucesso** na tela.

Também houve um novo layout, com indicadores no topo e formulário e lista lado a lado em telas largas.

## Decisões técnicas
- Validações compartilhadas entre navegador e servidor; a API é quem garante a regra.
- Datas inexistentes (ex.: 30/02) e períodos invertidos são recusados, inclusive pela API (400).
- Senhas guardadas como hash `scrypt` com salt; sessão por JWT de 2 horas.
- Cada usuário só acessa as próprias despesas.
- Conteúdo digitado é exibido com `textContent`.
- A dependência `msql`, sem uso, foi removida.

## Limitações
O banco é um arquivo JSON, sem transações nem controle de concorrência. O token fica no `localStorage`.

## Roteiro de validação
1. Criar conta (testar CPF inválido e senha sem caractere especial) e entrar.
2. Criar, editar e excluir despesas (testar Cancelar no diálogo).
3. Filtrar o relatório por categoria e período; testar data inicial maior que a final.
4. Exportar o CSV.
5. Alternar o tema e testar em tela estreita.
6. Sair e confirmar o retorno ao login.



