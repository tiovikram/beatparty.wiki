## Developer Documentation

### How to obtain the source code
---
The front-end and back-end source code are both contained within the same repository: `https://github.com/v-subbiah/beatparty`  
  
To clone a copy of the repository using git:  
1. Check that you have the latest version of `git` running.  
  `git --version`  
2. Clone the repository to your local machine.  
   2.1 Using HTTPS:  
      `git clone https://github.com/v-subbiah/beatparty.git`  
   2.2 Using SSH:  
      `git clone git@github.com:v-subbiah/beatparty.git`  
  
       ⚠️  Note: SSH keys for your local machine need to be setup on GitHub prior to cloning  
  
### Directory structure layout
---
#### Source Code
The source code is within the `/src/main` folder which is divided into subfolders for the front-end, back-end and back-end resources.
  
* Front End source code:*  
Under `src/main/`, the `interface/src` folder contains the Typescript front-end components with the CSS files for each component.  
The naming convention used for `.tsx` files and `.css` files is `<component-name>.tsx` and the corresponding CSS file as `<component-name.css>`  
  
* Back End source code:*  
Under `src/main`, the `java/com/beatparty/beatpartyapp` folder contains the source code for the back-end server.
  
It is further subdivided into three sub-folders.  
1. The `controller` folder contains API definitions/logic
2. The `dao` folder contains classes to interact with database
3. The `entity` folder contains Java classes representing the POJOs, such as `Song.java`
  
The folder also contains a `BeatpartyappApplication.java` class which serves as the Spring Framework target for running the back-end application.  
  
#### Test Files
The test code is contained within `/src/test` folder
The `src/test/java` folder mirrors the structure of the `src/main/java` folder
  
It contains unit tests for the back-end source code under `src/main/java/com/beatparty/beatpartyapp`  
  
#### Application Resources
The resources folder contains configuration files, such as the application.properties used by SpringBoot to store initialization properties of the backend server.  
  
### How to build the software.
---
  
### How to test the software.
---
  
### How to add new tests.
---
  
### How to build a release of the software.
---
