# ISES 3D Pro — Calculadora Técnica, Visor 3D y Planificador FDM 🏛️⚙️

Sistema profesional de costos, análisis geométrico 3D, planificación Gantt y presupuestación formal para impresión 3D FDM, desarrollado para el **Laboratorio de Fabricación Digital y Prototipado del Instituto de Educación Superior (ISES)**.

Disponible online en GitHub Pages: **[https://3dises.github.io/Calcu3D/](https://3dises.github.io/Calcu3D/)**

---

## 🎨 Identidad Visual Institucional

Diseñada bajo los colores institucionales de ISES en orden estricto de prioridad:

1. **Blanco (Prioridad 1 — Predominante)**: Superficies limpias, alta legibilidad, contraste técnico e informes listos para imprimir.
2. **Rojo Institucional (Prioridad 2 — Acento Primario `#dc2626`)**: Emblema ISES, botones de acción principal, perfiles comerciales, bordes de énfasis y métricas clave.
3. **Azul Académico / Técnico (Prioridad 3 — Estructura `#1e3a8a` / `#2563eb`)**: Cabeceras técnicas, visor 3D, barra de desglose, planificador de etapas y fórmulas de ingeniería.

---

## 🚀 Funcionalidades Principales

### 1. Visor 3D e Importador Inteligente (`.STL` · `.3MF` · `.GCODE`)
- **Visor WebGL 100% local**: Arrastrá o seleccioná archivos `.stl` (binario o ASCII) o `.3mf` para inspeccionarlos sobre una cama virtual (`220×220 mm` / `256×256 mm`) con rotación, zoom y vista en malla, además de un **modelo técnico demo** integrado.
- **Análisis Geométrico Automático**: Mide dimensiones ($X \times Y \times Z$), volumen sólido ($\text{cm}^3$), área superficial y estima consumo de filamento y tiempo según polímero, % de relleno y altura de capa.
- **Lectura Exacta de Laminadores**: Lee metadatos de tiempo y peso (incluyendo múltiples colores AMS/MMU) desde `.gcode`, `.gco` y `.3mf` laminados (Cura, Bambu Studio, OrcaSlicer, PrusaSlicer).

### 2. Selector de Perfiles de Tarifa y Modo Dual
- **Modo Profesional / Académico** y **Modo Rápido** (con renumeración automática de pasos).
- **Perfiles de Tarifa Institucionales**:
  - **Uso Interno / Cátedra**: Costo puro de reposición sin margen ni mano de obra comercial.
  - **Tarifa Estudiantil**: Margen reducido para fondo de mantenimiento y reposición.
  - **Comercial Externo**: Margen completo, amortización de equipamiento, mano de obra y comisiones.
  - **Personalizado**: Ajuste manual libre.

### 3. Filamentos con Color Dinámico y Casilleros Destacados
- Las tarjetas de filamento detectan automáticamente el color escrito en el nombre (Rojo, Azul, Blanco, Negro, Verde, etc.) y permiten ajustarlo manualmente con un selector cromático, aplicando un **borde y teñido leve** a la tarjeta y al modelo del visor 3D.
- Casilleros de entrada y salida clave resaltados para lectura rápida en taller.

### 4. Planificador de Producción y Diagrama de Gantt
- Programa automáticamente las placas en paralelo según cantidad de impresoras disponibles, horas diarias y eficiencia operativa.
- Calcula **plazo estimado en días hábiles**, **fecha estimada de entrega** y **alerta de aprovechamiento de última placa**.

### 5. Tabla Comparativa de Economía de Escala y Guía En Vivo
- Simula automáticamente precios unitarios y ahorros para `1`, `5`, `10`, `25` y `50` unidades (aplicable con un clic).
- Sección educativa inferior con **cuentas en vivo** usando los valores del proyecto actual.

### 6. Personalización de PDF Oficial y Cotización WhatsApp
- Membrete A4 profesional configurable con datos del solicitante, seña (%), plazo automático o personalizado, validez, logo institucional editable, desglose interno opcional y cláusula automática de acabado (**sin pintura** por defecto, o con detalle de post-procesado si se activa).
- Generación directa de presupuesto formateado para **WhatsApp** y copia de **Ficha Técnica**.

---

*Desarrollado para ISES — Laboratorio de Fabricación Digital 3D.*
