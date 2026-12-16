# EcoTrack

**Proyecto académico · Vue y Supabase · Edición pública para estudio**

Interfaz para consultar medidores domésticos, registrar consumos y definir metas de ahorro.

[Panel](index.html) · [Acceso](login.html)

Esta edición reúne trabajo de varios colaboradores. El historial original se conserva por separado.

## Uso local

Copia config.example.js como config.js y completa la URL y la clave pública de tu proyecto de Supabase. Las pantallas necesitan autenticación y tablas compatibles con las consultas, entre ellas profiles, meters y goals. Esta muestra incluye solo el cliente. Abre http://127.0.0.1:8080/login.html.

```sh
python -m http.server 8080 --bind 127.0.0.1
```
