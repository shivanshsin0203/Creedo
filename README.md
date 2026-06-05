# Creedo

![Next.js](https://img.shields.io/badge/Next.js-14-000000)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4)
![Prisma](https://img.shields.io/badge/Prisma-ready-2D3748)
![Kinde](https://img.shields.io/badge/Kinde-Auth-FF6B6B)
![License](https://img.shields.io/badge/License-MIT-yellow)

Creedo is a modern full-stack social media and content-sharing platform built with Next.js 14. It enables users to create posts, connect with others, share multimedia content, and engage with a community through likes and comments — all with a sleek, Reddit-inspired interface.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [API Routes](#api-routes)
- [Contributing](#contributing)
- [License](#license)

## Features

- **User Authentication** — Secure sign-up and login via Kinde OAuth
- **Post Creation** — Create posts with text, images, and carousel galleries
- **Infinite Scrolling** — Seamless content discovery with automatic pagination
- **Like & Engage** — Upvote posts and interact with community content
- **User Profiles** — View and navigate to individual user profiles
- **Connections** — Add friends and manage your network
- **Real-time Notifications** — Stay updated with activity alerts
- **Responsive Design** — Optimized for desktop and mobile viewing
- **Dark Theme** — Eye-friendly dark UI throughout the application

## Tech Stack

| Category       | Technology                                      |
|----------------|-------------------------------------------------|
| **Framework**  | Next.js 14 (App Router)                         |
| **Language**   | TypeScript 5                                    |
| **Styling**    | Tailwind CSS 3, shadcn/ui, Radix UI             |
| **Auth**       | Kinde Auth                                      |
| **Database**   | Prisma ORM (MongoDB/PostgreSQL)                 |
| **File Upload**| Cloudinary, react-dropzone                      |
| **UI Icons**   | Heroicons, Radix Icons, React Icons             |
| **Carousel**   | Embla Carousel                                  |
| **HTTP Client**| Axios                                           |
| **Real-time**  | Socket.IO                                       |
| **Notifications**| Sonner                                        |

## Project Structure

```
creedo/
├── app/
│   ├── api/
│   │   └── auth/[kindeAuth]/route.ts    # Kinde auth handler
│   ├── auth/                            # Authentication pages
│   ├── connection/                      # Connections page
│   ├── createpost/                      # Post creation page
│   ├── post/[slug]/                     # Individual post view
│   ├── profile/                         # User profile
│   ├── profilepage/[slug]/              # Public user profiles
│   ├── test/                            # Test routes
│   ├── welcome/                         # Welcome/onboarding
│   ├── globals.css                      # Global styles
│   ├── layout.tsx                       # Root layout
│   └── page.tsx                         # Home page
├── components/
│   ├── ui/                              # shadcn/ui components
│   ├── Feeds.tsx                        # Post feed with infinite scroll
│   ├── Sidebar.tsx                      # Navigation sidebar
│   ├── Friend.tsx                       # Friend management
│   ├── Navicons.tsx                     # Navigation icons
│   ├── RightBar.tsx                     # Right sidebar
│   └── HomeSkeleton.tsx                 # Loading skeleton
├── lib/
│   └── utils.ts                         # Utility functions
├── public/                              # Static assets
├── next.config.mjs                      # Next.js configuration
├── tailwind.config.ts                   # Tailwind configuration
├── tsconfig.json                        # TypeScript configuration
└── package.json                         # Dependencies and scripts
```

## Screenshots

<!-- Add screenshots of your application here -->

> _Screenshots coming soon_
![be670c6b4d9022946fc40d5394b056c6](readmeImages/img-OKqOr6b8.gif)


## Prerequisites

- **Node.js** 18+ (recommended: 20 LTS)
- **npm** or **yarn** or **pnpm**
- A **Kinde** account for authentication
- A **Cloudinary** account for image uploads
- A **MongoDB** or **PostgreSQL** database (via Prisma)

## Installation and Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/shivanshsin0203/Creedo.git
   cd Creedo
   ```

2. **Install dependencies**

   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Set up environment variables**

   Copy the example environment file and fill in your values:

   ```bash
   cp .env.example .env.local
   ```

   > ⚠️ **Note:** No `.env.example` file was found in this repository. The following variables were inferred from the source code and may be incomplete or inaccurate. Please verify against the actual codebase.

   ```env
   # Kinde Authentication
   KINDE_CLIENT_ID=your_kinde_client_id
   KINDE_CLIENT_SECRET=your_kinde_client_secret
   KINDE_ISSUER_URL=https://your-domain.kinde.com
   KINDE_SITE_URL=http://localhost:3000
   KINDE_POST_LOGOUT_REDIRECT_URL=http://localhost:3000
   KINDE_POST_LOGIN_REDIRECT_URL=http://localhost:3000

   # Database (Prisma)
   DATABASE_URL=your_database_connection_string

   # Cloudinary (for image uploads)
   NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret

   # API Endpoint (for backend services)
   NEXT_PUBLIC_API_URL=https://your-api-endpoint.com
   ```

4. **Set up the database**

   ```bash
   npx prisma generate
   npx prisma db push
   # or for migrations:
   npx prisma migrate dev
   ```

## Running the Project

### Development

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

### Linting

```bash
npm run lint
```

## API Routes

The application uses Kinde Auth for authentication and communicates with an external API for data operations.

### Authentication

| Route                          | Method | Description          |
|--------------------------------|--------|----------------------|
| `/api/auth/[kindeAuth]`        | GET    | Kinde auth handler   |

### External API Endpoints (inferred from source code)

| Endpoint                                          | Method | Description                |
|---------------------------------------------------|--------|----------------------------|
| `https://1wkig1twra.execute-api.ap-south-1.amazonaws.com/posts` | POST   | Fetch posts (paginated)    |
| `https://1wkig1twra.execute-api.ap-south-1.amazonaws.com/updatelike` | POST   | Update post like count     |

> **Note:** The external API endpoints are hardcoded in the source code. You may need to configure your own backend service.

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.