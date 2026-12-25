# Caso 02 · Pedidos por Email al ERP — El pedido montado y comprobado con Claude Code

> Pack listo para implementar en mayoristas y distribución. Resultado: el pedido del email montado con precios, descuento e IVA, y comprobado con tu catálogo y tu stock. Pasarlo al ERP lo haces tú.

## 🎯 Problema que resuelve

En empresas mayoristas y de distribución, alguien del equipo copia pedidos del email (o WhatsApp) al ERP a mano. Línea por línea. Por ejemplo, con 35 pedidos al día y 3 minutos cada uno, serían 105 minutos diarios copiando datos — y cada error de referencia, cantidad o precio llega al cliente. Este pack lee el email, identifica al cliente, valida referencias contra tu catálogo y comprueba stock. Si algo no cuadra, lo marca como excepción.

## 📦 Archivos del pack

| Archivo | Qué es |
|---|---|
| `prompt.txt` | Prompt listo para pegar en Claude Code |
| `email_pedido.txt` | Email ficticio de un cliente (10 referencias) |
| `catalogo_productos.csv` | Catálogo con 20 referencias, precios y familias |
| `stock_actual.csv` | Stock disponible y mínimos por referencia |
| `clientes.csv` | Base de 5 clientes con descuentos y condiciones |

## 🚀 Cómo usarlo en 5 pasos

1. **Descarga** los archivos de esta carpeta.
2. **Abre** `prompt.txt` y cópialo.
3. **Pégalo** en Claude Code ([instalación aquí](https://docs.anthropic.com/en/docs/claude-code)).
4. **Cambia** `[EMPRESA]` y `@ruta/` por tus datos reales.
5. **Pulsa Enter**: Claude Code generará el pedido completo (precios, descuentos, IVA, totales) en una web lista para revisar.

## 🔌 Cómo exportar los datos desde tu ERP

| ERP | Catálogo | Stock | Clientes |
|---|---|---|---|
| **A3 / Wolters Kluwer** | Almacén → Artículos → Exportar | Almacén → Stocks → Exportar | Ventas → Clientes → Exportar |
| **Sage 50 / 200** | Inventario → Artículos → Excel | Inventario → Existencias | Ventas → Clientes |
| **Holded** | Productos → Exportar CSV | Productos → Stock | Contactos → Clientes → Exportar |
| **SAP Business One** | Inventario → Datos maestros de artículo | Inventario → Informes de inventario | Socios de negocio → Datos maestros |
| **Odoo** | Inventario → Productos → Exportar | Inventario → Informes → Existencias | Contactos → Exportar |

⚠️ **Diseñado para mayoristas y distribución** (suministros industriales, ferretería, material eléctrico, fontanería). Para alimentación, textil o farmacia hay que ajustar familias y columnas del catálogo.

## 📞 ¿Quieres implementarlo en tu empresa?

Soy **Isaac Romà**, economista y ex-CEO/CFO/COO con 20 años en C-Suite. Ayudo a PYMEs españolas (1-50M€) de industria, mayoristas y construcción a automatizar su gestión con IA.

El pack es gratis. Si necesitas ayuda para adaptarlo a tu empresa, o necesitas algo más, escríbeme: [isaac@isaacroma.com](mailto:isaac@isaacroma.com).

**Automatización a medida:** desde 2.500 €

👉 **Reserva 30 min gratis**: [calendly.com/asesor-online-ia/30min](https://calendly.com/asesor-online-ia/30min)

---

**Isaac Romà** · Consultor de automatización IA para PYMEs
🌐 [isaacroma.com](https://isaacroma.com) · 💼 [LinkedIn](https://linkedin.com/in/isaacroma) · 💻 [GitHub](https://github.com/isaacromadotes)

---

<sub>**Keywords**: pedidos email automatizados, OCR pedidos mayorista, automatización ERP distribución, Claude Code pedidos, integración email ERP, mayorista automatización IA, picking automatizado, validación referencias catálogo, consultor automatización mayorista España.</sub>
