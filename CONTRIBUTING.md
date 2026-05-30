# Cómo contribuir a Proyecto Fridas 2.0

¡Gracias por querer colaborar! Estas guías ayudan a mantener el proyecto ordenado.

## Antes de empezar

- Asegurate de tener acceso al repositorio.
- Si vas a agregar imágenes, usá formatos `.jpg` o `.png` y nombrálas de forma descriptiva (ej. `sillon-capitone-azul.jpg`).

## Pasos para contribuir

1. **Cloná el repo** (solo la primera vez):
   ```bash
   git clone https://github.com/fridasclientes-lgtm/ProyectoFridas2.0.git
   ```

2. **Creá una rama** con un nombre que describa tu cambio:
   ```bash
   git checkout -b tipo/descripcion-corta
   ```
   Ejemplos: `docs/actualizar-proveedores`, `img/nuevas-referencias-tapiceria`

3. **Hacé tus cambios** y commiteá con un mensaje claro:
   ```bash
   git add .
   git commit -m "descripción de lo que agregaste o cambiaste"
   ```

4. **Subí tu rama** al repositorio:
   ```bash
   git push origin nombre-de-tu-rama
   ```

5. **Abrí un Pull Request** en GitHub y describí brevemente qué cambiaste y por qué.

## Convenciones de nombres para ramas

| Tipo de cambio | Prefijo | Ejemplo |
|---|---|---|
| Documentación | `docs/` | `docs/guia-macrame` |
| Imágenes / recursos | `img/` | `img/referencias-sillones` |
| Correcciones | `fix/` | `fix/nombre-archivo-erroneo` |

## ¿Dudas?

Abrí un Issue en el repositorio y lo vemos juntas. 🧵
