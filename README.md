<p align="center">
  <img src="https://raw.githubusercontent.com/Achmad-ikwanul-mushthofa/customer-resto/main/public/logo-restoinnApp.png" alt="RestoinApp logo" width="96">
</p>

<h1 align="center">RestoinApp · Mobile POS</h1>

<p align="center">
  React Native (Expo) cashier app for RestoinApp: sales overview, order status, a POS screen with cart and checkout, and menu management.<br>
  <a href="https://restaurant-client-jet.vercel.app"><b>Web admin demo</b></a> ·
  <a href="https://customer-resto.vercel.app"><b>Customer demo</b></a>
</p>

## Live demo

The mobile app runs with Expo Go and can use the live API, so you can try it against the same data as the web demo:

- API: https://restaurant-api-ecru.vercel.app/api
- Demo login: `admin@restaurant.com` / `password123`
- Web admin dashboard: https://restaurant-client-jet.vercel.app
- Customer app: https://customer-resto.vercel.app

See [Run it with Expo Go](#run-it-with-expo-go) below.

## RestoinApp repositories

I built RestoinApp on my own during the DumbWays Full-Stack Developer program. It is split into four repositories that share one REST API and one PostgreSQL database.

| Repository | Description |
| --- | --- |
| [restaurant-api](https://github.com/Achmad-ikwanul-mushthofa/restaurant-api) | REST API, database schema, payments and real-time events |
| [restaurant-client](https://github.com/Achmad-ikwanul-mushthofa/restaurant-client) | Web admin dashboard for owners and staff |
| [customer-resto](https://github.com/Achmad-ikwanul-mushthofa/customer-resto) | Customer app: scan the table QR code, order and pay |
| **restaurant-mobile-admin** (this repo) | Mobile POS app for cashiers |

## Features

- **Login** with an admin or staff account from the API.
- **Home:** sales overview, new orders and order status, with search.
- **POS:** browse the menu by category, search, build a cart, and check out with cash or QRIS.
- **Menu management:** add and edit menu items with a photo from the phone gallery.

## Tech stack

React Native, Expo SDK 57, TypeScript, NativeWind (Tailwind CSS), React Navigation, Axios, AsyncStorage, Expo Image Picker.

## Run it with Expo Go

1. Install **Expo Go** on your phone.
2. Clone and install:

   ```bash
   git clone https://github.com/Achmad-ikwanul-mushthofa/restaurant-mobile-admin.git
   cd restaurant-mobile-admin
   npm install
   ```

3. Create a `.env` file that points at the API. Note that this URL **includes** `/api`:

   ```env
   # Live demo API
   EXPO_PUBLIC_API_URL=https://restaurant-api-ecru.vercel.app/api

   # Or a local API on the same Wi-Fi network
   # EXPO_PUBLIC_API_URL=http://<your-computer-ip>:3000/api
   ```

4. Start Expo and scan the QR code in the terminal with Expo Go:

   ```bash
   npx expo start
   ```

5. Log in with `admin@restaurant.com` / `password123`.

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Start and open on an Android device or emulator |
| `npm run ios` | Start and open on an iOS simulator |
| `npm run web` | Start the web version |

## Author

**Achmad Ikwanul Mushthofa**: [Portfolio](https://www.achmadikwanul.my.id) · [LinkedIn](https://www.linkedin.com/in/achmadikwanulmushthofa) · [GitHub](https://github.com/Achmad-ikwanul-mushthofa)
