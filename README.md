# 💽 Disk Scheduling Simulator

An interactive, browser-based simulator that visualizes and compares **6 disk scheduling algorithms** side-by-side. Built as an OS Lab project.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 🚀 Live Demo

👉 [**Open Simulator**](https://your-username.github.io/disk-scheduling-simulator/disk_scheduling.html)

> Replace `your-username` with your actual GitHub username after enabling GitHub Pages.

---

## 📸 Preview

> Run all 6 algorithms at once, see the seek path chart, step-by-step movements, and the optimal algorithm highlighted automatically.

---

## ✨ Features

- ▶ **Run All 6 Algorithms** at once with a single click
- 🏆 **Auto-detects the Best Algorithm** (least total head movement)
- 📊 **Seek Path Visualization** — canvas-based animated chart
- 🔢 **Step-by-Step Table** — shows every head movement with distance
- 📐 **Summation Formula** display for each algorithm
- 🏅 **Efficiency Ranking** — all algorithms ranked by performance
- 📱 **Fully Responsive** — works on mobile and desktop

---

## 🧮 Algorithms Implemented

| Algorithm | Full Name | Description |
|-----------|-----------|-------------|
| **FCFS** | First Come First Serve | Handles requests in arrival order |
| **SSTF** | Shortest Seek Time First | Always picks the nearest request |
| **SCAN** | Elevator Algorithm | Sweeps back and forth across the disk |
| **C-SCAN** | Circular SCAN | Sweeps in one direction, jumps back to start |
| **LOOK** | LOOK Algorithm | Like SCAN but only goes as far as needed |
| **C-LOOK** | Circular LOOK | Like C-SCAN but only goes as far as needed |

---

## 🛠️ How to Use

1. Enter the **Request Queue** (comma-separated cylinder numbers)
2. Set the **Initial Head Position**
3. Set the **Disk Size** (number of cylinders)
4. Click **▶ Run Comparison**
5. Click any algorithm card to see its detailed seek path and steps

**Default Example:**
- Request Queue: `98, 183, 37, 122, 14, 124, 65, 67`
- Initial Position: `53`
- Disk Size: `200`

---

## 📂 Project Structure

```
disk-scheduling-simulator/
│
├── disk_scheduling.html   # Main simulator (single-file app)
├── README.md              # Project documentation
├── LICENSE                # MIT License
└── .gitignore             # Git ignore rules
```

---

## 🖥️ Run Locally

No installation needed! Just open the file in any browser:

```bash
git clone https://github.com/your-username/disk-scheduling-simulator.git
cd disk-scheduling-simulator
# Open disk_scheduling.html in your browser
```

Or simply double-click `disk_scheduling.html`.

---

## 📖 Concepts Covered

- Operating Systems — Disk I/O Scheduling
- Seek Time Optimization
- Algorithm Comparison & Analysis
- Canvas-based Data Visualization

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙋 Author

Made with ❤️ as part of an **OS Lab Task**

> ⭐ If you found this useful, consider giving it a star!
