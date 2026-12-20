---
name: checklist-entrega-repositorio
description: Confere antes da entrega se os arquivos citados no README existem, se os caminhos das imagens batem e se há chaves ou dados sensíveis. Use antes de enviar um projeto.
---

# Checklist de entrega de repositório

Use esta skill antes de enviar um projeto para avaliação, ou quando o usuário pedir para conferir um README e os arquivos de um repositório.

## Escopo

- Confira os arquivos enviados ou a pasta do projeto. Não altere nada sem pedido explícito.
- Não confirme que o repositório é público nem que existe no GitHub. Peça ao usuário para confirmar.

## Passos

1. Localize o README na raiz e confirme o nome exato, `README.md`. O GitHub diferencia maiúsculas de minúsculas.
2. Liste todas as referências locais:
   - imagens em Markdown: `![texto](caminho)`;
   - links internos: `[texto](caminho)`;
   - arquivos citados entre crases, como `script.py` ou `images/01.png`.
3. Para cada referência, verifique:
   - o arquivo existe no caminho relativo indicado, com o mesmo nome e as mesmas maiúsculas;
   - o caminho não é absoluto (começa com `C:\`, `/home/` ou `file://`);
   - a pasta citada foi incluída. O caso típico é a pasta `images/` não ter sido enviada.
4. Verifique nomes de arquivos. Espaços, acentos e parênteses podem quebrar links. Sugira nomes com letras, números, hífen e ponto.
5. Verifique o conteúdo dos arquivos de texto: procure chaves de API, tokens, senhas e dados pessoais. Imagens não podem ser verificadas por esta skill; peça ao usuário para conferi-las.
6. Compare com a exigência da entrega, se o usuário a colar. Se não colar, diga que não conferiu esse ponto.

## Formato da saída

- Lista de itens com status: OK, FALHA ou NÃO VERIFICADO.
- Para cada FALHA: arquivo onde aparece, referência exata, motivo e correção sugerida.
- Ao final, o que o usuário ainda precisa conferir: visibilidade pública, upload das imagens e link da entrega.

## Regras

- Confirmar que o caminho existe na pasta não garante que a imagem carrega no GitHub. Isso depende do upload, e deve ser dito assim.
- Se a pasta de imagens estiver ausente ou vazia, marque como falha.
