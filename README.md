# SP Collections

SP Collections is a full-stack fashion storefront built with Next.js. It brings together a browsable product catalogue, collection pages, customer accounts, a shopping bag, product reviews, and a Paystack checkout flow. The project was built for a small fashion retailer and is presented here as a portfolio project.

## Project highlights

- Browse clothing, accessories, and footwear collections backed by Markdown content.
- Discover products, view product details, select sizes, and read or submit reviews.
- Add products to a client-side shopping bag and complete checkout through Paystack.
- Register and sign in with credentials, or use Google sign-in when configured.
- Update account passwords and request password-reset links by email.
- Manage product, account, review, order, and error data with MongoDB and Mongoose.
- Upload and process product images with Multer and Sharp.
- Use reusable React components, CSS Modules, API handlers, and shared controller utilities.

## Tech stack

- **Web:** Next.js 12, React 18, JavaScript, CSS Modules
- **API:** Next.js API routes, `next-connect`
- **Data:** MongoDB Atlas, Mongoose
- **Authentication:** NextAuth.js, credentials, optional Google OAuth
- **Payments:** Paystack transaction verification
- **Email:** Nodemailer (Mailtrap configuration in development)
- **Images:** Multer and Sharp

## Run locally

### Requirements

- Node.js and npm
- A MongoDB Atlas database
- Paystack API keys for payment checkout
- Optional: Google OAuth credentials and SMTP/Mailtrap credentials for authentication and email flows

### Install and start

```bash
git clone <repository-url>
cd sp-stores
npm install
```

Create a `.env.local` file in the project root and add the values described below. Then start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment variables

The application reads the following values from the environment. Keep real credentials out of source control.

| Variable | Purpose |
| --- | --- |
| `DB_USERNAME` | MongoDB Atlas database username |
| `DB_PASSWORD` | MongoDB Atlas database password |
| `DB` | MongoDB database name |
| `PAYSTACK_SECRET_KEY` | Secret key used by the server to verify transactions |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID (optional if using credentials sign-in only) |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret (optional if using credentials sign-in only) |
| `APP_EMAIL_ADDRESS` | Sender address shown in outgoing email |
| `MAILTRAP_HOST` | Development SMTP host |
| `MAILTRAP_PORT` | Development SMTP port |
| `MAILTRAP_USER` | Development SMTP username |
| `MAILTRAP_PASSWORD` | Development SMTP password |
| `APP_HOST` | Production SMTP host |
| `APP_PORT` | Production SMTP port |
| `APP_EMAIL` | Production SMTP username |
| `APP_PASSWORD` | Production SMTP password |

The MongoDB Atlas host is currently set in `lib/db-utils.js`. The application uses the `MAILTRAP_*` values outside production and the `APP_*` SMTP values in production. Configure the matching provider credentials for the environment you are using. NextAuth can also be configured with `NEXTAUTH_URL` and `NEXTAUTH_SECRET` for the deployment environment.

## Available scripts

```bash
npm run dev     # Start the local development server
npm run build   # Create a production build
npm start       # Serve the production build
npm run lint    # Run the Next.js ESLint checks
```

## Application structure

```text
pages/          Next.js pages and API routes
components/     Storefront, account, product, and shared UI components
collections/    Markdown content for product collections
controllers/    API request handling and business logic
models/         Mongoose schemas for products, users, reviews, orders, and errors
fetchers/       Client-side API fetch helpers
context/        Shared shopping-bag, navigation, and notification state
lib/            Database, authentication, email, and API utilities
public/         Static assets and product images
```

Collection pages are generated from Markdown files in `collections/`. Product, user, review, and order records are stored in MongoDB. The checkout verification endpoint checks the transaction with Paystack before saving the order.

## API overview

The API is implemented as Next.js routes under `pages/api/`:

- `/api/products` and `/api/products/[productId]` — product catalogue and product operations
- `/api/auth/users` and nested routes — registration, account, and password flows
- `/api/auth/[...nextauth]` — NextAuth sign-in and session endpoints
- `/api/review` and `/api/review/[reviewId]` — product reviews
- `/api/orders` and `/api/orders/[orderId]` — order access
- `/api/checkout/verify-payment` — Paystack transaction verification and order creation

## Portfolio notes

This project demonstrates end-to-end product development across a customer-facing storefront and its backend: page composition, responsive styling, data modeling, authentication, transactional checkout, image handling, email flows, and API error handling. It is an earlier project; its dependencies and implementation reflect the versions and practices used when it was built. Review the code and configuration before using it as a production foundation.

## License

No license is currently specified. Contact the project owner before reusing the code or assets.
