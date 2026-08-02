# Primer Landing Page

Landing page de una sola página (`index.html`) para la consulta psiquiátrica privada del Dr. Diego Luques Balbuena. Sin dependencias ni build: HTML y CSS puro, con soporte para modo claro/oscuro automático según las preferencias del sistema.

## Uso

Abre `index.html` directamente en el navegador, o sírvelo con cualquier servidor estático:

```bash
python -m http.server 8000
```

Luego visita `http://localhost:8000`.

## Estructura

- **Nav** — marca y botón de agendar.
- **Hero** — mensaje principal y llamada a la acción por WhatsApp.
- **Sobre el médico** — credenciales y enfoque.
- **Áreas de atención** — tarjetas con especialidades.
- **Banda de agendamiento** — enlace directo a WhatsApp.

## Pendientes

- Reemplazar los datos de ejemplo (universidad, cédula, teléfono) por los reales.
- Agregar una fotografía en `.portrait`.
