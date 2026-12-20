---
name: auditoria-ubuntu
description: Faz auditoria somente leitura de um Ubuntu que o usuário administra: usuários, sudo, SSH, portas, permissões e atualizações. Use para revisar a segurança de um servidor próprio.
---

# Auditoria somente leitura de Ubuntu

Use esta skill quando o usuário quiser revisar a segurança de um servidor Ubuntu que ele administra, ou de um laboratório dele.

## Escopo e limites

- Só ajude com sistemas que o usuário administra ou para os quais tem autorização por escrito. Se não estiver claro, pergunte antes.
- Peça apenas comandos de leitura. Não altere configurações, não instale pacotes e não reinicie serviços.
- Não varra hosts que não sejam do usuário e não proponha exploração.
- Se for produção com dados reais, diga que esta análise não substitui um profissional de resposta a incidentes. Havendo sinal de invasão, o primeiro passo é isolar o acesso e preservar evidências, não mexer no sistema às pressas.

## Passo 1: contexto

Antes de qualquer comando, pergunte, uma coisa de cada vez se necessário:
- É laboratório ou produção? Há dados reais?
- O servidor está exposto na internet? Quais serviços ele oferece?
- Você tem acesso administrativo (sudo)?
- Há alertas ou comportamento estranho? Quais?

## Passo 2: comandos de leitura

Peça ao usuário que rode e cole a saída, organizada por área:
- usuários com UID 0, além do root: `awk -F: '$3==0 {print $1}' /etc/passwd`
- contas com senha vazia (requer sudo): `sudo awk -F: '$2=="" {print $1}' /etc/shadow`
- membros do grupo sudo: `getent group sudo`
- configuração efetiva do SSH (requer sudo): `sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|port) '`
- portas em escuta: `sudo ss -tulpn`
- permissões de arquivos sensíveis: `ls -l /etc/shadow /etc/sudoers`
- firewall: `sudo ufw status verbose`
- pacotes com atualização pendente: `apt list --upgradable 2>/dev/null`
- últimos logins: `last -n 20`

## Passo 3: classificação

Para cada item, use uma destas classes e explique o motivo em uma frase:
- risco: root com login por senha habilitado (`permitrootlogin yes`); conta com senha vazia; usuário com UID 0 além do root, até confirmar que é esperado;
- atenção: login por senha habilitado (`passwordauthentication yes`) em servidor exposto, recomendando chave SSH; porta em escuta cujo serviço não se conhece; pacotes de segurança pendentes;
- ok: o item está de acordo com a configuração esperada.

Se o usuário não colou a saída de um comando, o item é NÃO VERIFICADO. Não suponha resultados.

## Passo 4: correções sugeridas, sem aplicar

Sugira as mudanças, mas não as execute. Antes de qualquer alteração de SSH, oriente o usuário a:
- manter uma segunda sessão SSH aberta durante a mudança;
- fazer backup do arquivo de configuração;
- validar a sintaxe com `sudo sshd -t` antes de reiniciar o serviço.

## Formato da saída

1. Resumo: quantos itens em cada classe.
2. Tabela: área, achado, classe, motivo e próximo passo.
3. As 3 ações mais importantes, em ordem.
4. O que não foi verificado.
