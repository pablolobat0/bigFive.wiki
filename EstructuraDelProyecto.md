# 📂 **Estructura del Proyecto**

Este es un resumen de la estructura de carpetas y archivos del proyecto, con una breve descripción de su propósito.

## 🗂️ **Estructura de Carpetas**

```
hackathon/
├── backend/
│   ├── app/                → Código del backend (FastAPI)
│   ├── Dockerfile          → Dockerfile para el backend
│   ├── requirements.txt    → Dependencias de Python
│   └── docker-compose.yml  → Configuración de Docker para el backend
├── frontend/
│   ├── src/                → Código fuente del frontend (React)
│   │   ├── components/     → Componentes reutilizables (Botones, Formularios, etc.)
│   │   ├── pages/          → Páginas principales de la aplicación
│   │   ├── assets/         → Imágenes, fuentes y otros recursos estáticos
│   │   └── App.tsx         → Componente principal del frontend
│   ├── package.json        → Dependencias de Node.js y scripts
│   └── vite.config.ts      → Configuración de Vite
├── docker-compose.yml      → Archivo de configuración de Docker para los servicios
└── README.md               → Documentación del proyecto
```
---

## 🗂️ **Descripción de Carpetas y Archivos Importantes**

### **`backend/`**
- **`app/`**: Contiene el código de la aplicación de backend, desarrollada con FastAPI. Aquí se encuentran las rutas, modelos y servicios de la API.
- **`Dockerfile`**: Configuración del contenedor Docker para el backend.
- **`requirements.txt`**: Lista de dependencias necesarias para el backend.
- **`docker-compose.yml`**: Archivo de configuración de Docker que define los servicios necesarios para el backend (base de datos, API, etc.).

### **`frontend/`**
- **`src/`**: Contiene el código fuente del frontend desarrollado con React.
  - **`components/`**: Carpeta donde se encuentran los componentes reutilizables, como botones, formularios, modales, etc.
  - **`pages/`**: Contiene las páginas principales de la aplicación como la vista del usuario o del coach.
  - **`assets/`**: Imágenes, fuentes y otros recursos estáticos.
- **`package.json`**: Archivo que contiene las dependencias de Node.js y los scripts utilizados por la aplicación.
- **`vite.config.ts`**: Configuración de Vite, el bundler y servidor de desarrollo utilizado en el frontend.

### **`docker-compose.yml`**
- Configura todos los servicios (backend, base de datos, frontend) para que se ejecuten de manera conjunta en contenedores Docker. Este archivo es esencial para la ejecución en contenedores.

---

### **Conclusión**
La estructura del proyecto está organizada para separar claramente el código del backend y frontend, y la configuración de Docker asegura que todo se pueda ejecutar de manera fácil y aislada, sin necesidad de preocupaciones por la configuración del entorno en tu máquina.

Esta estructura modular facilita la colaboración y el mantenimiento a medida que el proyecto crece.
