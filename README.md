# AplicaStudy

Plataforma de estudos baseada em Scrum, construída do zero com Java e Spring Boot. A ideia é aprender tecnologias novas aplicando cada uma num projeto real, do primeiro commit até o deploy.

## Sobre o projeto

O AplicaStudy nasceu da vontade de estudar fora da sala de aula de um jeito parecido com o dia a dia de uma empresa. Por isso o próprio desenvolvimento segue o Scrum:

- **Backlog** com histórias de usuário e story points
- **Sprints semanais**, com planning, review e retrospectiva
- **Cada funcionalidade numa branch própria**, que só entra na `main` por Pull Request revisado
- **Definition of Done:** uma tarefa só está pronta quando está testada, revisada e entendida

No futuro, a plataforma será aberta para outros estudantes organizarem os próprios estudos da mesma forma.

## Tecnologias

- Java 25
- Spring Boot 4.2
- Spring Web MVC
- Maven
- JUnit
- Git e GitHub

As próximas tecnologias entram conforme o roadmap avança.

## Estrutura do repositório

```
aplica-study/
├── backend/                 # API em Java com Spring Boot
│   ├── src/main/java/       # Código da aplicação
│   ├── src/test/java/       # Testes
│   └── pom.xml              # Dependências e build (Maven)
├── frontend/                # Em breve: interface em Angular (Fase 3)
└── README.md
```

## Como rodar

**Requisito:** Java 25 instalado.

```bash
git clone https://github.com/HigorRosario/aplica-study.git
cd aplica-study/backend
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`.

Para rodar os testes:

```bash
./mvnw test
```

## Roadmap

- [ ] **Fase 0 · Fundação** (em andamento): ambiente, repositório, projeto Spring Boot e `main` protegida
- [ ] **Fase 1 · Backend Java**: API REST para trilhas, tópicos e anotações
- [ ] **Fase 2 · Testes**: testes unitários com JUnit e Mockito
- [ ] **Fase 3 · Frontend**: interface em Angular
- [ ] **Fase 4 · Git a fundo**: boas práticas e fluxo de trabalho avançado
- [ ] **Fase 5 · CI**: testes automáticos com GitHub Actions
- [ ] **Fase 6 · Deploy**: aplicação no ar com Docker

## Autor

Feito por Higor Rosário: 
[github.com/HigorRosario](https://github.com/HigorRosario)

Desenvolvido com o apoio de IA como mentora e revisora de código.