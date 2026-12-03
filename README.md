AWS-Terraform-Nodejs-Jenkins-EKS : Swiggy app clone.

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

1--Install kubectl on Jenkins

 sudo apt update
 
 sudo apt install curl
 
 curl -LO https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
 
 sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
 
 kubectl version --client

2--Install AWS Cli

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

sudo apt install unzip

unzip awscliv2.zip

sudo ./aws/install

aws --version

3--Installing  eksctl

curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

cd /tmp

sudo mv /tmp/eksctl /bin

eksctl version

add IAM role to ec2 instance- administrator access.

4--Setup Kubernetes using eksctl

Refer--https://github.com/aws-samples/eks-workshop/issues/734

eksctl create cluster --name swiggy-clone \
--region ap-southeast-2 \
--node-type t3.micro \
--nodes 3 

5-- Verify Cluster with below command

kubectl get nodes

kubectl get svc

cd ~/.kube && ls -la

copy config file to text file.

install kubernetes plugins in jenkins portal.

create credential- secret file



=============================================================================================================================================================================================
1--Jenkins Pipeline Script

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
         
         stage('Quality Gate') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
            script {
                waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
                   }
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
         
          stage('Deploy to Kubernets'){
             steps{
                 script{
                     dir('Kubernetes') {
                         kubeconfig(credentialsId: 'kubernetes', serverUrl: '') {
                         sh 'kubectl delete --all pods'
                         sh 'kubectl apply -f deployment.yml'
                         sh 'kubectl apply -f service.yml'
                         }   
                     }
                 }
             }
          }
          }
      }

Cleanup

1--Delete EKS Cluster

eksctl delete cluster swiggy-clone --region ap-southeast-2

2--Delete EC2 Instance with below Terraform Command

./terraform destroy --auto-approve


App:

<img src="./Photos/app.png" alt="app" width="400">

<img src="./Photos/pipeline-syntax.png" alt="pipeline-syntax" width="400">

<img src="./Photos/pipeline-syntax2.png" alt="pipeline-syntax" width="400">

<img src="./Photos/pods.png" alt="pods" width="400">

<img src="./Photos/servers.png" alt="servers" width="400">

<img src="./Photos/stack.png" alt="stack" width="400">

<img src="./Photos/sonarqube.png" alt="sonarqube" width="400">








