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

**Description:** Method return list with people who voted on 2 voting (presidents or parlaments)

**Endpoint:** /voted

**Method:** GET

**Parameters**: firstname, secondname, thirdname - strings (first two is required)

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

**Description:** Method send 5 parameters from test and some other info - returns 5 texts with desc

**Endpoint:** /results

**Method:** POST

**Parameters**: min 5 - extraversion, neuroticism, openness, consciousness, friendly - numbers. And maybe some other info(like gender, country and etc). This info saves as user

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