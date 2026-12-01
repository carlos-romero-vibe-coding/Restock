# Restock · Demo interactiva

Restock es una aplicación web para gestionar el **inventario de un restaurante**: stock, productos, compras, ventas, mermas, resultados económicos y equipo de trabajo con distintos roles.

Esta versión es una **demo de exposición en un único archivo** (`restock-demo.html`). Incluye la app completa y se usa sin instalar nada, sin servidor, sin cuenta y sin conexión a internet.

---

## Cómo abrirla

1. Descarga `restock-demo.html`.
2. Ábrelo con doble clic en un navegador actualizado (Chrome, Edge, Firefox o Safari).
3. Entrarás directamente como **Lucía Martín**, propietaria de *La Taberna del Puerto*.

> **Los datos se reinician al abrir o recargar el archivo.** Puedes crear, editar o borrar lo que quieras durante la demo sin miedo a estropear nada.

---

## Datos de ejemplo

| Restaurante | Contenido |
|---|---|
| **La Taberna del Puerto** | 26 productos en 7 categorías (bebidas, carnes, pescados, verduras, lácteos, despensa y limpieza), unos 4 meses de compras, ventas y mermas, historial de cambios y una invitación pendiente |
| **Café Sol** | 7 productos, 2 meses de movimientos y colores personalizados, para enseñar el selector de restaurantes y el tema |

### Personas de la demo

| Persona | Rol |
|---|---|
| Lucía Martín | Propietaria de La Taberna del Puerto y de Café Sol |
| Javier Ruiz | Encargado en La Taberna del Puerto |
| Marta Gómez | Trabajadora en La Taberna del Puerto |
| Andrés Torres | Encargado en Café Sol |

---

## Botón «Modo demo»

En la esquina inferior derecha hay un botón que indica con quién estás dentro y con qué rol. Desde él puedes:

- **Ver la app como otra persona**, para comprobar qué ve cada rol.
- **Simular que alguien acepta una invitación** pendiente y entrar con esa persona.
- **Reiniciar la demo** y volver a los datos iniciales.

«Cerrar sesión» lleva a una pantalla donde eliges con quién entrar. No se pide contraseña.

---

## Qué se puede hacer

### Inicio
Panel con widgets configurables: inventario actual, gasto total, ingresos, beneficio, mermas, productos con menos stock y últimos movimientos.

### Inventario
- Consulta del stock por categorías, con varias formas de ordenarlo.
- **Gestionar inventario:** sumar o restar stock. Al restar, la app pregunta el motivo (venta, merma o ajuste).
- **Registrar compra:** elige un producto y una cantidad, con el coste calculado al momento.

### Productos
- Base de datos de productos con búsqueda, filtro por categoría y orden.
- Crear y editar productos (nombre, categoría, unidad, stock inicial, precio de compra y de venta) y crear categorías nuevas.
- Eliminar productos.

### Gastos
- Resultados económicos por periodo: hoy, esta semana, este mes, este año o un rango personalizado.
- Gasto total, ingresos, beneficio y mermas.
- **Vista de datos:** tabla de movimientos con filtros y ordenación.
- **Vista gráfica:** evolución económica, gastos por categoría, beneficio por producto y mermas.

### Equipo
- Lista de miembros con su rol.
- Cambiar el rol (encargado o trabajador) y quitar el acceso a una persona.
- Invitar por correo (se genera un enlace), reenviar y cancelar invitaciones.

### Ajustes
- **Perfil:** datos del restaurante, logo, datos personales y correo.
- **Personalizar:** colores de la app (fondo, texto, títulos, etiquetas y color principal), con vista previa.
- **Widgets:** qué se muestra en Inicio y cómo.
- **Reportes:** informe en **PDF** del periodo elegido (compras, ventas, mermas, ajustes, resultados, inventario y productos).
- **Historial:** registro de cambios, filtrable por periodo, persona, acción y producto.
- **Zona peligrosa:** borrar una categoría con sus productos, todos los productos, el restaurante o la cuenta.

### Ayuda
Preguntas frecuentes con buscador y filtro por categorías, además del aviso legal y la política de privacidad.

### Varios restaurantes
Desde el selector del menú lateral se cambia de restaurante o se crea uno nuevo (hasta 3 como propietario).

---

## Permisos por rol

| Sección | Propietario | Encargado | Trabajador |
|---|:---:|:---:|:---:|
| Inicio | ✅ | ✅ | ✅ |
| Inventario: ajustar stock | ✅ | ✅ | ✅ |
| Inventario: registrar compra | ✅ | ✅ | — |
| Productos: ver | ✅ | ✅ | ✅ |
| Productos: crear y editar | ✅ | ✅ | — |
| Productos: eliminar | ✅ | — | — |
| Gastos | ✅ | ✅ | — |
| Equipo | ✅ | — | — |
| Ajustes: datos personales | ✅ | ✅ | ✅ |
| Ajustes: historial | ✅ | ✅ | — |
| Ajustes: datos del restaurante, personalizar, widgets, reportes y zona peligrosa | ✅ | — | — |
| Ayuda | ✅ | ✅ | ✅ |

---

## Diferencias con la app real

| App real | Demo |
|---|---|
| Registro, inicio de sesión y recuperación de contraseña | Pantalla para elegir con quién entrar, sin contraseña |
| Invitaciones enviadas por correo | Se genera el enlace, y la aceptación se simula desde el botón «Modo demo» |
| Datos guardados en Supabase | Datos en memoria que se reinician al recargar |
| Imágenes (logo y avatar) en Supabase Storage | Se guardan solo mientras dura la sesión de demo |
| Eliminar cuenta mediante una Edge Function | Simulado dentro de la demo |

Todo lo demás (pantallas, diseño, textos, cálculos y validaciones) es el código original de la app.

---

## Cómo está construida la demo

- **Un solo archivo HTML** que contiene todas las pantallas, hojas de estilo y scripts originales.
- Cada pantalla se carga dentro de un marco (`iframe` con `srcdoc`) con su propio HTML, CSS y JS, igual que las páginas separadas de la app original. Así se conserva el código sin reescribirlo.
- **Backend simulado en memoria** que imita la parte de Supabase que usa la app: consultas a tablas (con filtros, orden y relaciones), funciones RPC, autenticación y almacenamiento de imágenes.
- **Librerías incluidas dentro del archivo**, para que funcione sin conexión:
  - [Lucide](https://lucide.dev) para los iconos
  - [Chart.js](https://www.chartjs.org) para los gráficos
  - [jsPDF](https://github.com/parallax/jsPDF) y jsPDF-AutoTable para los informes PDF
  - Tipografías Inter e IBM Plex Mono

### Tecnologías de la app original

- HTML, CSS y JavaScript sin frameworks
- [Supabase](https://supabase.com): base de datos PostgreSQL, autenticación, almacenamiento, funciones RPC y Edge Functions
- Chart.js, jsPDF y Lucide

---

## Requisitos

- Un navegador moderno: Chrome, Edge, Firefox o Safari actualizados.
- No necesita internet, servidor ni instalación.
- Funciona en ordenador, tablet y móvil.
