# Caballeros Norte Barbershop

Página web de Caballeros Norte, barbería en Bello Horizonte, norte de Popayán.

Diseño y desarrollo: [Karen Osorio](https://github.com/KarenOsorio14)

Es una página estática (HTML, CSS y JavaScript, sin base de datos), publicada en Cloudflare. Está separada a propósito del sistema de registro de cortes, que vive en Google, para que la página pública no sea una puerta de entrada a los datos del negocio.

## Qué tiene

- Aviso de abierto o cerrado según la hora.
- Portada a pantalla completa: primero las sillas vacías (`img/sillas-vacias.jpg`) y luego aparecen los barberos en las mismas sillas (`img/sillas-equipo.jpg`). Las dos fotos están alineadas para que el local no se mueva.
- Menú transparente sobre la portada que se vuelve negro al bajar.
- Banda de tijeras, máquinas, peines y navajas dibujadas que desfilan y se mueven.
- Banda de foto "Tu silla te está esperando" (`img/equipo.jpg`).
- Servicios con precios y botón para reservar con el servicio ya escrito en el mensaje.
- Sección del equipo, que aparece sola cuando existen las fotos de los barberos.
- Galería de trabajos, Tarjeta Caballero, mapa y datos de contacto.

## Cómo cambiar las fotos

Sube la foto nueva a la carpeta `img/` con **exactamente** este nombre (en minúsculas, terminado en `.jpg`). Si ya existe, reemplázala.

| Foto | Nombre del archivo |
|---|---|
| Portada: sillas vacías (horizontal) | `sillas-vacias.jpg` |
| Portada: los barberos en las mismas sillas (mismo punto y encuadre) | `sillas-equipo.jpg` |
| Banda "Tu silla te está esperando" | `equipo.jpg` |
| Camilo | `camilo.jpg` |
| Jhoan | `jhoan.jpg` |
| Pablo | `pablo.jpg` |
| Trabajos en el inicio (las 5 mejores, la primera sale grande) | `trabajos/corte-16.jpg` a `trabajos/corte-20.jpg` |
| Ver más diseños (todas, de la más nueva a la más vieja) | `trabajos/corte-1.jpg` a `trabajos/corte-28.jpg` |
| Foto de "Te esperamos" | `sillas-vacias.jpg` |
| Vista previa al compartir el link | `vista-previa.jpg` (1200 × 630) |
| Prendas de la tienda | `ropa/prenda-1.jpg` a `ropa/prenda-9.jpg` (solo para cargarlas la primera vez; después Pablo sube desde su link) |

Antes de subirlas, conviene achicarlas a unos 1200 px de ancho (por ejemplo en squoosh.app) para que la página cargue rápido en el celular.

En GitHub: entra a la carpeta `img`, **Add file → Upload files**, arrastra las fotos y **Commit changes**. Cloudflare publica el cambio solo en uno o dos minutos.

## Cómo cambiar datos

Todo está al final de `index.html`, dentro de `<script>`:

- `WHATSAPP`: el número con indicativo y sin espacios, por ejemplo `'573001234567'`. Con eso todos los botones de reservar abren WhatsApp.
- `SERVICIOS`: nombres, precios y descripciones.
- `EQUIPO`: nombres de los barberos y su foto.
- `ABRE` y `CIERRA`: el horario para el aviso de abierto o cerrado.

## Publicación (Cloudflare)

Workers & Pages → Crear → Pages → Conectar con Git → este repositorio. Sin framework, sin comando de compilación, carpeta de salida `/`. Cada cambio en GitHub se publica solo.
