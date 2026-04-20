# 🏨 HabnetRE-CMS

A modern virtual hotel CMS platform - A full-featured web application built with React + TypeScript frontend and Node.js + Express backend.

## 📋 Table of Contents

- [Features](#-features)
- [Technologies](#-technologies)
- [Requirements](#-requirements)
- [Installation](#-installation)
  - [Backend Installation](#backend-installation)
  - [Frontend Installation](#frontend-installation)
- [Configuration](#-configuration)
  - [Backend Environment Variables](#backend-environment-variables)
  - [Frontend Environment Variables](#frontend-environment-variables)
- [Database](#-database)
- [API Documentation](#-api-documentation)
- [Usage](#-usage)
- [Security](#-security)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🔐 Authentication & Security
- ✅ User registration and login
- ✅ JWT token-based authentication
- ✅ Password reset (via email)
- ✅ PIN code verification
- ✅ IP change detection and automatic logout
- ✅ Rate limiting and brute-force protection
- ✅ Cloudflare Turnstile CAPTCHA integration
- ✅ Ban/punishment system

### 👤 User Management
- ✅ User profile and settings
- ✅ Avatar and appearance management
- ✅ Online/offline status tracking
- ✅ User photos (camera system)
- ✅ Leaderboard
- ✅ Staff list

### 🎮 Game Integration
- ✅ SSO (Single Sign-On) game integration
- ✅ Iframe-based game loading
- ✅ Automatic retry mechanism
- ✅ Fullscreen mode support

### 📰 Content Management
- ✅ News system
- ✅ Documentation pages
- ✅ Rules, Privacy Policy, Terms of Service
- ✅ Cookie policy

### 💬 Support System
- ✅ Ticket system
- ✅ Admin panel integration
- ✅ User messaging

### 🌐 Multi-language Support
- ✅ Turkish and English language support
- ✅ Automatic language detection
- ✅ Language preference saving

### 🎨 User Interface
- ✅ Modern and responsive design
- ✅ Dark/Light theme support
- ✅ Tailwind CSS styling
- ✅ Toast notifications
- ✅ Loading states and skeleton screens
- ✅ Error boundaries

## 🛠 Technologies

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **React Router** - Page routing
- **Tailwind CSS** - CSS framework
- **i18next** - Multi-language support
- **Lucide React** - Icon library

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **MySQL2** - Database connection
- **JWT** - Token-based authentication
- **bcryptjs** - Password hashing
- **Nodemailer** - Email sending
- **Helmet** - Security headers
- **CORS** - Cross-origin resource sharing
- **express-rate-limit** - Rate limiting

## 📦 Requirements

- **Node.js** >= 18.x
- **npm** >= 9.x or **yarn** >= 1.x
- **MySQL** >= 8.0
- **Git**

## 🚀 Installation

### Backend Installation

1. **Clone the repository:**
```bash
git clone <repository-url>
cd İstanbulProject
```

2. **Navigate to the backend directory:**
```bash
cd backend
```

3. **Install dependencies:**
```bash
npm install
```

4. **Create environment variables file:**
```bash
cp .env.example .env
```

5. **Edit the `.env` file** and enter your actual values (see [Backend Environment Variables](#backend-environment-variables) section for details)

6. **Prepare the database:**
```sql
CREATE DATABASE net CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE net;
```

7. **Create required tables** (SQL files are in the `backend/sql/` folder):
```bash
# Connect to MySQL and run SQL files
mysql -u root -p net < sql/users.sql
mysql -u root -p net < sql/forgot_password.sql
mysql -u root -p net < sql/news.sql
mysql -u root -p net < sql/tickets.sql
# ... other SQL files
```

8. **Start the backend:**
```bash
# Development mode
npm run dev

# Production mode
npm start
```

The backend will run on `http://localhost:3001` by default.

### Frontend Installation

1. **Navigate to the project root directory** (exit from backend directory):
```bash
cd ..
```

2. **Install dependencies:**
```bash
npm install
```

3. **Create environment variables file:**
```bash
cp .env.example .env
```

4. **Edit the `.env` file** and enter your actual values (see [Frontend Environment Variables](#frontend-environment-variables) section for details)

5. **Start the frontend:**
```bash
# Development mode
npm run dev

# Production build
npm run build

# Production preview
npm run preview
```

The frontend will run on `http://localhost:5173` by default.

## ⚙️ Configuration

### Backend Environment Variables

Define the following variables in the `backend/.env` file:

```env
# Server Configuration
NODE_ENV=development
PORT=3001
KILL_PORT_ON_START=1

# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_database_password
DB_NAME=net
DB_PORT=3306

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d

# CORS Configuration
CORS_ENABLE=true
CORS_ORIGIN=http://localhost:5173

# Frontend URL (for email links, reset password, etc.)
FRONTEND_URL=http://localhost:5173

# Proxy/IP Settings
USE_CLOUDFLARE=0
CLOUDFLARE_TRUST_HOPS=1

# Cloudflare Turnstile (CAPTCHA)
TURNSTILE_SECRET=your-turnstile-secret-key
TURNSTILE_VERIFY_REMOTEIP=1

# Security & Rate Limiting
PASSWORD_MIN_LENGTH=6
USERNAME_MIN_LENGTH=3
USERNAME_MAX_LENGTH=25
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Default User Values
DEFAULT_CREDITS=2500
DEFAULT_MOTTO=Welcome!
DEFAULT_LOOK=hr-115-42.hd-195-19.ch-3030-82.lg-275-1408.fa-1201.ca-1804-64
DEFAULT_RANK=1
DEFAULT_PIXELS=500
DEFAULT_POINTS=10
DEFAULT_GENDER=M
DEFAULT_HOME_ROOM=0

# Email Configuration (SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
SMTP_FROM=noreply@yourdomain.com
```

### Frontend Environment Variables

Define the following variables in the `.env` file in the project root directory:

```env
# API Configuration
VITE_API_URL=http://localhost:3001/api

# Game Configuration
VITE_GAME_URL=http://localhost:3001/game

# Image URLs
VITE_IMAGE_BASE_URL=http://localhost:3001/imager
VITE_GAME_ASSETS_URL=http://localhost:3001/assets

# Hotel Configuration
VITE_HOTEL_NAME=YourHotel
VITE_LOGO_URL=/habnet_logo.png

# Discord Integration
VITE_DISCORD_URL=https://discord.gg/your-invite-code
VITE_DISCORD_SERVER_ID=your-discord-server-id

# Cloudflare Turnstile (CAPTCHA)
VITE_TURNSTILE_SITEKEY=your-turnstile-site-key

# SEO Configuration
VITE_SEO_TITLE=Your Hotel - Virtual Hotel Game
VITE_SEO_DESCRIPTION=Welcome to your virtual hotel! Meet friends, decorate your room, and have fun.
VITE_SEO_KEYWORDS=virtual hotel,hotel game,social game,online game
VITE_SEO_AUTHOR=Your Hotel
VITE_CANONICAL_URL=http://localhost:5173
VITE_OG_IMAGE=/habnet_logo.png
VITE_OG_SITENAME=Your Hotel
VITE_OG_TYPE=website
VITE_OG_LOCALE=tr_TR
VITE_TWITTER_CARD=summary_large_image
VITE_TWITTER_SITE=@yourhotel
VITE_TWITTER_CREATOR=@yourhotel
VITE_FAVICON=/favicon.ico
VITE_THEME_COLOR=#0a0a0a
VITE_ROBOTS=index,follow
```

## 🗄️ Database

### Users Table

```sql
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(25) UNIQUE NOT NULL,
  real_name VARCHAR(25) NOT NULL,
  password VARCHAR(64) NOT NULL,
  mail VARCHAR(500) NULL,
  mail_verified ENUM('0', '1') DEFAULT '0',
  account_created INT NOT NULL,
  account_day_of_birth INT DEFAULT 0,
  last_login INT DEFAULT 0,
  last_online INT DEFAULT 0,
  motto VARCHAR(127) DEFAULT '',
  look VARCHAR(256) DEFAULT 'hr-115-42.hd-195-19.ch-3030-82.lg-275-1408.fa-1201.ca-1804-64',
  gender ENUM('M', 'F') DEFAULT 'M',
  rank INT DEFAULT 1,
  credits INT DEFAULT 2500,
  pixels INT DEFAULT 500,
  points INT DEFAULT 10,
  online ENUM('0', '1', '2') DEFAULT '0',
  auth_ticket VARCHAR(256) DEFAULT '',
  ip_register VARCHAR(45) NOT NULL,
  ip_current VARCHAR(45) NOT NULL,
  machine_id VARCHAR(64) DEFAULT '',
  home_room INT DEFAULT 0,
  secret_key VARCHAR(40) NULL,
  pincode VARCHAR(11) NULL,
  extra_rank INT DEFAULT 0
);
```

### Other Tables

Other table structures can be found in SQL files in the `backend/sql/` folder:
- `forgot_password.sql` - Password reset tokens
- `news.sql` - News system
- `tickets.sql` - Support ticket system
- `maintenance.sql` - Maintenance mode
- `events.sql` - Events
- `uotw.sql` - User of the Week
- `website_error_logs.sql` - Error logs

## 📡 API Documentation

### Authentication Endpoints

#### `POST /api/auth/register`
User registration
```json
{
  "username": "testuser",
  "password": "123456",
  "real_name": "Test User",
  "email": "test@example.com",
  "turnstile_token": "captcha-token"
}
```

#### `POST /api/auth/login`
User login
```json
{
  "username": "testuser",
  "password": "123456"
}
```

#### `GET /api/auth/profile`
User profile (Auth required)
```
Authorization: Bearer <token>
```

#### `POST /api/auth/logout`
Logout (Auth required)
```
Authorization: Bearer <token>
```

#### `POST /api/auth/forgot-password`
Password reset request
```json
{
  "email": "user@example.com",
  "turnstile_token": "captcha-token"
}
```

#### `POST /api/auth/reset-password`
Password reset
```json
{
  "token": "reset-token",
  "password": "newpassword"
}
```

#### `POST /api/auth/change-password`
Change password (Auth required)
```json
{
  "current_password": "oldpassword",
  "new_password": "newpassword"
}
```

#### `POST /api/auth/verify-pin`
PIN code verification
```json
{
  "username": "testuser",
  "pin": "1234"
}
```

### System Endpoints

#### `GET /api/system/maintenance`
Maintenance mode status

#### `GET /api/system/ban-info`
Ban information

#### `GET /api/system/client-ip`
Client IP address

#### `GET /api/system/game-sso`
Generate game SSO token (Auth required)

#### `POST /api/system/report-error`
Client error reporting

### News Endpoints

#### `GET /api/news`
News list

#### `GET /api/news/:slug`
News detail by slug

### Tickets Endpoints

#### `GET /api/tickets`
Ticket list (Auth required)

#### `POST /api/tickets`
Create new ticket (Auth required)

#### `GET /api/tickets/:id`
Ticket detail (Auth required)

### Response Format

All API responses follow this format:

```json
{
  "success": true,
  "message": "Operation successful",
  "data": {
    // Response data
  }
}
```

### Error Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `429` - Too Many Requests
- `500` - Internal Server Error

## 🎮 Usage

### Development Mode

1. **Start the backend:**
```bash
cd backend
npm run dev
```

2. **Start the frontend** (in a new terminal):
```bash
npm run dev
```

3. Open `http://localhost:5173` in your browser

### Production Build

1. **Frontend build:**
```bash
npm run build
```

2. **Build output** is created in the `dist/` folder

3. **Deploy the `dist/` folder** for static hosting (Nginx, Apache, Vercel, Netlify, etc.)

4. **Run the backend in production mode:**
```bash
cd backend
NODE_ENV=production npm start
```

### Docker (Optional)

If you want to use Docker, you can create `Dockerfile` and `docker-compose.yml` files in the project root directory.

## 🔒 Security

### Security Features

- ✅ JWT token authentication
- ✅ Password hashing (bcrypt - compatible with PHP password_hash())
- ✅ Rate limiting (IP-based)
- ✅ CORS protection
- ✅ Helmet security headers
- ✅ Input validation and sanitization
- ✅ SQL injection protection (prepared statements)
- ✅ XSS protection
- ✅ CSRF protection (via JWT)
- ✅ IP change detection
- ✅ Cloudflare Turnstile CAPTCHA

### Security Best Practices

1. **Always change in production:**
   - `JWT_SECRET`
   - `DB_PASSWORD`
   - `TURNSTILE_SECRET`
   - All API keys

2. **Never commit environment variables:**
   - Add `.env` files to `.gitignore`
   - Use `.env.example` files

3. **Use HTTPS:**
   - Always use SSL certificates in production

4. **Rate limiting:**
   - Default rate limit settings are suitable for production
   - Adjust if necessary

## 🧪 Testing

Test files have not been added yet. To add tests:

```bash
# Backend tests
cd backend
npm install --save-dev jest supertest

# Frontend tests
npm install --save-dev vitest @testing-library/react
```

## 📝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 👥 Author

**Taren**

## 🙏 Acknowledgments

- React team
- Express.js team
- All open-source library developers

⭐ If you liked this project, don't forget to give it a star!
