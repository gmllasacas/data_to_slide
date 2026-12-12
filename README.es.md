# Data to Slide

![PHP](https://img.shields.io/badge/PHP-7.0%2B-777BB4?logo=php&logoColor=white)
![Google Slides API](https://img.shields.io/badge/Google%20Slides-API-4285F4?logo=googleslides&logoColor=white)
![Google Drive API](https://img.shields.io/badge/Google%20Drive-API-4285F4?logo=googledrive&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-google%2Fapiclient%202.0-885630?logo=composer&logoColor=white)

[English](README.md) | [Español](README.es.md)

> **Nota:** Este proyecto fue creado como un reto técnico para una postulación laboral.

Script en PHP que crea copias de una plantilla en Google Drive, reemplaza los marcadores de texto e imágenes por datos y retorna la URL de la presentación de Google Slides generada.

Basado en la [guía rápida de Google Slides para PHP](https://developers.google.com/slides/quickstart/php).

## Requerimientos

- PHP 7.0+ (`index.php` utiliza `\Throwable`; `google/apiclient` 2.0 soporta PHP 5.4+)
- [Composer](https://getcomposer.org/)
- Un proyecto en Google Cloud con las siguientes APIs habilitadas:
  - Google Slides API
  - Google Drive API

## Instalación

1. Instalar las dependencias con Composer:

```bash
composer install
```

*(Alternativamente, `composer require google/apiclient:^2.0` - `composer.json` fija `google/apiclient` en `2.0`.)*

2. Obtener las credenciales OAuth 2.0 desde Google Cloud Console (`APIs & Services > Credentials > Create Credentials > OAuth client ID`), descargar el archivo JSON y guardarlo en:

```text
credentials/client_secret.json
```

3. Para la primera ejecución, autorizar la aplicación de forma manual ejecutando `auth.php` desde la raíz del proyecto:

```bash
php auth.php
```

4. Abrir la URL generada en el navegador, otorgar los permisos solicitados (Google Slides y Google Drive) y pegar el código de verificación en la consola. Esto generará el archivo `credentials/token.json`.

## Uso

1. Subir las plantillas base de la carpeta `documents/` (`Template_1.pptx` y `Template_2.pptx`) a Google Drive.
2. Abrir cada archivo en Google Slides y guardarlo como presentación nativa de Google Slides (`Archivo > Guardar como presentación de Google`), manteniendo los nombres exactos `Template_1` y `Template_2`.
3. Asegurarse de que las URLs de las imágenes utilizadas en `index.php` tengan acceso público (requerido por `replaceAllShapesWithImage` de la API de Google Slides).
4. Enviar una petición `POST` a `index.php` con el parámetro `template` (`1` o `2`):

```bash
curl -X POST http://localhost/google_slides/index.php -d "template=1"
```

### Respuesta

En caso de éxito, retorna HTTP `200` con un JSON que incluye la URL de edición en Google Slides:

```json
{
  "status": 200,
  "msg": "https://docs.google.com/presentation/d/<presentationId>/edit"
}
```

En caso de error, retorna HTTP `400` con el detalle del error y registra la excepción en `error.log`:

```json
{
  "status": 400,
  "error": "Template presentation not found"
}
```
