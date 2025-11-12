# 🧠 NexusWork – Plataforma de Aprendizado Inteligente e Gamificada

## 👩‍💻 Integrantes do Grupo

* **Larissa Estella**
* **Joseh Gabriel**
* **Pedro Henrique**

---

## 🎯 Descrição do Projeto

O **NexusWork** é uma plataforma digital desenvolvida em **Spring Boot** que combina **inteligência artificial**, **gamificação** e **aprendizado contínuo** para promover a **requalificação profissional** e o **futuro do trabalho**.

O sistema permite que **usuários (colaboradores)** se cadastrem, façam **cursos**, acompanhem seu **progresso de aprendizado**, e recebam **pontuação e níveis** conforme suas conquistas.

Além disso, integra-se à **API da OpenAI** para fornecer:

* **Assistência inteligente** (chat sobre dúvidas de cursos)
* **Recomendações de cursos personalizadas**
* **Sugestões de pausas e ritmo de aprendizado**

---

## 🏗️ Arquitetura do Projeto

O projeto segue a arquitetura em **camadas**:

* **Controller** → Recebe e responde às requisições HTTP (camada de apresentação)
* **Service** → Contém as regras de negócio
* **Repository** → Realiza o acesso e persistência de dados no banco MySQL
* **Entity / DTO** → Estruturas de dados para persistência e transferência
* **Exception** → Tratamento e padronização de erros da aplicação

---

## 📂 Estrutura do Projeto

```
nexuswork/
│
├── src/
│   ├── main/
│   │   ├── java/br/com/nexuswork/
│   │   │   ├── config/
│   │   │   │   └── WebClientConfig.java      → Configura o cliente HTTP para a API da OpenAI
│   │   │   ├── controller/
│   │   │   │   ├── AIController.java         → Controla o chat e recomendações via IA
│   │   │   │   ├── CourseController.java     → Gerencia os cursos disponíveis
│   │   │   │   ├── ProgressController.java   → Atualiza e retorna progresso e pontuação
│   │   │   │   └── UserController.java       → CRUD de usuários
│   │   │   ├── dto/
│   │   │   │   ├── AIQuestionDTO.java        → DTO para perguntas à IA
│   │   │   │   ├── CompletionRequestDTO.java → DTO para requisição à OpenAI
│   │   │   │   ├── CompletionResultDTO.java  → DTO para resposta da OpenAI
│   │   │   │   ├── CourseDTO.java            → DTO de curso
│   │   │   │   └── UserDTO.java              → DTO de usuário
│   │   │   ├── entity/
│   │   │   │   ├── User.java                 → Entidade usuário (pontos e nível)
│   │   │   │   ├── Course.java               → Entidade curso
│   │   │   │   └── UserCourseProgress.java   → Entidade de progresso (user + course)
│   │   │   ├── exception/
│   │   │   │   ├── GlobalExceptionHandler.java → Trata erros globais da aplicação
│   │   │   │   └── ResourceNotFoundException.java → Erro personalizado para dados inexistentes
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── CourseRepository.java
│   │   │   │   └── UserCourseProgressRepository.java
│   │   │   ├── service/
│   │   │   │   ├── AIRecommendationService.java → Comunicação com a OpenAI
│   │   │   │   ├── GamificationService.java     → Lógica de pontos e níveis
│   │   │   │   ├── CourseService.java
│   │   │   │   ├── ProgressService.java
│   │   │   │   └── UserService.java
│   │   │   └── NexusworkApplication.java        → Classe principal (entry point do Spring Boot)
│   │   └── resources/
│   │       ├── application.properties           → Configurações do MySQL e da API da OpenAI
│   │       └── db/migration/
│   │           ├── V1__create_users.sql
│   │           ├── V2__create_courses.sql
│   │           └── V3__user_course_progress.sql
│   └── test/java/br/com/nexuswork/
│       └── NexusworkApplicationTests.java
│
├── pom.xml       → Dependências do projeto (Spring Boot, JPA, Flyway, WebClient, etc.)
└── README.md
```

---

## 💾 Banco de Dados

Banco: **MySQL**
Migrações automáticas via **Flyway**

Tabelas:

* `users` → informações do colaborador (nome, pontos, nível)
* `courses` → lista de cursos
* `user_course_progress` → progresso individual em cada curso

---

## ⚙️ Tecnologias Utilizadas

* **Java 17**
* **Spring Boot 3+**
* **Spring Data JPA**
* **Spring Web**
* **Flyway** (migração de banco)
* **MySQL**
* **Postman** (testes de endpoints)
* **OpenAI API (ChatGPT)** — via `WebClient`

---

## 🔗 Consumo de API Externa

O sistema consome a **API da OpenAI** para:

* Responder perguntas sobre cursos (`/api/ai/chat`)
* Recomendar novos cursos ou pausas (`/api/ai/recommendations`)

---

## 🔐 Segurança e Validações

* Validação de entrada em DTOs (uso de `@Valid`, `@NotNull`, etc.)
* Tratamento de erros com `GlobalExceptionHandler`
* Respostas padronizadas para exceções (`ResourceNotFoundException`, `IllegalArgumentException`)

---

## 🧩 Critérios Avaliáveis Atendidos

| Critério                           | Implementação                                                     | Peso |
| ---------------------------------- | ----------------------------------------------------------------- | ---- |
| Consumo de APIs externas           | Integração com OpenAI (AIController + AIRecommendationService)    | 10%  |
| Entities, DTOs, Controllers, Enums | Implementados conforme arquitetura (User, Course, Progress, etc.) | 30%  |
| Organização estrutural             | Pacotes por feature e camada                                      | 5%   |
| Separação entre camadas            | Controllers → Services → Repositories                             | 5%   |
| Validações de entrada              | DTOs com anotações de validação                                   | 10%  |
| Tratamento de erros                | `GlobalExceptionHandler` e `ResourceNotFoundException`            | 10%  |
| Conexão com banco de dados         | MySQL + Flyway + JPA                                              | 15%  |
| Controle de migração               | Scripts `db/migration` com versão                                 | 10%  |
| Testes de carga                    | Postman (coleções de teste e simulações)                          | 5%   |

---

## 🚀 Como Executar o Projeto

1. **Clonar o repositório**

   ```bash
   git clone https://github.com/seuusuario/nexuswork.git
   cd nexuswork
   ```

2. **Configurar o banco MySQL**

   ```sql
   CREATE DATABASE nexuswork;
   ```

   Edite o arquivo `application.properties` com seu usuário e senha.

3. **Executar o projeto no IntelliJ ou terminal**

   ```bash
   mvn spring-boot:run
   ```

4. **Testar no Postman**

   * `POST /api/users` → cria usuário
   * `POST /api/courses` → adiciona curso
   * `POST /api/progress` → atualiza progresso e ganha pontos
   * `POST /api/ai/chat` → envia dúvida para IA
   * `GET /api/users/{id}` → verifica pontos e nível

---

## 🧠 Exemplo de Fluxo

1. O usuário se cadastra.
2. Escolhe um curso e conclui (progress = 100).
3. O sistema soma pontos e atualiza o nível automaticamente.
4. Pode fazer perguntas à IA sobre o conteúdo.
5. Recebe sugestões de novos cursos ou pausas via IA.

