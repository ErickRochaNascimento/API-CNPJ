# Consulta de CNPJ — BrasilAPI

Aplicação web simples que consulta informações de empresas brasileiras a partir do CNPJ, utilizando a BrasilAPI.

> **Contexto:** Projeto pessoal
> **Demo / site:** https://erickrochanascimento.github.io/API-CNPJ/

## Sobre

O usuário insere um CNPJ no campo de busca e, ao clicar em **Consultar**, o sistema exibe os dados da empresa de forma rápida e estilizada, com uma interface moderna e responsiva.

## Funcionalidades

- Consulta de empresa por CNPJ via BrasilAPI
- Exibição de nome fantasia, razão social, data de abertura, situação cadastral e CNAE principal
- Exibição de endereço completo, cidade e UF, CEP, telefone e e-mail
- Mensagem de erro quando o CNPJ é inválido ou ocorre erro na requisição

## Tecnologias

- HTML5 — estrutura do site
- CSS3 — design moderno e responsivo
- JavaScript — consumo da API e manipulação do DOM
- BrasilAPI — fonte de dados do CNPJ (https://brasilapi.com.br/)

## Pré-requisitos

Nenhum — basta abrir no navegador. É necessário acesso à internet para consultar a BrasilAPI.

## Como visualizar

```bash
git clone https://github.com/ErickRochaNascimento/API-CNPJ.git
```

Depois, abra o arquivo `index.html` no navegador. A versão online está disponível em https://erickrochanascimento.github.io/API-CNPJ/

## Estrutura

```
API-CNPJ/
├── index.html  # página principal com o campo de consulta
├── style.css   # estilos visuais da interface
└── form.js     # lógica de busca e exibição dos dados
```

## Como funciona

1. O usuário digita o CNPJ no campo de texto.
2. A função `BuscarCNPJ()` (no arquivo `form.js`) é acionada ao clicar em **Consultar**.
3. O JavaScript:
   - Remove caracteres não numéricos do CNPJ.
   - Faz uma requisição `fetch` para a BrasilAPI:
     ```
     https://brasilapi.com.br/api/cnpj/v1/{CNPJ}
     ```
   - Exibe as informações retornadas na tela.
4. Caso o CNPJ seja inválido ou ocorra erro na requisição, uma mensagem de erro é exibida.

## Exemplo de uso

**Entrada:**

```
CNPJ: 19131243000197
```

**Saída esperada:**

```
Nome Fantasia: EMPRESA X LTDA
Razão Social: EMPRESA X COMÉRCIO DE ALIMENTOS LTDA
CNPJ: 19.131.243/0001-97
Abertura: 10/03/2010
Situação: ATIVA
Endereço: Rua Exemplo, 123 - Centro
Cidade: São Paulo / SP
CEP: 01000-000
Telefone: (11) 1234-5678
Email: contato@empresa.com.br
```

## Licença

Este projeto é de uso livre para fins de estudo e aprendizado. Os dados são públicos e provenientes da BrasilAPI (https://brasilapi.com.br/).

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
