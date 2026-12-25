# AK MARKET

A premium multi-vendor marketplace app for Android and iOS. React Native + Expo + TypeScript.
Two marketplaces (food and stationery), interactive 3D product previews, an interactive 3D city map
with real shop coordinates, seller panel, admin console, and a Supabase/Razorpay backend blueprint.

## What runs today

The app runs fully on the device in **demo mode**. No account, key or server is needed to open it.

Working end to end:

- Animated splash, home screen with a draggable 3D product, categories, offers, popular items, nearby shops.
- Skeleton placeholders while the local store loads, then real content.
- Food and stationery marketplaces with subcategory filters, shop lists and product cards.
- Product detail with an interactive three.js model, reviews (read and write), wishlist.
- Cart, checkout with address choice, cash-on-delivery orders, order history and live status updates.
- 3D city map: schematic buildings, orange food pins, blue stationery pins, every pin at the shop's real
  lat/lng, orbit/pinch/tap control, fly-to, and directions to Google Maps.
- Live device location with permission (expo-location). Distance always uses the real shop coordinates.
- Seller panel: shop registration with coordinates, products with photos and stock, orders, earnings.
- Admin console: shop and product approval, suspensions, orders, payment records, complaints.
- Local notifications (order placed, test notification) and the in-app notification list.

Not working yet, by design:

- Supabase is wired as a client but the screens still read the local store. See `docs/REMAINING.md`.
- Razorpay: schema, edge functions and client helpers exist, but the card/UPI checkout screen step is not
  built. The checkout screen shows cash on delivery and marks Razorpay as not set up.
- Real photos are not bundled. Products use gradient tiles with a model glyph, plus a real image when a
  seller picks one.

## Quick start

```bash
npm install
npx expo start
```

Then press `a` for Android or scan the QR code with Expo Go. Demo accounts:

| Role     | Email                  | Password |
| -------- | ---------------------- | -------- |
| Customer | customer@akmarket.app  | demo1234 |
| Seller   | seller@akmarket.app    | demo1234 |
| Admin    | admin@akmarket.app     | demo1234 |

The sign-in screen also has one-tap buttons for each account.

## Stack

- Expo SDK 58, React 19, React Native 0.88, expo-router 58, TypeScript 6.
- three.js 0.160.1 on expo-gl for 3D (WebGL1-safe pin).
- zustand 5 + AsyncStorage for the local store.
- expo-location, expo-notifications, expo-image-picker, expo-haptics, expo-linear-gradient.
- Supabase JS client for the optional backend.
- No reanimated, no R3F: plain `Animated` + `PanResponder` keeps the build simple and reliable.

## Folder structure

```
app/                      expo-router routes
  _layout.tsx             root stack
  index.tsx               animated splash
  (auth)/                 sign-in, sign-up
  (tabs)/                 home, food, stationery, map, profile
  product/[id].tsx        product detail with 3D viewer
  shop/[id].tsx           shop storefront, report a shop
  cart.tsx  checkout.tsx  orders.tsx  orders/[id].tsx
  wishlist.tsx  addresses.tsx  notifications.tsx  settings.tsx  search.tsx
  seller/                 dashboard, products, product-form, orders, shop
  admin/                  console with approvals, orders, payments, complaints
src/
  components/             ui kit, cards, marketplace screen, role gate
  data/catalog.ts         demo shops, products, reviews (Bhubaneswar coordinates)
  hooks/                  useScreenActive, useReducedMotion
  lib/                    format, geo, notifications, supabase, payments
  store/useStore.ts       persisted store: auth, cart, orders, seller, admin
  theme/                  colors, gradients, spacing, type scale
  three/                  models.ts, Product3D.tsx, Map3D.tsx
  types.ts                shared domain types
supabase/
  migrations/             0001_schema.sql, 0002_rls.sql, 0003_seed.sql
  functions/              razorpay-order, razorpay-verify
docs/                     setup, build, testing, deployment, remaining work
```

## Documentation

- [docs/SUPABASE.md](docs/SUPABASE.md) - database, RLS, auth and storage setup.
- [docs/BUILD_ANDROID.md](docs/BUILD_ANDROID.md) - Android build and release.
- [docs/BUILD_IOS.md](docs/BUILD_IOS.md) - iOS build and release.
- [docs/TESTING.md](docs/TESTING.md) - test plan and checks that were run.
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) - backend and store deployment.
- [docs/REMAINING.md](docs/REMAINING.md) - what is left, with honest status.

## Notes on the 3D

- Product models are generated in code (`src/three/models.ts`), so there are no asset downloads and no
  missing-model cases. `product_models.glb_url` exists for real GLB uploads later.
- The city is schematic: generated building blocks from a fixed seed. The shop pins are not schematic -
  they are placed from the lat/lng on each shop record.
- Rendering pauses when a screen loses focus, and the reduce-motion setting stops auto-spin and pulses.

## Credits

- Intro tap sound: "Digital Unlock" by [DRAGON-STUDIO](https://pixabay.com/users/dragon-studio-38165424/) from [Pixabay](https://pixabay.com/sound-effects/film-special-effects-digital-unlock-433002/) (Pixabay Content License). File: `assets/sounds/intro-unlock.mp3`.
- 3D icons: Microsoft Fluent Emoji 3D (MIT license), loaded from jsDelivr.
