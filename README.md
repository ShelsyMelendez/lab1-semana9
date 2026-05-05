laboractorio 1 bloque 2
Shelsy Rubi Melendez Rodriguez 
SMSS096724
📌 Laboratorio Semana 9 - Vue.js

 🧠 Situación problemática
Muchas personas tienen dificultad para organizar sus tareas diarias, lo que provoca olvidos y desorden en sus actividades.

🎯 Solución
Se desarrolló una aplicación web de lista de tareas donde el usuario puede:
- Agregar tareas
- Marcar tareas como completadas
- Eliminar tareas


💻 Tecnologías utilizadas
- HTML
- CSS
- JavaScript
- Vue.js


⚙️ Vue.js
Vue.js es un framework de JavaScript que permite crear interfaces web dinámicas y reactivas de forma sencilla.

 📊 Variables reactivas
- `nuevaTarea`: almacena el texto del input
- `tareas`: lista de tareas
- `error`: mensajes de validación



🔄 Directivas utilizadas

- `v-model`: enlaza el input con los datos
- `v-for`: recorre la lista de tareas
- `v-if`: muestra mensajes de error
- `v-bind (:class)`: aplica estilos dinámicos



 ⚡ Eventos utilizados
- `@click` para agregar, eliminar y completar tareas



✔ Validación
Se valida que el usuario no ingrese tareas vacías usando `.trim()`.

Esto evita datos incorrectos dentro del sistema.



🧩 Diferencia entre v-model y v-bind
- v-model: enlace bidireccional con inputs
- v-bind: enlaza atributos HTML dinámicamente