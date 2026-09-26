# 💻 Portfolio Frontend

A modern, responsive developer portfolio built with **React.js**, designed to showcase my skills, projects, education, and contact information through a clean developer-focused interface.

## 🚀 Features

* Modern responsive UI
* Developer/code-editor inspired design
* About Me section
* Skills and technologies
* Projects showcase
* Education section
* Contact section
* Smooth animations and transitions
* Responsive design for desktop, tablet, and mobile
* Reusable React components
* Backend API integration ready

## 🛠️ Technologies Used

* **React.js**
* **JavaScript**
* **HTML5**
* **CSS3**
* **Tailwind CSS**
* **Framer Motion**
* **Lucide React**
* **Vite**

## 📁 Project Structure

```text
frontend/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── data/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .gitignore
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/TejasS-5/portfolio-frontend.git
```

### 2. Open the project

```bash
cd portfolio-frontend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

The application will normally be available at:

```text
http://localhost:5173
```

## 🔧 Environment Variables

If the frontend communicates with a backend API, create a `.env` file:

```env
VITE_API_URL=http://localhost:5000
```

For production, replace the URL with your deployed backend API.

> **Note:** Vite environment variables exposed to the frontend must start with `VITE_`.

## 📦 Build for Production

Create a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

The production files will be generated inside:

```text
dist/
```

## 🌐 Deployment

The frontend can be deployed using platforms such as:

* Vercel
* Netlify
* GitHub Pages
* Nginx
* Other static hosting services

For a Vite project, the production build directory is:

```text
dist
```

## 🔗 Backend

This frontend can communicate with a separate **Flask REST API backend** for dynamic functionality such as contact forms, project data, or other API-based features.

Backend repository:

```text
https://github.com/TejasS-5/portfolio-backend
```

## 📸 Portfolio Sections

### About

Introduction and background information.

### Skills

Technologies and tools used in development.

### Projects

Selected projects demonstrating development and technical skills.

### Education

Academic background and qualifications.

### Contact

Allows visitors to get in touch.

## 👨‍💻 Author

**Tejas Vinod Sontakke**

Computer Science & Engineering Student

Interested in:

* Software Development
* Web Development
* Cybersecurity
* Data Management
* Artificial Intelligence

## 📄 License

This project is created for personal portfolio and educational purposes.

```

**One important correction:** if your actual GitHub repository name is different from `portfolio-frontend`, change the `git clone` URL and backend URL before pushing the README.
```
