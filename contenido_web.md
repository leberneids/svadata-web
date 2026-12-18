# Contenido de la web — svadata.com

Edita aquí cualquier texto y dile a Claude **«aplica contenido_web.md»**: lo vuelca al
HTML. No hace falta tocar código.

**Reglas de este fichero**

1. Si el HTML y este fichero discrepan, **gana el HTML**. Se actualiza en el **mismo commit**
   que el HTML, nunca en uno posterior.
2. Cada apartado lleva **el `id` real de la sección** entre paréntesis, para localizar la
   deriva con `grep`.
3. El repositorio `svadata-web` es **público**. Ni nombres de clientes, ni precios, ni
   estrategia.
4. **No se habla de bases de datos, protocolos ni de cómo está hecho por dentro.** Se vende
   lo que el cliente ve y decide con ello.
5. **Nada de precios.** Ni cifras, ni rangos, ni «desde». El precio se habla en la visita.
6. **Una sola página.** `servicios.html` es una redirección a `/#empezamos`; por eso la
   sección de cierre lleva ese `id` y no se le puede cambiar.

---

## Dirección visual (2026-12-18) — «minimal»

Sustituye al «plano técnico» de franjas azul / blanco del 2026-09-28.

- **Página blanca, navy como única tinta** (`#0A1858`). Sin acento, sin ámbar, sin
  degradados de fondo, sin resplandores y sin líneas decorativas. Vuelve a la regla de
  marca «monocromo navy».
- **Una sola tipografía: Switzer** (Fontshare). **Nunca monoespaciada**, tampoco para
  cifras ni etiquetas; las cifras van en Switzer con números tabulares. Tampoco etiquetas
  en mayúsculas espaciadas.
- **La barra de arriba** es lo único con azul: un tono muy suave, translúcido y con
  desenfoque. «Cómo funciona» va sobre una franja gris azulada muy clara.
- **Hilos del esquema rectos**, en ángulo recto con la esquina apenas redondeada. Nada de
  curvas.
- Las **maquetas van escritas en HTML dentro de `index.html`** (ya no son SVG). El marco
  lleva la paleta de la web; **los estados de máquina llevan los colores del portal**
  (verde en marcha, azul en espera, amarillo pausa, naranja inactiva, rojo parada, gris sin
  señal). Si el portal cambia de colores, se cambian aquí.
- Todo el CSS y el JS viven dentro de `index.html`. `assets/styles.css` y `assets/app.js`
  son de la versión anterior y ya no se cargan.

---

## Barra de navegación

- **Enlaces:** Monitorización · AI · Apps (los tres abren su pestaña en `#producto`) ·
  Cómo funciona (`#como`)
- **Botón:** Pedir una demo → correo

---

## 1 · Hero (`#top`)

- **Titular:** Industrial data that works.
  *(En inglés, a propósito. Es también el título de la pestaña y de las tarjetas para
  redes. El resto de la página va en castellano.)*
- **Párrafo:** SVA Data se conecta a tus máquinas y a los sistemas que ya usas, y ordena lo
  que recoge. Encima van la monitorización de tu planta, una AI que conoce tu empresa y
  apps hechas para tu proceso.
- **Botones:** Pedir una demo → correo · Ver el producto → `#producto`
- Se escribe **«AI»**, no «IA».

### El esquema (`#flow`)

De izquierda a derecha, sin títulos de columna.

- **Lo que entra (8):** Máquinas · Sensores · Calidad · Órdenes · Mantenimiento · Energía ·
  Almacén · Operarios.
- **El centro:** una ventana como una pestaña de la app, «Taller-Demo · en directo», con
  los datos ya ordenados por departamento:

  | Departamento | Dentro |
  |---|---|
  | Producción | Telemetría · Órdenes · Energía · Turnos |
  | Mantenimiento | GMAO → Herramientas · Partes |
  | Calidad | Medidas |
  | Almacén | Material |

- **Lo que sale (6), en este orden:** Planta en vivo (Toda la nave en una pantalla) ·
  **AI** (Una AI que conoce tu empresa; la única tarjeta en navy) · Análisis (Dónde se va el
  tiempo) · Informes (Solos, cada semana) · Excel y Power BI (Tus tablas, siempre al día) ·
  Apps a medida (Software para tu proceso). Cada una abre su pestaña y su vista en
  `#producto`.
- **Cómo se mueve:** en reposo solo corren puntos pequeños. Al pasar por una fuente, una
  etiqueta con un dato de muestra viaja por su hilo y queda escrita en su fila del árbol; de
  ahí sale otra, en navy, hacia las salidas que usan esa fuente. Una salida enciende las
  fuentes que la alimentan; una fila del árbol, sus fuentes y sus salidas; la cabecera de la
  ventana, todo.
- Los valores que viajan son de un taller sintético y están en el `<script>` de
  `index.html` (`SRC` y `OUT`).

---

## 2 · Fabricantes

- **Etiqueta:** Nos conectamos a lo que ya tienes
- **Nombres:** FANUC · Siemens · Heidenhain · Mitsubishi · Fagor · Okuma · DMG MORI · Mazak ·
  Haas · Doosan · Hurco · Brother · Universal Robots · ABB · KUKA · Omron · Beckhoff ·
  Allen-Bradley. Lista fija, sin cinta en movimiento.

> **Nombres en tipografía, nunca sus logos.** Son marcas registradas: usarlas sugiere que
> esas empresas te respaldan. Si algún día hay acuerdo de partner firmado, entonces sí — y
> con su kit de marca.

---

## 3 · Las tres ofertas (`#producto`)

- **Titular:** De la máquina a las apps de tu empresa.
- **Párrafo:** Tres ofertas sobre los mismos datos. Cada una se apoya en la anterior y
  demuestra su valor antes de empezar la siguiente.
- Tres pestañas. Cada una: título · frase · lista · ventana con maqueta.

### 01 · Monitorización — «Tu planta en tiempo real, con todo el histórico.»
La máquina dice qué pasó. Tu sistema de gestión dice para qué orden. Juntos, cada paro
tiene su duración y su contexto.
La nave entera en una pantalla · Paros medidos en la máquina, no en un parte · Tiempos
reales frente a los previstos · Informes que llegan solos.
**Vistas de la ventana:** En vivo (tiles con los colores de estado) · Análisis (en marcha
por máquina y top de paros) · Informes (informe semanal de la semana 38).

### 02 · AI — «Una AI que conoce tu empresa.»
Tus manuales, tus partes y tus hojas de proceso, junto a lo que cuentan las máquinas. Sin
contexto, una AI adivina. Con él, razona.
Preguntas como hablas · Enseña de dónde sale cada respuesta · Da el mismo número que tus
pantallas · El saber de la casa, dentro.
**Ventana:** dos preguntas sobre CNC-03 (por qué paró ayer; cuándo fue el último servicio
técnico), con las fuentes citadas debajo de cada respuesta.

### 03 · Apps a medida — «Software para tu proceso.»
Herramientas hechas con cada equipo, sobre los mismos datos. Nos adaptamos a vosotros, no
al revés.
Calidad: ¿de dónde salió esta pieza? · Mantenimiento: ¿qué máquina para más que de
costumbre? · Dirección: ¿cuánto tarda de verdad cada referencia? · Y tu Excel de siempre,
al día.
**Vistas de la ventana:** Trazabilidad (pieza nº de serie 24-08817: reclamación → pieza →
máquina → turno → alarma → lote de material) · Excel y Power BI (tabla de órdenes con ciclo
real frente al previsto).

> **Nunca escribir «planificación» ni «gestión de operaciones».** Eso es un MES; SVA lee el
> MES y el ERP, no los sustituye.

---

## 4 · Cómo funciona (`#como`)

- **Titular:** Conecta una vez. Responde siempre.
- **Párrafo:** Debajo de las tres ofertas hay una sola capa de datos. Lo que se conecta
  para la primera lo usan las otras dos.

| # | Paso | Texto |
|---|---|---|
| 01 | Conectar | Leemos lo que ya tienes: máquinas de cualquier edad, sensores, calidad y tu sistema de gestión. |
| 02 | Unificar | Todo con el mismo nombre y la misma hora. Una parada y la orden que corría dejan de ser dos datos sueltos. |
| 03 | Usar | Pantallas, alarmas, informes y tu Excel de siempre. Cada equipo entra por donde le conviene. |
| 04 | Preguntar | Con los datos ordenados se les puede preguntar en castellano, y la respuesta cita de dónde sale. |

---

## 5 · Por equipo (`#equipos`)

- **Titular:** La misma verdad, desde cada silla.
- **Párrafo:** Para industria pequeña y mediana. No hay departamento de datos, y no hace
  falta.

| Equipo | Texto |
|---|---|
| Dirección | Un número que nadie discute: la misma definición para todos los departamentos. |
| Producción | El turno según pasa, no al día siguiente. |
| Mantenimiento | Lo que se repite y lo que avisa antes de romper. |
| Calidad | Qué condiciones había cuando salió ese lote. |
| Planta | Nadie rellena partes. La máquina lo cuenta sola. |
| Informática | Nada que mantener. En tu red y sin tocar las máquinas. |

- **Sectores (una línea):** mecanizado, automoción, metal y estampación, plástico e
  inyección, bienes de equipo, alimentación y envasado.

---

## 6 · Garantías (sin `id`)

| Título | Texto |
|---|---|
| Sin tocar tus máquinas | Leemos del control. No cambiamos programas ni redes. |
| Con lo que ya tienes | Máquinas de cualquier edad y el sistema de gestión que ya usas. |
| Tu planta, tus datos | Lo que se recoge es tuyo. Te lo quedas, sigas con nosotros o no. |

---

## 7 · Cierre (`#empezamos`)

- **Titular:** Agenda un discovery.
  *(Desde 2026-12-19. Sustituye a «Un mes con tus datos.»: la entrada ya no es un mes de
  medición.)*
- **Párrafo:** Visitamos tu planta y te llevas por escrito el censo de tus equipos, la
  arquitectura a medida y una estimación cerrada. Sin compromiso: el documento es tuyo,
  sigas o no.
- **Botón:** Agendar un discovery → correo (asunto «Quiero agendar un discovery»)

> **El `id` es obligatorio:** `servicios.html` redirige a `/#empezamos`.

---

## Maquetas

Todas las maquetas llevan un taller sintético (CNC-01…08), nunca datos de un cliente, y
están escritas a mano en `index.html`; no hay comando que las regenere.

`assets/img/portal-*.webp` y `assets/build_shots.py` son de una versión anterior y no se
usan. `og-planta.png` sigue siendo la imagen para redes.

Runbook de despliegue: `02_Projects/00_Guias/03_desplegar_web_svadata.md`.

---

## Lo que se perdió en este cambio (2026-12-18)

Se quitó **a sabiendas** al aprobar la página minimal. Está en el historial (commit
`07d8ee0` y anteriores):

- El titular «Deja de suponer. / Empieza a ver.» y el chip «Hub de datos de planta».
- La sección «Toda la empresa, en un sitio.» (`#empresa`) con la isométrica animada y su
  chat de tres preguntas.
- Las rejillas «Lo que te piden el primer día» (`#usos`, ocho tarjetas) y «Por sector»
  (`#sectores`, seis tarjetas). Los sectores quedan en una línea.
- El reparto del tiempo en los seis estados y la tendencia diaria de la maqueta de Análisis.
- Las cifras en euros de la maqueta del asistente.
- El segundo botón del cierre, «Quiero saber mi número».

Lo que se perdió en el cambio anterior (2026-09-28) sigue en el historial de este fichero.

---

## Afirmaciones y su estado

Es estado interno del producto, así que no vive en este repo público: está en el runbook
del vault, `02_Projects/00_Guias/03_desplegar_web_svadata.md` → «Afirmaciones de la web
y su estado». Cualquier frase nueva que prometa algo se apunta allí antes de publicarla.
