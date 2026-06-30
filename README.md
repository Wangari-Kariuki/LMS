# Learning Management System

A Learning Management System (LMS) built during the Power Learn Project software development program. This application provides user authentication, course management, and a leaderboard system.

## Project Overview

The Learning Management System is a web-based application that allows students to:
- Register and login with secure authentication
- Select their preferred courses
- View course content
- Track their progress on a leaderboard
- Access a personalized dashboard

## Technology Stack

### Backend
- **Node.js** with Express.js server framework
- **Firebase Authentication** for secure user authentication
- **Firebase Firestore** for cloud database
- **Body Parser** and Express JSON middleware for request handling

### Frontend
- **HTML5** for page structure
- **CSS3** for styling and responsive design
- **JavaScript** (Vanilla) for frontend interactions
- **Firebase SDK** for client-side authentication and data operations

## Original Hackathon Project Requirements

This project was originally created as a hackathon challenge with the following requirements:

### Hackathon Tasks
The original hackathon instructions were to complete the following tasks:
1. **Create functionality for the logged-in user to select their preferred courses**
2. **Store the selection in the database**
3. **Create a page where the selected courses for each specific logged-in user is displayed**

## Key Changes & Features Implemented

### 1. Firebase Integration
- **Replaced MySQL database with Firebase Firestore** for cloud-based data storage
- Integrated Firebase Authentication for secure user sign-up and login
- Cloud-based user data storage with automatic synchronization
- **Status**: ✅ Completed - All user selections are now stored in Firebase Firestore

### 2. Authentication System
- **Registration functionality** (`register.js`): New users can sign up with email and password
- **Login system**: Secure user authentication via Firebase Auth
- **User profiles**: Store user information (first name, last name, email) in Firestore
- **Status**: ✅ Completed - Full authentication system implemented

### 3. Dashboard & Course Selection ⭐ (Hackathon Requirement #1)
- **User Dashboard** (`dashboard.html`): Personalized welcome page for logged-in users
- **Course Selection Form**: Students can select preferred courses (Biology, Physics, Mathematics, Chemistry)
- **Subject Management** (`add_course.js`): Add and manage selected subjects to user profiles
- **Course Display**: Navigation links to course content pages
- **Status**: ✅ Completed - Users can now select their preferred courses

### 4. Database Storage ⭐ (Hackathon Requirement #2)
- Selected courses are stored in Firebase Firestore under each user's profile
- Database structure includes a `subjects` array field for each user
- Real-time synchronization between frontend and cloud database
- **Status**: ✅ Completed - Selections are persisted in the database

### 5. User-Specific Course Display ⭐ (Hackathon Requirement #3)
- Dashboard displays personalized welcome message with user's full name
- Navigation section shows links to all selected courses
- Users can see their course selections on their dashboard
- **Status**: ✅ Completed - Each user sees their selected courses

### 6. Frontend Pages & Components
- **index.html**: Main landing page with registration and login forms
- **signup.html**: Dedicated sign-up page with enhanced form handling
- **dashboard.html**: User dashboard with course selection interface
- **course-content.html**: Course content and learning materials
- **leader-board.html**: Leaderboard displaying top performers
- **style.css**: Comprehensive styling for all pages
- **script.js**: Core JavaScript functionality for frontend interactions

### 7. Database Structure (Firestore)
- **Users Collection**: Stores user authentication data and profile information
  - Fields: email, firstName, lastName, subjects
- **Leaderboard Collection**: Tracks user scores and rankings
  - Fields: name, score
- **Courses Collection**: Available courses in the system
  - Fields: name, description

## Project Structure

```
.
├── index.html              # Main landing page
├── signup.html             # Sign-up page
├── dashboard.html          # User dashboard
├── course-content.html     # Course content page
├── leader-board.html       # Leaderboard page
├── server.js               # Express server configuration
├── script.js               # Main frontend JavaScript
├── register.js             # Firebase registration logic
├── add_course.js           # Course/subject management
├── style.css               # Stylesheet
└── README.md               # Project documentation
```

## Setup & Installation

### Prerequisites
- Node.js and npm installed
- Firebase project created

### Current Setup (With Firebase)

1. **Clone the repository**
```bash
git clone https://github.com/lugaye/lms.git
cd lms
```

2. **Install dependencies**
```bash
npm install express mysql ejs bcryptjs express-session express-validator body-parser
```

3. **Configure Firebase**
   - Update Firebase configuration in `register.js` and `add_course.js` with your Firebase project credentials
   - Firebase config includes: apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId

4. **Run the server**
```bash
node server.js
```

5. **Access the application**
   - Open your web browser and navigate to `http://localhost:3000`

### Original Project Setup (Reference - MySQL)

For reference, the original project used MySQL. Here were the original setup steps:

#### Step 1: Project Setup
```bash
# Create a new directory for your project and navigate into it
mkdir learning-management-app
cd learning-management-app

# Initialize a new Node.js project
npm init -y

# Install necessary dependencies
npm install express mysql ejs bcryptjs express-session express-validator
```

#### Step 2: MySQL Database Setup (Original)
Create a MySQL database named `learning_management` with the following tables:

**Users table:**
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) UNIQUE,
    password VARCHAR(255),
    email VARCHAR(255) UNIQUE,
    full_name VARCHAR(255)
);
```

**Courses table:**
```sql
CREATE TABLE courses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255)
);

INSERT INTO courses (name) VALUES
('Introduction to HTML'),
('CSS Fundamentals'),
('JavaScript Basics');
```

**Leaderboard table:**
```sql
CREATE TABLE leaderboard (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    score INT
);

INSERT INTO leaderboard (name, score) VALUES
('John Doe', 100),
('Jane Smith', 90),
('Michael Brown', 85),
('Emily Jones', 80);
```

#### Step 3: Original Frontend Setup
- Create `index.html` for the frontend
- Create `course-content.html` for the course content
- Create `leader-board.html` for the leaderboard
- Create `style.css` for styling
- Create `script.js` for frontend interactions

#### Step 4: Testing
Open your web browser and navigate to `http://localhost:3000`

## Features

- ✅ User Registration and Authentication
- ✅ Secure Login System
- ✅ Personalized User Dashboard
- ✅ Course Selection & Management
- ✅ Leaderboard System
- ✅ Responsive Design
- ✅ Cloud-based Data Storage (Firebase Firestore)
- ✅ Real-time Data Synchronization

## Development History

### Major Updates
- **Latest**: Firebase integration and cloud-based backend
- **Recent**: Dashboard implementation with course selection
- **Core**: User authentication system and frontend pages
- **Initial**: Project setup and basic structure

## Future Enhancements

Potential features for future development:
- Progress tracking for each course
- Quiz and assessment system
- Video lecture integration
- Real-time notifications
- User profile customization
- Course completion certificates
- Discussion forums

## Contributing

To contribute to this project:
1. **Fork this repository** and clone it to your local machine
2. **Create a new branch** with your GitHub username (`git checkout -b username`)
3. Make your changes and commit them
4. Push to your branch
5. Create a Pull Request

## Submission Guidelines

When submitting changes:
1. Ensure all code follows the project's style guidelines
2. Test all functionality before submitting
3. Include descriptive commit messages
4. Update documentation as needed
5. For hackathon participants: Complete all required tasks before submission

## Collaboration

This project is built in collaboration during the Power Learn Project software development program.

## License

This project is open source and available under the MIT License. 
Commit your changes and push them to your forked repository. 
Submit a pull request to the main repository for review.

Happy hacking! 🚀
