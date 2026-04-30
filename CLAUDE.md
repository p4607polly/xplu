# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a single-file web application (`drink3.html`) — a point-of-sale ordering system for a Taiwanese tea shop ("品茶饗宴 霧峰店"). There is no build system, package manager, or test suite. Open the file directly in a browser to run it.

## Architecture

Everything lives inside `drink3.html`:

- **Styling**: Tailwind CSS loaded via CDN. Custom CSS is minimal (scrollbar styles, hiding number spinners).
- **Logic**: One `<script type="module">` block containing all application state, Firebase setup, and DOM manipulation.
- **Backend**: Firebase Firestore for order persistence; Firebase Auth for anonymous/custom-token authentication.

### Application State

All mutable state is module-scoped:

| Variable | Purpose |
|---|---|
| `cart` | Array of cart items with `{id, name, size, basePrice, toppings, unitPrice, quantity, totalPrice}` |
| `currentCategory` | Currently selected menu category tab |
| `currentItemForModal` | Menu item object currently open in the customization modal |
| `modalCurrentSize` | `'L'` or `'XL'` |
| `modalQuantity` | Integer, 1–99 |
| `activeTab` | `'order'` or `'dashboard'` |

### Firebase / Canvas Integration

The app is designed to be embedded in a "Canvas" hosting environment that injects three globals before the script runs:

- `__firebase_config` — JSON string with Firebase project config
- `__initial_auth_token` — custom token for `signInWithCustomToken`; falls back to `signInAnonymously` if absent
- `__app_id` — used to namespace the Firestore path

Firestore path for all orders: `artifacts/{appId}/public/data/orders`

The app gracefully degrades to a **local-only mode** when `__firebase_config` is undefined (e.g., when opened as a plain file), showing an orange "單機模式 (未連線)" badge instead of the green live-sync indicator.

### Menu Data

`menuData` is a plain object keyed by category name (e.g., `"純茶"`, `"鮮奶系列"`). Each value is an array of `{name, L, XL}` items where `L` and `XL` are prices in NTD. Toppings are hardcoded in HTML with a flat +10 NTD each.

### Global Function Exposure

Two functions are attached to `window` so inline `onclick` attributes in dynamically generated HTML can reach them:
- `window.updateModalPrice()` — recalculates the modal subtotal
- `window.removeFromCart(index)` — splices the cart array and re-renders

## Color Palette

| Token | Hex | Usage |
|---|---|---|
| Dark | `#2D2D2D` | Header background, modal header, cart button |
| Gold | `#FFD700` | Accent, active tab, price highlights |
| Cream | `#FFF9EB` | Page background |
| Red | `#E54D42` | Submit order button |

## Key Conventions

- **Language**: All UI text and code comments are in Traditional Chinese (zh-TW).
- **No frameworks**: Vanilla JS DOM APIs only (`createElement`, `innerHTML`, `classList`).
- **No module bundler**: CDN imports use the full `https://www.gstatic.com/firebasejs/11.6.1/` URL pattern; keep the version pinned consistently across all imports.
- **Sorting without Firestore queries**: Orders are fetched with `onSnapshot` and sorted client-side by `createdAt` ISO string to avoid compound index requirements (see comment `Rule 2` in code).
- **`innerHTML` for dynamic content**: Menu cards, cart items, and order rows are all built with `innerHTML` strings. Be careful not to introduce XSS — currently all interpolated values come from the hardcoded `menuData` object or numeric/controlled Firebase fields, not raw user text input.
