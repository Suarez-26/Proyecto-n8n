# 🎓 Sistema Inteligente de Gestión de Justificación de Inasistencias

> Sistema automatizado que integra **n8n**, **Inteligencia Artificial** y **Telegram** para gestionar, analizar y clasificar solicitudes de justificación de inasistencia en entornos educativos.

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

El sistema reduce la carga operativa del personal administrativo, mejora los tiempos de respuesta y ofrece trazabilidad completa de cada solicitud.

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
│  Módulo de IA   │  ← OCR + análisis + clasificación
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────┐
│       Sistema de Decisión        │
│  Alta confianza → Auto-aprobado  │
│  Media confianza → Revisión manual│
│  Baja confianza → Rechazado      │
└────────┬─────────────────────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐  ┌──────────┐
│Sheets │  │ Telegram │  ← Almacenamiento + Notificación al usuario
└───────┘  └──────────┘
```

---

## 🧩 Módulos Principales

### 1. 📝 Formulario Web
Interfaz donde el estudiante puede:
- Ingresar datos personales (nombre, ID, correo)
- Seleccionar el motivo de inasistencia
- Adjuntar documento o imagen de soporte

### 2. ⚙️ Motor de Automatización (n8n)
Orquesta todo el flujo del sistema:
- Recepción de datos mediante **Webhook**
- Procesamiento de archivos adjuntos
- Integración con servicios de IA
- Toma de decisiones automatizada
- Envío de notificaciones

### 3. 🤖 Módulo de Inteligencia Artificial
- Análisis del contenido del documento
- Extracción de texto (**OCR** para imágenes)
- Clasificación de la justificación: `Válida` / `Inválida` / `Dudosa`
- Asignación de un **nivel de confianza** por decisión

### 4. 🗄️ Sistema de Almacenamiento (Google Sheets)
Registro centralizado con:
- Datos del estudiante
- Resultado de la clasificación IA
- Nivel de confianza asignado
- Estado de la solicitud
- Timestamps de cada etapa

### 5. 💬 Bot de Telegram
Permite al usuario:
- Consultar el estado de su solicitud con un ID
- Recibir notificaciones automáticas del resultado
- Visualizar el historial de solicitudes

### 6. 🧠 Sistema de Decisión Híbrido

| Nivel de Confianza | Acción |
|---|---|
| **Alta** | Aprobación o rechazo automático |
| **Media** | Derivación a revisión manual por administrativo |
| **Baja** | Rechazo preventivo o solicitud de información adicional |

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Rol |
|---|---|
| **n8n** | Motor de automatización y orquestación de flujos |
| **Google Sheets** | Almacenamiento y registro de solicitudes |
| **Telegram Bot API** | Notificaciones y consultas en tiempo real |
| **IA / OCR** | Análisis, extracción de texto y clasificación de documentos |
| **Webhook** | Punto de entrada de datos desde el formulario |

---

## ✅ Requisitos Previos

- [n8n](https://n8n.io/) instalado (self-hosted o cloud)
- Cuenta de Google con acceso a **Google Sheets API**
- Bot de Telegram creado via [@BotFather](https://t.me/BotFather)
- Credenciales configuradas en n8n para:
  - Google Sheets
  - Telegram
  - Servicio de IA (según el proveedor utilizado)

---

## 🚀 Instalación y Configuración

### 1. Clonar el repositorio
```bash
git clone https://github.com/Suarez-26/Proyecto-n8n.git
cd Proyecto-n8n
```

### 2. Importar el flujo en n8n
1. Abre tu instancia de **n8n**
2. Ve a **Workflows → Import from file**
3. Selecciona el archivo `.json` del flujo incluido en el repositorio

### 3. Configurar credenciales en n8n
En el panel de n8n, añade las siguientes credenciales:

| Credencial | Descripción |
|---|---|
| `Google Sheets OAuth2` | Acceso a la hoja de cálculo |
| `Telegram API` | Token del bot de Telegram |
| `IA Service` | API key del servicio de inteligencia artificial |

### 4. Configurar variables del flujo

| Variable | Descripción |
|---|---|
| `SHEET_ID` | ID de la Google Sheet donde se almacenan los registros |
| `TELEGRAM_CHAT_ID` | ID del canal o usuario de notificaciones administrativas |
| `WEBHOOK_URL` | URL pública del webhook de n8n |

### 5. Activar el flujo
Una vez configuradas las credenciales, activa el workflow desde el panel de n8n.

---

## 🔄 Flujo de Trabajo

```
1. El estudiante completa el formulario web
2. El Webhook recibe los datos en n8n
3. El archivo adjunto es procesado por el motor de IA
4. La IA clasifica la justificación y asigna un puntaje de confianza
5. El sistema aplica la lógica de decisión híbrida
6. Los registros se actualizan en Google Sheets
7. El estudiante recibe notificación automática vía Telegram
```

---

## ✨ Funcionalidades

- [x] Recepción de solicitudes mediante formulario web
- [x] Procesamiento automático con IA
- [x] OCR para extracción de texto en imágenes
- [x] Clasificación automática: Válida / Inválida / Dudosa
- [x] Nivel de confianza por decisión
- [x] Almacenamiento centralizado en Google Sheets
- [x] Notificaciones en tiempo real vía Telegram
- [x] Consulta de estado por ID desde el bot
- [x] Revisión manual para casos ambiguos
- [x] Detección de documentos duplicados
- [x] Validación de formatos de archivo
- [x] Historial de solicitudes por estudiante
- [x] Panel básico de métricas (aprobaciones, rechazos, tiempos)
- [x] Registro de errores y logs del sistema

---

## ⚠️ Riesgos y Limitaciones

- Posibles errores en la clasificación por IA ante documentos atípicos
- Documentos falsificados difíciles de detectar automáticamente
- Dependencia de servicios externos (Google, Telegram, proveedor de IA)
- Casos críticos requieren supervisión humana obligatoria

---

## 📈 Resultados Esperados

- ⏱️ **Reducción significativa** del tiempo de validación de solicitudes
- 📉 **Menor carga operativa** manual para el personal administrativo
- 🔍 **Mayor trazabilidad** de cada solicitud en todo su ciclo de vida
- 🎓 **Mejor experiencia** para el estudiante con respuestas en tiempo real
- 📦 **Sistema escalable** y replicable a otras instituciones

---

## 👤 Autor

**Suarez-26**  
[GitHub](https://github.com/Suarez-26/Proyecto-n8n)

---

> _Proyecto desarrollado como solución de automatización educativa integrando n8n, IA y servicios en la nube._
