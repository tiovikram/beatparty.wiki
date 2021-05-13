## Developer Documentation

- How to obtain the source code.

The front-end and back-end source code are both contained within the same repository: https://github.com/v-subbiah/beatparty

- Directory structure layout.

The source code is within the /src/main folder which is divided into the interface, java, and resources subfolders.

The interface folder contains the source code for the front-end.

The java folder contains the source code for the back-end server. It is further subdivided into three sub-folders. The controller folder contains API definitions/logic, the dao folder contains classes to interact with databases, and the entity folder contains Java classes representing the basic objects our platform works with (i.e. Song.java). The java folder also contains a BeatpartyappApplication.java class which serves as a basic entry point into the backend code.

The test code is contained within /src/test folder. The /src/test/java folder mirrors the structure of the /src/main/java folder. It contains unit tests for the back-end source code.

The resources folder contains configuration files, such as the application.properties used by SpringBoot to initialize the backend server.


- How to build the software.

- How to test the software.

- How to add new tests.

- How to build a release of the software.