# Integrate Sonarqube with Jenkins 

## Prerequisites
1. a Sonarqube Server 
2. A Jenkins server

Integration Steps 

### On Sonarqube server 

1. Generate a sonarqube token to authenticate from Jenkins

### On Jenkins server 

1. Install Sonarqube plugin
2. Configure Sonarqube credentials 
3. Add Sonarqube to jenkins "configure system" 
4. Install SonarScanner
5. Run Pipeline job 

Pipeline code:

```
pipeline{
    agent any
    environment {
        PATH = "$PATH:/opt/apache-maven-3.8.2/bin"
    }
    stages{
       stage('GetCode'){
            steps{
                git 'https://github.com/username/repo.git'
            }
         }        
       stage('Build'){
            steps{
                sh 'mvn clean package'
            }
         }
        stage('SonarQube analysis') {
//    def scannerHome = tool 'SonarScanner 4.0';
        steps{
        withSonarQubeEnv('sonarqube-8.9') { 
        // If you have configured more than one global server connection, you can specify its name
//      sh "${scannerHome}/bin/sonar-scanner"
        sh "mvn sonar:sonar"
    }
        }
        }
       
    }
}
```

## CleanUp  

1. Stop sonarqube services and delete the instance
2. Stop Jenkins service and delete the instance 