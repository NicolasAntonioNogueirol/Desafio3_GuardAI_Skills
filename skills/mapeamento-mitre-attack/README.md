# mapeamento-mitre-attack

Esta skill relaciona a descrição de um comportamento malicioso ou de um incidente às técnicas do MITRE ATT&CK, com sinais de detecção e mitigação. Ela trabalha só com texto, sem código.

## Como usar

Descreva o comportamento em palavras. Por exemplo: "Mapeie para ATT&CK: o programa registra teclas digitadas e envia o conteúdo por e-mail".

## O que ela entrega

Uma tabela com o comportamento, a tática, a técnica com o ID, a confiança, a detecção e a mitigação. Também lista as lacunas de evidência que impedem confirmar cada técnica.

## Como testar

Use a descrição do keylogger e do ransomware do relatório do Desafio 2, sem o código. Depois, confira cada ID no site oficial do MITRE ATT&CK.

## Limites

A skill não gera código nem passos de ataque. Os IDs precisam ser conferidos no site oficial antes de qualquer uso.

As instruções completas estão em [SKILL.md](SKILL.md).
