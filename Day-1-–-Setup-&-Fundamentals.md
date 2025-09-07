# Welcome to the learning-prisma wiki!

## 🔹 Step 1: Setup Node.js Project
```
mkdir learning-prisma
cd learning-prisma
npm init -y
npm install prisma --save-dev
npm install @prisma/client
npx prisma init


```
This will:

**Create a prisma folder with schema.prisma inside.**

**Add .env file for DB connection.**

## 🔹 Step 2: Connect to a Database

For practice, use SQLite (no extra setup needed).

In .env:

DATABASE_URL="file:./dev.db"


In prisma/schema.prisma:
```
datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}
```