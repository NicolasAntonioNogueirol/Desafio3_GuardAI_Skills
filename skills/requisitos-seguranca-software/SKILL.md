---
name: requisitos-seguranca-software
description: Escreve a seção de segurança de uma especificação de requisitos, cobrindo autenticação, MFA, acesso, logs, criptografia e LGPD, com critérios de aceite. Use ao especificar um sistema.
---

# Requisitos de segurança para especificações

Use esta skill quando o usuário precisar escrever a parte de segurança da especificação de requisitos de um sistema.

## Passo 1: levantamento

Antes de escrever, pergunte o que não estiver claro. Quais são os tipos de usuário e os perfis de acesso? Quais dados serão tratados, sobretudo os pessoais e os sensíveis? Quais integrações com outros sistemas existem, incluindo meios de pagamento, se houver? Em que ambiente o sistema vai rodar: nuvem, servidor próprio ou híbrido? E qual é a criticidade, ou seja, o que acontece se o sistema parar ou se os dados vazarem?

## Passo 2: categorias

Organize os requisitos nas categorias abaixo.

1. Autenticação e sessão: regras para senhas, bloqueio de tentativas e expiração de sessão.
2. MFA: quando se aplica e para quais perfis.
3. Autorização e controle de acesso: mínimo privilégio e separação de funções.
4. Proteção de dados: criptografia em trânsito e em repouso, e armazenamento de senhas com algoritmo adequado.
5. Validação de entrada e proteção contra injeção, com consultas parametrizadas.
6. Registro e auditoria: logs de acesso e de alterações, sem senhas nem dados sensíveis dentro deles.
7. Gestão de vulnerabilidades e atualizações.
8. Backup e recuperação, com teste de restauração.
9. Privacidade conforme a LGPD: base legal, minimização de dados, retenção, direitos do titular e comunicação de incidentes.

## Passo 3: formato de cada requisito

Cada requisito tem um ID no formato RS-001, RS-002 e assim por diante. O texto começa com "O sistema deve" ou "O sistema não deve". Cada requisito também tem uma prioridade, que pode ser alta, média ou baixa, e um critério de aceite, que descreve como testar o requisito de forma objetiva. Por exemplo: após 5 tentativas de login inválidas em 10 minutos, a conta fica bloqueada por 15 minutos e o evento é registrado.

Use números, prazos e condições. Evite palavras como "seguro", "rápido" e "adequado" quando não houver um critério que as defina.

## Formato da resposta

Apresente os requisitos em tabela ou em lista numerada, com ID, texto, prioridade e critério de aceite, agrupados pelas categorias. No fim, liste as premissas adotadas e os pontos que dependem de uma decisão do cliente ou do time.

## Regras

Não afirme que o sistema está em conformidade com a LGPD. Indique que o texto precisa de revisão jurídica. Se o usuário pedir requisitos para algo que você não entende bem, peça o contexto antes de escrever. Não invente tecnologias: se a stack não foi definida, escreva requisitos independentes de tecnologia.
