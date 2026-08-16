# MediCare — Full Stack Doctor Appointment System

## Technology Stack
- **User Frontend**: React + Vite (Port `5173`)
- **Admin Frontend**: React + Vite (Port `5174`)
- **Backend API**: Node.js + Express (Port `5000`)
- **Database**: MySQL (`doctor_appointment`)
- **Authentication**: JWT & bcryptjs

---

## Getting Started

### 1. Database Setup
Make sure MySQL service is running. Import the database schema and initial data:
- Import [`database/schema.sql`](file:///f:/das/doctor-appointment-system/database/schema.sql) into MySQL.
- Or seed fresh data directly using:
  ```bash
  cd server
  npm run seed
  ```

### 2. Configure Environment
Check [`server/.env`](file:///f:/das/doctor-appointment-system/server/.env) and ensure `DB_USER` and `DB_PASSWORD` match your local MySQL credentials:
```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=doctor_appointment
JWT_SECRET=medicare_change_this_secret_please
CLIENT_URL=http://localhost:5173
ADMIN_CLIENT_URL=http://localhost:5174
```

### 3. Run Applications
Open 3 separate terminal tabs:

**Terminal 1 (Backend Server):**
```bash
cd server
npm install
npm run dev
```

**Terminal 2 (User Client):**
```bash
cd client
npm install
npm run dev
```

**Terminal 3 (Admin Client):**
```bash
cd admin-client
npm install
npm run dev
```

---

## Demo Login Credentials

| Role | Email | Password | Quick Login / Notes |
| :--- | :--- | :--- | :--- |
| **System Admin** | `admin@example.com` | `Admin@12345` | Admin portal access |
| **Doctor** | `doctor@example.com` | `Doctor@12345` | Dr. Ahmed Rahman (Cardiology) |
| **Patient** | `patient@example.com` | `Patient@12345` | Demo Patient |
| **Patient (Mukta)** | `mukta@gmail.com` | `Mukta@12345` | Mukta Akter |

*Note: 1-Click quick fill buttons are available directly on the login page.*
