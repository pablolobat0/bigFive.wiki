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

