# Ejercicio 1B: Publicar un sitio Jekyll en Amazon S3

- **Bucket:** `iaw-actividad21-1b-gutierrez-mateo`
- **Región:** us-east-1 (US East, N. Virginia)

## 1. Preparar el sitio

1. Configurar `_config.yml`:

   ```yaml
   baseurl: ""
   url: "http://iaw-actividad21-1b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com"
   ```

2. Construir el sitio:

   ```bash
   bundle exec jekyll build
   ```

3. Comprobar que existen `_site/index.html` y `_site/404.html`.

## 2. Crear y configurar el bucket (consola web)

1. **Crear el bucket** con nombre único `iaw-actividad21-1b-gutierrez-mateo` en la región de trabajo (us-east-1). S3 no admite mayúsculas, por eso el nombre va en minúsculas.
2. **Permisos:** desactivar *Bloquear todo el acceso público* y confirmar el aviso.
3. **Propiedades → Alojamiento de sitios web estáticos:** activarlo con documento de índice `index.html` y documento de error `404.html`.
4. **Permisos → Política del bucket:** pegar la siguiente política:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Sid": "LecturaPublica",
       "Effect": "Allow",
       "Principal": "*",
       "Action": "s3:GetObject",
       "Resource": "arn:aws:s3:::iaw-actividad21-1b-gutierrez-mateo/*"
     }]
   }
   ```

   Nota: en el entorno AWS Academy el editor muestra un error de `access-analyzer:ValidatePolicy`. Es solo el validador; la política se guarda igualmente.

## 3. Primera subida (consola)

1. En **Objetos → Cargar**, arrastrar el *contenido* de `_site` (no la carpeta).
2. Abrir el punto de enlace del sitio web que aparece en *Propiedades*:

   `http://iaw-actividad21-1b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com`

3. Comprobar:
   - La portada.
   - Un post.
   - Una página interna.
   - Una URL inexistente, que debe mostrar la página 404 personalizada.
