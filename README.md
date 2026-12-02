Create terraform folder and add files.

Create IAM user and provide admin access. Go to user and create access key.

aws configure

./terraform init

./terraform validate

./terraform fmt

./terraform plan

./terraform apply --auto-approve

install all plugins in jenkins - docker eclipse sonarqube nodejs

add versions in tools: nodejs, maven, jdk

login to sonarqube url:9000 - create token and store in jenkins credentials. add docker credential.

in system - add sonarqube url.

create webhook in sonarqube. http://private-ip:8080/sonarqube-webhook/

pipeline{
     agent any
     
     tools{
         jdk 'jdk17'
         nodejs 'nodejs'
     }
     environment {
         SCANNER_HOME=tool 'sonarqube-scanner'
     }
     
     stages {
         stage('Clean Workspace'){
             steps{
                 cleanWs()
             }
         }
         stage('Checkout from Git'){
             steps{
                 git branch: 'main', url: 'https://github.com/Sree49/AWS-Terraform-Nodejs-Jenkins-EKS.git'
             }
         }
         stage("Sonarqube Analysis "){
             steps{
                 withSonarQubeEnv('sonarqube') {
                     sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Swiggy-CI \
                     -Dsonar.projectKey=Swiggy-CI '''
                 }
             }
         }
         stage("Quality Gate"){
            steps {
                 script {
                     waitForQualityGate abortPipeline: false, credentialsId: 'sonar' 
                 }
             } 
         }
         stage('Install Dependencies') {
             steps {
                 sh "npm install"
             }
         }
         stage('TRIVY FS SCAN') {
             steps {
                 sh "trivy fs . > trivyfs.txt"
             }
         }
          stage("Docker Build & Push"){
             steps{
                 script{
                    withDockerRegistry(credentialsId: 'docker', toolName: 'docker'){   
                        sh "docker build -t swiggy-clone ."
                        sh "docker tag swiggy-clone sreenija4363/swiggy-clone:latest "
                        sh "docker push sreenija4363/swiggy-clone:latest "
                     }
                 }
             }
         }
         stage("TRIVY"){
             steps{
                 sh "trivy image sreenija4363/swiggy-clone:latest > trivyimage.txt" 
             }
         }
     }
 }






