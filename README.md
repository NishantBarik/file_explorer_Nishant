# File Explorer Application

## 🎯 Objective
To develop a **console-based File Explorer in C++** that allows users to perform essential file and directory operations through a Linux terminal interface.

This project interacts directly with the Linux file system and simulates basic functionalities of a GUI file explorer such as navigation, file manipulation, and searching.

---

## ⚙️ Features
- **List Files and Directories:** Display all items in the current directory.
- **Navigation:** Move forward and backward between directories.
- **File Operations:** Create, copy, delete, and rename files or folders.
- **Search Functionality:** Search for a specific file or directory by name.
- **Permission Management:** View and modify file permissions.
- **Keyboard-driven Interface:** Execute all operations from the terminal.

---

## 🧱 Project Structure
file_explorer_nishant/
│
├── main.cpp
├── Makefile
├── README.md


---

## 🧩 Installation & Execution
### Step 1: Compile the project
```bash
make

Run the File Explorer
./file_explorer

Available Commands

| Command             | Description                |
| ------------------- | -------------------------- |
| `ls`                | List files and directories |
| `cd <dir>`          | Change directory           |
| `cd ..`             | Go back one directory      |
| `copy <src> <dest>` | Copy a file                |
| `delete <filename>` | Delete a file              |
| `search <filename>` | Search for a file          |
| `exit`              | Exit the application       |

Example Output
/home/nishant/file_explorer >
ls
Documents  Downloads  main.cpp  Makefile
/home/nishant/file_explorer >

👨‍💻 Developer

Nishant Barik
Capstone Project – Linux OS
Department of Computer Science and Engineering
Regd no: 2241002042
Wipro Batch: 4

🏁 Conclusion

This File Explorer application provides a simple and efficient way to interact with the Linux file system using C++.
It demonstrates the integration of file handling, directory traversal, and user interaction within a console-based environment.


---

### 💾 To save this
1. In your terminal (inside `file_explorer_nishant` folder), run:
   ```bash
   nano README.md

