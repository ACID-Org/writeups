<p align="center">
  <img src="assets/banner.webp" alt="ACID writeups: resoluções comentadas de laboratórios, em português" width="100%">
</p>

# ACID Writeups

Resoluções comentadas de laboratórios de segurança ofensiva, escritas em português pela **[ACID](https://github.com/ACID-Org)** (Assembleia de Cibersegurança e Inteligência Digital).

O foco não é só chegar na flag: cada writeup explica o raciocínio, os erros no caminho e o que foi aprendido.

## Índice

### Hack The Box

| Máquina | Sistema | Dificuldade | Técnicas |
|---|---|---|---|
| *Em desenvolvimento: o primeiro writeup está em preparação.* | | | |

### OWASP Juice Shop

Resolução comentada dos desafios, organizada pelas categorias do OWASP Top 10. Status: **planejado**. Veja o [plano](juice-shop/).

## Regras

- **Hack The Box:** só máquinas **aposentadas** (retired). Publicar resolução de máquina ativa viola as regras da plataforma.
- **Sem flags e sem senhas reais.** Flags e hashes aparecem mascarados (ex.: `HTB{****}`). Um teste automático bloqueia flags no formato do HTB.
- **Só ambientes autorizados:** laboratórios das plataformas ou instalados na sua própria máquina.

## Estrutura

```text
writeups/
├── TEMPLATE.md            # modelo para novos writeups
├── hackthebox/
│   └── <nome-da-maquina>/
│       ├── README.md
│       └── img/
└── juice-shop/
    └── README.md
```

## Como contribuir

1. Copie o [TEMPLATE.md](TEMPLATE.md) para `hackthebox/<nome-da-maquina>/README.md`.
2. Escreva o writeup e coloque as imagens em `img/`.
3. Adicione uma linha no índice acima.
4. Abra um pull request, seguindo o [guia de contribuição da ACID](https://github.com/ACID-Org/acid/blob/main/CONTRIBUTING.md).

## Uso ético

Todo o conteúdo é educacional. Aplique as técnicas apenas em sistemas seus ou com autorização por escrito.
