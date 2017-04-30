
# Getting-Started with LabelThem on Yandex.Toloka

## Introduction

This guide will walk you through the process of setting up and running an instance of LabelThem on Yandex Toloka crowdsourcing platform.



## Create a requester account

We will start by creating an account in Toloka.

There are two types of users in Yandex Toloka - Performers and Crowdsourcers. Performers are your labor forces responsible for completing the tasks and crowdsourcers are the ones who post the tasks. Since we want to host a task we will create a crowdsourcer account.

1. Go to [Yandex Toloka](https://toloka.yandex.com/) and click on "Crowdsourcers" at the top. **NOTE:** Yandex Toloka provides a sandbox version where you are able to test and verify your projects. We suggest you start there first and the transfer your project to the production environment. Link to [Yandex Toloka Sandbox](https://sandbox.toloka.yandex.com/).
2. Click on "Register". You can sign in if you already have a Yandex account, otherwise, click on "Create account" and complete the account registration process. After that you will be automatically taken to Toloka Sign-up page.   
3. On the Toloka sign-up page, select the account type that is relevant for you (either *individual* or *legal-entity*). **NOTE:** This choice cannot be edited later! It also defines the available ways of your account depositing.
4. Complete the rest of the fields and click "Next". You will be taken to the user-agreement. Read it through and accept.
5. Finally, you are ready to create your first application!


## Deploying LabelThem to Yandex Toloka

### Create and configure a new project in Yandex Toloka:

Now since you have an account on Toloka it is time to create the task and deploy LabelThem.

1. Click on "Create project":
[![new_prj.png](https://s9.postimg.org/sxozsj6cf/new_prj.png)](https://postimg.org/image/8qbk088uz/)
2. In the template selection view, scroll to the bottom and select Blank:
[![blank_prj.png](https://s22.postimg.org/hytu6nfqp/blank_prj.png)](https://postimg.org/image/6z8mv1pbh/)
3. Select a name for you project and add a description. **HINT:** Try adding a short guideline to make your project more user-friendly
4. Now, scroll down to the "SPECIFICATIONS" section and click on the angular brackets icon:
[![brackets.png](https://s10.postimg.org/q966j9c49/brackets.png)](https://postimg.org/image/cfhtu7jit/)
5. Paste the following code into "Input Data" field:
```javascript
{
  "image_rel": {
    "type": "string",
    "required": true
  },
  "json_params": {
    "type": "string",
    "required": true
  }
}
```

6. Paste the following code into "Output Data" field:
```javascript
{
  "result": {
    "type": "string",
    "required": true
  }
}
```


7. Scroll to the ```Task Interface``` section. Replace the contents of ```html``` field with the contents of ```main.html``` file located in ```PROJECT_ROOT\front``` folder:

**NOTE:** We assume that you have already gone through the process of building the application. If you have not, please refer to this guide first.

[![html.png](https://s28.postimg.org/6kbz4q7wt/html.png)](https://postimg.org/image/agpb0psw9/)

8. Similarly, replace the contents of ```js``` field with the contents of ```app.js``` file located in ```PROJECT_ROOT\build``` folder and the contents of ```css``` field with the contents of ```concat.min.css``` located in ```PROJECT_ROOT\build\css``` folder

9. Click save at the bottom of the page
