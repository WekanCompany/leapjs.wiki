# Contents 

- [Introduction](#markdown-header-introduction)
- [Prerequisites](#markdown-header-prerequisites)
- [Limitations](#markdown-header-limitations)
- [Getting started](#markdown-header-getting-started)
- [Configuring the server](#markdown-header-configuring-the-server)
- [Seeding](#markdown-header-seeding)
- [Running the server](#markdown-header-running-the-server)

## Introduction

Leap.js is a lightweight Node.js framework to accelerate the building of efficient and scalable server-side applications with Typescript. It is built with and fully supports [Typescript](https://www.typescriptlang.org/)

Under the hood, the framework makes use of Express. The framework provides a layer of abstraction over express but also exposes their APIs to the developer. This allows developers to use a wide range of third-party modules available for express.

## Prerequisites

Please make sure that [Nodejs](https://nodejs.org/) (>=10.16.x) is installed on your system

## Limitations

- only supports MongoDB

## Getting started

To get started, you can either generate a project with our CLI [Generator](https://www.npmjs.com/package/@leapjs/cli) 

```
npm install -g @leapjs/cli
leap generate
```

or simply clone one of the branches of the [Starter templates](https://github.com/WekanCompany/leapjs-typescript-starter) repo and run

```
npm install
```

Below is a brief overview of the folder structure,

- `src/server.ts` - The entry point for our server. Loads and verifies the configuration and boots up our server

- `src/configuration/manager.ts` - `server.ts` calls `init` which then loads the configuration from the local env and/or AWS Secrets Manager. `isValid` is then called to verify the loaded configuration.

- `src/app/app.ts` - Bootstraps the application, setups up server middleware, authentication and registers routes

- `src/app` - Hold application modules which contain endpoints (controllers), related models and services

- `src/common` - Hold common/global middleware and services

- `src/tools` - Contains the seeder and data that will be seeded

## Configuring the server

Copy either .env.base.sample or .env.secrets.sample and create a .env in the project root. Once created open it up and update it with the relevant information

- NODE_ENV to either `development` or `production`
- the MongoDB host URI and database names - `MONGODB_HOST` and `MONGODB_DATABASE`
- Provide a `FROM_EMAIL` to use when sending mail
- Add any origins you want to provide access to the `CORS_WHITELIST`

If you are do not want to use AWS Secrets Manager, use the .env.base.sample

Additonally fill in `AUTH_SECRET` and `MAIL_API_KEY`

To pull auth and mailer api keys from AWS Secrets Manager, create a new secret and setup the following as key-value pairs or raw json in secrets manager, `authSecret` and `sendGridApiKey`

- the AWS access keys and secret (needed only for local development, attach an IAM role when deploying to the EC2 instance)
- the AWS secrets manager region and secret name

Finally, you need to provide a `DEFAULT_ADMIN_EMAIL` and `DEFAULT_ADMIN_PASSWORD` (a sha512 hash) which will be used to seed an administrator with complete access to the system.

## Seeding

You're almost done, now you only need to run the below command to setup an administrator role and a single administrator with complete system access.

```
npm run seed
```

## Running the server

Once the install and configuration steps are done, simply run

```
npm run build
npm start
``` 

or

```
npm run watch
``` 

to start the server