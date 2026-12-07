# Sports Shop setup guide

Sports Shop is an e-commerce platform built with Django (backend), React (frontend) and React Native (mobile).
This guide describes how to prepare the environment and run each part of the application.

---

## Required software

### Core tools
- Docker Desktop
- Node.js (v18+)
- Python (v3.11+)

### Additional tools for the mobile app
- Xcode (macOS)
- Android Studio
- Expo CLI, installed globally:
  ```bash
  npm install -g @expo/cli
  ```

---

## Backend (Django + PostgreSQL + Redis + MinIO)
### Creating the environment (only needed on macOS when running notify.py)
```bash
cd backend
python/python3 -m venv .venv
source ./venv/bin/activate
pip install -r requirements.txt
```
### Starting the services
macOS only, additionally starts notify.py (the script that sends notifications).
```bash
cd backend
make up
```
or (other systems)
```bash
cd backend
docker-compose up
```

Once started, the backend runs on port 8000.
Swagger: [http://localhost:8000/api/schema/swagger-ui/](http://localhost:8000/api/schema/swagger-ui/)

---

### MinIO configuration: first start

After the first start, open the MinIO console and create a bucket for product images.

1. Go to [http://localhost:9001](http://localhost:9001)
2. Log in:
   - Login: `minioadmin`
   - Password: `minioadmin123`
3. Go to Buckets → Create Bucket
4. Name the bucket `product-images` and save

---

### Restoring the database backup in DBeaver

1. Start the backend (`make up`).
2. Open DBeaver and connect to PostgreSQL:
   - Host: `localhost`
   - Port: `5432`
   - User: `admin`
   - Password: `secret`
   - Database: `shopdjango`
3. Right-click the database → Tools → Restore
4. Select the backup file
5. Click Start and wait for it to finish

---

## Frontend (React + Vite)

### Installation
```bash
cd frontend
npm install
```

### Running
```bash
npm run dev
```

The frontend is available at: [http://localhost:3000](http://localhost:3000)

---

## Mobile (React Native + Expo)

### Preparation



### Stripe configuration

1. Create an account at [https://stripe.com/](https://stripe.com/)
2. Copy the keys from Developers → API keys
3. Add them to these files:
   - `backend/.env`:
     ```env
     STRIPE_SECRET_KEY=sk_test_...
     ```
   - `mobile/app.json` (`extra` section):
     ```json
     "stripePublishableKey": "pk_test_..."
     ```

Go to the directory:
```bash
cd mobile
```

Edit `mobile/app.json` and add the Stripe key in the `extra` section:
```json
{
  "expo": {
    "extra": {
      "stripePublishableKey": "pk_test_..."
    }
  }
}
```

### Installing dependencies
https://docs.expo.dev/
```bash
npm install
```

Additionally on macOS:
```bash
cd ios && pod install && cd ..
```

### Running
- iOS (simulator):
  ```bash
  npx expo start --ios
  ```
- Android (emulator):
  ```bash
  npx expo start --android
  ```


## Running the whole project

1. Backend:
   ```bash
   cd backend
   make up
   ```
2. Frontend:
   ```bash
   cd frontend
   npm run dev
   ```
3. Mobile:
   ```bash
   cd mobile
   npx expo start --ios   # or --android
   ```


## Testing

### Available users

- **admin@test.com**: test12345
- **employee@test.com**: test12345
- **user@test.com**: test12345


### Stripe payments
Card details:

- **Card Number**: `4242424242424242`
- **Expiry Date**: Any future MM/YY (e.g., `12/25`)
- **CVC**: Any 3-digit number (e.g., `123`)
