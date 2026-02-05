## Evidencia visual del funcionamiento

Captura de pantalla Medio Ambiente Inicio
<img width="1894" height="864" alt="image" src="https://github.com/user-attachments/assets/76b21387-0300-4dcf-8a12-cfd99b4cbdf4" />

<img width="1900" height="868" alt="image" src="https://github.com/user-attachments/assets/5923870a-1e67-4d0f-bf7a-bf42272aef06" />

Captura de pantalla de sistema ambiental
<img width="1919" height="871" alt="image" src="https://github.com/user-attachments/assets/1d142ad8-28d5-45e5-b99d-91c5c119e181" />

<img width="1899" height="860" alt="image" src="https://github.com/user-attachments/assets/ed575a66-f41c-4586-ac41-e998ae28b769" />

<img width="1896" height="865" alt="image" src="https://github.com/user-attachments/assets/ccaa34ea-8f1c-486b-95aa-67844a119d07" />

Captura de pantalla de 3 R
<img width="1895" height="864" alt="image" src="https://github.com/user-attachments/assets/34c5313d-daa9-4f86-8b82-793388e5e125" />

<img width="1895" height="871" alt="image" src="https://github.com/user-attachments/assets/b7ab1d4b-65e6-442d-8f5d-8147ae77cee2" />

Captura de pantalla del futuro del planeta
<img width="1893" height="861" alt="image" src="https://github.com/user-attachments/assets/8a6c82ef-64f7-4366-83c4-47f0f1756daa" />

<img width="1898" height="857" alt="image" src="https://github.com/user-attachments/assets/c4fa5332-0b42-481f-9c23-599b05d85207" />

<img width="1895" height="862" alt="image" src="https://github.com/user-attachments/assets/5a2791c1-90f2-44b2-9688-2883037bfb69" />

<img width="1890" height="857" alt="image" src="https://github.com/user-attachments/assets/5bb4fb28-3553-4ccb-9afa-b343450a0f8c" />

<img width="1896" height="645" alt="image" src="https://github.com/user-attachments/assets/15e1183a-5397-4924-b61a-1da619d54d48" />



## Configuración del entorno

Para la configuración del entorno de desarrollo se utilizó Python junto con el framework Flask. Se creó un entorno virtual con el objetivo de aislar las dependencias del proyecto y evitar conflictos con otras aplicaciones del sistema.

## Pasos realizados:

1.- Se verificó que Python estuviera instalado correctamente.

2.- Se creó un entorno virtual usando python -m venv venv.

3.- Se activó el entorno virtual con venv\Scripts\activate.

4.- Se instaló Flask mediante el comando pip install flask.

5.- Se validó la instalación ejecutando una aplicación básica de Flask.

Esto permitió trabajar en un entorno controlado y seguro para el desarrollo de la aplicación web.

## La estructura del proyecto

El proyecto se organizó siguiendo la estructura recomendada por Flask, separando la lógica del backend, las vistas y los archivos estáticos. La estructura principal del proyecto es la siguiente:

- app.py: Archivo principal donde se inicializa la aplicación y se definen las rutas.

- templates/: Carpeta que contiene los archivos HTML renderizados por Flask.

- static/: Carpeta destinada a archivos CSS, imágenes y otros recursos estáticos.

- venv/: Entorno virtual con las dependencias del proyecto.

Esta organización facilita el mantenimiento, la escalabilidad y la lectura del código.

# La implementación de rutas en Flask

La implementación de rutas se realizó en el archivo app.py, utilizando el decorador @app.route() que proporciona Flask para definir las URLs de la aplicación.

Cada ruta está asociada a una función que se encarga de renderizar una plantilla HTML específica usando render_template().
Además, se envía una variable llamada breadcrumb para mostrar la navegación dentro del sitio.

Ejemplo:

- La ruta / muestra la página principal.

- La ruta /sistema-ambiental muestra información sobre el sistema de gestión ambiental.

- La ruta /futuro presenta información relacionada con el futuro del planeta.

- La ruta /tres-r explica el concepto de las 3R.

Esto permite una navegación clara y organizada entre las distintas secciones de la aplicación.

## La integración del diseño responsivo en el frontend

El diseño responsivo se integró utilizando HTML5 y CSS, permitiendo que la aplicación se adapte correctamente a diferentes tamaños de pantalla como computadoras, tablets y dispositivos móviles.

### Para lograrlo:

- Se utilizó la etiqueta <meta name="viewport"> en los archivos HTML.

- Se aplicaron estilos CSS flexibles mediante flexbox.

- Se usaron porcentajes y unidades relativas en lugar de medidas fijas.

- Se organizaron los elementos visuales para que se ajusten automáticamente al tamaño de la pantalla. Gracias a esto, la aplicación mantiene una buena presentación y usabilidad en distintos dispositivos, mejorando la experiencia del usuario.

Integración del frontend con diseño responsivo.

Pruebas de navegación y funcionamiento de cada ruta.

El resultado es una aplicación web funcional desarrollada con Flask, con código organizado, rutas correctamente implementadas y una interfaz adaptable a diferentes dispositivos.
