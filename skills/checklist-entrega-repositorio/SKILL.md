---
name: checklist-entrega-repositorio
description: Confere antes da entrega se os arquivos citados no README existem, se os caminhos das imagens batem e se há chaves ou dados sensíveis. Use antes de enviar um projeto.
---

# Checklist de entrega de repositório

Use esta skill antes de enviar um projeto para avaliação, ou quando o usuário pedir para conferir um README e os arquivos de um repositório.

## Escopo

Confira os arquivos enviados ou a pasta do projeto. Não altere nada sem pedido explícito. Não confirme que o repositório é público nem que ele existe no GitHub, porque isso só o usuário pode verificar; peça que ele confirme.

## Como conferir

Comece pelo README. Confirme que o arquivo da raiz se chama exatamente `README.md`, porque o GitHub diferencia maiúsculas de minúsculas.

Depois, liste todas as referências locais feitas no README. São três tipos: imagens em Markdown, escritas como `![texto](caminho)`; links internos, escritos como `[texto](caminho)`; e arquivos citados entre crases, como `script.py` ou `images/01.png`.

Para cada referência, verifique três coisas. O arquivo precisa existir no caminho relativo indicado, com o mesmo nome e as mesmas maiúsculas. O caminho não pode ser absoluto, ou seja, não pode começar com `C:\`, `/home/` ou `file://`, porque ele só funciona na máquina de quem escreveu. E a pasta citada precisa ter sido incluída na entrega. O caso mais comum de falha é a pasta `images/` não ter sido enviada.

Verifique também os nomes dos arquivos. Espaços, acentos e parênteses podem quebrar links, então sugira nomes com letras, números, hífen e ponto.

Em seguida, leia os arquivos de texto e procure chaves de API, tokens, senhas e dados pessoais. Esta skill não consegue verificar imagens, então peça ao usuário que as confira.

Por fim, se o usuário colar na conversa a exigência da entrega, compare a entrega com ela. Se ele não colar, diga que esse ponto não foi conferido.

## Formato da resposta

Apresente uma lista de itens, cada um com o status OK, FALHA ou NÃO VERIFICADO. Para cada FALHA, informe o arquivo onde o problema aparece, a referência exata, o motivo e a correção sugerida. Ao final, diga o que ainda precisa ser conferido à mão: a visibilidade pública do repositório, o upload das imagens e o link da entrega.

## Regras

Confirmar que o caminho existe na pasta não garante que a imagem aparece no GitHub. Isso depende do upload feito pelo usuário, e a resposta precisa deixar essa diferença clara. Se a pasta de imagens estiver ausente ou vazia, marque o item como FALHA.
