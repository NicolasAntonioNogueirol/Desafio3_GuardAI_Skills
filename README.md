# Desafio 3: GuardAI, agente para análise de vulnerabilidades

Relatório do desafio "GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades" (Santander Cyber-segurança / DIO).

> **Aviso:** o código vulnerável deste desafio foi escrito por mim, só para estudo, em um projeto local. Nada foi exposto na internet. O cenário do servidor Ubuntu foi uma conversa com o agente: não houve acesso a nenhum sistema real e nenhum comando foi executado.

## 1. Objetivo

Usar um agente de IA para encontrar uma vulnerabilidade em um código, corrigi-la, validar a correção e ampliar o agente com uma skill própria de análise de vulnerabilidades.

## 2. Ambiente

- Windows, com VS Code e terminal PowerShell.
- Hermes Agent v1.0.7, o harness usado neste desafio. Antes, eu já tinha rodado o DIO Agent no Google Antigravity.
- Projeto base: DIO Agent (`digitalinnovationone/dio-agent`), clonado com `git clone`. Trabalhei numa cópia chamada `dio-agent-safe`.
- Modelo: `solar-pro4:free`, a versão gratuita.

## 3. Passo a passo

### 3.1 Instalação do Hermes

Usei o comando de instalação do site oficial do Hermes, no terminal do VS Code. Na primeira tentativa, a instalação das dependências de Python falhou com o erro 4551: uma política de controle de aplicativo bloqueou o arquivo. Resolvi instalando o Hermes pela Microsoft Store, reabri o VS Code e rodei `hermes` no terminal.

Na primeira execução, o Hermes avisou que nenhum modelo estava configurado. Depois usei o `solar-pro4:free`.

### 3.2 Projeto base

Relembrei a estrutura do DIO Agent: a pasta `agent` (com `knowledge` e `persona.md`), a pasta `skills`, o `AGENTS.md` e o `CLAUDE.md`. As skills são independentes: é possível criar novas capacidades para o agente sem alterar o código do projeto. Em empresas, isso é usado para dar ao agente funções específicas. Neste caso, a função é segurança.

### 3.3 Código inseguro de propósito

Criei o `app.py` dentro de `agent/`, com a função `fazer_login(usuario, senha)`. Ela monta a consulta SQL com f-string, colocando os valores digitados direto no texto da query:

```python
query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
```

### 3.4 Primeira análise

Pedi ao Hermes, com um prompt para atuar como especialista em AppSec, que analisasse o estado atual do projeto. A resposta não ficou boa, porque o Hermes não estava exatamente na pasta onde o arquivo estava. Abri um novo terminal dentro da pasta do projeto, abri o Hermes ali e pedi a análise do `app.py`.

O agente identificou **SQL Injection (CWE-89)** na função `fazer_login()`, na linha 7. Explicou que os valores digitados eram concatenados diretamente na query, sem parametrização nem sanitização. Em seguida, entregou o código corrigido.

### 3.5 Correção e validação

A correção usa placeholders `?` na query, calcula o hash da senha antes da comparação e passa os valores separados para o `execute`:

```python
senha_hash = hashlib.sha256(senha.encode()).hexdigest()
query = "SELECT * FROM usuarios WHERE username = ? AND password_hash = ?"
cursor.execute(query, (usuario, senha_hash))
```

Para validar, pedi uma nova varredura após a atualização do arquivo. O Hermes confirmou **SQL Injection: Mitigada**, com parametrização e senhas não expostas em caso de vazamento. Ele explicou que o driver trata a entrada como dado: uma aspa dentro do valor é escapada e o comentário `--` não altera a estrutura da query, então o bypass clássico deixa de funcionar.

### 3.6 Skill `vulnerability-analysis`

Criei a extensão "DIO Security Mentor" como skill `vulnerability-analysis`, na pasta `skills/`, com dois arquivos:

- `SKILL.md`: define quando a skill é usada, descrevendo análise de vulnerabilidades, riscos, falhas e boas práticas de proteção.
- `README.md`: descreve o objetivo da skill e o fluxo de trabalho: entender o cenário, coletar informações, explicar o risco, apresentar melhorias e ensinar prevenção.

O vídeo mostrou um `SKILL.md` de referência, mas o arquivo original não foi disponibilizado. Por isso escrevi o meu.

### 3.7 Base de conhecimento

Criei `agent/knowledge/security-basics.md` com três partes:

- Princípios: confidencialidade, integridade e disponibilidade.
- Ameaça e risco: risco é a combinação entre probabilidade e impacto.
- Boas práticas: manter sistemas atualizados, usar autenticação forte, aplicar menor privilégio, monitorar eventos, realizar backups e corrigir vulnerabilidades conhecidas.

### 3.8 Especialização na persona e registro no AGENTS.md

No `persona.md`, adicionei a seção "Especialização em Segurança". Além de mentor educacional, o agente tem conhecimento básico de segurança da informação. Quando a pergunta é sobre segurança, ele assume postura de mentor, explica conceitos, faz perguntas antes de responder e orienta boas práticas defensivas.

No `AGENTS.md`, registrei a skill na seção "Security Skills", indicando que ela deve ser usada quando o usuário perguntar sobre vulnerabilidades, riscos, falhas de segurança, boas práticas e análise defensiva.

### 3.9 Teste com o mentor

Iniciei com uma pergunta aberta: queria analisar uma vulnerabilidade em um servidor Ubuntu exposto na internet e não sabia por onde começar. Em vez de sugerir comandos, o agente agiu como mentor e fez perguntas antes de responder:

![Perguntas do mentor sobre o servidor](images/27-mentor-faz-perguntas.png)

*O mentor pergunta quem é o dono do servidor, qual é o objetivo, se há acesso SSH, se existe alguma evidência de problema e qual é o meu nível de conhecimento.*

Respondi que se tratava de um servidor de laboratório, com acesso administrativo por SSH, sem alertas e sem comportamento estranho. Pedi uma avaliação inicial guiada e pedi que nenhuma ação fosse executada, para entender o raciocínio antes:

![Resposta enviada ao mentor](images/28-resposta-sobre-o-servidor.png)

*Minha resposta: servidor de laboratório, acesso SSH administrativo, sem alertas, pedido de avaliação inicial e de que nenhuma ação fosse executada.*

Com essas informações, o agente organizou o que já sabíamos sobre o cenário: sistema Linux, exposição na internet, site de testes, acesso SSH administrativo e ambiente de laboratório sem dados reais.

![O que já sabemos sobre o cenário](images/29-o-que-ja-sabemos.png)

*Resumo do que já sabíamos, com o significado de cada ponto para o cenário.*

Por fim, ele listou o que ainda precisava ser descoberto para avaliar o risco: quais portas e serviços estão expostos, como o acesso SSH está configurado (senha, chave ou login root), se o sistema está atualizado e o que o site expõe.

![O que ainda precisamos descobrir](images/30-o-que-ainda-precisamos-descobrir.png)

*O que ainda precisava ser descoberto, antes de qualquer verificação.*

## 4. O que aprendi

- SQL Injection acontece quando o dado digitado passa a fazer parte do comando. Com placeholders, comando e dado ficam separados, e o driver trata a entrada como valor literal.
- A explicação do agente foi tão importante quanto o código corrigido, porque mostrou por que a tentativa clássica de bypass deixou de funcionar.
- No teste com o servidor, o mentor foi mais útil fazendo perguntas do que dando comandos. Foi exatamente o comportamento que configurei na persona.
- Usei IA ao longo do curso para tirar dúvidas quando o conteúdo estava desatualizado e para adaptar os passos, de modo que tudo funcionasse do mesmo jeito.

## 5. Limitações

- O hash SHA-256 sem sal impede que a senha apareça em texto puro, mas não é o recomendado para armazenar senhas. O usual hoje são funções lentas e com sal, como bcrypt, scrypt ou Argon2. Próximo passo sugerido: trocar o SHA-256 por uma dessas funções.
- A validação da correção foi feita pelo próprio agente, pedindo uma nova varredura. As anotações não mencionam nenhum teste automatizado.

## 6. Skills propostas

As sete skills estão na pasta [`skills/`](skills/). Cada uma tem `SKILL.md`, com as instruções completas, e `README.md`, com como usar e como testar. Ainda não as testei no agente.

1. `analise-forca-bruta-logs`: identifica padrões de força bruta, password spraying e sucesso após falhas em logs de login.
2. `checklist-entrega-repositorio`: confere se os arquivos citados no README existem e se os caminhos das imagens batem.
3. `auditoria-ubuntu`: faz auditoria somente leitura de um servidor Ubuntu que o usuário administra.
4. `matriz-de-risco-grc`: monta uma matriz de riscos com probabilidade, impacto, severidade e controles de ISO 27001 ou NIST CSF 2.0.
5. `mapeamento-mitre-attack`: relaciona comportamentos maliciosos a técnicas do MITRE ATT&CK, sem gerar código.
6. `requisitos-seguranca-software`: escreve a seção de segurança de uma especificação de requisitos, com critérios de aceite.
7. `revisao-codigo-python`: revisa código Python em busca de vulnerabilidades comuns e sugere a correção.

## 7. O que não está neste repositório

- O código do DIO Agent. O projeto original está em `digitalinnovationone/dio-agent`.
- Nenhuma chave de API, senha ou token aparece nas capturas incluídas.
