Zalogowany użytkownik powinien mieć możliwość dodania nowego quizu. Quiz może się składać z dowolnej liczby pytań, a każde pytanie może mieć dowolną liczbę odpowiedzi. Dowolna może być również ilość odpowiedzi poprawnych (parametr ```is_correct```). Każde pytanie powinno mieć treść oraz może mieć dołączone zdjęcie. Przesyłanie zdjęć poprzez REST API jest złą praktyką dlatego też w requescie przekazywać będziemy jedynie link do zdjęcia (parametr ```image```).<br/>
*TODO: znaleźć sposób na przekazywanie zdjęć z aplikacji frontowej do chmury*<br/>
**Endpoint:** /api/quiz/add<br/>
**Metoda:** POST<br/>
**Request:**
```
{
  "title": "Tytuł quizu",
  "description": "Krótki opis",
  "questions": [
    {
      "image": "Link do obrazka 1",
      "content": "Treść pytania 1",
      "answers": [
        {"content": "Treść odpowiedzi", "is_correct": true},
        {"content": "Treść odpowiedzi", "is_correct": false},
        {"content": "Treść odpowiedzi", "is_correct": false},
        {"content": "Treść odpowiedzi", "is_correct": false}
      ]
    },
    {
      "image": "Link do obrazka 2",
      "content": "Treść pytania 2",
      "answers": [
        {"content": "Treść odpowiedzi", "is_correct": true},
        {"content": "Treść odpowiedzi", "is_correct": false},
        {"content": "Treść odpowiedzi", "is_correct": false},
        {"content": "Treść odpowiedzi", "is_correct": false}
      ]
    },
    {
      "image": "Link do obrazka 3",
      "content": "Treść pytania 3",
      "answers": [
        {"content": "Treść odpowiedzi", "is_correct": true},
        {"content": "Treść odpowiedzi", "is_correct": false},
        {"content": "Treść odpowiedzi", "is_correct": false},
        {"content": "Treść odpowiedzi", "is_correct": false}
      ]
    }
  ]
}
``` 
**Request:** Status 200
```
{
    "message": "Added Quize Successfully"
}
```
**Uwaga** W nagłówku zapytania należy podać Bearer token, uzyskany przy logowaniu bez tego próba odpytania wątku skończy się błędem autoryzacji
```
Authorization: Bearer {token}
```