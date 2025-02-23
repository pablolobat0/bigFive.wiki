# 📖 **Introducción al Proyecto**

Bienvenido a la documentación del proyecto. Este repositorio es el resultado de un esfuerzo colaborativo para construir una aplicación moderna y eficiente. A continuación, se detallan las tecnologías utilizadas tanto en el **backend** como en el **frontend** para crear esta aplicación.

## 🛠️ **Tecnologías Utilizadas**

### **Backend**

El backend de este proyecto está desarrollado utilizando las siguientes tecnologías:

1. **FastAPI**  
   [FastAPI](https://fastapi.tiangolo.com/) es un framework moderno y rápido para construir APIs con Python. Es conocido por su facilidad de uso, rendimiento y soporte para la validación de datos y generación automática de documentación interactiva (Swagger).  
   - **Versión utilizada**: *última versión estable*  
   - **Características principales**:  
     - Basado en Python y diseñado para ser rápido.
     - Validación de datos automática.
     - Documentación interactiva (Swagger UI y ReDoc).

2. **Uvicorn**  
   [Uvicorn](https://www.uvicorn.org/) es un servidor ASGI (Asynchronous Server Gateway Interface) ultrarrápido y ligero que permite ejecutar aplicaciones Python asincrónicas, como las construidas con FastAPI.  
   - **Versión utilizada**: *última versión estable*  
   - **Características principales**:  
     - Alto rendimiento y soporte para aplicaciones asincrónicas.
     - Compatible con aplicaciones basadas en ASGI.

3. **OpenAI API**  
   La API de [OpenAI](https://openai.com/) se utiliza para integrar capacidades de IA, como procesamiento de lenguaje natural, en nuestra aplicación.  
   - **Versión utilizada**: *última versión estable*  
   - **Características principales**:  
     - Capacidades avanzadas de IA y procesamiento de lenguaje.
     - Modelos preentrenados como GPT-3 y Codex.

4. **Motor (MongoDB async driver)**  
   [Motor](https://motor.readthedocs.io/) es un cliente asíncrono para MongoDB que se utiliza para interactuar con bases de datos NoSQL de forma eficiente.  
   - **Versión utilizada**: *última versión estable*  
   - **Características principales**:  
     - Acceso asíncrono a MongoDB.
     - Compatible con FastAPI para manejar solicitudes simultáneas.

5. **PyJWT**  
   [PyJWT](https://pyjwt.readthedocs.io/) es una biblioteca para manejar JSON Web Tokens (JWT) en Python, utilizada para la autenticación y autorización en la API.  
   - **Versión utilizada**: *última versión estable*  
   - **Características principales**:  
     - Generación y verificación de tokens JWT.
     - Soporte para algoritmos de cifrado modernos.

6. **Passlib**  
   [Passlib](https://passlib.readthedocs.io/) es una biblioteca de hashing de contraseñas, utilizada para gestionar las contraseñas de forma segura en el backend.  
   - **Versión utilizada**: *última versión estable*  
   - **Características principales**:  
     - Soporte para múltiples algoritmos de hashing.
     - Integración con Python y frameworks web.

7. **Redis**  
   [Redis](https://redis.io/) es una base de datos en memoria, utilizada para almacenar sesiones y mejorar el rendimiento de la aplicación mediante el caching de datos frecuentes.  
   - **Versión utilizada**: *última versión estable*  
   - **Características principales**:  
     - Base de datos en memoria para caching.
     - Soporte para estructuras de datos avanzadas.

### **Frontend**

El frontend de este proyecto está construido utilizando tecnologías modernas de desarrollo web:

1. **React**  
   [React](https://reactjs.org/) es una de las bibliotecas más populares para la construcción de interfaces de usuario, desarrollada por Facebook. Facilita la creación de aplicaciones web dinámicas mediante el uso de componentes reutilizables.  
   - **Versión utilizada**: 19.0.0  
   - **Características principales**:  
     - Composición de UI mediante componentes reutilizables.
     - Re-renderiza solo los componentes que cambian, mejorando el rendimiento.

2. **Vite**  
   [Vite](https://vitejs.dev/) es un "build tool" ultrarrápido que proporciona una experiencia de desarrollo optimizada para proyectos de React. Permite una recarga más rápida y una construcción eficiente de la aplicación.  
   - **Versión utilizada**: 6.1.0  
   - **Características principales**:  
     - HMR (Hot Module Replacement) rápido.
     - Optimización de la construcción de la aplicación.

3. **TypeScript**  
   [TypeScript](https://www.typescriptlang.org/) es un superset de JavaScript que añade tipado estático a JavaScript, ayudando a detectar errores en tiempo de desarrollo y proporcionando una mejor experiencia de programación.  
   - **Versión utilizada**: ~5.7.2  
   - **Características principales**:  
     - Mejora la robustez del código con tipado estático.
     - Soporte para ES6+ y módulos.

4. **Tailwind CSS**  
   [Tailwind CSS](https://tailwindcss.com/) es un framework CSS de utilidad, lo que permite crear interfaces de usuario rápidamente sin escribir CSS personalizado.  
   - **Versión utilizada**: 3.x  
   - **Características principales**:  
     - Clases de utilidad para diseñar componentes sin salir del HTML.
     - Facilidad para la personalización de temas y estilos.

5. **Chart.js & React-Chart.js-2**  
   [Chart.js](https://www.chartjs.org/) es una librería de gráficos para visualización de datos en aplicaciones web.  
   [React-Chart.js-2](https://react-chartjs-2.js.org/) es un wrapper para usar Chart.js con React de manera sencilla.  
   - **Versión utilizada**:  
     - `Chart.js`: 4.4.8  
     - `React-Chart.js-2`: 5.3.0  
   - **Características principales**:  
     - Soporta gráficos interactivos como barras, líneas, radar y más.
     - Fácil integración con aplicaciones React.

6. **Framer Motion**  
   [Framer Motion](https://www.framer.com/motion/) es una librería de animaciones para React que permite crear transiciones fluidas y efectos visuales avanzados.  
   - **Versión utilizada**: 12.4.7  
   - **Características principales**:  
     - Animaciones y transiciones fluidas para mejorar la UX.
     - Facilita la creación de interacciones dinámicas.

7. **React Router**  
   [React Router](https://reactrouter.com/) es la librería estándar para la gestión de rutas en aplicaciones React. Permite la navegación dinámica y la manipulación de URL dentro de una aplicación de una sola página.  
   - **Versión utilizada**: 7.2.0  
   - **Características principales**:  
     - Enrutamiento declarativo en aplicaciones React.
     - Soporte para rutas anidadas y rutas dinámicas.
