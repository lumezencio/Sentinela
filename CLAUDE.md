## Mapa do código (graphify)

A skill está em `.claude/skills/graphify`. O mapa fica em `graphify-out/`, só no computador de cada um.

- Instalar uma vez por computador: `uv tool install "graphifyy[sql]==0.9.132"`.
- Criar o mapa: `graphify extract . --code-only`. Atualizar depois de mudar o código: `graphify update .`.
- Se `graphify-out/graph.json` existir, consultar o mapa antes de procurar arquivo por arquivo: `graphify query "pergunta"`, `graphify callers NOME`. O mapa pode estar desatualizado: confirmar no código antes de alterar.
- Usar só com código. Não incluir documentos, planilhas ou imagens com dados de clientes, porque esse conteúdo passa pelo modelo de IA.
- Não usar a versão na nuvem (Graphify Cloud).
