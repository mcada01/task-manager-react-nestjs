# Task Manager (React + NestJS)

Full stack app where users register, log in and manage their own tasks.
Built as a technical assessment.

## Tech stack

- **Front end:** React 18, TypeScript, React Router 6, Axios, Bootstrap 5
- **Back end:** Node.js, NestJS 9, TypeORM, Passport JWT, bcrypt
- **Database:** PostgreSQL

## Features

- User registration and login with JWT
- Passwords hashed with bcrypt
- Create, list, edit and delete tasks
- Each user can only access their own tasks

## Getting started

Requirements: Node.js, npm and PostgreSQL.

```bash
git clone https://github.com/mcada01/task-manager-react-nestjs.git
cd task-manager-react-nestjs
```

### API

Create a PostgreSQL database, copy `domina-api/.env.example` to `domina-api/.env` and fill in the values. `JWT_SECRET` is required.

```bash
cd domina-api
cp .env.example .env
npm install
npm run start:dev
```

### Web

Add `domina-web/.env` with `REACT_APP_API_URL` pointing to the API (for example `http://localhost:3001`).

```bash
cd domina-web
npm install
npm start
```

## API testing

Import `Domina.postman_collection.json` into Postman.

## Screenshots

| Login | Tasks | New task |
|---|---|---|
| ![Login](domina-web/src/assets/login.png) | ![Tasks](domina-web/src/assets/viewTasks.png) | ![New task](domina-web/src/assets/addTask.png) |
