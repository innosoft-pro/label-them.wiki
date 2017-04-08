Sets of classes and parameters of objects labelled on an image is customizable.

While configuring the job, user of the system should should modify the JSON file with classes and parameters of objects labelled on images, in order to specify those classes and parameters he/she is interested in.

The structure of that JSON file is described below.

    {
      "classes":
      [
        "class 0",
        "class 1",
        "class 2",
        "class N"
      ],
    
      "parameters":
      [
        {
          "type": "boolean",
          "name": "is occluded"
        },
    
        {
          "type": "string",
          "name": "phone number",
          "prefix": "+7"
        },
    
        {
          "type": "select",
          "name": "select an option",
          "options":
          [
            "option 1 name",
            "option 2 name",
            "option N name"
          ]
        }
      ]
    }