# asistencia-QR
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Asistencia con QR</title>
  <link rel="stylesheet" href="styles.css">
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
</head>
<body>
  <header>
    <h1>Asistencia estudiantes con QR</h1>
  </header>

  <main>
    <section class="card">
      <h2>Lector de código QR</h2>
      <button id="btnIniciarQR">Iniciar lector QR</button>
      <button id="btnDetenerQR" disabled>Detener lector</button>
      <div id="qr-reader" style="width: 100%; max-width: 400px; margin-top: 10px;"></div>
      <p id="qr-status"></p>
    </section>

    <section class="card">
      <h2>Registro de asistencias</h2>
      <button id="btnExportar">Exportar asistencias (CSV)</button>
      <table>
        <thead>
          <tr>
            <th>Fecha</th>
            <th>Hora</th>
            <th>Grado</th>
            <th>Código</th>
            <th>ID</th>
            <th>Nombre</th>
            <th>Estado</th>
          </tr>
        </thead>
        <tbody id="tablaAsistencias"></tbody>
      </table>
    </section>

    <section class="card">
      <h2>Administrar estudiantes</h2>

      <form id="formEstudiante">
        <input type="hidden" id="idxEdicion">
        <div class="fila">
          <label>Nombre:</label>
          <input type="text" id="nombre" required>
        </div>
        <div class="fila">
          <label>Grado:</label>
          <input type="number" id="grado" required>
        </div>
        <div class="fila">
          <label>ID:</label>
          <input type="text" id="idEst" required>
        </div>
        <div class="fila">
          <label>Código:</label>
          <input type="text" id="codigo" required>
        </div>
        <div class="fila botones-form">
          <button type="submit" id="btnGuardar">Guardar</button>
          <button type="button" id="btnCancelarEdicion">Cancelar</button>
        </div>
      </form>

      <h3>Lista de estudiantes</h3>
      <table>
        <thead>
          <tr>
            <th>Nombre</th>
            <th>Grado</th>
            <th>ID</th>
            <th>Código</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody id="tablaEstudiantes"></tbody>
      </table>
    </section>
  </main>

  <footer>
    <small>App de asistencia con QR</small>
  </footer>

  <script src="app.js"></script>
</body>
</html>
* {
  box-sizing: border-box;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

body {
  margin: 0;
  background: #f3f4f6;
  color: #111827;
}

header {
  background: #1f2937;
  color: #f9fafb;
  padding: 1rem;
  text-align: center;
}

main {
  max-width: 1100px;
  margin: 1rem auto 2rem;
  padding: 0 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.card {
  background: #ffffff;
  border-radius: 8px;
  padding: 1rem;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

h1, h2, h3 {
  margin: 0 0 0.5rem;
}

button {
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  padding: 0.4rem 0.8rem;
  cursor: pointer;
  font-size: 0.9rem;
}

button[disabled] {
  background: #9ca3af;
  cursor: not-allowed;
}

button:hover:not([disabled]) {
  background: #1d4ed8;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 0.5rem;
  font-size: 0.85rem;
}

th, td {
  border: 1px solid #e5e7eb;
  padding: 0.3rem 0.4rem;
  text-align: left;
}

th {
  background: #f9fafb;
}

.fila {
  display: flex;
  flex-direction: column;
  margin-bottom: 0.4rem;
}

.fila label {
  font-size: 0.8rem;
  margin-bottom: 0.1rem;
}

.fila input {
  padding: 0.3rem;
  border-radius: 4px;
  border: 1px solid #d1d5db;
}

.botones-form {
  flex-direction: row;
  gap: 0.5rem;
}

#qr-status {
  margin-top: 0.5rem;
  font-size: 0.85rem;
}

footer {
  text-align: center;
  padding: 0.5rem;
  font-size: 0.75rem;
  color: #6b7280;
}
// =======================
// 1. Datos iniciales
// =======================
const estudiantesIniciales = [
  { nombre: "CABALLERO MITICANOY DILAN ALEXIS", grado: 1, id: "1117977084", codigo: "552" },
  { nombre: "CARDOZO PERDOMO MAIKOL ADRIAN", grado: 1, id: "1117977126", codigo: "495" },
  { nombre: "CASTRO ORTIZ ERICK SANTIAGO", grado: 2, id: "1084336035", codigo: "615" },
  { nombre: "CASTRO ORTIZ HELENA SOFIA", grado: 2, id: "1083934303", codigo: "620" },
  { nombre: "LOZANO ESCUDERO NATALIE ALEXANDRA", grado: 2, id: "1117975702", codigo: "194" },
  { nombre: "MENJURA CORTEZ JAROLD", grado: 4, id: "1117975992", codigo: "200" },
  { nombre: "MENJURA CORTEZ JORMAN", grado: 1, id: "1212463178", codigo: "191" },
  { nombre: "ORTIZ RIVAS LAURA DIRLENY", grado: 4, id: "1117976643", codigo: "201" },
  { nombre: "ORTIZ YUSTES JAIDI JIRLENI", grado: 4, id: "1126141434", codigo: "202" },
  { nombre: "ORTIZ YUSTES JARLEYDY YIRIANY", grado: 0, id: "1118030446", codigo: "649" },
  { nombre: "OSPINA NAÑEZ PAULA VALENTINA", grado: 3, id: "1215966113", codigo: "196" },
  { nombre: "OSPINA SANTOFIMIO CRISTIAN CAMILO", grado: 2, id: "1215969119", codigo: "192" },
  { nombre: "OSPINA SANTOFIMIO YULITZA FERNANDA", grado: 4, id: "1117973426", codigo: "203" },
  { nombre: "OSPINA TOVAR YERMINSON STEVEN", grado: 4, id: "1117974712", codigo: "204" },
  { nombre: "RODRIGUEZ USUGA KEINER FERNANDO", grado: 2, id: "1115954026", codigo: "527" },
  { nombre: "RODRIGUEZ USUGA MONICA YINETH", grado: 5, id: "1115949455", codigo: "534" },
  { nombre: "RUIZ GIL JESÚS DAVID", grado: 4, id: "1118028238", codigo: "535" },
  { nombre: "SULEZ MONA JHON EIDER", grado: 2, id: "1211963764", codigo: "95" },
  { nombre: "SULEZ MONA MARIA ALEJANDRA", grado: 4, id: "1211963438", codigo: "111" },
  { nombre: "VALENCIA TAMAYO BELSY YULIANA", grado: 5, id: "1117976905", codigo: "208" },
  { nombre: "YUSTES MEDINA YURLEDI YANETH", grado: 2, id: "1214463245", codigo: "197" }
];

let estudiantes = [];
let asistencias = [];
let html5Qr = null;

// =======================
// 2. Utilidades
// =======================
function cargarEstudiantes() {
  const guardados = localStorage.getItem("estudiantes_qr");
  if (guardados) {
    estudiantes = JSON.parse(guardados);
  } else {
    estudiantes = [...estudiantesIniciales];
    guardarEstudiantes();
  }
}

function guardarEstudiantes() {
  localStorage.setItem("estudiantes_qr", JSON.stringify(estudiantes));
}

function renderEstudiantes() {
  const tbody = document.getElementById("tablaEstudiantes");
  tbody.innerHTML = "";
  estudiantes.forEach((est, idx) => {
    const tr = document.createElement("tr");
    tr.innerHTML = `
      <td>${est.nombre}</td>
      <td>${est.grado}</td>
      <td>${est.id}</td>
      <td>${est.codigo}</td>
      <td>
        <button onclick="editarEstudiante(${idx})">Editar</button>
        <button onclick="eliminarEstudiante(${idx})">Eliminar</button>
      </td>
    `;
    tbody.appendChild(tr);
  });
}

function renderAsistencias() {
  const tbody = document.getElementById("tablaAsistencias");
  tbody.innerHTML = "";
  asistencias.forEach(a => {
    const tr = document.createElement("tr");
    tr.innerHTML = `
      <td>${a.fecha}</td>
      <td>${a.hora}</td>
      <td>${a.grado}</td>
      <td>${a.codigo}</td>
      <td>${a.id}</td>
      <td>${a.nombre}</td>
      <td>${a.estado}</td>
    `;
    tbody.appendChild(tr);
  });
}

function buscarEstudiantePorCodigo(codigo) {
  return estudiantes.find(e => e.codigo === codigo);
}

function yaMarcadoHoy(codigo) {
  const hoy = new Date().toISOString().split("T")[0];
  return asistencias.some(a => a.codigo === codigo && a.fecha === hoy);
}

// =======================
// 3. Asistencia
// =======================
function marcarAsistenciaPorCodigo(codigo) {
  const status = document.getElementById("qr-status");
  const est = buscarEstudiantePorCodigo(codigo);

  if (!est) {
    status.textContent = `Código no encontrado: ${codigo}`;
    status.style.color = "red";
    return;
  }

  if (yaMarcadoHoy(codigo)) {
    status.textContent = `Ya se marcó asistencia hoy para: ${est.nombre}`;
    status.style.color = "orange";
    return;
  }

  const ahora = new Date();
  const fecha = ahora.toISOString().split("T")[0];
  const hora = ahora.toTimeString().split(" ")[0];

  asistencias.push({
    fecha,
    hora,
    grado: est.grado,
    codigo: est.codigo,
    id: est.id,
    nombre: est.nombre,
    estado: "Presente"
  });

  renderAsistencias();
  status.textContent = `Asistencia registrada: ${est.nombre} (código ${est.codigo})`;
  status.style.color = "green";
}

// =======================
// 4. Exportar CSV
// =======================
function exportarCSV() {
  if (asistencias.length === 0) {
    alert("No hay asistencias registradas.");
    return;
  }

  const encabezados = [
    "Fecha",
    "Hora",
    "Grado",
    "Codigo",
    "ID",
    "Nombre",
    "Estado"
  ];

  const filas = asistencias.map(a => [
    a.fecha,
    a.hora,
    a.grado,
    a.codigo,
    a.id,
    `"${a.nombre}"`,
    a.estado
  ].join(","));

  const csv = [encabezados.join(","), ...filas].join("\n");
  const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
  const url = URL.createObjectURL(blob);

  const link = document.createElement("a");
  link.href = url;
  link.download = "asistencias_qr.csv";
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  URL.revokeObjectURL(url);
}

// =======================
// 5. CRUD estudiantes
// =======================
function limpiarFormulario() {
  document.getElementById("idxEdicion").value = "";
  document.getElementById("nombre").value = "";
  document.getElementById("grado").value = "";
  document.getElementById("idEst").value = "";
  document.getElementById("codigo").value = "";
  document.getElementById("btnGuardar").textContent = "Guardar";
}

function editarEstudiante(idx) {
  const est = estudiantes[idx];
  document.getElementById("idxEdicion").value = idx;
  document.getElementById("nombre").value = est.nombre;
  document.getElementById("grado").value = est.grado;
  document.getElementById("idEst").value = est.id;
  document.getElementById("codigo").value = est.codigo;
  document.getElementById("btnGuardar").textContent = "Actualizar";
}

function eliminarEstudiante(idx) {
  if (!confirm("¿Eliminar este estudiante?")) return;
  estudiantes.splice(idx, 1);
  guardarEstudiantes();
  renderEstudiantes();
}

window.editarEstudiante = editarEstudiante;
window.eliminarEstudiante = eliminarEstudiante;

// =======================
// 6. Lector QR
// =======================
function iniciarLectorQR() {
  const btnIniciar = document.getElementById("btnIniciarQR");
  const btnDetener = document.getElementById("btnDetenerQR");
  const status = document.getElementById("qr-status");

  if (html5Qr) return;

  html5Qr = new Html5Qrcode("qr-reader");

  const config = { fps: 10, qrbox: 250 };

  Html5Qrcode.getCameras().then(cameras => {
    if (!cameras || cameras.length === 0) {
      status.textContent = "No se encontraron cámaras.";
      status.style.color = "red";
      return;
    }

    const camId = cameras[0].id;

    html5Qr.start(
      camId,
      config,
      (decodedText) => {
        marcarAsistenciaPorCodigo(decodedText.trim());
      }
    ).then(() => {
      status.textContent = "Lector QR iniciado. Escanea un código.";
      status.style.color = "black";
      btnIniciar.disabled = true;
      btnDetener.disabled = false;
    }).catch(err => {
      status.textContent = "Error al iniciar el lector: " + err;
      status.style.color = "red";
    });
  }).catch(err => {
    status.textContent = "Error al acceder a la cámara: " + err;
    status.style.color = "red";
  });
}

function detenerLectorQR() {
  const btnIniciar = document.getElementById("btnIniciarQR");
  const btnDetener = document.getElementById("btnDetenerQR");
  const status = document.getElementById("qr-status");

  if (!html5Qr) return;

  html5Qr.stop().then(() => {
    html5Qr.clear();
    html5Qr = null;
    status.textContent = "Lector QR detenido.";
    status.style.color = "black";
    btnIniciar.disabled = false;
    btnDetener.disabled = true;
  }).catch(err => {
    status.textContent = "Error al detener el lector: " + err;
    status.style.color = "red";
  });
}

// =======================
// 7. Eventos iniciales
// =======================
document.addEventListener("DOMContentLoaded", () => {
  cargarEstudiantes();
  renderEstudiantes();
  renderAsistencias();

  document.getElementById("btnIniciarQR").addEventListener("click", iniciarLectorQR);
  document.getElementById("btnDetenerQR").addEventListener("click", detenerLectorQR);
  document.getElementById("btnExportar").addEventListener("click", exportarCSV);
  document.getElementById("btnCancelarEdicion").addEventListener("click", limpiarFormulario);

  document.getElementById("formEstudiante").addEventListener("submit", (e) => {
    e.preventDefault();
    const idx = document.getElementById("idxEdicion").value;
    const nombre = document.getElementById("nombre").value.trim();
    const grado = parseInt(document.getElementById("grado").value, 10);
    const idEst = document.getElementById("idEst").value.trim();
    const codigo = document.getElementById("codigo").value.trim();

   Perfecto, Eliecer. Aquí tienes **los tres archivos listos para descargar**, cada uno en su propio bloque para que puedas copiarlos sin errores.  
Puedes crear una carpeta llamada **asistenciaQR**, guardar estos archivos dentro y abrir **index.html** en tu navegador.

---

# 📄 **1. index.html**

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Asistencia con QR</title>
  <link rel="stylesheet" href="styles.css">
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
</head>
<body>
  <header>
    <h1>Asistencia estudiantes con QR</h1>
  </header>

  <main>
    <section class="card">
      <h2>Lector de código QR</h2>
      <button id="btnIniciarQR">Iniciar lector QR</button>
      <button id="btnDetenerQR" disabled>Detener lector</button>
      <div id="qr-reader" style="width: 100%; max-width: 400px; margin-top: 10px;"></div>
      <p id="qr-status"></p>
    </section>

    <section class="card">
      <h2>Registro de asistencias</h2>
      <button id="btnExportar">Exportar asistencias (CSV)</button>
      <table>
        <thead>
          <tr>
            <th>Fecha</th>
            <th>Hora</th>
            <th>Grado</th>
            <th>Código</th>
            <th>ID</th>
            <th>Nombre</th>
            <th>Estado</th>
          </tr>
        </thead>
        <tbody id="tablaAsistencias"></tbody>
      </table>
    </section>

    <section class="card">
      <h2>Administrar estudiantes</h2>

      <form id="formEstudiante">
        <input type="hidden" id="idxEdicion">
        <div class="fila">
          <label>Nombre:</label>
          <input type="text" id="nombre" required>
        </div>
        <div class="fila">
          <label>Grado:</label>
          <input type="number" id="grado" required>
        </div>
        <div class="fila">
          <label>ID:</label>
          <input type="text" id="idEst" required>
        </div>
        <div class="fila">
          <label>Código:</label>
          <input type="text" id="codigo" required>
        </div>
        <div class="fila botones-form">
          <button type="submit" id="btnGuardar">Guardar</button>
          <button type="button" id="btnCancelarEdicion">Cancelar</button>
        </div>
      </form>

      <h3>Lista de estudiantes</h3>
      <table>
        <thead>
          <tr>
            <th>Nombre</th>
            <th>Grado</th>
            <th>ID</th>
            <th>Código</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody id="tablaEstudiantes"></tbody>
      </table>
    </section>
  </main>

  <footer>
    <small>App de asistencia con QR</small>
  </footer>

  <script src="app.js"></script>
</body>
</html>
