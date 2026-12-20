# revisao-codigo-python

Esta skill revisa arquivos Python em busca de vulnerabilidades comuns: SQL montado com texto, segredos no código, hash inadequado para senhas, `eval`, `subprocess` com shell e desserialização insegura.

## Como usar

Envie o arquivo `.py` e peça a revisão. Por exemplo: "Revise este app.py quanto a vulnerabilidades".

## O que ela entrega

Uma lista de achados, cada um com a linha, a categoria, a severidade, o risco e a correção. A skill também indica os pontos que não foram analisados.

## Como testar

Rode a skill no seu app.py original. Ela deve acusar SQL montado com texto. Depois, rode no app.py corrigido, com placeholders. Ela não deve acusar SQL, mas deve marcar o SHA-256 sem sal como atenção.

## Limites

A skill não executa o código. Também não cobre dependências nem a configuração do servidor.

As instruções completas estão em [SKILL.md](SKILL.md).
