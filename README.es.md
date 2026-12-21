<div align="center">

# 🩺 Health Deck

**Una aplicación web ligera de un solo archivo para el seguimiento personal de la salud con Material Design 3 (Material You) — lista para usar localmente o en Blogger.**

![Versión](https://img.shields.io/badge/versi%C3%B3n-1.0.0-006495)
![Licencia](https://img.shields.io/badge/licencia-CC%20BY%204.0-green)
![Idiomas](https://img.shields.io/badge/idiomas-EN%20%7C%20PT--BR%20%7C%20ES-blue)
![Arquitectura](https://img.shields.io/badge/arquitectura-HTML%20%C3%9Anico%20(Listo%20para%20Blogger)-orange)

[🇺🇸 English](README.md) &nbsp;|&nbsp; [🇧🇷 Português (Brasil)](README.pt-BR.md) &nbsp;|&nbsp; 🇪🇸 **Español**

</div>

> Actualmente incluye el módulo de **Calculadora de Insulina y Glucemia**, con el módulo de **Presión Arterial** planificado para próximas versiones.

---

## Funcionalidades

- **Calculadora de Glucemia y Dosis de Insulina**
  - Cálculo automático de dosis de corrección y bolo de carbohidratos según tu perfil activo (Objetivo, FSI y Relación Carbohidrato/Insulina).
  - Protección contra acumulación de insulina (*"¿Tomaste corrección hace menos de 2 horas?"*).
  - Alerta de emergencia por hiperglucemia extrema (> 500 mg/dL).
  - Etiquetas de comida/horario, escala de bienestar del 1 al 5, dosis aplicadas (Glargina, Lispro, Corrección) y notas.
- **Gestor de Alimentos y Carbohidratos**
  - Ingresa los carbohidratos totales manualmente o arma comidas desde una lista con buscador.
  - Registra alimentos personalizados (en gramos o unidades) con almacenamiento local y sincronización en la nube.
  - Exporta tablas de alimentos a **WhatsApp, PDF, CSV, Excel (.XLSX), TXT, HTML e Imágenes PNG**.
- **Múltiples Perfiles de Cálculo**
  - Cambia entre perfiles predefinidos o crea perfiles manuales personalizados con fecha de referencia.
  - Comparte parámetros del perfil por WhatsApp, Compartir Nativo, TXT o JSON.
- **Historial Unificado y Exportaciones Completas**
  - Filtra por **rango de fechas** (control deslizante interactivo doble) y **origen de datos** (*Todos / Local / Nube*).
  - Ordena por más recientes, más antiguos, dosis o glucemia.
  - Selección múltiple y exportación a **WhatsApp, PDF (Vertical/Horizontal A4), Imágenes Sociales (9:16, 1:1, 4:5, 16:9 + vista previa/zoom/ZIP), Informe HTML Imprimible, CSV, Excel (.XLSX) y TXT**.
- **Sincronización en la Nube con Google Sheets (Opcional)**
  - Sincronización bidireccional en tiempo real mediante **Google Apps Script** (código incluido en Configuración) con respaldo opcional en CSV.
  - Visor integrado de **Registros de Auditoría** y **Elementos Eliminados**.
- **Internacionalización (i18n)**
  - Soporte para **Inglés** (predeterminado), **Portugués (Brasil)** y **Español**.
  - Detección automática del idioma del navegador con cambio manual en Configuración.
- **Temas y Diseño**
  - Temas **Claro**, **Oscuro** y **AMOLED**.
  - Alternancia entre Modo Aplicación (Pantalla Completa) y Modo Blog (Incrustado).
  - **Copia de Seguridad y Restauración en JSON** local (completa o selectiva).

---

## Cómo Usar

### Opción 1: Blogger (Recomendado)
1. Abre [index.html](index.html) y copia todo su contenido.
2. En tu panel de Blogger, crea una nueva **Página** o **Entrada** y cambia a la **Vista HTML**.
3. Pega el código y publica.

### Opción 2: Local / Alojamiento Estático
1. Clona o descarga este repositorio:
   ```bash
   git clone https://github.com/chyri1/health-deck.git
   ```
2. Abre `index.html` directamente en cualquier navegador moderno.

---

## Privacidad y Datos

- Todos los datos se guardan **localmente en tu navegador** (`localStorage`) por defecto.
- La sincronización con Google Sheets es **100% opcional** y solo se conecta a la URL de Google Apps Script que tú mismo configures.
- Sin rastreadores, analíticas de terceros ni servidores externos.

---

## Cronología y Hoja de Ruta

- **04/11/2026** — Inicio del proyecto como una calculadora básica y sencilla de dosis de insulina en un solo archivo.
- **19/11/2026** — Se añadió soporte para múltiples perfiles (perfiles predefinidos y personalizados).
- **20/11/2026** — Se añadió sincronización en tiempo real con Google Sheets (Apps Script), registros de auditoría, historial de elementos eliminados y vinculación de perfiles por ID.
- **21/12/2026 (`v1.0.0`)** — Primer lanzamiento público en GitHub como **Health Deck**, con localización completa (`EN / PT-BR / ES`), exportaciones avanzadas y soporte Unicode seguro para Blogger.
- **Próximamente** — Módulo de seguimiento de Presión Arterial y panel unificado de salud.

---

## Aviso Legal

Esta herramienta está destinada únicamente al seguimiento personal y fines informativos. **No** sustituye el consejo, diagnóstico ni tratamiento médico profesional. Sigue siempre las prescripciones e indicaciones de tu profesional de la salud.

---

## Licencia

Licenciado bajo [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).  
Creado por [Chyri](https://www.chyri.com.br/).
