# QCM Generator

## Description
A full-stack application for generating and managing quizzes.

## Technologies Used
- Backend: Node.js, Express, MongoDB
- Frontend: React, TypeScript, Tailwind CSS
- Docker

## Getting Started

### Prerequisites
- Node.js
- MongoDB
- Docker

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/aaaaaaaaaaaaa42/qcm-generator.git
   cd qcm-generator
   ```

2. For the Backend:
  src/
├── server.ts
├── config/database.ts
├── models/
│   ├── User.ts
│   ├── Course.ts
│   └── Quiz.ts
├── controllers/
│   ├── authController.ts
│   ├── courseController.ts
│   └── dashboardController.ts
├── routes/
│   ├── auth.ts
│   ├── courses.ts
│   └── dashboard.ts
├── middleware/
│   ├── auth.ts
│   └── errorHandler.ts
└── services/
    ├── qcmGenerator.ts
    └── documentParser.ts

3. For the Frontend:
 src/
├── pages/
│   ├── Dashboard.tsx
│   ├── CoursesPage.tsx
│   ├── QuizPage.tsx
│   ├── UploadCoursePage.tsx
│   ├── LoginPage.tsx
│   └── SettingsPage.tsx
├── components/
│   ├── FileUpload.tsx
│   ├── QCMDisplay.tsx
│   └── ui/ (shadcn components)
├── contexts/
│   └── AuthContext.tsx
└── lib/
    └── api.ts

4. To run using Docker:
   ```bash
   docker-compose up
   ```

## License
This project is licensed under the MIT License.
