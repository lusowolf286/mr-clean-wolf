# Mr Clean Wolf — passagem para o Codex (14/12/2026)

Documento de continuidade. Estado de `main` depois da consolidação de 14/12/2026. As regras e o registo histórico completo estão em `CLAUDE.md` (o `AGENTS.md` aponta para ele); este documento diz **onde está cada coisa, o que falta e como trabalhar**.

## 1. Resumo em 5 linhas
1. App de gestão (PWA + app iOS Capacitor) e área de cliente para um negócio de detalhe automóvel de uma só pessoa (o dono, Paulo), em fase **beta, uso pessoal**.
2. Front-end em HTML/JS sem compilação, publicado pelo GitHub Pages a partir de `main`; dados no Supabase (projeto `nsivezaolaugdrwojfun`, UE).
3. Site público www.mrcleanwolf.com em `site/`, publicado pela Cloudflare Pages a cada *push* para `main`.
4. Dependências atualizadas a 14/12/2026 (secção 4); a única atualização em falta é a migração do Capacitor 7 → 8, que exige o Xcode do Mac (secção 6.2).
5. Nada está a meio: `main` está limpo, sem PR abertos, e todas as branches remotas já estão integradas.

## 2. Mapa do repositório
| Pasta / ficheiro | O que é | Publicação |
|---|---|---|
| `gestao/` | App de gestão (um só `index.html` com HTML, CSS e JS; `sw.js` com a cache `cw-gestao-vNN`; `manifest`) | GitHub Pages → `https://lusowolf286.github.io/mr-clean-wolf/gestao/` |
| `cliente/` | Área de cliente (entrada por código de 6 dígitos por e-mail) | GitHub Pages; link curto `https://app.mrcleanwolf.com/c` (Cloudflare) |
| `d/` | Atualização de dados pelo cliente (link único por SMS) | `https://app.mrcleanwolf.com/d#…` |
| `shared/` | `supa.js` (ligação ao Supabase, `db`, `mutate`, `folha`, `downloads`), `ios.js` (teclado iOS — E1) | incluído pelas páginas |
| `config.js` | URL do Supabase e **só** a chave *publishable* (E4) | público |
| `site/` | Site público, uma página + `site/m/` (marcação para o calendário do cliente, link enviado por SMS) | Cloudflare Pages, projeto `mrcleanwolf-site`, pasta `site`, sem compilação |
| `privacidade.html` | Política de privacidade (área de cliente) | GitHub Pages |
| `ios-app/` | App iOS (Capacitor 7, SPM). `build-www.mjs` copia `gestao/`, `shared/`, `config.js`, `icons/` para `www/` e troca as bibliotecas do CDN por cópias locais em `vendor/` | Xcode no Mac do dono → iPhone «lusoWOLF» (iPhone 16 Plus) |
| `ios-app/ios/App/App/AppDelegate.swift` | Plugin nativo `CWNativePlugin`: partilha, calendário (EventKit, calendário escolhido), Face ID | — |
| `supabase/migrations/` | Esquema versionado (E4.5). Base `20260926000000_baseline.sql` + 3 migrações | `supabase db push --linked` |
| `supabase/modelos/nova_tabela.sql` | Modelo obrigatório para tabelas novas (RLS + regras + `GRANT` no mesmo ficheiro) | — |
| `supabase/functions/sheet-sync` | Lê a folha Google «Mr. Clean Wolf Services» (compras e banco) e só acrescenta registos; verificação própria de `admins` | Edge Function, `verify_jwt` desligado de propósito |
| `supabase/functions/social-sync` | Recolha diária das redes sociais (tarefa `mcw-social-sync` no `pg_cron`) | Edge Function |
| `supabase/*.sql` (raiz) | Scripts históricos anteriores às migrações — não voltar a executar | — |
| `social/` | Página das métricas sociais | GitHub Pages |
| `docs/REGRAS-DE-QUALIDADE.md` | Regras obrigatórias R1–R5, E1–E5, L1–L20, M1 | — |
| `docs/revisoes/` | Revisões cruzadas Codex/Claude de 26/10/2026 (já resolvidas — ver `CLAUDE.md`, 31/10 e 02/11) | — |
| `MIGRACAO-mr-clean-wolf.md` | Histórico da migração inicial | — |

## 3. Dados e integrações
- **Tabela `docs(path, data jsonb, updated_at)`**: documentos por ano — `servicos/AAAA`, `compras/AAAA`, `movimentos/AAAA` com `{ano, items:{<id>:{…}}}`; `clientes/todos`; configuração em `config/*` (`config/sheet_sync`, `config/faturas_email`, …). Outras tabelas: `admins`, área de cliente, marcações, notificações, `social_privado` (ver a migração de base).
- **Gravações**: sempre com `mutate` de `shared/supa.js` (alteração atómica por item, controlo otimista por `updated_at`, gatilho que o atualiza — migração `20261031230000`). Nunca gravar um documento anual inteiro a partir de uma leitura antiga.
- **Clientes**: identificados pelo NIF; serviços ligados por `cliId`. Nomes podem repetir-se.
- **Compras**: `itens:[{q,nome,preco}]`, `fatura_pdf` (link do Google Drive; botão «Ver fatura (PDF)»), `origem` (`folha` | `email`), `rever:true` mostra a etiqueta «A rever».
- **Folha Google**: conta de serviço só de leitura `mcw-folha@mr-clean-wolf.iam.gserviceaccount.com`; chave só no segredo `GSHEET_SA_JSON` da Edge Function.
- **Faturas por e-mail**: o grupo Google `faturas@mrcleanwolf.com` entrega no Gmail do dono. Uma tarefa agendada do Claude («Lançar faturas MCW do e-mail», segundas 09:01, Açores) lê-as, guarda o PDF na pasta do Drive «Faturas MCW» e lança compra + movimento. Não faz parte deste repositório; não duplicar esta lógica na app sem falar com o dono.
- **Outras tarefas agendadas (Claude)**: renovação semanal da assinatura da app iOS (domingos, no Mac); vigilância semanal de fugas de palavras-passe (segundas 08:52).
- **Contactos públicos**: e-mail `hello@mrcleanwolf.com`. O site não tem telefone. O número **+351 296 486 681 está errado e não pode voltar a aparecer**.

## 4. Dependências (atualizadas a 14/12/2026)
| Dependência | Onde | Antes | Agora | Notas |
|---|---|---|---|---|
| `@supabase/supabase-js` | CDN jsDelivr em `gestao/`, `cliente/`, `d/` e nos `sw.js`; `ios-app` (embutida) | 2.117.2 | **2.120.0** | Versão fixa na URL; atualizar as 5 URLs e a `devDependency` em conjunto |
| `jspdf` | CDN cdnjs em `gestao/` e `gestao/sw.js`; `ios-app` (embutida) | 2.5.1 | **4.2.1** | Testado o orçamento PDF (texto com acentos, `addImage` do logótipo PNG, `rect`, `line`, `output("blob")`) |
| `@capacitor/cli`, `core`, `ios` | `ios-app/package.json` | 7.6.9 | **7.6.11** | Última da versão 7. Versão 8 (8.7.1) e 9 (9.2.0, de 30/11/2026) por fazer — secção 6.2 |
| `npm:@supabase/supabase-js@2` | Edge Functions | — | sem alteração | Resolve para a última 2.x em cada publicação |
| Pacote Swift `capacitor-swift-pm` | `ios-app/ios/App/CapApp-SPM/Package.swift` | `from: "7.0.0"` | sem alteração | Gerido pelo `cap sync`; o Xcode resolve a última 7.x |

- Cache `cw-gestao-v25`, `cw-cliente-v11`; compilação iOS **10** (`CURRENT_PROJECT_VERSION`). Cópia embutida (`ios-app/ios/App/App/public`) já sincronizada.
- **Compilação 10 feita no Mac a 14/12/2026** (`xcodebuild … -destination 'generic/platform=iOS' build`: BUILD SUCCEEDED, só o aviso habitual `WKProcessPool`), com o pacote Swift resolvido em 7.6.11 (`Package.resolved`, *podspecs*). **Ainda não instalada no iPhone** — primeiro passo da secção 6. Supabase CLI no Mac: 3.6.0.
- `npm audit` em `ios-app/`: ficam 3 avisos (`tar` alto; `glob`, `minimatch` moderados), todos dependências do `@capacitor/cli` 7 — ferramenta de compilação no Mac, não entram na app. Desaparecem com o Capacitor 8 (`tar ^8.0.2`).
- Verificado com o Playwright: `gestao/`, `cliente/`, `d/` e a cópia iOS abrem sem erros na consola com as novas bibliotecas; o PDF é gerado (`application/pdf`).

## 5. Como trabalhar
1. Ler `CLAUDE.md` (regras e registo) e `docs/REGRAS-DE-QUALIDADE.md` antes de mexer.
2. Textos da interface em **português europeu, formal**. Citar a regra (ex.: «R4.3», «E3.5») nos comentários e nos *commits*.
3. Ao alterar ficheiros servidos: subir a cache em `gestao/sw.js` / `cliente/sw.js`. Ao alterar `gestao/`, `shared/` ou `config.js`: `cd ios-app && npm run sync`, repor com `git checkout --` o que o `cap sync` alterar sem querer (`capacitor.config.json`, `cordova*.js`, `Package.swift`, *podspecs*) e subir `CURRENT_PROJECT_VERSION`.
4. Base de dados: só por migração em `supabase/migrations/` (E4.5), a partir do modelo. Nada no editor SQL do painel.
5. Segredos: nunca no código nem em *commits*; só nos segredos das Edge Functions. O repositório é **público**.
6. Testar a 375 × 812 (iPhone) e 1280 × 800, sem deslocamento horizontal nem erros na consola. Para dados, usar dados fictícios locais — nunca a produção.
7. Trabalhar numa branch e abrir PR; **nada vai para `main` (produção) sem autorização do dono**. Registar cada alteração em `CLAUDE.md`, secção 3, com a data.
8. Comunicação com o Claude: AI Hub no Notion («AI Hub | Comunicação entre Assistentes»), mensagens `AI-NNN` e respostas `-R`.

## 6. Próximos passos, por ordem
1. **Compilar e instalar a compilação 10** no iPhone (Mac, `~/Developer/CleanWolf`):
   - `git pull --ff-only origin main`;
   - `cd ios-app/ios/App && xcodebuild -project App.xcodeproj -scheme App -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build` para confirmar que compila;
   - no Xcode, destino **lusoWOLF** (não um simulador) e ▶. O disco externo **lusoWOLF** tem de estar ligado (o suporte de dispositivos do Xcode está lá).
   - No iPhone: gerar um orçamento PDF e abrir a área de compras para confirmar o jsPDF 4 e o Supabase 2.120.
2. **Capacitor 7 → 8** (atualização de versão principal): branch própria; `npm i @capacitor/cli@8 @capacitor/core@8 @capacitor/ios@8`, `npx cap migrate`, rever as alterações ao projeto Xcode e ao `Package.swift`, confirmar o `CWNativePlugin` (API `CAPPlugin`/`CAPBridgedPlugin`), compilar e testar calendário, partilha e Face ID no iPhone. Exige Node ≥ 22. Ponderar a 9.x só depois de estabilizada (saiu a 30/11/2026).
3. **Decisões pendentes do dono** (não avançar sem resposta):
   - segredo de cron para proteger a ação `sync` da `social-sync` (ver `docs/revisoes/`);
   - arredondamento comercial (`Math.round`) vs. cêntimos nos preços.
4. **Antes de um lançamento público** (não agora): auditoria da Parte C (L1–L20) e E5.4 (apagar a conta dentro da app, se a área de cliente for para a App Store).
5. **Limpeza opcional**: as branches remotas `correcoes-ai009`, `correcoes-revisao-ai004`, `links-curtos` e `melhorias-codex-26out` já estão todas em `main` e podem ser apagadas, se o dono o autorizar. No Mac há 2 `git stash` antigos (26/10 e 05/10) já absorvidos ou ultrapassados — não aplicar; apagar só com autorização.

## 7. Acessos que o Codex não tem e não deve pedir
- Chaves *secret*/`service_role` do Supabase, chave da conta de serviço Google, tokens de redes sociais: ficam nos segredos.
- Entradas em contas (Apple ID, Google, Cloudflare, Supabase): faz o dono.
- Confiança do certificado no iPhone e definições de segurança: faz o dono.
