# React Redux Shopping Cart

A small shopping cart app built with **React 18** and **Redux Toolkit**. It shows how to manage global state with Redux slices and how to handle async side effects (syncing with a backend) using action creator thunks.

## Features

- **Product list:** browse products and add them to the cart.
- **Shopping cart:** open or close the cart, and change item quantities with `+` / `-`. Line totals and the cart badge count update right away.
- **Backend sync:** the cart loads from a Firebase Realtime Database when the app starts. It is saved back (`PUT`) whenever it changes.
- **Status notifications:** a banner shows pending, success or error status for each request.

## Tech Stack

- [React 18](https://react.dev/)
- [Redux Toolkit](https://redux-toolkit.js.org/) (`createSlice`, `configureStore`)
- [React Redux](https://react-redux.js.org/) (`Provider`, `useSelector`, `useDispatch`)
- CSS Modules
- Create React App (`react-scripts`)
- Firebase Realtime Database (REST API) as the backend

## Project Structure

```
src/
├── App.js                  # Loads the cart on start and saves it on changes
├── index.js                # Wraps the app in the Redux <Provider>
├── store/
│   ├── index.js            # configureStore with the ui and cart reducers
│   ├── cart.js             # Cart slice: replace, add and remove items
│   ├── ui.js               # UI slice: cart visibility and notifications
│   └── cart-actions.js     # Thunks: fetchCartData and sendCartData
└── components/
    ├── Cart/               # Cart, CartItem, CartButton
    ├── Layout/             # Layout, MainHeader
    ├── Shop/               # Products, ProductItem
    └── UI/                 # Card, Notification
```

## How State Works

| Slice  | State                                | Actions                                                  |
| ------ | ------------------------------------ | -------------------------------------------------------- |
| `cart` | `items`, `totalQuantity`, `changed`  | `replaceCart`, `addItemToCart`, `removeItemFromCart`     |
| `ui`   | `cartIsVisible`, `notification`      | `toggle`, `showNotification`                             |

The reducers stay pure. Side effects (HTTP requests) live in the thunks in `store/cart-actions.js`, which `App.js` dispatches from `useEffect`. The `changed` flag keeps the cart from being sent back to the server right after it was loaded from it.

## Getting Started

### Prerequisites

- Node.js 16 or newer
- npm

### Installation

```bash
git clone https://github.com/<your-username>/react-redux.git
cd react-redux
npm install
```

### Running the app

```bash
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

### Other scripts

| Command         | Description                                  |
| --------------- | -------------------------------------------- |
| `npm run build` | Builds a production bundle in `build/`       |
| `npm test`      | Runs the test runner in watch mode           |

## Backend

The Firebase Realtime Database URL is hard-coded in [`src/store/cart-actions.js`](src/store/cart-actions.js). To use your own database, create a Firebase project, enable the Realtime Database, and replace the URL in both `fetch` calls.
