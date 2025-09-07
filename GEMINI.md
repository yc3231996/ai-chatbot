# Project Overview

This is a Next.js AI Chatbot template built with the Vercel AI SDK. It is a modern, full-stack web application that uses a variety of technologies, including:

*   **Framework:** Next.js (with App Router)
*   **AI:** Vercel AI SDK
*   **Styling:** Tailwind CSS and shadcn/ui
*   **Database:** Neon Serverless Postgres (with Drizzle ORM)
*   **Authentication:** Auth.js
*   **Testing:** Playwright

The application provides a chat interface that allows users to interact with an AI model. It supports multiple AI providers, including xAI, OpenAI, and Fireworks. The application also includes features such as data persistence, file storage, and authentication.

# Building and Running

To build and run the project, you will need to have Node.js and pnpm installed.

1.  **Install dependencies:**
    ```bash
    pnpm install
    ```

2.  **Set up environment variables:**
    *   Copy the `.env.example` file to `.env`.
    *   Fill in the required environment variables, such as your database connection string and AI provider API keys.

3.  **Run the development server:**
    ```bash
    pnpm dev
    ```

The application will be available at `http://localhost:3000`.

# Testing

The project uses Playwright for end-to-end testing. To run the tests, use the following command:

```bash
pnpm test
```

# Development Conventions

*   **Linting:** The project uses ESLint and Biome for linting. To lint the codebase, use the following command:
    ```bash
    pnpm lint
    ```

*   **Formatting:** The project uses Biome for code formatting. To format the codebase, use the following command:
    ```bash
    pnpm format
    ```

*   **Database Migrations:** The project uses Drizzle ORM for database migrations. To generate a new migration, use the following command:
    ```bash
    pnpm db:generate
    ```
    To apply the migrations, use the following command:
    ```bash
    pnpm db:migrate
    ```
