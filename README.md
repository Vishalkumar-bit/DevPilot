# 🚀 DevPilot — AI-Powered GitHub Repository Assistant

**Understand your codebase. Ask questions. Get intelligent answers.**

DevPilot is an AI-powered developer assistant that helps developers understand their GitHub repositories through natural language conversations.

Instead of manually searching through hundreds of files, developers can connect their GitHub repositories and ask questions about their code. DevPilot uses **Retrieval-Augmented Generation (RAG)** to find relevant source code and generate context-aware answers.

> 🚧 Project Status: Under Development

---

## 💡 The Problem

Understanding an unfamiliar codebase can be difficult and time-consuming.

Developers often spend hours:
- Searching for specific functions and classes.
- Understanding complex project structures.
- Finding where a particular feature is implemented.
- Tracing API calls and business logic.
- Understanding how different files interact.

**DevPilot aims to make this process faster using AI.**

## ✨ Key Features

- 🔐 **GitHub Authentication** – Sign in securely using your GitHub account.
- 📂 **Repository Integration** – Connect and select your GitHub repositories.
- 🧠 **Codebase Understanding** – Process and understand repository source code.
- 🔍 **Semantic Code Search** – Find relevant code based on the meaning of a question.
- 🤖 **AI-Powered Chat** – Ask questions about your codebase in natural language.
- 📚 **Context-Aware Answers** – Generate answers using relevant repository code.
- 📌 **Source References** – Identify the files and code sections used in answers.
- ⚡ **Streaming Responses** – Receive AI responses in real time.

*Features will be implemented and enabled progressively during development.*

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Java 17, Spring Boot |
| Security | Spring Security, GitHub OAuth2 |
| Database | PostgreSQL |
| Vector Database | PGVector |
| AI Framework | Spring AI |
| LLM | OpenAI API |
| Integration | GitHub REST API |
| Communication | REST APIs, Server-Sent Events |
| DevOps | Docker, Docker Compose |
| API Documentation | Swagger / OpenAPI |

## 🏗️ How DevPilot Works

DevPilot follows a Retrieval-Augmented Generation (RAG) architecture.

1. **Connect GitHub:** The developer authenticates and selects a repository.
2. **Fetch Source Code:** DevPilot retrieves supported repository files.
3. **Code Chunking:** Source code is divided into smaller meaningful sections.
4. **Generate Embeddings:** AI converts code chunks into numerical vector representations.
5. **Store Vectors:** Embeddings are stored in PostgreSQL using PGVector.
6. **Ask Questions:** The developer asks a question about the repository.
7. **Retrieve Context:** DevPilot searches for the most relevant code chunks.
8. **Generate Answers:** The retrieved code is passed to the LLM to generate a context-aware response.

## 🧠 Architecture

```text
             Developer
                 |
                 v
           React Frontend
                 |
                 v
          Spring Boot API
                 |
          +------+------+
          |             |
          v             v
       GitHub       PostgreSQL
          |          + PGVector
          v             ^
     Source Code        |
          |             |
          v             |
     Code Chunking      |
          |             |
          v             |
      Embeddings -------+
                        |
                 Vector Search
                        |
                        v
                 Relevant Context
                        |
                        v
                   OpenAI LLM
                        |
                        v
                  AI Response
                        |
                        v
                  React Chat UI
```

## 📁 Project Structure

```text
DevPilot/
│
├── backend/
│   └── Spring Boot application
│
├── frontend/
│   └── React application
│
├── docker/
│
├── docker-compose.yml
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Java 17
- Maven
- Node.js and npm
- Docker Desktop
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Vishalkumar-bit/DevPilot.git

cd DevPilot
```

### 2. Start PostgreSQL

```bash
docker compose up -d
```

### 3. Start the Backend

```bash
cd backend

mvn spring-boot:run
```

### 4. Start the Frontend

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

Open the local URL displayed by Vite in your browser.

*Note: Complete database, OAuth, and AI configuration will be documented as those modules become available.*

## 🔮 Future Enhancements

- Incremental repository indexing.
- GitHub webhook integration.
- Intelligent code navigation.
- Multi-repository support.
- Advanced code analysis.
- AI-powered bug detection.
- Repository architecture explanations.
- Improved retrieval and ranking strategies.

## 🎯 Project Goals

The goal of DevPilot is to explore and implement practical concepts in:

- Full-Stack Application Development
- Java and Spring Boot Architecture
- OAuth2 Authentication
- Retrieval-Augmented Generation (RAG)
- Vector Search and Embeddings
- Large Language Model Integration
- API Design and System Architecture
- Docker and Application Deployment

## 👨‍💻 Author

**Vishal Kumar**

Java Full Stack Developer | Backend Engineering | GenAI Enthusiast

- GitHub: [Vishalkumar-bit](https://github.com/Vishalkumar-bit)
- LinkedIn: [Add your LinkedIn profile]

---

⭐ If you find this project interesting, consider giving it a star!

**Built with curiosity, Java, and AI.**
