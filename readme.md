# Centro de Formación Copilot | IMA Ibérica (Microsoft 365 Copilot)

Portal web autocontenido diseñado para guiar a los equipos de **IMA Ibérica** en el aprendizaje y adopción de **Microsoft 365 Copilot**, desde los primeros pasos hasta la creación de agentes avanzados.

**Área responsable:** DSI · IA y Automatización  
**Autor:** Vittorio ADESSO  
**Versión actual:** 1.9

---

## Características principales

* **Guía Rápida (Briefing) integrada:** Modal interactivo dentro del propio `index.html` (sin depender de archivos externos) con navegación por pestañas (*Cómo pedirle cosas, Teams, Outlook, Word/PPT, Excel*) y botones para copiar *prompts* al portapapeles con un clic.
* **Ruta de aprendizaje estructurada:** Acceso directo a los itinerarios formativos según el nivel del usuario (*Desde cero* y *Ruta avanzada*) más un *Reto práctico* opcional de 15 minutos.
* **Modo Claro / Modo Oscuro:** Detección y persistencia automática de la preferencia de tema mediante `localStorage` (`ima-formacion-theme`).
* **100% Autocontenido y sin dependencias externas:** Todo el HTML, CSS y JavaScript reside en `index.html`, sin librerías de terceros ni llamadas a CDN externos, garantizando carga instantánea y compatibilidad en entornos corporativos/intranet.
* **Accesibilidad (WCAG):** Navegación completa por teclado, gestión de foco en ventanas modales (`Escape` para cerrar y retorno del foco al elemento disparador), etiquetas ARIA y contraste adaptado en ambos temas.

---

## Estructura del proyecto

Para que todos los enlaces del catálogo funcionen correctamente en el servidor o carpeta compartida, se recomienda mantener la siguiente estructura de archivos en el mismo directorio:

```text
/centro-formacion-copilot
├── index.html                        # Portal principal + Guía Rápida (Briefing) integrada
├── DesdeCero_copilot_v1_1.html       # Guía 01: Microsoft 365 Copilot desde cero
├── Especialista_copilot_V1.2.html    # Guía 02: Agentes y Copilot Studio (Ruta avanzada)
├── Reto_practico_Copilot.html        # Práctica opcional de 15 minutos
└── README.md                         # Documentación del proyecto
```

> **Nota:** El antiguo enlace a `Briefing_copilot_v1_1.html` fue sustituido por el modal interactivo integrado directamente en `index.html` para evitar enlaces rotos y ofrecer acceso inmediato.

---

## Despliegue y uso

1. **En local o red compartida:** Basta con abrir `index.html` en cualquier navegador moderno (Edge, Chrome, Firefox, Safari). No requiere servidor backend ni compilación.
2. **En SharePoint / Intranet / Web estática:** Sube todos los archivos `.html` a la misma biblioteca o carpeta raíz respetando exactamente los nombres indicados en la estructura anterior.

---

## Guía rápida de mantenimiento

* **Añadir o editar prompts en la Guía Rápida:**  
  Dentro de `index.html`, busca el bloque `<!-- MODAL INTERACTIVO: GUÍA RÁPIDA DE COPILOT -->`. Cada ejemplo sigue la estructura `.prompt-item` con un identificador único (`id="p-..."`) vinculado al atributo `data-copy` de su botón.
* **Actualizar enlaces de las guías principales:**  
  Busca las etiquetas `<article class="card ...">` dentro de `<section class="catalog">` y actualiza el atributo `href` si cambias el versionado de los archivos HTML destino.
* **Personalizar colores corporativos:**  
  Las variables de color (`--orange`, `--green`, `--violet`, `--copilot-gradient`) están centralizadas en el bloque `:root` al inicio de la etiqueta `<style>`.