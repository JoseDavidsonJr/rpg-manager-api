# RPG Manager API - Backend em Java

[![Linguagem: Java 17+](https://img.shields.io/badge/Linguagem-Java%2017+-orange)](#)
[![Framework: Spring Boot](https://img.shields.io/badge/Framework-Spring%20Boot-brightgreen)](#)
[![Infra: Docker](https://img.shields.io/badge/Infraestrutura-Docker-blue)](#)

## 📌 Sobre o Projeto
A **RPG Manager API** é um serviço Backend RESTful desenvolvido para gerenciar entidades, atributos e regras de negócio de campanhas de RPG de mesa (baseado no sistema D&D 5e/5.5e). 

Mais do que um simples cadastro de personagens, esta API atua como um "Auxiliar de Mestre" digital, processando regras complexas, cálculo de modificadores e simulações de rolagens de dados diretamente no servidor. O projeto foi arquitetado com foco em **Código Limpo, Testabilidade (QA) e Infraestrutura em Nuvem (Conteinerização)**.

## ⚙️ Funcionalidades e Escopo
- **Gestão de Personagens e Inimigos (CRUD):** Criação e manutenção de fichas de entidades.
- **Motor de Regras (Business Logic):** Cálculo automático de modificadores de atributos (ex: Força 18 = Modificador +4).
- **Simulador de Rolagens (`/roll`):** Endpoint dedicado para simular rolagens de dados (d20, d8, etc.) com adição automática de proficiências.
- **Persistência em Memória:** Utilização do H2 Database para garantir testes rápidos e execução *plug-and-play*.

## 🛠️ Stack Tecnológico
- **Linguagem:** Java 17+
- **Framework:** Spring Boot (Spring Web, Spring Data JPA)
- **Banco de Dados:** H2 Database (In-Memory)
- **Infraestrutura:** Docker e Docker Compose
- **Qualidade e Testes:** JUnit 5, Postman (Testes de Integração e API)
- **Gerenciamento de Dependências:** Maven

