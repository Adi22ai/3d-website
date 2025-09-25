# 3D T-Shirt Customizer

A modern **3D T-Shirt customization web application** built with **Three.js**, **React**, and **Tailwind CSS**. Users can interact with a 3D t-shirt, change its color, and upload custom logos or textures to personalize the design in real-time.

---

## 🚀 Features

- **3D T-Shirt Viewer:** Rotate, zoom, and explore the t-shirt using OrbitControls.  
- **Color Picker:** Change t-shirt colors via buttons or a color picker.  
- **Logo/Texture Upload:** Upload custom images or logos and apply them on the t-shirt.  
- **Responsive UI:** Built with Tailwind CSS and modern glassmorphism design.  
- **Multi-Material Support:** Works with t-shirts having multiple materials.  

---

## 🎨 Technologies Used

- [Three.js](https://threejs.org/) – 3D rendering engine  
- [React](https://reactjs.org/) – Frontend library  
- [React Three Fiber](https://docs.pmnd.rs/react-three-fiber/getting-started/introduction) – React renderer for Three.js  
- [Drei](https://github.com/pmndrs/drei) – Useful helpers for React Three Fiber  
- [React Color](https://casesandberg.github.io/react-color/) – Color picker component  
- [Tailwind CSS](https://tailwindcss.com/) – Utility-first CSS framework  
- GLTF/GLB – 3D t-shirt model format  

---

## 📂 Project Structure

project_threejs_ai/
├─ public/
│ └─ tshirt.glb # 3D t-shirt model
├─ src/
│ ├─ App.jsx # Main React app
│ ├─ index.js # React DOM render
│ └─ index.css # Tailwind and custom styles
├─ package.json
├─ tailwind.config.js
└─ README.md



---

## ⚡ Installation & Setup

1. **Clone the repo**

```bash
git clone https://github.com/Adi22ai/3d-website.git
cd 3d-website
Install dependencies

npm install


Run the development server

npm start
