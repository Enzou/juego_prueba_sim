# Mundo Simple

Versión simple y muy visual de un juego educativo de programación para
adolescentes con TEA (14 años). Un solo archivo, sin frameworks, listo para
GitHub Pages.

El estudiante elige un personaje, elige un puzzle y arma una secuencia de
flechas (⬆ ⬇ ⬅ ➡) para llevar al personaje hasta la estrella ⭐.

## Estructura

```
/
├── index.html   Aplicación completa (HTML + CSS + JS embebidos).
└── README.md
```

## Cómo correrlo localmente

Abrir `index.html` en cualquier navegador moderno. No requiere servidor.

## Cómo publicar en GitHub Pages

1. Crear un repositorio nuevo en GitHub (por ejemplo `mundo-simple`).
2. Subir los archivos:
   ```
   git remote add origin https://github.com/USUARIO/mundo-simple.git
   git branch -M main
   git push -u origin main
   ```
3. En GitHub: **Settings → Pages → Source: Deploy from a branch**, rama `main`,
   carpeta `/ (root)`. Guardar.
4. La aplicación queda en `https://USUARIO.github.io/mundo-simple/`.

## Decisiones de diseño orientadas a TEA

- Una sola pantalla, sin navegación entre páginas.
- Pasos numerados (1, 2, 3, 4) visibles en todo momento.
- Paleta suave (beige, azul gris, verde oliva, amarillo cálido).
- Tipografía Nunito sin serifas, tamaño grande.
- Sin animaciones distractoras: el personaje se mueve paso a paso con un
  intervalo claro y predecible.
- Mensajes específicos: indican exactamente qué pasó (llegó, chocó pared,
  salió del borde, dónde quedó).
- Sin temporizadores ni presión de tiempo.

## Diferencias respecto a "Constructor de Mundos"

`Mundo Simple` está pensado como puerta de entrada. Es un solo nivel de
mecánica: secuencias de movimiento. Una vez que el estudiante se siente
cómodo, puede pasar a `Constructor de Mundos`, que agrega:

- Diseño libre de escenarios.
- Programación con bloques arrastrables.
- Eventos, condicionales, bucles, variables.
- Niveles de dificultad creciente.

## Licencia

Uso educativo. Sin dependencias externas salvo la fuente Nunito de Google Fonts.
