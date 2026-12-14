# <Nome do desafio>

| | |
|---|---|
| **Categoria (Score Board)** | ex.: Injection |
| **OWASP Top 10** | ex.: Injection |
| **Dificuldade** | ⭐⭐ |
| **Versão do Juice Shop** | v20.5.0 |
| **Ferramentas** | ex.: Burp Suite, DevTools |
| **Data da resolução** | AAAA-MM-DD |

## Objetivo

<!-- O enunciado do desafio, com as suas palavras. -->

## Reconhecimento

<!-- Onde você procurou e o que chamou atenção (página, requisição, parâmetro). -->

## Exploração

<!-- Passo a passo. Mostre a requisição relevante (copiada do Burp) e a resposta. -->

```http
POST /rest/user/login HTTP/1.1
Host: 127.0.0.1:3000
Content-Type: application/json

{"email":"...","password":"..."}
```

## Por que funciona

<!-- A causa raiz no código ou na configuração. -->

## Como corrigir

<!-- O que o desenvolvedor deveria fazer (ex.: consultas parametrizadas, checagem de autorização no servidor). -->

## O que deu errado no caminho

<!-- Tentativas que não funcionaram e por quê. -->

## Referências

-
