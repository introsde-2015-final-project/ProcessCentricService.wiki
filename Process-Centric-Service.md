## Process Centric Service Endpoints

**PUT /centricprocess/setVerifyLifeStatus/{idPerson}**
<br/>https://ancient-lowlands-4805.herokuapp.com/centricprocess/setVerifyLifeStatus/1
* **Description** <br/>_It allows to update the value of the Life Status of a specific measure (sleep or weight) specified in the body of a specific person (id of the person in the URL). It returns back the value of both life status and goal associated to the measurement. Also, information which says if the goal is hit ("ok") or not. It gets also a motivational phrase and a pretty motivational picture._
* **Parameters**
 * idPerson - the id of the person you want to update the life status value
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 400, 204
* **Body** <br/>
```json
{
    "measureName": "weight",
    "measureValue": 90
}
```
* **Response** <br/>
```json
{
  "resultInformation": {
    "picture_url": "https://scontent.cdninstagram.com/hphotos-xpf1/t51.2885-15/s640x640/sh0.08/e35/12424726_507665139412571_476784950_n.jpg",
    "quote": "We unfortunately live in a corporate world where group decision making is made to avoid failure rather than to achieve success."
  },
  "comparisonInformation": {
    "result": "ko",
    "measure": "weight",
    "goalValue": 95,
    "lifeStatusValue": 90
  },
  "updatedLifeStatus": {
    "measureType": "weight",
    "measureValueUpdated": 90
  }
}
```

<br/><br/>
**PUT /centricprocess/updatePersonGoal/{idPerson}**
<br/>https://ancient-lowlands-4805.herokuapp.com/centricprocess/updatePersonGoal/1
* **Description** <br/>_It allows to update the value of the goal of a specific measure (sleep or weight) specified in the body of a specific person (id of the person in the URL). It returns back the new updated goal information._
* **Parameters**
 * idPerson - the id of the person you want to update the goal value
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 400
* **Body** <br/>
```json
{
"measureName": "weight",
"goalValue": 76
}
```
* **Response** <br/>
```json
{
  "measureName": "weight",
  "goalValue": 76
}
```