# ISES 3D Pro — Calculadora Profesional de Costos y Presupuestos FDM 🏛️⚙️

Sistema técnico y financiero de costos, planificación y presupuestación para impresión 3D FDM, desarrollado para el **Laboratorio de Fabricación Digital y Prototipado del Instituto de Educación Superior (ISES)**.

Disponible online en GitHub Pages: **[https://3dises.github.io/Calcu3D/](https://3dises.github.io/Calcu3D/)**

---

## 🎨 Identidad Visual Institucional

Diseñada rigurosamente bajo los colores institucionales de ISES en su orden estricto de jerarquía:

1. **Blanco (Prioridad 1 — Predominante)**: Fondos limpios, tarjetas de máxima legibilidad, contraste elevado, claridad tipográfica y estética técnica/académica impecable.
2. **Rojo Institucional (Prioridad 2 — Acento Primario)**: Emblema ISES, botones de acción principal (CTA), indicadores de estado activo, cintas de cabecera y destacados visuales clave (`#dc2626`).
3. **Azul Académico / Técnico (Prioridad 3 — Estructura y Detalles)**: Encabezados de tarjetas, badges de ingeniería, fórmulas de cálculo, detalles de amortización de maquinaria y barras de desglose (`#1e3a8a` / `#2563eb`).

---

## 🚀 Principales Capacidades y Módulos

### 1. Arquitectura de Modo Dual
- **Modo Profesional / Académico**: Desglose exhaustivo de ingeniería económica: multi-material dinámico, amortización técnica de equipamiento, tareas operativas de mano de obra (slicing, setup, post-procesado), insumos físicos (tornillería, insertos, argollas), comisiones bancarias, impuestos y prorrateo de gastos fijos.
- **Modo Rápido / Estimado**: Cotización ágil orientada a prototipos rápidos y estudiantes, calculando automáticamente piezas por placa, horas, gramos y margen comercial base.

### 2. Lector Inteligente de Archivos G-Code (100% en el Navegador)
- Arrastrá o seleccioná tu archivo `.gcode`, `.gco`, `.bgcode` o `.txt`.
- Extrae automáticamente los metadatos de laminación de:
  - **UltiMaker Cura** (`TIME`, `Filament used`).
  - **PrusaSlicer**, **OrcaSlicer** y **Bambu Studio** (`estimated printing time`, `filament used [g]`).
- Soporta detección de múltiples colores (matrices de filamento para AMS / MMU) y completa los campos de tiempo y peso de manera instantánea y privada.

### 3. Motor de Cálculo Financiero y Matemático Riguroso
- **Planificación de Lote**: Relación entre cantidad total y capacidad de cama (`placas = ceil(cantidad / capacidad)`), con soporte de tiempo por unidad, por placa o por pedido.
- **Filamentos Dinámicos**: Agregado ilimitado de materiales (PLA, PETG, ABS, TPU, etc.) con cálculo de merma y purga multicolor.
- **Energía y Máquina**: Watts reales de consumo (110W promedio) y tarifa eléctrica local ($/kWh). Amortización horaria configurable entre tarifa plana o depreciación contable según vida útil, horas operativas y mantenimiento.
- **Reserva Probabilística de Fallas**: Aplicación de la fórmula exacta `Costo / (1 - TasaFalla)` para garantizar la cobertura de reimpresiones imprevistas.
- **Mano de Obra Paramétrica**: Asignación de tareas operativas aplicables una sola vez (por pedido), por cada placa o por cada unidad.
- **Margen Comercial Real vs. Recargo (Markup)**: Cálculo transparente de beneficio neto garantizando que las comisiones bancarias e impuestos no erosionen la ganancia.

### 4. Escenarios de Precios (3 Tiers)
- **No Perder (Punto de Equilibrio / Break-even)**: Costo neto de fabricación y entrega sin margen de beneficio.
- **Recomendado (Margen Institucional)**: Precio planificado con margen de rentabilidad y reinversión (default 35%).
- **Premium / Urgencia (+15%)**: Para entregas prioritarias, pedidos exprés o producción con tolerancias especiales.

### 5. Herramientas de Exportación y Presupuestación
- **Presupuesto Técnico Imprimible / Guardar PDF**: Vista adaptada mediante `@media print` con membrete formal de ISES, número correlativo de presupuesto, fecha, validez (7 días), desglose de costos y condiciones de entrega (aclaración técnica de acabado natural *sin pintura*).
- **Cotizador para WhatsApp**: Generación instantánea de presupuesto formal con formato prolijo, detalle técnico y enlace de apertura directa en WhatsApp.
- **Ficha Técnica para Docencia**: Copia del informe de eficiencia y costos al portapapeles.
- **Persistencia Automática**: Todos los datos y configuraciones se guardan en el navegador (`localStorage`) con opción de restablecimiento a valores de fábrica.

---

## 💻 Ejecución Local

La aplicación está contenida en un único archivo autónomo (`index.html`) sin dependencias de compilación ni servidores backend:

1. Abrir `index.html` en cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).
2. Los datos y fórmulas funcionan 100% offline y de manera privada.

---

*Desarrollado para ISES — Cátedra de Modelado y Producción 3D.*
