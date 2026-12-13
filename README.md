<img width="1902" height="908" alt="furniro" src="https://github.com/user-attachments/assets/ce8ae8d1-dc17-444d-9db6-d5820c8387b1" />


# Furniro

Furniro is a furniture storefront I built as the third challenge during my scholarship at Compass UOL. My main goal was to put what I had learned about React and TypeScript into practice and gain hands-on experience deploying a web application. I originally hosted the site on an Amazon EC2 instance and stored the image assets in an Amazon S3 bucket.

**[Live demo](https://furniro-website-gold.vercel.app)**

[Original Furniro design in Figma](https://www.figma.com/design/E1F9AbyIRppkO2Ro1oP2tj/Desafio-3?node-id=0-1&p=f)

## Features

- Home page with featured products and an image carousel
- Product catalog with pagination
- Shopping cart with quantity controls and calculated totals
- Sign-in and sign-up with Clerk, plus a protected checkout page
- Checkout form with a Zod validation schema and postal-code-based address lookup

The app uses React, TypeScript, and Vite, with React Router for navigation, Redux Toolkit for cart state, React Hook Form and Zod for form handling, and Tailwind CSS and daisyUI for styling.

## Run locally

You need Node.js and npm, plus a Clerk application with a valid publishable key.

```sh
npm ci
cp .env.example .env.local
```

Edit `.env.local` and replace the placeholder for `VITE_CLERK_PUBLISHABLE_KEY` with your Clerk publishable key. Keep `VITE_PRODUCTS_API_URL` empty unless you have a compatible catalog API.

```sh
npm run dev
```

Open the local URL printed by Vite.

Only public client-side configuration belongs in Vite's `VITE_*` variables; never put private API keys or server secrets in them.

## Product data and assets

This version bundles the available images from `src/assets`. The app requests `/products` from the current origin and falls back to the eight products in `products.json` if the request fails or does not return a product array. Requests time out after five seconds.

To use a separate catalog API, set `VITE_PRODUCTS_API_URL` to its HTTPS base URL in `.env.local`. The original AWS infrastructure is not required for the bundled catalog. Clerk configuration is still required to start the application.

## Build and preview

```sh
npm run build
npm run preview
npm run lint
```

The production build is generated in `dist/`. For static hosting, configure the required Clerk environment variable before building and serve the contents of `dist/`. Because the application uses React Router's BrowserRouter, configure the host to serve `index.html` for client-side routes such as `/shop` and `/checkout`, while preserving actual asset files and any configured API routes. Verify direct navigation and page refreshes on the chosen host.

## Deploy on Vercel

Import this repository into Vercel and select the Vite framework preset. Use the repository root (`./`), `npm ci` for installation, `npm run build` for the build command, and `dist` for the output directory.

Set `VITE_CLERK_PUBLISHABLE_KEY` in the Vercel project environment before deploying. Use a Clerk instance configured for the deployed domain and never expose a secret key in a `VITE_*` variable. Leave `VITE_PRODUCTS_API_URL` unset to use the bundled catalog fallback.

The included `vercel.json` provides an SPA rewrite for React Router routes. After deployment, verify that the catalog images load, direct navigation and refresh work on `/shop` and `/cart`, and Clerk sign-in and protected checkout behave as expected.

## Scope and limitations

Furniro was developed during my scholarship at Compass UOL and represents an earlier stage of my journey as a software developer. I have since made targeted updates to restore the product catalog and make the application accessible online, while preserving most of the original implementation.

The project is maintained as a portfolio showcase rather than a production-ready e-commerce application. The checkout demonstrates billing and payment selection, but does not implement payment processing, order persistence or fulfillment. The bundled catalog is a small demonstration dataset, and the original AWS infrastructure is no longer required.

The code reflects my knowledge and engineering practices at the time of development, rather than my current standards. I chose to preserve it as a record of my progress in frontend development and my early experience with cloud deployment.
