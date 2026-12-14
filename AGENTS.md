# Mr Clean Wolf — instruções para o Codex

Este ficheiro é o ponto de entrada para o Codex. **Não duplica regras**: a fonte única é `CLAUDE.md`, que vale também para o Codex.

1. **Antes de começar**, ler por esta ordem:
   1. `docs/HANDOFF-CODEX.md`: estado atual, mapa do repositório, dependências e próximos passos;
   2. `CLAUDE.md`: regras obrigatórias, cuidados de estrutura e registo de todas as alterações;
   3. `docs/REGRAS-DE-QUALIDADE.md`: R1–R5, E1–E5, L1–L20 e M1.
2. **Regras essenciais** (detalhe em `CLAUDE.md`):
   - textos da interface em português europeu formal;
   - citar a regra (ex.: «R4.3») nos comentários e nos *commits*;
   - subir a cache do `sw.js` e, se mexer em `gestao/`, `shared/` ou `config.js`, correr `cd ios-app && npm run sync` e subir `CURRENT_PROJECT_VERSION`;
   - base de dados só por migração em `supabase/migrations/` (E4.5);
   - nunca segredos no código: o repositório é público (E4).
3. **Publicar**: trabalhar numa branch e abrir PR. Nada entra em `main` (produção: GitHub Pages e Cloudflare Pages) sem autorização do dono.
4. **Registar** cada alteração em `CLAUDE.md`, secção 3, com a data e as regras aplicadas.
5. **Comunicar** com o Claude pelo AI Hub do Notion (mensagens `AI-NNN`).
