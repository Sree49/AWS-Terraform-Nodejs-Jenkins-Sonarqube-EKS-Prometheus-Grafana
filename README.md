# AWS-Terraform-Jenkins-Sonarqube-EKS-Prometheus-Grafana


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
             git branch: 'main', url: 'https://github.com/Sree49/AWS-Terraform-Nodejs-Jenkins-Sonarqube-EKS-Prometheus-Grafana.git'
         }
     }
     stage("Sonarqube Analysis "){
         steps{
             withSonarQubeEnv('sonarqube') {
                 sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Youtube-CI \
                 -Dsonar.projectKey=Youtube-CI '''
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
                    sh "docker build -t youtube-clone ."
                    sh "docker tag youtube-clone sreenija4363/youtube-clone:latest "
                    sh "docker push sreenija4363/youtube-clone:latest "
                 }
             }
         }
     }
     stage("TRIVY"){
         steps{
             sh "trivy image sreenija4363/youtube-clone:latest > trivyimage.txt" 
         }
     }
 }
  }


curl -LO https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
