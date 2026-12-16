# Caballeros Norte Barbershop

Página web y sistema de gestión para Caballeros Norte, una barbería real del barrio Bello Horizonte, en el norte de Popayán (Colombia).

**En línea:** [caballerosnorte.tech](https://caballerosnorte.tech)

Diseño y desarrollo: [Karen Osorio](https://github.com/KarenOsorio14)

![Inicio en computador](docs/escritorio.jpg)

![Inicio, reservas y tienda en el celular](docs/celular.jpg)

## El problema

La barbería atendía todo por WhatsApp e Instagram. Las reservas se perdían entre mensajes, las cuentas de cada barbero se hacían a mano al final del día y la tarjeta de fidelidad era de papel. Además, los clientes no tenían un lugar donde ver precios, horarios, trabajos o la ropa que se vende en el local.

## Lo que hice

**Página pública** (este repositorio)

- Inicio con la foto del local y del equipo, servicios con precios, promociones, galería de cortes, mapa y aviso de abierto o cerrado según la hora de Bogotá.
- **Reservas en línea:** el cliente elige servicio, barbero (o "cualquiera"), día y hora, y la reserva queda confirmada al instante. Solo se muestran los turnos libres, y al final puede agregar la cita a su calendario.
- **Tienda:** las prendas las sube el dueño desde su celular, con nombre, precio, tallas y colores. El fondo de la foto se quita automáticamente en el navegador al subirla.
- **Top 5 del año:** los clientes que más tarjetas de fidelidad llenan, mostrados solo con nombre e inicial y con su permiso.
- Galería completa de trabajos con visor a pantalla completa.

**Sistema interno** (Google Apps Script sobre Google Sheets, en un proyecto privado)

- Registro de cada corte desde el celular de cada barbero, con el reparto de la plata calculado solo.
- Tarjeta de fidelidad digital: el sexto corte va a mitad de precio, y cada cliente puede ver sus sellos desde un link propio.
- Agenda de reservas por día para los barberos, con botón para recordarle al cliente por WhatsApp y para cancelar.
- Correos automáticos: aviso de cada reserva nueva, lista del día cada mañana y resumen de cuentas cada noche.

## Arquitectura

```
Navegador ──► Cloudflare Pages (HTML, CSS y JS estáticos, este repo)
                │
                │  fetch: turnos libres, prendas, Top 5 (solo datos públicos)
                │  POST: nueva reserva
                ▼
          Google Apps Script (API) ──► Google Sheets (datos del negocio)
                                   └─► Google Drive (fotos de la tienda)
```

- **La página pública no guarda nada.** No tiene base de datos ni claves. Todo lo privado (cortes, plata, celulares de clientes) vive en Google, detrás de una clave, y nunca se envía a la página.
- **Reservas a prueba de errores:** el servidor vuelve a validar todo lo que manda el navegador (celular colombiano, servicio, fecha dentro del rango y turno libre). Usa un candado para que dos personas no puedan tomar el mismo turno al mismo tiempo, limita los intentos por número y tiene un campo trampa contra bots.
- **Sin dependencias ni compilación:** HTML, CSS y JavaScript sin framework. La página carga rápido en datos móviles, y el dueño puede cambiar fotos desde GitHub sin instalar nada.
- **Lógica probada:** las reglas de negocio (reparto, sellos, turnos libres, validación de reservas) son funciones puras, probadas con Node antes de subirlas a Apps Script.

## Decisiones de diseño

- **Fotos reales del local, sin filtros.** La página tenía que parecerse a la barbería de verdad, no a una plantilla.
- **Pensada primero para el celular,** porque ahí llega casi toda la gente (desde Instagram, TikTok y WhatsApp). Usa una escala fija de tamaños de letra y botones de mínimo 44 px de alto.
- **Dos tipografías:** DM Serif Display para títulos y precios, Inter para el texto.
- **SEO local:** datos estructurados `BarberShop` (schema.org), sitemap, vista previa para WhatsApp y enlaces directos a la ficha de Google Maps para reseñas y para llegar.

## Tecnologías

HTML · CSS · JavaScript · Google Apps Script · Google Sheets · Google Drive · Cloudflare Pages · @imgly/background-removal · Playwright (pruebas visuales) · Node (pruebas de lógica)

---

## Mantenimiento

### Cambiar fotos

Sube la foto nueva a `img/` con **exactamente** este nombre (en minúsculas, terminado en `.jpg`). Si ya existe, reemplázala.

| Foto | Archivo |
|---|---|
| Portada: sillas vacías | `sillas-vacias.jpg` (y `.webp`) |
| Portada: los barberos en las mismas sillas | `sillas-equipo.jpg` (y `.webp`) |
| Banda "Tu silla te está esperando" | `equipo.jpg` |
| Barberos | `camilo.jpg`, `jhoan.jpg`, `pablo.jpg` |
| Trabajos en el inicio (la primera sale grande) | `trabajos/corte-16.jpg` a `trabajos/corte-20.jpg` |
| Ver más diseños (todas) | `trabajos/corte-1.jpg` a `trabajos/corte-28.jpg` |
| Vista previa al compartir el link | `vista-previa.jpg` (1200 × 630) |

Conviene achicarlas antes a unos 1200 px de ancho (por ejemplo, en squoosh.app). Para subirlas en GitHub: carpeta `img` → **Add file → Upload files** → **Commit changes**. Cloudflare publica el cambio en uno o dos minutos.

### Cambiar datos

Al final de `index.html`, dentro de `<script>`, están `WHATSAPP`, `ABRE` y `CIERRA` (horario), `PREMIO` (premio del Top 5), `RESENA` y `MAPA`. Los servicios y precios están en `index.html` y en `reservar.html`, y también en el sistema interno, que es el que valida las reservas.

### Publicación

Cloudflare Pages conectado a este repositorio, rama `main`, sin framework y sin comando de compilación. Cada cambio se publica solo. El dominio `caballerosnorte.tech` está en Cloudflare.
