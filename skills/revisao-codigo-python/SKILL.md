---
name: revisao-codigo-python
description: Revisa código Python em busca de SQL montado com texto, segredos no código, hash fraco, eval, subprocess com shell e desserialização insegura. Use ao revisar arquivos Python.
---

# Revisão de segurança de código Python

Use esta skill quando o usuário pedir para revisar um arquivo ou projeto Python quanto a vulnerabilidades comuns.

## Escopo

- Revise o código enviado. Não execute o código.
- Não escreva exemplos de ataque nem strings de injeção. Mostre apenas a forma segura.
- Diga o que não foi analisado: dependências, configuração do servidor e arquivos que não foram enviados.

## Passo 1: varredura

Procure estes padrões:

1. SQL montado com texto: f-strings, `+`, `%` ou `.format()` dentro de uma consulta passada a `execute`. Correção: placeholders com tupla de parâmetros.
2. Segredos no código: senhas, chaves de API ou tokens escritos em strings. Correção: variáveis de ambiente ou arquivo de configuração fora do repositório.
3. Hash inadequado para senhas: MD5 ou SHA-1 para senhas, ou SHA-256 puro sem sal. Correção: bcrypt, scrypt ou Argon2. Quando houver SHA-256 sem sal, registre como atenção e explique que o problema é o tipo de hash, não a injeção.
4. Aleatoriedade para segurança: uso de `random` para tokens, senhas temporárias ou identificadores de sessão. Correção: módulo `secrets`.
5. Execução dinâmica: `eval` ou `exec` com dados externos. Correção: não executar; usar leitura de formato específico.
6. Comandos de sistema: `subprocess` com `shell=True` e dados interpolados, ou `os.system`. Correção: lista de argumentos, sem shell.
7. Desserialização insegura: `pickle.load` em dados não confiáveis, ou `yaml.load` sem `SafeLoader`. Correção: formato seguro, como JSON, ou loader seguro.
8. Caminhos vindos da entrada: `open` com caminho do usuário sem validação. Correção: normalizar o caminho e restringi-lo a um diretório base.
9. TLS desligado: `verify=False` em requisições. Correção: manter a verificação.
10. Senhas em logs: `print` ou `logging` com senha, token ou dado pessoal.

## Passo 2: achados

Para cada achado, registre:
- arquivo e linha;
- categoria, da lista acima;
- severidade: alta, média ou baixa;
- uma frase explicando o risco;
- a correção, com um trecho mínimo do código corrigido.

Se não tiver certeza de que é um problema real, marque como 'possível' e explique o que confirmaria.

## Formato da saída

1. Resumo: quantos achados por severidade.
2. Lista de achados, da maior para a menor severidade.
3. Pontos que não foram analisados.

## Regras

- Não reporte um achado sem a linha.
- Não marque como problema uma consulta que já usa parâmetros.
- Ao revisar código de estudo, explique o motivo de cada correção, não só o trecho corrigido.
