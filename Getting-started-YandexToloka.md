
# Getting-Started with LabelThem on Yandex.Toloka

## Introduction

This guide will walk you through the process of setting up and running an instance of LabelThem on Yandex Toloka crowdsourcing platform.



## Create a requester account

We will start by creating an account in Toloka. If you already have an account please skip to [configuration](#deploying-labelthem-to-yandex-toloka)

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

9. If you click on preview, you should see something similar:
[![toloka_preview.png](https://s8.postimg.org/sljr2z98l/toloka_preview.png)](https://postimg.org/image/dcttp7fk1/)
Don't worry about empty blocks and absence of images - we will fix this later.

10. Click save at the bottom of the page

The next step is to [connect yandex disk to your project](#connect-yandex-disk)

### Connect Yandex Disk

The next step is to connect Yandex Disk where your data will be hosted.

1. Open "Profile" tab at the top of the page

2. Open "External Services Integration"

3. Click on "Connect Yandex Disk" (Need to add screenshots, I cannot do this since I have already connected). You will be taked to the confirmation window.

4. Click on "Add proxy" and fill in all necessary fields:

[![add_proxy.png](https://s12.postimg.org/leadhu799/add_proxy.png)](https://postimg.org/image/s4qur9uex/)

**Unique Name** will be used later in TSV generation, so take a note of it.

**Folder Name** - a folder with this name will be created on Yandex Disk. More specifically, this folder will be located at ```/Applications/Яндекс.Толока/Folder Name``` (```/Applications/Яндекс.Толока/LT-DataFolder``` in the example)

5. Click save and make sure that a folder with a given name was created on Yandex Disk

[![disk_folder.png](https://s17.postimg.org/an6b079xb/disk_folder.png)](https://postimg.org/image/6qsz47oxn/)

6. Upload your data to the newly created folder. Keep in mind that this folder **should not contain any subfolders**

The next step is to [add a new pool](#adding-a-pool)

### Adding a pool

1. Go to "Projects" tab

2. Select your project

3. Select "Add Pool":

[![add_pool.png](https://s7.postimg.org/nmkfz575n/add_pool.png)](https://postimg.org/image/3ryed0rxz/)

4. Here you can specify name and description for your pool and configure parameters. Key parameters are **price per task** and **time on a single task**. Leave "Training" and "Level Required" empty

[![pool_cong.png](https://s15.postimg.org/7lqp3vgor/pool_cong.png)](https://postimg.org/image/8b9hg8h87/)

5. Finally, configure Speed/Quality trade-off by dragging slider to the left (more speed) or to the right (more users)

6. Hit "Save" once you are satisfied with your settings

The next step is to [connect the data on Yandex Disk with newly created pool](#generating-a-tsv).

### Generating a TSV

TSV file is required to connect the data that you uploaded to the folder on Yandex Disk with the pool used by the task.

To generate a TSV file, we provide a script in Python (the script is tested with Python 2.7). To use the script, you need to specify the location of your data folder and the location of your JSON file with parameters. Note that each time you modify the data or modify the parameters, you will need to re-run the script and create a new pool.
