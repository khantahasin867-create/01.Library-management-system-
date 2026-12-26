<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=LibManager&fontSize=70&fontColor=ffffff&desc=Library%20Management%20System&descSize=22&descAlignY=62&fontAlignY=40" width="100%" alt="LibManager, Library Management System" />

**Manage books, students, and lending from one clean dashboard.**<br>
No server. No database. Just open it in your browser.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![LocalStorage](https://img.shields.io/badge/Storage-LocalStorage-4CAF50?style=for-the-badge)

![Last Commit](https://img.shields.io/github/last-commit/khantahasin867-create/01.Library-management-system-?style=flat-square)
![Repo Size](https://img.shields.io/github/repo-size/khantahasin867-create/01.Library-management-system-?style=flat-square)
![Stars](https://img.shields.io/github/stars/khantahasin867-create/01.Library-management-system-?style=flat-square)

[Features](#-features) • [Workflow](#-workflow) • [Getting Started](#-getting-started) • [Deployment](#-deployment) • [Author](#-author)

</div>

---

## ✨ Features

| Module | What you can do |
|---|---|
| 📊 **Dashboard** | See total, issued, and available books, total students, and recent activity |
| 📘 **Books** | Add, edit, delete, and search books by title, author, or category |
| 🎓 **Students** | Add, edit, delete, and search students by name, ID, or department |
| 🔄 **Issue & Return** | Issue and return books, track dates, and filter by status |
| 💾 **Persistence** | Data is saved in the browser using LocalStorage |
| ♻️ **Reset** | Restore the sample data with one click |
| 📱 **Responsive** | Designed for desktop, tablet, and mobile screens |

## 🔄 Workflow

```mermaid
flowchart LR
    A[📘 Add Books] --> C[📤 Issue Book]
    B[🎓 Add Students] --> C
    C --> D[📥 Return Book]
    C --> E[📊 Dashboard]
    D --> E
```

## 🛠 Tech Stack

- **HTML5** for structure
- **CSS3** for styling and responsive layout
- **JavaScript (Vanilla)** for application logic
- **LocalStorage** for data storage
- **[Font Awesome 6](https://fontawesome.com/)** for icons

## 📁 Project Structure

```
01.Library-management-system-/
├── index.html        # App layout, sections, and modals
├── css/
│   └── style.css     # Styles
├── js/
│   ├── storage.js    # LocalStorage data handling
│   └── app.js        # UI logic and events
└── README.md
```

## 🚀 Getting Started

You only need a modern web browser.

1. Clone the repository

   ```bash
   git clone https://github.com/khantahasin867-create/01.Library-management-system-.git
   ```

2. Go to the project folder

   ```bash
   cd 01.Library-management-system-
   ```

3. Open `index.html` in your browser.

## 🧭 How to Use

1. **Add books** from the *Books* section.
2. **Register students** from the *Students* section.
3. **Issue a book** by selecting a book, a student, and the dates.
4. **Return a book** from the *Issue & Return* section.
5. **Track activity** on the *Dashboard*.

> **Note:** Data is stored only in your own browser. Clearing browser data will remove it.

## 🌐 Deployment

To host with GitHub Pages:

1. Open the repository **Settings** and go to **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.

## 👤 Author

**[@khantahasin867-create](https://github.com/khantahasin867-create)**

---

<div align="center">

⭐ **If you find this project useful, consider giving it a star!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%" alt="" />

</div>
