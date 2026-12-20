# checklist-entrega-repositorio

Esta skill confere uma entrega antes do envio. Ela verifica se os arquivos citados no README existem, se os caminhos das imagens batem com os arquivos reais e se há chaves ou dados sensíveis nos arquivos de texto.

## Como usar

Envie o README e a lista de arquivos, ou a pasta do projeto, e peça: "Confira minha entrega antes de enviar".

## O que ela entrega

Uma lista de itens marcados como OK, FALHA ou NÃO VERIFICADO. Para cada falha, a skill indica o arquivo, a referência exata e a correção. No fim, lembra o que você ainda precisa conferir à mão: a visibilidade pública do repositório, o upload das imagens e o link da entrega.

## Como testar

Crie um README que cite uma imagem que não existe. A skill deve marcar FALHA e mostrar o caminho exato. Corrija o caminho, rode a skill de novo e confirme que o item passa para OK.

## Limites

A skill não confirma que o repositório é público nem que as imagens carregam no GitHub. Também não analisa o conteúdo das imagens.

As instruções completas estão em [SKILL.md](SKILL.md).
