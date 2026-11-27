# Simulador de Exámenes

Simulador de exámenes que funciona en un solo archivo HTML. Cargas tus preguntas desde un archivo JSON, presentas el examen en el navegador y obtienes tu puntuación con la revisión de cada respuesta.

No necesita servidor, instalación ni dependencias: basta con abrir `simulador-examenes.html` en el navegador.

## Características

- Carga de archivos JSON por arrastrar y soltar o desde el selector de archivos.
- Validación del JSON con mensajes que indican la pregunta y el campo con error.
- Navegación entre preguntas, panel para saltar a cualquiera y contador de respondidas.
- Cronómetro opcional. Al acabarse el tiempo, el examen se entrega solo.
- Mezcla opcional del orden de las preguntas y de las opciones.
- Resultados con porcentaje, calificación sobre 10, aprobado o no aprobado (umbral 60%) y revisión detallada con la respuesta correcta y la explicación.
- Desglose por tema: si las preguntas incluyen el campo `tema`, el resultado muestra tu porcentaje en cada tema y destaca los que están por debajo del umbral.
- Botón para repetir el examen y botón para descargar una plantilla de JSON.

## Uso

1. Abre `simulador-examenes.html` en tu navegador.
2. Descarga la plantilla con el botón **Descargar plantilla** o prepara tu propio JSON.
3. Arrastra el archivo a la pantalla o haz clic para seleccionarlo.
4. Responde las preguntas y pulsa **Entregar examen**.

## Formato del JSON

```json
{
  "titulo": "Fundamentos de Java y Spring",
  "tiempoMinutos": 10,
  "preguntas": [
    {
      "pregunta": "¿Cuál es la palabra clave para heredar una clase en Java?",
      "opciones": ["implements", "extends", "inherits", "super"],
      "correcta": "B",
      "explicacion": "En Java se usa extends para heredar de una clase."
    },
    {
      "pregunta": "¿Qué anotación de Spring marca una clase como capa de servicio?",
      "opciones": ["@Repository", "@Controller", "@Service", "@Entity"],
      "correcta": 2
    }
  ]
}
```

| Campo | Obligatorio | Descripción |
|---|---|---|
| `titulo` | No | Nombre del examen. Si no existe, se usa el nombre del archivo. |
| `tiempoMinutos` | No | Duración del examen en minutos. Si no existe, el examen no tiene límite de tiempo. |
| `preguntas` | Sí | Lista de preguntas. Debe tener al menos una. |
| `preguntas[].pregunta` | Sí | Texto de la pregunta. |
| `preguntas[].tema` | No | Tema de la pregunta (por ejemplo, `"Spring"`). Sirve para el desglose por temas. Las preguntas sin tema no entran en ese desglose. |
| `preguntas[].opciones` | Sí | Lista de al menos 2 textos. |
| `preguntas[].correcta` | Sí | Respuesta correcta. Acepta una letra (`"B"`), un índice desde 0 (`1`) o el texto exacto de la opción. |
| `preguntas[].explicacion` | No | Texto que se muestra en la revisión después de entregar. |

## Limitaciones

- Las respuestas no se guardan: si recargas la página, se pierde el examen en curso.
- No hay historial de puntuaciones.
- Solo soporta preguntas con una respuesta correcta.
- El diseño se adapta a pantallas pequeñas, pero aún no tiene reglas específicas para celular.

## Estructura

```
simulador-examenes.html   # Aplicación completa (HTML, CSS y JavaScript)
README.md                 # Documentación
```

## Licencia

Pendiente de definir.
