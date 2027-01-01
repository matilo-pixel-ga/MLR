# Libro Rojo · iOS 2.0 · build 51

**Edición pública:** no contiene publicaciones históricas, registros privados ni fuentes personales. Las pruebas usan datos ficticios; el IPA público no importa esos datos. El icono público de sellado es un diseño alternativo; la edición privada conserva los recursos originales.

Proyecto SwiftUI para iOS 26. Conserva el identificador com.libro.rojo.ios. Antes de instalar, exporta una copia JSON desde el menú de la versión anterior. Usa la misma identidad de firma y evita desinstalar la app.

## Build 51 · Vigente

Sellos muestra cuatro opciones en dos filas. Vigente usa la imagen proporcionada, con inclinación aleatoria y borrado completo al tocarla con la goma.

## Build 50 · Sellos

Toca el sello turquesa junto a la goma. Elige Anulado, Aprobado o Borrador y toca la hoja. Cada impresión conserva su posición e inclinación en las anotaciones locales del lector. Toca Sellos y luego Dejar de sellar para salir. La goma elimina un sello completo por toque. Deshacer y Rehacer conservan su inclinación.

## Build 49 · Registro histórico de periódicos

Las 25 páginas originales se transcribieron en 34 publicaciones en el orden del documento. El texto de cada publicación está en el campo Texto. Los títulos breves se añadieron como índice. Se mantuvieron las fechas dentro del texto y se dejó vacío el campo Fecha para evitar atribuir fechas de publicación inciertas.

La app incorpora los registros al actualizar y conserva el Periódico actual por separado. Usa + para añadir otra publicación, o el menú para editar la visible o buscar por título y contenido. La copia JSON incluye los registros. Los trazos y marcadores del PDF anterior no se trasladan a las páginas recompuestas.

## Build 48 · Rescriptos y biblioteca

Al cargar una copia local, importada o sincronizada, MLR convierte las normas en rescriptos. Conserva sus identificadores, números, fechas, textos, subtipos y correspondencias. El cuaderno de Vetos queda oculto y sus registros se conservan en las copias. Las votaciones militares siguen funcionando.

Avances, Pendientes y Wishlist tienen libros propios. Pulsa + para añadir y abre Gestión y registros para completar tareas o deslizar una compra hacia la izquierda y marcarla como comprada. La build 49 sustituye el visor PDF de esta versión por entradas editables.

Para probar en un iPhone, abre Folder de ocurrencias y cancela una entrada. Repite guardando texto. En ambos casos el formulario debe cerrarse sin mostrar su botón de borrador. Desliza una entrada hacia abajo y vuelve a abrirla desde el botón de borrador para comprobar que conserva el contenido.

## Build 47 · Gobierno militar

Se integró Folio main 791256d493a0b40a3f3dea04e787083a612f6a06 sobre la base d973579 mediante fusión de tres vías del lector web de iOS. Conserva los gestos de MLR. Solicita 120 Hz en primer plano, sujetos a iOS y WebKit.

Comando y Cuarteles editan el conjunto vigente. Cada cambio guarda una copia independiente con hora y notas. Las actas anteriores permiten corregir la fecha y las notas. Para generar el ejemplo ficticio ejecuta python Tests/military47.py ejemplo.pdf con Node y PyMuPDF.

## Build 46 · Historial de celulares

Esta edición privada incorpora 38 etapas de uso de uno a tres equipos, en el orden de las capturas. El campo Periodo reproduce el intervalo indicado. La carga inicial se ejecuta también al actualizar desde la build 45. El formulario permite cambiar los modelos, la memoria, el periodo, la descripción y la foto.

## Build 45 · Lectura de una página

Un toque muestra u oculta las herramientas. Desliza horizontalmente para pasar una página. Los gestos con varios dedos se descartan. Selecciona una herramienta para dibujar y vuelve a tocarla para regresar a la lectura. Historial de celulares también muestra registros de espacios anteriores llamados Celulares, Historial de teléfonos e Historial de celulares. Esta edición contiene datos privados.

## Build 44 · Composición de párrafos

Los 19 libros justifican el cuerpo del texto con separación silábica en español. Se conservan los saltos manuales y la última línea queda libre. Los guiones de composición solo aparecen en la lectura. Esta edición privada conserva los registros de la build 43.

## Build 43 · Edición privada

El ZIP, la aplicación compilada y sus copias contienen datos personales. Mantén el proyecto y los artefactos en privado. Al arrancar se integran una sola vez 21 registros de Foto.pdf. Los textos sin fecha se presentan en el orden del documento. Las dos páginas manuscritas se conservan como fotografías. Puedes editar sus títulos o reemplazar las fotos. Los registros forman parte del archivo habitual de Libro Rojo y de su sincronización si has vinculado Mi Central.

## Build 42 · Diecinueve libros

Desde cualquier portada usa + para abrir directamente el formulario. Desliza la hoja hacia abajo para minimizarla. Los borradores se conservan en memoria mientras la app está abierta. Toca la barra inferior para continuar. Cancelar descarta el borrador. En Gobierno militar, el selector del formulario nuevo cambia entre Mociones, Entradas, Comando y Cuarteles. Los cambios de sección conservan los valores provisionales hasta guardar o cancelar.

Gestión y registros abre la lista del libro seleccionado y permite buscar y editar. En Gobierno militar se puede reordenar el Comando. Herramientas y copias conserva las funciones administrativas. En modo lectura un toque cambia la visibilidad de los controles. Desliza a la derecha para retroceder y a la izquierda para avanzar. Con un instrumento activo, los trazos siguen disponibles.

Las seis nuevas colecciones usan el archivo de registros existente. Auguri permite autor y dedicatoria. Ya es hora acepta una foto sola, una página fotográfica seguida de texto o una imagen integrada. Biblia numera por líneas o párrafos desde el número elegido, o deja el texto libre. Folder de ocurrencias agrupa asientos cronológicos. Escuela Militar enumera lecciones en números romanos. Historial de celulares intercala fichas con modelo, marca, periodo, foto y descripción.

La tipografía Allison Script se incluye para uso personal en Economía y el cuerpo del Marco común. Se conserva su licencia en assets/edition. Tests/allison42.py convierte el OTF desde el ZIP original. Para probar la composición usa python3 Tests/preview42.py con Node, Python y PyMuPDF tras extraer ambos ZIP. La variable PHOTO admite una ruta JPEG para comprobar las páginas con imagen.

## Build 41 · Trece libros

Se integró la rama main de Folio del 28 de diciembre de 2026 mediante una combinación de tres vías con la base 1a4b5ab. Se conservaron los cambios de MLR en el lector, el almacenamiento, la composición, la barra y los formularios. Los recursos de Folio-Type-37 siguen iguales.

Cada apertura desde la portada muestra el comienzo del último registro. El índice y las búsquedas permiten ir a un destino explícito. Peso eduardino agrupa cinco cotizaciones por hoja y usa una escala común. El gráfico conecta observaciones consecutivas a intervalos iguales. Las fechas y las notas aparecen debajo. La línea temporal sigue mostrando las cotizaciones. En Vetos se recupera el formulario con foto, alcance, estado y levantamiento para vetos parciales o indefinidos. Cuarteles vuelve a Gobierno militar y alimenta las sugerencias de autoría.

Economía oculta los decimales finales innecesarios, el efectivo en cero y la numeración. La fuente Notera recibida es idéntica a la anterior. Se conservan las cifras de Caveat. Las muestras de Tests/Preview usan datos ficticios. Para reproducirlas desde la raíz usa python3 Tests/preview41.py con Node y PyMuPDF.

## Build 40 · Ediciones y credenciales

Normas recupera el filete superior y los espacios. Marco común usa Tomatoes. El Periódico pasa a una columna en blanco y negro. Rituales va en negrita. Objetos sagrados mantiene el marco sin emblemas en las esquinas. En Gobiernos, el formulario guarda por separado el nombre y el cargo, conserva las firmas anteriores y compone la credencial en Edwardian. Datos importantes se lee de arriba abajo en cada columna. Economía usa Notera con cifras Caveat y resaltador translúcido. Las cotizaciones continúan en Línea temporal.

Paquete de uso personal. Mantén en privado las fuentes adjuntas y revisa sus licencias antes de distribuir la app. Tests/fonts40.py reconstruye los tres recursos desde los ZIP originales. Para generar muestras con Node y PyMuPDF ejecuta python3 Tests/preview40.py en la raíz del proyecto después de extraer los dos paquetes.

## Build 39 · Lectura y edición

El botón de la izquierda lleva a la última página. El botón + abre el formulario del libro seleccionado. En Gobierno militar crea una entrada. Las mociones siguen en el menú de gestión. En Economía usa + para un ingreso, − para un egreso y ✓ para validar el saldo bancario. Los depósitos de efectivo se muestran en azul para distinguirlos de los ingresos.

Con el libro abierto, pulsa los tres puntos y elige Editar registro. Si la vista incluye varios registros, elige uno de la lista. En la línea temporal se edita la fuente del acontecimiento. Se mantienen las restricciones de los movimientos de efectivo ya depositados.

En Gobiernos escribe un firmante por línea y firma sobre la raya con la pluma de Folio. Los trazos son locales al lector de ese dispositivo y no se incluyen en la copia JSON. La posición se conserva por registro y nombre del firmante. Revisa las firmas si eliminas o renombras firmantes. Las anotaciones antiguas de la build 38 pueden desplazarse al cambiar de formato.

Las fotos son opcionales y se guardan en el registro. El periódico convierte su foto a blanco y negro. El texto de una ficha antigua de Datos importantes reúne su valor, campos y notas cuando se edita. Se conserva el adjunto anterior. Las tipografías adicionales, con sus licencias OFL, se incluyen dentro de Folio/assets/edition.

Las instrucciones de las versiones anteriores describen su funcionamiento en ese momento.

## Build 38 · Ediciones individuales

Los once libros tienen estilos de página independientes. La línea temporal, el libro contable, las curiosidades y el marco común agrupan entradas breves. Las ilustraciones son motivos decorativos. Las anotaciones a mano pueden cambiar de posición al redistribuir el texto. El archivo de fuentes sigue siendo Folio-Type-37.zip.

Cada movimiento muestra los saldos históricos de banco y efectivo y el total después del asiento. Los depósitos transfieren efectivo al banco. El saldo inicial bancario se deduce del saldo vigente y los movimientos registrados. Las verificaciones y listas no alteran ese cálculo.

## Build 37 · Una biblioteca de once libros

El estante de Folio sustituye las pestañas. Desliza entre las portadas o usa el índice. El botón situado junto al + abre la primera página de la entrada más reciente del libro seleccionado. Dentro del lector, toca el centro de la página para ver la barra.

El + muestra primero las opciones del libro seleccionado. Desde ese menú puedes crear registros en cualquier libro, derogar normas y reglas, consultar las listas de edición, gestionar la Junta Militar, acceder a pendientes, proyectos y espacios, importar o exportar JSON y abrir Mi Central. Las gestiones se presentan en hojas nativas sobre la biblioteca. Los borradores de normas minimizados se reanudan al volver al formulario.

Normas, Periódico, Línea temporal, Rituales, Objetos sagrados, Gobiernos, Datos importantes, Gobierno militar y Economía se leen en orden cronológico ascendente. Marco Común mantiene la numeración de creación. Derogadas reúne normas y reglas en orden de derogación. Las entradas antiguas sin fecha se colocan al principio. Para las ediciones de Periódico escribe el titular en la primera línea y la noticia en las siguientes. En Gobiernos se cuentan los días del mandato incluyendo el de inicio. Gobierno militar reúne mociones, votos y entradas. Economía incluye movimientos, verificaciones, cotizaciones, avances, pendientes y Wishlist.

## Reanudar la lectura

El lector carga el módulo PDF junto con el resto del código al iniciar. Se ejecuta dentro de la página para evitar que WebKit solicite otra copia después del bloqueo de pantalla. Al volver, la app comprueba el servidor de recursos locales. Conserva el libro abierto y vuelve a dibujar las páginas que faltan. Si WebKit termina el proceso, intenta abrir el mismo tomo desde la última posición guardada. El formato de los datos no cambia.

En el iPhone, abre una norma de varias páginas, pasa a la segunda, bloquea y desbloquea la pantalla y cambia de página. Repite con Marco Común. Comprueba también el cierre y la reapertura del libro en vertical.

## Lector

Toca la portada roja para abrir Normas. Desliza el estante o toca el lomo azul y luego la portada para leer Marco Común. Toca el centro de la página para volver a mostrar los controles. En la esquina superior, el menú de tres puntos abre Configuración de Folio. Los ajustes originales de Folio están en inglés. Las opciones de luz, encuadernación y tipografía se encuentran también en las barras del lector.

Los libros se componen localmente al cambiar el contenido. Cada norma vigente empieza en una página nueva, en orden de publicación ascendente. Sin registros se muestra una página informativa. Las opciones de estilo conservan los saltos de página obligatorios.

La copia JSON de Libro Rojo contiene las normas y reglas originales. Las anotaciones y los ajustes de Folio usan el almacenamiento de WebKit en el dispositivo. La copia ZIP de Folio es independiente y contiene texto y PDF privados. Al restaurar solo se combinan las marcas de los tomos con el mismo contenido. Para evitar que las notas se atribuyan a otra norma, las páginas se relacionan por identificador y posición dentro de cada norma. Al editar un texto, las marcas manuscritas pueden desplazarse. Al eliminar una página o derogar una norma, sus marcas salen de la edición activa. Exporta la copia Folio si deseas conservar la edición anterior.

El lector usa WKWebView y un origen local 127.0.0.1 para cargar los módulos y recursos estáticos de la aplicación. Las normas se entregan con la API de WebKit. No se necesita el sitio remoto. El catálogo externo y la importación o eliminación arbitraria de libros están desactivados. Si WebGL no está disponible, siguen funcionando los contadores y las listas nativas.

## Integración de Folio

Folio © 2026 proclus381, https://github.com/proclus381/folio, revisión d973579d2fd72b6234d0f2ff2da7f64c4da2af53. Se incluyen el código fuente del lector, sus dependencias y los avisos y términos originales en LibroRojo/Folio/COPYRIGHT y LICENSE (GPLv3). Cambios del 26 de diciembre de 2026 en index.html, js/main.js, js/library.js, js/type/worker.js y js/type/compose.js. Se añadieron js/libro.js y js/type/libro.js para la integración y la composición por norma. Conserva las licencias de las fuentes y bibliotecas incluidas. Se pueden consultar en las carpetas fonts, assets/type y vendor.

## Comprobación en iPhone

Después de compilar, verifica en modo avión las once portadas, cambios de orientación y gestos. Prueba una ley corta, otra larga y una tercera corta. Deroga la segunda y verifica que Total la conserva, Vigentes la excluye y Derogadas la muestra. Cierra y abre la app y comprueba los ajustes. La prueba automática de Swift se ejecuta con bash Tests/run.sh. Las pruebas del lector en navegador usan datos de ejemplo y no sustituyen la prueba de WebKit en un dispositivo.

## Novedades del build 33

- En Militar → Comando, el primer miembro de la Junta Militar es el Jefe Supremo. El borrado se recuerda por identificador. Una lista vacía en una copia válida se respeta al iniciar. Si una versión anterior ya guardó miembros restaurados, hay que borrarlos una última vez.
- La lista de edición de la línea temporal presenta primero los hechos recientes. El libro comienza por los más antiguos. Las horas se muestran en Lima. Las fechas sin hora quedan al final de su día, sin inventar una hora visible.
- En Información, mantén pulsada una tarjeta y arrástrala sobre otra. El borde dorado indica el destino. El orden se guarda en el libro y se incluye en la exportación JSON.
- Objetos sagrados permite registrar ubicación, motivo, origen y cuidados. En Datos importantes escribe un nombre y un valor, por ejemplo «Talla de short» y «XL». En Rituales personales usa una línea por ítem o paso. Las marcas de progreso duran mientras tienes abierto el ritual. Puedes reiniciar cada lista.
- Las fichas personales pertenecen al libro y siguen su configuración de sincronización. Las copias JSON también contienen estos datos.
- Para verificar en iOS, borra el último miembro y vuelve a abrir la app antes y después de sincronizar. Prueba también el arrastre con un espacio propio y la navegación con VoiceOver y Reducir movimiento.

## Exportar una IPA sin firmar

1. El ZIP incluye fuentes, recursos personales y las publicaciones transcritas. Mantenlo en privado. Para compilar en Xcode extrae el contenido y abre LibroRojo.xcodeproj.
2. En GitHub Actions puedes usar los archivos extraídos, incluida la carpeta .github, o colocar Libro-Rojo-49.zip en la raíz del repositorio privado y copiar workflow-para-github.txt a .github/workflows/build-ipa.yml. El flujo prioriza el archivo ZIP.
3. En Actions abre «Compilar IPA de Mi Libro Rojo». Un push a main o master activa la compilación. También puedes usar Run workflow. Descarga el artefacto Mi-Libro-Rojo-iOS y extrae Mi-Libro-Rojo.ipa. Firma la IPA antes de instalarla.

## Economía · Deslizar para registrar

En Externo, elige Sumar o Restar, completa el movimiento y pulsa Revisar. Puedes volver a Editar antes de registrar. Desliza la barra hacia arriba hasta sentir el toque y suelta. Para cancelar vuelve al punto de partida. Confirmar abre una alternativa de dos toques. El gesto registra el movimiento en Libro Rojo sin transferir dinero. Editar movimientos existentes y depositar efectivo conservan sus flujos anteriores.

La animación en SwiftUI adapta las tres grabaciones compartidas, en especial Pull to Send de @suriadesign. La luz inferior sigue el dedo y el borde se ilumina con la confirmación. Con Reducir movimiento se omite el vuelo de la flecha.

En iPhone prueba un arrastre incompleto, uno que cruce el umbral y vuelva, un gasto válido y un ingreso en efectivo. Solo los dos últimos deben crear registros. El efectivo queda pendiente hasta depositarlo. Verifica también VoiceOver, Reducir movimiento y el botón Editar.

## Información

Pulsa la portada para registrar el primer gobierno. El mandato vigente con inicio más reciente ocupa la portada. Las fechas usan Lima y el conteo incluye el primer día. Los hechos se agregan desde el botón + de Línea temporal. Los vínculos manuales se ven en ambos sentidos. Las coincidencias por fecha muestran actividad durante el mandato, sin atribuir autoría.

Proyectos conserva el historial y añade estado, inicio y plazo. La agenda reúne plazos, términos y próximos aniversarios. Las elecciones calculan porcentajes sobre los votos de las candidaturas ingresadas. Para crear un espacio toca + junto a Espacios. Mantén pulsada su tarjeta para cambiar el nombre o eliminarlo cuando esté vacío.

Cada registro permite un adjunto de hasta 5 MB desde Archivos. Fotos, PDF, texto, RTF y audio se incluyen en la copia JSON y, si está vinculada, en la sincronización con Mi Central. No publiques tus copias en GitHub. Esta entrega no modifica el servidor. Una política de tamaño o compatibilidad del servidor puede impedir la sincronización.

## Comportamiento y comprobaciones

Los datos antiguos de Cuarteles se conservan en las copias. El primer miembro de Comando tiene la jefatura. La compra crea un avance con el precio estimado y no modifica saldos. El almacenamiento principal pasa a archivos privados de Application Support al guardar y conserva una copia anterior. La primera lectura admite los datos del build 30.

Ejecuta bash Tests/run.sh para verificar la sintaxis y las pruebas del modelo. En iPhone comprueba también lo siguiente.

- Crea una norma y usa Revisar con Apple Intelligence. Comprueba el texto al volver, el crecimiento del campo y que una norma guardada abra sin teclado.
- Arrastra al último miembro al primer puesto y reinicia. Verifica que el cambio no altere los votos registrados.
- Desliza una compra, toca Comprado y comprueba el aviso, el total y Avances.
- Crea un mandato y una autoridad. Comprueba el gráfico, las fechas límite y los vínculos. Exporta y recupera un adjunto desde la copia. Revisa la sincronización si usas Mi Central.

## Diseño nativo

El sello geométrico se dibuja en Canvas. La portada combina tinta granate, lámina dorada y numeración monoespaciada. Se usan controles del sistema, tarjetas con respuesta al toque, entrada escalonada, transiciones numéricas y detalle desplegable. Se respeta Reducir movimiento en los efectos principales.

Referencias de diseño consultadas para adaptar patrones a SwiftUI, sin dependencias de JavaScript:

- https://reactbits.dev/ y https://ui.aceternity.com/ para movimiento escalonado y composición de la portada.
- https://motion-primitives.com/docs/animated-number y https://www.cult-ui.com/docs/components/expandable para contadores y expansión de hechos.
- https://animate-ui.com/ y https://libraries.dev/ para microinteracciones.
- https://github.com/emilkowalski/skills, https://github.com/Leonxlnx/taste-skill, https://www.ui-skills.com/ y https://github.com/vercel-labs/agent-skills para ritmo y respuesta táctil.
- https://github.com/Appllama/appllama-skills para jerarquía, tipografía dinámica y navegación nativa.
