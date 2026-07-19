# Enatega Multivendor Food Delivery Solution

## Project overview

This is the **Enatega Multivendor Food Delivery** monorepo — a full-stack, multi-application platform for managing online ordering and logistics. It contains five independently deployable applications:

| Directory | Application | Stack |
|---|---|---|
| `enatega-multivendor-app` | Customer Mobile App | Expo 53 · React Native 0.79.5 |
| `enatega-multivendor-rider` | Rider Mobile App | Expo 53 · React Native 0.79.5 · NativeWind |
| `enatega-multivendor-store` | Store / Restaurant App | Expo 54 · React Native 0.81.5 · NativeWind |
| `enatega-multivendor-admin` | Admin Dashboard | Next.js · TypeScript · Tailwind |
| `enatega-multivendor-web` | Customer Web App | Next.js · TypeScript · Tailwind |

GitHub: https://github.com/modstest00-crypto/food-delivery-multivendor

---

## Running each application locally

### Customer Mobile App (`enatega-multivendor-app`)
```bash
cd enatega-multivendor-app
npm install
npx expo start
```

### Rider App (`enatega-multivendor-rider`)
```bash
cd enatega-multivendor-rider
npm install
npx expo start
```

### Store App (`enatega-multivendor-store`)
```bash
cd enatega-multivendor-store
npm install
npx expo start
```

### Admin Dashboard (`enatega-multivendor-admin`)
```bash
cd enatega-multivendor-admin
npm install
npm run dev   # http://localhost:3000
```

### Customer Web App (`enatega-multivendor-web`)
```bash
cd enatega-multivendor-web
npm install
npm run dev   # http://localhost:3000
```

---

## CI/CD – Codemagic

CI/CD is configured via `codemagic.yaml` at the repository root. All five workflows run on push or PR to `main`.

### Workflow summary

| Workflow ID | App | Instance | Artifacts |
|---|---|---|---|
| `customer-app-android` | Customer App | linux_x2 | APK + AAB |
| `rider-app-android` | Rider App | linux_x2 | APK + AAB |
| `store-app-android` | Store App | linux_x2 | APK + AAB |
| `admin-dashboard-build` | Admin Dashboard | linux_x2 | `.tar.gz` |
| `customer-web-build` | Customer Web | linux_x2 | `.tar.gz` |

### Setting up Codemagic

1. Go to [https://codemagic.io/apps](https://codemagic.io/apps) and connect the GitHub repository.
2. Codemagic will auto-detect `codemagic.yaml` and list all five workflows.
3. Select the desired workflow and click **Start new build**.

### Environment variables to configure in Codemagic UI

**All React Native workflows (optional but recommended):**
| Variable | Description |
|---|---|
| `GOOGLE_SERVICES_JSON` | Base64-encoded `google-services.json` — overrides the committed file |
| `CM_KEYSTORE` | Base64-encoded JKS/PKCS12 keystore for production signing |
| `CM_KEYSTORE_PASSWORD` | Keystore password |
| `CM_KEY_ALIAS` | Key alias inside the keystore |
| `CM_KEY_PASSWORD` | Key password |

> Without `CM_KEYSTORE`, all React Native builds fall back to debug signing and still complete successfully.

**Next.js workflows:**
| Variable | Description |
|---|---|
| `NEXT_PUBLIC_GRAPHQL_URL` | GraphQL API endpoint |
| `NEXT_PUBLIC_SERVER_URL` | REST API base URL |
| `NEXT_PUBLIC_GOOGLE_MAPS_KEY` | Google Maps API key |

---

## User preferences

- Preserve existing folder structure — do not restructure or migrate.
- All apps use `npm` (not Yarn).
- Node.js 20 required for all applications.
- Java 17 required for Android (React Native 0.79+ / 0.81+).
