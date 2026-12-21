<img width="1365" height="592" alt="image" src="https://github.com/user-attachments/assets/ca0def74-632d-4ba2-9a14-608afd81d531" /># AWS-Terraform-Jenkins-Sonarqube-EKS-Prometheus-Grafana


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


prometheus: http://monitioring-server-ip:9090

cd /etc/prometheus

vi prometheus.yml

add node_exporter job

- job_name: "node_exporter"
  static_configs:
    - targets: ["pub-ip:9100"]
 
 curl -X POST http://localhost:9090/-/reload

 grafana url: http://3.26.202.239:3000/

 Connections- Datasource- create prometheus url connection.

 Import node exporter dashboard from google.

install prometheus plugins in jenkins portal.

in system- check all parameters for prometheus

vi prometheus.yml

- job_name: 'jenkins' \
    metrics_path: '/prometheus' \
    static_configs: \
      - targets: ['IP-Address:8080']

add jenkins dashboard - import 9964

run jenkins job and see metrics

<img src="./images/jenkins-dashboard.png" alt="jenkins-dashboard" width="400">

<img src="./images/node-exporter.png" alt="node-exporter" width="400">

install eksctl, kubectl, aws cli on jenkins server.

install youtube-cluster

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

3--Installing eksctl

curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

cd /tmp

sudo mv /tmp/eksctl /bin

eksctl version

add IAM role to ec2 instance- administrator access.

4--Setup Kubernetes using eksctl

Refer--aws-samples/eks-workshop#734

eksctl create cluster --name youtube-clone --region ap-southeast-2 --node-type t3.micro --nodes 3

5-- Verify Cluster with below command

kubectl get nodes

kubectl get svc

cd ~/.kube && ls -la

copy config file to text file.

install kubernetes plugins in jenkins portal.

create credential- secret file

Integrate Prometheus with EKS and Import Grafana Monitoring Dashboard for Kubernetes

1--Install Helm \
sudo snap install helm --classic,    helm version
          
2--Install Prometheus on EKS \
helm repo add stable https://charts.helm.sh/stable          ///We need to add the Helm Stable Charts for our local client

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts     ///Add Prometheus Helm repo

kubectl create namespace prometheus            ///Create Prometheus namespace

helm install stable prometheus-community/kube-prometheus-stack -n prometheus      ///Install Prometheus

kubectl get pods -n prometheus          ///To check whether Prometheus is installed

kubectl get svc -n prometheus           ///to check the services file (svc) of the Prometheus

<img src="./images/prometheus.png" alt="prometheus" width="400">

##let’s expose Prometheus to the external world using LoadBalancer \
kubectl edit svc stable-kube-prometheus-sta-prometheus -n prometheus    ///type:LoadBalancer, change port & targetport to 9090, save and close

kubectl get svc -n prometheus    //copy dns name of LB and browse with 9090

http://a35ce0d2699d346cfb2e09d582076dc0-382866065.ap-southeast-2.elb.amazonaws.com:9090/

Create new data source in grafana dashboard- select prometheus and provide above url

create new dashboard to view pods- 15760 and another 17119.

<img src="./images/prometheus-dashboard.png" alt="prometheus dashboard" width="400">

create github webhook- http://3.25.173.64:8080/github-webhook/ in github portal.

<img src="./images/dashboards.png" alt="dashboards" width="400">

<img src="./images/app-pods.png" alt="app-pods" width="400"> \
Pods not scheduled in nodes due to maximum capacity in aws free tier

app url: http://aae09a310bd6941219de878fd6e3010a-47751320.ap-southeast-2.elb.amazonaws.com/






