https://github.com/user-attachments/assets/370e293c-3f74-45f3-bc13-4d894d006065

# RAG Chatbot React JS - Fast API - Langchain

A sophisticated Retrieval-Augmented Generation (RAG) chatbot designed for StyleThread, a premium clothing store. This application combines a React frontend with a FastAPI backend to provide an intelligent fashion assistant that helps customers discover products, get styling advice, and answer questions about the store's collection.

## 🚀 Features

- **Intelligent Product Recommendations**: AI-powered chatbot that understands customer queries about clothing items, sizes, fabrics, and prices
- **Contextual Conversations**: Maintains conversation history for personalized, coherent interactions
- **Real-time Responses**: Fast, responsive chat interface with typing indicators and smooth animations
- **Comprehensive Product Database**: Detailed information about women's and men's fashion collections
- **Styling Tips & Care Instructions**: Provides fashion advice and garment care guidance
- **Shipping & Returns Information**: Answers questions about delivery, returns, and payment options

## 🛠 Tech Stack

### Backend
- **FastAPI**: High-performance web framework for building APIs
- **LangChain**: Framework for developing applications powered by language models
- **ChromaDB**: Vector database for efficient similarity search
- **Ollama**: Local LLM inference with Llama 3 model
- **Python**: Core programming language

### Frontend
- **React**: Modern JavaScript library for building user interfaces
- **Create React App**: Build setup and development server
- **CSS-in-JS**: Styled components for responsive design

## 📋 Prerequisites

Before running this application, ensure you have the following installed:

- **Python 3.8+**
- **Node.js 16+** and **npm**
- **Ollama** with Llama 3 model: `ollama pull llama3`
- **Ollama embeddings model**: `ollama pull nomic-embed-text`

## 🔧 Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd rag-chatbot
```

### 2. Backend Setup
```bash
cd backend
pip install -r requirements.txt
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
```

## 🚀 Usage

### Starting the Application

1. **Start the Backend Server**:
   ```bash
   cd backend
   python main.py
   ```
   The API will be available at `http://localhost:8000`

2. **Start the Frontend**:
   ```bash
   cd frontend
   npm start
   ```
   The React app will open at `http://localhost:3000`

### Using the Chatbot

- Open your browser and navigate to `http://localhost:3000`
- Start chatting with the fashion assistant about StyleThread's products
- Ask questions about specific items, sizing, pricing, or styling tips
- The chatbot maintains conversation context for natural interactions

## 🔄 Workflow

### RAG Pipeline Overview

1. **Knowledge Base Creation**: At startup, the application processes the store's product information and creates vector embeddings using Ollama's nomic-embed-text model

2. **User Query Processing**: When a user sends a message, the system:
   - Embeds the query using the same embedding model
   - Searches the vector database for the most relevant product information
   - Retrieves top-4 most similar chunks of knowledge

3. **Context Injection**: The retrieved context is combined with conversation history and injected into the prompt

4. **Response Generation**: The enhanced prompt is sent to Llama 3 for generating a helpful, context-aware response

5. **Response Delivery**: The AI-generated response is returned to the frontend and displayed in the chat interface

### Data Flow
```
User Message → Embedding → Vector Search → Context Retrieval → Prompt Enhancement → LLM Generation → Response
```

## 📡 API Endpoints

### POST `/chat`
Main chat endpoint for sending messages and receiving responses.

**Request Body:**
```json
{
  "message": "What dresses do you have in blue?",
  "history": [
    {
      "role": "user",
      "content": "Hello"
    },
    {
      "role": "assistant", 
      "content": "Hi! Welcome to StyleThread..."
    }
  ]
}
```

**Response:**
```json
{
  "response": "We have a beautiful Floral Summer Dress in Sky Blue..."
}
```

### GET `/health`
Health check endpoint to verify the API status.

**Response:**
```json
{
  "status": "ok",
  "model": "llama3",
  "store": "StyleThread"
}
```

## 🎨 Customization

### Modifying the Knowledge Base
Edit the `STORE_KNOWLEDGE` variable in `backend/main.py` to update product information, add new items, or change store details.

### Adjusting AI Behavior
- Modify `SYSTEM_PROMPT` in `backend/main.py` to change the assistant's personality
- Adjust temperature and context window in the Ollama configuration
- Tune the number of retrieved chunks (`search_kwargs={"k": 4}`)

### Styling the Frontend
The React app uses inline styles in `App.js`. Customize colors, fonts, and layout by modifying the `styles` object.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with [FastAPI](https://fastapi.tiangolo.com/) and [React](https://reactjs.org/)
- Powered by [LangChain](https://www.langchain.com/) and [Ollama](https://ollama.ai/)
- Vector search enabled by [ChromaDB](https://www.trychroma.com/)</content>
<parameter name="filePath">/home/strategisthub/Documents/RAG/README.md
