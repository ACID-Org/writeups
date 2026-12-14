# OWASP Juice Shop

Status: **planejado**.

O [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) é uma loja online intencionalmente vulnerável, feita para treinar segurança de aplicações web.

## Como rodar localmente

```bash
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

Depois acesse http://127.0.0.1:3000. O `127.0.0.1` garante que a aplicação vulnerável fique acessível só na sua máquina.

## Plano

Resolver os desafios agrupados pelas categorias do OWASP Top 10, com Burp Suite, explicando para cada um:

- a vulnerabilidade e por que ela existe;
- como foi explorada;
- como corrigir no código.

| Categoria | Status |
|---|---|
| Injection | planejado |
| Broken Access Control | planejado |
| Cryptographic Failures | planejado |
| Security Misconfiguration | planejado |
| Identification and Authentication Failures | planejado |
