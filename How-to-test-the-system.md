##Configuring testing environment 

1. Open a directory, which contains LabelThem system source code in a terminal (command shell on Windows), and execute the following command: `npm install webdriverio`

2. Then execute `./node_modules/.bin/wdio config` command

    A question interface pops up. It will help to create the config easy and fast. If you are not sure what to answer follow this answers:

> Q: Where do you want to execute your tests?  
> A: On my local machine

> Q: Which framework do you want to use?  
> A: mocha

> Q: Shall I install the framework adapter for you?  
> A: Yes (just press enter)

> Q: Where are your test specs located?  
> A: ./test/specs/*/.js (just press enter)

> Q: Which reporter do you want to use?  
> A: dot (just press space and enter)

> Q: Shall I install the reporter library for you?  
> A: Yes (just press enter)

> Q: Do you want to add a service to your test setup?  
> A: none (just press enter, let’s skip this for simplicity)

> Q: Level of logging verbosity:  
> A: silent (just press enter)

> Q: In which directory should screenshots gets saved if a command fails?  
> A: `./errorShots/` (just press enter)

> Q: What is the base url?  
> A: http://localhost (just press enter)

3. Open `wdio.conf.js`

    On line 47 replace “firefox” with “chrome” 

4. Specify project folder name

    In the `test/` folder, in each js test file assign a string with the project folder name to the `projectFolderName` variable on line 2. (e.g. “git” or “label-them”)

5. Download selenium server

    [http://www.seleniumhq.org/download/](http://www.seleniumhq.org/download/)

6. Download chromedriver

    [https://sites.google.com/a/chromium.org/chromedriver/downloads](https://sites.google.com/a/chromium.org/chromedriver/downloads)
