# Identidad visual de HiveOn

HiveOn conserva la historia sanitaria y productiva de los apiarios. La identidad
relaciona el cuidado de las abejas con la organización de los registros y el origen
de la miel. La abeja aporta cercanía y el hexágono identifica la colmena.

## Colorimetría

| Color | Valor | Uso |
| --- | --- | --- |
| Miel | `#F1CE7B` | Acciones principales y selección |
| Salvia | `#DCE8D5` | Contexto del proyecto, estados y encabezados de listas |
| Crema | `#FAF8F0` | Fondo de páginas y espacio de trabajo |
| Cacao | `#49392C` | Títulos, texto principal y marca |
| Bosque | `#2D4938` | Enlaces, foco de teclado y texto sobre fondos claros |
| Blanco | `#FFFFFF` | Formularios y superficies de lectura |

Los estados combinan texto y color. Los errores usan una superficie roja suave
y un mensaje explícito. El foco de teclado tiene un contorno visible.

## Marca y tipografía

El símbolo presenta una abeja sonriente dentro de un hexágono. Su versión WebP
tiene fondo transparente y se acompaña del nombre HiveOn en texto HTML.
El único archivo de marca del aplicativo es `static/img/hiveon-simbolo.webp`.
Cabeceras, favicon y README usan ese mismo símbolo. Los archivos anteriores
`hiveon-logo.png` y `hiveon-marca.webp` se retiraron. La marca de navegación se
presenta sin rotación, recoloración ni filtros; los iconos funcionales de hojas,
colmenas y registros no son variantes del logo. Se retiró el sello decorativo del
acceso. La landing conserva su composición y sus recursos aprobados.
Bricolage Grotesque construye la jerarquía de títulos y Nunito facilita la lectura
de formularios y listas. Ambas tipografías se sirven desde la aplicación.

## Composición

La landing presenta HiveOn, explica el valor de los registros y conecta las
funciones con referencias de la FAO y el ICA. Sus fotografías son ilustraciones
generadas con IA, identificadas en la página.

Las vistas operativas comparten navegación por rol, indicación de la sección
activa, listas y formularios. La administración presenta las cuentas en una tabla
que se reorganiza en móvil. Los reportes y antecedentes usan registros legibles.
Los estados vacíos, archivados y de error mantienen el mismo sistema visual.

El interior se complementa con `interior.css`, sin modificar los estilos públicos.
Cada rol tiene una bienvenida, sus accesos y una guía de trabajo correspondiente
a sus permisos. Los listados de apiarios, expedientes y lotes muestran recuentos
de los registros disponibles en la consulta, incluidas las consultas vacías.
Las imágenes de contexto son ilustrativas: no representan fotografías de los
apiarios registrados. Los formularios conservan sus campos y operaciones.

El fondo del espacio de trabajo utiliza una trama vectorial de panal. Los
hexágonos reaparecen en los accesos, la numeración y los encabezados de sección;
los cortes angulares de las fotografías conectan esas divisiones. Los paneles
de lectura conservan superficies opacas para mantener el contraste. La trama
es ornamental y no incorpora variantes ni repeticiones del logo.

Las vistas internas usan una entrada breve y transiciones de navegación CSS
en navegadores compatibles. Los enlaces tienen estados hover y los formularios
resaltan el foco. La preferencia de movimiento reducido desactiva la animación
y los desplazamientos decorativos.

## Interacciones y restricciones

### Refinamiento de las vistas internas

El espacio de trabajo utiliza una base crema con el panal atenuado para que los
registros tengan prioridad visual. La navegación activa combina verde bosque,
texto claro y una línea miel. La cuenta autenticada aparece en una superficie
discreta, separada del contenido operativo.

Los formularios de gestión utilizan salvia suave y los listados conservan una
superficie clara. En móvil, los registros preceden al formulario de alta. La
administración muestra el total real de cuentas y separa el directorio del
formulario de creación. El detalle del apiario aprovecha dos columnas en
escritorio y conserva una lectura vertical en móvil.

Este ajuste conserva la marca, las fuentes locales, los hexágonos regulares,
las operaciones y los permisos existentes. No requiere dependencias nuevas ni
JavaScript en las vistas. La landing conserva su diseño.

Los hexágonos interiores siguen la orientación de la landing: vértice superior
y seis lados iguales, con una proporción de ancho/alto de √3/2. La trama de
fondo conserva esa geometría en escritorio y móvil. El icono de usuario utiliza
un contorno continuo con remates redondeados.

La tabla de cuentas incluye una acción explícita **Editar**, acompañada de un
lápiz y un nombre accesible que identifica la cuenta. Los enlaces de navegación,
accesos a módulos y botones responden al hover y al foco de teclado. Las tarjetas
de apiarios permiten abrir el detalle desde toda su superficie.

Los enlaces, botones, filas y formularios disponen de estados hover y foco.
La landing usa animaciones CSS de entrada, movimiento suave de la abeja y
revelado de secciones. El contenido permanece accesible cuando el navegador
carece de soporte para animaciones ligadas al desplazamiento.

`prefers-reduced-motion` desactiva el movimiento y el desplazamiento animado.
Las páginas internas usan HTML, CSS y formularios Thymeleaf. El rediseño mantiene
Spring MVC, la autorización por rol y los flujos GET/POST.

## Verificación del rediseño

Se ejecutó la suite completa: 62 pruebas, sin fallos ni omisiones. La revisión
con Edge y Playwright comprobó 20 recorridos de vistas para los seis roles en
anchos de 320, 390, 768 y 1440 píxeles: 80 comprobaciones sin desbordamiento horizontal.
También se verificaron hover, navegación por anclas, movimiento reducido, foco, sección activa, alta administrativa y cierre de sesión. Las cuentas y los registros pertenecen a una base local ficticia.

Se contrastaron la composición, tipografía, color, marca, campos y navegación con
los conceptos visuales. La implementación conserva los campos y operaciones
existentes; el catálogo permite editar sus valores. Las fotografías finales son
recursos independientes y los textos explican el alcance académico del sistema.

En el ajuste posterior de hexágonos e interacciones se comprobaron 36 vistas y
tamaños de pantalla (320, 390, 768 y 1440 píxeles), sin desbordamientos ni errores
del navegador. Se verificaron las proporciones de los hexágonos, el hover, el
foco de teclado y la apertura y guardado del formulario de cuenta mediante el
botón Editar. Las pruebas utilizaron cuentas ficticias en una base local.

El refinamiento posterior del espacio de trabajo se revisó con Edge y Playwright
en local: 112 comprobaciones de pantalla entre los seis roles, en anchos de 320,
390, 768 y 1440 píxeles, sin desbordamientos ni errores del navegador. Incluyó
administración, edición de cuentas, apiarios, colmenas, producción, reportes,
expedientes y trazabilidad. La edición y el guardado de cuentas se comprobaron
mediante el botón Editar y navegación con teclado.

## Referencias del proyecto

- El trabajo con polinizadores da contexto al proyecto. [FAO](https://www.fao.org/pollination/es).
- El seguimiento sanitario aporta contexto a los registros de campo. [Programa Sanitario Apícola del ICA](https://www.ica.gov.co/areas/pecuaria/servicios/enfermedades-animales/programa-apicola).

## Propuesta local: cuaderno de campo (1 de diciembre de 2026)

Esta propuesta cambia la composición del espacio interno. Se mantiene local,
pendiente de revisión; no modifica la landing, el logo, el inicio de sesión,
la base de datos de producción ni los permisos.

- Directorio de apiarios en filas con icono hexagonal, ubicación, estado y flecha.
- Inicio con fotografía de contexto, accesos abiertos y orientación horizontal
  en escritorio; en móvil, la lectura es vertical.
- Seguimiento con navegación por anclas a las secciones disponibles para el rol,
  registros antes de altas en móvil y formularios sobre salvia.
- Tipografía de títulos más expresiva, superficies crema y miel, y menor uso
  de bordes y contenedores anidados.
- Administración, producción, revisión y clima comparten el mismo tratamiento.

El archivo `cuaderno.css` contiene la propuesta y se carga después del estilo
interior existente. No se agregan librerías ni JavaScript. Las acciones conservan
sus formularios MVC y Thymeleaf.

### Comprobación visual

Se inspeccionaron capturas reales de Edge mediante Playwright en local. El
navegador integrado no estuvo disponible: la revisión automática de su arranque
agotó el tiempo. El generador de conceptos también falló por conexión; por ello
no existe un concepto raster aprobado contra el cual afirmar fidelidad exacta.
La referencia de esta propuesta es su implementación HTML/CSS y las capturas
del navegador, pendientes de evaluación del usuario.

La primera revisión de esta propuesta incluyó 116 comprobaciones de pantalla
en los seis roles, a 320, 390, 768 y 1440 píxeles, sin errores ni desbordamientos.
También se abrió y guardó el formulario de cuenta. Las cifras previas de este
documento corresponden a revisiones anteriores.

| Aspecto | Criterio de revisión |
|---|---|
| Composición | Filas del directorio y áreas de consulta diferenciadas de los formularios |
| Tipografía | Títulos en Bricolage Grotesque, controles y texto en Nunito; fuentes locales |
| Paleta | Crema #faf7ef, bosque #284a38, salvia #e3ead3 y miel de la marca |
| Iconos | Marca única y hexágonos regulares con proporción de ancho/alto de raíz de 3 entre 2 |
| Fotografía | Recursos existentes, encuadre estable y sin superposición de texto sobre la imagen |
| Contenido | Subtítulo y nota de orientación del directorio añadidos; sin métricas inventadas ni nuevos permisos |
| Interacción | Enlaces nativos, botones de formulario, foco visible y movimiento reducido |

La revisión final agregó ocho comprobaciones de inicio y gestión tras el ajuste de composición. Se verificaron anclas de sección, estados de tareas, hover, foco por teclado y movimiento reducido: 124 comprobaciones de pantalla en total durante esta propuesta, además del guardado de cuenta.
