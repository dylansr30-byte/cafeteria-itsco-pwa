<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cafetería ITSCO</title>
<meta name="application-name" content="Cafetería ITSCO">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Cafetería">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#ff6b35">
<meta name="msapplication-TileColor" content="#ff6b35">
<link rel="manifest" href="manifest.json">
<link rel="apple-touch-icon" href="icon-192.png">
<link rel="icon" type="image/png" sizes="192x192" href="icon-192.png">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<link rel="stylesheet" href="styles.css">
</head>
<body>
<!-- PWA SPLASH SCREEN -->
<div id="pwa-splash"><img src="icon-192.png" alt="ITSCO"><h2>Cafetería ITSCO</h2><p>Instituto Tecnológico Superior de Cosamaloapan</p></div>
<script>window.addEventListener("load",()=>{setTimeout(()=>{const s=document.getElementById("pwa-splash");if(s){s.style.opacity="0";setTimeout(()=>s.remove(),400);}},1200);});</script>

<!-- LOGIN SCREEN -->
<div id="loginScreen" class="screen active">
  <div class="login-bg">
    <div class="login-shapes">
      <div class="shape shape-1"></div>
      <div class="shape shape-2"></div>
      <div class="shape shape-3"></div>
    </div>
  </div>
  <div class="login-container">
    <div class="login-brand">
      <div class="brand-icon"><i class="fas fa-mug-hot"></i></div>
      <h1>Cafetería <span>ITSCO</span></h1>
      <p>Instituto Tecnológico Superior de Cosamaloapan</p>
    </div>

    <!-- PORTALES -->
    <div id="loginPortals" class="login-portals">
      <p class="portals-label">¿Cómo deseas ingresar?</p>
      <div class="portals-grid">
        <button class="portal-btn" onclick="showLoginForm('alumno')">
          <div class="portal-icon alumno-icon"><i class="fas fa-user-graduate"></i></div>
          <span class="portal-name">Alumno</span>
          <span class="portal-sub">Accede con tu número de control</span>
          <i class="fas fa-arrow-right portal-arrow"></i>
        </button>
        <button class="portal-btn" onclick="showLoginForm('maestro')">
          <div class="portal-icon maestro-icon"><i class="fas fa-chalkboard-teacher"></i></div>
          <span class="portal-name">Maestro</span>
          <span class="portal-sub">Accede con tu clave docente</span>
          <i class="fas fa-arrow-right portal-arrow"></i>
        </button>
        <button class="portal-btn admin-portal" onclick="showLoginForm('admin')">
          <div class="portal-icon admin-icon"><i class="fas fa-user-shield"></i></div>
          <span class="portal-name">Administrador</span>
          <span class="portal-sub">Panel de gestión y control</span>
          <i class="fas fa-arrow-right portal-arrow"></i>
        </button>
      </div>
    </div>

    <!-- FORMULARIO POR ROL -->
    <div id="loginForm" class="login-card" style="display:none;">
      <button class="btn-back" onclick="showPortals()"><i class="fas fa-arrow-left"></i> Volver</button>
      <div class="login-form-role-badge" id="loginRoleBadge"></div>
      <h2 id="loginFormTitle">Iniciar Sesión</h2>
      <div class="form-group">
        <label id="loginUserLabel">Número de Control</label>
        <input type="text" id="loginUser" placeholder="Ej. 21SC1234" class="input-field" onkeydown="if(event.key==='Enter') doLogin()">
      </div>
      <div class="form-group">
        <label>Contraseña</label>
        <input type="password" id="loginPass" placeholder="••••••••" class="input-field" onkeydown="if(event.key==='Enter') doLogin()">
      </div>
      <div class="demo-hint">
        <i class="fas fa-info-circle"></i>
        <span id="demoHint">Alumno: <b>alumno / 1234</b></span>
      </div>
      <button class="btn-login" onclick="doLogin()">
        <span>Entrar</span> <i class="fas fa-arrow-right"></i>
      </button>
    </div>
  </div>
</div>

<!-- MAIN APP -->
<div id="appScreen" class="screen">

  <!-- TOPBAR -->
  <header class="topbar">
    <div class="topbar-left">
      <button class="menu-toggle" onclick="toggleSidebar()"><i class="fas fa-bars"></i></button>
      <div class="app-brand"><i class="fas fa-mug-hot"></i> Cafetería <span>ITSCO</span></div>
    </div>
    <div class="topbar-right">
      <div class="time-display" id="timeDisplay"></div>
      <button class="cart-btn" onclick="showSection('carrito')" id="cartBtn">
        <i class="fas fa-shopping-basket"></i>
        <span class="cart-badge" id="cartBadge">0</span>
      </button>
      <div class="user-avatar" id="userAvatar">
        <i class="fas fa-user"></i>
      </div>
      <button class="logout-btn" onclick="doLogout()"><i class="fas fa-sign-out-alt"></i></button>
    </div>
  </header>

  <!-- SIDEBAR -->
  <aside id="sidebar" class="sidebar">
    <div class="sidebar-user">
      <div class="su-avatar"><i class="fas fa-user" id="sidebarIcon"></i></div>
      <div class="su-info">
        <div class="su-name" id="sidebarName">Usuario</div>
        <div class="su-role" id="sidebarRole">Rol</div>
      </div>
    </div>
    <nav class="sidebar-nav" id="sidebarNav">
      <!-- dynamic -->
    </nav>
    <div class="sidebar-footer">
      <button onclick="doLogout()" class="sf-logout"><i class="fas fa-sign-out-alt"></i> Cerrar sesión</button>
    </div>
  </aside>
  <div class="overlay" id="overlay" onclick="closeSidebar()"></div>

  <!-- CONTENT -->
  <main class="main-content" id="mainContent">

    <!-- ===== INICIO ===== -->
    <section id="sec-inicio" class="content-section active">
      <div class="hero-banner">
        <div class="hero-text">
          <div class="hero-greeting" id="heroGreeting">¡Buenos días!</div>
          <h2 id="heroName">Bienvenido</h2>
          <p>Descubre nuestro menú del día y haz tu pedido fácilmente</p>
          <button class="btn-primary" onclick="showSection('menu')"><i class="fas fa-utensils"></i> Ver Menú</button>
        </div>
        <div class="hero-img"><i class="fas fa-mug-hot"></i></div>
      </div>
      <!-- Quick Stats -->
      <div class="stats-row" id="statsRow">
        <div class="stat-card">
          <i class="fas fa-clock"></i>
          <div><span class="stat-val">7am–5pm</span><span class="stat-lbl">Horario</span></div>
        </div>
        <div class="stat-card">
          <i class="fas fa-utensils"></i>
          <div><span class="stat-val">35+</span><span class="stat-lbl">Platillos</span></div>
        </div>
        <div class="stat-card">
          <i class="fas fa-star"></i>
          <div><span class="stat-val">4.8</span><span class="stat-lbl">Calificación</span></div>
        </div>
        <div class="stat-card">
          <i class="fas fa-truck"></i>
          <div><span class="stat-val">15min</span><span class="stat-lbl">Espera prom.</span></div>
        </div>
      </div>
      <!-- Especiales del día -->
      <div class="section-title"><h3>Especiales del Día</h3></div>
      <div class="specials-grid" id="specialsGrid"></div>
    </section>

    <!-- ===== MENÚ ===== -->
    <section id="sec-menu" class="content-section">
      <div class="page-header">
        <h2><i class="fas fa-utensils"></i> Menú</h2>
        <div class="search-bar">
          <i class="fas fa-search"></i>
          <input type="text" id="menuSearch" placeholder="Buscar platillo..." oninput="filterMenu()">
        </div>
      </div>
      <div class="category-tabs" id="categoryTabs"></div>
      <div class="menu-grid" id="menuGrid"></div>
    </section>

    <!-- ===== CARRITO ===== -->
    <section id="sec-carrito" class="content-section">
      <div class="page-header"><h2><i class="fas fa-shopping-basket"></i> Mi Carrito</h2></div>
      <div class="cart-layout">
        <div class="cart-items" id="cartItems">
          <div class="empty-state"><i class="fas fa-basket-shopping"></i><p>Tu carrito está vacío</p></div>
        </div>
        <div class="cart-summary">
          <h3>Resumen del Pedido</h3>
          <div class="summary-row"><span>Subtotal</span><span id="summSubtotal">$0.00</span></div>
          <div class="summary-row"><span>Descuento</span><span id="summDesc" class="green">-$0.00</span></div>
          <div class="summary-row total"><span>Total</span><span id="summTotal">$0.00</span></div>
          <div class="payment-title">Forma de Pago</div>
          <div class="payment-methods">
            <label class="pay-opt">
              <input type="radio" name="payment" value="efectivo" checked>
              <div class="pay-card"><i class="fas fa-money-bill-wave"></i><span>Efectivo</span></div>
            </label>
            <label class="pay-opt">
              <input type="radio" name="payment" value="tarjeta">
              <div class="pay-card"><i class="fas fa-credit-card"></i><span>Tarjeta</span></div>
            </label>
            <label class="pay-opt">
              <input type="radio" name="payment" value="transferencia">
              <div class="pay-card"><i class="fas fa-mobile-alt"></i><span>Transferencia</span></div>
            </label>
            <label class="pay-opt">
              <input type="radio" name="payment" value="saldo">
              <div class="pay-card"><i class="fas fa-wallet"></i><span>Saldo ITSCO</span></div>
            </label>
          </div>
          <div class="notes-field">
            <label>Notas del pedido</label>
            <textarea id="orderNotes" placeholder="Sin cebolla, extra salsa..."></textarea>
          </div>
          <button class="btn-order" onclick="placeOrder()"><i class="fas fa-check-circle"></i> Confirmar Pedido</button>
        </div>
      </div>
    </section>

    <!-- ===== MIS PEDIDOS ===== -->
    <section id="sec-pedidos" class="content-section">
      <div class="page-header"><h2><i class="fas fa-receipt"></i> Mis Pedidos</h2></div>
      <div class="orders-list" id="ordersList">
        <div class="empty-state"><i class="fas fa-receipt"></i><p>No tienes pedidos aún</p></div>
      </div>
    </section>

    <!-- ===== GALERÍA ===== -->
    <section id="sec-galeria" class="content-section">
      <div class="page-header"><h2><i class="fas fa-images"></i> Galería</h2></div>
      <div class="gallery-grid">
        <div class="gallery-item" style="background:#f9a825"><i class="fas fa-egg"></i><span>Desayunos</span></div>
        <div class="gallery-item tall" style="background:#e53935"><i class="fas fa-drumstick-bite"></i><span>Comidas</span></div>
        <div class="gallery-item" style="background:#43a047"><i class="fas fa-salad"></i><span>Ensaladas</span></div>
        <div class="gallery-item wide" style="background:#1e88e5"><i class="fas fa-coffee"></i><span>Bebidas</span></div>
        <div class="gallery-item" style="background:#8e24aa"><i class="fas fa-ice-cream"></i><span>Postres</span></div>
        <div class="gallery-item" style="background:#fb8c00"><i class="fas fa-bread-slice"></i><span>Snacks</span></div>
      </div>
    </section>

    <!-- ===== CONTACTO ===== -->
    <section id="sec-contacto" class="content-section">
      <div class="page-header"><h2><i class="fas fa-map-marker-alt"></i> Contacto y Ubicación</h2></div>
      <div class="contact-layout">
        <div class="contact-info">
          <div class="contact-card">
            <i class="fas fa-map-marker-alt"></i>
            <div>
              <h4>Dirección</h4>
              <p>Edificio Central, ITSCO<br>Cosamaloapan, Veracruz</p>
            </div>
          </div>
          <div class="contact-card">
            <i class="fas fa-clock"></i>
            <div>
              <h4>Horario</h4>
              <p>Lunes a Viernes<br>7:00 AM — 5:00 PM</p>
            </div>
          </div>
          <div class="contact-card">
            <i class="fas fa-phone"></i>
            <div>
              <h4>Teléfono</h4>
              <p>(288) 882 5424 ext. 120</p>
            </div>
          </div>
          <div class="contact-card">
            <i class="fas fa-envelope"></i>
            <div>
              <h4>Correo</h4>
              <p><a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="fe9d9f989b8a9b8c979fbe978a8d9d91d09b9a8bd09386">[email&#160;protected]</a></p>
            </div>
          </div>
          <div class="map-placeholder">
            <iframe
              width="100%" height="250"
              style="border:0;border-radius:12px;"
              src="https://maps.google.com/maps?q=Instituto+Tecnológico+Superior+de+Cosamaloapan,+Veracruz&t=&z=14&ie=UTF8&iwloc=&output=embed"
              allowfullscreen>
            </iframe>
          </div>
        </div>
        <div class="contact-form-card">
          <h3>Envíanos un Mensaje</h3>
          <div class="form-group">
            <label>Nombre</label>
            <input type="text" class="input-field" placeholder="Tu nombre">
          </div>
          <div class="form-group">
            <label>Correo</label>
            <input type="email" class="input-field" placeholder="tu@itsco.edu.mx">
          </div>
          <div class="form-group">
            <label>Asunto</label>
            <select class="input-field">
              <option>Queja</option>
              <option>Sugerencia</option>
              <option>Consulta</option>
              <option>Otro</option>
            </select>
          </div>
          <div class="form-group">
            <label>Mensaje</label>
            <textarea class="input-field" rows="4" placeholder="Escribe tu mensaje..."></textarea>
          </div>
          <button class="btn-primary" style="width:100%"><i class="fas fa-paper-plane"></i> Enviar</button>
        </div>
      </div>
    </section>

    <!-- ===== ADMIN PANEL ===== -->
    <section id="sec-admin" class="content-section">
      <div class="page-header"><h2><i class="fas fa-chart-line"></i> Panel de Administrador</h2></div>

      <!-- STATS -->
      <div class="admin-stats">
        <div class="admin-stat-card orange"><i class="fas fa-receipt"></i><div><b id="adminOrdersToday">0</b><span>Pedidos totales</span></div></div>
        <div class="admin-stat-card green"><i class="fas fa-dollar-sign"></i><div><b id="adminRevenue">$0</b><span>Ingresos totales</span></div></div>
        <div class="admin-stat-card blue"><i class="fas fa-users"></i><div><b id="adminUsers">0</b><span>Clientes activos</span></div></div>
        <div class="admin-stat-card purple"><i class="fas fa-utensils"></i><div><b id="adminMenuCount">0</b><span>Productos en menú</span></div></div>
      </div>

      <!-- TABS NAV ADMIN -->
      <div class="admin-tabs">
        <button class="admin-tab active" onclick="switchAdminTab('pedidos-admin')"><i class="fas fa-receipt"></i> Gestión de Pedidos</button>
        <button class="admin-tab" onclick="switchAdminTab('menu-admin')"><i class="fas fa-utensils"></i> Gestión de Menú</button>
        <button class="admin-tab" onclick="switchAdminTab('pagos-admin')"><i class="fas fa-credit-card"></i> Pagos y Saldos</button>
        <button class="admin-tab" onclick="switchAdminTab('reportes-admin')"><i class="fas fa-chart-bar"></i> Reportes</button>
      </div>

      <!-- TAB: PEDIDOS -->
      <div class="admin-tab-content active" id="tab-pedidos-admin">
        <div class="admin-panel-card" style="margin-bottom:0">
          <div class="admin-orders-header">
            <h3><i class="fas fa-list-ul"></i> Todos los Pedidos</h3>
            <div class="admin-filter-row">
              <select id="filterStatus" class="input-field" style="width:auto;padding:7px 12px;font-size:0.82rem" onchange="renderAdminOrders()">
                <option value="">Todos los estados</option>
                <option value="pending">En preparación</option>
                <option value="ready">Listos</option>
                <option value="delivered">Entregados</option>
              </select>
              <select id="filterRole" class="input-field" style="width:auto;padding:7px 12px;font-size:0.82rem" onchange="renderAdminOrders()">
                <option value="">Todos los usuarios</option>
                <option value="alumno">Alumnos</option>
                <option value="maestro">Maestros</option>
              </select>
            </div>
          </div>
          <div class="admin-orders-full" id="adminOrders">
            <div class="empty-state"><i class="fas fa-receipt"></i><p>No hay pedidos aún</p></div>
          </div>
        </div>
      </div>

      <!-- TAB: MENÚ -->
      <div class="admin-tab-content" id="tab-menu-admin">
        <div class="admin-grid-2">
          <div class="admin-panel-card">
            <h3><i class="fas fa-plus-circle"></i> Agregar Producto</h3>
            <div class="form-group">
              <label>Nombre del platillo</label>
              <input type="text" class="input-field" id="newItemName" placeholder="Ej. Quesadillas">
            </div>
            <div class="form-group">
              <label>Descripción</label>
              <input type="text" class="input-field" id="newItemDesc" placeholder="Descripción corta del platillo">
            </div>
            <div class="form-group">
              <label>Precio ($)</label>
              <input type="number" class="input-field" id="newItemPrice" placeholder="35.00" step="0.5">
            </div>
            <div class="form-group">
              <label>Categoría</label>
              <select class="input-field" id="newItemCat">
                <option>Desayunos</option><option>Comidas</option><option>Bebidas</option>
                <option>Snacks</option><option>Postres</option>
              </select>
            </div>
            <div class="form-group">
              <label>Emoji / Icono</label>
              <input type="text" class="input-field" id="newItemEmoji" placeholder="🌮">
            </div>
            <div class="form-group">
              <label>Etiqueta especial (opcional)</label>
              <input type="text" class="input-field" id="newItemBadge" placeholder="Nuevo, Popular, Del día...">
            </div>
            <button class="btn-primary" onclick="addMenuItem()"><i class="fas fa-plus"></i> Agregar al Menú</button>
          </div>
          <div class="admin-panel-card">
            <h3><i class="fas fa-list-check"></i> Productos en Menú</h3>
            <div class="menu-admin-list" id="menuAdminList"></div>
          </div>
        </div>
      </div>

      <!-- TAB: PAGOS -->
      <div class="admin-tab-content" id="tab-pagos-admin">
        <div class="admin-grid-2">
          <div class="admin-panel-card">
            <h3><i class="fas fa-wallet"></i> Recargar Saldo ITSCO</h3>
            <p style="font-size:0.82rem;color:var(--muted);margin-bottom:16px">Agrega saldo a la cuenta ITSCO de un alumno o maestro.</p>
            <div class="form-group">
              <label>Número de control / Clave</label>
              <input type="text" class="input-field" id="rechargeUser" placeholder="Ej. 21SC1234 o DOC001">
            </div>
            <div class="form-group">
              <label>Monto a recargar ($)</label>
              <input type="number" class="input-field" id="rechargeAmount" placeholder="100.00" step="10">
            </div>
            <button class="btn-primary" onclick="rechargeBalance()"><i class="fas fa-plus-circle"></i> Recargar Saldo</button>
          </div>
          <div class="admin-panel-card">
            <h3><i class="fas fa-users"></i> Saldos Actuales</h3>
            <div class="balance-list" id="balanceList"></div>
          </div>
          <div class="admin-panel-card" style="grid-column:1/-1">
            <h3><i class="fas fa-history"></i> Historial de Pagos Recibidos</h3>
            <div class="payments-history" id="paymentsHistory">
              <div class="empty-state"><i class="fas fa-credit-card"></i><p>Sin pagos registrados aún</p></div>
            </div>
          </div>
        </div>
      </div>

      <!-- TAB: REPORTES -->
      <div class="admin-tab-content" id="tab-reportes-admin">
        <div class="admin-grid-2">
          <div class="admin-panel-card">
            <h3><i class="fas fa-chart-bar"></i> Ventas por Categoría</h3>
            <div class="chart-bars" id="chartBars"></div>
          </div>
          <div class="admin-panel-card">
            <h3><i class="fas fa-credit-card"></i> Métodos de Pago Usados</h3>
            <div class="chart-bars" id="chartPayments"></div>
          </div>
          <div class="admin-panel-card" style="grid-column:1/-1">
            <h3><i class="fas fa-star"></i> Platillos Más Pedidos</h3>
            <div class="top-items-list" id="topItemsList">
              <div class="empty-state"><i class="fas fa-utensils"></i><p>Haz pedidos para ver estadísticas</p></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== MI SALDO ===== -->
    <section id="sec-saldo" class="content-section">
      <div class="page-header"><h2><i class="fas fa-wallet"></i> Mi Saldo ITSCO</h2></div>
      <div class="saldo-card">
        <div class="saldo-icon"><i class="fas fa-wallet"></i></div>
        <div class="saldo-amount" id="saldoAmount">$0.00</div>
        <div class="saldo-label">Saldo disponible</div>
        <div class="saldo-user" id="saldoUser">Usuario</div>
      </div>
      <div class="saldo-history">
        <h3>Historial de Movimientos</h3>
        <div id="saldoHistory">
          <div class="empty-state"><i class="fas fa-history"></i><p>Sin movimientos aún</p></div>
        </div>
      </div>
    </section>

  </main>
</div>

<!-- EDIT ITEM MODAL -->
<div id="editItemModal" class="edit-modal">
  <h3><i class="fas fa-edit" style="color:var(--primary)"></i> Editar Producto</h3>
  <input type="hidden" id="editItemId">
  <div class="form-group">
    <label>Nombre</label>
    <input type="text" class="input-field" id="editItemName">
  </div>
  <div class="form-group">
    <label>Descripción</label>
    <input type="text" class="input-field" id="editItemDescField">
  </div>
  <div class="form-group">
    <label>Precio ($)</label>
    <input type="number" class="input-field" id="editItemPrice" step="0.5">
  </div>
  <div class="form-group">
    <label>Emoji</label>
    <input type="text" class="input-field" id="editItemEmojiField">
  </div>
  <div class="form-group">
    <label>Etiqueta (opcional)</label>
    <input type="text" class="input-field" id="editItemBadge" placeholder="Nuevo, Popular...">
  </div>
  <div style="display:flex;gap:10px;margin-top:4px">
    <button class="btn-primary" onclick="saveEditItem()" style="flex:1"><i class="fas fa-save"></i> Guardar</button>
    <button onclick="closeEditModal()" style="flex:1;padding:11px;border-radius:10px;background:var(--surface2);color:var(--muted);font-size:0.9rem;font-weight:600">Cancelar</button>
  </div>
</div>
<div id="editItemOverlay" class="modal-overlay" onclick="closeEditModal()"></div>

<!-- ORDER SUCCESS MODAL -->
<div id="successModal" class="modal">
  <div class="modal-content">
    <div class="modal-icon"><i class="fas fa-check-circle"></i></div>
    <h3>¡Pedido Confirmado!</h3>
    <p id="modalMsg">Tu pedido ha sido recibido. Tiempo estimado: <b>10-15 minutos</b>.</p>
    <div class="modal-order-num" id="modalOrderNum">#0000</div>
    <button class="btn-primary" onclick="closeModal()">Aceptar</button>
  </div>
</div
<!-- INSTALL BANNER PWA -->
<div id="installBanner" style="display:none;position:fixed;bottom:0;left:0;right:0;background:linear-gradient(135deg,#1a1a22,#2a1810);border-top:1px solid rgba(255,107,53,0.4);padding:14px 20px;z-index:9999;display:none;align-items:center;gap:12px;box-shadow:0 -8px 32px rgba(0,0,0,0.6);">
  <img src="icon-192.png" width="44" height="44" style="border-radius:10px;flex-shrink:0" alt="icon">
  <div style="flex:1;min-width:0">
    <div style="font-weight:700;font-size:0.9rem;color:#f0ede8">Instalar Cafetería ITSCO</div>
    <div style="font-size:0.75rem;color:rgba(240,237,232,0.6);margin-top:2px">Agrégala a tu pantalla de inicio para acceso rápido</div>
  </div>
  <button id="installBtn" style="background:#ff6b35;color:white;border:none;padding:9px 16px;border-radius:10px;font-weight:700;font-size:0.82rem;cursor:pointer;flex-shrink:0">Instalar</button>
  <button id="dismissBtn" style="background:transparent;color:rgba(240,237,232,0.5);border:none;font-size:1.2rem;cursor:pointer;padding:4px;flex-shrink:0">✕</button>
</div>

<div id="modalOverlay" class="modal-overlay" onclick="closeModal()"></div>
<script src="app.js"></script>
<script>
// ===== PWA SERVICE WORKER REGISTRATION =====
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/sw.js')
      .then(reg => console.log('[PWA] Service Worker registrado:', reg.scope))
      .catch(err => console.warn('[PWA] SW error:', err));
  });
}

// ===== INSTALL PROMPT =====
let deferredPrompt = null;
const installBanner = document.getElementById('installBanner');
const installBtn = document.getElementById('installBtn');
const dismissBtn = document.getElementById('dismissBtn');

window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  // Show banner after 3s delay
  setTimeout(() => { if (installBanner) installBanner.style.display = 'flex'; }, 3000);
});

if (installBtn) {
  installBtn.addEventListener('click', async () => {
    if (!deferredPrompt) return;
    deferredPrompt.prompt();
    const { outcome } = await deferredPrompt.userChoice;
    console.log('[PWA] Install outcome:', outcome);
    deferredPrompt = null;
    installBanner.style.display = 'none';
  });
}

if (dismissBtn) {
  dismissBtn.addEventListener('click', () => { installBanner.style.display = 'none'; });
}

window.addEventListener('appinstalled', () => {
  console.log('[PWA] App instalada correctamente');
  installBanner.style.display = 'none';
  showToast('✅ App instalada en tu dispositivo');
});
</script>
</body>
</html>
