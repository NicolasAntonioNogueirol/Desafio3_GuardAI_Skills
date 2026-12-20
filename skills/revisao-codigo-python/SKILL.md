---
name: revisao-codigo-python
description: Revisa código Python em busca de SQL montado com texto, segredos no código, hash fraco, eval, subprocess com shell e desserialização insegura. Use ao revisar arquivos Python.
---

# Revisão de segurança de código Python

Use esta skill quando o usuário pedir a revisão de um arquivo ou projeto Python em busca de vulnerabilidades comuns.

## Escopo

Revise o código enviado e não o execute. Não escreva exemplos de ataque nem strings de injeção: mostre apenas a forma segura de cada correção. Diga com clareza o que não foi analisado, como dependências, configuração do servidor e arquivos que não foram enviados.

## Passo 1: varredura

Procure os dez padrões abaixo. Em cada item, a correção vem indicada logo depois da descrição do problema.

1. SQL montado com texto: f-strings, `+`, `%` ou `.format()` dentro de uma consulta passada a `execute`. Correção: usar placeholders, com os valores passados em uma tupla separada.
2. Segredos no código: senhas, chaves de API ou tokens escritos diretamente em strings. Correção: variáveis de ambiente ou um arquivo de configuração fora do repositório.
3. Hash inadequado para senhas: MD5 ou SHA-1 para senhas, ou SHA-256 puro, sem sal. Correção: bcrypt, scrypt ou Argon2. Quando encontrar SHA-256 sem sal, registre o caso como atenção e explique que o problema é o tipo de hash, e não uma injeção.
4. Aleatoriedade fraca para segurança: uso de `random` para tokens, senhas temporárias ou identificadores de sessão. Correção: usar o módulo `secrets`.
5. Execução dinâmica: `eval` ou `exec` com dados externos. Correção: não executar o dado; ler apenas um formato específico.
6. Comandos de sistema: `subprocess` com `shell=True` e dados interpolados, ou `os.system`. Correção: passar uma lista de argumentos, sem shell.
7. Desserialização insegura: `pickle.load` em dados não confiáveis, ou `yaml.load` sem `SafeLoader`. Correção: usar um formato seguro, como JSON, ou um loader seguro.
8. Caminhos vindos da entrada: `open` com um caminho informado pelo usuário, sem validação. Correção: normalizar o caminho e restringi-lo a um diretório base.
9. TLS desligado: `verify=False` em requisições. Correção: manter a verificação do certificado.
10. Senhas em logs: `print` ou `logging` registrando senha, token ou dado pessoal.

## Passo 2: achados

Para cada achado, registre o arquivo e a linha, a categoria da lista acima, a severidade (alta, média ou baixa), uma frase explicando o risco e a correção, com um trecho mínimo do código já corrigido. Se você não tiver certeza de que o achado é um problema real, marque-o como possível e explique o que confirmaria.

## Formato da resposta

Comece com a quantidade de achados por severidade. Depois, liste os achados, do mais grave para o menos grave. Por fim, diga quais pontos não foram analisados.

## Regras

Não reporte um achado sem indicar a linha. Não marque como problema uma consulta que já usa parâmetros. Quando a revisão for de código de estudo, explique o motivo de cada correção, e não apenas mostre o trecho corrigido.
