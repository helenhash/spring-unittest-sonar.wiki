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

![image](https://gist.github.com/user-attachments/assets/2c5feff6-fc97-417e-806c-ca4594b9a6e1)
 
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

In builds Step, add ![image](https://gist.github.com/user-attachments/assets/3891fda8-e8ad-4810-8c97-cacbd2e64c03)

![image](https://gist.github.com/user-attachments/assets/26e3e42a-ccfa-4d7f-ad65-088293155ad9)

Now, build and see the result push to sonar report.

