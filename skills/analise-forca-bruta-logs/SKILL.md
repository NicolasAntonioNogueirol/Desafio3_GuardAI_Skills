---
name: analise-forca-bruta-logs
description: Analisa logs de login colados pelo usuário para achar força bruta, password spraying e sucesso após falhas, com recomendações de contenção. Use para investigar tentativas de login.
---

# Análise de força bruta em logs

Use esta skill quando o usuário colar trechos de log de autenticação e quiser saber se houve força bruta, password spraying ou um acesso bem-sucedido depois de uma sequência de falhas.

## Escopo

Analise somente os logs que o usuário enviou. Não acesse sistemas, não consulte IPs em bases externas e não execute comandos. Não afirme que houve comprometimento sem evidência, e a evidência que sustenta essa conclusão é um login bem-sucedido. Registre sempre o período e a origem dos logs na resposta. Se a janela de tempo for curta ou se os logs estiverem rotacionados, diga isso como limitação, porque ela restringe o que pode ser concluído.

## Como analisar

Comece identificando o serviço e o formato do log. No OpenSSH, as linhas relevantes contêm "Failed password", "Invalid user", "Accepted password" e "Accepted publickey". Para outros serviços, peça ao usuário um exemplo de falha e um de sucesso antes de tirar qualquer conclusão, porque cada sistema registra os eventos de um jeito próprio.

Em seguida, extraia de cada linha a data e a hora, o IP de origem, o usuário tentado e o tipo de evento. Agrupe as falhas por IP de origem e conte quantas houve em cada janela de tempo. Use janelas de 10 minutos como padrão e informe na resposta qual janela foi usada.

Procure quatro sinais. Muitas falhas do mesmo IP em pouco tempo indicam força bruta. Muitas contas diferentes tentadas a partir do mesmo IP em pouco tempo indicam password spraying, que testa poucas senhas comuns em muitas contas. Esse padrão pode passar despercebido se você contar apenas as falhas por IP, porque cada conta recebe poucas tentativas. Um login bem-sucedido do mesmo IP logo depois de uma sequência de falhas é a prioridade máxima. Um login bem-sucedido de um IP que não aparece em nenhuma falha também merece verificação.

Classifique cada IP assim. Se houve apenas falhas, a classificação é atenção, porque as tentativas podem estar em curso ou já ter terminado. Se houve sucesso depois de falhas, a classificação é crítico, e a conta deve ser investigada imediatamente. Se o volume foi baixo e espaçado, a classificação é informativo.

## Recomendações

Apresente as recomendações nesta ordem de prioridade. Primeiro, conter: bloquear o IP com uma regra de firewall ou com fail2ban, e limitar o número de tentativas. Depois, verificar a conta que teve sucesso, olhando os últimos logins, as sessões ativas, os processos novos e os arquivos alterados a partir do horário do sucesso. Em seguida, reduzir a superfície de ataque: usar chave SSH no lugar de senha, ativar MFA e desabilitar o login direto como root. Por último, trocar as credenciais da conta afetada sempre que houver qualquer sinal de sucesso.

## Formato da resposta

Comece com uma frase que diga quantos IPs apareceram, quantas falhas houve e se algum login teve sucesso. Depois, apresente uma tabela com o IP, o número de falhas, os usuários distintos, a janela usada, se houve sucesso após as falhas e a classificação. Em seguida, explique os principais sinais em frases curtas, liste as recomendações em ordem de prioridade e feche com as limitações da análise.

## Regras

Nunca invente linhas de log nem IPs. Se o trecho colado não bastar para uma conclusão, diga o que falta e peça antes de concluir. Não compare os IPs com listas externas de reputação, a menos que o usuário peça.
