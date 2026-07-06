# Desafío de Performance - FakeStoreAPI

Este archivo contiene la configuración del escenario de pruebas de carga ejecutado sobre el endpoint de productos de FakeStoreAPI, 
simulando un perfil de tráfico escalonado empleando Postman.

## Requisitos Previos
* [Postman Desktop App](https://postman.com) (Versión reciente con soporte para Performance Testing)
* Archivo de datos de entrada local (`datos.json`)

## Estructura del Proyecto
* `Demo.postman_collection.json`: Colección exportada de Postman con los scripts de automatización.
* `datos.json`: Archivo con los IDs del 1 al 19 para la parametrización de datos.
* `REPORTE.md`: Análisis técnico de los resultados obtenidos tras la ejecución.
* `grafica-resultados.doc`: Captura de pantalla de la gráfica final de Postman.

## Parámetros de la Prueba de Carga
* **Perfil de Carga:** Peak Profile (Ramp-up progresivo, Hold estable y Ramp-down).
* **Usuarios Virtuales (VUs):** 100 concurrentes en su punto máximo.
* **Duración Total:** 28 minutos.
* **Estrategia de Datos:** Mapeo de datos aleatorio (*Randomized*) sobre los IDs del 1 al 19 para evitar agotamiento de registros.
* **Control de Concurrencia:** Retraso de inicio (*Startup delay*) aleatorio entre 4000ms y 8000ms inyectado mediante script de pre-solicitud.

## Instrucciones de Ejecución en Interfaz Gráfica (GUI)
1. Importar el archivo `Demo.postman_collection.json` en Postman.
2. Hacer clic derecho en la colección **Demo** y seleccionar **Run collection**.
3. Cambiar a la pestaña **Performance**.
4. Cargar el archivo `datos.json` en el campo *Data file* y seleccionar la opción **Randomized** en el mapeo de usuarios virtuales.
5. Configurar el *Load profile* en **Peak** con: 100 VUs, 28 minutos de duración y 1 usuario de *Base load*.
6. Arrastrar la colección al centro y presionar el botón **Run**.
