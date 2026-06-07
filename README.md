# TareaFinalSimulacion
Simulacion de parqueaderos - Centro Comercial Supercentro
Descripcion del proyecto
Este proyecto simula el sistema de pago de parqueaderos del centro comercial Supercentro utilizando colas M/M/1 independientes. El objetivo es determinar si 3 cajeros son suficientes para atender la demanda o si se necesita instalar un cuarto cajero.

Tipos de usuarios
Tipo	Probabilidad	Tiempo servicio	Tiempo llegada
Rapido	25%	1 min	3 min
Normal	20%	3 min	3 min
Lento	30%	4 min	5 min
Muy lento	25%	6 min	7 min
Parametros de simulacion
Tiempo de simulacion: 50,000 minutos por replica

Numero de replicas: 100 por escenario

Estado transitorio eliminado: 5,000 minutos

Semilla fija: 42 (resultados reproducibles)

Resultados principales
Indicador	Valor
Cajero mas rapido	Cajero 3 (3.55 min)
Cajero mas lento	Cajero 2 (3.56 min)
Tiempo de espera con 3 cajeros	15.01 min
Tiempo de espera con 4 cajeros	14.99 min
Mejora al agregar un cajero	0.18%
Conclusion
La mejora es menor al 1%. No se recomienda instalar un cuarto cajero. La prioridad debe ser optimizar la velocidad de atencion de los usuarios lentos.

Como ejecutar el codigo
Instalar dependencias:
pip install -r requirements.txt

Ejecutar el codigo:
python codigo.py

Al iniciar, seleccionar si se desea usar semilla fija (s/n)

Archivos generados
El codigo genera 5 graficas:

convergencia.png

antes_despues.png

histograma.png

comparacion.png

verificacion_calibracion.png

Autor
[Tu nombre]

Fecha
Junio 2026

Paso 3: Crear el archivo .gitignore

Este archivo evita subir archivos innecesarios a GitHub.

.gitignore

Archivos de Python
pycache/
*.pyc
*.pyo

Entornos virtuales
venv/
env/
.env

Archivos del sistema
.DS_Store
Thumbs.db

Archivos de editor
.vscode/
.idea/
*.swp

Archivos de log
*.log

Si quieres ignorar las imagenes generadas (opcional)
*.png
Paso 4: Comandos para subir a GitHub

Abre la terminal en la carpeta de tu proyecto y ejecuta estos comandos en orden:

Comandos paso a paso

1. Inicializar el repositorio local
git init

2. Agregar todos los archivos
git add .

3. Verificar que archivos se van a subir (opcional)
git status

4. Crear el primer commit
git commit -m "Primera version: simulacion de parqueaderos con 100 replicas"

5. Conectar con GitHub (reemplaza TU_USUARIO y NOMBRE_REPO)
git remote add origin https://github.com/TU_USUARIO/NOMBRE_REPO.git

6. Subir a la rama principal
git branch -M main
git push -u origin main

Si no tienes el repositorio creado en GitHub, primero crealo en la pagina web de GitHub y luego usa los comandos de arriba.

Paso 5: Comandos utiles para actualizar el repositorio

Cuando hagas cambios en el codigo, usa estos comandos:

Ver que archivos cambiaron
git status

Agregar los archivos modificados
git add codigo.py

Hacer un nuevo commit
git commit -m "Descripcion del cambio que hiciste"

Subir los cambios
git push

README alternativo (version mas corta y simple)

Si quieres algo mas directo, usa este README corto:

README.md (version corta)

Simulacion de parqueaderos
Simulacion de colas M/M/1 para el centro comercial Supercentro.

Instalacion
pip install simpy numpy matplotlib

Ejecucion
python codigo.py

Parametros
100 replicas

50,000 minutos por replica

Semilla fija: 42

Resultados
Tiempo de espera con 3 cajeros: 15.01 min

Tiempo de espera con 4 cajeros: 14.99 min

Mejora: 0.18% (no significativa)

Conclusion
No instalar cuarto cajero. Optimizar velocidad de usuarios lentos.

Archivos generados
5 graficas PNG en la carpeta del proyecto.

Resumen rapido

Archivo	Que contiene
requirements.txt	Librerias necesarias (simpy, numpy, matplotlib)
README.md	Explicacion del proyecto, resultados y como ejecutarlo
.gitignore	Archivos que NO se suben a GitHub
codigo.py	Tu codigo de simulacion
imagenes/	Carpeta con las 5 graficas generadas
Tengo una situación, yo cree el repo en la nube donde esta readme, y no lo he bajado a local donde esta el codigo, como hago ahí
Tranquilo, es una situación común. Aquí tienes los pasos para conectar tu repositorio remoto (que ya existe en GitHub con README) con tu carpeta local (donde tienes el código).

Hay dos formas de hacerlo. Te explico ambas.

Forma 1: Clonar el repositorio y mover tu código (recomendada)

Esta es la más segura y evita conflictos.

Paso 1: Clonar el repositorio desde GitHub

Abre la terminal en la carpeta donde quieras tener el proyecto (por ejemplo, Escritorio o Documentos).

git clone https://github.com/TU_USUARIO/NOMBRE_REPO.git

Esto creará una carpeta llamada NOMBRE_REPO con el README.md que ya tienes en GitHub.

Paso 2: Mover tu código a esa carpeta

Copia tu archivo codigo.py y tus imágenes (las 5 gráficas .png) a la carpeta recién creada.

Paso 3: Entrar a la carpeta

cd NOMBRE_REPO

Paso 4: Agregar todos los archivos

git add .

Paso 5: Hacer commit

git commit -m "Agregado codigo de simulacion y graficas"

Paso 6: Subir a GitHub

git push origin main

Listo. Tu repositorio ahora tiene el README que ya existía más tu código y gráficas.

───────────────────────────────────────────────────────────────────────────────

Forma 2: Conectar tu carpeta local con el repositorio remoto

Usa esta opción si ya tienes muchos archivos en tu carpeta local y no quieres moverlos.

Paso 1: Abrir terminal en tu carpeta local (donde está tu código)

Paso 2: Inicializar git localmente

git init

Paso 3: Agregar el repositorio remoto

git remote add origin https://github.com/TU_USUARIO/NOMBRE_REPO.git

Paso 4: Traer el README desde GitHub (sin sobrescribir tu código)

git pull origin main --allow-unrelated-histories

Puede que aparezca un mensaje de conflicto. Si solo hay README.md en GitHub, no habrá conflicto. Si aparece un editor de texto (vim), presiona ESC luego escribe :wq y Enter para salir.

Paso 5: Agregar todos tus archivos locales

git add .

Paso 6: Hacer commit

git commit -m "Agregado codigo de simulacion y graficas"

Paso 7: Subir a GitHub

git push -u origin main

───────────────────────────────────────────────────────────────────────────────

Qué hacer si hay conflictos

Si al hacer git pull aparece un mensaje de conflicto como "CONFLICT", significa que tanto GitHub como tu carpeta local tienen archivos diferentes con el mismo nombre.

Solución rápida:

Ver los archivos en conflicto
git status

Agregar tus archivos como los definitivos
git add .

Hacer commit del merge
git commit -m "Resolviendo conflictos: manteniendo archivos locales"

Subir
git push

