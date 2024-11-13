### Problem

* Peer/Cross review cannot detect all code issues or convention
* Improve code quality
* Need a tool to scan code automatically
* Need to analyzes source code, and provides reports for the code quality of your project

### SonarQube vs SonarCloud vs SonarLint

**SonarQube** is a central server that processes full analyses (triggered by the various SonarQube Scanners). For this, it analyzes all the source lines of your project on a regular basis.

(on premis) -> on premise software vs cloud

**SonarCloud** "is a cloud-based code analysis service designed to detect coding issues"

https://docs.sonarsource.com/sonarcloud/

**SonarLint** lives only in the IDE (IntelliJ, Eclipse and Visual Studio). Its purpose is to give instantaneous feedback as you type your code. For this, it concentrates on what code you are adding or updating.

SonarLint has a set of default parsing rules. SonarQube also, but allows create new rules and associate them to each language.

![image](https://github.com/user-attachments/assets/d332f908-e5dd-47af-adb4-b3faab46d183)

### Install SonarQube on local 

Using SonarQube Community Edition

#### Install on machine

* [Download](https://www.sonarqube.org/downloads/) the SonarQube **Community** Edition. unzip it, let's say in C:\sonarqube 
* Run `StartSonar.bat`
* SonarQube database: embedded H2 database is used by default. but in prod use, create external database (Oracle, PostgreSQL, SQL Server)
* If your instance fails to start, check your [logs](https://docs.sonarqube.org/latest/setup/troubleshooting/) to find the cause.
* Log in to http://localhost:9000/ with System Administrator credentials (login=admin, password=admin).

For more details, go to https://docs.sonarsource.com/sonarqube/latest/setup-and-upgrade/install-the-server/introduction/

#### Install via Docker 

https://docs.sonarsource.com/sonarqube/latest/setup-and-upgrade/install-the-server/installing-sonarqube-from-docker/

```docker-compose
version: '3'

services:
  sonarqube:
    image: sonarqube:latest
    container_name: sonarqube
    ports:
      - "9000:9000"
    environment:
      - SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true
    volumes:
      - sonarqube_conf:/opt/sonarqube/conf
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_logs:/opt/sonarqube/logs
      - sonarqube_extensions:/opt/sonarqube/extensions

volumes:
  sonarqube_conf:
  sonarqube_data:
  sonarqube_logs:
  sonarqube_extensions:
```
### Before continueing 

* SonarScanner: command-line tool used to analyze source code -> send result to Sonar server
* Notice about compatibility between the SonarScanner and SonarQube versions
* SonarScanner for Maven 3.9.1 and newer: Compatible with Java 11 and later versions (up to Java 17 and beyond).
* SonarQube 10.x: Analysis from Java 8 - 21 
* SonarQube Server JDK: SonarQube 10.x requires Java 11 or Java 17

### Config Sonar with Spring boot 

* Add plugin in Maven project

```xml
<plugin>
	<groupId>org.sonarsource.scanner.maven</groupId>
	<artifactId>sonar-maven-plugin</artifactId>
	<version>3.9.1</version>
</plugin>
```

* Generating Token in SonarQube
![image](https://github.com/user-attachments/assets/52056aef-d59d-49a3-97c9-5e2e87a4ccd6)

* Create Sonar Project

* Analyzing 
Run sonar from your local and push result to SonarQube (based on project key and generated token)

```shell
mvn clean verify sonar:sonar 
-Dsonar.projectKey=Spring-Demo 
-Dsonar.projectName='Spring Demo' 
-Dsonar.host.url=http://localhost:9000 
-Dsonar.token=sqa_84c9c5355e5434f69545c61057b5eab328f289a3
```

* Branch Analyzing 

(Branch analysis is available starting in Developer Edition)

https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/branch-analysis/setting-up-the-branch-analysis/

```shell
mvn clean verify sonar:sonar 
-Dsonar.projectKey=Spring-Demo 
-Dsonar.projectName='Spring Demo' 
-Dsonar.host.url=http://localhost:9000 
-Dsonar.token=sqa_84c9c5355e5434f69545c61057b5eab328f289a3 
-Dsonar.branch.name='develop'
```

**We can install plugin on SonarQube Community edition**

> Dowload jar file

https://github.com/mc1arke/sonarqube-community-branch-plugin

> Add plugin in docker

`docker cp D:/Tech/sonar/plugins/sonarqube-community-branch-plugin-1.21.0.jar sonarqube:/opt/sonarqube/extensions/plugins/`

Or Mount volumn

`docker run -d --name sonarqube -p 59000:9000 -v D:/Tech/sonar/plugins:/opt/sonarqube/extensions/plugins sonarqube:latest`

* More sonar properties

https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/analysis-parameters/

### Install SonarLint intellij plugin

To install this plugin in your IntelliJ IDE:
Go to File > Settings > Plugins

<img src="https://github.com/user-attachments/assets/db149d33-a9d2-4ec6-8a04-4a1643a67b09" width="600"/>

### Code Coverage on Intelij

https://www.jetbrains.com/help/idea/code-coverage.html#run_with_coverage

### Code Coverage Report with SonarQube and JaCoCo

* Add Jacoco Plugin

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.4</version>
  <executions>
    <execution>
      <goals>
        <goal>prepare-agent</goal>
      </goals>
    </execution>
    <execution>
      <id>report</id>
      <phase>prepare-package</phase>
      <goals>
        <goal>report</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```
* Run unit test (with `mvn package` no skip test)
You can find test report detail in /target folder (/site/jacoco/index.html)

* Push Coverage report to SonarQube

**1st way**: config directly in pom.xml - figure out path of jacoco report
```xml
<sonar.java.coveragePlugin>jacoco</sonar.java.coveragePlugin>
<sonar.dynamicAnalysis>reuseReports</sonar.dynamicAnalysis>
<sonar.jacoco.reportPath>${project.basedir}/../target/jacoco.exec</sonar.jacoco.reportPath>
<sonar.language>java</sonar.language>
```

**2nd way**
Add report path in sonar command 

`-Dsonar.coverage.jacoco.xmlReportPaths=/path/to/report`

**More Sonar properties for Coverage**

https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/test-coverage/test-coverage-parameters/


### Quality Profile

* Built-in sonar profile 
* Extending a quality profile

You can create rule which inherit from built-in rule

https://docs.sonarsource.com/sonarqube/latest/instance-administration/quality-profiles/

### Unit test Coverage with Lombok

https://dev.to/derlin/exclude-lombok-generated-code-from-test-coverage-jacocosonarqube-4nh1


