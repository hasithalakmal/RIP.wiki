# RIP_Framework Rest API Description 
In hear you will have REST API details

## User Management

### User Registration Service
* End Point - http://localhost:8084/RIP_Framework/user
* HTTP Method - POST
* Sample Message Body - ` {`
  `"user_name": "lakmal",`
  `"password": "abc",`
  `"mobile": 717584227,`
  `"emial": "ghasithalakmal@gmail.com"`
`}`
* consumer content Type - Application/JSON
* Producer content Type - Application/JSON
* Sample Output -`{`
  `"serverUsed": "localhost/127.0.0.1:27017",`
  `"connectionId": 43,`
  `"n": 0,`
  `"syncMillis": 0,`
  `"writtenTo": null,`
  `"err": null,`
  `"ok": 1`
`}`


***

### User Update Service
* End Point - http://localhost:8084/RIP_Framework/user
* HTTP Method - PUT
* Sample Message Body - `{`
    `"user_name": "hasitha",`
    `"password": "abc",`
    `"mobile": 717584227,`
    `"adress" : "aaaaab",`
    `"emial": "ghasithalakmal@gmail.com"`
`}`
* consumer content Type - Application/JSON
* Producer content Type - Application/JSON
* Sample Output -`{`
  `"serverUsed": "localhost/127.0.0.1:27017",`
  `"connectionId": 44,`
  `"updatedExisting": true,`
  `"n": 1,`
  `"syncMillis": 0,`
  `"writtenTo": null,`
  `"err": null,`
  `"ok": 1`
`}`

***

### User Update Service
* End Point - http://localhost:8084/RIP_Framework/user
* HTTP Method - PUT
* Sample Message Body - `{`
    `"user_name": "hasitha",`
    `"password": "abc",`
    `"mobile": 717584227,`
    `"adress" : "aaaaab",`
    `"emial": "ghasithalakmal@gmail.com"`
`}`
* consumer content Type - Application/JSON
* Producer content Type - Application/JSON
* Sample Output -`{`
  `"serverUsed": "localhost/127.0.0.1:27017",`
  `"connectionId": 44,`
  `"updatedExisting": true,`
  `"n": 1,`
  `"syncMillis": 0,`
  `"writtenTo": null,`
  `"err": null,`
  `"ok": 1`
`}`

