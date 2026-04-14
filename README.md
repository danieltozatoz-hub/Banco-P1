# Trabalho Prático: Banco de Dados com MongoDB e Docker

**Aluno:** Daniel Tozato de Siqueira
**Disciplina:** Banco de Dados Não Relacionais

---

## 1. Infraestrutura (Docker)
Para iniciar o banco de dados MongoDB, foi utilizado o arquivo `docker-compose.yml` e o seguinte comando no terminal:

docker compose up -d

![Print do Docker rodando](prints/print_docker.png)

---

## 2. Preparação do Banco de Dados
Criação do banco de dados `escola`, da collection `alunos` e inserção dos 5 registros.

**Comando utilizado para acessar/criar o banco de dados:**
use escola

**Comando utilizado para inserir os alunos:**
db.alunos.insertMany([
  {
    "nome": "João Silva",
    "idade": 20,
    "curso": "ADS",
    "notas": [7, 8, 9],
    "endereco": { "cidade": "Maricá", "estado": "RJ" }
  },
  {
    "nome": "Maria Santos",
    "idade": 22,
    "curso": "ADS",
    "notas": [9, 9, 10],
    "endereco": { "cidade": "Niterói", "estado": "RJ" }
  },
  {
    "nome": "Daniel Tozato",
    "idade": 20,
    "curso": "Engenharia de Software",
    "notas": [7, 7, 7],
    "endereco": { "cidade": "Maricá", "estado": "RJ" }
  },
  {
    "nome": "Ana Oliveira",
    "idade": 25,
    "curso": "Design",
    "notas": [8, 8, 9],
    "endereco": { "cidade": "Maricá", "estado": "RJ" }
  },
  {
    "nome": "Lucas Almeida",
    "idade": 21,
    "curso": "ADS",
    "notas": [5, 6, 7],
    "endereco": { "cidade": "Rio de Janeiro", "estado": "RJ" }
  }
])

![Print da inserção com sucesso](prints/print_insercao.png)

---

## 3. Consultas Solicitadas

### 1. Buscar todos os alunos
**Comando:**
db.alunos.find()

![Print da Questão 1](prints/q1_parte1.png)
![Print da Questão 1](prints/q1_parte2.png)
![Print da Questão 1](prints/q1_parte3.png)
![Print da Questão 1](prints/q1_parte4.png)

### 2. Buscar alunos do curso "ADS"
**Comando:**
db.alunos.find({ "curso": "ADS" })

![Print da Questão 2](prints/q2_parte1.png)
![Print da Questão 2](prints/q2_parte2.png)

### 3. Buscar alunos com idade maior que 21
**Comando:**
db.alunos.find({ "idade": { $gt: 21 } })

![Print da Questão 3](prints/q3_parte1.png)
![Print da Questão 3](prints/q3_parte2.png)

### 4. Atualizar a idade de um aluno
**Comando:**
db.alunos.updateOne(
  { "nome": "João Silva" },
  { $set: { "idade": 21 } }
)

![Print da Questão 4](prints/q4.png)

### 5. Adicionar uma nova nota a um aluno
**Comando:**
db.alunos.updateOne(
  { "nome": "Ana Oliveira" },
  { $push: { "notas": 10 } }
)

![Print da Questão 5](prints/q5.png)

### 6. Remover um aluno
**Comando:**
db.alunos.deleteOne({ "nome": "Ana Oliveira" })

![Print da Questão 6](prints/q6.png)

### 7. Média de notas por aluno
**Comando:**
db.alunos.aggregate([
  {
    $project: {
      nome: 1,
      media: { $avg: "$notas" }
    }
  }
])

![Print da Questão 7](prints/q7_parte1.png)
![Print da Questão 7](prints/q7_parte2.png)

### 8. Quantidade de alunos por curso
**Comando:**
db.alunos.aggregate([
  {
    $group: {
      _id: "$curso",
      quantidade: { $sum: 1 }
    }
  }
])

![Print da Questão 8](prints/q8.png)