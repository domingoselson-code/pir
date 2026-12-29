# pir

Endereço fixo do SL-LIMS (PIR): uma página estática que redireciona para o endereço atual do sistema, um túnel `trycloudflare.com` que muda com frequência. O código do SL-LIMS não fica neste repositório.

## Arquivos

- `index.html`: a página inteira (HTML, CSS e JS embutidos). Busca o link, valida e redireciona.
- `link.txt`: o endereço atual do túnel, em uma única linha. Muda quase todo dia, em commits "link do teste".

## Executar

Não há compilação nem dependências.

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000. Mesmo localmente, a página lê o `link.txt` da branch `main` no GitHub (URL fixa no `fetch`), não a cópia local. Editar o `link.txt` local não muda nada até o push.

## Testar

Não há testes automatizados. Ao mexer no `index.html`, confira no navegador, simulando a resposta do `fetch`:

- link válido: redireciona;
- conteúdo vazio ou inválido: "O sistema está fora do ar agora...";
- falha de rede: "Não consegui abrir...".

## Convenções

- `link.txt` deve ter só `https://` + host, sem barra final, caminho ou porta. Qualquer outra coisa é recusada pela regex do `index.html` e a página mostra "fora do ar".
- Um push na `main` que altere o `link.txt` afeta os usuários na hora. Não altere esse arquivo junto com outras mudanças.
- Antes do push, rode `git pull --rebase`: a `main` recebe commits de link com frequência.
- O repositório é público: não inclua senhas, tokens nem dados do sistema.
- Mantenha tudo em um único `index.html`, sem frameworks nem etapa de build. Textos da interface em português do Brasil.
