# Inventory Management App

A cross-platform app for tracking kitchen and grocery stock, built with React Native (Expo) and Appwrite. One codebase targets web, Android and iOS.

## Features

- **Full CRUD:** add, view, update and delete items stored in a cloud database
- **Duplicate handling:** adding an item with the same name increases its quantity instead of creating a second entry (exact, case-sensitive match)
- **Categories:** Vegetables, Fruits, Dairy, Meat, Bakery, Beverages
- **Light and dark themes:** follows the device setting, with a manual toggle
- **Platform-aware delete confirmation:** browser dialog on web, native alert on mobile
- **Loading states:** spinners while fetching and saving, with the submit button disabled to prevent double submissions

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 19, React Native 0.83 |
| Tooling | Expo SDK 55, pnpm |
| Backend | Appwrite (cloud database) |

## Project structure

```
├── App.js              # UI and CRUD logic
├── colors.js           # Light and dark palettes
├── config/appwrite.js  # Appwrite client (you create this)
└── index.js            # Entry point
```

## Getting started

1. Install Node.js (LTS) and pnpm.
2. In Appwrite, create a project, a database and a table with the columns `Name` (text), `Quantity` (integer) and `Category` (text). Add a Web platform with hostname `localhost`.
3. For local testing, give the table create, read, update and delete permissions for **Any**.
4. Create `config/appwrite.js` that exports `databases`, `ID`, `Query` and an `appwriteConfig` object with `endpoint`, `projectId`, `databaseId` and `collectionId`.
5. Run:

```bash
pnpm install
pnpm web
```

## Known limitations

- No user accounts yet, so all users share one inventory
- The list shows only the first page of results (25 items by default)
- Category can't be changed after an item is created
- Some success and error alerts don't appear on web

## Roadmap

- Google sign-in with per-user data
- Expiry date tracking
- Search, filtering and pagination
