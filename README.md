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
3. GitHub Desktop → Commit → Push. Em 1 ou 2 minutos está no ar.
4. O menu da equipe se atualiza sozinho. Ele lê as pastas do repositório e usa:
   - o nome do cliente que aparece no título da proposta (depois do "×");
   - a data do primeiro envio da pasta.

   A lista é relida a cada 10 minutos. Para ver na hora, clique em **Atualizar lista**.

Status e "Ocultar" valem só no navegador de quem clicou. Para tirar uma proposta do ar, apague a pasta e faça o Push.
O bloco `initial-proposals-data` no `index.html` é só uma reserva para quando o GitHub não responder. Não precisa mexer nele.

## Não apagar nem mudar
- `CNAME`: contém `propostas.chamacine.com.br`, sem www. Sem ele, o domínio sai do ar.
- `assets/`: imagens usadas pela página principal.

Cada proposta já vem com `noindex`, ou seja, não aparece no Google. Só abre quem recebe o link.
