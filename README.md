# Data to Slide

![PHP](https://img.shields.io/badge/PHP-7.0%2B-777BB4?logo=php&logoColor=white)
![Google Slides API](https://img.shields.io/badge/Google%20Slides-API-4285F4?logo=googleslides&logoColor=white)
![Google Drive API](https://img.shields.io/badge/Google%20Drive-API-4285F4?logo=googledrive&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-google%2Fapiclient%202.0-885630?logo=composer&logoColor=white)

[English](README.md) | [Español](README.es.md)

> **Note:** This project was created as a technical challenge for a job application.

PHP script that clones a Google Slides template in Google Drive, replaces text and image placeholders with data, and returns the URL of the generated presentation.

Based on the official [Google Slides PHP Quickstart](https://developers.google.com/slides/quickstart/php).

## Requirements

- PHP 7.0+ (uses `\Throwable` in `index.php`; `google/apiclient` 2.0 supports PHP 5.4+)
- [Composer](https://getcomposer.org/)
- A Google Cloud project with the following APIs enabled:
  - Google Slides API
  - Google Drive API

## Installation

1. Install dependencies with Composer:

```bash
composer install
```

*(Alternatively, `composer require google/apiclient:^2.0` - `composer.json` locks `google/apiclient` at `2.0`.)*

2. Create OAuth 2.0 credentials in Google Cloud Console (`APIs & Services > Credentials > Create Credentials > OAuth client ID`), download the JSON file, and save it as:

```text
credentials/client_secret.json
```

3. Authorize the application locally by running `auth.php` from the project root:

```bash
php auth.php
```

4. Open the generated URL in your browser, grant the requested permissions (Google Slides and Google Drive), and paste the verification code back into the terminal. This generates `credentials/token.json`.

## Usage

1. Upload the base PowerPoint templates from the `documents/` folder (`Template_1.pptx` and `Template_2.pptx`) to your Google Drive.
2. Open each uploaded file in Google Slides and save it as a native Google Slides presentation (`File > Save as Google Slides`), keeping the exact names `Template_1` and `Template_2`.
3. Ensure all image URLs used in `index.php` are publicly accessible (required by the Google Slides API `replaceAllShapesWithImage` request).
4. Send a `POST` request to `index.php` with the `template` parameter (`1` or `2`):

```bash
curl -X POST http://localhost/google_slides/index.php -d "template=1"
```

### Response

On success, returns HTTP `200` with JSON containing the Google Slides edit URL:

```json
{
  "status": 200,
  "msg": "https://docs.google.com/presentation/d/<presentationId>/edit"
}
```

On error, returns HTTP `400` with JSON containing the error message and logs details to `error.log`:

```json
{
  "status": 400,
  "error": "Template presentation not found"
}
```
