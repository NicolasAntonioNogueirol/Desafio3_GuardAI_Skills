# analise-forca-bruta-logs

Esta skill analisa trechos de log de login, como os do OpenSSH, e aponta força bruta, password spraying e acessos bem-sucedidos logo depois de falhas.

## Como usar

Cole o trecho do log na conversa e peça a análise. Por exemplo: "Analise este log de SSH e diga se houve força bruta".

## O que ela entrega

Uma tabela por IP, com o número de falhas, os usuários distintos, a janela de tempo e a classificação. Em seguida, vêm as recomendações de contenção em ordem de prioridade e as limitações da análise, como o período coberto e o que o log não mostra.

## Como testar

Use um log de laboratório que você mesmo gerou, com falhas vindas de um IP e, se quiser, um login bem-sucedido no final. A skill deve apontar o IP com mais falhas e dizer se houve sucesso depois delas. Se o log não tiver nenhum sucesso, a skill deve dizer que não houve, sem inventar um.

## Limites

A skill não acessa sistemas nem consulta IPs externos. Também não conclui que houve comprometimento sem um login bem-sucedido no log.

As instruções completas estão em [SKILL.md](SKILL.md).
