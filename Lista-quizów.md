Lista quizów powinna zawierać tytuły wszystkich quizów dodanych przez danego (aktualnie zalogowanego) użytkownika. Wyświetlana lista powinna mieć postać:
<br/>| Tytuł quizu | Liczba pytań | Data dodania|<br/>
**Endpoint**: /api/quiz/list<br/>
**Metoda**: GET<br/>
**Request**: 
```
Pusty request
```
**Response**: Status 200
```
{
  "quizes": [
    {
      "id": id_quizu_1,
      "title": "Tytuł quizu 1",
      "questions_number": "10",
      "created_at": "Data dodania"
    },
    {
      "id": id_quizu_2,
      "title": "Tytuł quizu 2",
      "questions_number": "8",
      "created_at": "30-12-2023"
    },
    {
      "id": id_quizu_3,
      "title": "Tytuł quizu 3",
      "questions_number": "5",
      "created_at": "30-12-2023"
    }
  ]
}
```
**Uwaga** W nagłówku zapytania należy podać Bearer token, uzyskany przy logowaniu bez tego próba odpytania wątku skończy się błędem autoryzacji
```
Authorization: Bearer {token}
```
