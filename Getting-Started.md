## Content

1. [Clone the repository]()
2. [Install dependencies]()
3. [Configure the database]()
4. [Start the project]()

## Clone the repository

```bash
git clone https://github.com/EIP-TEK89/trio-signo-fullstack.git
cd trio-signo-fullstack
```

## Install dependencies

### Front-End

```bash
cd trio-signo-front
npm install
```

### Back-End

```bash
cd trio-signo-back
npm install
```

## Configure the database

Configure PostgreSQL with a specific user and database.

Create a `.env` file in the backend folder with the following information:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/signify
```

## Start the project

```bash
sudo docker compose build
sudo docker compose up
```

The front-end will be available at `http://localhost:3000`.  
The back-end server will be available at `http://localhost:4000`.  

