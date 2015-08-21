[[Back to API list|API]]

To retrieve events list you can use API that returns JSON.

#### GET `http://it.kpi.pp.ua/events/events.json`

| Key           | Value                     | Required |
| ------------- | ------------------------- | -------- |
| start         | Unix timestamp            | +        |
| end           | Unix timestamp            | +        |

**Response**

| Key           | Value                     |
| ------------- | ------------------------- |
| id            | unique identifier         |
| title         | Unix timestamp            |
| when          | Date YYYY-MM-DD           |
| when_time     | Time HH:mm                |
| when_end      | Date YYYY-MM-DD           |
| when_end_time | Time HH:mm                |
| registration  | URL                       |

#### Example

**Request**

    GET http://it.kpi.pp.ua/events/events.json?start=1440892800&end=1444521600

**Response**

    {"events": [{"registration": "https://docs.google.com/forms/d/1yw1hSofQWM6-AG9EcjCQ-qqmqQeJgkOiZ0gzf5qAWOU/viewform?c=0&w=1", "start_time": "19:00:00", "start": "2015-09-10", "id": 142, "end": null, "title": "Symfony Friday", "end_time": null}]}