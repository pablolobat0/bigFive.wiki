# 🛠️ **Instalación**

Para configurar y ejecutar este proyecto localmente, sigue los pasos detallados a continuación. Este proyecto utiliza Docker para facilitar su configuración y ejecución en diferentes entornos.

## 1. Clonar el repositorio
Primero, clona este repositorio a tu máquina local:

```
git clone https://github.com/pablolobat0/hackathon.git
cd hackathon
```

## 2. Configurar Docker

Este proyecto utiliza **Docker** para gestionar los contenedores necesarios para la ejecución del backend y frontend. Asegúrate de tener Docker instalado en tu máquina.

Si no tienes Docker, puedes descargarlo e instalarlo desde [aquí](https://www.docker.com/products/docker-desktop).

### Paso 1: Construir y levantar los contenedores
En el directorio raíz del proyecto, ejecuta el siguiente comando para construir y levantar los contenedores de Docker:

```
docker-compose up --build
```

Esto creará y levantará los contenedores para el backend, frontend y cualquier otro servicio necesario, como la base de datos o cache, definidos en el archivo `docker-compose.yml`.

### Paso 2: Verificar el funcionamiento
Una vez que los contenedores estén en funcionamiento, el backend y el frontend estarán accesibles a través de los siguientes puertos:

- **Backend**: [http://localhost:8000](http://localhost:8000)
- **Frontend**: [http://localhost:3000](http://localhost:3000)

## 3. Instalación de dependencias (Opcional)
Si no deseas usar Docker y prefieres ejecutar el proyecto sin contenedores, puedes instalar las dependencias manualmente. En ese caso, sigue los pasos a continuación:

### Backend
Dentro del directorio del backend, instala las dependencias de Python:

```
cd backend
python3 -m venv venv
source venv/bin/activate  # En macOS/Linux
venv\Scripts\activate     # En Windows
pip install -r requirements.txt
```

### Frontend
Dentro del directorio del frontend, instala las dependencias de Node.js:

```
cd frontend
npm install
```

## 4. Ejecutar el proyecto localmente

### Backend
Para iniciar el backend, ejecuta el siguiente comando:

uvicorn app.app:app --reload --host 0.0.0.0 --port 8000

### Frontend
Para iniciar el frontend, ejecuta el siguiente comando:

```
npm run dev
```

La aplicación estará disponible en **[http://localhost:3000](http://localhost:3000)** para el frontend y en **[http://localhost:8000](http://localhost:8000)** para el backend.

---

### **Notas Importantes**

- Si prefieres usar Docker, no necesitas hacer la instalación de dependencias manualmente, ya que Docker se encarga de todo.
- Si tienes problemas con Docker, asegúrate de tener Docker Desktop actualizado y funcionando correctamente.
---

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
