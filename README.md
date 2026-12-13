# Préstamos y aportes

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)

App web para que una persona **pida apoyo económico** (monto, motivo y comprobante) y los demás **aporten** hasta cubrirlo. Queda registrado quién dio cuánto, con fecha y hora, y todos ven el tablón con los totales y lo que falta devolver.

> *Small web app to request and track money contributions within a group: requests, partial contributions, repayments confirmed by the receiver, and full history.*

**[▶ Probar la demo](https://prestamo-demo.netlify.app/)**: cambia de persona arriba y prueba pedir, aportar y devolver.

> **Sobre el código de este repositorio:** es una versión de muestra en HTML, CSS y JavaScript que funciona sin servidor, con nombres y montos inventados. **La app real** es una PWA en JavaScript que se instala en el celular y guarda los datos en un servidor con funciones en la nube. Ese código es privado porque maneja datos de personas reales.

---

## ✨ Qué hace

- **Pedidos** con motivo, monto y foto del comprobante.
- **Aportes parciales**: cada uno da lo que puede. Al llegar al 100 %, el pedido queda **"Completado"**.
- **Devoluciones**: quien pidió registra lo que devuelve y quien lo recibe **lo confirma**. Recién ahí baja la deuda.
- **Corregir un aporte** sin perder el monto anterior, porque todo queda en el historial.
- **Claves por persona** y permisos según quién eres.
- **Botón de WhatsApp** con el mensaje ya escrito.
- **Descargar todo en un ZIP**: un Excel ordenado por hojas, con las fotos y los datos.
- **Respaldo automático** diario y semanal.
- **Instalable en el celular** (PWA).

## 📸 Captura

![Préstamos y aportes](capturas/10-prestamos.png)

---

## 🛠️ Tecnologías

`JavaScript` `HTML/CSS` `Netlify Functions` `Netlify Blobs` (sin base de datos que administrar) `PWA`

**Decisiones de diseño:**
- Las fotos se abren con **enlaces que sirven solo para esa foto**, así la sesión no viaja en la URL.
- Ningún dato se borra ni se convierte entre versiones: lo nuevo convive con lo anterior.

---

## 👤 Autor

**Cristian Valdez** — [GitHub](https://github.com/CristianValdez1)
