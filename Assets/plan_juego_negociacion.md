# Ruleta del Negociador — Plan de trabajo y especificación técnica

Juego interactivo de preguntas y respuestas para el centro de capacitación en negociación táctica y estratégica.

---

## 1. Concepto del juego

El jugador debe completar una **rueda de seis cuñas**, una por cada categoría del curso. Para ganar una cuña debe responder correctamente las preguntas de esa categoría. La mecánica combina cuatro referencias:

| Referencia | Qué se toma |
| :--- | :--- |
| Trivial Pursuit | La rueda de seis cuñas como indicador de progreso |
| Jeopardy | Tablero donde el jugador elige qué categoría atacar |
| Kahoot | Temporizador por pregunta y puntaje decreciente |
| Duolingo | Explicación inmediata del *porqué* de cada respuesta |

El valor diferenciador frente a un blog o una presentación es el **diagnóstico final**: al terminar, el jugador recibe un desglose por categoría con recomendación de qué repasar, y su nombre puede quedar registrado en un top 5 público.

---

## 2. Reglas del juego

### 2.1 Estructura de la partida

- Cada partida consta de **18 preguntas**: 3 por cada una de las 6 categorías.
- Las preguntas se obtienen del API en una sola llamada al iniciar y se cachean en memoria durante la partida.
- Cada pregunta tiene 4 opciones y una sola respuesta correcta.
- No se repiten preguntas dentro de una misma partida.

### 2.2 Progreso y rueda

- Una categoría otorga su **cuña** cuando el jugador acierta al menos **2 de sus 3 preguntas**.
- La rueda se ilumina progresivamente. Completar las 6 cuñas otorga el estatus de **Negociador Maestro** y un bono de 500 puntos.
- El jugador elige el orden de las categorías desde el tablero; dentro de cada categoría las preguntas se presentan de menor a mayor dificultad.

### 2.3 Temporizador

- **25 segundos** por pregunta. La barra de tiempo cambia de color en los últimos 8 segundos.
- Si el tiempo se agota, la pregunta se marca como incorrecta y se muestra la explicación igualmente.
- El temporizador se **pausa** mientras se muestra la explicación: el objetivo es aprender, no castigar la lectura.

### 2.4 Puntuación

```
Puntos por acierto = (Base según dificultad) + (Bono de velocidad) + (Bono de racha)

Base:              dificultad 1 = 100 | dificultad 2 = 150 | dificultad 3 = 200
Bono de velocidad: round(base × segundosRestantes / 25 × 0.5)
Bono de racha:     +25 por cada acierto consecutivo, tope de +100
Respuesta errónea: 0 puntos y la racha se reinicia
Bono por cuña:     +200 por cada categoría dominada
Bono perfecto:     +500 si se obtienen las 6 cuñas
```

Puntaje máximo teórico aproximado: **6,000 puntos**. Esta cota conviene conocerla para validar en el servidor (ver sección 7.4).

### 2.5 Comodines

Cada jugador dispone de **tres comodines, uno de cada tipo, por partida**. Solo puede usarse uno por pregunta.

| Comodín | Efecto | Costo |
| :--- | :--- | :--- |
| **50/50** | Elimina dos opciones incorrectas | −50 % del bono de velocidad de esa pregunta |
| **Consulta al experto** | Muestra una pista conceptual derivada de la explicación | −25 puntos del puntaje base |
| **Pasar** | Salta la pregunta sin penalización de racha, pero cuenta como no acertada para la cuña | 0 puntos en esa pregunta |

### 2.6 Fin de partida

La partida termina al responderse las 18 preguntas. No hay condición de derrota anticipada: el objetivo es pedagógico, no eliminatorio.

---

## 3. Flujo de pantallas

```
[1] PORTADA
     Título, descripción breve, botón "Jugar", botón "Cómo se juega",
     vista previa del Top 5.
              ↓
[2] INSTRUCCIONES  (modal, se puede omitir)
     Reglas resumidas en 5 viñetas + explicación de comodines.
              ↓
[3] CARGA
     GET /api/preguntas/aleatorias?cantidad=18&porCategoria=3
     Animación de carga. Si falla → mensaje de error + botón reintentar
     + opción de jugar con banco local de respaldo.
              ↓
[4] TABLERO
     Rueda SVG con 6 cuñas (apagadas al inicio).
     6 tarjetas de categoría: nombre, ícono, progreso (0/3).
     Marcador de puntaje y comodines disponibles.
     El jugador selecciona una categoría.
              ↓
[5] PREGUNTA                    ←──────────┐
     Barra de tiempo (25 s).                │
     Enunciado + 4 opciones.                │
     Fila de comodines.                     │
     Indicador "Pregunta 2 de 3 · Tácticas" │
              ↓                             │
[6] RETROALIMENTACIÓN                       │
     Opción correcta en verde, la elegida   │
     en rojo si falló. Explicación completa │
     + fuente bibliográfica.                │
     Puntos ganados con animación.          │
     Botón "Continuar".                     │
              ↓                             │
     ¿Quedan preguntas en la categoría? ────┘
              ↓ no
[7] CUÑA GANADA (si aplica)
     Animación de la cuña llenándose en la rueda.
     Confeti si es la sexta.
              ↓
     ¿Quedan categorías? → sí: volver a [4]
              ↓ no
[8] RESULTADOS Y DIAGNÓSTICO
     Puntaje total, cuñas obtenidas, aciertos, tiempo promedio.
     Gráfica de barras por categoría (% de acierto).
     Bloque "Qué conviene repasar": para cada categoría con menos
     del 67 % de acierto, nombre del tema y 2 conceptos clave.
     Campo de nombre + botón "Guardar mi puntaje".
              ↓
[9] TABLA DE POSICIONES
     Top 5 con posición, nombre, puntaje y fecha.
     La fila del jugador se resalta si entró al top.
     Si no entró, se muestra su posición aparte ("quedaste 12.º").
     Botones: "Jugar de nuevo" · "Compartir" · "Volver al sitio".
```

---

## 4. Diagnóstico final (valor agregado)

Es la sección que convierte el juego en un recurso de capacitación. Se genera en el cliente a partir del desempeño por categoría:

| Acierto en la categoría | Etiqueta | Mensaje |
| :--- | :--- | :--- |
| 3/3 | Dominado | Se sugiere pasar al recurso avanzado del sitio |
| 2/3 | Sólido | Repaso puntual del concepto fallado |
| 0–1/3 | Por reforzar | Enlace al artículo o recurso del sitio sobre esa categoría |

Cada recomendación debe enlazar a otra sección del sitio web (entrada de blog, infografía, resumen). Así el juego funciona como puerta de entrada al resto del contenido y no como un elemento aislado.

En la pantalla de resultados, incluir un botón "Descargar mis resultados" que genere un PNG con el puntaje y el diagnóstico esto aumenta mucho la probabilidad de que el visitante comparta el recurso.

---

## 5. Contratos de API

### 5.1 GET `/api/preguntas/aleatorias`

Devuelve preguntas aleatorias.

**Parámetros de consulta**

| Parámetro | Tipo | Requerido | Predeterminado | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `cantidad` | entero | No | 18 | Número total de preguntas. Rango válido: 1–50 |
| `porCategoria` | entero | No | — | Si se envía, devuelve esa cantidad por cada categoría e ignora `cantidad` |
| `categoria` | texto | No | — | Filtra por id de categoría |
| `dificultad` | entero | No | — | Filtra por nivel 1, 2 o 3 |

**Ejemplo:** `GET /api/preguntas/aleatorias?cantidad=18&porCategoria=3`

**Respuesta 200**

```json
{
  "exito": true,
  "cantidad": 18,
  "preguntas": [
    {
      "id": 1,
      "categoria": "fundamentos",
      "categoriaNombre": "Fundamentos de la Negociación",
      "dificultad": 1,
      "pregunta": "¿Cuál es la condición esencial...?",
      "opciones": ["...", "...", "...", "..."],
      "respuestaCorrecta": 1,
      "explicacion": "Sin interdependencia no hay razón para negociar...",
      "fuente": "Lewicki, Barry & Saunders"
    }
  ]
}
```

**Notas de implementación**

- El servidor debe **barajar el orden de las opciones** en cada respuesta y ajustar `respuestaCorrecta` en consecuencia. Evita que un jugador recurrente memorice posiciones.
- La aleatoriedad se resuelve en la base de datos (`ORDER BY RANDOM()` en PostgreSQL/SQLite, `ORDER BY RAND()` en MySQL, `NEWID()` en SQL Server), no cargando toda la tabla en memoria.
- Validar y acotar `cantidad`; si excede el total disponible, devolver todas las existentes.

---

### 5.2 POST `/api/puntajes`

Registra el resultado de una partida.

**Cuerpo de la solicitud**

```json
{
  "nombre": "Julio G.",
  "puntaje": 4250,
  "cunasObtenidas": 5,
  "aciertos": 14,
  "totalPreguntas": 18,
  "tiempoTotalSegundos": 312
}
```

**Respuesta 201**

```json
{
  "exito": true,
  "id": 87,
  "posicion": 3,
  "entroAlTop5": true
}
```

**Validaciones obligatorias en el servidor**

| Campo | Regla |
| :--- | :--- |
| `nombre` | Requerido, 2–30 caracteres, se recorta espacios y se escapa HTML antes de almacenar y de mostrar |
| `puntaje` | Entero, 0 ≤ puntaje ≤ 6000. Rechazar valores fuera de rango |
| `aciertos` | 0 ≤ aciertos ≤ `totalPreguntas` |
| Coherencia | `cunasObtenidas` ≤ 6 y consistente con `aciertos` |
| Frecuencia | Máximo 5 registros por IP cada 10 minutos |

También conviene una lista simple de palabras bloqueadas para el nombre. El top 5 es público y aparece en un sitio académico.

---

### 5.3 GET `/api/puntajes/top`

**Parámetros:** `limite` (entero, predeterminado 5, máximo 50)

**Respuesta 200**

```json
{
  "exito": true,
  "top": [
    { "posicion": 1, "nombre": "Ana R.", "puntaje": 5720, "fecha": "2026-08-09T14:22:00Z" },
    { "posicion": 2, "nombre": "Luis M.", "puntaje": 5310, "fecha": "2026-08-08T09:11:00Z" }
  ]
}
```

Nunca devuelva la IP ni ningún dato personal adicional en este endpoint.

---

## 6. Modelo de datos

```sql
CREATE TABLE categorias (
    id           VARCHAR(30)  PRIMARY KEY,
    nombre       VARCHAR(80)  NOT NULL,
    color        VARCHAR(7)   NOT NULL,
    descripcion  VARCHAR(255)
);

CREATE TABLE preguntas (
    id                  INTEGER      PRIMARY KEY,
    categoria_id        VARCHAR(30)  NOT NULL REFERENCES categorias(id),
    dificultad          SMALLINT     NOT NULL CHECK (dificultad BETWEEN 1 AND 3),
    enunciado           TEXT         NOT NULL,
    opcion_a            TEXT         NOT NULL,
    opcion_b            TEXT         NOT NULL,
    opcion_c            TEXT         NOT NULL,
    opcion_d            TEXT         NOT NULL,
    respuesta_correcta  SMALLINT     NOT NULL CHECK (respuesta_correcta BETWEEN 0 AND 3),
    explicacion         TEXT         NOT NULL,
    fuente              VARCHAR(160),
    activa              BOOLEAN      NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_preguntas_categoria ON preguntas(categoria_id, dificultad) WHERE activa;

CREATE TABLE puntajes (
    id                     SERIAL       PRIMARY KEY,
    nombre                 VARCHAR(30)  NOT NULL,
    puntaje                INTEGER      NOT NULL CHECK (puntaje BETWEEN 0 AND 6000),
    cunas_obtenidas        SMALLINT     NOT NULL DEFAULT 0,
    aciertos               SMALLINT     NOT NULL DEFAULT 0,
    total_preguntas        SMALLINT     NOT NULL DEFAULT 18,
    tiempo_total_segundos  INTEGER,
    ip_hash                VARCHAR(64),
    creado_en              TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_puntajes_ranking ON puntajes(puntaje DESC, creado_en ASC);
```

La columna `activa` permite retirar preguntas sin borrarlas. `ip_hash` guarda un hash, no la IP en claro, y solo sirve para el control de frecuencia.

El archivo `banco_preguntas_negociacion.json` que acompaña este plan contiene las 100 preguntas listas para cargar. Un script de carga de unas 30 líneas basta para poblar ambas tablas.

---

## 7. Instrucciones de construcción

### 7.1 Stack recomendado

**Frontend:** HTML, CSS y JavaScript modular (ES Modules). Sin framework de juegos.

Justificación técnica que conviene documentar en el proyecto: Phaser o PixiJS están diseñados para renderizado en canvas con game loop, física y sprites. Un juego de preguntas es una máquina de estados sobre DOM. Usar una librería de canvas aquí agregaría peso, rompería la accesibilidad por teclado y lector de pantalla, y complicaría el responsive sin beneficio funcional. Las librerías que sí aportan valor real son las de animación.

**Librerías puntuales:**

| Librería | Uso | Peso |
| :--- | :--- | :--- |
| GSAP | Animación de la rueda, transiciones entre pantallas | ~23 KB |
| canvas-confetti | Celebración al completar la rueda | ~6 KB |
| Chart.js *(opcional)* | Gráfica de desempeño por categoría | ~60 KB |

Si prefiere evitar Chart.js, las barras del diagnóstico se dibujan con `div` y `width` porcentual en CSS.

**Backend:** cualquiera que ya domine (Node + Express, .NET, PHP con Slim). Los tres endpoints son sencillos. **Habilite CORS** para el dominio del sitio.

### 7.2 Estructura de archivos

```
/juego
  index.html
  /css
    estilos.css
    animaciones.css
  /js
    main.js            → arranque y enrutado de pantallas
    api.js             → llamadas al API, manejo de errores, respaldo local
    estado.js          → objeto de estado de la partida
    juego.js           → lógica: avance, temporizador, comodines
    puntuacion.js      → cálculo de puntos
    rueda.js           → dibujo y animación del SVG
    diagnostico.js     → generación del informe final
    ui.js              → render de cada pantalla
  /datos
    preguntas-respaldo.json   → 18 preguntas de emergencia si el API falla
  /assets
    iconos/  sonidos/
```

### 7.3 Objeto de estado

```javascript
const estado = {
  preguntas: [],          // agrupadas por categoría
  categoriaActual: null,
  indiceEnCategoria: 0,
  puntaje: 0,
  racha: 0,
  cunas: {},              // { fundamentos: true, tacticas: false, ... }
  respuestas: [],          // { preguntaId, categoria, correcta, segundos, comodin }
  comodines: { mitad: true, experto: true, pasar: true },
  inicioPartida: null
};
```

Todo el cálculo de resultados y el diagnóstico se derivan de `estado.respuestas`. No guarde puntajes parciales en variables sueltas.

### 7.4 Puntos de atención técnica

1. **`clearInterval` al salir de cada pregunta.** El error más común en este tipo de juegos es dejar temporizadores vivos que descuentan tiempo en la pantalla siguiente.
2. **Bloquear el clic múltiple.** Deshabilitar las opciones en cuanto se registre la primera selección.
3. **Precargar antes de mostrar el tablero.** Nunca dejar al usuario frente a una pantalla vacía mientras responde el API.
4. **Respaldo local.** Si el API falla, ofrecer partida con `preguntas-respaldo.json` en lugar de un error terminal.
5. **Accesibilidad.** Navegación con teclado (1–4 para responder, Enter para continuar), `aria-live` en el bloque de retroalimentación, contraste mínimo 4.5:1.
6. **Responsive.** Probar en 360 px de ancho. La rueda pasa a barra de progreso horizontal por debajo de 480 px.
7. **Sonido opcional y silenciado por omisión.** Un sitio académico que emite sonidos sin aviso genera mala impresión.
8. **Validación del puntaje en el servidor.** El puntaje llega desde el cliente y es manipulable. El rango 0–6000 y las reglas de coherencia de la sección 5.2 son el control mínimo.

---

## 8. Plan de trabajo (10 horas)

| # | Fase | Actividades | Horas | Entregable |
| :---: | :--- | :--- | :---: | :--- |
| 0 | Preparación | Carga del JSON a la base de datos, creación de tablas | 0.5 | Tablas pobladas |
| 1 | Backend | Tres endpoints, validaciones, CORS, pruebas con Postman | 1.5 | API funcional |
| 2 | Maquetación | HTML de las 6 pantallas, CSS base, sistema responsive | 1.5 | Pantallas estáticas |
| 3 | Lógica central | Estado, flujo de preguntas, temporizador, puntuación | 2.0 | Partida jugable |
| 4 | Rueda y comodines | SVG de la rueda, animación GSAP, tres comodines | 1.5 | Progreso visible |
| 5 | Diagnóstico | Cálculo por categoría, gráfica, enlaces a recursos del sitio | 1.0 | Informe final |
| 6 | Puntajes | Formulario de nombre, POST, render del Top 5 | 1.0 | Tabla de posiciones |
| 7 | Pulido | Accesibilidad, móvil, respaldo local, pruebas cruzadas | 0.7 | Versión estable |
| 8 | Publicación | Despliegue, prueba en producción, documentación breve | 0.3 | Juego en línea |
| | | **Total** | **10.0** | |

### Recomendación de secuencia

Trabaje las fases 1 a 3 hasta tener una partida completa aunque sea fea. Un juego funcional sin estilo se puede pulir; un juego bonito sin lógica no se puede entregar. Las fases 4 y 5 son las que producen la impresión de trabajo elaborado, así que no las sacrifique: si el tiempo aprieta, recorte alcance en la 7 antes que en la 4.

### Si sobra tiempo

- Modo "Reto relámpago": 6 preguntas, 15 segundos cada una, sin comodines.
- Filtro de categoría única para repaso dirigido de un solo tema.
- Contador de partidas jugadas en el sitio como señal de uso.

---

## 9. Criterios de calidad para la entrega

Antes de presentar el sitio, verifique:

- [ ] La partida completa se juega sin errores en consola.
- [ ] Funciona en móvil de 360 px y en escritorio.
- [ ] Se puede jugar completo solo con teclado.
- [ ] Si el API se cae, el juego degrada con elegancia.
- [ ] El nombre del jugador se escapa correctamente (pruebe con `<script>alert(1)</script>`).
- [ ] Cada explicación cita su fuente bibliográfica.
- [ ] El diagnóstico enlaza a otras secciones reales del sitio.
- [ ] El Top 5 se actualiza tras guardar un puntaje nuevo.
