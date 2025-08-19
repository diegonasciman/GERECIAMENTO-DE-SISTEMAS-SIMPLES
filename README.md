# GERECIAMENTO-DE-SISTEMAS-SIMPLES
// README.md
# 📌 To-Do List API

Um sistema simples de gerenciamento de tarefas (CRUD) desenvolvido com Node.js, Express e SQLite.

## 🚀 Funcionalidades
- Criar tarefas
- Listar todas as tarefas
- Buscar tarefa por ID
- Atualizar tarefas
- Deletar tarefas

## 🛠 Tecnologias
- Node.js
- Express
- SQLite

## 📂 Estrutura do Projeto
```
todo-list-api/
 ├── src/
 │   ├── controllers/
 │   │   └── taskController.js
 │   ├── models/
 │   │   └── taskModel.js
 │   ├── routes/
 │   │   └── taskRoutes.js
 │   ├── app.js
 │   └── database.js
 ├── package.json
 └── README.md
```

## ▶️ Como Executar
1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/todo-list-api.git
   ```
2. Entre na pasta do projeto:
   ```bash
   cd todo-list-api
   ```
3. Instale as dependências:
   ```bash
   npm install
   ```
4. Inicie o servidor:
   ```bash
   node app.js
   ```
5. Teste os endpoints usando Postman ou Insomnia.

## 🔹 Observações
- Status da tarefa: 0 = pendente, 1 = concluída.
- Para cada endpoint, envie os dados em JSON conforme necessário.

---

📌 **Dica**: personalize o README adicionando prints das requisições ou GIFs de funcionamento para deixar seu portfólio ainda mais atrativo no GitHub.
