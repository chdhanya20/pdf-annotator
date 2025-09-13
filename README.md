 PDF Annotator Full-Stack Application

 Overview
A full-stack application that allows users to upload PDFs, highlight text, and persist annotations. Each PDF and its highlights are tracked with UUIDs. 

 Features
- User registration and login (JWT-based)
- Upload PDFs and store them on server
- Highlight text in PDF with metadata
- Restore highlights automatically
- Dashboard with user's PDF library
- Backend APIs for authentication, PDF and highlight management

 Tech Stack
- Frontend: React, react-pdf, Axios
- Backend: Node.js, Express, MongoDB, multer
- Authentication: JWT
- PDF storage: Local file system
- UUIDs: Unique PDF identification

 Setup Instructions
Backend
1. Navigate to `backend` folder
2. Install dependencies: `npm install`
3. Create `.env` file (see `.env.example`)
4. Run server: `npm run dev`

 Frontend
1. Navigate to `frontend` folder
2. Install dependencies: `npm install`
3. Create `.env` file (see `.env.example`)
4. Run frontend: `npm start`

 Database Setup
- MongoDB collections: Users, PDFs, Highlights
- Each PDF linked to a user via userId
- Each highlight linked to user and PDF via pdfUuid

 Notes
- PDFs stored locally in the `uploads/` directory
- Highlights saved in MongoDB with metadata including page number and bounding box
- JWT token required for all protected endpoints
