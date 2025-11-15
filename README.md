# Frontend-tienda-Vit
Paleta de colores

#0e172a (fondo/primario oscuro)

#ffffff (fondos claros)

#2484c6 (celeste primario para botones y acentos)

#6b6b6b / tonos grises para textos secundarios

🔐 Pantalla de inicio de sesión

Card centrada, con logo redondo “VIT”.

Campo email + contraseña.

Ojo 👁️ para mostrar/ocultar la contraseña (password-toggle).

Llamada a POST /auth/login y guarda token + user.

📝 Registro

Nombre, apellido, provincia (lista completa de Ecuador), celular, email, password.

Usa POST /auth/register.

Mensaje de “revisa tu correo para verificar”.

🏠 Home

Hero profesional con título “Revisa nuestras novedades”, botón “Ver catálogo”, chips de “Pago contraentrega”, “Envíos a provincias”, etc.

🛍 Catálogo (Shop)

Filtros por nombre + categoría (usa /products/filter y /admin/categorias).

Cards de producto con precio, stock, botones “Añadir al carrito” y “Ver detalle”.

Si el usuario no está logueado y quiere añadir, lo manda al /login.

📦 Detalle de producto

Muestra imagen, descripción, categoría, precio, stock, botón “Añadir al carrito”.

🛒 Carrito

Consume GET /cart.

Permite cambiar cantidad (PUT /cart/:id), quitar item (DELETE /cart/:id).

Botón “Confirmar compra” → POST /orders/checkout

Muestra mensaje con número de orden.

Si viene whatsapp_url, abre WhatsApp en una pestaña nueva.

📜 Historial de compras

Usa GET /orders/history?page=&limit= y muestra tabla con orden, fecha, estado, total, dirección.

Paginación simple Anterior/Siguiente.

🧑‍💼 Admin de productos

Solo accesible con user.rol === 'admin'.

Formulario para crear producto nuevo (nombre, descripción, precio, stock, categoría, publicado).

Tabla con productos existentes (GET /admin/products).

🤖 Chatbot IA

Botón flotante 💬 en la esquina inferior derecha.

Panel con mensajes, preguntas rápidas (FAQ) y entrada de texto.

Usa POST /chatbot con { pregunta }.

🔐 Rutas protegidas

/cart y /orders → solo usuario autenticado.

/admin/products → solo admin.
