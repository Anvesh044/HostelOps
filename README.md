# 🏢 HostelOps

HostelOps is a full-stack complaint and operations management system built for hostel environments.  
It enables students to raise complaints and allows administrators to manage, analyze, and resolve them efficiently using a modern analytics dashboard.

---

## 🚀 Features

### 👨‍🎓 Student Portal
- Submit complaints with category and priority
- Track complaint status (Pending, In Progress, Resolved, Rejected)
- View complaint history
- Secure role-based authentication

### 🛠 Admin Dashboard
- View all complaints
- Filter by status, category, and priority
- Update complaint status
- Analytics Dashboard:
  - 📊 Complaints by Category (Bar Chart)
  - 🟣 Status Distribution (Pie Chart)
  - 🟡 Priority Breakdown (Donut Chart)
  - 📅 Dynamic Time Filter (Last 7 / 30 Days / All Time)
- 📥 Export complaints to CSV
- Unique student reporting statistics

---

## 📊 Analytics

The Admin dashboard provides:

- Real-time statistics
- Time-range based filtering
- Data visualization using Recharts
- Exportable complaint reports

---

## 🧠 Tech Stack

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- React Query
- Recharts

### Backend
- Node.js
- Express.js
- MongoDB
- JWT Authentication
- Role-based Access Control

---

## 🔐 Authentication

- Secure JWT-based authentication
- Role-based routes (Student / Admin)
- Protected dashboards
- Password hashing with bcrypt

---

## 📁 Project Structure


HostelOps/
│
├── hostelops-backend/
│ ├── controllers/
│ ├── models/
│ ├── routes/
│ ├── middleware/
│ └── config/
│
├── hostelops-frontend/
│ ├── src/
│ │ ├── components/
│ │ ├── pages/
│ │ ├── contexts/
│ │ ├── hooks/
│ │ ├── services/
│ │ └── utils/
│
├── README.md
└── .gitignore


---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Anvesh044/HostelOps.git
cd HostelOps
2️⃣ Backend Setup
cd hostelops-backend
npm install
npm run dev

Create a .env file inside hostelops-backend:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
3️⃣ Frontend Setup
cd hostelops-frontend
npm install
npm run dev

Frontend runs on:

http://localhost:8080

Backend runs on:

http://localhost:5000
📈 Future Improvements

Real-time updates using Socket.io

Admin internal notes

Email notifications

PDF report export

Deployment (Vercel + Render)

Performance optimization

👨‍💻 Author

Anvesh R Bekal
Full-Stack Developer | MERN Stack
GitHub: https://github.com/Anvesh044
