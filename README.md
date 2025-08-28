# Blogify

Blogify is a simple blogging platform built with Node.js and Express. It allows users to create, view, and comment on blog posts, with authentication and image upload support.

## Features

- User authentication (sign up, sign in)
- Create, edit, and delete blog posts
- Comment on blog posts
- Image uploads for blogs
- EJS templating for views

## Project Structure

```
app.js                # Main application file
package.json          # Project metadata and dependencies
middlewares/          # Custom middleware (authentication)
models/               # Mongoose models (blog, comment, user)
routes/               # Express route handlers
services/             # Service logic (authentication)
public/               # Static files (images, uploads)
views/                # EJS templates
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher recommended)
- MongoDB (local or Atlas)

### Installation

1. Clone the repository:
   ```powershell
   git clone <repo-url>
   cd blogify
   ```
2. Install dependencies:
   ```powershell
   npm install
   ```
3. Set up environment variables (create a `.env` file if needed):
   - `MONGODB_URI` - MongoDB connection string
   - `SESSION_SECRET` - Secret for session management

### Running the App

```powershell
npm start
```

The app will run on `http://localhost:3000` by default.

## Usage

- Visit `/signup` to create a new account
- Sign in at `/signin`
- Create new blogs, view existing ones, and add comments

## License

This project is licensed under the MIT License.
