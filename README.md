# 📋 Discord Channel Copier

Una herramienta web **100% del lado del cliente** para copiar la estructura de canales y categorías de un servidor de Discord a otro.

> ⚠️ **Aviso:** Esta herramienta utiliza un **token de usuario** (user token) para interactuar con la API de Discord. El uso de tokens de usuario con bots automatizados puede violar los [Términos de Servicio de Discord](https://discord.com/terms). Úsala bajo tu propia responsabilidad y solo en servidores donde tengas permiso explícito para hacerlo.

---

## ✨ Características

- Copia categorías y canales (texto, voz, anuncios, foro, stage, etc.)
- Respeta la estructura jerárquica (categorías → canales hijos)
- Opciones configurables:
  - Copiar descripciones (topics)
  - Copiar flag NSFW
  - Copiar slowmode
  - Respetar posición/orden original
  - Eliminar canales existentes antes de copiar *(opcional, irreversible)*
- Manejo automático de **rate limits** de la API
- Log en tiempo real con timestamps
- Barra de progreso
- Sin instalación, sin servidor, sin dependencias externas

---

## 🚀 Cómo usar

### Requisitos previos

- Un navegador moderno (Chrome, Firefox, Edge, etc.)
- Tu token de usuario de Discord
- Ser miembro de ambos servidores (origen y destino)
- Tener permisos de **Gestionar Canales** en el servidor destino

### Pasos

1. **Descarga** el archivo `discord-channel-copier.html`
2. **Ábrelo** en tu navegador (doble clic o arrastrar al navegador)
3. **Ingresa tu token** de usuario de Discord
4. **Selecciona** el servidor origen (de donde copiarás los canales)
5. **Selecciona** el servidor destino (donde se crearán los canales)
6. **Elige** qué canales y categorías copiar
7. **Configura** las opciones de copia según tus necesidades
8. Haz clic en **"Iniciar copia"** y espera a que termine

---

## 🔑 Cómo obtener tu token de Discord

> ⚠️ **Nunca compartas tu token con nadie.** Quien tenga tu token tiene acceso completo a tu cuenta.

1. Abre Discord en el navegador (discord.com/app)
2. Abre las **Herramientas de Desarrollador** (`F12` o `Ctrl+Shift+I`)
3. Ve a la pestaña **Network (Red)**
4. Recarga la página
5. Busca cualquier petición a `discord.com/api`
6. En los **Headers (Cabeceras)** de la petición, busca `Authorization`
7. El valor es tu token

---

## ⚙️ Opciones disponibles

| Opción | Descripción |
|--------|-------------|
| Copiar descriptions | Copia el topic/descripción de cada canal |
| Copiar flag NSFW | Replica si el canal está marcado como NSFW |
| Copiar slowmode | Replica el tiempo de slowmode configurado |
| Respetar posición | Mantiene el orden visual original |
| Eliminar canales existentes | Borra primero todos los canales del destino ⚠️ |
| Delay entre peticiones | Tiempo de espera entre llamadas API (recomendado: 500-1000ms) |

---

## 🛡️ Privacidad y seguridad

- El token **nunca se envía a ningún servidor externo**
- Todo el procesamiento ocurre **localmente en tu navegador**
- El código es **open source** y auditable
- No hay analytics, cookies ni telemetría de ningún tipo

---

## ⚠️ Disclaimer

Esta herramienta se proporciona **"tal cual"**, sin garantías de ningún tipo. El autor no se hace responsable de:

- Suspensiones o baneos de cuentas de Discord
- Pérdida de datos o configuraciones
- Cualquier consecuencia derivada del uso de esta herramienta

El uso de tokens de usuario con automatización puede estar en contra de los Términos de Servicio de Discord. Esta herramienta está pensada para uso **personal y educativo**.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si encuentras un bug o tienes una idea de mejora, abre un Issue o un Pull Request.

---

## 📄 Licencia

MIT License — puedes usar, modificar y distribuir libremente este código.
