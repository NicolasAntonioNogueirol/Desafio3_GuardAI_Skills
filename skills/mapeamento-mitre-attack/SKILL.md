---
name: mapeamento-mitre-attack
description: Relaciona descrições de incidentes ou comportamentos suspeitos a técnicas do MITRE ATT&CK, com detecção e mitigação. Use para analisar relatórios de ameaça. Não gera código.
---

# Mapeamento para MITRE ATT&CK

Use esta skill para relacionar uma descrição de incidente, um relatório ou um comportamento suspeito às técnicas do MITRE ATT&CK, com sinais de detecção e mitigação.

## Escopo

- Trabalhe com descrições em texto. Não escreva código de malware, de exploração ou de automação ofensiva.
- Se o usuário pedir como executar uma técnica, recuse esse detalhe e ofereça a visão defensiva: como detectar e como mitigar.
- Não gere payloads, comandos de ataque nem passos de invasão.

## Passos

1. Extraia do texto os comportamentos observáveis, descritos de forma verificável. Exemplos: registra teclas digitadas; criptografa arquivos de um diretório; envia arquivos para um endereço de e-mail externo.
2. Para cada comportamento, indique a tática (por exemplo Coleta, Impacto, Exfiltração, Persistência ou Movimentação lateral) e a técnica, com o ID do ATT&CK.
3. Atribua confiança: alta, média ou baixa. Use baixa quando a descrição não basta para escolher a técnica.
4. Para cada técnica, dê:
   - sinal de detecção: a fonte de dados que mostraria o comportamento, como EDR, auditoria de processos, log de firewall, auditoria de arquivos ou log de e-mail;
   - mitigação: o controle que reduz a chance ou o impacto.
5. Liste o que falta para confirmar a técnica. Exemplo: o processo que registra teclas é o mesmo que envia os dados por e-mail?

Referências para conferir antes de usar: T1056.001 (Input Capture: Keylogging) e T1486 (Data Encrypted for Impact). Confirme os IDs e nomes em attack.mitre.org.

## Formato da saída

1. Resumo do cenário em duas frases.
2. Tabela: comportamento, tática, técnica (ID), confiança, detecção e mitigação.
3. Lacunas de evidência.
4. Lembrete para conferir os IDs no site oficial.

## Regras

- Não afirme que um grupo de ameaça está por trás de um incidente sem fonte.
- Não use o ATT&CK para justificar operação ofensiva.
