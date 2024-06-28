# Descripción del Flujo de Trabajo

## Imagen 1
![Flujo 1](https://drive.google.com/uc?export=view&id=1q06QQ_jyfjmL8kSKHIDgQN_cvCvrDdqQ)

### Observaciones:
- **Disparador**: La acción inicial está configurada para activarse "Cuando se crea o se modifica un archivo en una carpeta (en desuso)" en SharePoint.
- **Acción 1**: "Mostrar los archivos de la carpeta raíz".
- **Acción 2**: "Inicializar variable".

## Imagen 2
![Flujo 2](https://drive.google.com/uc?export=view&id=1rdtaymuP9NzmQ1COyudTticwSzKt4uv0)

### Observaciones:
- **Condición**: Hay una condición que bifurca el flujo en dos ramas (True y False).
- **Rama True**:
  - **Acción 1**: "Mostrar los archivos de la carpeta".
  - **Acción 2**: Un bucle "For each" que incluye:
    - **Subacción 1**: "Redactar".
    - **Subacción 2**: "Establecer variable".
- **Rama False**: No hay acciones definidas en la imagen para esta rama.

## Imagen 3
![Flujo 3](https://drive.google.com/uc?export=view&id=1JJrOzDNzAdMUa0zBj02Voi8kZStwdI6d)

### Observaciones:
- **Acción**: "Enviar correo electrónico (V2)".

## Interpretación del Flujo:

- **Inicio**: El flujo comienza con un disparador que detecta la creación o modificación de un archivo en una carpeta de SharePoint.
- **Listar Archivos**: Luego, se muestra el contenido de la carpeta raíz.
- **Inicializar Variable**: Se inicializa una variable que probablemente se use más adelante en el flujo.
- **Condición**: Se evalúa una condición (aunque no está clara en las imágenes cuál es esa condición).
  - **Si la condición es True**:
    - Se listan los archivos de la carpeta.
    - Se itera sobre cada archivo con un bucle "For each", donde se realizan dos acciones: redactar (posiblemente el contenido del correo) y establecer una variable.
  - **Si la condición es False**: No hay acciones definidas en la rama False según la imagen.
- **Correo Electrónico**: Finalmente, se envía un correo electrónico.

Parece ser un flujo de trabajo en una plataforma de automatización (probablemente Microsoft Power Automate), diseñado para manejar archivos en una carpeta de SharePoint y enviar notificaciones por correo electrónico basadas en ciertas condiciones.

# Descripción del Segundo Flujo de Trabajo

## Imagen 1
![Flujo 4](https://drive.google.com/uc?export=view&id=1i76lJM3Hxs2DO3Z5dcSNgbJIuRJ42--w)

### Observaciones:
- **Disparador**: "Desencadenar un flujo manualmente".
- **Acción**: "Inicializar variable".

## Imagen 2
![Flujo 5](https://drive.google.com/uc?export=view&id=1T51JjKUOQEiENAyDC-tJGU-tCHQFAizD)

### Observaciones:
- **Aplicar a cada uno**: Esta sección itera sobre un conjunto de elementos y realiza las siguientes acciones:
  - **Acción 1**: "Crear archivo 1".
  - **Acción 2**: "Obtener contenido de archivo".
  - **Acción 3**: "Crear archivo".
  - **Acción 4**: "Eliminar archivo".

## Interpretación del Flujo:

- **Inicio**: El flujo comienza con un disparador manual.
- **Inicializar Variable**: Se inicializa una variable que probablemente se use más adelante en el flujo.
- **Iteración sobre Elementos**: 
  - Se crea un archivo 1.
  - Se obtiene el contenido de un archivo.
  - Se crea un nuevo archivo basado en el contenido obtenido.
  - Finalmente, se elimina el archivo original.

Parece ser un flujo de trabajo en una plataforma de automatización (probablemente Microsoft Power Automate), diseñado para manejar la creación, modificación y eliminación de archivos de manera iterativa.

# Crear Carpetas a partir de un Documento Excel en Power Automate

Sí, es posible crear carpetas a partir de un documento Excel en Power Automate. A continuación, te proporciono una guía paso a paso para lograrlo:

### Pasos para crear carpetas a partir de un documento Excel en Power Automate

1. **Preparar el documento Excel**:
   - Asegúrate de que tu archivo Excel tiene una columna con los nombres de las carpetas que deseas crear.
   - Guarda el archivo Excel en una ubicación accesible, como OneDrive o SharePoint.

2. **Crear un nuevo flujo en Power Automate**:
   - Inicia sesión en Power Automate.
   - Crea un nuevo flujo automático o programado, dependiendo de tus necesidades.

3. **Agregar un disparador**:
   - Elige un disparador adecuado, como "Cuando se actualiza un archivo en OneDrive" o "Cuando se agrega un archivo en SharePoint".

4. **Agregar una acción para obtener filas de Excel**:
   - Añade la acción "Listar filas presentes en una tabla" de Excel.
   - Configura esta acción seleccionando la ubicación del archivo Excel y la tabla que contiene los nombres de las carpetas.

5. **Agregar una acción para crear carpetas**:
   - Añade la acción "Aplicar a cada uno" y selecciona la salida de la acción anterior (las filas del Excel).
   - Dentro de este bucle, añade la acción "Crear carpeta".
   - Configura la acción "Crear carpeta" para crear una carpeta en la ubicación deseada, utilizando el nombre de carpeta de la columna del archivo Excel.

### Ejemplo de flujo

```markdown
1. **Disparador**: "Cuando se actualiza un archivo en OneDrive"

2. **Acción**: "Listar filas presentes en una tabla"
   - **Ubicación**: OneDrive
   - **Archivo**: Selecciona tu archivo Excel
   - **Tabla**: Selecciona la tabla que contiene los nombres de las carpetas

3. **Acción**: "Aplicar a cada uno"
   - **Entrada**: Las filas obtenidas de la tabla de Excel

   4. **Dentro del bucle**:
      - **Acción**: "Crear carpeta"
        - **Ruta**: La ubicación en OneDrive o SharePoint donde deseas crear las carpetas
        - **Nombre de la carpeta**: Selecciona el valor de la columna del Excel que contiene el nombre de las carpetas
```

Para más información, puedes consultar los siguientes recursos en línea:
- [Documentación oficial de Power Automate](https://docs.microsoft.com/es-es/power-automate/)
- [Tutoriales y guías en la comunidad de Power Automate](https://powerusers.microsoft.com/t5/Power-Automate-Community/ct-p/MPACommunity)
- [Info sobre uso de Excel](https://learn.microsoft.com/es-es/power-automate/flows-excel)

[![Video en YouTube](https://img.youtube.com/vi/AL_2eygaYj0/0.jpg)](https://www.youtube.com/watch?v=AL_2eygaYj0)



Espero que esto cumpla con tus expectativas y te sea de ayuda.
