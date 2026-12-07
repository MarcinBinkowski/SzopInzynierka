## Architecture
- Backend: Django REST Framework with PostgreSQL, Redis and Celery, Django-Allauth
- Frontend: React, TanStack Router, shadcn/UI, Material UI, TanStack Query, Zod and React Hook Form
- Mobile: React Native + Expo + React Native Paper, Zod, React Hook Form, TanStack Query
- API: OpenAPI/Swagger with automatic client generation (Orval)
- Payments: Stripe
- File storage: MinIO (product images)

## Users and permissions
- Three roles: Admin, Employee, User
- Profile created automatically on registration
- Complete profile required before placing an order
- Mobile app sessions stored in SecureStore
- Role-based access to endpoints

## Products and catalog
- Products with categories, tags and manufacturers
- Images: drag & drop upload, main image selection, sorting
- Prices and time-limited sales
- Product visibility (is_visible flag)
- Stock automatically decreased after purchase

## Orders and cart
- Availability validation
- Stock validation before payment
- Automatic status changes (PostgreSQL trigger)
- Shipment created automatically with the order
- Stripe integration
- Payment validation before the order is created
- Stock automatically decreased after a successful payment

## Coupons and promotions
- Coupons with expiry dates and usage limits (global and per user)
- Coupon usage validation

## Notifications
- Push notifications for the wishlist (product available / on sale)
- Notification history and configurable preferences

## Invoices
- Jinja2 invoice templates with validation
- Editing in Monaco Editor
- PDF generation (pdfkit/wkhtmltopdf)
- Invoices created automatically after an order
- Template preview in the admin panel (iframe)

## State management
- Zustand for global state (frontend)
- React Query for caching server responses
- Cache invalidation
- SecureStore for storing data on mobile

## Automation and integrations
- Celery tasks for asynchronous operations
- Automatic API client generation (OpenAPI + Orval)

## Additional
- Docker Compose for local development
- Makefile for automation on macOS
- Static files served through MinIO
