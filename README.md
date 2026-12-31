# Core Forense: simulador educacional

Este projeto apresenta uma demonstração educacional de operações de documentos, auditoria encadeada e controles simulados. O estado é mantido em memória pelo `DatabaseSimulator`; os dados iniciais são exemplos definidos no código, não dados reais ([server.ts](server.ts)).

## O que a demonstração faz

- Mantém documentos, auditoria e partições em arrays em memória; `reset()` restaura os exemplos iniciais.
- Calcula SHA-256 nos registros de auditoria e verifica o encadeamento em memória. Isso não oferece armazenamento imutável nem proteção contra alteração do processo.
- Filtra documentos pelo nível e departamento enviados na requisição. É lógica demonstrativa, sem PostgreSQL, RLS do PostgreSQL ou autenticação de claims JWT.
- Expõe rotas Express para estado, documentos, auditoria, DDL simulado, partições, concorrência e assistência Gemini.
- Inicializa `@google/genai` com `GEMINI_API_KEY` e solicita `gemini-3.5-flash`. Identidade, disponibilidade e resposta do modelo não foram verificadas.

## Dependências declaradas

Dependências e intervalos declarados em [package.json](package.json); não indicam instalação ou validação.

**dependencies:** `@google/genai` (`^2.4.0`), `@tailwindcss/vite` (`^4.1.14`), `@vitejs/plugin-react` (`^5.0.4`), `lucide-react` (`^0.546.0`), `react` (`^19.0.1`), `react-dom` (`^19.0.1`), `vite` (`^6.2.3`), `express` (`^4.21.2`), `dotenv` (`^17.2.3`), `motion` (`^12.23.24`).

**devDependencies:** `@types/node` (`^22.14.0`), `autoprefixer` (`^10.4.21`), `esbuild` (`^0.25.0`), `tailwindcss` (`^4.1.14`), `tsx` (`^4.21.0`), `typescript` (`~5.8.2`), `vite` (`^6.2.3`), `@types/express` (`^4.17.21`). Vite consta nos dois grupos.

## Scripts declarados

Scripts declarados em `package.json`; build e execução não foram validados.

| Script | Comando declarado |
| --- | --- |
| `dev` | `tsx server.ts` |
| `build` | `vite build && esbuild server.ts --bundle --platform=node --format=cjs --packages=external --sourcemap --outfile=dist/server.cjs` |
| `start` | `node dist/server.cjs` |
| `clean` | `rm -rf dist` |
| `lint` | `tsc --noEmit` |

## Limites e estado de verificação

- Não há PostgreSQL real nem WORM físico; dados e estados de partição são mantidos em memória ([server.ts](server.ts)).
- Não há certificação, homologação ou conformidade ISDS demonstrada. Menções a ISDS no código não comprovam conformidade.
- Não há desempenho medido nem testes do projeto comprovados. Build e execução não foram validados.
- O projeto não foi verificado como pronto para produção. Os caminhos de desenvolvimento e produção no código não comprovam validação operacional.
- O identificador Gemini consta no código, mas a identidade e disponibilidade do modelo não foram verificadas.
- Os mecanismos simulados não devem ser usados para proteger dados reais.

Não foi declarada licença.
