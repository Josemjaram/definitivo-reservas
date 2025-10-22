# Reserva de Espacios Institucionales

## Descripción
Este es un proyecto que consiste en una **aplicación web de reserva de espacios institucionales**, específicamente un **aula**, un **laboratorio**, una **cancha** y un **cubículo de estudio** en la biblioteca.

## Tecnologías
La estructura del proyecto se ha creado basada en **Vite + Vue** (`npm create vite@latest`).

- **Toastify**: Se utiliza para mostrar notificaciones visuales al usuario, indicando si se ha creado, cancelado o no puede realizarse una reserva.  
  Estas notificaciones no interrumpen el flujo de navegación, desaparecen automáticamente o pueden cerrarse manualmente.  
- **Tailwind CSS**: Se emplea para aplicar estilos de color, dimensión y márgenes directamente en las clases HTML, logrando coherencia visual, desarrollo más rápido y un código más compacto.  
- **Vitest**: Se usa para realizar pruebas unitarias del proyecto.

## Instalación
Para iniciar y correr el proyecto, debe seguirse el siguiente flujo.  
Asegúrese de contar con las instalaciones respectivas de las tecnologías utilizadas.

1. Estando en la carpeta raíz del proyecto, ejecute los siguientes comandos:

   ```bash
   npm install tailwindcss @tailwindcss/vite
   npm install -D vitest
   npm install vue3-toastify

2. Tenga en cuenta que para que el proyecto corra debe tener exactamente el mismo package.json y package-lock.json en su espacio de ejecución.

3.Ahora puede ejecutar la secuencia 

```bash
   npm install 
   npm run dev

4. Ahora puede acceder al puerto que aparece en la terminal

##Autor
Jose Miguel Jaramillo Zuluaga | ID: 000210186