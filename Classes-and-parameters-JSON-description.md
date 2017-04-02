Sets of classes and parameters of objects labelled on an image is customizable.

While configuring the job, user of the system should should modify the JSON file with classes and parameters of objects labelled on images, in order to specify those classes and parameters he/she is interested in.

The structure of that JSON file is described below.

    {
      "general-classes-name": "Objects",

      "classes":
      [
        "class00",
        "class01",
        "class02",
        "class0N"
      ],
    
      "parameters":
      [
        {
          "type": "checkbox", 
          "name": "is occluded"
        },
        
        {
          "type": "input-group",
          "name": "phone number",
          "placeholder": "+7"
        },
        
        {
          "type": "dropdown-menu", 
          "name": "menu1", 
          "menu-items": 
          [
            "item1name",
            "item2name",
            "itemNname"
          ]
        }
      ]
    }