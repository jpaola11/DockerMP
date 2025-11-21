# Guía para levantar el entorno MP-DICRI con Docker

Este documento describe los pasos necesarios para que cualquier desarrollador pueda levantar el entorno completo (frontend, backend y base de datos) usando **Docker Compose**.

---

## 1. Prerrequisitos

Antes de iniciar, es necesario tener instalado:

1. **Docker Desktop** (o Docker Engine + Docker Compose).
2. **Git** (opcional, solo si se va a clonar el repositorio).
3. **SQL Server Management Studio (SSMS)** u otro cliente SQL, si se desea conectarse a la base de datos para consultas directas.

---

## 2. Estructura del proyecto

La estructura esperada en disco es la siguiente:

```text
/RAIZ_DEL_PROYECTO
├─ docker-compose.yml
├─ Prueba_tecnica_mp_backend/
└─ Prueba_tecnica_mp_frontend/
```

El archivo `docker-compose.yml` debe estar en la raíz, y las carpetas `Prueba_tecnica_mp_backend` y `Prueba_tecnica_mp_frontend` contienen el código del backend y frontend respectivamente, con sus Dockerfile ya configurados.

---

## 3. Variables y configuración relevante

En el `docker-compose.yml` se definen tres servicios principales:

- **db** (SQL Server)
  - Imagen: `mcr.microsoft.com/mssql/server:2022-latest`
  - Puerto expuesto: `1433`
  - Usuario: `sa`
  - Contraseña: `Admin!123`
  - Base de datos: `Pruebamp` (una vez restaurada o creada).

- **backend**
  - Construido desde `./Prueba_tecnica_mp_backend`
  - Puerto interno: `3001` (definido en el Dockerfile y en la app Node).
  - Variables de entorno típicas:
    - `DB_HOST=pruebamp`
    - `DB_USER=sa`
    - `DB_PASSWORD=Admin!123`
    - `DB_NAME=Pruebamp`

- **frontend**
  - Construido desde `./Prueba_tecnica_mp_frontend`
  - Publicado mediante **Nginx** (imagen `nginx:alpine`).
  - Puerto interno: `80`.

> Nota: si se cambian puertos o credenciales en el `docker-compose.yml`, este documento debe actualizarse en consecuencia.

---

## 4. Primer arranque

### 4.1. Clonar o descargar el proyecto

Si se usa Git:


git: https://github.com/jpaola11/DockerMP.git


Si se recibe como ZIP, descomprimir y ubicarse en la carpeta raíz donde vive `docker-compose.yml`.

### 4.2. Levantar los contenedores

Desde la carpeta donde está el `docker-compose.yml`:

```bash
docker-compose up --build
```

Esto hará:

1. Construir las imágenes de **backend** y **frontend**.
2. Descargar y levantar la imagen de **SQL Server**.
3. Crear la red interna y el volumen de datos `mssql_data`.

El primer arranque puede tardar un poco, especialmente la inicialización de SQL Server.

---

## 5. Puertos y acceso a los servicios

Suponiendo la configuración recomendada de puertos:

- **Frontend (React + Nginx)**  
  Acceso desde el navegador en:  
  `http://localhost:5173`

- **Backend (API Node/Express)**  
  Acceso desde herramientas tipo Postman/Insomnia:  
  `http://localhost:3001`  
  Si el backend expone Swagger, normalmente estará en:  
  `http://localhost:3001/docs`

- **Base de datos SQL Server**  
  Se puede conectar con SSMS u otro cliente a:  
  - **Servidor**: `localhost,1433`  
  - **Autenticación**: SQL Server  
  - **Usuario**: `sa`  
  - **Contraseña**: `Admin!123`

---

## 6. Consideraciones sobre el arranque de la base de datos

- SQL Server tarda algunos segundos en quedar **realmente listo**.
- El backend está configurado para conectarse al host `pruebamp` (nombre del servicio de la base de datos dentro de Docker) en el puerto `1433`.
- Es normal que, en el **primer intento**, el backend falle si intenta conectarse antes de tiempo.  
  - Si el servicio backend tiene política de `restart` (`restart: unless-stopped`), se levantará solo una vez SQL esté listo.
  - Si no, basta con ejecutar nuevamente:

```bash
docker-compose up
```

o reiniciar solo el backend:

```bash
docker-compose restart backend
```

---

## 7. Comandos útiles

Desde la carpeta del proyecto:

- Ver estado de los contenedores:

```bash
docker-compose ps
```

- Ver logs de un servicio (por ejemplo, backend):

```bash
docker-compose logs -f backend
```

- Detener todos los servicios:

```bash
docker-compose down
```

- Detener servicios y borrar volumen de datos de SQL (atención: esto borra la BD):

```bash
docker-compose down -v
```


## 9. Resumen de levantamiento rápido

1. Instalar Docker y Docker Compose.
2. Ubicarse en la carpeta del proyecto donde está `docker-compose.yml`.
3. Ejecutar:
   ```bash
   docker-compose up --build
   ```
4. Esperar a que todos los servicios terminen de levantar.
5. Probar:
   - Frontend: `http://localhost:5173`
   - Backend: `http://localhost:3001`
   - SQL Server: `localhost,1433` (sa / Admin!123)

Con estos pasos, cualquier desarrollador debería poder levantar el entorno de manera consistente en su máquina local.
