📸 Instagram Clone
A full-stack Instagram Clone built using modern web technologies. This project replicates the core functionality of Instagram, allowing users to create accounts, share photos, interact with posts, and connect with other users.

🚀 Features
🔐 Authentication
User Registration
User Login & Logout
JWT Authentication
Password Encryption using Bcrypt
👤 User Profile
Create and Edit Profile
Upload Profile Picture
Add Bio and Personal Information
View User Posts
📷 Posts
Create New Posts
Upload Images
Delete Posts
Like and Unlike Posts
View News Feed
🤝 Social Features
Follow and Unfollow Users
View Followers & Following
Explore User Profiles
Real-Time Updates
📱 Responsive Design
Mobile Friendly Interface
Tablet & Desktop Support
🛠️ Tech Stack
Frontend
React.js
Tailwind CSS
React Router DOM
Axios
Backend
Node.js
Express.js
Database
MongoDB
Mongoose
Authentication
JWT (JSON Web Token)
Bcrypt.js
Media Storage
Cloudinary
📂 Project Structure
instagram-clone/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── context/
│       ├── services/
│       └── App.js
│
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── config/
│   └── server.js
│
├── .env
├── package.json
└── README.md
⚙️ Installation
1. Clone the Repository
git clone https://github.com/your-username/instagram-clone.git
cd instagram-clone
2. Install Backend Dependencies
cd backend
npm install
3. Install Frontend Dependencies
cd frontend
npm install
🔑 Environment Variables
Create a .env file in the backend folder:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
▶️ Running the Application
Start Backend Server
cd backend
npm run dev
Start Frontend Server
cd frontend
npm start
Frontend:

http://localhost:3000
Backend:

http://localhost:5000
📡 API Routes
Authentication
POST /api/auth/register
POST /api/auth/login
Users
GET    /api/users/:id
PUT    /api/users/:id
Posts
POST   /api/posts
GET    /api/posts
DELETE /api/posts/:id
PUT    /api/posts/:id/like
📸 Screenshots
Login Page
Add screenshot here

Home Feed
Add screenshot here

Profile Page
Add screenshot here

Create Post Page
Add screenshot here

🔒 Security Features
Password Hashing with Bcrypt
JWT Authentication
Protected Routes
Input Validation
Secure Environment Variables
🎯 Future Enhancements
Instagram Stories
Reels Feature
Direct Messaging
Push Notifications
Dark Mode
Real-Time Chat
Saved Posts
Search Functionality
🤝 Contributing
Contributions are welcome!

Fork the repository
Create your feature branch
git checkout -b feature-name
Commit your changes
git commit -m "Add new feature"
Push to the branch
git push origin feature-name
Open a Pull Request
📄 License
This project is licensed under the MIT License.

⭐ Support
If you found this project helpful, please give it a ⭐ on GitHub.

👨‍💻 Author
Developed with ❤️ by Sahil
