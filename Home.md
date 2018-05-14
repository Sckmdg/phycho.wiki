# API Methods
---
* **Fetch Questions**

**Description:** Method return questions for selected test

**Endpoint:** /tests/:id

**Method:** GET

**Parameters**: id - selected test id

**Response sample:** 
```javascript
response: {
  data: [
    {
      id: number,
      questions: [
        {
          question: ['Рус слова', 'Кырг слова'], 
          value: null
        }
      ]
    },
  ]
}
```
---
