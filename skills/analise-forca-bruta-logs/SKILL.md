---
name: analise-forca-bruta-logs
description: Analisa logs de login colados pelo usuário para achar força bruta, password spraying e sucesso após falhas, com recomendações de contenção. Use para investigar tentativas de login.
---

# Análise de força bruta em logs

Use esta skill quando o usuário colar trechos de log de autenticação e quiser saber se houve força bruta, password spraying ou acesso bem-sucedido depois de falhas.

## Escopo

- Analise apenas os logs enviados. Não acesse sistemas, não consulte IPs externos e não execute comandos.
- Não afirme comprometimento sem evidência de login bem-sucedido.
- Registre sempre o período e a fonte dos logs. Janela curta ou logs rotacionados são limitações e devem aparecer na resposta.

## Passos

1. Identifique o serviço e o formato. No OpenSSH, procure as linhas `Failed password`, `Invalid user`, `Accepted password` e `Accepted publickey`. Para outros serviços, peça um exemplo de falha e um de sucesso antes de concluir.
2. Extraia de cada linha: data e hora, IP de origem, usuário e tipo de evento.
3. Agrupe por IP de origem e conte as falhas em janelas de tempo. Use 10 minutos como padrão e diga qual janela usou.
4. Sinais a procurar:
   - muitas falhas do mesmo IP em pouco tempo: indício de força bruta;
   - muitos usuários diferentes a partir do mesmo IP em pouco tempo: indício de password spraying;
   - login bem-sucedido do mesmo IP depois de uma sequência de falhas: prioridade máxima;
   - login bem-sucedido de um IP que não aparece em nenhuma falha: verificar.
5. Classifique cada IP:
   - sem sucesso: atenção (tentativas em curso ou já encerradas);
   - sucesso após falhas: crítico, investigar a conta imediatamente;
   - volume baixo e espaçado: informativo.
6. Recomende, nesta ordem:
   - conter: bloquear o IP com regra de firewall ou fail2ban e limitar tentativas;
   - verificar a conta de sucesso: últimos logins, sessões ativas, processos novos e arquivos alterados a partir do horário do sucesso;
   - reduzir a superfície: usar chave SSH em vez de senha, ativar MFA e desabilitar login root direto;
   - trocar as credenciais da conta afetada se houver sinal de sucesso.

## Formato da saída

1. Resumo em uma frase: quantos IPs, quantas falhas e se houve sucesso.
2. Tabela: IP, falhas, usuários distintos, janela, sucesso após falhas (sim ou não) e classificação.
3. Principais sinais, em frases curtas.
4. Recomendações em ordem de prioridade.
5. Limitações: período, fonte e o que os logs não mostram.

## Regras

- Nunca invente linhas de log ou IPs.
- Se o trecho for insuficiente, peça o que falta antes de concluir.
- Não compare IPs com listas externas de reputação, a não ser que o usuário peça.
