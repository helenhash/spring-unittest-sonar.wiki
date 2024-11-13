### Prerequisite: 
- Sonar and Jenkins server 
    - Sonar Setup, Ref [Install Sonar in Docker](https://gist.github.com/helenhash/a24ed2e49bf3809e0bd1309f143d49dd#install-via-docker)
    - Jenkins Setup Ref [Jenkins Setup](https://gist.github.com/helenhash/b08d663cfd18b41f31cf7575f9454470)
    - Note: For testing, add Sonar server to same network with Jenkins/Gitlab to connect and push result `docker network connect gle_network sonarqube`

### Setup

#### Pre

On SonarQube,

- Generating Token in SonarQube (My Account -> Security) -> Copy it
- Create Sonar Project (With Manual 

On Jenkins, 

- Setup Sonar Project and get project key, ...

![image](https://github.com/user-attachments/assets/15893c66-5c93-4261-9db3-d6fe8186f214)
 
#### Config

I introduce 2 ways to config jenkins job intergrate with SonarQube (push result to Sonar server) with Sonar Scanner

#1 Using Maven plugin in project
- Add plugin in Maven project
```xml
<plugin>
	<groupId>org.sonarsource.scanner.maven</groupId>
	<artifactId>sonar-maven-plugin</artifactId>
	<version>3.9.1</version>
</plugin>
```

- Analysic project by maven cmd in Build Step in Jenkins Job (with token info, project key from Sonar setup in above step)

```bash
mvn clean verify sonar:sonar 
-Dsonar.projectKey=Spring-Demo 
-Dsonar.projectName='Spring Demo' 
-Dsonar.host.url=http://localhost:9000 
-Dsonar.token=sqa_84c9c5355e5434f69545c61057b5eab328f289a3
```

**Note**: maven plugin (Sonar Scanner) depends on Java verion of project.

#2 Using Jenkins Plugin
- Manage Jenkins -> Plugins -> SonarQube Scanner
- Configure SonarQube in Jenkins:
    - Go to Manage Jenkins > Configure System.
    - Under the SonarQube servers section, add the server URL and authentication token for your SonarQube instance.
- Analysic project in SonarQube Scanner section

### Demo for FreeStyle Project (Using Sonar Scanner Plugin on Jenkins)

In builds Step, add ![image](https://github.com/user-attachments/assets/d26f641c-af44-43a8-9e5e-433a4d634b84)

![image](https://github.com/user-attachments/assets/992c60c7-6f6e-4294-88fd-1a8cfa426048)

Now, build and see the result push to sonar report.

