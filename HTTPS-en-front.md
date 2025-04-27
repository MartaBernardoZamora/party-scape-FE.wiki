## Frontend con React
### 🔹 **1. Entorno local**

### Si usas **Vite**, necesitas un certificado SSL

1. Instala en la consola: `npm install vite-plugin-mkcert --save-dev`
2. En `vite.config.js` debe quedar:
   ```bash
	import { defineConfig } from 'vite'
	import react from '@vitejs/plugin-react-swc'
	import mkcert from 'vite-plugin-mkcert'
	
	export default defineConfig({
	  plugins: [react(), mkcert()],
	  server: {
	    https: true
	  }
	})
	```
4. Corre el servidor: `npm run dev`
5. La consola debe poner:
	```bash
	The list of generated files:
	C:\Users\Usuario\.vite-plugin-mkcert\dev.pem
	C:\Users\Usuario\.vite-plugin-mkcert\cert.pem
	```

---
### 🔹 **2. ¿Qué pasa con el `index.html` en GitHub Pages?

GitHub Pages **sirve archivos estáticos**, así que:

- El `index.html` de tu build es **la entrada principal** de tu app.
- **Todo lo demás (JS, CSS, imágenes)** se sirve relativo a ese `index.html`.
- GitHub Pages **usa HTTPS automáticamente** (no tienes que hacer nada 😎).

---

#### 📁 Cómo preparar tu proyecto React (Vite) para GitHub Pages

1.  En `vite.config.js` tienes que poner el nombre del repo como `base` si estás desplegando en `https://tuusuario.github.io/mi-repo`:
	```js
	import { defineConfig } from 'vite'
	import react from '@vitejs/plugin-react'
	
	export default defineConfig({
	  plugins: [react()],
	  base: '/NOMBRE-DEL-REPO/',  // 👈 muy importante
	})
	
	```
	🔁 Sustituye `NOMBRE-DEL-REPO` por el nombre real del repositorio.
2. Build del proyecto. Ejecuta `npm run build`. Esto crea la carpeta `dist/`.
3. Sube el contenido de `dist/` a GitHub Pages. Tienes dos opciones:
	- Opción rápida (manual):
	  Crea una rama llamada `gh-pages` y sube allí el contenido de `dist/`.
	  Ejecuta `npm install -g gh-pages gh-pages -d dist`. Este comando:
		- Crea una rama `gh-pages` si no existe.
		- Sube el contenido de `dist/`.
		- Puedes configurar GitHub Pages para usar esa rama.
	- Opción recomendada: configura el deployment en `package.json`
		```json
		"homepage": "https://tuusuario.github.io/NOMBRE-DEL-REPO",
		"scripts": {
		  "predeploy": "npm run build",
		  "deploy": "gh-pages -d dist"
		}```
		Y luego simplemente haces: `npm run deploy`
##### ¡Ojo con el routing!

GitHub Pages **no permite rutas tipo SPA directamente** (por ejemplo, ir a `/about` da 404). Para evitar esto:
- En Vite puedes instalar el plugin para redirigir a `index.html`:
    `npm install --save-dev vite-plugin-static-copy`

O usa una solución simple: crea un archivo `404.html` y copia el contenido de tu `index.html`. GitHub Pages redirigirá ahí cuando no encuentre la ruta.

## Backend con Springboot

### 🔹 **1. En local**
1. Comando para generar un keystore con keytool en la consola en una línea:
   ```bash
	keytool -genkeypair -alias springboot -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore keystore.p12 -validity 3650
	```
2. Devuelve una encuesta: 
	```bash
	Enter keystore password: 
	Re-enter new password:
	Enter the distinguished name. Provide a single dot (.) to leave a sub-component empty or press ENTER to use the default value in braces.
	What is your first and last name?
	  [Unknown]:  Marta Bernardo
	What is the name of your organizational unit?
	  [Unknown]:  dev
	What is the name of your organization?
	  [Unknown]:  dev
	What is the name of your City or Locality?
	  [Unknown]:  Spain
	What is the name of your State or Province?
	  [Unknown]:  Spain
	What is the two-letter country code for this unit?
	  [Unknown]:
	Is CN=Marta Bernardo, OU=dev, O=dev, L=Spain, ST=Spain, C=Unknown correct?
	  [no]:  YES
	
	Generating 2.048 bit RSA key pair and self-signed certificate (SHA384withRSA) with a validity of 3.650 days
			for: CN=Marta Bernardo, OU=dev, O=dev, L=Spain, ST=Spain, C=Unknown
	```
3. Este comando te genera un archivo keystore.p12 en el directorio actual.
4. Mueve ese keystore.p12 a `src/main/resources/` de tu proyecto Spring Boot
5. Agrega estas líneas a tu `application.properties`:
	```properties
		server.port=8443
		server.ssl.enabled=true
		server.ssl.key-store=classpath:keystore.p12
		server.ssl.key-store-password=password
		server.ssl.key-store-type=PKCS12
		server.ssl.key-alias=springboot```
6. Arranca el servidor y accede a: `https://localhost:8443`
### 🔹 **2. Producción en Render**

Render **usa HTTPS por defecto** en todos los servicios web, así que no necesitas preocuparte por configurarlo tú.
#### 1. Subir tu backend a GitHub
Asegúrate de que:

- Tu `pom.xml` esté bien configurado.
- El proyecto arranque con `mvn spring-boot:run` o `java -jar target/app.jar`.

---
#### 2. Crear un nuevo **Web Service** en Render

1. Entra a [https://render.com](https://render.com)
2. Crea un nuevo servicio → selecciona **Web Service**
3. Conecta tu repo del backend
4. Configura:
    - **Build command:** `./mvnw package -DskipTests`
    - **Start command:** `java -jar target/*.jar`
    - **Environment:** elige **Java**
    - **Branch:** elige `main` o el que uses
    - **Port:** Render detecta automáticamente si usas `server.port=8080`, pero puedes poner `8080` manualmente
---
#### 3. Cómo sería usar Docker con Spring Boot en Render

Si decides usar Docker, Render solo necesita un `Dockerfile` válido en tu repo. Por ejemplo:
```Dockerfile 
# Imagen base con Java 17
FROM eclipse-temurin:17-jdk

# Crear el directorio de la app
WORKDIR /app

# Copiar el JAR compilado
COPY target/party-scape-BE.jar app.jar

# Puerto (debe coincidir con server.port)
EXPOSE 8080

# Comando de inicio
ENTRYPOINT ["java", "-jar", "app.jar"]
```
Y en Render eliges crear un nuevo servicio con tipo **Docker**, no "Web Service estándar".

#### 4. ¿Y el HTTPS?

✅ **No tienes que hacer nada**. Render automáticamente:

- Te da una URL tipo `https://mi-backend.onrender.com`
- Configura un certificado **Let's Encrypt**
- Redirige el tráfico HTTP → HTTPS
- No necesitas incluir `server.ssl.*` en `application.properties` (de hecho, puedes quitarlo todo)
- Recuerda:
	- 🔓 Habilitar CORS en tu backend:
	  `.allowedOrigins("https://tuusuario.github.io")
	- 🌐 En tu frontend, usa la URL del backend:
	  `fetch("https://mi-backend.onrender.com/api/usuarios")`