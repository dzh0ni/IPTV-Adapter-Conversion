![logo](https://raw.githubusercontent.com/dzh0ni/IPTV-Adapter-Conversion/refs/heads/main/Imagenes/IPTV-Adapter-Conversion.png)

# 📺 IPTV Adapter Conversion

Herramienta web de una sola página (HTML/CSS/JS, sin dependencias) para **convertir, normalizar y validar listas de canales IPTV** entre distintos formatos, con una interfaz de dashboard moderna (tema claro con efecto glass + sidebar oscuro).

---

## ✨ Características

- 🔄 **Conversión multi-formato**: M3U, M3U8, CSV, JSON, TXT y enlaces GET.
- 🧹 **Normalización de canales**: limpia nombres, URLs, logos, grupos y metadatos.
- ✅ **Validación**: detecta entradas duplicadas, URLs inválidas o campos vacíos.
- 🎯 **Filtros y búsqueda**: por grupo, estado, tipo de stream o texto.
- 📊 **Estadísticas en vivo**: total de canales, válidos, duplicados y errores.
- 📤 **Exportación**: copia o descarga el resultado en el formato deseado.
- 💾 **Persistencia local**: guarda el progreso en `localStorage`.
- 📱 **Responsive**: funciona en escritorio, tablet y móvil.
- 🚫 **Sin dependencias**: un único archivo `.html`, sin frameworks ni CDN.

---

## 🖼️ Vista previa

> Interfaz tipo dashboard con:
> - **Header** fijo con título y acciones rápidas
> - **Sidebar** oscuro con navegación por secciones
> - **Main** scrollable con tarjetas, estadísticas y tabla de canales
> - **Modales** para visualizar/editar TXT y **toasts** para notificaciones

---

## 🚀 Uso

1. Clona o descarga el repositorio.
2. Abre el archivo `IPTV_Adapter_Conversion.html` en tu navegador.
3. No requiere servidor ni instalación.

```bash
git clone https://github.com/dzh0ni/IPTV-Adapter-Conversion.git
cd IPTV-Adapter-Conversion
```

Luego abre `IPTV_Adapter_Conversion.html` en tu navegador. ✅

---

### 📦 Descarga el ZIP

1. Ve al repositorio: [github.com/dzh0ni/IPTV-Adapter-Conversion](https://github.com/dzh0ni/IPTV-Adapter-Conversion)
2. Clic en **`< > Code`** → **`Download ZIP`**.
3. Descomprime y abre `IPTV_Adapter_Conversion.html`.

> 🔗 **Enlace directo:** `https://github.com/dzh0ni/IPTV-Adapter-Conversion/archive/refs/heads/main.zip`

---

## 🧭 Estructura del proyecto

```text
IPTV-Adapter-Conversion/
├── Imagenes/
│   ├── 1071164.png                   # Logo / banner del index.html 
│   └── IPTV-Adapter-Conversion.png   # Logo / banner del proyecto1071164.png
├── IPTV_Adapter_Conversion.html      # Aplicación completa (HTML + CSS + JS)
├── LICENSE         # Licencia del proyecto
└── README.md       # Documentación del proyecto
```

> Todo el código vive en un único archivo para facilitar su despliegue en cualquier hosting estático (Netlify, Vercel, servidor propio, etc.).

---

## 🛠️ Tecnologías

| Tecnología | Uso |
|------------|-----|
| HTML5 | Estructura semántica |
| CSS3 | Variables, Grid, Flexbox, efecto glass |
| JavaScript (Vanilla) | Lógica de conversión y UI |
| localStorage | Persistencia de datos |

---

## 📋 Formatos soportados

| Formato | Entrada | Salida |
|---------|:-------:|:------:|
| M3U / M3U8 | ✅ | ✅ |
| CSV | ✅ | ✅ |
| JSON | ✅ | ✅ |
| TXT | ✅ | ✅ |
| Enlaces GET | ✅ | ✅ |

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si tienes ideas para mejorar este repositorio o encuentras algún problema, siéntete libre de abrir un pull request o issue.
Al enviar una contribución aceptas que se publique bajo la licencia de este repositorio.

---

## 📄 Licencia

Este repositorio (el código, la estructura y los textos) se publica bajo la licencia incluida en el archivo `LICENSE`.

Las listas y enlaces de terceros pertenecen a sus respectivos autores y se rigen por las licencias de sus proyectos originales, no por la de este repositorio.

---

## 📧 Contacto

- 👥 **dZh0ni:** [Telegram](https://t.me/dZh0ni_Dev) — Mantenedor del repositorio

<p align="right">
  <img src="https://img.shields.io/badge/Developer%20by-dZh0ni-blue?style=flat-square" alt="NG">
</p>