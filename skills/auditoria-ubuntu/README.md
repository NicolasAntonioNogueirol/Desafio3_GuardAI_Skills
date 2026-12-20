# auditoria-ubuntu

Esta skill faz uma auditoria somente leitura de um servidor Ubuntu que você administra. Ela cobre usuários, sudo, configuração do SSH, portas em escuta, permissões de arquivos, firewall e atualizações pendentes.

## Como usar

Diga que o servidor é seu ou de laboratório e peça uma auditoria. A skill faz perguntas sobre o contexto antes de sugerir qualquer comando.

## O que ela entrega

Um checklist por área, com cada item classificado como ok, atenção ou risco, sempre com o motivo. A skill também entrega os comandos de leitura para você rodar e colar a saída, e as três ações mais importantes, em ordem.

## Como testar

Em uma VM de laboratório, deixe de propósito um ponto inseguro, por exemplo o login por senha habilitado para root. Rode a auditoria. A skill deve classificar esse ponto como risco.

## Limites

A skill usa apenas comandos de leitura e não aplica correções. Não varre hosts que não são seus. Em um servidor de produção com dados reais, ela não substitui um profissional de resposta a incidentes.

As instruções completas estão em [SKILL.md](SKILL.md).
