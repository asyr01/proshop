# ProShop

A full-stack e-commerce store built with the MERN stack (MongoDB, Express, React, Node.js).

## Features

- Product catalog with search, pagination, ratings and reviews
- Top-rated products carousel
- Shopping cart and a multi-step checkout (shipping, payment, place order)
- PayPal payments
- User accounts with JWT authentication and profile page with order history
- Admin panel: manage users, products (with image upload) and orders, mark orders as delivered
- Database seeder for sample data

## Tech stack

**Frontend:** React, Redux (redux-thunk), React Router, React Bootstrap
**Backend:** Node.js, Express, MongoDB with Mongoose, JWT, bcrypt, Multer

## Getting started

Create a `.env` file in the project root:

```
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret
PAYPAL_CLIENT_ID=your_paypal_client_id
```

Install dependencies and start both servers:

```bash
npm install
npm install --prefix frontend
npm run dev
```

Seed or clear sample data:

```bash
npm run data:import
npm run data:destroy
```

## License

MIT, see [LICENSE](LICENSE).
