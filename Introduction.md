$ cat Introduction.md
### Getting started

If you would like to participate in AEM Rules development please find some introduction below.

1. Clone repository on your local
```https://github.com/Cognifide/AEM-Rules-for-SonarQube/```

2. Build your jar package
``mvn clean install or mvn package``

3. Add


If your using docker setup, copy jar file to shared folder and restart SonarQube, manually or with a curl command
``curl --user admin:admin --request POST  http://localhost:9000/api/system/restart``
