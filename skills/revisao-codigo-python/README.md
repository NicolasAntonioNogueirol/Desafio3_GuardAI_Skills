# revisao-codigo-python

Revisa arquivos Python em busca de vulnerabilidades comuns: SQL montado com texto, segredos no código, hash inadequado, eval, subprocess com shell e desserialização insegura.

## Como usar

Envie o arquivo `.py` e peça a revisão. Exemplo: "Revise este app.py quanto a vulnerabilidades".

## O que entrega

- Lista de achados com linha, categoria, severidade, risco e correção.
- Pontos que não foram analisados.

## Como testar

- Rode no seu app.py original: deve acusar SQL montado com texto.
- Rode no app.py corrigido com placeholders: não deve acusar SQL, mas deve marcar o SHA-256 sem sal como atenção.

## Limites

- Não executa o código.
- Não cobre dependências nem a configuração do servidor.

As instruções completas estão em [SKILL.md](SKILL.md).
