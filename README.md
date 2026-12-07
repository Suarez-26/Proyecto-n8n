# 🎓 Sistema Inteligente de Gestión de Justificación de Inasistencias

> Prototipo educativo para registrar justificaciones de inasistencia con **n8n**, un formulario web y plantillas de integración con **IA**, **Google Sheets** y **Telegram**.

---

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Módulos Principales](#-módulos-principales)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación y Configuración](#-instalación-y-configuración)
- [Flujo de Trabajo](#-flujo-de-trabajo)
- [Funcionalidades](#-funcionalidades)
- [Riesgos y Limitaciones](#-riesgos-y-limitaciones)
- [Resultados Esperados](#-resultados-esperados)

---

## 📌 Descripción

En el contexto educativo, la gestión de inasistencias suele ser un proceso manual, lento y propenso a errores. Este proyecto propone una solución automatizada que permite **registrar, analizar y clasificar** justificaciones de inasistencia mediante automatización de procesos e inteligencia artificial.

El proyecto incluye una demo del formulario en el navegador y un flujo de n8n que reproduce un caso ficticio con una respuesta de IA simulada.

![Formulario de demostración con una solicitud ficticia en revisión manual](docs/demo-resultado.jpg)

---

## 🏗️ Arquitectura del Sistema

```
┌─────────────────┐
│  Formulario Web │  ← Estudiante ingresa datos y adjunta soporte
└────────┬────────┘
         │ HTTP POST
         ▼
┌─────────────────┐
│  Webhook (n8n)  │  ← Recepción y orquestación del flujo
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Módulo de IA   │  ← Respuesta simulada en la demo
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────┐
│       Sistema de Decisión        │
│  Alta confianza → Según el modelo│
│  Media confianza → Revisión manual│
│  Baja confianza → Rechazo        │
└────────┬─────────────────────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐  ┌──────────┐
│Sheets │  │ Telegram │  ← Integraciones de las plantillas
└───────┘  └──────────┘
```

---

## 🧩 Módulos Principales

### 1. 📝 Formulario Web

Captura los datos de la solicitud y valida el tipo y tamaño del adjunto. En modo demostración, **Cargar ejemplo ficticio** completa los campos y adjunta un PNG generado en el navegador.

### 2. ⚙️ Motor de Automatización (n8n)

El flujo de demostración ejecuta los pasos de validación y normalización, genera una respuesta de ejemplo y calcula un estado. La plantilla `Flujo.json` también define un webhook, lectura de registros, detección de duplicados y rutas de notificación.

### 3. 🤖 Módulo de Inteligencia Artificial

La demo usa una salida JSON simulada con un porcentaje de confianza. La plantilla incluye nodos de modelo y un analizador de esa salida. El análisis de adjuntos y las integraciones externas requieren validación antes de usarse con datos reales.

### 4. 🗄️ Sistema de Almacenamiento (Google Sheets)

Los nodos de la plantilla permiten leer solicitudes y registrar campos como estado y nivel de confianza en una hoja configurada por quien importa el flujo.

### 5. 💬 Bot de Telegram

`BotTelegram.json` es una plantilla separada de un bot de consulta. Sirve de ejemplo para responder preguntas generales o consultar una hoja de prueba. La demo local no contacta al bot.

### 6. 🧠 Sistema de Decisión Híbrido

| Nivel de Confianza | Estado de la simulación |
|---|---|
| **75 % o más** | Estado según la decisión simulada |
| **De 40 % a menos de 75 %** | Revisión manual |
| **Menos de 40 %** | Rechazada |

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Rol |
|---|---|
| **HTML, CSS y JavaScript** | Formulario estático y demo en el navegador |
| **n8n** | Flujo reproducible y plantillas de integración |
| **Google Sheets** | Registro y consulta en las plantillas |
| **Telegram Bot API** | Canal de consulta y notificación en las plantillas |
| **OpenRouter / Gemini** | Nodos de modelos externos en las plantillas |

---

## ✅ Requisitos Previos

- Un navegador para probar el formulario local.
- Una instancia de [n8n](https://n8n.io/) para importar `demo/Flujo-demo.json`.
- Las plantillas externas requieren cuentas propias de prueba para Google Sheets, Telegram y el proveedor de IA que selecciones.

---

## 🚀 Instalación y Configuración

### 1. Clonar el repositorio

```bash
git clone https://github.com/Suarez-26/Proyecto-n8n.git
cd Proyecto-n8n
```

### 2. Probar el formulario

Abre `index.html` en tu navegador. Pulsa **Cargar ejemplo ficticio** y luego **Simular solicitud**. El resultado aparece debajo del formulario como **En revisión manual**. Puedes repetir la prueba sin una instancia de n8n o una cuenta externa.

### 3. Importar la demostración en n8n

1. Crea un flujo en tu instancia de pruebas y usa **Import from file** en el menú del editor.
2. Importa [`demo/Flujo-demo.json`](demo/Flujo-demo.json). Incluye un disparador manual y nodos de código.
3. Ejecuta el flujo desde el editor y abre la salida de **Resultado de la demostración**. Debe mostrar `id_estudiante: DEMO-001`, `nivel_confianza: 0.6` y `gestion.estado: REVISION_MANUAL`.

### 4. Configurar las plantillas externas

Importa [`Flujo.json`](Flujo.json) y [`BotTelegram.json`](BotTelegram.json) por separado si quieres inspeccionar las integraciones. Los archivos se exportan inactivos y llevan campos vacíos donde debes configurar credenciales, hojas y chats propios de prueba.

| Configuración | Dónde ajustarla |
|---|---|
| **Google Sheets** | Selecciona una hoja desechable en los nodos de Google Sheets. |
| **Telegram** | Configura un bot de prueba y selecciona el chat de pruebas en los nodos de notificación. |
| **Modelo de IA** | Asocia una credencial de prueba en los nodos de modelo que utilices. |
| **Webhook del formulario** | En tu copia local de `index.html`, asigna la URL de prueba a `data-webhook-url`. Con el atributo vacío, el formulario permanece en modo demostración. |

Usa la demo local para la revisión del portafolio. Si pruebas las integraciones externas, mantenlas en una instancia aislada y utiliza datos ficticios.

---

## 🔄 Flujo de Trabajo

```
1. Se carga una solicitud ficticia.
2. El flujo de ejemplo valida y normaliza sus campos.
3. Un nodo devuelve una respuesta de modelo simulada con confianza del 60 %.
4. El procesador asigna el estado REVISION_MANUAL.
```

---

## ✨ Funcionalidades

- [x] Formulario con datos ficticios precargables y validación de archivos.
- [x] Simulación en el navegador sin envíos externos.
- [x] Flujo n8n importable con un resultado reproducible.
- [x] Plantillas de registro, detección de duplicados y notificaciones para configurar en una instancia de pruebas.

---

## ⚠️ Riesgos y Limitaciones

- La demo usa una respuesta fija e ilustra el flujo con datos ficticios.
- En las plantillas, las integraciones necesitan configuración y pruebas por separado. Evita enviar documentos personales, médicos o académicos reales durante las pruebas.
- Cualquier uso institucional requiere revisión humana, controles de acceso y una evaluación del tratamiento de datos.

---

## 📈 Resultados Esperados

- El formulario muestra **En revisión manual** debajo de los campos.
- El flujo de n8n entrega el caso `DEMO-001` con confianza `0.6` y estado `REVISION_MANUAL`.

---

## 👤 Autor

**Suarez-26**  
[GitHub](https://github.com/Suarez-26/Proyecto-n8n)

---

> _Proyecto desarrollado como solución de automatización educativa integrando n8n, IA y servicios en la nube._
