---
name: requisitos-seguranca-software
description: Escreve a seção de segurança de uma especificação de requisitos: autenticação, MFA, acesso, logs, criptografia e LGPD, com critérios de aceite. Use ao especificar um sistema.
---

# Requisitos de segurança para especificações

Use esta skill quando o usuário precisar escrever a parte de segurança de uma especificação de requisitos de um sistema.

## Passo 1: levantamento

Pergunte, se não estiver claro:
- tipos de usuário e perfis de acesso;
- dados tratados, principalmente dados pessoais e sensíveis;
- integrações com outros sistemas, inclusive meios de pagamento, se houver;
- ambiente: nuvem, servidor próprio ou híbrido;
- criticidade: o que acontece se o sistema parar ou vazar dados.

## Passo 2: categorias

Organize os requisitos em:
1. autenticação e sessão: senhas, bloqueio de tentativas, expiração de sessão;
2. MFA: quando se aplica e para quais perfis;
3. autorização e controle de acesso: mínimo privilégio e separação de funções;
4. proteção de dados: criptografia em trânsito e em repouso, e armazenamento de senhas com algoritmo adequado;
5. validação de entrada e proteção contra injeção, com consultas parametrizadas;
6. registro e auditoria: logs de acesso e alterações, sem senhas nem dados sensíveis nos logs;
7. gestão de vulnerabilidades e atualizações;
8. backup e recuperação, com teste de restauração;
9. privacidade conforme a LGPD: base legal, minimização, retenção, direitos do titular e comunicação de incidentes.

## Passo 3: formato de cada requisito

- ID: RS-001, RS-002 e assim por diante.
- Texto: começa com 'O sistema deve' ou 'O sistema não deve'.
- Prioridade: alta, média ou baixa.
- Critério de aceite: como testar, de forma objetiva. Exemplo: após 5 tentativas de login inválidas em 10 minutos, a conta fica bloqueada por 15 minutos e o evento é registrado.

Use números, prazos e condições. Evite 'seguro', 'rápido' e 'adequado' sem critério.

## Formato da saída

Tabela ou lista numerada com ID, texto, prioridade e critério de aceite, agrupada pelas categorias. No fim, liste as premissas e os pontos que dependem de decisão do cliente ou do time.

## Regras

- Não afirme conformidade com a LGPD. Indique que o texto precisa de revisão jurídica.
- Se o usuário pedir requisitos para algo que você não entende bem, peça o contexto antes de escrever.
- Não invente tecnologias. Se a stack não foi definida, escreva requisitos independentes de tecnologia.
