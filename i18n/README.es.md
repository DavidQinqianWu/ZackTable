<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  Un cliente de bases de datos nativo para Mac, pensado para programar con IA.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Español</strong>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Proponer una idea</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Hacer una pregunta</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Informar de un error</a>
</p>

En alemán, *zack!* *【tsak】* significa «¡así de rápido!»

Tu asistente de IA dice que el ticket está cerrado. ¿Seguro? Pulsa **⌘P**, escribe unas letras y ¡*zack*! Ahí tienes la tabla. Comprueba el estado y echa un vistazo a las notas. ¿Siguen ahí las dos?

**ZackTable** es un cliente ligero de PostgreSQL para Mac. Lo creé con SwiftUI y AppKit para darle una interfaz nativa, limpia y agradable a la vista, por la que puedas moverte con rapidez. La app está disponible en inglés y alemán.

- ⌨️ **¿Era `created_at` o `created_on`?** Mientras escribes, el editor SQL te sugiere tablas y columnas de tu base de datos. Abre otra pestaña para comparar resultados sin perder la primera consulta.
- 🔒 **Tus consultas van directas a tu base de datos.** En las conexiones remotas, ZackTable comprueba la identidad del servidor. Las consultas se ejecutan en transacciones de solo lectura. Sin cuenta de ZackTable, sin analíticas y sin procesos auxiliares en segundo plano.
- ✏️ **¿Un valor incorrecto? Corrígelo ahí mismo.** Haz doble clic en una celda de cualquier tabla con clave primaria. No se escribe nada hasta que pulsas **⌘S**, revisas los cambios y los confirmas. Las bases de datos remotas empiezan bloqueadas. Para modificarlas, desbloquéalas con Touch ID o la contraseña de tu Mac.
- 🧹 **Tu Mac, tus reglas.** Elige **Use Without Saving** para conservar el historial de las nuevas consultas solo en memoria o selecciona una carpeta para tu espacio de trabajo. Antes de desinstalar la app, abre **Settings → Prepare for Uninstall…** para revisar tus espacios de trabajo y preferencias y elegir cuáles borrar.

![ZackTable en vista dividida: a la izquierda, una consulta que combina dos tablas y sus resultados; a la derecha, la tabla orders, todo con datos de ejemplo](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Por qué creé ZackTable

Quería saber adónde iban mis consultas y qué dejaba una app de bases de datos en mi Mac. Con ZackTable puedes comprobar ambas cosas.

**¿Adónde van mis consultas?** ZackTable envía el SQL directamente al servidor PostgreSQL que elijas. No recibo tus consultas ni sus resultados, y tampoco puedo ver lo que consultas a través de la app. Tu servidor puede guardar un registro de las consultas.

**¿Qué se queda en mi Mac?** Si guardas el espacio de trabajo, el archivo conserva en texto plano los datos de conexión y las consultas SQL enviadas, incluso las que fallaron. También guarda un registro de tus ediciones e importaciones, con los valores antiguos y nuevos de las celdas modificadas. No guarda los resultados de las consultas ni el contenido del campo de contraseña. Para localizar el archivo, abre **Settings → Local Data → Show in Finder**. Al borrar el historial local, podrían quedar datos en los registros del servidor, las copias de seguridad o las copias sincronizadas.

**Haz la prueba.** Guarda un espacio de trabajo nuevo y ejecuta `SELECT 6 * 7` en una base de datos de prueba. Observa en un monitor de red a qué servidores se conecta ZackTable. Abre después el archivo del espacio de trabajo. Verás la consulta en el historial. El resultado `42` aparece en la tabla y no se guarda en el archivo.

## Construyamos ZackTable juntos

💡 **Tu primera aportación puede ser una sola frase.**

Soy desarrollador y vivo en Alemania. Mi asistente de programación con IA sabe escribir en Swift, pero nunca le he oído decir entre suspiros «¿De verdad tengo que hacer clic ahí cinco veces?». Seguro que tú sí lo has dicho. 😉

Lo que más me gusta del código abierto es que cualquiera puede ayudar a dar forma a las herramientas que usa. El código fuente de ZackTable es privado, pero la conversación está abierta a todos.

> «¿Podría hacer clic en el `customer_id` de un pedido e ir directamente a ese cliente?»

[Comparte tu idea](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) en el idioma que prefieras. No hace falta escribir código ni abrir una pull request.

> 🎁 **Si acepto tu propuesta, podrás usar ZackTable gratis de por vida**, con las mismas actualizaciones que quienes compren la app.

Si Apple permite usar códigos promocionales para este programa, te enviaré el tuyo en privado cuando lance ZackTable en el Mac App Store. Antes del lanzamiento te confirmaré cómo recibirás la app.

<details>
<summary><strong>De tu primera propuesta a tu copia gratuita</strong></summary>

1. **Cuéntame qué te hizo perder tiempo.** ¿Qué intentabas hacer? ¿Cómo te gustaría que funcionara? Si alguien ya ha propuesto lo mismo, añade tu ejemplo a ese hilo.
2. **Sigue el hilo.** Si acepto tu propuesta, te responderé allí para contarte qué tengo pensado cambiar. Cuando publique el cambio, volveré al hilo para indicar el número de versión y explicar cómo probarlo.
3. **Consigue la versión completa.** Si recibes un código, [canjéalo en el Mac App Store](https://support.apple.com/es-es/guide/app-store/fir075860b0c/mac) antes de que caduque. No hace falta comprar nada, puntuar la app ni escribir una reseña.

</details>

**No publiques datos privados.** Usa ejemplos ficticios y revisa las capturas de pantalla antes de compartirlas. Omite las contraseñas, las cadenas de conexión, los datos de clientes y los archivos del espacio de trabajo.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
