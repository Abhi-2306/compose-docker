## Manual Installation
- Install nodejs locally
- Clone the repo
- Install dependencies - npm install
- Start the db locally
  - docker run -e POSTGRES_PASSWORD=mysecretepassword -d -p 5432:5432 postgres
  - Go to neon.tech and get a new DB
- Change the .env file and update the credentials
- npx prisma migrate
- npx prisma generate
- npm run build
- npm run start

## Docker Installation

## Docker Compose installation steps