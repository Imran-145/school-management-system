<div align="center">
  <h1>Scholarchy</h1>
  <p>An innovative, feature-rich School Management System designed to simplify access to educational resources and administrative services.</p>
</div>

<p align="center">
  <img src="https://github.com/user-attachments/assets/d955ad55-bdfa-435d-b73e-90549ab0a4de" alt="Scholarchy Cover" width="100%">
</p>

## About

Scholarchy is a modern web platform built to enhance the educational experience by streamlining administrative workflows and data management. It empowers administrators, teachers, and students with tailored dashboards:

- **Administrators** can efficiently manage school records, coordinate schedules, and perform bulk student data insertion via Excel uploads.
- **Teachers (Guru)** can track meeting grades, record daily attendance, manage exam scores, and generate official student report cards.
- **Students (Siswa)** have instant access to their grades, schedules, and can easily view or print their report cards.

---

## Test Account (Student)

- **Student ID (NIS)**: `20240031`
- **Password**: `2000-05-31`

---

## Key Features

### 👤 Administrator
- **Manage Core Data**: Create, read, update, and delete data for Students, Teachers, Classes, Subjects, and Schedules.
- **Export & Print**: Generate reports and print or export data to Excel format.
- **Bulk Imports**: Upload and import student databases instantly using Excel templates.

### 🧑‍🏫 Teacher (Guru)
- **Grade Management**: Input and manage meeting grades and exam scores.
- **Class Advisor (Wali Kelas) Extensions**:
  - Manage class-specific student list, daily attendance, and exam grades.
  - Export and print attendance and exam performance sheets.
  - Generate and print official student report cards (Rapor).

### 🎓 Student (Siswa)
- **Dashboard**: Track academic progress and average scores.
- **Schedule**: View up-to-date weekly class schedules.
- **Report Cards**: Access, download, and print academic report cards.

---

## Screenshots

### Admin Dashboard & Management
| | |
|:---:|:---:|
| ![Admin Dashboard](https://github.com/user-attachments/assets/03a5f838-8cdb-4937-9868-f7757d4f06be) | ![Student List](https://github.com/user-attachments/assets/6b3cd176-06b1-42a5-b776-1a5bea549ae0) |
| ![Excel Upload](https://github.com/user-attachments/assets/3aa7518e-9900-4a40-99d8-0f2399eb12cc) | ![Manual Add Student](https://github.com/user-attachments/assets/d20128d5-b930-4f3a-bbc8-fec5a813f747) |
| ![Teacher List](https://github.com/user-attachments/assets/e2d7b0a7-b8a9-4283-a7d5-2b601de6a05d) | ![Add Teacher](https://github.com/user-attachments/assets/6f3cc7c7-0e4a-4729-ab18-18e59c27cdde) |
| ![Schedule Management](https://github.com/user-attachments/assets/ed986b8b-1a69-41d5-a4f6-a9b7ba8ff41f) | ![Teacher Registration](https://github.com/user-attachments/assets/6f3cc7c7-0e4a-4729-ab18-18e59c27cdde) |

### Teacher Interface
| | |
|:---:|:---:|
| ![Teacher Dashboard](https://github.com/user-attachments/assets/415b6641-289f-434d-be2f-f680de3df46d) | ![Attendance Tracking](https://github.com/user-attachments/assets/e702c964-8d1b-4c16-b789-ef1a7cc01181) |
| ![Grades Entry](https://github.com/user-attachments/assets/80bc9c06-f4b2-440b-ac16-96759838441a) | ![Grades Overview](https://github.com/user-attachments/assets/b4eee000-c65c-4ad2-9d8d-6723002c2a12) |
| ![Report Card Preview](https://github.com/user-attachments/assets/6d8b3cd0-c070-409e-96c0-9fe7fddffcba) | ![Performance Chart](https://github.com/user-attachments/assets/a9269178-8c9c-420c-a1c6-a8ea8ceebea4) |
| ![Report Card Printout](https://github.com/user-attachments/assets/6edda21f-fc48-49e2-a6ea-e48e8366ac19) | ![Recap Scores](https://github.com/user-attachments/assets/637f3e2d-b193-4668-9fd3-5a9643e7259f) |
| ![Schedule View](https://github.com/user-attachments/assets/0091974e-d3a8-4bcf-ae32-e28c38a24305) | ![Holiday Config](https://github.com/user-attachments/assets/016101ca-e9a2-4f3d-8ec4-626f70a1ddf3) |
| ![National Holiday Config](https://github.com/user-attachments/assets/bc8eb5fd-3e69-4c66-b367-87a4672fd28d) | |

### Student Interface
| | |
|:---:|:---:|
| ![Student Dashboard](https://github.com/user-attachments/assets/4837d621-9746-40b0-bc46-286146a8abea) | ![Student Schedule](https://github.com/user-attachments/assets/b747ac55-ba64-41a8-ab29-f66d13a50362) |
| ![Student Report Card](https://github.com/user-attachments/assets/eb7bf63a-34de-4564-abc7-408e5156a656) | |

---

## Tech Stack

### Frontend
- **Framework**: Vite + React
- **Routing**: React Router DOM
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit
- **Forms**: React Hook Form (with validation)
- **Charts**: Recharts
- **HTTP Client**: Axios
- **Notifications**: Sonner (toasts)
- **Authentication**: Cookies

### Backend
- **Server**: Express.js (Node.js framework)
- **Database**: MongoDB + Mongoose (ODM)
- **Authentication**: JWT (JSON Web Tokens) & Bcrypt.js (password hashing)
- **CORS**: Cross-Origin Resource Sharing middleware
- **File Uploads**: Multer
- **Cloud Storage**: AWS S3 (for image/profile photo storage)
- **Process Manager**: Nodemon (development only)
- **Environment**: Dotenv

---

## Getting Started

### Prerequisites
Before you begin, ensure you have the following installed on your local machine:
- **Node.js**: [Download and install Node.js](https://nodejs.org/) (includes npm package manager)

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/anwarhakim31/School-Management.git
   cd School-Management
   ```

2. **Setup the Backend**
   ```bash
   cd backend
   npm install
   ```

3. **Setup the Frontend**
   ```bash
   cd ../frontend
   npm install
   ```

### Environment Configuration

Create a `.env` file in the **backend** directory:
```env
PORT=8080
JWT_KEY=your_jwt_secret_key
ORIGIN=http://localhost:5173
DATABASE_URL=your_mongodb_connection_string
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=your_aws_region
AWS_S3_BUCKET=your_s3_bucket_name
```

Create a `.env` file in the **frontend** directory:
```env
VITE_SERVER_URL=http://localhost:8080
```

### Running the Application

1. **Start the Backend Server** (from `/backend` directory):
   ```bash
   npm run dev
   ```

2. **Start the Frontend Development Server** (from `/frontend` directory):
   ```bash
   npm run dev
   ```

---

## Deployment
Build the production-ready assets by running `npm run build` in the frontend directory, then deploy the output `dist` folder along with the backend service to your hosting provider of choice.
