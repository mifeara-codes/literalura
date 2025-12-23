# LiterAlura

Catálogo de livros desenvolvido como parte do Challenge da Oracle ONE + Alura.

## Sobre o Projeto

LiterAlura é uma aplicação Java que permite buscar livros através da API Gutendex e armazená-los em um banco de dados PostgreSQL. O projeto foi desenvolvido para praticar conceitos de Spring Boot, JPA e consumo de APIs REST.

## Funcionalidades

- Buscar livros por título (API Gutendex)
- Listar todos os livros salvos
- Listar todos os autores
- Listar autores vivos em determinado ano
- Listar livros por idioma (PT, EN, ES, FR)

## Tecnologias Utilizadas

- Java 17
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Jackson (para JSON)
- Maven

## Como Executar

### Pré-requisitos

- Java 17 instalado
- PostgreSQL instalado e rodando
- Maven instalado

### Passos

1. Clone o repositório
2. Crie um banco de dados chamado `literalura` no PostgreSQL
3. Configure o arquivo `application.properties` com suas credenciais do PostgreSQL
4. Execute o projeto

## Demonstração

Menu principal:
```
===== LITERALURA =====
1 - Buscar livro pelo título
2 - Listar livros registrados
3 - Listar autores
4 - Listar autores vivos em determinado ano
5 - Listar livros por idioma
0 - Sair
```

## API Utilizada

Gutendex - API gratuita com dados de mais de 70 mil livros do Project Gutenberg
https://gutendex.com/

## Desenvolvido por

Mirella
