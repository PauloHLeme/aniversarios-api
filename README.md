# API de Gerenciamento de Aniversários

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/ "Fast API")
[![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)](https://www.python.org/ "Python")
[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/ "Docker")

## 🎯 Objetivo do Projeto

Este projeto é uma API desenvolvida para gerenciar informações de amigos e familiares, com o objetivo de auxiliar na criação de mensagens de aniversário personalizadas. Ele armazena dados como preferências, hobbies, nível de relacionamento e contexto de presentes, servindo como backend para aplicações de automação de mensagens ou assistentes pessoais.

Esta API funciona em parceria com o projeto encontrado no repositório [https://github.com/PauloHLeme/desafio-de-projeto-etl-com-python.git](https://github.com/PauloHLeme/desafio-de-projeto-etl-com-python.git)

## 💻 Como Executar o Projeto

Existem duas maneiras de executar esta API em sua máquina local. A primeira, utilizando Docker, é a mais recomendada pela simplicidade. A segunda é através de um ambiente Python local.

### Passo 0: Clone o Repositório

Independentemente do método escolhido, o primeiro passo é clonar este repositório:
```bash
git clone https://github.com/SEU-USUARIO/aniversarios-api.git
cd aniversarios-api
```
> **Atenção:** Lembre-se de substituir `SEU-USUARIO` pelo seu nome de usuário do GitHub.

---

### ✅ Método 1: Com Docker (Recomendado)

Este método é ideal se você já tem o Docker instalado, pois ele cuida de todo o ambiente para você.

1.  **Pré-requisito:** Ter o Docker e o Docker Compose instalados em sua máquina.

2.  **Execute o comando:** Na raiz do projeto, execute o seguinte comando para construir a imagem e iniciar o contêiner:
    ```bash
    docker compose up
    ```

Pronto! O servidor da API já estará rodando.

---

### ✅ Método 2: Ambiente Python Local (Sem Docker)

Se você não possui o Docker, pode executar a API diretamente com Python.

1.  **Pré-requisito:** Ter o Python 3 instalado.

2.  **Crie um ambiente virtual (Opcional, mas recomendado):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # No Windows: venv\Scripts\activate
    ```

3.  **Instale as dependências:** Utilize o `pip` para instalar as bibliotecas necessárias que estão no arquivo `requirements.txt`.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Inicie a API:** Use o `uvicorn` para carregar o servidor. A flag `--reload` faz com que o servidor reinicie automaticamente a cada alteração no código.
    ```bash
    uvicorn app:app --reload
    ```

---

### 🚀 Acessando a API

Após iniciar o servidor por qualquer um dos métodos, a API estará disponível em sua máquina. Você pode acessar a documentação interativa (Swagger UI) através do seguinte link no seu navegador:

**http://127.0.0.1:8000/docs**

Lá, você poderá ver todos os *endpoints* disponíveis e testá-los diretamente.

## 📦 Endpoints da API

A API simula as operações básicas de um CRUD (Create, Read, Update, Delete) para usuários:

*   `GET /users`: Retorna uma lista de todos os usuários.
*   `GET /users/{user_id}`: Retorna os detalhes de um usuário específico.
*   `POST /users`: Cria um novo usuário.
*   `PUT /users/{user_id}`: Atualiza os dados de um usuário existente.
*   `DELETE /users/{user_id}`: Remove um usuário.

## 📄 Dados

Os dados dos usuários são armazenados no arquivo `data.json`. Você pode modificar este arquivo para adicionar, editar ou remover usuários conforme sua necessidade para os testes.

---

Feito com ❤️ por um dev para outros devs!
