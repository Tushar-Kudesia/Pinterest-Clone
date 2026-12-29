# 📌 Pinterest-Inspired Image Sharing App

**A MERN web app for sharing and discovering images, with machine learning through TensorFlow.js.**

## 📖 Overview

This project is inspired by Pinterest. It gives users a place to share images and browse what others have posted, and it was built to explore how machine learning can fit into a full-stack web application.

## ✨ Features

- 📤 Upload and share images
- 🖼️ Browse and discover images
- 🤖 Machine learning with TensorFlow.js

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Machine learning | TensorFlow.js |

## 🏗️ Architecture

```mermaid
flowchart LR
    U[User] --> UI[React App]
    UI -- REST API --> S[Node.js + Express]
    S --> DB[(MongoDB)]
```

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (local or Atlas)

### Installation

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

cd server
npm install

cd ../client
npm install
```

### Environment variables

Create a `.env` file in `server/`:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

### Run

```bash
# Terminal 1
cd server
npm start

# Terminal 2
cd client
npm start
```

## 🖼️ Screenshots

_Add screenshots of the home feed and upload screen._

## 🔮 Future Improvements

- Personalised image recommendations
- Automatic tagging and visual search
- Boards for saving and organising images

## 👤 Author

**Tushar** · [GitHub](https://github.com/your-username)
