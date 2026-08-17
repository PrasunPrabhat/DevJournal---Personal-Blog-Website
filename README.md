# Personal Blog Website

> A modern full-stack personal blog platform built to share technical knowledge, development experiences, projects, and personal insights.

## 🚧 Project Status

**Status:** 🚧 In Development

This project is actively being developed. The README will be updated continuously as new features, technologies, architecture decisions, and improvements are added.

---

## 📌 About The Project

This is a full-stack personal blog application designed to provide a complete platform for:

* Writing and publishing blog posts
* Organizing posts using categories and tags
* Reading and discovering technical content
* User authentication and authorization
* Managing blog content through an admin dashboard
* Uploading and managing images
* Interacting with posts through comments, likes, etc.
* Providing a responsive and modern user experience

The project is also being developed as a **production-oriented full-stack application** to demonstrate modern frontend and backend development practices.

---

<!-- ## ✨ Planned Features

### 👤 User Features

* [ ] User registration
* [ ] User login/logout
* [ ] User profile
* [ ] Profile image
* [ ] Read blog posts
* [ ] Search blogs
* [ ] Filter blogs by category
* [ ] Filter blogs by tags
* [ ] Like posts
* [ ] Comment on posts
* [ ] Manage personal comments

### ✍️ Blog Features

* [ ] Create blog posts
* [ ] Edit blog posts
* [ ] Delete blog posts
* [ ] Publish/unpublish posts
* [ ] Draft posts
* [ ] Blog categories
* [ ] Blog tags
* [ ] Featured posts
* [ ] Featured images
* [ ] Rich-text/Markdown content
* [ ] Reading time
* [ ] View count
* [ ] Related posts

### 🛠️ Admin Features

* [ ] Admin authentication
* [ ] Dashboard
* [ ] Blog management
* [ ] User management
* [ ] Comment moderation
* [ ] Category management
* [ ] Tag management
* [ ] Analytics/statistics

### 🎨 UI/UX

* [ ] Responsive design
* [ ] Mobile-friendly interface
* [ ] Dark/Light mode
* [ ] Modern navigation
* [ ] Loading states
* [ ] Error states
* [ ] Empty states
* [ ] Toast notifications
* [ ] Accessible UI

### 🔍 SEO

* [ ] Dynamic page metadata
* [ ] Open Graph metadata
* [ ] Twitter/X cards
* [ ] Canonical URLs
* [ ] Sitemap
* [ ] Robots.txt
* [ ] Structured data
* [ ] SEO-friendly URLs

--- -->

## 🧑‍💻 Technology Stack

### Frontend

* **React.js** — UI development
* **TypeScript** — Static type checking
* **Tailwind CSS v4** — Styling and responsive design
* **shadcn/ui** — Reusable UI components

### Code Quality & Developer Experience

* **Prettier** — Code formatting
* **ESLint** — Code quality and linting
* **Git** — Version control
* **GitHub** — Repository and collaboration

### Backend

> Backend technologies will be documented as the backend is implemented.

Planned:

* Node.js
* TypeScript
* Express.js
* REST API

### Database

> Database technologies will be documented when database integration is implemented.

Planned:

* MongoDB
* Mongoose

### Authentication & Security

Planned:

* Authentication
* Authorization
* Password hashing
* Protected routes
* Input validation
* API security

### Storage

Planned:

* Image/file storage
* Cloud storage integration

---

## 🏗️ Project Architecture

The application will follow a full-stack architecture:

```text
┌───────────────────────────────────────────┐
│                  CLIENT                    │
│                                           │
│  React + TypeScript                       │
│  Tailwind CSS v4                          │
│  shadcn/ui                                │
│                                           │
└───────────────────┬───────────────────────┘
                    │
                    │ HTTP / API
                    ▼
┌───────────────────────────────────────────┐
│                 BACKEND                   │
│                                           │
│  Node.js + TypeScript                     │
│  Express.js                               │
│  REST API                                 │
│                                           │
└───────────────────┬───────────────────────┘
                    │
                    ▼
┌───────────────────────────────────────────┐
│                 DATABASE                  │
│                                           │
│  MongoDB                                  │
│  Mongoose                                 │
│                                           │
└───────────────────────────────────────────┘
```

The architecture will evolve as the project grows.

---

## 📁 Project Structure

> The structure below is a starting point and will be updated as the application architecture evolves.

```text
personal-blog-website/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── services/
│   │   ├── types/
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   └── server.ts
│   │
│   ├── package.json
│   └── ...
│
├── .gitignore
├── README.md
└── ...
```

> **Note:** The actual structure may differ as development progresses.

---

## 🚀 Getting Started

### Prerequisites

Make sure the following are installed on your system:

* Node.js
* npm
* Git

Additional prerequisites will be added as backend and database development begins.

---

### Clone the Repository

```bash
git clone <repository-url>
```

Navigate into the project:

```bash
cd personal-blog-website
```

---

### Install Dependencies

Frontend:

```bash
cd frontend
npm install
```

Backend:

```bash
cd backend
npm install
```

> Setup instructions will be updated as the project architecture is finalized.

---

## 🔐 Environment Variables

Environment variables will be used for configuration and sensitive information.

Example:

```env
# Application
NODE_ENV=development
PORT=5000

# Database
DATABASE_URL=

# Authentication
AUTH_SECRET=

# Storage
STORAGE_URL=
STORAGE_API_KEY=
```

**Never commit `.env` files or other secrets to the repository.**

A `.env.example` file will be maintained as the project develops.

---

## 🧪 Testing

Testing infrastructure will be added during development.

Planned testing areas include:

* Unit testing
* Component testing
* API testing
* Integration testing
* End-to-end testing

Testing tools will be documented once integrated.

---

## 🔒 Security

Security will be considered throughout the development of the application.

Planned security measures include:

* Password hashing
* Authentication
* Authorization
* Input validation
* Request validation
* Protected API endpoints
* Secure environment variables
* CORS configuration
* Rate limiting
* Secure HTTP headers
* File upload validation
* Protection against common web vulnerabilities

---

## 📈 Future Improvements

The project may eventually include:

* Advanced search
* Full-text search
* Personalized recommendations
* Reading history
* Bookmarks
* Newsletter subscription
* Email notifications
* Analytics dashboard
* Social sharing
* RSS feed
* Progressive Web App capabilities
* Performance optimization
* Caching
* Automated CI/CD

These features are subject to change as the project evolves.

---

## 🗺️ Development Roadmap

### Phase 1 — Project Foundation

* [x] Initialize project
* [x] Configure React
* [x] Configure TypeScript
* [x] Configure Tailwind CSS v4
* [x] Configure shadcn/ui
* [x] Configure Prettier
* [x] Configure ESLint
* [x] Establish project architecture

<!-- ### Phase 2 — Frontend

* [ ] Build application layout
* [ ] Build navigation
* [ ] Build home page
* [ ] Build blog listing
* [ ] Build blog details
* [ ] Build categories
* [ ] Build search
* [ ] Build responsive UI -->

<!-- ### Phase 3 — Backend

* [ ] Initialize Node.js backend
* [ ] Configure Express.js
* [ ] Create REST API
* [ ] Add error handling
* [ ] Add request validation
* [ ] Connect database -->

<!-- ### Phase 4 — Database

* [ ] Design database schema
* [ ] Create user model
* [ ] Create blog model
* [ ] Create category model
* [ ] Create tag model
* [ ] Create comment model -->

<!-- ### Phase 5 — Authentication

* [ ] Registration
* [ ] Login
* [ ] Logout
* [ ] Authentication
* [ ] Authorization
* [ ] Protected routes
* [ ] Role-based access control -->

<!-- ### Phase 6 — Blog Management

* [ ] Create blog
* [ ] Edit blog
* [ ] Delete blog
* [ ] Draft system
* [ ] Publishing system
* [ ] Image uploads -->

<!-- ### Phase 7 — Production

* [ ] Testing
* [ ] Security review
* [ ] Performance optimization
* [ ] SEO
* [ ] Deployment
* [ ] CI/CD
* [ ] Production monitoring

--- -->

<!-- ## 📸 Screenshots

Screenshots will be added as the UI is completed. -->

<!-- ### Home Page

> Coming soon.

### Blog Page

> Coming soon.

### Admin Dashboard

> Coming soon. -->

---

## 📚 Documentation

Detailed documentation will be added as the application grows.

Planned documentation:

* [ ] Frontend architecture
* [ ] Backend architecture
* [ ] Database schema
* [ ] API documentation
* [ ] Authentication flow
* [ ] Authorization model
* [ ] Component documentation
* [ ] Environment configuration
* [ ] Deployment guide
* [ ] Security documentation

---

## 🤝 Contributing

This project is primarily developed as a personal project.

Development conventions, contribution guidelines, and coding standards will be documented if the project becomes open for external contributions.

---

## 📄 License

License information will be added once the licensing model is finalized.

---

## 👨‍💻 Author

**Prasun Prabhat**

Computer Science & Engineering

---

## ⭐ Project

A continuously evolving full-stack personal blog application built with modern web technologies.

> **Built with React, TypeScript, Tailwind CSS, shadcn/ui, and a modern JavaScript/TypeScript backend.**
