# Revisão das alterações — 26/10/2026

Este documento orienta uma revisão independente das alterações locais feitas após a auditoria do projeto. Não indica que as alterações estejam aprovadas para publicação.

## Estado a preservar

- Backup integral: `/Users/Paulo/Developer/CleanWolf-backup-20261026.tar.gz`.
- A branch de trabalho estava sincronizada com `origin/main` antes destas alterações.
- `AGENTS.md` já existia como ficheiro local não versionado e foi preservado.
- Não foram feitos commit, push nem alterações ao esquema de produção.
- A pasta `site/` não foi alterada.
- A cópia iOS foi sincronizada com `cd ios-app && npm run sync`; `CURRENT_PROJECT_VERSION` foi aumentado de 6 para 7.

## Alterações para rever

### Gestão e gravações — E4.5

- `gestao/index.html` substitui a leitura/alteração/gravação do documento anual por uma chamada RPC `docs_mutate_item`.
- `shared/supa.js` expõe `refreshPath` para atualizar localmente os documentos afetados.
- `supabase/migrations/20261026210000_docs_mutacao_atomica.sql` cria a função transacional. Verificar em particular a validação de caminhos, a autorização via `public.is_admin()`, o `SECURITY INVOKER`, o `search_path` vazio e o comportamento para eliminação/mudança de ano.
- `supabase/migrations/README.md` regista a migração como preparada localmente e ainda por aplicar.
- Dependência importante: uma versão da app que chame esta RPC não funciona corretamente em produção antes de a migração ser aplicada. A migração não foi executada.

### Cálculo, exportação e fotografias — R3/E3

- `gestao/index.html`: a exportação CSV prefixa células potencialmente interpretadas como fórmulas; fotografias removidas só são apagadas do Storage depois de a gravação do registo ter sucesso.
- O arredondamento comercial original foi mantido; qualquer alteração para cêntimos continua pendente de decisão do proprietário.

### Importação da folha — E4

- `supabase/functions/sheet-sync/index.ts`: grava cada registo por RPC, com IDs estáveis por linha para tornar repetições idempotentes; repõe a deduplicação original por correspondência de loja ou montante exato.
- Continua por rever a validação estrita de datas/montantes da folha.

### Sincronização social — E4

- `supabase/social.sql`: define `pg_net` no esquema `extensions`.
- A autenticação da ação `sync` não foi alterada; a adoção do segredo de cron continua pendente de decisão do proprietário.
- Continua por rever o avanço dos cursores quando pedidos de métricas individuais falham.

### Login, cache e calendário — E1/E2/E3/E5

- `shared/supa.js` e `cliente/index.html`: os erros de rede durante o envio/verificação do código deixam de produzir rejeições não tratadas e mostram uma mensagem em português.
- `gestao/sw.js` e `cliente/sw.js`: versões de cache aumentadas para `cw-gestao-v22` e `cw-cliente-v10`.
- `ios-app/ios/App/App/AppDelegate.swift`: contadores de eventos do calendário só avançam após gravação bem-sucedida; falhas passam a aparecer no aviso.
- A cópia embutida da gestão e de `shared/supa.js` foi atualizada por `npm run sync`. Os ficheiros auxiliares do Capacitor que foram removidos pela sincronização foram restaurados.

## Revisão recomendada

1. Rever a migração SQL, confirmar a segurança e testar em ambiente de desenvolvimento/preview antes de considerar produção.
2. Confirmar a integração da RPC com RLS, Realtime, gravações de vários dispositivos, eliminação e mudança de ano.
3. Decidir se pretende adotar um segredo para proteger a sincronização social.
4. Rever a regra de arredondamento comercial antes de qualquer alteração futura.
5. Verificar o CSV em Excel/Sheets e a eliminação de fotografias em falhas/cancelamentos.
6. Rever os pontos ainda pendentes acima; depois compilar e testar a app iOS e as funções Supabase.
7. Antes de qualquer publicação, seguir a lista de verificação de `docs/REGRAS-DE-QUALIDADE.md` e obter autorização do proprietário.

## Regras citadas

- E4.5: migrações e permissões de base de dados.
- E4: proteção de segredos e acesso às funções.
- E3: estados de erro e repetição segura.
- E1/E2: uso e apresentação nas interfaces.
- E5: compilação e requisitos da app iOS.


## Adenda após o parecer do Claude Code

Alterações feitas para responder às observações técnicas do parecer (E4.5/E3):

- A RPC `docs_mutate_item` passou para `security invoker` com `search_path = ''`; mantém a verificação de administrador e as permissões explícitas. A eliminação duplicada dentro da função foi removida.
- A migração acrescenta `docs_mutate_item_service`, executável apenas por `service_role`, para a importação da folha.
- `sheet-sync` grava cada item via RPC, usa IDs determinísticos por origem/linha para tornar repetições concorrentes idempotentes e restaura a condição original de deduplicação por loja ou valor exato.
- O erro de rede em `cliente/index.html` já não é apresentado como código inválido; o aviso iOS omite a contagem de falhas quando é zero.
- `social.sql` mantém `pg_net` no esquema `extensions`. Não adotei a proteção por segredo para a recolha social: fica pendente da decisão do proprietário.
- Também deixei o arredondamento comercial original (`Math.round`) sem alteração; a passagem a cêntimos continua pendente de decisão.

A migração continua apenas preparada localmente. Antes de publicar, rever a função restrita ao `service_role`, testar chamadas invoker sob RLS e validar importações simultâneas, repetição e movimentos entre anos. A sincronização iOS foi refeita após estas alterações.


## Seguimento do ponto 8 do parecer

A importação da folha passou a ser estritamente só de inserção: `docs_mutate_item_service` bloqueia a linha anual, verifica se o ID já existe e devolve `false` sem alterar o item existente; se não existir, acrescenta-o e devolve `true`. Os contadores de compras/movimentos só aumentam quando a RPC confirma a inserção. Os IDs novos incluem bloco, número da linha e um hash SHA-256 curto do conteúdo. Assim, linhas deslocadas ou alteradas deixam de substituir o lançamento anterior.

Rever este comportamento em concorrência na *preview branch*, em especial a devolução booleana da RPC e o caso de colisão de IDs. Nenhuma migração foi aplicada.
