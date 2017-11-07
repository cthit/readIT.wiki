## Endpoints

### GET, /courses
Returns a list of available courses.
#### Response
```
STATUS: 200 OK
Content-Type: application/json

{
  "courses": [
    {
      "id": integer,
      "code": string,
      "name": string,
      "description": string,
      "course_page": string,
      "type": string,
      "periods": [
                   string,
                   ...
                 ],
      "blocks": [
                  string,
                  ...
                ]
    },
    ...
  ]
}
```

### POST, /courses/
Creates a new course.
#### Request
```
{
  "code": string,
  "name": string,
  "description": string,
  "course_page": string,
  "type": string,
  "periods": [
               string,
               ...
             ],
  "blocks": [
              string,
              ...
            ]
}
```
#### Response
```
STATUS: 201 CREATED
Content-Type: application/json

{
  "id": integer,
  "code": string,
  "name": string,
  "description": string,
  "course_page": string,
  "type": string,
  "periods": [
               string,
               ...
             ],
  "blocks": [
              string,
              ...
            ]
}
```