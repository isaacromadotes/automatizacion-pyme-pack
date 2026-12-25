# Caso 04 · Facturas de Proveedor — Del PDF al asiento, sin teclear

> Pack listo para gestorías, asesorías y departamentos de administración. Resultado: factura PDF leída, asiento contable cuadrado y CSV para importar. Revísalo siempre antes de contabilizar.

## 🎯 Problema que resuelve

Abrir el PDF, buscar el proveedor, elegir la cuenta, teclear cada línea y cuadrar. Con 85 facturas al día y 3 minutos cada una, por ejemplo, son **más de 4 horas diarias tecleando**. Este pack lee el PDF, extrae datos, cruza CIF contra el maestro de proveedores, asigna cuentas según plan contable, genera el asiento Debe/Haber y alerta si hay facturas pendientes del proveedor. Trabaja con una factura cada vez. Para muchas facturas, usa el programa gratuito [asientos-contables-claude](https://github.com/isaacromadotes/asientos-contables-claude).

## 📦 Archivos del pack

| Archivo | Qué es |
|---|---|
| `prompt.txt` | Prompt listo para pegar en Claude Code |
| `factura_proveedor.pdf` | Factura ficticia de ejemplo |
| `maestro_proveedores.csv` | Maestro con CIF, cuentas, forma de pago |
| `plan_contable.csv` | PGC español simplificado (gasto, IVA, tesorería) |

## 🚀 Cómo usarlo en 5 pasos

1. **Descarga** los archivos de esta carpeta.
2. **Abre** `prompt.txt` y cópialo.
3. **Pégalo** en Claude Code ([instalación aquí](https://docs.anthropic.com/en/docs/claude-code)).
4. **Cambia** `[EMPRESA]`, `[MES AÑO]` y `@ruta/` por tus datos reales.
5. **Pulsa Enter**: recibes el asiento contable y un CSV. Con el ejemplo, el total es 5.566,00 €.

## 🔌 Cómo exportar los datos desde tu ERP

| ERP | Maestro proveedores | Plan contable |
|---|---|---|
| **A3 / A3ERP** | Ficheros → Proveedores → Exportar | Contabilidad → Plan de cuentas → Exportar |
| **Sage 50 / 200** | Maestros → Proveedores → Excel | Contabilidad → Plan contable → Listado |
| **Holded** | Contactos → Proveedores → CSV | Contabilidad → Plan de cuentas → CSV |
| **SAP Business One** | Interlocutores → Proveedores → Exportar | Finanzas → Plan de cuentas → Exportar |
| **Odoo** | Compras → Proveedores → Exportar | Contabilidad → Configuración → Plan contable |
| **Contaplus / Sage Despachos** | Plan contable → Grupo 40 → Exportar | PGC → Cuentas → Exportar |

⚠️ **Diseñado para gestorías, asesorías y administración** con PGC español. Si usas plan sectorial o cuentas personalizadas, sustituye `plan_contable.csv` por el tuyo. El CSV lleva Fecha, Cuenta, Descripción, Debe y Haber: cada programa (A3, Holded, Sage…) pide sus propias columnas, así que adáptalo a la plantilla del tuyo antes de importar.

## 📞 ¿Quieres implementarlo en tu empresa?

Soy **Isaac Romà**, economista y ex-CEO/CFO/COO con 20 años en C-Suite. Ayudo a PYMEs españolas (1-50M€) de industria, mayoristas y construcción a automatizar su gestión con IA.

El pack es gratis. Si necesitas ayuda para adaptarlo a tu empresa, o necesitas algo más, escríbeme: [isaac@isaacroma.com](mailto:isaac@isaacroma.com).

**Automatización a medida:** desde 2.500 €

👉 **Reserva 30 min gratis**: [calendly.com/asesor-online-ia/30min](https://calendly.com/asesor-online-ia/30min)

---

**Isaac Romà** · Consultor de automatización IA para PYMEs
🌐 [isaacroma.com](https://isaacroma.com) · 💼 [LinkedIn](https://linkedin.com/in/isaacroma) · 💻 [GitHub](https://github.com/isaacromadotes)

---

<sub>**Keywords**: entrada facturas automática, OCR facturas proveedor, asientos contables IA, Claude Code gestoría, automatización asesoría contable, A3 importación facturas, Holded facturas automatizadas, PGC asiento automático, factura PDF a asiento, consultor automatización gestoría España.</sub>
