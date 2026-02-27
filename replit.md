# Liberty Uruguay - Operador Mayorista

## Overview
Mobile app for Liberty Uruguay, a wholesale travel operator (Mayorista) in Uruguay. The app showcases travel promotions for hotels, destinations, air quotas (cupos aéreos), and cruises. Data is loaded from Google Sheets on each session.

## Architecture

### Frontend (Expo/React Native)
- **Expo Router** for file-based navigation
- **React Query** for data fetching
- **Context API** for auth, promotions, and notifications state
- **AsyncStorage** for local persistence
- **expo-notifications** for push/local notifications
- **Poppins** Google Font for typography
- **Theme**: Navy blue (#0A1628) + Gold (#C9A84C)

### Backend (Express + TypeScript)
- **Google Sheets proxy**: Fetches CSV data from Google Sheets and parses it
- **Session-based auth**: Validates user credentials against Users sheet
- **express-session** for session management

## Key Features
- **Login**: Credentials validated against Google Sheets users data
- **Promotions Feed**: Hotels, destinations, air quotas, cruises from Google Sheets
- **Promotions Detail**: Full detail with share and reminder functionality
- **Notifications**: Local notifications for expiring promotions (7-day and 1-day warnings)
- **Profile**: User info, statistics, sheet URL management
- **Categories**: Filter promotions by type

## Google Sheets Data Format

### Sheet 1 - Promotions (GID: 1 by default, set PROMOS_GID env var)
Columns: `id, title/titulo, description/descripcion, category/categoria, destination/destino, price/precio, currency/moneda, expiryDate/vencimiento, imageUrl/imagen, details/detalles, highlighted/destacado, airline/aerolinea, cruiseCompany/naviera, nights/noches, departure/salida`

Categories: `hotel`, `destino`, `aereo`, `crucero`

### Sheet 2 - Users (GID: 0 by default, set USERS_GID env var)
Columns: `id, name/nombre, email, password/contraseña, phone/telefono, agency/agencia, role/rol`

## Environment Variables
- `SESSION_SECRET`: Session encryption secret
- `USERS_GID`: Google Sheets GID for users tab (default: 0)
- `PROMOS_GID`: Google Sheets GID for promotions tab (default: 1)

## File Structure
```
app/
  _layout.tsx          # Root layout with providers + auth redirect
  (auth)/
    _layout.tsx        # Auth stack layout
    login.tsx          # Login screen
  (tabs)/
    _layout.tsx        # Tab layout (NativeTabs / Tabs)
    index.tsx          # Home - promotions feed
    notifications.tsx  # Notifications center
    profile.tsx        # User profile + settings
  promotion/
    [id].tsx           # Promotion detail modal

context/
  auth-context.tsx     # User auth state
  promotions-context.tsx  # Promotions data from API
  notifications-context.tsx  # Local notifications management

components/
  PromotionCard.tsx    # Promotion card (featured / normal variants)

server/
  routes.ts            # API routes (auth, promotions proxy)
```

## Workflows
- **Start Backend**: `npm run server:dev` (port 5000)
- **Start Frontend**: `npm run expo:dev` (port 8081)
