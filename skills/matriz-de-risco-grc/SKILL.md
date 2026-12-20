---
name: matriz-de-risco-grc
description: Monta matriz de riscos com probabilidade, impacto, severidade e controles de ISO 27001 ou NIST CSF 2.0. Use para avaliar riscos de um processo, sistema ou fluxo.
---

# Matriz de riscos

Use esta skill para avaliar os riscos de um processo, sistema ou fluxo. A saída reúne probabilidade, impacto, severidade e controles sugeridos.

## Passo 1: escopo

Antes de montar a matriz, confirme com o usuário, se não estiver claro, qual processo, ativo ou sistema será avaliado, qual framework ele quer usar e qual é o contexto. Os frameworks possíveis são ISO/IEC 27001:2022, usando o Anexo A, e NIST CSF 2.0. Quanto ao contexto, descubra que tipo de dado é tratado (pessoal, financeiro, de cliente) e se o setor é regulado.

Se o usuário não responder, assuma o caso mais provável e escreva essa premissa no início da saída.

## Passo 2: escalas

Defina as escalas antes de montar a tabela. A probabilidade vai de 1 (rara) a 5 (quase certa), e cada nível precisa de um critério de referência, como "já ocorreu no setor nos últimos 12 meses". O impacto vai de 1 (insignificante) a 5 (catastrófico), com critérios em termos de dinheiro, dados pessoais, operação ou reputação. A severidade é a probabilidade multiplicada pelo impacto, e varia de 1 a 25.

Use estas faixas: de 1 a 4, baixa; de 5 a 9, média; de 10 a 14, alta; de 15 a 25, crítica. Diga na saída que as faixas são uma convenção e que a política da organização prevalece.

## Passo 3: identificação

Para cada risco, registre o ativo, a ameaça, a vulnerabilidade, o evento e a consequência. Descreva o evento de forma concreta, e não apenas pela categoria. "Vazamento da base de clientes por reuso de senha" informa muito mais do que "risco de acesso".

## Passo 4: controles

Para cada risco, sugira um controle e o mapeamento correspondente. No ISO/IEC 27001:2022, indique o controle do Anexo A. Alguns exemplos: 5.15, controle de acesso; 5.31, requisitos legais, incluindo a LGPD; 8.5, autenticação segura; 8.13, backup de informações; 8.15, registro de logs; e 8.24, uso de criptografia. Confirme o número no texto oficial antes de usá-lo em documento formal.

No NIST CSF 2.0, indique a função, que pode ser Governar, Identificar, Proteger, Detectar, Responder ou Recuperar, e, quando souber, a categoria. Por exemplo, PR.AA cobre identidade, autenticação e controle de acesso.

## Formato da resposta

Comece pelas premissas e pelas escalas. Depois, apresente a tabela com ID, risco (o evento), probabilidade, impacto, severidade, faixa, controle sugerido, mapeamento e, quando houver um controle existente, o risco residual. Em seguida, destaque os cinco riscos de maior severidade com a ação recomendada para cada um, e feche com as lacunas, ou seja, o que precisa ser confirmado com a organização.

## Regras

Deixe claro que a pontuação é um julgamento e justifique a nota de cada risco. Não invente fatos sobre a organização; quando faltar informação, trate-a como premissa. Não garanta conformidade com ISO, NIST ou LGPD. A conformidade depende de auditoria e, no caso da LGPD, de avaliação jurídica.
