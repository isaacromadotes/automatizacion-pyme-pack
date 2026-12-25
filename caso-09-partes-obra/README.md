# Caso 09 · Partes de trabajo en obra — Horas y coste de cada obra, cada semana

> **Resultado clave:** Suma los partes de la semana, los compara con el presupuesto de mano de obra (MOD) y marca en rojo la obra que pasa del 110%. También prepara un formulario de muestra para el móvil. En el ejemplo inventado, una de las tres obras se pasa 570 € en una semana.

## 🎯 Problema que resuelve

En construcción, los partes de trabajo siguen gestionándose en papel: el operario los rellena a medias en el tajo, se guardan arrugados en el bolsillo del mono, llegan el viernes a oficina (si llegan) y alguien los pasa al Excel el lunes siguiente. El resultado es demoledor para el margen: no sabes cuántas horas llevas gastadas en cada obra hasta dos o tres semanas tarde, cuando el sobrecoste ya está consumado y no puedes reaccionar. Las horas acaban imputadas a la obra que "se acuerda" el operario, las certificaciones salen tarde, el flujo de caja se resiente y aparecen discusiones con el cliente por horas que nadie puede justificar. Este caso prepara: panel del jefe de obra con horas reales vs presupuesto MOD semanal, aviso en rojo al superar el 110% (puedes cambiarlo), PDF resumen semanal para dirección y un formulario de muestra para apuntar horas desde el móvil. El formulario guarda los partes solo en ese móvil: para que lleguen a la oficina hay que montarlo aparte. Tampoco sustituye al registro de jornada obligatorio. Pensado para constructoras y promotoras españolas de 1-50M€.

## 📦 Archivos del pack

| Archivo | Descripción |
|---------|-------------|
| `LEEME.md` | Instrucciones de uso del caso |
| `prompt.txt` | Prompt listo para pegar en Claude Code |
| `partes_semana.csv` | Partes de trabajo de una semana (36 registros, 3 obras) |
| `presupuesto_mod.csv` | Presupuesto de mano de obra por obra y semana |
| `obras_activas.csv` | Obras en curso (código, cliente, jefe de obra, presupuesto) |

## 🚀 Cómo usarlo en 5 pasos

1. **Instala Claude Code** si aún no lo tienes: sigue la [guía oficial](https://docs.anthropic.com/en/docs/claude-code). Necesitas un plan de Claude.
2. **Copia los 3 CSVs** del pack a una carpeta de tu ordenador (ej: `C:\Users\TU_USUARIO\Downloads\Partes Obra\`).
3. **Abre tu terminal** (CMD, PowerShell o Terminal en Mac) y lanza `claude` desde la carpeta donde están los archivos.
4. **Pega el `prompt.txt`** y antes de pulsar Enter sustituye las variables: `[EMPRESA]` por el nombre de tu constructora, `[SEMANA AÑO]` por el período a analizar (con el ejemplo, "Semana 39 2026") y `@ruta/` por la ruta real de tus CSVs.
5. **Pulsa Enter y espera**. Claude Code genera un formulario de muestra para el móvil, panel del jefe de obra con horas reales vs presupuesto, aviso al superar el 110% y PDF resumen semanal para dirección.

## 🔌 Cómo exportar los datos desde tu ERP

| ERP | Partes de trabajo | Presupuesto MOD | Obras activas |
|-----|-------------------|-----------------|---------------|
| **A3 (A3ERP / A3CON)** | Módulo Obras → Partes de trabajo → Exportar Excel | Obras → Presupuesto MOD semanal | Obras → Maestro obras activas |
| **Sage 50 / Sage 200 Construcción** | Producción → Partes → Listados → Exportar | Presupuestos → MOD → Exportar | Obras → Listado activas |
| **Holded** | Proyectos → Tiempos → Exportar | Proyectos → Presupuesto → Exportar | Proyectos → Listado activos |
| **SAP Business One (PS)** | Transacción CJ74 (horas confirmadas por proyecto) → Exportar | CJ40 → Presupuesto por proyecto | CN41 → Lista de proyectos |
| **Odoo (Project + Timesheets)** | Partes de horas → Filtrar → Descargar | Proyecto → Presupuesto analítico | Proyecto → Listado activos |
| **Presto / Menfis** | Partes de trabajo → Consulta → Exportar CSV | Certificaciones → Presupuesto MOD | Diagrama → Obras activas |

⚠️ **Nota de sector:** Este caso está diseñado específicamente para **constructoras y promotoras españolas** (obra civil, edificación, reformas, instalaciones). Contempla presupuesto MOD semanal, horas extra y un umbral de aviso del 110%, que puedes cambiar. El recargo de las horas extra ponlo según tu convenio. Si tu empresa es **industrial o de servicios**, el prompt sigue funcionando: sustituye "obra" por "proyecto" o "centro de coste" al pegar el prompt y ajusta el umbral de alerta.

## 📞 ¿Quieres implementarlo en tu empresa?

Soy **Isaac Romà**, economista y ex-CEO/CFO/COO con 20 años en C-Suite. Ayudo a PYMEs españolas de **1-50M€** (industria, mayoristas y construcción) a automatizar procesos ejecutivos y traducir operaciones a impacto financiero real (EBITDA, caja, margen).

El pack es gratis. Si necesitas ayuda para adaptarlo a tu empresa, o necesitas algo más, escríbeme: [isaac@isaacroma.com](mailto:isaac@isaacroma.com).

**Automatización a medida:** desde 2.500 €

👉 **Reserva 30 min gratis:** [calendly.com/asesor-online-ia/30min](https://calendly.com/asesor-online-ia/30min)

---

🌐 [isaacroma.com](https://isaacroma.com) · 💼 [LinkedIn](https://www.linkedin.com/in/isaacroma) · 💻 [GitHub @isaacromadotes](https://github.com/isaacromadotes)

<sub>partes de obra digitales, control MOD construcción, desviación mano de obra PYME constructora, automatización construcción Claude Code, parte trabajo móvil operario, panel jefe de obra, alerta sobrecoste obra, consultor IA construcción España, Convenio General Construcción, control producción obra civil</sub>
