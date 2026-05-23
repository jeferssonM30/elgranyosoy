<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inversiones Recicla Todo C.A. - Sistema Integral</title>
    <style>
        :root {
            --primary: #2563eb;
            --success: #16a34a;
            --danger: #dc2626;
            --dark: #1e293b;
            --light: #f8fafc;
        }
        body {
            font-family: 'Segoe UI', system-ui, sans-serif;
            background-color: #f1f5f9;
            margin: 0;
            padding: 20px;
            color: var(--dark);
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        .app-header {
            margin-bottom: 15px;
        }
        .app-header h1 {
            margin: 0;
            font-size: 24px;
            color: var(--dark);
        }
        .tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            background: #fff;
            padding: 10px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
        .tab-btn {
            padding: 10px 20px;
            border: none;
            background: none;
            cursor: pointer;
            font-weight: 600;
            color: #64748b;
            border-radius: 6px;
            transition: 0.3s;
        }
        .tab-btn.active {
            background: var(--primary);
            color: white;
        }
        .panel {
            display: none;
            background: white;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }
        .panel.active {
            display: block;
        }
        h2 {
            margin-top: 0;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 10px;
        }
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }
        input, select, button {
            width: 100%;
            padding: 10px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            box-sizing: border-box;
            font-size: 14px;
        }
        button {
            background: var(--primary);
            color: white;
            border: none;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }
        button:hover {
            opacity: 0.9;
        }
        .btn-danger { background: var(--danger); }
        .btn-success { background: var(--success); }
        
        .material-row {
            display: grid;
            grid-template-columns: 2fr 1fr 1.5fr auto;
            gap: 10px;
            margin-bottom: 10px;
            align-items: center;
        }
        .ticket {
            background: #fef08a;
            padding: 20px;
            border-left: 5px solid #eab308;
            border-radius: 4px;
            font-family: monospace;
            white-space: pre-wrap;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }
        th, td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #e2e8f0;
        }
        th { background: #f8fafc; }
        
        .login-overlay {
            position: fixed;
            top:0; left:0; width:100%; height:100%;
            background: rgba(15, 23, 42, 0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }
        .login-box {
            background: white;
            padding: 30px;
            border-radius: 8px;
            width: 300px;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }
        .hidden { display: none !important; }
        .btn-small {
            padding: 5px 10px;
            font-size: 12px;
            width: auto;
        }
        .btn-remove-row {
            background: var(--danger);
            color: white;
            padding: 10px;
            width: 38px;
            height: 38px;
            border-radius: 6px;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .tasa-banner {
            background: #eff6ff;
            border: 1px solid #bfdbfe;
            padding: 12px 15px;
            border-radius: 6px;
            margin-bottom: 20px;
            font-weight: bold;
            color: #1e40af;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .btn-edit-tasa {
            background: #2563eb;
            color: white;
            width: auto;
            padding: 4px 10px;
            font-size: 12px;
            border-radius: 4px;
        }
        .admin-badge {
            background: #e2e8f0;
            color: #475569;
            padding: 4px 10px;
            font-size: 12px;
            border-radius: 4px;
            cursor: pointer;
        }
        .admin-badge.logged-in {
            background: #dcfce7;
            color: #166534;
        }
    </style>
</head>
<body>

<div id="loginSection" class="login-overlay hidden">
    <div class="login-box">
        <h3>🔑 Acceso de Administrador</h3>
        <div class="form-group">
            <label>Usuario (ID)</label>
            <input type="text" id="loginUser" value="admin">
        </div>
        <div class="form-group">
            <label>Contraseña</label>
            <input type="password" id="loginPass" placeholder="Introducir clave">
        </div>
        <button style="margin-bottom: 10px;" onclick="verificarLogin()">Confirmar Entrada</button>
        <button class="btn-danger" onclick="cerrarLoginModal()">Cancelar</button>
    </div>
</div>

<div class="container" id="mainContent">
    <div class="app-header">
        <h1>♻️ Inversiones Recicla Todo C.A.</h1>
    </div>

    <div class="tasa-banner">
        <span id="tasaText">Portal Operativo | Tasa del día: 1 $ = 0.00 Bs.</span>
        <div>
            <button class="btn-edit-tasa" style="margin-right: 10px;" onclick="modificarTasaDirecta()">✏️ Cambiar Tasa</button>
            <span id="adminStatus" class="admin-badge" onclick="abrirLoginModal()">👤 Modo: Empleado</span>
        </div>
    </div>

    <div class="tabs">
        <button id="tab-compra" class="tab-btn active" onclick="switchTab('compra')">🛒 Compra (Abierto)</button>
        <button id="tab-materiales" class="tab-btn" onclick="switchTab('materiales')">🔒 Materiales Trimoto (Admin)</button>
        <button id="tab-nomina" class="tab-btn" onclick="switchTab('nomina')">🔒 Nómina (Admin)</button>
        <button id="tab-control" class="tab-btn" onclick="switchTab('control')">🔒 Panel de Control (Admin)</button>
    </div>

    <!-- PESTAÑA 1: COMPRA -->
    <div id="compra" class="panel active">
        <h2>Módulo de Compras</h2>
        <div class="grid-2">
            <div>
                <div class="form-group">
                    <label>Comprador (Trabajador de turno)</label>
                    <select id="compraComprador"></select>
                </div>
                <div class="form-group">
                    <label>Vendedor</label>
                    <input type="text" id="compraVendedor" placeholder="Nombre del vendedor / proveedor">
                </div>
                
                <div id="materialesContainer">
                    <label>Materiales a comprar</label>
                    <div class="material-row">
                        <select class="compra-mat-select" onchange="actualizarPrecioFila(this)"></select>
                        <input type="number" class="compra-mat-cant" placeholder="Cant" min="1" value="1">
                        <input type="text" class="compra-mat-precio" placeholder="Precio Un." readonly>
                        <button type="button" class="btn-remove-row" onclick="quitarFilaMaterial(this)">✕</button>
                    </div>
                </div>
                <button type="button" style="margin-bottom:15px;" onclick="agregarFilaMaterial()">+ Añadir Material</button>
                <button class="btn-success" onclick="procesarCompra()">Generar Ticket y Procesar</button>
            </div>
            <div>
                <h3>Último Ticket Realizado</h3>
                <div id="ticketOutput" class="ticket">No se han realizado compras en esta sesión.</div>
            </div>
        </div>
    </div>

    <!-- PESTAÑA 2: MATERIALES TRIMOTO -->
    <div id="materiales" class="panel">
        <h2>Registro de Materiales - Trimoto (Área Protegida)</h2>
        <div class="grid-2" style="grid-template-columns: 1fr 2fr;">
            <div>
                <h3>Registrar Entrada</h3>
                <div class="form-group">
                    <label>Trabajador</label>
                    <select id="trimotoTrabajador"></select>
                </div>
                <div class="form-group">
                    <label>Material</label>
                    <select id="trimotoMaterial"></select>
                </div>
                <div class="form-group">
                    <label>Cantidad</label>
                    <input type="number" id="trimotoCantidad" min="1" value="1">
                </div>
                <button onclick="registrarTrimoto()">Guardar Registro</button>
                <button class="btn-danger" style="margin-top:10px;" onclick="resetearTrimoto()">Resetear Filtros/Datos</button>
            </div>
            <div>
                <h3>Buscar Historial</h3>
                <div class="form-group">
                    <input type="text" id="searchTrabajador" placeholder="Buscar por nombre de trabajador..." oninput="filtrarTrimoto()">
                </div>
                <table>
                    <thead>
                        <tr>
                            <th>Trabajador</th>
                            <th>Material</th>
                            <th>Cantidad Total</th>
                            <th>Última Fecha/Hora</th>
                        </tr>
                    </thead>
                    <tbody id="tablaTrimoto"></tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- PESTAÑA 3: NOMINA -->
    <div id="nomina" class="panel">
        <h2>Gestión de Nómina y Rendimiento (Área Protegida)</h2>
        <table>
            <thead>
                <tr>
                    <th>Nombre</th>
                    <th>Cargo</th>
                    <th>Sueldo Base ($)</th>
                    <th>Sueldo Base (Bs.)</th>
                    <th>Rendimiento</th>
                    <th>Acción</th>
                </tr>
            </thead>
            <tbody id="tablaNomina"></tbody>
        </table>
    </div>

    <!-- PESTAÑA 4: PANEL DE CONTROL -->
    <div id="control" class="panel">
        <h2>Panel de Configuración General (Área Protegida)</h2>
        <div class="grid-2">
            <div>
                <h3>⚙️ Ajuste de Tasa de Cambio</h3>
                <div class="form-group">
                    <label>Tasa del día (Bs por cada 1$)</label>
                    <input type="number" id="tasaCambioInput" step="0.01" oninput="actualizarTasaSistema(this.value)">
                </div>

                <h3 style="margin-top: 25px;">Agregar / Modificar Material</h3>
                <div class="form-group">
                    <label>Nombre del Material</label>
                    <input type="text" id="newMatName" placeholder="Ej: Cobre">
                </div>
                <div class="form-group">
                    <label>Precio de Compra sugerido en Dólares ($)</label>
                    <input type="number" id="newMatPrice" step="0.01" placeholder="Ej: 5.50">
                </div>
                <button onclick="agregarMaterialSistema()">Guardar Material</button>
                
                <h3 style="margin-top: 25px;">Agregar Trabajador</h3>
                <div class="form-group">
                    <label>Nombre completo</label>
                    <input type="text" id="newEmpName">
                </div>
                <div class="form-group">
                    <label>Cargo</label>
                    <select id="newEmpCargo">
                        <option value="chófer trabajando">Chófer trabajando</option>
                        <option value="supervisor">Supervisor</option>
                        <option value="cosinera">Cosinera</option>
                        <option value="reciclador">Reciclador</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Sueldo Base en Dólares ($)</label>
                    <input type="number" id="newEmpSalary">
                </div>
                <button onclick="agregarTrabajadorSistema()">Dar de Alta</button>
            </div>
            
            <div>
                <h3>📊 Inventario Inteligente Automatizado</h3>
                <table>
                    <thead>
                        <tr>
                            <th>Material</th>
                            <th>Existencia</th>
                            <th>Precio ($)</th>
                            <th>Precio (Bs.)</th>
                            <th>Acción</th>
                        </tr>
                    </thead>
                    <tbody id="tablaInventario"></tbody>
                </table>
                <button class="btn-danger" style="margin-top: 25px;" onclick="resetearTodoElSistema()">⚠️ RESETEAR TODO EL SISTEMA</button>
            </div>
        </div>
    </div>
</div>

<script>
    // BASE DE DATOS INICIAL
    const datosIniciales = {
        credenciales: { id: "admin", clave: "1234" },
        tasaCambio: 45.50,
        materiales: [
            { nombre: "Hierro", precio: 2.50, stock: 100 },
            { nombre: "Aluminio", precio: 4.00, stock: 50 },
            { nombre: "Cobre", precio: 8.00, stock: 20 }
        ],
        trabajadores: [
            { nombre: "Carlos Pérez", cargo: "chófer trabajando", sueldo: 350, rendimiento: 5 },
            { nombre: "María Lugo", cargo: "cosinera", sueldo: 250, rendimiento: 0 },
            { nombre: "Juan Reyes", cargo: "supervisor", sueldo: 500, rendimiento: 2 },
            { nombre: "Luis Mendoza", cargo: "reciclador", sueldo: 300, rendimiento: 12 }
        ],
        registroTrimoto: []
    };

    if (!localStorage.getItem('sistema_db')) {
        localStorage.setItem('sistema_db', JSON.stringify(datosIniciales));
    }
    let db = JSON.parse(localStorage.getItem('sistema_db'));
    
    let isAdminLogueado = false;
    let intentoTabDestino = ''; 

    function guardarDB() {
        localStorage.setItem('sistema_db', JSON.stringify(db));
        renderizarTodo();
    }

    function abrirLoginModal(tabId = '') {
        intentoTabDestino = tabId;
        document.getElementById('loginPass').value = '';
        document.getElementById('loginSection').classList.remove('hidden');
    }

    function cerrarLoginModal() {
        document.getElementById('loginSection').classList.add('hidden');
        intentoTabDestino = '';
    }

    function verificarLogin() {
        const u = document.getElementById('loginUser').value;
        const p = document.getElementById('loginPass').value;
        if(u === db.credenciales.id && p === db.credenciales.clave) {
            isAdminLogueado = true;
            document.getElementById('adminStatus').innerText = "👤 Modo: Administrador";
            document.getElementById('adminStatus').classList.add('logged-in');
            
            document.getElementById('tab-materiales').innerText = "🛺 Materiales Trimoto (Abierto)";
            document.getElementById('tab-nomina').innerText = "📋 Nómina (Abierto)";
            document.getElementById('tab-control').innerText = "⚙️ Panel de Control (Abierto)";
            
            cerrarLoginModal();
            
            if(intentoTabDestino) {
                ejecutarCambioTab(intentoTabDestino);
            }
            renderizarTodo();
        } else {
            alert("Contraseña de administrador incorrecta.");
        }
    }

    function actualizarTasaSistema(valor) {
        const nuevaTasa = parseFloat(valor);
        if(!isNaN(nuevaTasa) && nuevaTasa > 0) {
            db.tasaCambio = nuevaTasa;
            localStorage.setItem('sistema_db', JSON.stringify(db));
            document.getElementById('tasaText').innerText = `Portal Operativo | Tasa del día: 1 $ = ${db.tasaCambio.toFixed(2)} Bs.`;
            document.getElementById('tasaCambioInput').value = db.tasaCambio;
            renderInventario();
            renderNomina();
        }
    }

    function modificarTasaDirecta() {
        if (!isAdminLogueado) {
            alert("Acceso administrativo requerido para cambiar la tasa oficial del sistema.");
            abrirLoginModal();
            return;
        }
        const nuevaTasaPrompt = prompt("Ingrese la nueva tasa de cambio (Bs. por cada 1$):", db.tasaCambio);
        if (nuevaTasaPrompt !== null) {
            actualizarTasaSistema(nuevaTasaPrompt);
        }
    }

    function switchTab(tabId) {
        if((tabId === 'materiales' || tabId === 'nomina' || tabId === 'control') && !isAdminLogueado) {
            abrirLoginModal(tabId);
            return;
        }
        ejecutarCambioTab(tabId);
    }

    function ejecutarCambioTab(tabId) {
        document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        
        document.getElementById(tabId).classList.add('active');
        
        if(tabId === 'compra') document.getElementById('tab-compra').classList.add('active');
        if(tabId === 'materiales') document.getElementById('tab-materiales').classList.add('active');
        if(tabId === 'nomina') document.getElementById('tab-nomina').classList.add('active');
        if(tabId === 'control') document.getElementById('tab-control').classList.add('active');
    }

    function renderizarTodo() {
        document.getElementById('tasaText').innerText = `Portal Operativo | Tasa del día: 1 $ = ${db.tasaCambio.toFixed(2)} Bs.`;
        document.getElementById('tasaCambioInput').value = db.tasaCambio;
        renderListasDesplegables();
        renderInventario();
        renderNomina();
        filtrarTrimoto();
    }

    function renderListasDesplegables() {
        const selectsMat = document.querySelectorAll('.compra-mat-select, #trimotoMaterial');
        selectsMat.forEach(select => {
            const valPrevio = select.value;
            select.innerHTML = '<option value="">--Seleccionar--</option>';
            db.materiales.forEach(m => {
                select.innerHTML += `<option value="${m.nombre}">${m.nombre}</option>`;
            });
            if(valPrevio) select.value = valPrevio;
        });

        const selectsEmp = document.getElementById('compraComprador');
        const selectTrimotoEmp = document.getElementById('trimotoTrabajador');
        
        selectsEmp.innerHTML = '';
        selectTrimotoEmp.innerHTML = '';
        db.trabajadores.forEach(t => {
            selectsEmp.innerHTML += `<option value="${t.nombre}">${t.nombre} (${t.cargo})</option>`;
            selectTrimotoEmp.innerHTML += `<option value="${t.nombre}">${t.nombre}</option>`;
        });
    }

    // GESTIÓN DINÁMICA DE FILAS EN COMPRAS
    function agregarFilaMaterial() {
        const container = document.getElementById('materialesContainer');
        const nuevaFila = document.createElement('div');
        nuevaFila.className = 'material-row';
        nuevaFila.innerHTML = `
            <select class="compra-mat-select" onchange="actualizarPrecioFila(this)"></select>
            <input type="number" class="compra-mat-cant" placeholder="Cant" min="1" value="1">
            <input type="text" class="compra-mat-precio" placeholder="Precio Un." readonly>
            <button type="button" class="btn-remove-row" onclick="quitarFilaMaterial(this)">✕</button>
        `;
        container.appendChild(nuevaFila);
        renderListasDesplegables();
    }

    function quitarFilaMaterial(boton) {
        const filas = document.querySelectorAll('.material-row');
        // Evita borrar si es la única fila disponible
        if (filas.length > 1) {
            boton.parentElement.remove();
        } else {
            alert("Debe haber al menos un espacio para colocar materiales.");
        }
    }

    function actualizarPrecioFila(selectElem) {
        const matNombre = selectElem.value;
        const matObj = db.materiales.find(m => m.nombre === matNombre);
        const fila = selectElem.parentElement;
        if(matObj) {
            const precioBs = matObj.precio * db.tasaCambio;
            fila.querySelector('.compra-mat-precio').value = `$${matObj.precio.toFixed(2)} / ${precioBs.toFixed(2)} Bs.`;
            fila.querySelector('.compra-mat-precio').dataset.precioUsd = matObj.precio;
        } else {
            fila.querySelector('.compra-mat-precio').value = '';
            fila.querySelector('.compra-mat-precio').dataset.precioUsd = 0;
        }
    }

    function procesarCompra() {
        const comprador = document.getElementById('compraComprador').value;
        const vendedor = document.getElementById('compraVendedor').value;
        
        if (!vendedor) return alert("Por favor ingresa el nombre del vendedor");

        const filas = document.querySelectorAll('.material-row');
        let totalUsd = 0;
        let lineasTicket = '';
        let materialesAgregados = 0;

        filas.forEach(fila => {
            const mat = fila.querySelector('.compra-mat-select').value;
            const cant = parseInt(fila.querySelector('.compra-mat-cant').value);
            const precioUsd = parseFloat(fila.querySelector('.compra-mat-precio').dataset.precioUsd || 0);

            if(mat && cant > 0) {
                materialesAgregados++;
                let subtotalUsd = cant * precioUsd;
                let subtotalBs = subtotalUsd * db.tasaCambio;
                totalUsd += subtotalUsd;
                lineasTicket += `${mat} x${cant}\n  Subtotal: $${subtotalUsd.toFixed(2)} / ${subtotalBs.toFixed(2)} Bs.\n`;
                
                let itemInv = db.materiales.find(m => m.nombre === mat);
                if (itemInv) itemInv.stock += cant;
            }
        });

        if (materialesAgregados === 0) return alert("Seleccione al menos un material con cantidad válida.");

        let totalBs = totalUsd * db.tasaCambio;

        let trabajador = db.trabajadores.find(t => t.nombre === comprador);
        if(trabajador) trabajador.rendimiento += 1;

        const fechaActual = new Date().toLocaleString();
        const ticketHTML = `=== TICKET DE COMPRA ===
Fecha: ${fechaActual}
Comprador: ${comprador}
Vendedor: ${vendedor}
------------------------
${lineasTicket}------------------------
TOTAL EN DÓLARES: $${totalUsd.toFixed(2)}
TOTAL EN BOLÍVARES: ${totalBs.toFixed(2)} Bs.
(Tasa de ref: ${db.tasaCambio.toFixed(2)} Bs./$)
========================`;
        
        document.getElementById('ticketOutput').innerText = ticketHTML;
        
        document.getElementById('compraVendedor').value = '';
        document.getElementById('materialesContainer').innerHTML = `
            <div class="material-row">
                <select class="compra-mat-select" onchange="actualizarPrecioFila(this)"></select>
                <input type="number" class="compra-mat-cant" placeholder="Cant" min="1" value="1">
                <input type="text" class="compra-mat-precio" placeholder="Precio Un." readonly>
                <button type="button" class="btn-remove-row" onclick="quitarFilaMaterial(this)">✕</button>
            </div>
        `;
        
        guardarDB();
    }

    function registrarTrimoto() {
        const trabajador = document.getElementById('trimotoTrabajador').value;
        const material = document.getElementById('trimotoMaterial').value;
        const cantidad = parseInt(document.getElementById('trimotoCantidad').value);
        const ahora = new Date().toLocaleString();

        if(!material || cantidad <= 0) return alert("Rellene los campos de material y cantidad");

        db.registroTrimoto.push({ trabajador, material, cantidad, fecha: ahora });
        
        let tObj = db.trabajadores.find(t => t.nombre === trabajador);
        if(tObj) tObj.rendimiento += 1;

        guardarDB();
    }

    function filtrarTrimoto() {
        const buscador = document.getElementById('searchTrabajador').value.toLowerCase();
        const tbody = document.getElementById('tablaTrimoto');
        tbody.innerHTML = '';

        let agrupados = {};

        db.registroTrimoto.forEach(reg => {
            if(buscador === "" || reg.trabajador.toLowerCase().includes(buscador)) {
                let clave = `${reg.trabajador}-${reg.material}`;
                if(!agrupados[clave]) {
                    agrupados[clave] = { ...reg };
                } else {
                    agrupados[clave].cantidad += reg.cantidad;
                    agrupados[clave].fecha = reg.fecha;
                }
            }
        });

        Object.values(agrupados).forEach(r => {
            tbody.innerHTML += `
                <tr>
                    <td>${r.trabajador}</td>
                    <td>${r.material}</td>
                    <td><strong>${r.cantidad}</strong></td>
                    <td>${r.fecha}</td>
                </tr>
            `;
        });
    }

    function resetearTrimoto() {
        db.registroTrimoto = [];
        document.getElementById('searchTrabajador').value = '';
        guardarDB();
    }

    function renderNomina() {
        const tbody = document.getElementById('tablaNomina');
        tbody.innerHTML = '';
        db.trabajadores.forEach((t, index) => {
            let nivel = "Bajo 📉";
            if(t.rendimiento > 4) nivel = "Regular 😐";
            if(t.rendimiento > 9) nivel = "Excelente Alta Eficiencia 🚀";

            let sueldoBs = t.sueldo * db.tasaCambio;

            tbody.innerHTML += `
                <tr>
                    <td>${t.nombre}</td>
                    <td><strong>${t.cargo}</strong></td>
                    <td>$${t.sueldo.toFixed(2)}</td>
                    <td>${sueldoBs.toFixed(2)} Bs.</td>
                    <td>${t.rendimiento} acciones (${nivel})</td>
                    <td><button class="btn-danger btn-small" onclick="eliminarTrabajador(${index})">Eliminar</button></td>
                </tr>
            `;
        });
    }

    function eliminarTrabajador(index) {
        if(confirm("¿Seguro que deseas despedir/eliminar a este trabajador?")) {
            db.trabajadores.splice(index, 1);
            guardarDB();
        }
    }

    function renderInventario() {
        const tbody = document.getElementById('tablaInventario');
        tbody.innerHTML = '';
        db.materiales.forEach((m, index) => {
            let precioBs = m.precio * db.tasaCambio;
            tbody.innerHTML += `
                <tr>
                    <td>${m.nombre}</td>
                    <td><strong>${m.stock} uds</strong></td>
                    <td>$${m.precio.toFixed(2)}</td>
                    <td>${precioBs.toFixed(2)} Bs.</td>
                    <td><button class="btn-danger btn-small" onclick="eliminarMaterialSistema(${index})">Eliminar</button></td>
                </tr>
            `;
        });
    }

    function eliminarMaterialSistema(index) {
        const matNombre = db.materiales[index].nombre;
        if(confirm(`¿Seguro que deseas eliminar el material "${matNombre}" por completo del sistema?`)) {
            db.materiales.splice(index, 1);
            guardarDB();
        }
    }

    function agregarMaterialSistema() {
        const nombre = document.getElementById('newMatName').value.trim();
        const precio = parseFloat(document.getElementById('newMatPrice').value);

        if(!nombre || isNaN(precio)) return alert("Datos de material inválidos");

        let existente = db.materiales.find(m => m.nombre.toLowerCase() === nombre.toLowerCase());
        if(existing) {
            existente.precio = precio;
        } else {
            db.materiales.push({ nombre, precio, stock: 0 });
        }

        document.getElementById('newMatName').value = '';
        document.getElementById('newMatPrice').value = '';
        guardarDB();
    }

    function agregarTrabajadorSistema() {
        const nombre = document.getElementById('newEmpName').value.trim();
        const cargo = document.getElementById('newEmpCargo').value;
        const sueldo = parseFloat(document.getElementById('newEmpSalary').value);

        if(!nombre || isNaN(sueldo)) return alert("Datos de empleado inválidos");

        db.trabajadores.push({ nombre, cargo, sueldo, rendimiento: 0 });
        
        document.getElementById('newEmpName').value = '';
        document.getElementById('newEmpSalary').value = '';
        guardarDB();
    }

    function resetearTodoElSistema() {
        if(confirm("🚨 ¿ATENCIÓN! Estás a punto de borrar todos los datos del inventario, nóminas y registros. ¿Deseas continuar?")) {
            localStorage.removeItem('sistema_db');
            db = JSON.parse(JSON.stringify(datosIniciales));
            localStorage.setItem('sistema_db', JSON.stringify(db));
            isAdminLogueado = false;
            document.getElementById('adminStatus').innerText = "👤 Modo: Empleado";
            document.getElementById('adminStatus').classList.remove('logged-in');
            document.getElementById('tab-materiales').innerText = "🔒 Materiales Trimoto (Admin)";
            document.getElementById('tab-nomina').innerText = "🔒 Nómina (Admin)";
            document.getElementById('tab-control').innerText = "🔒 Panel de Control (Admin)";
            switchTab('compra');
            renderTodo();
            alert("Sistema restablecido a valores de fábrica.");
        }
    }

    renderTodo();
</script>
</body>
</html>
