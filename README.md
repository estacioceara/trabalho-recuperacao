# Sistema de Gerenciamento Escolar

Repositório com o desafio a ser resolvido como trabalho final da disciplina.

> Um sistema de gerenciamento escolar permite que cursos, disciplinas e alunos sejam cadastrados e relacionados, possibilitando a recuperação dos dados de forma organizada.  

Você precisa desenvolver uma **API RESTful** para gerenciar cursos, disciplinas e alunos de uma escola, use `JSON-SERVER` ou alguma outra forma de API fake.  


---

## Regras de Negócio

### Curso
Cada curso deve ter:
- Nome  
- Descrição  
- Carga horária  
- Data de cadastro  

### Disciplina
Uma disciplina pode pertencer a 2 ou mais cursos, por exemplo "Introdução a Administração" pode ser do curso de "Direito", mas também pode estar no curso de "Sistemas de Informações".

Uma disciplina contem:  
- Nome da disciplina  
- Descrição  
- Carga horária  
- Curso(s)  

### Aluno
Cada aluno deve ter:  
- Nome  
- CPF  
- Data de nascimento  
- Curso(s) no qual está matriculado  

### Matrícula
- A matrícula deve vincular um aluno a um curso  

---

## Funcionalidades da Aplicação

A aplicação deve permitir:  

### Cursos
- Listar cursos
- Cadastrar curso  
- Editar curso  
- Excluir curso (apenas se o curso não tiver ninguem matriculado)  

### Disciplinas
- Listar todas as disciplinas
- Listar disciplinas por curso  
- Cadastrar disciplina em um curso  
- Editar disciplina  
- Excluir disciplina

### Alunos
- Listar alunos
- Listar alunos matriculados em um curso
- Cadastrar aluno vinculando a pelo menos um curso
- Vincular aluno a outro(s) curso(s)  
- Editar aluno  
- Excluir aluno 

### Matrículas
- Realizar matrícula de um aluno em um curso
- Trancar matricula de um aluno em um curso
- Listar matrículas existentes  

---

## Fluxo da Matrícula
Abaixo um fluxograma para ajustar a ilustrar a regra de negócio:

```mermaid
sequenceDiagram
    participant A as Aluno
    participant API as API Escolar
    participant DB as Banco de Dados
    participant E as Serviço de E-mail

    A->>API: Solicita matrícula em um curso
    API->>DB: Verifica se aluno e curso existem
    DB-->>API: Retorna dados do aluno e curso
    API->>DB: Registra matrícula
    DB-->>API: Confirma matrícula
    API->>E: Envia e-mail de confirmação
    E-->>A: Recebe e-mail de confirmação da matrícula
```

## Requisitos

- **Backend:**
    - Não precisa ser desenvolvido, use uma API Fake
- **Frontend:**
    - Deve ser desenvolvido utilizando HTML, CSS e Javascript
    - Pode fazer CSS puro ou utilizar alguma biblioteca que facilite o uso, tipo o Bootstrap

### Entregáveis

- CRUDs
- Layouts

## Entrega

- Crie um repositório público com a sua solução ou envie o .ZIP
- Envie o link ou zup para o e-mail alessandrofeitoza01@gmail.com com 
- O prazo de entrega 04/12/2025

Bom trabalho e boa sorte!

