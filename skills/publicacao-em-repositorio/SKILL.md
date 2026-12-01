---
name: Publicação em repositório
description: Publique um pacote de bots num repositório Git do GitHub ou do GitLab com README de instalação, commit e push só após o sim do usuário, sem força nem exclusões, e confira que o Bithub consegue importar o endereço publicado.
---

# Publicação em repositório

## Antes de publicar

- O pacote passou na lista de validação do empacotamento de bots.
- O usuário aprovou a higienização.
- Você sabe o destino: pasta local, ou URL e branch de um repositório GitHub ou GitLab.

## README

Escreva o `README.md` na raiz com:

1. o que o marketplace traz, em duas frases;
2. **Como importar:** em Personalizar › Bots, clicar em Adicionar e informar o endereço (`grupo/projeto` ou a URL). Repositório privado usa a conta GitLab conectada em Integrações ou o token do GitHub; sem isso, as credenciais do git da máquina;
3. **Como instalar:** a família pelo cartão dela, ou cada bot pela linha dele; o diálogo pede a pasta base e as variáveis;
4. a tabela de variáveis: id, para quê e padrão;
5. a tabela de bots: id, nome, modelo sugerido, habilidades, memórias, rotinas e arquivos;
6. **Requisitos:** CLIs, variáveis de ambiente, plugins, VPN e acessos que os bots usam e o pacote não entrega;
7. o que ficou de fora e por quê.

O README não entra nos bots. Não cite plataformas ou máquinas de origem.

## Git

1. Repositório novo: `git init -b <branch>` na pasta do pacote. Repositório existente: clone, ou use o clone que o usuário indicar, e confira que a branch está limpa e atualizada.
2. `git add` só dos arquivos do pacote. Confira `git status` contra a lista de arquivos esperada.
3. Mostre o resumo e peça o sim para o commit e o push. O sim para montar o pacote não vale para publicar.
4. Commit com mensagem curta no imperativo (`feat: família Arcadia`; numa atualização, `feat: atualiza <bot> para 1.1.0`).
5. `git push` para a branch combinada. Nunca use `--force` e nunca apague branches ou arquivos que não sejam do pacote.
6. Criar o repositório remoto (`gh repo create`, `glab repo create`) só com pedido explícito, privado por padrão.

Use as credenciais já configuradas (`gh`, `glab`, credential helper ou token em variável de ambiente). Nunca peça token no chat e nunca grave token em arquivo, URL remota ou mensagem.

## Falhas

- 401 ou 403: falta acesso ou a sessão expirou. No GitLab interno, 403 do openresty costuma ser VPN desligada. Pare e explique.
- Push recusado por histórico divergente: não force. Mostre a diferença e pergunte.
- Arquivo grande demais: tire-o do pacote ou proponha Git LFS, com aviso de que o Bithub limita o arquivo a 25 MB.

## Entrega

Endereço para importar, branch e hash do commit, bots e famílias publicados com a versão de cada um, e o que o usuário precisa avisar a quem for instalar.
