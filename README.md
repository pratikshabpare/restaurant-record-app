# 🍽️ Restaurant Record Management App — Angular CRUD

An Angular application for managing restaurant business records with a clean UI, **Reactive Forms**, modal-based add/edit interactions, and full **CRUD operations** via a JSON Server REST API.

---

## 🚀 Features

- 📋 View all restaurant records in a structured table
- ➕ Add new restaurants via a **modal form** with Reactive Forms validation
- ✏️ Edit existing records inline with pre-filled form values
- 🗑️ Delete restaurant entries with instant UI refresh
- 🔄 Real-time data sync with JSON Server backend via Angular `HttpClient`
- 🔐 Login & Signup flow before accessing the dashboard
- 📱 Responsive layout with Bootstrap styling

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular, TypeScript |
| Forms | Angular Reactive Forms (FormBuilder, FormGroup) |
| HTTP | Angular HttpClient, RxJS Observables |
| Backend | JSON Server (Mock REST API) |
| Styling | Bootstrap |

---

## 📁 Project Structure

```
Marvellous Restaurant Record App/
├── src/
│   └── app/
│       ├── login/                    # Login page
│       ├── signup/                   # Signup page
│       ├── restaurent-dash/          # Main dashboard
│       │   ├── restaurent-dash.component.ts    # CRUD logic
│       │   ├── restaurent-dash.component.html  # UI template
│       │   └── restaurent.model.ts             # Data model
│       └── shared/
│           └── api.service.ts        # HTTP service layer
├── db.json                           # JSON Server database
└── package.json
```

---

## ⚙️ Setup & Run

### Prerequisites
- Node.js (v16+)
- Angular CLI (`npm install -g @angular/cli`)
- JSON Server (`npm install -g json-server`)

### Start JSON Server (Backend)
```bash
# From project root
json-server --watch db.json --port 3000
# API runs at http://localhost:3000/restaurents
```

### Start Angular App
```bash
npm install
ng serve
# App runs at http://localhost:4200
```

---

## 🔗 API Endpoints (JSON Server)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/restaurents` | Fetch all restaurant records |
| POST | `/restaurents` | Add a new restaurant |
| PUT | `/restaurents/:id` | Update a restaurant |
| DELETE | `/restaurents/:id` | Delete a restaurant |

---

## 🗂️ Data Model

```typescript
export class RestaurentData {
  id: number;
  name: string;
  email: string;
  mobile: string;
  address: string;
  services: string;
}
```

---

## 📸 Screenshots

> Coming soon — run the app locally to see it in action!

---

## 👨‍💻 Author

**Pratiksha Pare**  
GitHub: [@pratikshabpare](https://github.com/pratikshabpare)
