# Confundo

### Create fictional conversations. Bring your ideas to life.

Confundo is a multi-platform fictional chat generator that lets you create, customize, preview, and export realistic-looking conversation screenshots inspired by popular messaging platforms.

**[Live Demo](https://confundo.vercel.app)**

---

## Overview

Confundo provides an interactive workspace for creating fictional conversations. Customize participants, write messages, adjust timestamps, select chat appearances, and preview the result before exporting it as an image.

The application uses programmatic image rendering rather than AI-generated screenshots, giving users direct control over the content and appearance of their conversations.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ad070053-37c2-42f5-8b7a-136788d177e9" />
<img width="1920" height="1080" alt="{124C4237-E703-4A0E-8A61-977DC21765A0}" src="https://github.com/user-attachments/assets/618ea7b1-c343-4ba2-8473-d91217398ccc" />


## Features

- **Multiple Chat Platforms:** Generate conversations inspired by WhatsApp, Instagram DMs, and ChatGPT.
- **Message Management:** Add, edit, and remove individual messages.
- **Custom Participants:** Personalize participant names, profile photos, and status information.
- **Conversation Customization:** Configure conversation titles, appearance, and timestamps.
- **Live Preview:** See changes reflected in the conversation preview.
- **Image Export:** Export generated conversations as images.
- **Example Gallery:** Browse fictional conversations for inspiration.
- **User Accounts:** Account-based access and authentication.

## Supported Platforms

| Platform | Description |
|---|---|
| WhatsApp | WhatsApp-inspired messaging conversations |
| Instagram | Instagram DM-inspired conversations |
| ChatGPT | ChatGPT-inspired conversation layouts |

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Image Rendering | Pillow |
| Database Migrations | Alembic |
| Containerization | Docker |
| Frontend Deployment | Vercel |

## Architecture

Confundo follows a client-server architecture with separate frontend and backend components.

```text
                 CONFUNDO
                     |
          +----------+----------+
          |                     |
       CLIENT                 SERVER
          |                     |
    React + Vite             FastAPI
          |                     |
    User Interface           Routers
          |                     |
    Chat Editor              Services
          |                     |
    Live Preview             Repositories
          |                     |
          |                  Database
          |                     |
          |                  Renderers
          |                     |
          +----------+----------+
                     |
              Generated Images
```

The frontend manages the user interface and conversation editing, while the backend handles API operations, data management, and platform-specific image rendering.

## Project Structure

```text
Confundo/
│
├── client/                 # React frontend
│   ├── src/
│   ├── public/
│   ├── index.html
│   ├── tailwind.config.js
│   ├── vite.config.js
│   └── vercel.json
│
├── server/                 # Python backend
│   ├── migrations/
│   ├── renderers/
│   │   ├── chatgpt.py
│   │   ├── instagram.py
│   │   └── whatsapp.py
│   │
│   ├── repositories/
│   ├── routers/
│   ├── schemas/
│   ├── services/
│   ├── static/
│   └── storage/
│
├── tests/                  # Test suite
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
├── alembic.ini
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- Python
- Git

### 1. Clone the repository

```bash
git clone https://github.com/vedikaudgir/Confundo.git
cd Confundo
```

### 2. Set up the frontend

```bash
cd client
npm install
npm run dev
```

### 3. Set up the backend

Open a separate terminal in the project root.

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables and database settings, then start the backend using the project's configured application entry point.

## Deployment

- **Frontend:** Deployed on Vercel.
- **Backend:** Docker-supported deployment.

Visit the application:

**https://confundo.vercel.app**

## Disclaimer

Confundo generates fictional conversations for creative, educational, and entertainment purposes.

Generated screenshots are synthetic and should not be misrepresented as genuine communication records.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Commit and push your changes.
5. Submit a pull request.

---

**Confundo** — Built with code, creativity, and a little imagination.
