https://www.softwaretestinghelp.com/best-automated-unit-testing-tools/#3_Diffblue

https://docs.diffblue.com/datasheet/

## What

automatic generation of unit tests for the Java programming language

IntelliJ IDE or as a CLI tool (which is only available for the paid version).

## How

It supports standard Java 8, 11 and 17, Spring and Spring Boot.
Supports Maven and Gradle based projects and Mockito for Mock framework
Provides Integration with JaCoCo and SonarQube for measuring coverage


It’s not a replacement for unit tests but an addition that could complement the existing unit tests. So an additional tool that needs to be learned/integrated and might add some level of maintenance.

## Fee

https://www.diffblue.com/pricing/

## Install Plugin

Required: Intelij 2022.2, 2020.3

![image](https://user-images.githubusercontent.com/6938931/231190387-9527f154-c808-4f0a-acc3-1baad2b7d1ae.png)

## Generate

![image](https://user-images.githubusercontent.com/6938931/231193402-589b5666-471f-48ff-a14e-da0540d8e7b0.png)

## Coverage

![image](https://user-images.githubusercontent.com/6938931/231197064-ac0ca59f-fa55-4d24-a3b3-a132d14171cb.png)

### Report

![image](https://user-images.githubusercontent.com/6938931/231197297-ce52c03d-ddef-4739-a10f-a2c09bfe8808.png)

## Review tool

Bad

- Generate and setup test case automatically, but it seems the tool try to mock data to make test case passes. Therefore, it does not understand the business, then not give the right input data 

-> so it's not really test our code in some cases.

Good

- The tool can help us generate test case and increase the coverage 

- We can re-check and update the input by right business

- It's is good for maintaince, ex: in some sistuation, we change the code, and test case will be failed so we can re-check the logic (or fix the test).

- It's not really perfect but it helps to save time for testing 
