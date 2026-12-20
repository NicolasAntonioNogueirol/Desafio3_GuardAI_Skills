# auditoria-ubuntu

Faz auditoria somente leitura de um servidor Ubuntu que você administra: usuários, sudo, configuração do SSH, portas em escuta, permissões, firewall e atualizações pendentes.

## Como usar

Diga que o servidor é seu ou de laboratório e peça uma auditoria. A skill pergunta o contexto antes de sugerir qualquer comando.

## O que entrega

- Um checklist por área, com cada item em ok, atenção ou risco, e o motivo.
- Os comandos de leitura para você rodar e colar a saída.
- As três ações mais importantes, em ordem.

## Como testar

- Em uma VM de laboratório, deixe de propósito um ponto inseguro, por exemplo login por senha habilitado para root.
- Rode a auditoria. A skill deve classificar esse ponto como risco.

## Limites

- Usa só comandos de leitura. Não aplica correções.
- Não varre hosts que não são seus.
- Num servidor de produção com dados reais, não substitui um profissional de resposta a incidentes.

As instruções completas estão em [SKILL.md](SKILL.md).
