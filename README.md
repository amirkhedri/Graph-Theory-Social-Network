# 🕸️ Social Network Project (Graph Theory)

**Developers:** Amir Hossein Saleh, Amir Mohammad Khedri, Sadra Khaleghi  
**Course:** Data Structures  
**University:** University of Isfahan  
**Semester:** Winter 1403 (2024)

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![GUI](https://img.shields.io/badge/Interface-Tkinter-green.svg)
![Structure](https://img.shields.io/badge/Data%20Structure-Graph%20%28Adjacency%20List%29-orange.svg)

## 📖 Project Overview
This project is a fully functional **Social Network Application** built to demonstrate practical applications of **Graph Data Structures**. 

It manages users as **Nodes** and their relationships (following/followers) as **Directed Edges**. The core feature is a **Smart Recommendation System** that suggests new friends based on the mathematical probability of familiarity (common connections).

## ✨ Key Features

### 🏗️ Data Structure Implementation
* **Graph Class:** Implements a custom `Graph` class using an **Adjacency List** to store user connections efficiently.
* **File Persistence:** Saves the graph structure (`connection.txt`) and user data (`information.txt`) to local storage, allowing data to persist between sessions.

### 🧠 Algorithms
* **Smart Recommendations:** Calculates similarity scores between users to suggest connections.
    * *Logic:* $\frac{\text{Common Followers}}{\text{Total Unique Followers}}$
    * Users with the highest intersection of shared connections are recommended first.
* **New User Discovery:** If no common connections exist, the system suggests recently joined users.

### 🖥️ Application Features (GUI)
* **User Management:** Register, Login, Edit Profile, Delete Account (Cascading delete removes user from Graph).
* **Social Interactions:** Follow/Unfollow users, View Profiles, Create/Edit/Delete Posts.
* **Visual Explorer:** View lists of Followers and Followings with interactive buttons.

## 🛠️ Installation & Usage

### Prerequisites
* Python 3.x
* `tkinter` (usually included with Python)

### Running the App
1.  Clone the repository:
    ```bash
    git clone [https://github.com/amirkhedri/Social-Network-Project.git](https://github.com/amirkhedri/Social-Network-Project.git)
    cd Social-Network-Project
    ```
2.  Run the main script:
    ```bash
    python main.py
    ```
3.  **Register** a new account to start building your graph!

## 🏗️ Project Structure

* `main.py`: The entry point and GUI Controller (Tkinter logic).
* `graph_class.py`: The backend logic defining the Graph structure (Add Node, Add Edge, Delete Node).
* `connection.py`: Helper module for rendering lists of followers/followings.

---
*Designed for the Data Structures Course - Dr. Afsaneh Fatemi*