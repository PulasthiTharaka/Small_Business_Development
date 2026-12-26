# Small Business Development Platform

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

A web platform that helps small and medium businesses sell online, find workshops and apply for interest-free loans.

*SLIIT group project, 2022. This is a fork of the [team repository](https://github.com/SoftwareProjectManagement/Small_Business_Development).*

## Features

| Area | What it does |
|---|---|
| **Users and sellers** | Sign-up and sign-in, seller requests with admin approval, user and seller reports |
| **Products** | Categories, product listings, add, update and delete, printable product reports |
| **Cart and payments** | Quantity updates, a simulated card or mobile checkout, payment history |
| **Workshops and tips** | Workshop listings and business tips |
| **Loans** | Two-step application: an eligibility form, then supporting documents after approval, with printable reports |

Checkout is a demonstration. It records an order but does not connect to a payment provider.

## Screenshots

Screens from the React app, shown with sample data.

| Home | Products in a category |
|---|---|
| ![Home page with the welcome message and search box](docs/images/home.jpg) | ![Product cards in the handmade clothing category](docs/images/products.png) |
| **Loan information** | **Loan application form** |
| ![Loan page explaining the application steps](docs/images/loan.jpg) | ![First loan application form](docs/images/loan-form.png) |

## Tech stack

- **Frontend:** React 18, React Router 6, Material UI, React Bootstrap, Axios
- **Backend:** Node.js, Express, Mongoose, JSON Web Tokens, bcrypt, Nodemailer
- **Services:** MongoDB, Cloudinary for image uploads

## Project structure

```
backend/     Express API: routes, controllers, models, middleware
frontend/    React app: one folder per feature in src/components
```

## Getting started

You need Node.js, npm and a MongoDB database.

### 1. Backend

Copy `backend/.env.example` to `backend/.env` and set your own values:

```env
MONGODB_URL=mongodb://localhost:27017/small-business
PORT=8070
JWT_SECRET=replace-with-a-long-random-value

# Needed only for password reset emails
EMAIL_SERVICE=
EMAIL_USERNAME=
EMAIL_PASSWORD=
EMAIL_FROM=
```

```bash
cd backend
npm install
npm run dev
```

Keep the port at 8070, because the frontend calls that address directly.

### 2. Frontend

```bash
cd frontend
npm install --legacy-peer-deps
npm start
```

The app opens at <http://localhost:3000>. Google sign-in also needs `REACT_APP_Google_ClientID` in `frontend/.env`. To upload images, change the Cloudinary account and upload preset in the form components to your own.

## API overview

| Base path | Purpose |
|---|---|
| `/user`, `/admin` | Accounts and sign-in |
| `/request` | Seller requests |
| `/category`, `/product` | Store catalogue |
| `/cart`, `/payment` | Cart and payment history |
| `/workshop` | Workshops |
| `/loan`, `/loan2` | Loan eligibility and loan documents |

## Team

Main areas, based on the commit history:

| Member | Main area |
|---|---|
| Pulasthi Tharaka | Products and categories |
| Ishan Nadeera | Cart, payments and workshops |
| Hirosh Koshila | Loans |
| Dimagi Perera | Users, sellers and admin |

## Limitations

This is a student project. The API can send password reset emails, but the page they link to is not built yet. Many API routes have no access checks, so add authorisation before using it with real data.
