# Dishly 🍽️

A modern, full-stack recipe management application built with React Router. Organize your recipes, manage your pantry, plan meals, and generate grocery lists all in one place.

---

## Features

- 🍳 **Recipe Management** – Create, edit, and organize your favorite recipes with ingredients and step-by-step instructions
- 🗂️ **Pantry Organization** – Organize pantry items into custom shelves for easy inventory management
- 📅 **Meal Planning** – Add recipes to your meal plan with quantity multipliers
- 🛒 **Smart Grocery Lists** – Automatically generate shopping lists from your meal plans while excluding pantry items you already have
- 🔐 **Secure Authentication** – Magic link authentication system for seamless login
- 📸 **Recipe Images** – Upload and store images for your recipes
- 📱 **Responsive Design** – Beautiful, modern UI optimized for desktop and mobile
- ⚡ **Fast Performance** – Server-side rendering with React Router for an optimal user experience

---

## Tech Stack

### Frontend
- React 18
- React Router 7
- TypeScript

### Styling
- Tailwind CSS

### Backend
- React Router (Full-Stack)

### Database
- PostgreSQL
- Prisma ORM

### Authentication
- Magic Link Email Authentication

### File Storage
- Local file storage for recipe images

### Email Service
- Mailgun

### Testing
- Playwright for end-to-end testing

---

## Getting Started

### Prerequisites

Before running Dishly locally, make sure you have:

- Node.js 22.0.0 or higher
- PostgreSQL database
- Mailgun account (for email authentication)

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd dishly
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a \`.env\` file in the root directory:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/postgres?schema=public"
ORIGIN=http://localhost:3000
ENCRYPTION_SECRET_KEY=<your-encryption-secret-key>
AUTH_COOKIE_SECRET=<your-auth-cookie-secret>
MAILGUN_API_KEY=<your-mailgun-api-key>
MAILGUN_DOMAIN=<your-mailgun-domain>
MAGIC_LINK_SECRET=<your-magic-link-secret>
```

### 4. Set Up the Database

```bash
npx prisma db push
npx prisma db seed
```

### 5. Start the Development Server

```bash
npm run dev
```

Your application will be available at:

```txt
http://localhost:3000
```

---

## Usage

### 🍳 Recipe Management

- Create new recipes with ingredients, instructions, and cooking time
- Upload recipe images
- Search and filter recipes
- Edit existing recipes

### 🗂️ Pantry Management

- Create custom pantry shelves
- Add pantry items to shelves
- Search pantry inventory
- Delete shelves and items

### 📅 Meal Planning

- Add recipes to your meal plan
- Adjust serving quantities with multipliers
- View planned meals
- Clear meal plans anytime

### 🛒 Grocery Lists

- Automatically generate grocery lists from meal plans
- Exclude pantry items already available
- View which recipes use each ingredient
- Check off purchased items while shopping

---

## Building for Production

Create a production build:

```bash
npm run build
```

---

## Fly.io Deployment

Dishly is configured for deployment on Fly.io.

### Deploy to Fly.io

```bash
npm run deploy
```

---

## Testing

### Run End-to-End Tests

```bash
npm run test:e2e
```

### Run Tests with Interactive UI

```bash
npm run test:e2e:ui
```

---

## License

This project is licensed under the MIT License.

---

## Built With ❤️

Built with React Router and modern web technologies.
EOF