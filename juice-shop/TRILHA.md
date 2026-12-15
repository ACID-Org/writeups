# Trilha de estudo: primeiros desafios do Juice Shop

Uma ordem sugerida para os **primeiros 18 desafios** da v20.5.0. Todos têm uma ou duas estrelas e funcionam no Docker (não dependem de liberar o `safetyMode`). Eles estão agrupados em **6 episódios**. Cada episódio rende um vídeo para o canal e os writeups correspondentes neste repositório.

Esta trilha **não tem soluções**. Para cada desafio há o conceito que ele ensina e a **primeira dica oficial**, que é a mesma que o próprio Juice Shop mostra no Score Board (traduzida do arquivo `data/static/challenges.yml` do projeto).

## Como usar

1. Suba o laboratório como explicado no [README](README.md) e abra o Burp Suite.
2. Tente cada desafio **sozinho** primeiro. Se travar, leia a dica oficial abaixo. Só depois de muito tempo travado, consulte o [guia oficial](https://pwning.owasp-juice.shop/) e cite isso no writeup.
3. Ao resolver, anote na hora: o que você tentou, o que deu errado e a requisição que funcionou. Isso vira o writeup e o roteiro do vídeo.
4. Leia o link de **correção** de cada desafio: entender a defesa é o que diferencia um writeup bom.

## Episódio 1: reconhecimento

Antes de atacar, conhecer a aplicação.

| Desafio | Categoria | Nível | O que você aprende | Primeira dica oficial |
|---|---|---|---|---|
| Score Board | Miscellaneous | ⭐ | Encontrar rotas escondidas lendo o código do front-end | (sem dica: é o tutorial inicial) |
| Privacy Policy | Miscellaneous | ⭐ | Mapear as páginas da aplicação antes de testar | "Nem vamos pedir para você confirmar que leu. Só leia. Por favor." |
| Security Policy | Miscellaneous | ⭐⭐ | Política de segurança e divulgação responsável de falhas | "Este desafio pede que você aja como um hacker ético." |
| Error Handling | Security Misconfiguration | ⭐ | Mensagens de erro que revelam detalhes internos | "Tente enviar dados inválidos em formulários. Ou altere caminhos e parâmetros da URL." |
| Exposed Metrics | Observability Failures | ⭐ | Endpoints de monitoramento expostos ao público | "Tente adivinhar qual URL o endpoint pode ter." |

Correção: [Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) e [Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html).

## Episódio 2: XSS no navegador

| Desafio | Categoria | Nível | O que você aprende | Primeira dica oficial |
|---|---|---|---|---|
| DOM XSS | XSS | ⭐ | Entrada do usuário inserida na página sem tratamento | "Procure um campo cujo conteúdo aparece no HTML quando o formulário é enviado." |
| Bonus Payload | XSS | ⭐ | O mesmo ponto vulnerável com outro payload | "Primeiro, resolva o desafio DOM XSS." |

Correção: [DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html).

## Episódio 3: dados sensíveis expostos

| Desafio | Categoria | Nível | O que você aprende | Primeira dica oficial |
|---|---|---|---|---|
| Confidential Document | Sensitive Data Exposure | ⭐ | Arquivos acessíveis sem nenhuma proteção no servidor | "Analise e altere os links da aplicação que entregam um arquivo diretamente." |
| Exposed Credentials | Sensitive Data Exposure | ⭐⭐ | Credenciais esquecidas no código que roda no navegador | "Dê uma olhada no código do lado do cliente no console do navegador." |
| Password Hash Leak | Sensitive Data Exposure | ⭐⭐ | API que devolve mais dados do que deveria | "Você precisa entender o que acontece nos bastidores: use o DevTools ou um proxy para ver o tráfego." |

Correção: [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) e [OWASP API Security: Excessive Data Exposure](https://owasp.org/API-Security/editions/2019/en/0xa3-excessive-data-exposure).

## Episódio 4: autenticação

| Desafio | Categoria | Nível | O que você aprende | Primeira dica oficial |
|---|---|---|---|---|
| Login Admin | Injection | ⭐⭐ | SQL Injection em formulário de login | "A descrição do desafio provavelmente já entregou qual formulário você deve atacar." |
| Password Strength | Broken Authentication | ⭐⭐ | Senhas fracas e ataque com lista de senhas | "Este desafio pode ser resolvido de três jeitos diferentes." |

Correção: [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) e [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).

## Episódio 5: controle de acesso

| Desafio | Categoria | Nível | O que você aprende | Primeira dica oficial |
|---|---|---|---|---|
| Admin Section | Broken Access Control | ⭐⭐ | Área restrita protegida só no front-end | "É só um pouco mais difícil de achar do que o link do Score Board." |
| View Basket | Broken Access Control | ⭐⭐ | Acessar dados de outro usuário (IDOR) | "Teste todas as funções do carrinho de compras olhando o tráfego HTTP." |
| Five-Star Feedback | Broken Access Control | ⭐⭐ | Ação administrativa sem checagem de permissão | "Depois de achar a seção de administração, este desafio fica quase trivial." |

Correção: [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

## Episódio 6: validação de entrada

| Desafio | Categoria | Nível | O que você aprende | Primeira dica oficial |
|---|---|---|---|---|
| Zero Stars | Improper Input Validation | ⭐ | Regras validadas só no navegador | "Antes de gastar tempo burlando a API, brinque um pouco com a interface." |
| Repetitive Registration | Improper Input Validation | ⭐ | Validação do cadastro feita só no cliente | "Dá para resolver interagindo com a interface de um jeito esperto ou passando por cima dela." |
| Empty User Registration | Improper Input Validation | ⭐⭐ | Falta de validação no servidor | "Considere interceptar a requisição e mexer no conteúdo enviado." |

Correção: [Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html).

## Progresso da trilha

| Episódio | Desafios | Writeups | Vídeo |
|---|---|---|---|
| 1: reconhecimento | 5 | 0 de 5 | planejado |
| 2: XSS no navegador | 2 | 0 de 2 | planejado |
| 3: dados sensíveis expostos | 3 | 0 de 3 | planejado |
| 4: autenticação | 2 | 0 de 2 | planejado |
| 5: controle de acesso | 3 | 0 de 3 | planejado |
| 6: validação de entrada | 3 | 0 de 3 | planejado |

Ao publicar um writeup, atualize esta tabela e a de categorias no [README](README.md).
