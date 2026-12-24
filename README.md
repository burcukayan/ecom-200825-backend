Ecommerce API

Express API of the Ecommerce Store. It handles checkout, Stripe webhooks, orders, admin endpoints and emails. The Next.js storefront and admin panel live in ecom-200825.
- Live API: https://ecom-200825-api.onrender.com
- Live storefront: https://ecom-200825.vercel.app

Tech Stack

Express, TypeScript, Zod, Pino, Prisma with MongoDB Atlas, Auth0 JWT validation, Stripe, Resend and Jest.

Project Structure

```text
.
├── src/
│   ├── common/        # env, logger, Prisma, Stripe, mailer, validation
│   ├── controllers/   # request handlers
│   ├── middlewares/   # auth, user sync, error handling
│   ├── resources/     # routes per domain
│   ├── services/      # checkout and email logic
│   ├── app.ts
│   └── server.ts
├── prisma/            # Prisma schema (source of truth)
└── tests/             # Jest tests
```

Database Schema
This schema is the source of truth. The frontend keeps a copy in its own prisma/schema.prisma. When you change the schema, change it here first, copy the models to the frontend schema (everything except the generator block), then run npm run db:push.

Stripe Webhooks

- checkout.session.completed / checkout.session.async_payment_succeeded: the order becomes PAID and a confirmation email is sent.
- checkout.session.expired / checkout.session.async_payment_failed: the order becomes CANCELLED and the reserved stock is released.
- charge.refunded: the refund is recorded on the order.

Environment Variables

Copy the example and fill in your own values:

```cp .env.example .env```

| Variable              | Description                                                                                       
|-----------------------|---------------------------------------------------------------------------------------------------------|
| NODE_ENV              | development, test or production 
| PORT                  | API port, default 8000 
| APP_ID                | Name used in logs, default api 
| LOG_LEVEL             | Pino log level, e.g. debug or info 
| REQUEST_LIMIT         | Maximum request body size, default 100kb
| FRONTEND_URL          | Frontend URL, used for CORS and Stripe redirect URLs 
| DATABASE_URL          | MongoDB connection string (same database as the frontend)
| STRIPE_SECRET_KEY     | Stripe secret key (sk_test_...) 
| STRIPE_WEBHOOK_SECRET | Webhook signing secret (whsec_...): from stripe listen locally, from the Stripe Dashboard in production
| AUTH0_AUDIENCE        | Identifier of the Auth0 API 
| AUTH0_ISSUER_BASE_URL | https://your-tenant.auth0.com/ with a trailing 
| AUTH0_NAMESPACE       | Same namespace as in the frontend
| RESEND_API_KEY        | Resend API key (re_...). Optional: without it, emails are only logged 
| MAIL_FROM             | Sender address. Use onboarding@resend.dev until your domain is verified                           	

Auth0 setup (application, API, admin role and Post Login Action) is described in the frontend README.

Local Development

1) Install the dependencies:

```bash npm install```

2) Push the Prisma schema to MongoDB and generate the client:

```bash
npm run db:push
npm run db:generate
```

3) Start the API (terminal 1):

```bash
npm run dev
```

The API runs on http://localhost:8000.

4) Forward Stripe webhooks to the API (terminal 2):

```bash
stripe login
npm run stripe:listen
```

Copy the whsec_... value printed by this command into STRIPE_WEBHOOK_SECRET in .env and restart the API. Keep this terminal running while testing payments, otherwise orders stay PENDING.

Scripts

| Command                         | Description                                       
|---------------------------------|---------------------------------------------------
| npm run dev                     | Start the API with nodemon and pretty logs        
| npm run build                   | Generate the Prisma client and compile TypeScript 
| npm run start                   | Start the compiled API                            
| npm test                        | Run the Jest tests                                
| npm run test-coverage           | Run the tests with a coverage report              
| npm run lint / npm run lint:fix | Run ESLint (and fix issues)                       
| npm run typecheck               | Check types without building                      
| npm run db:push                 | Push the Prisma schema to MongoDB                 
| npm run db:generate             | Generate the Prisma client                        
| npm run stripe:listen           | Forward Stripe webhooks to localhost:8000/webhook 

A Husky pre-commit hook runs lint:fix, prettier:fix and the tests before each commit. GitHub Actions runs lint, type check and tests on Node 20 and 22 for every push and pull request to main.

Deployment

The API is deployed on Render from the main branch.
- Root directory: leave empty
- Build command: npm install && npm run build
 Start command: npm run start
- Add all environment variables above. Set FRONTEND_URL to the Vercel URL and NODE_ENV to production.
Render's free plan sleeps after a period of inactivity. The first request after that can take 30 to 60 seconds.

Stripe Webhook in Production

1) In the Stripe Dashboard, open Developers > Webhooks and add an endpoint: https://<your-render-url>/webhook.
2) Select these events:
- checkout.session.completed
- checkout.session.async_payment_succeeded
- checkout.session.expired
- checkout.session.async_payment_failed
- charge.refunded
3) Copy the endpoint's signing secret into STRIPE_WEBHOOK_SECRET on Render.
