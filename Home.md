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
      questions: [
        {
          question: ['Рус слова', 'Кырг слова'], 
          value: null
        }
      ]
    }
  ]
}
```
---

* **Get Voted**

**Description:** Method return list with people who voted on 2 voting

**Endpoint:** /voted

**Method:** GET || Post - with First/Second/Third name's

**Parameters**: None

**Response sample:** 
```javascript
response: {
  data: [
    {
      people: [
        {

        }
      ]
    }
  ]
}
```
---

* **Send Results**

**Description:** Method send 5 parameters from test - returns 5 texts with desc

**Endpoint:** /results

**Method:** GET || POST

**Parameters**: None

**Response sample:** 
```javascript
response: {
  data: [
    {
      results: [
        {
          title: string,
          subtitle: string,
          body: string,
          question: string
        }
      ]
    }
  ]
}
```
---