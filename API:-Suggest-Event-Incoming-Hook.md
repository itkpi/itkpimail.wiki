[[Back to API list|API]]

If you want to automate suggesting events to our digest, you can use **incoming hook**.

Contact admin to get the **key**. It looks like b235ac2018fcd39197c75a58bad315cf. After that you can start suggesting events using this API.

***

#### POST `http://it.kpi.pp.ua/hooks/incoming/<KEY>`

| Key           | Value                     | Required |
| ------------- | ------------------------- | -------- |
| title         |                           | +        |
| agenda        | Can contain HTML tags     | +        |
| social        | Can contain HTML tags     | +        |
| image_url     | URL                       | +        |
| level         | TRAINEE/JUNIOR/MIDDLE     | +        |
| place         |                           | -        |
| when          | Date in format YYYY-MM-DD | +        |
| when_time     | Time in format HH:mm      | -        |
| when_end      | Date in format YYYY-MM-DD | -        |
| when_end_time | Time in format HH:mm      | -        |
| registration  | URL                       | -        |

**Response**

| Key           | Value                            |
| ------------- | -------------------------------- |
| status        | Operation status                 |
| error         | Error description (if happened)  |

#### Example

**Request**

    {
        "title": "Event title",
        "agenda": "<h1>Agenda</h1><ul><li>item 1</li><li>item 2</li></ul>",
        "social": "social information",
        "level": "MIDDLE",
        "when": "2015-09-01",
        "when_time": "20:00",
        "image_url": "http://example.com/1.png"
    }

**Response**

    {"status": "ok"}
