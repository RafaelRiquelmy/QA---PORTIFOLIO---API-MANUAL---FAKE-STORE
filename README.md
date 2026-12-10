# QA---PORTIFOLIO---API MANUAL---FAKE-STORE
# Testes de API — Fake Store API

Projeto de portfólio em QA: testes funcionais **manuais** da [Fake Store API](https://fakestoreapi.com), uma API REST pública que simula uma loja virtual. O trabalho seguiu o ciclo completo de testes: planejamento, escrita dos casos, execução no Postman, registro dos defeitos e relatório final.

## Resultado em resumo

| Indicador | Valor |
| --- | --- |
| Endpoints testados | 16 (Login, Produtos, Carrinhos e Usuários) |
| Casos de teste | 35 |
| Executados | 35 (100%) |
| Passou | 20 (57,1%) |
| Falhou | 15 (42,9%) |
| Bugs registrados | 15 (5 Alta, 8 Média, 2 Baixa) |

**Principal achado:** a API funciona no caminho feliz (17 de 18 testes positivos passaram), mas **não valida a entrada**. 13 dos 16 testes negativos falharam porque a API aceita dados inválidos e IDs inexistentes com status 200 ou 201, em vez de 400. Também foi encontrada **exposição da senha dos usuários em texto puro** nas consultas.

## Escopo

| Funcionalidade | Endpoints | Casos |
| --- | --- | --- |
| Login | `POST /auth/login` | 5 |
| Produtos | `GET`, `POST /products` · `GET`, `PUT`, `DELETE /products/{id}` | 13 |
| Carrinhos | `GET`, `POST /carts` · `GET`, `PUT`, `DELETE /carts/{id}` | 8 |
| Usuários | `GET`, `POST /users` · `GET`, `PUT`, `DELETE /users/{id}` | 9 |

**Fora do escopo:** teste de carga, desempenho, validação de contrato por schema, automação, fluxo ponta a ponta e front-end.

## Técnicas aplicadas

- Testes positivos (caminho feliz) e negativos
- Particionamento de equivalência e análise de valor limite (`id` 0, -1, último + 1 e 9999; `price` -1; `image` fora do formato uri; `email` sem @)
- Testes de login com credenciais válidas, senha errada, usuário inexistente e corpo vazio
- Verificação básica de segurança (senha exposta nas respostas)
- Priorização dos casos por risco (Alta, Média e Baixa)

## Resultados por funcionalidade

| Funcionalidade | Casos | Passou | Falhou | % de sucesso |
| --- | --- | --- | --- | --- |
| Login | 5 | 4 | 1 | 80,0% |
| Produtos | 13 | 6 | 7 | 46,2% |
| Carrinhos | 8 | 5 | 3 | 62,5% |
| Usuários | 9 | 5 | 4 | 55,6% |
| **Total** | **35** | **20** | **15** | **57,1%** |

## Bugs encontrados

| ID | Bug | Severidade |
| --- | --- | --- |
| BUG-01 | Login com credenciais válidas retorna 201 em vez de 200 | Baixa |
| BUG-02 | Busca de produto com ID inexistente retorna 200 com corpo vazio | Média |
| BUG-03 | Busca de produto com ID não numérico retorna 200 com corpo vazio | Média |
| BUG-04 | Cadastro de produto com corpo vazio é aceito (201) | Alta |
| BUG-05 | Cadastro de produto com price negativo é aceito (201) | Média |
| BUG-06 | Cadastro de produto com image fora do formato uri é aceito (201) | Baixa |
| BUG-07 | Atualização de produto com ID inexistente retorna 200 | Média |
| BUG-08 | Exclusão de produto com ID inexistente retorna 200 | Média |
| BUG-09 | Busca de carrinho com ID inexistente retorna 200 com null | Média |
| BUG-10 | Cadastro de carrinho inválido é aceito (201) | Alta |
| BUG-11 | Exclusão de carrinho com ID inexistente retorna 200 com null | Média |
| BUG-12 | Busca de usuário com ID inexistente retorna 200 com null | Média |
| BUG-13 | Cadastro de usuário com email inválido é aceito (201) | Alta |
| BUG-14 | Cadastro de usuário com corpo vazio é aceito (201) | Alta |
| BUG-15 | Senha dos usuários exposta em texto puro nas consultas | Alta |

Passos para reproduzir, resultado esperado e resultado obtido de cada bug estão no [Relatório de Bugs](docs/Relatorio_de_Bugs_Fake_Store_API.pdf).

## Estrutura do repositório

```
├── README.md
├── docs/
│   ├── Plano_de_Teste_Fake_Store_API.pdf
│   ├── Casos_de_Teste_Fake_Store_API.pdf
│   ├── Relatorio_de_Bugs_Fake_Store_API.pdf
│   └── Test_Summary_Report_Fake_Store_API.pdf
├── matriz/
│   └── Matriz_de_Execucao_API_Fake_Store.xlsx
└── postman/
    └── Fake_Store.postman_collection.json
```

| Documento | Conteúdo |
| --- | --- |
| [Plano de Teste](docs/Plano_de_Teste_Fake_Store_API.pdf) | Objetivo, escopo, regras extraídas do Swagger, estratégia, dados de teste, critérios de entrada e saída e riscos |
| [Casos de Teste](docs/Casos_de_Teste_Fake_Store_API.pdf) | 35 casos com funcionalidade, tipo de teste, prioridade, dados de teste, passos e resultado esperado |
| [Matriz de Execução](matriz/Matriz_de_Execucao_API_Fake_Store.xlsx) | Status de cada caso no Ciclo 1 e indicadores da execução |
| [Relatório de Bugs](docs/Relatorio_de_Bugs_Fake_Store_API.pdf) | Os 15 bugs com severidade, passos para reproduzir e resultado obtido |
| [Test Summary Report](docs/Test_Summary_Report_Fake_Store_API.pdf) | Métricas, critérios de saída, conclusão e recomendações |
| [Coleção Postman](postman/Fake_Store.postman_collection.json) | Requisições de todos os casos, organizadas por funcionalidade |

## Como executar os testes

1. Instale o [Postman](https://www.postman.com/downloads/).
2. Importe o arquivo `postman/Fake_Store.postman_collection.json` (**Import** → selecione o arquivo).
3. Crie um environment com a variável `BaseUrl` = `https://fakestoreapi.com` e selecione-o.
4. Execute as requisições de cada pasta (Login, Products, Carts e User). O nome de cada requisição traz o ID do caso de teste (por exemplo, `CT-12 — Cadastrar produto com corpo vazio`).
5. Compare o status e o corpo da resposta com o resultado esperado no documento de [Casos de Teste](docs/Casos_de_Teste_Fake_Store_API.pdf).

> A Fake Store API é uma API de simulação: os cadastros retornam sempre o mesmo id e os dados podem não ser salvos. Os resultados podem mudar se a API for atualizada.

## Ferramentas

- **Postman**: execução manual das requisições
- **Swagger / OpenAPI**: base para o plano e os casos de teste
- **Excel**: matriz de execução
- **GitHub**: versionamento e publicação da documentação

## Autor

**Rafael Riquelmy Alves Rodrigues**
Profissional de Suporte Técnico em transição para QA e estudante de Análise e Desenvolvimento de Sistemas.
