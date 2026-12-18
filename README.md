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

- job_name: 'jenkins'
    metrics_path: '/prometheus'
    static_configs:
      - targets: ['IP-Address:8080']

add jenkins dashboard - import 9964

run jenkins job and see metrics

install eksctl, kubectl, aws cli on jenkins server.

install youtube-cluster


 
