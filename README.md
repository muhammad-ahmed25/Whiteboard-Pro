# Whiteboard-Pro
# 🧠 Whiteboard Pro — Modern Drawing App (React + Canvas)

A modern **frontend-only** whiteboard built with **React (Vite)** and the **HTML5 Canvas API**.  
It includes drawing tools, shapes, text, highlighting, grid + snap, multi-page boards, save/load, export, and Figma-style zoom/pan.

---

## ✨ Features

### 🎨 Drawing Tools
- **Brush** (freehand drawing)
- **Highlighter** (semi-transparent thick marker)
- **Eraser** (true erase using canvas composite mode)

### 🔷 Shapes
- **Line**
- **Rectangle**
- **Circle**
- **Fill Shapes** toggle (filled rectangle/circle)
- **Border Toggle** (stroke on/off)

### 🔤 Text Tool
- Click on canvas → type text → place it anywhere

### 🧱 Grid & Snap
- Background **Grid toggle**
- **Snap-to-grid** toggle
- Adjustable grid size

### 🧩 Multi-Page Whiteboard
- 3 board pages (tabs)
- Each page keeps its own content + undo/redo history

### ♻️ History
- **Undo / Redo** per page
- Snapshot-based state for fast recovery

### 💾 Save / Load / Export
- **Save to LocalStorage**
- **Load from LocalStorage**
- **Export JSON** (vector-like board structure)

### 🔍 Zoom & Pan (Figma-style)
- **Mouse Wheel** = zoom in/out
- **Space + Drag** = pan
- **Right Click Drag** = pan
- **Reset View** button

### ⌨️ Keyboard Shortcuts
- **Ctrl + Z** → Undo  
- **Ctrl + Y** or **Ctrl + Shift + Z** → Redo  
- **Ctrl + S** → Save  
- **B** → Brush  
- **H** → Highlighter  
- **E** → Eraser  
- **L** → Line  
- **R** → Rectangle  
- **C** → Circle  
- **T** → Text  
- **G** → Grid toggle  
- **S** → Snap toggle  

---

## 🛠 Tech Stack
- **React (Vite)**
- **Canvas API**
- No backend required ✅

---

## 📁 Project Structure

```bash
whiteboard-app/
├─ src/
│  ├─ App.jsx        # main app (tools + canvas engine)
│  ├─ main.jsx       # React bootstrap
│  └─ index.css
├─ public/
├─ index.html
├─ package.json
└─ vite.config.js
🚀 Getting Started
1) Install dependencies
bash
Copy code
npm install
2) Run development server
bash
Copy code
npm run dev
Open:

text
Copy code
http://localhost:5173
3) Build for production
bash
Copy code
npm run build
4) Preview production build
bash
Copy code
npm run preview
🌍 Deployment
✅ Deploy on Netlify (easy)
Run:

bash
Copy code
npm run build
Upload the dist/ folder to Netlify.

✅ Deploy on Vercel
Import GitHub repo into Vercel

Build command: npm run build

Output directory: dist

📦 Export Format (JSON)
Export JSON contains:

Pages (Page 1–3)

Elements per page:

strokes (brush/highlighter/eraser)

shapes (line/rect/circle with fill/border)

text objects

Useful for:

Sharing boards

Future import feature

Saving to database later

🧠 Future Improvements (Ideas)
✅ Import JSON from file

🎯 Select / Move / Resize objects

🖼️ Export as PDF

🧑‍🤝‍🧑 Real-time collaboration (Socket.io / Firebase)

🧰 Shape rotation, arrows, sticky notes

🔒 Cloud save (auth + database)

📸 Screenshots
Add screenshots here after you take them.

Example:

md
Copy code
![Toolbar](./screenshots/toolbar.png)
![Canvas](./screenshots/canvas.png)
👤 Author
Built by Muhammad Ahmed
(Feel free to edit this section with your GitHub/LinkedIn links.)

📝 License
This project is open-source and free to use. Add a license if needed.

yaml
Copy code

---

If you want, I can also:
- create a **LICENSE** file (MIT),
- add a **screenshots folder structure**, and
- write a **perfect GitHub repo description + topics + tags**.
