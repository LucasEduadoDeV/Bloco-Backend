# BLOCO Backend

**A base de serviços do LifeStyle para apoiar uma rotina fitness mais
consciente.**

Este repositório contém o backend do **BLOCO**: a API que dá suporte às contas
e aos dados de perfil e acompanhamento pessoal. O projeto está sendo
desenvolvido junto às experiências do LifeStyle, com foco em evoluir de forma
segura e sem apresentar estimativas como metas ou dados que ainda não existem.

## O que o backend oferece

- Cadastro e autenticação de usuários.
- Perfil pessoal com idade, gênero, altura, peso e nível de atividade.
- Cálculo da taxa metabólica basal (TMB) e estimativa de gasto energético para
  manutenção.
- Configuração da meta de hidratação e consulta dos totais diários de calorias
  e água.
- Estrutura de domínio para refeições e alimentos, com suporte à carga do
  catálogo TACO.

O gasto energético é uma estimativa de manutenção, não uma meta de consumo.
O registro de refeições e alimentos pela API ainda está em desenvolvimento.

## Tecnologias

Construído com **Java 21**, **Spring Boot**, **Spring Security**,
**Spring Data JPA** e **PostgreSQL**.

## Documentação

- [Visão geral da API e dos fluxos](BLOCO/docs/api.md)
- [Arquitetura do backend](BLOCO/docs/architecture.md)
- [Decisões técnicas](BLOCO/docs/decisions.md)
- [Catálogo e importação TACO](BLOCO/docs/taco-import.md)

---------------------------------------------------------
PROJETO EM CONSTRUÇÃO
