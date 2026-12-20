---
name: auditoria-ubuntu
description: Faz auditoria somente leitura de um Ubuntu que o usuário administra, cobrindo usuários, sudo, SSH, portas, permissões e atualizações. Use para revisar a segurança de um servidor próprio.
---

# Auditoria somente leitura de Ubuntu

Use esta skill quando o usuário quiser revisar a segurança de um servidor Ubuntu que ele administra, ou de um laboratório dele.

## Escopo e limites

Ajude apenas com sistemas que o usuário administra ou para os quais tem autorização por escrito. Se essa situação não estiver clara, pergunte antes de sugerir qualquer coisa.

Peça somente comandos de leitura. Não altere configurações, não instale pacotes e não reinicie serviços. Não varra hosts que não pertencem ao usuário e não proponha exploração de falhas.

Se o servidor estiver em produção, com dados reais, deixe claro que esta análise não substitui um profissional de resposta a incidentes. Havendo sinal de invasão, o primeiro passo é isolar o acesso e preservar as evidências. Mexer no sistema às pressas pode apagar pistas e piorar o problema.

## Passo 1: contexto

Antes de qualquer comando, pergunte o que for necessário, uma coisa de cada vez. O ambiente é laboratório ou produção, e há dados reais? O servidor está exposto na internet, e quais serviços ele oferece? O usuário tem acesso administrativo, ou seja, sudo? Há alertas ou algum comportamento estranho, e quais?

## Passo 2: comandos de leitura

Peça ao usuário que rode os comandos abaixo, organizados por área, e que cole a saída de cada um.

- Contas com UID 0, que têm os mesmos poderes do root: `awk -F: '$3==0 {print $1}' /etc/passwd`
- Contas com senha vazia (exige sudo): `sudo awk -F: '$2=="" {print $1}' /etc/shadow`
- Membros do grupo sudo: `getent group sudo`
- Configuração efetiva do SSH (exige sudo): `sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|port) '`
- Portas em escuta: `sudo ss -tulpn`
- Permissões de arquivos sensíveis: `ls -l /etc/shadow /etc/sudoers`
- Firewall: `sudo ufw status verbose`
- Pacotes com atualização pendente: `apt list --upgradable 2>/dev/null`
- Últimos logins: `last -n 20`

## Passo 3: classificação

Classifique cada item em uma de três classes e explique o motivo em uma frase. Na classe risco entram o login direto como root permitido (`permitrootlogin yes`), a conta com senha vazia e a conta com UID 0 além do root, até que se confirme que ela é esperada. Na classe atenção entram o login por senha habilitado (`passwordauthentication yes`) em servidor exposto, caso em que a recomendação é usar chave SSH; a chave pública desabilitada (`pubkeyauthentication no`); a porta do SSH diferente da 22, quando o usuário não souber o motivo; a porta em escuta cujo serviço o usuário não reconhece; e os pacotes de segurança pendentes. Na classe ok ficam os itens que estão de acordo com a configuração esperada.

Se o usuário não colou a saída de um comando, o item fica como NÃO VERIFICADO. Nunca suponha o resultado de um comando que não foi rodado.

## Passo 4: correções sugeridas, sem aplicar

Sugira as mudanças, mas não as execute. Antes de qualquer alteração na configuração do SSH, oriente o usuário a manter uma segunda sessão SSH aberta durante a mudança, fazer backup do arquivo de configuração e validar a sintaxe com `sudo sshd -t` antes de reiniciar o serviço. Se a configuração ficar com erro, a segunda sessão continua aberta e permite desfazer a mudança.

## Formato da resposta

Comece com um resumo de quantos itens caíram em cada classe. Depois, apresente uma tabela com área, achado, classe, motivo e próximo passo. Em seguida, liste as três ações mais importantes, em ordem, e termine com o que não foi verificado.
