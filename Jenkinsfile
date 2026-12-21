 pipeline{
 agent any
 
 tools{
     jdk 'jdk21'
     nodejs 'nodejs'
 }
 environment {
     SCANNER_HOME=tool 'sonarqube'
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
     
     stage('Quality Gate') {
steps {
    timeout(time: 5, unit: 'MINUTES') {
        script {
            waitForQualityGate abortPipeline: true, credentialsId: 'sonarqube'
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
     stage('Deploy to Kubernets'){
            steps{
                script{
                    dir('Kubernetes') {
                      withKubeConfig(caCertificate: '', clusterName: '', contextName: '', credentialsId: 'kubeconfig', namespace: '', restrictKubeConfigAccess: false, serverUrl: '') {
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
