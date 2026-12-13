# Oopu – Digital Wardrobe Management

A full-stack digital wardrobe management application that helps users organize their clothing collection, discover outfit combinations, and plan what to wear.

Oopu brings your wardrobe into one place, making it easier to manage clothing items and make everyday outfit decisions.

##  Features

- **User Authentication:** Secure user registration and login.
- **Digital Wardrobe:** Upload, organize, and manage clothing items.
- **Clothing Categorization:** Organize clothes based on type, category, color, pattern, season, and formality.
- **Outfit Suggestions:** Get outfit recommendations based on clothing attributes and compatibility rules.
- **Outfit Planner:** Plan and organize outfits using a weekly calendar.
- **Cloud Image Storage:** Store clothing images using Cloudinary.

##  Tech Stack

| Technology | Purpose |
|---|---|
| React (Vite) | Frontend |
| Tailwind CSS | Styling |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | Database modelling |
| JWT | Authentication |
| Cloudinary | Image storage |

##  Project Structure

```text
Oopu/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── server.js
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── api/
│       ├── components/
│       ├── context/
│       ├── hooks/
│       ├── pages/
│       └── utils/
│
├── .gitignore
└── README.md
```

##  Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database
- Cloudinary account

### 1. Clone the repository

```bash
git clone https://github.com/YaisanaL/Oopu.git
cd Oopu
```

### 2. Setup the backend

```bash
cd backend
npm install
```

Configure your backend environment variables in a `.env` file using the credentials and configuration required by the application.

Start the backend:

```bash
npm run dev
```

### 3. Setup the frontend

Open another terminal:

```bash
cd frontend
npm install
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

##  Environment Variables

The backend requires environment configuration for services such as MongoDB, JWT authentication, and Cloudinary.

Create a `.env` file inside the backend directory and configure the variables required by the application.

**Never commit your `.env` file or expose API keys and database credentials.**

##  Future Improvements

- Weather-based outfit recommendations.
- More advanced outfit personalization.
- Improved wardrobe analytics.
- Additional outfit planning features.

##  Author

**Yaisana Lairenlakpam**

Computer Science Engineering Student

[GitHub](https://github.com/YaisanaL)

---

*Oopu – Your wardrobe, organized.*
