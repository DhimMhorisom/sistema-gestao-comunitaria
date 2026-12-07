# Sistema de Gestão Comunitária

## Sobre o projeto

O Sistema de Gestão Comunitária é uma aplicação web desenvolvida com o objetivo de auxiliar associações comunitárias no gerenciamento de famílias beneficiadas e no controle de doações.

A proposta é substituir registros manuais e planilhas descentralizadas por um sistema centralizado, proporcionando maior organização, confiabilidade das informações e agilidade nos processos.

## Problema identificado

Associações comunitárias frequentemente utilizam cadernos e planilhas para registrar famílias atendidas, doações recebidas e itens distribuídos. Esse processo pode gerar inconsistências, duplicidade de informações e dificuldades no acompanhamento do estoque.

## Funcionalidades previstas

- Cadastro e gerenciamento de famílias beneficiadas.
- Cadastro de itens de doação.
- Registro de entradas de doações.
- Registro de saídas e distribuição de itens.
- Controle de estoque.
- Emissão de relatórios básicos.
- Autenticação e controle de acesso.

## Tecnologias utilizadas

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- Spring Security
- Thymeleaf
- Jakarta Bean Validation
- PostgreSQL
- Maven
- JUnit 5
- Mockito
- Git e GitHub

## Arquitetura

O projeto utiliza uma arquitetura monolítica organizada em camadas, com separação de responsabilidades entre:

- **Controller:** recebe e direciona as requisições.
- **Service:** concentra as regras de negócio.
- **Repository:** realiza o acesso aos dados.
- **Entity:** representa as entidades persistidas no banco de dados.
- **DTO:** controla os dados de entrada e saída da aplicação.

## Objetivo acadêmico

Este projeto faz parte do desenvolvimento acadêmico do curso de Análise e Desenvolvimento de Sistemas e tem como finalidade aplicar conceitos de engenharia de software, desenvolvimento backend, persistência de dados, segurança, testes e versionamento de código.

## Status do projeto

Em desenvolvimento.
