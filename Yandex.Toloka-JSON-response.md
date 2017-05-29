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

**points** - coordinates for each point of the polygon.

**parameters** - parameters of the polygon.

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
                "result": "{"dataEntities":[{"points":[{"x":253,"y":224},{"x":426,"y":175},{"x":549,"y":272},{"x":241,"y":356},{"x":188,"y":338},{"x":119,"y":194},{"x":136,"y":155},{"x":208,"y":147},{"x":288,"y":128},{"x":297,"y":148}],"parameters":{}},{"points":[{"x":541,"y":285},{"x":716,"y":159},{"x":846,"y":221},{"x":921,"y":360},{"x":817,"y":416},{"x":580,"y":472},{"x":414,"y":454},{"x":375,"y":208},{"x":416,"y":114},{"x":471,"y":133},{"x":502,"y":188},{"x":506,"y":247}],"parameters":{"class":"class 1","is occluded":true}},{"points":[{"x":104,"y":123},{"x":223,"y":69},{"x":309,"y":83},{"x":271,"y":263},{"x":201,"y":295},{"x":120,"y":262},{"x":35,"y":161},{"x":32,"y":138},{"x":75,"y":59}],"parameters":{"is occluded":true,"select an option of another kind":"option B-2 name"}}]}"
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