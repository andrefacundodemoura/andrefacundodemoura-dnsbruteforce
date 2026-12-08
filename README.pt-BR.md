# Protótipo de Enumeração de Subdomínios DNS

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

Protótipo legado de linha de comando em Python que verifica possíveis nomes de subdomínio presentes em uma lista de texto, realizando consultas DNS do tipo registro A.

## Implementação

- Argumentos de linha de comando em Python para domínio e caminho da lista
- Resolução DNS por meio do pacote `dnspython`
- Lista de palavras incluída no repositório (`sub.txt`)

## Requisitos

- Python 3
- `dnspython`

Instale a dependência com:

```bash
python -m pip install dnspython
```

## Uso e autorização

Este código é um protótipo básico de estudo e pesquisa, não um scanner de segurança para produção. Teste somente domínios e infraestrutura DNS próprios ou para os quais exista autorização explícita. Revise o código antes de executá-lo: o script atual contém um sufixo de domínio fixo e não deve ser considerado pronto para receber alvos arbitrários com segurança.

## Licença

O repositório ainda não documenta uma licença específica.
