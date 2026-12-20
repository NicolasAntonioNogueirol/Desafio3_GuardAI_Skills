---
name: matriz-de-risco-grc
description: Monta matriz de riscos com probabilidade, impacto, severidade e controles de ISO 27001 ou NIST CSF 2.0. Use para avaliar riscos de um processo, sistema ou fluxo.
---

# Matriz de riscos

Use esta skill para avaliar riscos de um processo, sistema ou fluxo, com probabilidade, impacto, severidade e controles sugeridos.

## Passo 1: escopo

Confirme com o usuário, se não estiver claro:
- o processo, ativo ou sistema avaliado;
- o framework desejado: ISO/IEC 27001:2022 (Anexo A) ou NIST CSF 2.0;
- o contexto: tipo de dado tratado (pessoal, financeiro, de cliente) e se o setor é regulado.

Se o usuário não responder, assuma o caso mais provável e escreva a premissa no início da saída.

## Passo 2: escalas

Defina as escalas antes da tabela:
- Probabilidade de 1 (rara) a 5 (quase certa), com um critério de referência para cada nível. Exemplo: 'já ocorreu no setor nos últimos 12 meses'.
- Impacto de 1 (insignificante) a 5 (catastrófico), com critério em termos de dinheiro, dados pessoais, operação ou reputação.
- Severidade = probabilidade x impacto, de 1 a 25.
- Faixas sugeridas: 1 a 4 baixa; 5 a 9 média; 10 a 14 alta; 15 a 25 crítica. Diga que são uma convenção e que a política da organização prevalece.

## Passo 3: identificação

Para cada risco, registre: ativo, ameaça, vulnerabilidade, evento e consequência. Escreva o evento, não só a categoria. Risco é a combinação de probabilidade e impacto.

## Passo 4: controles

Para cada risco, sugira um controle e o mapeamento:
- ISO 27001:2022: indique o controle do Anexo A. Exemplos: 5.15 controle de acesso; 5.31 requisitos legais, incluindo LGPD; 8.5 autenticação segura; 8.13 backup de informações; 8.15 registro de logs; 8.24 uso de criptografia. Confirme o número no texto oficial antes de usar em documento formal.
- NIST CSF 2.0: indique a função (Governar, Identificar, Proteger, Detectar, Responder ou Recuperar) e, quando souber, a categoria. Exemplo: PR.AA para identidade, autenticação e controle de acesso.

## Formato da saída

1. Premissas e escalas.
2. Tabela: ID, risco (evento), probabilidade, impacto, severidade, faixa, controle sugerido, mapeamento e risco residual, se houver controle existente.
3. Os 5 riscos de maior severidade, com a ação recomendada.
4. Lacunas: o que precisa ser confirmado com a organização.

## Regras

- Pontuação é julgamento. Diga isso e justifique cada nota.
- Não invente fatos sobre a organização. Se faltar informação, marque como premissa.
- Não garanta conformidade com ISO, NIST ou LGPD. Conformidade depende de auditoria e, no caso da LGPD, de avaliação jurídica.
