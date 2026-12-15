# OWASP Juice Shop

Status: **planejado** (0 desafios resolvidos).

O [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) é uma loja online intencionalmente vulnerável, mantida pela OWASP para treinar segurança de aplicações web. Aqui ficam as resoluções comentadas, em português, com foco em **por que** cada falha existe e **como corrigir**.

## Versão de referência

Todos os writeups usam a **v20.5.0**, fixada no [docker-compose.yml](docker-compose.yml). Nessa versão há **118 desafios** em **16 categorias**. Rodando em Docker, **100** ficam disponíveis e 18 vêm desativados por segurança (veja abaixo como liberá-los).

## Como rodar

Requisitos: Docker com o plugin Compose.

```bash
cd juice-shop
docker compose up -d
```

Acesse http://127.0.0.1:3000. Para parar:

```bash
docker compose down
```

A porta fica presa em `127.0.0.1`, então a aplicação vulnerável não fica exposta na sua rede.

### Guardar o progresso

Ao recriar o container, o Juice Shop volta ao estado inicial. Para não perder o que já resolveu, ele gera um **continue code**, que restaura o progresso:

```bash
# antes de parar: salve o código (vem no campo "continueCode" da resposta)
curl -s http://127.0.0.1:3000/rest/continue-code

# depois de subir de novo: aplique o código salvo
curl -s -X PUT http://127.0.0.1:3000/rest/continue-code/apply/<CODIGO>
```

### Desafios desativados no Docker

18 desafios são desativados quando o Juice Shop detecta que está em Docker, porque podem afetar o próprio host ou outras pessoas usando a mesma instância. Por isso, em Docker vários desafios de XSS e os de XXE e Insecure Deserialization ficam indisponíveis. Para liberá-los, descomente as linhas de `environment` no [docker-compose.yml](docker-compose.yml), que definem `challenges.safetyMode` como `disabled`.

Faça isso **somente** com a porta presa em `127.0.0.1` e em uma máquina de estudo.

## Ferramentas

- **Navegador com DevTools:** a aba Network já resolve vários desafios.
- **Burp Suite Community:** use o navegador embutido do Burp (Proxy > Intercept > Open browser) e acesse `http://127.0.0.1:3000`. O Burp escuta em `127.0.0.1:8080`, então não conflita com o Juice Shop na porta 3000.

## Por onde começar

O primeiro desafio é encontrar o **Score Board**, a página escondida que lista todos os desafios e o seu progresso. Para estudar com calma, siga a [trilha de estudo](TRILHA.md): 18 desafios de uma e duas estrelas, agrupados em 6 episódios, com o conceito de cada um e a primeira dica oficial, sem soluções.

A ordem do tutorial oficial do Juice Shop é esta:

| Ordem | Desafio | Categoria | Dificuldade | Observação |
|---|---|---|---|---|
| 1 | Score Board | Miscellaneous | ⭐ | |
| 2 | DOM XSS | XSS | ⭐ | |
| 3 | Bonus Payload | XSS | ⭐ | |
| 4 | Privacy Policy | Miscellaneous | ⭐ | |
| 5 | Reflected XSS | XSS | ⭐⭐ | desativado no Docker |
| 6 | Exposed Credentials | Sensitive Data Exposure | ⭐⭐ | |
| 7 | Login Admin | Injection | ⭐⭐ | |
| 8 | Admin Section | Broken Access Control | ⭐⭐ | |
| 9 | Password Strength | Broken Authentication | ⭐⭐ | |
| 10 | View Basket | Broken Access Control | ⭐⭐ | |
| 11 | Forged Feedback | Broken Access Control | ⭐⭐⭐ | |
| 12 | Login Jim | Injection | ⭐⭐⭐ | |
| 13 | Login Bender | Injection | ⭐⭐⭐ | |
## Progresso por categoria

As categorias são as do Score Board do Juice Shop. Cada writeup indica também a categoria correspondente do OWASP Top 10.

| Categoria | Desafios | Disponíveis no Docker | Resolvidos | Status |
|---|---|---|---|---|
| Sensitive Data Exposure | 17 | 17 | 0 | planejado |
| Injection | 14 | 11 | 0 | planejado |
| Broken Access Control | 13 | 13 | 0 | planejado |
| Improper Input Validation | 12 | 12 | 0 | planejado |
| Broken Authentication | 10 | 10 | 0 | planejado |
| Vulnerable Components | 9 | 7 | 0 | planejado |
| XSS | 9 | 2 | 0 | planejado |
| Miscellaneous | 6 | 6 | 0 | planejado |
| Cryptographic Issues | 5 | 5 | 0 | planejado |
| Security Misconfiguration | 5 | 4 | 0 | planejado |
| Broken Anti Automation | 4 | 4 | 0 | planejado |
| Observability Failures | 4 | 4 | 0 | planejado |
| Insecure Deserialization | 3 | 0 | 0 | planejado |
| Security through Obscurity | 3 | 3 | 0 | planejado |
| Unvalidated Redirects | 2 | 2 | 0 | planejado |
| XXE | 2 | 0 | 0 | planejado |
## Estrutura

```text
juice-shop/
├── README.md
├── TEMPLATE.md            # modelo de writeup de desafio
├── TRILHA.md              # trilha de estudo dos primeiros desafios
├── docker-compose.yml
└── <categoria>/           # ex.: injection/, broken-access-control/
    └── <desafio>.md       # ex.: login-admin.md
```

Para um novo writeup: copie o [TEMPLATE.md](TEMPLATE.md) para `<categoria>/<desafio>.md`, atualize a coluna "Resolvidos" acima e abra um pull request.

## Regras

- Tente resolver sozinho antes de consultar qualquer solução. Se usar uma dica ou referência, cite no writeup.
- O guia oficial ([Pwning OWASP Juice Shop](https://pwning.owasp-juice.shop/)) tem as soluções: use como referência, não copie o texto.
- Só rode e ataque a sua própria instância local.
