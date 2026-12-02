# Inventory Management

A small inventory tracker built with **Next.js 14**, **React**, **Material UI** and **Firebase Firestore**.

## What it does

- **Add an item** by name from a modal form. If the item already exists, its quantity goes up by one; otherwise it is created with a quantity of 1.
- **Add / Remove buttons** on each row change the quantity by one. When an item's quantity reaches zero, its document is deleted.
- **Stays in sync with the database:** every change is written to the `inventory` collection in Firestore, and the list is re-read from Firestore afterwards, so what you see matches what is stored.

All of the app logic is in [`app/page.js`](app/page.js); the Firestore connection is in [`firebase.js`](firebase.js).

## Run it locally

```bash
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

To use your own database, create a Firebase project with Firestore enabled and replace the config in `firebase.js` with your project's web config.

## Stack

Next.js 14 (App Router) · React 18 · Material UI 5 · Firebase Firestore · Tailwind CSS

## Limitations

- No sign-in: anyone using the same Firebase project shares one inventory.
- Item names are used as document IDs, so names must be unique.
- No automated tests yet.
