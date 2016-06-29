###Localization

####Select the response language

Determine the language of the response by adding the header `Content-Language` to the request.

By default it is `Content-Language: en`. *(this alwos apply if the header is missed).*


The response will alos contain the `Content-Language: en` header.


Supported languages must be added to the `supported_languages` in `config/app.php` as follow:

```php
    'supported_languages' => [
        'en' => 'English',
        'ar' => 'Arabic',
        'fr' => 'French',
        'ru' => 'Russian',
    ],

```