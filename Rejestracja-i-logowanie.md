## Rejestracja w aplikacji
**Endpoint:** /api/register<br/>
**Metoda:** POST<br/>
**Request:**
```
{
    "email": "adres@email.com",
    "password": "password"
}
```
**Response:** Status 200
```
{
    "message": "Registered Successfully"
}
```
## Logowanie w aplikacji
Do logowania (uwierzytelniania użytkownika) w aplikacji wykorzystywany jest JSON Web Token (JWT) https://pl.wikipedia.org/wiki/JSON_Web_Token. Po odpytaniu endpointu do logowania użytkownik otrzymuje token który umożliwia mu dostęp do pozostałych endpointów.<br/>
**Endpoint:** /api/login_check<br/>
**Metoda:** POST<br/>
**Request:**
```
{
    "username": "adres@email.com",
    "password": "password"
}
```
**Response:** Status 200
```
{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpYXQiOjE3MDM5NDE5OTMsImV4cCI6MTcwMzk0NTU5Mywicm9sZXMiOlsiUk9MRV9VU0VSIl0sInVzZXJuYW1lIjoibWRib3htYW5AZ21haWwuY29tIn0.fL8xN3H7JoS25nHaDW-QT5LO2-zBg30Xb6QNvxGzK37HbL7wN0g2wnc7rmI099q3nyan5njeo9pBs_5626bkuzWMc5LKTqHIVF7VahPpza5cN0OHp-2137-dP5mNh5YAdoXo_ZtMVyTeRm84bVHa-UZHYMCJebaoy2w15l8xW5LdWxxIKfF4TIGXgFoxbREy71goGBpm1mzLql2hlC4L6WeouJx478FwJV78GCueU9YWCHfRlasAMBBow_LPyH5wXq81kvI3GkwRMZCbHKLAI5OTA0JCML7HddQHYkdhfKw"}
```
**Uwaga!** Wartość parametru ```username``` jest dla każdego użytkownika taka dama jak email.