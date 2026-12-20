# analise-forca-bruta-logs

Analisa trechos de log de login, como os do OpenSSH, e aponta força bruta, password spraying e acesso bem-sucedido logo após falhas.

## Como usar

Cole o trecho do log na conversa e peça a análise. Exemplo: "Analise este log de SSH e diga se houve força bruta".

## O que entrega

- Tabela por IP, com falhas, usuários distintos, janela de tempo e classificação.
- Recomendações de contenção, em ordem de prioridade.
- Limitações da análise: período, fonte e o que o log não mostra.

## Como testar

- Use um log de laboratório que você mesmo gerou, com falhas de um IP e, se quiser, um sucesso ao final.
- A skill deve apontar o IP com mais falhas e dizer se houve sucesso depois delas.
- Sem sucesso no log, a skill deve dizer que não houve, sem inventar.

## Limites

- Não acessa sistemas nem consulta IPs externos.
- Não conclui comprometimento sem login bem-sucedido.

As instruções completas estão em [SKILL.md](SKILL.md).
