# Meu Primeiro Projeto Java com Spring Boot #

Este é meu **primeiro projeto Java** utilizando **Spring Boot**, gerado através do site [Spring Initializr](https://start.spring.io/).  
O projeto utiliza **Spring Boot 3**, **SQLite** como banco de dados e várias dependências para desenvolvimento web, JPA, validação e testes.

meu-projeto/
├─ src/
│  ├─ main/
│  │  ├─ java/
│  │  │  └─ com/projeto/
│  │  │     └─ controller/
│  │  │     └─ service/
│  │  │     └─ model/
│  │  └─ resources/
│  │     └─ application.properties
├─ pom.xml
└─ README.md

Essa é a estrutura inicial padrão gerada pelo Spring Initializr.

Como rodar o projeto
1️⃣ Clonar o repositório
git clone https://github.com/Jguilhermefigueiredo/projeto-springboot.git
cd projeto-springboot

2️⃣ Rodar com Maven
./mvnw spring-boot:run


No Windows, use mvnw.cmd spring-boot:run

3️⃣ Acessar a aplicação

Por padrão, o servidor roda em: http://localhost:8080

Se houver endpoints REST, acesse via navegador ou ferramentas como Postman.

Como testar

O projeto já inclui o spring-boot-starter-test, então você pode rodar os testes com Maven:

./mvnw test

Observações:

Banco de dados utilizado: SQLite (meu_banco_de_dados.db)

Dependências como Lombok e DevTools são opcionais, mas ajudam no desenvolvimento.