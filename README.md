# Placement Readiness System

A comprehensive web application for managing student placement readiness with performance tracking, test management, and analytics.

## Overview

This system provides a complete solution for educational institutions to track student progress, manage tests, and analyze performance data. It features role-based access for admins, teachers, and students with real-time analytics and reporting.

## 🚀 Features

### For Students
- **Performance Dashboard**: Interactive charts showing academic progress
- **Test Results**: Detailed grade analysis and subject-wise performance
- **Progress Tracking**: Monthly performance trends and grade distribution
- **Upcoming Tests**: Calendar view of scheduled assessments

### For Teachers  
- **Test Management**: Create, edit, and manage tests
- **Marks Entry**: Bulk marks entry with automatic grade calculation
- **Student Analytics**: View individual student performance
- **Subject Management**: Manage assigned subjects and classes

### For Administrators
- **User Management**: Add/remove students, teachers, and admins
- **Subject Administration**: Create subjects and assign teachers
- **System Analytics**: Institution-wide performance metrics
- **Reports & Insights**: Comprehensive reporting dashboard

## 🏗️ Tech Stack

### Backend
- **Node.js & Express**: RESTful API server
- **MongoDB**: Database with Mongoose ODM
- **JWT Authentication**: Secure token-based authentication
- **bcryptjs**: Password hashing and security
- **Express Validator**: Request validation middleware

### Frontend
- **React 19**: Modern UI framework with hooks
- **Vite**: Fast development and build tool
- **React Router 7**: Client-side routing
- **Tailwind CSS 4**: Utility-first styling
- **Recharts**: Data visualization and charts
- **Axios**: HTTP client for API communication

## 📦 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- Git

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd placement-system
```

2. **Setup Backend**
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your database credentials
npm run init-admin  # Creates default admin user
npm run dev
```

3. **Setup Frontend** (in a new terminal)
```bash
cd frontend
npm install
npm run dev
```



⚠️ **Please change the default password after first login!**

## 🔧 Configuration



## 📊 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - Student registration
- `GET /api/auth/profile` - Get user profile
- `GET /api/auth/verify` - Verify JWT token

### Admin Routes
- `GET /api/admin/users` - Get all users
- `POST /api/admin/teachers` - Create teacher
- `POST /api/admin/subjects` - Create subject
- `PUT /api/admin/users/:id` - Update user
- `DELETE /api/admin/users/:id` - Delete user

### Test Management
- `GET /api/tests` - Get all tests
- `POST /api/tests` - Create test
- `POST /api/tests/:id/marks` - Submit marks
- `GET /api/tests/:id/results` - Get test results

### Student Data
- `GET /api/students/dashboard` - Student dashboard
- `GET /api/students/results` - Student test results  
- `GET /api/students/performance` - Performance analytics

## 🎯 Key Features Explained

### Performance Analytics
- **Interactive Charts**: Built with Recharts for responsive data visualization
- **Subject-wise Analysis**: Performance breakdown by individual subjects
- **Grade Distribution**: Visual representation of grade patterns
- **Monthly Trends**: Time-based performance tracking

### Test Management System
- **Bulk Marks Entry**: Efficient grading for multiple students
- **Automatic Grade Calculation**: Based on customizable grading scales
- **Test Types**: Quiz, Midterm, Final, Assignment, Practical
- **Result Analytics**: Statistical analysis of test performance

### Role-Based Access Control
- **JWT Authentication**: Secure token-based authentication
- **Route Protection**: Frontend and backend route protection
- **Permission Management**: Granular permissions based on user roles

## 🔒 Security Features

- **Password Hashing**: bcryptjs with salt rounds for secure password storage
- **JWT Tokens**: Secure authentication with expiration handling
- **Input Validation**: Comprehensive validation on both frontend and backend
- **CORS Protection**: Properly configured CORS for secure cross-origin requests
- **SQL Injection Prevention**: MongoDB with parameterized queries

## 📈 Performance Optimizations

- **Database Indexing**: Optimized queries with proper indexing
- **Lazy Loading**: Code splitting for faster initial load times
- **Caching**: Intelligent caching strategies for API responses
- **Responsive Design**: Mobile-first approach for all devices

## 🚀 Deployment

### Backend Deployment
1. Set environment variables for production
2. Use PM2 or similar for process management
3. Configure reverse proxy (Nginx/Apache)
4. Set up SSL certificates
5. Configure MongoDB connection for production

### Frontend Deployment
1. Build the application: `npm run build`
2. Deploy the `dist` folder to web server
3. Configure client-side routing support
4. Update API URLs for production

## 🧪 Testing

### Backend Testing
```bash
cd backend
npm test
```

### Frontend Testing
```bash
cd frontend
npm test
```

## 📁 Project Structure

```
placement-system/
├── backend/                 # Node.js/Express API
│   ├── controllers/         # Route handlers
│   ├── middleware/          # Authentication & validation
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API route definitions
│   ├── config/             # Database configuration
│   ├── utils/              # Helper functions
│   └── server.js           # Main server file
├── frontend/               # React application
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── pages/          # Route components
│   │   ├── hooks/          # Custom hooks
│   │   ├── services/       # API services
│   │   └── utils/          # Helper functions
│   └── public/             # Static assets
└── README.md               # This file
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue on GitHub
- Check the documentation in each component
- Review the API documentation at `/api` endpoint

## 🔄 Changelog

### v1.0.0 (Current)
- Initial release with complete CRUD operations
- Role-based authentication system
- Performance analytics with charts
- Bulk marks entry system
- Responsive UI design
- Complete API documentation

---

**Built with ❤️ for educational institutions**
