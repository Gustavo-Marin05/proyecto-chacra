# Chacra

**Una herramienta de apoyo para planificar rotaciones de cultivos según el clima de cada terreno.** Chacra ayuda a comparar alternativas de siembra a lo largo de tres campañas, entender sus ventajas y revisar cómo se distribuyen durante el año. Está pensada para el contexto agrícola de Bolivia y para explorar decisiones con información climática, no para reemplazar el criterio de quienes conocen cada parcela.

> **Estado del proyecto:** demo funcional. El flujo web consulta el backend y fuentes externas; la experiencia móvil todavía presenta datos ilustrativos.

## El problema

Planificar qué sembrar después de la cosecha requiere considerar varias cosas a la vez: lluvia disponible, riesgo de heladas, duración de los cultivos, descanso y cobertura del suelo, y las condiciones de trabajo de cada familia. Esa información puede estar repartida entre registros, experiencia local y pronósticos que no siempre son fáciles de comparar. Además, una secuencia que funcionó en una campaña puede ser menos adecuada cuando cambian las lluvias o las temperaturas.

En Bolivia, incendios, quemas, sequías e inundaciones también pueden afectar los cultivos y el suelo. Una recomendación general no basta: la ubicación y las prioridades de cada chacra importan.

## Solución propuesta

Chacra reúne datos climáticos de una ubicación con fichas generales de cultivos y preferencias indicadas por la persona. Luego compara tres planes de rotación y muestra, campaña por campaña, qué condiciones favorecen o dificultan cada opción. La propuesta recomendada viene acompañada de una alternativa y de una referencia basada en repetir el cultivo actual, con explicaciones y alertas para ayudar a evaluar el resultado.

```mermaid
flowchart LR
    A[Ubicar la chacra] --> B[Elegir cultivo actual]
    B --> C[Indicar prioridades y condiciones]
    C --> D[Consultar clima y verdor]
    D --> E[Comparar tres rotaciones]
    E --> F[Revisar calendario, datos y explicaciones]
    F --> G[Guardar el terreno para volver a consultarlo]
```

## Qué puedes hacer

| Funcionalidad | Descripción |
|---|---|
| Ubicar un terreno | Usar el mapa, buscar un lugar o indicar la ubicación del dispositivo. |
| Describir la chacra | Seleccionar el cultivo actual, prioridades como ahorrar agua o cuidar el suelo, disponibilidad de agua y maquinaria. |
| Comparar rotaciones | Ver una recomendación, una alternativa y la repetición del cultivo actual en tres campañas. |
| Entender el resultado | Consultar calendario anual, lluvia, heladas, verdor observado y explicaciones de ventajas y riesgos. |
| Guardar terrenos | Crear una lista local en el servidor y volver a cargar las opciones de cada terreno. |
| Cambiar idioma | Alternar entre español e inglés en la interfaz. |
| Explorar el mapa Tierra 3D | Consultar capas visuales de vegetación, temperatura, lluvia e incendios. |

### Recorrido de uso

1. Inicia Chacra y selecciona **Mi chacra**.
2. Marca el punto en el mapa, busca una comunidad o usa la ubicación del dispositivo. Se necesita conexión a internet para el mapa y las consultas externas.
3. Elige qué cultivo siembras actualmente y señala tus prioridades. Indica también la disponibilidad de agua y maquinaria; si observas más heladas de las que refleja el dato climático, puedes señalarlo.
4. Revisa las tres rotaciones. Cada opción incluye cultivos y campañas, estados de agua, suelo y heladas, un calendario anual y una explicación de sus ventajas y límites.
5. Si quieres conservar el terreno, completa el último panel para guardarlo. Puedes abrir después **Terrenos** para volver a consultar su planificación.

El botón **Ver un ejemplo** de Inicio muestra un resultado de ejemplo para Sucre, Chuquisaca.

## Datos y alcance

| Información | Fuente o método |
|---|---|
| Lluvia, temperaturas y días de helada | NASA POWER, datos diarios de las últimas 10 campañas (julio a junio), agregados por mes. |
| Verdor (NDVI) | Producto MODIS MOD13Q1 de ORNL DAAC; serie de los últimos tres años. |
| Nombre y búsqueda de lugares | OpenStreetMap / Nominatim. |
| Necesidad de agua, duración y rasgos de cultivos | Fichas generales basadas en referencias de la FAO, detalladas en `backend/cultivos.py`. |
| Rastrojo estimado | Regresión del IPCC (2006) y rendimiento promedio de Bolivia de FAOSTAT (2020–2024), según las notas del backend. |
| Terrenos guardados | Base SQLite local del servidor, identificada por un código aleatorio del navegador. |

Las consultas climáticas y de verdor pueden demorar, especialmente la primera vez que se carga un punto. El backend almacena respuestas para acelerar consultas posteriores. No se requieren cuentas ni claves para las fuentes externas; se envían coordenadas o el término de búsqueda correspondiente.

## Límites importantes

Chacra es una demo para explorar y conversar sobre alternativas. Sus resultados **no son una receta agronómica ni una garantía de rendimiento**. Antes de tomar decisiones, conviene contrastarlos con la experiencia del lugar y, cuando sea posible, con asistencia técnica.

- Los umbrales que clasifican las condiciones como **Bien**, **Ojo** o **Evitar** son reglas sencillas de la demo y necesitan validación técnica local.
- La lluvia y la temperatura provienen de una cuadrícula de aproximadamente 50 km; el verdor MODIS tiene una resolución aproximada de 250 m. No describen cada parcela con precisión.
- Las fichas de cultivos son generales y pueden no representar variedades, suelos o prácticas locales.
- El rastrojo estimado no cambia según ubicación o clima, y no descuenta lo consumido por animales ni lo que se quema.
- Aunque se puede marcar **Ganar más** y declarar maquinaria, esas respuestas todavía no modifican el cálculo: faltan precios locales y el modelo aún no incorpora la maquinaria.
- Los datos guardados no están asociados a una cuenta. Si se cambia de navegador o se borran sus datos, el código que permite recuperar los terrenos puede perderse.
- La versión de `frontend/movil/` es un prototipo visual y sus datos son ilustrativos; el flujo funcional actual es el web.

## Requisitos

- Python 3.10 o posterior recomendado.
- Navegador moderno.
- Conexión a internet para mapas, búsqueda de lugares y datos de NASA / MODIS.

## Instalación y ejecución

Desde la raíz del repositorio, crea un entorno e instala las dependencias:

```bash
python -m venv .venv
```

Actívalo en Windows:

```powershell
.venv\Scripts\Activate.ps1
```

En macOS o Linux:

```bash
source .venv/bin/activate
```

Instala y ejecuta el servidor desde `backend/`:

```bash
cd backend
pip install -r requirements.txt
python app.py
```

Abre [http://localhost:5000/](http://localhost:5000/) en el navegador. Para detenerlo, pulsa `Ctrl + C` en la terminal.

### Preparar una ubicación de ejemplo

El verdor MODIS puede tardar varios minutos en la primera consulta. Puedes precargar un punto antes de una demostración:

```bash
cd backend
python precargar.py              # ejemplo configurado en el script
python precargar.py -19.03 -65.26 # coordenadas de Sucre
```

## Estructura del repositorio

```text
frontend/   Interfaz web, prototipo móvil, estilos e imágenes
backend/    API Flask, reglas de rotación, consultas y almacenamiento SQLite
 design.md  Guía visual del frontend
```

| Ruta | Contenido |
|---|---|
| `frontend/index.html` | Inicio y explicación del servicio. |
| `frontend/mi-chacra.html` | Ubicación y datos de la chacra. |
| `frontend/resultado.html` | Comparación de rotaciones y datos por campaña. |
| `frontend/terrenos.html` | Terrenos guardados y sus calendarios. |
| `frontend/tierra.html` | Visualización Tierra 3D y capas. |
| `frontend/movil/` | Prototipo móvil ilustrativo. |
| `backend/app.py` | Servidor Flask y rutas de la API. |
| `backend/rotaciones.py` | Evaluación y explicación de las opciones. |
| `backend/nasa.py` | Consultas climáticas y de verdor, clasificación y caché. |
| `backend/terrenos.py` | Persistencia de terrenos en SQLite. |

Consulta [backend/README.md](backend/README.md) para la lista detallada de rutas de API y [design.md](design.md) para la guía visual.

## Tecnologías

- **Interfaz:** HTML, CSS y JavaScript sin framework.
- **Mapas:** Leaflet 1.9.4 y datos cartográficos de OpenStreetMap.
- **Servidor:** Python y Flask.
- **Almacenamiento:** SQLite.
- **Fuentes externas:** NASA POWER, MODIS vía ORNL DAAC, NASA GIBS y OpenStreetMap / Nominatim.

## Contribuir

Las mejoras más útiles son validar las reglas y fichas con conocimiento agronómico local, incorporar precios y maquinaria al cálculo, y probar las recomendaciones con productores de distintas zonas. Al agregar imágenes, revisa las atribuciones requeridas en `frontend/img/CREDITOS.md`.
