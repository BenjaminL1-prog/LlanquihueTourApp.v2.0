# LlanquihueTourApp

## 1. Descripción del sistema

LlanquihueTourApp es una aplicación desarrollada en Java que permite gestionar información de tours turísticos correspondientes a la agencia ficticia "Llanquihue Tour", ubicada en la Región de Los Lagos, Chile.

El sistema permite la carga de datos desde archivos externos, su almacenamiento en estructuras dinámicas y la realización de operaciones básicas como visualización, filtrado y búsqueda de información mediante consola.

El proyecto fue desarrollado aplicando principios de Programación Orientada a Objetos (POO), modularidad y manejo de colecciones en Java.

---

## 2. Funcionalidades principales

- Lectura de datos desde archivo de texto (.txt o .csv)
- Almacenamiento de objetos en estructuras dinámicas (ArrayList)
- Visualización completa de los registros cargados
- Filtrado de información según criterios específicos (precio)
- Búsqueda de registros por tipo de tour
- Implementación de composición entre clases

---

## 3. Estructura del proyecto

El sistema se encuentra organizado en los siguientes paquetes:

### model
Contiene las clases principales del dominio del problema:
- Tour: representa un tour turístico.
- Proveedor: representa la empresa o entidad que ofrece el tour.

### data
Contiene la lógica de acceso y carga de datos:
- GestorDatos: encargado de leer archivos y generar objetos del sistema.

### ui
Contiene la clase principal de ejecución:
- Main: punto de entrada del programa.

---

## 4. Relación entre clases

La clase Tour posee una relación de composición con la clase Proveedor.

Esto significa que cada objeto Tour contiene internamente un objeto Proveedor, representando la dependencia entre el servicio turístico y la entidad que lo ofrece.

---

## 5. Ejecución del sistema

Para ejecutar el proyecto:

1. Abrir el proyecto en un entorno de desarrollo como IntelliJ IDEA.
2. Verificar que el archivo de datos se encuentre en la ruta correcta (resources/tours.txt).
3. Ejecutar la clase Main ubicada en el paquete ui.
4. El sistema mostrará en consola:
    - Listado completo de tours
    - Resultados filtrados por precio
    - Resultados de búsqueda por tipo

---

## 6. Formato del archivo de entrada

El archivo de datos debe seguir el siguiente formato:

Nombre del Tour;Tipo;Precio

Ejemplo:

Ruta Lago;Lacustre;25000
City Tour;Cultural;18000
Excursion Volcan;Aventura;35000

---

## 7. Tecnologías utilizadas

- Lenguaje de programación: Java
- Paradigma: Programación Orientada a Objetos
- Manejo de archivos: BufferedReader / FileReader
- Estructuras de datos: ArrayList
- Entorno de desarrollo: IntelliJ IDEA

---

## 8. Autor
Benjamín Lizama Osorio
Proyecto académico desarrollado como parte del curso Desarrollo Orientado a Objetos I.