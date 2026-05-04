# 👨‍🍳 AI Chef Assistant - Dockerized MERN Stack

Welcome to the AI Chef Assistant project! This is a full-stack containerized application utilizing React, Node.js/Express, MongoDB, and the OpenAI API.

## 🚀 How to Run the Project

This project is fully containerized and hosted on Docker Hub. You don't need to build the images locally; Docker Compose will pull everything automatically.

### 1. Prerequisites

- Docker and Docker Compose must be installed on your machine.

### 2. Environment Variables (.env) Setup

The AI Chef requires an OpenAI API key to process user requests and generate recipes.
For security reasons, the API key is not hardcoded. You must provide it locally:

1. Create a new file named `.env` in the same directory as the `docker-compose.yml` file.
2. Add your OpenAI API key to the file exactly like this:

   ```env
   OPENAI_API_KEY=your_actual_api_key_here

   ```

3. Start the Application
   Open your terminal in the directory containing the docker-compose.yml and .env files, and run the following command: docker-compose up -d

Docker will pull the Frontend, Backend, and Database images and link them together.

Frontend (UI): Accessible at http://localhost:5173

Backend (API): Running on http://localhost:2020

-The Role of the Database (MongoDB)
This project integrates a MongoDB database as a core component of its architecture for the following reasons:

Persistent Chat History: The database stores all interactions (messages) between the user and the AI Chef. If the user refreshes the page, closes the browser, or accidentally disconnects, their previous recipes and conversations are not lost.

Stateful User Experience: Upon loading the Frontend, it automatically fetches the chat history from the Backend (/api/chats route), providing a seamless and continuous cooking assistant experience.

To stop the containers and clean up the network, run: docker-compose down
