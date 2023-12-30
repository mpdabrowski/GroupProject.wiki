## Tworzenie nowego quizu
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