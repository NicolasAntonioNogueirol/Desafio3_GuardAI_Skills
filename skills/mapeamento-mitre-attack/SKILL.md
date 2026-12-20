---
name: mapeamento-mitre-attack
description: Relaciona descrições de incidentes ou comportamentos suspeitos a técnicas do MITRE ATT&CK, com detecção e mitigação. Use para analisar relatórios de ameaça. Não gera código.
---

# Mapeamento para MITRE ATT&CK

Use esta skill para relacionar a descrição de um incidente, de um relatório de ameaça ou de um comportamento suspeito às técnicas do MITRE ATT&CK, com sinais de detecção e medidas de mitigação.

## Escopo

Trabalhe apenas com descrições em texto. Não escreva código de malware, de exploração ou de automação ofensiva. Se o usuário pedir como executar uma técnica, recuse esse detalhe e ofereça a visão defensiva, ou seja, como detectar e como mitigar. Não gere payloads, comandos de ataque nem passos de invasão.

## Passos

Primeiro, extraia do texto os comportamentos observáveis, descritos de um jeito que possa ser verificado. Por exemplo: o programa registra teclas digitadas; o programa criptografa arquivos de um diretório; o programa envia arquivos para um endereço de e-mail externo.

Depois, para cada comportamento, indique a tática, como Coleta, Impacto, Exfiltração, Persistência ou Movimentação lateral, e a técnica correspondente, com o seu ID no ATT&CK. Use o nome oficial em inglês, que é como o site apresenta, ao lado do termo em português. Atribua um nível de confiança: alta, média ou baixa. Use confiança baixa quando a descrição não for suficiente para escolher a técnica com segurança.

Para cada técnica, informe duas coisas. A primeira é o sinal de detecção, ou seja, a fonte de dados que mostraria o comportamento, como um EDR, a auditoria de processos, o log do firewall, a auditoria de arquivos ou o log de e-mail. A segunda é a mitigação, o controle que reduz a chance de o comportamento acontecer ou o seu impacto.

Por fim, liste o que falta para confirmar cada técnica. Por exemplo, vale perguntar se o processo que registra teclas é o mesmo que envia os dados por e-mail, porque só essa resposta confirma a cadeia completa.

Para os comportamentos de keylogger e de ransomware, os IDs de referência são T1056.001 (Input Capture: Keylogging) e T1486 (Data Encrypted for Impact). Confira os IDs e os nomes em attack.mitre.org antes de usá-los em qualquer documento.

## Formato da resposta

Comece com um resumo do cenário em duas frases. Depois, apresente uma tabela com o comportamento, a tática, a técnica com o ID, a confiança, a detecção e a mitigação. Em seguida, liste as lacunas de evidência e termine lembrando de conferir os IDs no site oficial.

## Regras

Não afirme que um grupo de ameaça está por trás de um incidente sem uma fonte que comprove isso. Não use o ATT&CK para justificar operação ofensiva.
