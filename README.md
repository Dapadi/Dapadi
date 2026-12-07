# David Pastor Díaz

**Desarrollo web full stack · APIs y automatización**  
2.º de DAW en Alicante. Busco prácticas curriculares con convenio en Alicante, Elche o en remoto.

[Portfolio web](https://davidpastordiaz.vercel.app/)

## Docere Center · Reservas para una academia real

Desarrollé una aplicación web para Docere Center, una academia de Aspe. Uno de los flujos que construí permite a las familias consultar las plazas de un taller y enviar una solicitud online.

**La decisión clave:** enviar el formulario no equivale a reservar. La web distingue la solicitud de la confirmación, que se hace al abonar el anticipo en el centro. Así, la familia sabe exactamente qué queda por hacer.

[Ver el formulario en funcionamiento](https://docere.center/talleres/reserva) · Next.js, TypeScript y PostgreSQL

<a href="https://docere.center/talleres/reserva"><img src="https://github.com/user-attachments/assets/d6a5ae6d-652f-4a82-8b7a-49068a388350" alt="Formulario público de Docere Center con los campos vacíos, sin datos de alumnos" width="760" /></a>

## Gasolina CV · De datos abiertos a un buscador útil

Construí un comparador que toma los precios oficiales del Ministerio y genera páginas por municipio. Puedes buscar por población o código postal y filtrar por marca y carburante.

**La decisión clave:** las tablas se generan antes de publicar, así que abrir una página no depende de llamar a la API en ese instante. GitHub Actions actualiza los datos y la web muestra la fecha del último dato publicado.

[Probar el comparador](https://dapadi.github.io/preciogasolineras/) · [Leer el generador](https://github.com/Dapadi/preciogasolineras/blob/main/scripts/build.mjs) · [Ver la automatización](https://github.com/Dapadi/preciogasolineras/blob/main/.github/workflows/update-precios.yml)

<a href="https://dapadi.github.io/preciogasolineras/"><img src="https://github.com/user-attachments/assets/01ebfd54-11f4-4c0c-a1fa-9e1f681c2f8a" alt="Buscador, filtros y mapa del comparador Gasolina CV" width="760" /></a>

### Otro proyecto público

[TradeLab](https://github.com/Dapadi/TradeLab) · Simulación con datos históricos, API en FastAPI, interfaz en Next.js y entorno de desarrollo con Docker. No ejecuta operaciones reales.
