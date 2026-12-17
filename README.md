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

**PROJETO EM CONSTRUÇÃO**

---

---

# BLOCO Backend (English)

**The service foundation for a more mindful fitness routine with LifeStyle.**

This repository contains the **BLOCO** backend: the API that supports user
accounts, profile data, and personal tracking. It is being developed alongside
the LifeStyle experience, with a focus on evolving safely and not presenting
estimates as goals or data that is not yet available.

## What the backend provides

- User registration and authentication.
- Personal profiles with age, gender, height, weight, and activity level.
- Basal metabolic rate (BMR) calculation and estimated daily energy
  expenditure for maintenance.
- Hydration goal settings and daily calorie and water totals.
- Domain foundations for meals and foods, including support for importing the
  TACO food catalog.

Estimated energy expenditure is a maintenance estimate, not a consumption
goal. API endpoints for recording meals and food items are still under
development.

## Technologies

Built with **Java 21**, **Spring Boot**, **Spring Security**,
**Spring Data JPA**, and **PostgreSQL**.

## Documentation

- [API overview and workflows](BLOCO/docs/api.md)
- [Backend architecture](BLOCO/docs/architecture.md)
- [Technical decisions](BLOCO/docs/decisions.md)
- [TACO catalog and import](BLOCO/docs/taco-import.md)

The linked technical documents are currently available in Portuguese.

**WORK IN PROGRESS**
