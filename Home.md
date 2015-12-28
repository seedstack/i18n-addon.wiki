## Swagger API

```
swagger: '2.0'
info:
  title: I18n API
  description: API allowing to manage your application translations.
  version: 2.0.0
host: localhost
basePath: /seed-i18n
produces:
  - application/json
paths:
  /locales:
    get:
      description: The locales for which the application is translated.
      tags:
        - Locales
      responses:
        '200':
          description: An array of locales
          schema:
            type: array
            items:
              $ref: '#/definitions/Locale'
    post:
      summary: Add a new locale to the application.
      responses:
        '201':
          description: Locale created
        '409':
          description: Locale already exists
  '/locales/{code}':
    get:
      description: The locales informations
      parameters:
        - name: code
          in: path
          description: locale code.
          required: true
          type: string
      tags:
        - Locales
      responses:
        '200':
          description: A locale
          schema:
              $ref: '#/definitions/Locale'
        '404':
          description: Locale not found
    delete:
      description: Remove the locale
      parameters:
        - name: code
          in: path
          description: Locales code.
          required: true
          type: string
      responses:
        '204':
          description: Locale deleted
        '404':
          description: Locale not found
  '/locales/{code}/translations':
    get:
      description: List the given locales translations.
      parameters:
        - name: code
          in: path
          description: locale code.
          required: true
          type: string
        - name: status
          in: query
          description: Status of the translation. It can be missing, outdated or approximate. 
          type: string
        - name: search
          in: query
          type: string
          description: A criteria to search translations by key name
      tags:
        - Translation
      responses:
        '200':
          description: An array of translations
          schema:
            type: array
            items:
              $ref: '#/definitions/Translation'
        '404':
          description: Locale not found
  '/locales/{code}/translations/{key}':
    put:
      description: 'Updates the translation for the given locale.'
      parameters:
        - name: code
          in: path
          description: locale code.
          required: true
          type: string
        - name: key
          in: path
          description: Translation key.
          required: true
          type: string
      tags:
        - Translation
      responses:
        '200':
          description: Translation updated
          schema:
              $ref: '#/definitions/Translation'
        '404':
          description: Locale or key not found
  '/keys':
    get:
      description: 'Returns all the keys.'
      parameters:
        - name: search
          in: query
          type: string
          description: A criteria to search translations by key name
      tags:
        - Key
      responses:
        '200':
          description: An array of keys
          schema:
            type: array
            items:
              $ref: '#/definitions/Key'
    post:
      description: 'Creates a new key.'
      parameters:
        - name: key
          in: body
          description: key to create
          required: true
          schema:
            $ref: '#/definitions/Key'
      tags:
        - Key
      responses:
        '201':
          description: Key created
  '/keys/{id}':
    get:
      description: 'Returns a key based on its ID.'
      parameters:
        - name: id
          in: path
          description: key ID.
          required: true
          type: string
      tags:
        - Key
      responses:
        '200':
          description: Key
          schema:
              $ref: '#/definitions/Key'
        '404':
          description: Key not found
    delete:
      description: 'Deletes a key based on its ID.'
      parameters:
        - name: id
          in: path
          description: key ID.
          required: true
          type: string
      tags:
        - Key
      responses:
        '204':
          description: Key deleted
          schema:
              $ref: '#/definitions/Key'
        '404':
          description: Key not found
              
  '/keys/{id}/translations/{locale}':
    put:
      description: 'Updates the translation for the given locale.'
      parameters:
        - name: id
          in: path
          description: key ID.
          required: true
          type: string
        - name: locale
          in: path
          description: locale code.
          required: true
          type: string
      tags:
        - Translation
      responses:
        '201':
          description: Translation updated
          schema:
              $ref: '#/definitions/Translation'
        '404':
          description: Key or locale not found
definitions:
  Locale:
    type: object
    properties:
      code:
        type: string
        description: Locale code
      name:
        type: string
        description: The locale in name in the given locale.
      english-name:
        type: string
        description: The locale name in English.
      _links:
        type: object
        properties:
          all:
            type: string
            description: The URI to access the locale's translations
          missing:
            type: string
          outdated:
            type: string
          approximate:
            type: string
  Translation:
    type: object
    properties:
      key:
        type: string
        description: The translation's key name
      translation:
        type: string
        description: The translation in the given locale.
      default-translation:
        type: string
        description: The translation in the default locale.
      description:
        type: string
        description: The key's description.
      approximate:
        type: boolean
        description: Indicates whether the translation in the given locale is approximate.
      outdated:
        type: boolean
        description: Indicates whether the translation in the given locale is outdated.
  Key:
    type: object
    properties:
      id:
        type: string
        description: The key name
      description:
        type: string
        description: The key description
      _links:
        type: object
        properties:
          default-translation:
            type: string
            description: The default translation
          translation:
            type: string
            description: The translation in a given locale
```
