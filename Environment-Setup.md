Before diving into the diary-api you should setup your environment as explained in this section of the tutorial.

#### Using the terminal

You will need to use the terminal in this tutorial. To open a terminal in Windows, type cmd into the search box and open cmd.exe. Alternatively, if you wish to open a terminal at a particular folder, hold shift whilst right clicking the folder and then click open command window here.

#### Install Node.js
Node.js is a JavaScript runtime that ships with the package manager npm, which we will be using to install JavaScript dependencies. You can install Node.js from https://nodejs.org/download/. Once Node.js is installed you should be able to access node and npm from the terminal:

```bash
C:\Users\user>node -h
Usage: node [options] [ -e script | script.js ] [arguments]
...
```

```bash
C:\Users\user>npm
Usage: npm <command>
...
```
#### Install GitHub Desktop
git is used by the JavaScript package manager to automatically grab code from GitHub, we will also be using git to clone the tutorial repository. You can download GitHub Desktop from https://desktop.github.com/. If you are using Windows, once installed you will need to add git.exe to your path. If using a Mac skip to testing if the git shell works below.

git.exe is located on the following path: C:\Users\{user name}\AppData\Local\GitHub\PortableGit_{random chars}\cmd This path differs based on your user name and the name of the PortableGit folder.

1. Search for environment variables using the system search
2. Click _Edit the system environment variables_
3. Under _System Varaibles_, double click _Path_.
4. Append the git.exe path to _Variable value_. Make sure to add a semi colon before the git.exe path.

You should now be able to run the git shell from the command line:

```bash
C:\Users\user\Documents\GitHub>git
usage: git [--version] [--help] [-C <path>] [-c name=value]
...
```

#### Clone project
Now that git is installed clone the daily-habits repository using GitHub for Windows, or the terminal:

```bash
C:\Users\user\Documents\GitHub>git clone https://github.com/UoA-CompSci/daily-habits.git
```

Navigate to the daily-habits folder.

```bash
C:\Users\user\Documents\GitHub>cd daily-habits
```

Fetch all branches.

```bash
C:\Users\user\Documents\GitHub>git fetch --all
```

Checkout step 0.

```bash
C:\Users\user\Documents\GitHub>git checkout -f 0
```

#### Install WebStorm
Throughout this tutorial we will be using [WebStorm](https://www.jetbrains.com/webstorm/), a JavaScript IDE because it enables you to run and debug web applications easily. It is free for students; to get your student licence visit this page https://www.jetbrains.com/student/. To download WebStorm visit this page https://www.jetbrains.com/webstorm/.

Once you have downloaded and installed WebStorm, you will need to install the Jetbrains IDE Support plugin for Google Chrome. Install it from [here](https://chrome.google.com/webstore/detail/jetbrains-ide-support/hmhgeddbohgjknpmjagkdomcpobmllji?hl=en).

#### Open and configure project in WebStorm.
To open the project in WebStorm, click File -> Open and open the root folder of your project, in this case daily-habits.

We now need to download the projects dependencies using the package manager npm. To do so, open a terminal in the root of the project directory; this can be done in WebStorm by hovering over the button in the bottom corner of the screen and clicking terminal. The terminal window will now pop up.

![Webstorm terminal](https://raw.githubusercontent.com/jdddog/daily-habits/tutorial/tutorial/webstorm-terminal.png)

The dependencies for the project are specified in the file bower.json and the development specific dependencies are specified in package.json. To install the JavaScript dependencies run the following command:

```bash
C:\Users\user\Documents\GitHub\daily-habits>npm install
```

To test that everything is working, right click `app/index.html` and click `Run index.html`. 

![Debug](https://raw.githubusercontent.com/jdddog/daily-habits/tutorial/tutorial/webstorm-debug.png)

This should open a web page in Google Chrome displaying the following:

![Index](https://raw.githubusercontent.com/jdddog/daily-habits/tutorial/tutorial/webstorm-index-html.png)

If the following error pops up:

![Port error](https://raw.githubusercontent.com/jdddog/daily-habits/tutorial/tutorial/port-error.png)

Open Google Chrome, right click the JetBrains IDE Support plugin icon, click options and make sure the port is set to the same value as in the error message. Click apply.

![Port error](https://raw.githubusercontent.com/jdddog/daily-habits/tutorial/tutorial/port-settings.png)

#### Summary
Now that your development environment is setup you can move onto [getting your diary-api token](Getting your API Token).