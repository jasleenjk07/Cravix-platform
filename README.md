# Cravix Platform

Cravix is a campus food pre-ordering platform that helps university students skip long canteen queues by ordering ahead and picking up food during lecture breaks. This repository brings together the **mobile app** and **API backend** as a single workspace.

## Problem

During short lecture breaks, students often wait in long lines at campus canteens, wasting time and sometimes missing meals entirely.

## Solution

Students can browse menus, add items to a cart, choose a pickup time slot, and place pre-orders in advance. Vendors see upcoming orders by slot and can mark them as prepared so food is ready when students arrive.

## Target Users

- University and college students
- Campus canteen vendors

## Repository Structure

This project uses [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) for the mobile app and backend:

| Path | Description |
|------|-------------|
| [`app/`](app/) | Kotlin Multiplatform mobile app (Android & iOS) with Compose Multiplatform |
| [`backend/`](backend/) | FastAPI REST API, PostgreSQL, Redis, and Celery workers |

Submodule sources:

- **App:** [Cravix-Android-App](https://github.com/jasleenjk07/Cravix-Android-App)
- **Backend:** [campus-food-preorder](https://github.com/jasleenjk07/campus-food-preorder)

## Tech Stack

| Layer | Technologies |
|-------|----------------|
| Mobile | Kotlin Multiplatform, Compose Multiplatform, Ktor |
| Backend | Python, FastAPI, SQLAlchemy, Alembic |
| Data | PostgreSQL, Redis |
| Background jobs | Celery |
| Infrastructure | Docker Compose |

## Features

### Students

- Register and log in
- Browse canteen menu
- Cart and checkout
- Select break / pickup time slots
- View order status

### Vendors

- Log in
- Manage menu items
- View upcoming orders by time slot
- Mark orders as prepared

## Getting Started

### Clone the repository

Clone with submodules so both `app` and `backend` are populated:

```bash
git clone --recurse-submodules https://github.com/jasleenjk07/Cravix-platform.git
cd Cravix-platform
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

### Backend

From the `backend` directory, start PostgreSQL, Redis, and the API with Docker Compose:

```bash
cd backend
docker compose up --build
```

The API runs at `http://localhost:8000`. A health check is available at `GET /`.

Copy or create `backend/backend/.env` as needed for local development. See [backend/README.md](backend/README.md) and [backend/docs/API.md](backend/docs/API.md) for API details.

### Mobile app

The mobile client targets **Android** and **iOS** and talks to the backend at `/api/v1` (default base URL for the Android emulator: `http://10.0.2.2:8000`).

**Android** — from the `app` directory:

```bash
cd app
./gradlew :composeApp:assembleDebug
```

Run the app from Android Studio using the `composeApp` configuration.

**iOS** — open `app/iosApp` in Xcode and run the `iosApp` scheme, or use the run configuration in your IDE.

See [app/README.md](app/README.md) for Kotlin Multiplatform project layout (`composeApp`, `shared`, `iosApp`).

## API Overview

Base path: `/api/v1`

| Area | Prefix |
|------|--------|
| Auth | `/api/v1/auth` |
| Users | `/api/v1/users` |
| Menu | `/api/v1/menu` |
| Cart | `/api/v1/cart` |
| Orders | `/api/v1/orders` |
| Pickup | `/api/v1/pickup` |
| Vendor | `/api/v1/vendor` |
| Home | `/api/v1/home` |

Full endpoint documentation: [backend/docs/API.md](backend/docs/API.md).

## Project Status

MVP — in active development.

## License

See individual submodule repositories for license information.
