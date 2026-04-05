El objetivo de este proyecto es desarrollar una página web interactiva que permita a los usuarios conocer las fechas de los conciertos de un grupo musical a elección del alumno. Se deberá diseñar una interfaz atractiva, estructurar correctamente la información y aplicar estilos CSS para mejorar la experiencia del usuario.

Debemos crear un sitio web compuesto por dos páginas principales:

- Página de inicio, que debe incluir información sobre el grupo musical seleccionado
- Página de conciertos, que debe incluir las fechas de sus conciertos

Para facilitar la organización del código, todos los archivos deben almacenarse en carpetas específicas dentro de un directorio principal. La disposición recomendada es la siguiente:

**Carpeta de proyecto**

├── README.md
├── conciertos.html
├── css
│   └── styles.css
├── guidelines.md
├── img
│   └── amygdala.jpg
└── index.html

(hecho con la tool _tree_ de bash)

Pautas sobre la estructura de archivos:

- La imagen del grupo debe guardarse en la carpeta img/ con el nombre grupo.jpg.
- Todos los estilos deben definirse en un archivo separado llamado styles.css.
- Se recomienda incluir un archivo README.txt con una breve explicación del proyecto.

**Elementos de la Página Principal (index.html)**

La primera página debe incluir los siguientes componentes:

- Encabezado
- Un título <h1> con el nombre del grupo musical.
- Una imagen del grupo, la cual debe estar centrada y con bordes redondeados.
- Descripción del Grupo
- Un párrafo con información sobre el grupo.
- Esta sección debe destacarse visualmente con un fondo de color claro.

**Elementos de la Página de Conciertos (conciertos.html)**

- Tabla con fechas de conciertos
- Debe incluir al menos 3 fechas de conciertos con información sobre el lugar, la hora y el precio.
- Las filas de la tabla deben alternar colores para facilitar la lectura.

**Requisitos de Diseño y Estilos (styles.css)**

Para asegurar una presentación atractiva y profesional, se deben aplicar las siguientes reglas de diseño:

- Colores de fondo
- La página principal debe tener un fondo claro.
- Las secciones deben estar sobre un fondo blanco con bordes redondeados.
- Imagen del grupo
  - Debe estar centrada.
  - Tamaño máximo: 400px de ancho
- Tipografía
  - Encabezados (h1,h2): Verdana
  - Texto general: Calibri
- Tablas
  - Alternar colores en las filas.
