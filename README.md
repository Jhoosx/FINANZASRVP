# Mis Gastos

Aplicación web instalable para controlar gastos personales con Supabase.

## Archivos principales

| Archivo o carpeta | Contenido |
| --- | --- |
| `index.html` | Interfaz, estilos y lógica de la aplicación |
| `config.js` | Configuración de Supabase |
| `manifest.json` y `sw.js` | Instalación y caché de la aplicación web |
| `icons/` | Iconos de la aplicación |
| `img/` | Fondos y videos del inicio de sesión |
| `.well-known/assetlinks.json` | Asociación con la aplicación Android |
| `supabase.sql` y `supabase-v2.sql` | Creación de tablas y políticas de acceso |

## Configuración inicial

1. En un proyecto nuevo de Supabase, ejecuta `supabase.sql` y luego `supabase-v2.sql` desde SQL Editor.
2. Completa `config.js` con la URL del proyecto y la clave pública de Supabase.
3. Sirve la carpeta raíz como sitio web estático.
