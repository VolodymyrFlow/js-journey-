# JavaScript Shopping Cart Examples

Two small shopping-cart implementations: a vanilla JavaScript version with browser persistence and a separate React version. They demonstrate DOM updates, event handlers, array operations, and state management.

## Tech Stack

HTML, CSS, JavaScript, localStorage; React 19 and Vite 8 for the separate React example.

## Features

### Vanilla JavaScript — repository root

- Add products and group repeated additions by quantity.
- Increase or decrease quantities, remove products, and clear the cart.
- Calculate the total from prices and quantities.
- Open and close a cart modal.
- Save the cart in localStorage.

### React — `cd react-app/`

- Add predefined products and remove individual cart entries.
- Display the running total using React state.
- Keep cart data in memory for the current page session.

## Run Locally

For the vanilla JavaScript example, open the root `index.html` in a browser.

For the React example, use Node.js 22.12+ and npm:

```bash
cd "cd react-app"
npm install
npm run dev
```

Open the address printed by Vite. The directory is literally named `cd react-app`, so keep the quotes.

## Checks

From `cd react-app/`:

```bash
npm run lint
npm run build
```

## Notes

Both examples use fixed sample products. Neither includes checkout, payments, or a backend.
