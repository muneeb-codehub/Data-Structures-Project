# GitHub Simulation Console Application

## Project Overview
This C++ console application simulates core GitHub functionalities using advanced data structures. The system implements a complete repository management platform where users can register, login, and manage their code repositories.

## 👥 Team Members
- **Muneeb Arif 22F-3881**
- **Abdullah Farooq 22F-3421**

## 🎯 Project Objectives
- Understand and apply various data structures in a software project
- Develop a console application in C++ that simulates key features of GitHub
- Enhance problem-solving and programming skills in a real-world application context

## 📚 Data Structures Used

### 1. **Hash Table**
- **Purpose:** User account management
- **Usage:** Efficient storage and retrieval of user credentials
- **Operations:** Registration, login/logout, profile access
- **Time Complexity:** O(1) average case for search, insert

### 2. **AVL Tree**
- **Purpose:** Repository organization
- **Usage:** Hierarchical structure for managing repositories
- **Operations:** Create, delete, search repositories
- **Time Complexity:** O(log n) for all operations

### 3. **Linked Lists**
- **Purpose:** File and commit management
- **Usage:** Store files within repositories and track commits
- **Operations:** Add files, delete files, commit tracking

### 4. **Graph (Adjacency List)**
- **Purpose:** Social networking features
- **Usage:** Represent user relationships (follow/unfollow)
- **Operations:** Add friends, unfollow, display followers

## ✨ Features Implemented

### 🔐 User Account Management
- ✅ User Registration with unique username
- ✅ Secure Login/Logout system
- ✅ Password authentication
- ✅ User profile viewing
- ✅ Data persistence in CSV files

### 📁 Repository Management
- ✅ Create new repositories
- ✅ Delete repositories
- ✅ Public/Private repository visibility
- ✅ Password protection for private repositories
- ✅ Fork public repositories from other users
- ✅ View repository statistics (files, commits, forks)

### 📄 File Operations
- ✅ Add files to repositories
- ✅ Delete files from repositories
- ✅ View file contents
- ✅ File content storage

### 💾 Commit System
- ✅ Commit changes to repositories
- ✅ Track commit history
- ✅ Display commit count per repository

### 👥 Social Features
- ✅ Follow other users
- ✅ Unfollow users
- ✅ Display friend/follower list
- ✅ View other users' profiles
- ✅ See public repositories of other users

### 📊 Statistics & Analytics
- ✅ Repository fork count
- ✅ File count per repository
- ✅ Commit count tracking
- ✅ Follower count display

## 🖥️ Expected Outputs

### Main Menu
```
================================
|     Repository Management    |
================================
| 1. Register                  |
| 2. Login                     |
| 3. Exit                      |
================================
Enter your choice: _
```

### Registration
```
User Registration
Enter username: Muneeb-Arif
Enter password: ****
User Muneeb-Arif registered successfully.
```

### Login Success
```
User Login
Enter username: Muneeb-Arif
Enter password: ****
Login successful. Welcome, Muneeb-Arif!
```

### User Dashboard (After Login)
```
=====================================
|      Repository Management        |
=====================================
| Menu:                             |
| 1. Create new repository          |
| 2. Add file to repository         |
| 3. Delete file from repository    |
| 4. Delete repository              |
| 5. Display contents of repository |
| 6. Fork repository                |
| 7. View user profile              |
| 8. Add Friend                     |
| 9. Un_Follow Friend               |
| 10. Display Friends               |
| 11. Commit repository             |
| 12. Display commit repository     |
| 13. Logout                        |
=====================================
Enter your choice: _
```

### Create Repository
```
Enter repository name to add: MyProject
Do you want to make the repository private or public?
Enter 1 for public, 0 for private: 1
Repository 'MyProject' created at index: 0
```

### Create Private Repository
```
Enter repository name to add: SecretProject
Do you want to make the repository private or public?
Enter 1 for public, 0 for private: 0
Enter the password for the private repository: ****
Repository 'SecretProject' created at index: 1
```

### Add File to Repository
```
Repositories:
0: MyProject
1: SecretProject
Enter the index of the repository to add the file: 0
Enter the name of the project to add: main.cpp
Enter the content of the file for project main.cpp:
#include <iostream>
File added to repository 'MyProject'.
```

### View Repository Contents
```
Enter repository index to display: 0
Contents of repository 'MyProject' at index 0:
Fork Count: 3
1. main.cpp
2. header.h
3. functions.cpp
Enter the project number you want to display (0 to return to the main menu): 1
Contents of project 'main.cpp':
#include <iostream>
int main() { return 0; }
```

### Fork Repository
```
Enter username to fork repository from: Abdullah-Farooq
Available public repositories:
0: WebApp
2: DataStructures
Enter the index of the repository to fork: 2
Repository 'DataStructures' forked successfully as 'DataStructures_forked'!
```

### View User Profile
```
Enter username to view profile: Abdullah-Farooq

========================================
         User Profile
========================================
Username: Abdullah-Farooq
========================================
Followers: 5
========================================

Public Repositories:
----------------------------------------
1. WebApp (3 files) - Forked 2 times
2. MobileApp (5 files)
3. DataStructures (8 files) - Forked 7 times
----------------------------------------
========================================
```

### Add Friend
```
Enter username of the friend you want to add: Ahsan-Saeed
Friend added successfully.
```

### Display Friends
```
Displaying Friends for Muneeb-Arif:
------------------------------------------
  - Abdullah-Farooq
  - Ahsan-Saeed
  - Ali-Chapri
------------------------------------------
```

### Commit Repository
```
Repositories:
0: MyProject
1: SecretProject
Enter the index of the repository to commit: 0
Contents of repository 'MyProject':
1. main.cpp
2. header.h
Enter the index of the project you want to commit: 1
Enter contents to commit to project 'MyProject1.txt': Added new feature
Successfully commit in the file !!!
```

### Display Commit Stats
```
committed repositories are:
Commits:
MyProject is committed 3 times.
WebApp is committed 5 times.
```

### Delete Repository
```
Your Repositories:
0: MyProject
1: SecretProject
2: TestRepo
Enter the index of the repository to delete: 2
Repository 'TestRepo' deleted successfully.
```

### Logout
```
User Muneeb-Arif logged out successfully.
```

## 📁 File Structure
```
├── Header.h          # Class declarations and structures
├── func.cpp          # Function implementations
├── main.cpp          # Main program entry point
├── users.csv         # User credentials storage
├── README.md         # Project documentation
└── Data Files (Auto-generated):
    ├── repositoryname<hash>.txt
    ├── privaterepository<hash>.txt
    ├── forkcount<hash>.txt
    ├── commitrepo<hash>.txt
    └── Friends<hash>.txt
```

## 🛠️ Technologies Used
- **Language:** C++
- **Concepts:** Object-Oriented Programming (OOP)
- **Data Structures:** Hash Tables, AVL Trees, Linked Lists, Graphs
- **File I/O:** CSV and text file handling
- **Platform:** Console Application (Windows)

## 🚀 How to Run

### Prerequisites
- C++ compiler (GCC, MinGW, or Visual Studio)
- Windows OS (uses windows.h library)

### Compilation
```bash
g++ main.cpp func.cpp -o github_simulator.exe
```

### Execution
```bash
./github_simulator.exe
```

## 📝 Key Functionalities

### Hash Table Implementation
- Custom hash function based on character sum modulo table size
- Collision handling using chaining (linked list)
- Efficient O(1) user lookup

### AVL Tree Implementation
- Self-balancing binary search tree
- Automatic rebalancing after insertions/deletions
- Four rotation types: LL, RR, LR, RL
- Guarantees O(log n) operations

### Graph Implementation
- Adjacency list representation
- Directed edges for follow relationships
- Efficient friend list traversal

## 🎓 Learning Outcomes
1. Practical implementation of multiple data structures
2. Understanding trade-offs between different data structures
3. File handling and data persistence
4. Object-oriented design principles
5. Real-world application development
6. User input validation and error handling

## 🔒 Security Features
- Password protection for private repositories
- User authentication system
- Private repository access control
- Secure data storage

## 🌟 Advanced Features
- Fork count tracking
- Repository statistics
- User profile analytics
- Commit history
- Social networking graph

## 📊 Complexity Analysis

| Operation | Data Structure | Time Complexity |
|-----------|---------------|-----------------|
| User Login | Hash Table | O(1) average |
| Repository Search | AVL Tree | O(log n) |
| Add File | Linked List | O(1) |
| Add Friend | Graph | O(1) |
| Display Friends | Graph | O(V+E) |

## 🐛 Known Limitations
- Maximum 100 users per hash table bucket
- Maximum 100 repositories per user
- Text-based file storage (not CSV for all data)
- No encryption for passwords
- Console-based interface only

## 🔮 Future Enhancements
- Implement GUI using Windows Forms
- Add encryption for sensitive data
- Implement pull requests feature
- Add branch management
- Implement merge functionality
- Add search functionality for repositories
- Real-time collaboration features

## 📧 Contact
- **Email:** muneebarif226@gmail.com
- **GitHub:** muneeb-codehub

## 📜 License
This project is created for educational purposes as part of Data Structures course.

---

**Note:** This is a semester project demonstrating the practical application of data structures in simulating a real-world version control system similar to GitHub.
