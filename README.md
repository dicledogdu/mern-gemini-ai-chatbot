# mern-gemini-ai-chatbot

A full-stack AI chatbot application built with the MERN stack (MongoDB, Express, React, Node.js) and integrated with Google's Gemini 2.5 Flash model.

## 🚀 Features

- **AI Integration**: Powered by Google Gemini 2.5 Flash for intelligent responses.
- **MERN Stack**: Robust architecture using MongoDB, Express.js, React, and Node.js.
- **Authentication**: Secure user login and signup using JWT and HTTP-only cookies.
- **Chat History**: Users can save, view, and delete their conversation history.
- **Modern UI**: Stylish and responsive design using Material UI (MUI).
- **Security**: Environment variables protected and API rate limiting considerations.

## 🛠️ Tech Stack

- **Frontend**: React (Vite), TypeScript, Material UI, Axios, React Hot Toast.
- **Backend**: Node.js, Express, TypeScript, Mongoose.
- **Database**: MongoDB Atlas.
- **AI Backend**: Google Generative AI SDK (Gemini API).

## 📋 Prerequisites

- Node.js installed.
- MongoDB Atlas account and connection string.
- Google AI Studio API Key ([Get it here](https://aistudio.google.com/)).

## ⚙️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/dicledogdu/mern-gemini-ai-chatbot.git
   cd mern-gemini-ai-chatbot
   ```

2. **Backend Configuration**:
   - Go to the backend folder: `cd backend`
   - Install dependencies: `npm install`
   - Create a `.env` file based on `.env.example` and add your credentials:
     ```env
     MONGODB_URL=your_mongodb_url
     GEMINI_API_KEY=your_api_key
     JWT_SECRET=your_secret
     COOKIE_SECRET=your_secret
     PORT=5000
     ```
   - Build and start: `npm run dev`

3. **Frontend Configuration**:
   - Go to the frontend folder: `cd ../frontend`
   - Install dependencies: `npm install`
   - Start the development server: `npm run dev`

## 📸 Screenshots

- **Home Page**: Dynamic typing animation and project overview.
- **Auth**: Secure Login/Signup forms.
- **Chat**: Interactive interface with Gemini 2.5 Flash.

## 🛡️ Security Note

The `.env` file is included in `.gitignore` to prevent sensitive information (API keys, DB credentials) from being pushed to GitHub. Always use your own keys when deploying.

## 👤 Author

**Sevval Dicle Dogdu**
- GitHub: [@dicledogdu](https://github.com/dicledogdu)

---
*Built with love and Gemini 2.5 Flash.*
