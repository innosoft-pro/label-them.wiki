# Request 
    GET /api/v1/assignments?sort=id&limit=10
    Host: https://toloka.yandex.ru
    Authorization: OAuth <OAuth-token>

### Request Example
https://toloka.yandex.ru/api/v1/assignments?pool_id=23086&sort=id&limit=10

# Response Structure

### items
List of completed task in the pool.

### tasks
List of input values for tasks in the pool uploaded as .tsv in Toloka pool editor.

### solutions
List of solutions provided by Toloka users.

### result
JSON which contains list of **dataEntites** - labelled polygons with parameters for a particular task.  

**jsonPoints** - coordinates for each point of the polygon.

**jsonParams** - parameters of the polygon.

# Response Example

    {
      "items": [
        {
          "id": "0926dd3c-aeed-4cfa-afaf-d6531a0a6870",
          "task_suite_id": "6edc8aaa-9bf7-4071-8281-97e9c8c12288",
          "pool_id": "23086",
          "user_id": "7f5415f14bef23dfc9228eae06e5ad72",
          "status": "ACCEPTED",
          "reward": 0,
          "tasks": [
            {
              "id": "8408d1bf-8b89-434b-9996-2075e33bf847",
              "input_values": {
                "image_rel": "/LT-Data/St. Petersburg.jpg",
                "json_params": "{"classes":["class 0","class 1","class 2","class N"],"parameters":[{"type": "boolean","name": "is occluded"},{"type": "string","name": "phone number","prefix": "+7"},{"type": "select","name": "select an option","options":["option 1 name","option 2 name","option N name"]},{"type": "select","name": "select an option of another kind","options":["option B-1 name","option B-2 name","option B-N name"]}]}"
              },
              "known_solutions": [
                {
                  "output_values": {
                    "result": "true"
                  },
                  "correctness_weight": 1
                }
              ]
            }
          ],
          "solutions": [
            {
              "output_values": {
                "result": "{"dataEntities":[{"jsonPoints":[{"x":628,"y":400,"isFirst":true},{"x":788,"y":314,"isFirst":false},{"x":849,"y":456,"isFirst":false},{"x":965,"y":697,"isFirst":false},{"x":717,"y":774,"isFirst":false},{"x":583,"y":706,"isFirst":false},{"x":520,"y":540,"isFirst":false},{"x":577,"y":376,"isFirst":false}],"jsonParams":{}},{"jsonPoints":[{"x":373,"y":194,"isFirst":true},{"x":605,"y":316,"isFirst":false},{"x":734,"y":402,"isFirst":false},{"x":629,"y":487,"isFirst":false},{"x":327,"y":436,"isFirst":false},{"x":205,"y":238,"isFirst":false},{"x":249,"y":151,"isFirst":false}],"jsonParams":{}},{"jsonPoints":[{"x":665,"y":275,"isFirst":true},{"x":786,"y":299,"isFirst":false},{"x":752,"y":340,"isFirst":false},{"x":693,"y":493,"isFirst":false},{"x":616,"y":476,"isFirst":false},{"x":543,"y":450,"isFirst":false}],"jsonParams":{}}]}"
              }
            }
          ],
          "mixed": false,
          "created": "2017-04-30T19:26:30.116",
          "submitted": "2017-04-30T19:26:44.438",
          "accepted": "2017-04-30T19:26:44.438"
        }
	    ],
	    "has_more": false
    }