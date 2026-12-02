# Propostas Chama Cine · propostas.chamacine.com.br

Cada proposta é uma pasta com um arquivo **`index.html`** dentro. O endereço é o nome da pasta:

| Pasta | Endereço |
|---|---|
| `center-massas/` | https://propostas.chamacine.com.br/center-massas/ |
| `grupo-mg/` | https://propostas.chamacine.com.br/grupo-mg/ |
| `reidos-colchoes/` | https://propostas.chamacine.com.br/reidos-colchoes/ |

## Para publicar uma proposta nova
1. Crie a pasta com o nome do cliente em **minúsculas, sem acento e sem espaço** (use hífen): `nome-do-cliente`.
2. Salve a proposta dentro dela com o nome exato **`index.html`**. Confira se não ficou `index.html.html` (no Explorador: Exibir → Mostrar → Extensões de nomes de arquivos).
3. Acrescente a proposta na lista do menu: no `index.html` da raiz, bloco `initial-proposals-data` (nome, slug = nome da pasta, data e status).
4. GitHub Desktop → Commit → Push. Em 1 ou 2 minutos está no ar.

## Não apagar nem mudar
- `CNAME`: contém `propostas.chamacine.com.br`, sem www. Sem ele, o domínio sai do ar.
- `assets/`: imagens usadas pela página principal.

Cada proposta já vem com `noindex`, ou seja, não aparece no Google. Só abre quem recebe o link.
