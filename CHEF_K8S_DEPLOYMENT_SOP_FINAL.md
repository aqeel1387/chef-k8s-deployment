---
title: "SOP: Deploying Chef Infra Server and Workstation in Kubernetes
  (DEV/STAGING)"
---

# Purpose

This SOP outlines the complete process of deploying a Chef Infra Server
within a Kubernetes DEV/STAGING environment and setting up a Chef
Workstation. This infrastructure enables configuration management and
automation of infrastructure components.

# Table of Contents

1\. Prerequisites

2\. Directory Structure

3\. Docker Images

4\. Kubernetes Manifests

5\. Deployment Steps

6\. Validation and Access

7\. Backup & Restore

8\. Known Limitations

9\. Upload to GitHub

# 1. Prerequisites

\- A working Kubernetes cluster (e.g., 1 master, 1+ workers)

\- Ingress controller or NodePort access configured

\- DNS or static IP for Chef Server endpoint

\- kubectl configured with cluster access

\- PersistentVolume support (e.g., hostPath or dynamic provisioning)

# 2. Directory Structure

chef-k8s-deployment/

├── chef-server/

│ ├── Dockerfile

│ ├── startup.sh

│ ├── chef-pv.yaml

│ ├── chef-pvc.yaml

│ └── chef-server.yaml

├── chef-workstation/

│ └── Dockerfile

├── README.md

└── .gitignore

# 3. Docker Images

\### Chef Server Dockerfile (chef-server/Dockerfile)

FROM ubuntu:18.04\
ENV DEBIAN_FRONTEND=noninteractive\
ENV PATH=\"/opt/opscode/embedded/bin:\${PATH}\"\
RUN apt-get update && apt-get install -y curl locales tzdata iproute2
net-tools lsof cron runit gnupg2 software-properties-common &&
locale-gen en_US.UTF-8 && mkdir -p /etc/init && curl -L -o
/tmp/chef-server-core.deb
https://packages.chef.io/files/stable/chef-server/12.19.31/ubuntu/18.04/chef-server-core_12.19.31-1_amd64.deb
&& dpkg -i /tmp/chef-server-core.deb && rm -f /tmp/chef-server-core.deb\
RUN mkdir -p /opt/opscode/embedded/service/partybus && echo \"# dummy
config\" \> /opt/opscode/embedded/service/partybus/config.rb\
RUN mkdir -p /etc/opscode && echo \"PrivateChef\[\'api_fqdn\'\] =
\'localhost\'\" \> /etc/opscode/chef-server.rb\
COPY startup.sh /usr/local/bin/startup.sh\
RUN chmod +x /usr/local/bin/startup.sh\
EXPOSE 443 80 8000 8889 9683\
HEALTHCHECK CMD chef-server-ctl status \|\| exit 1\
CMD \[\"/usr/local/bin/startup.sh\"\]

\### Startup Script (chef-server/startup.sh)

#!/bin/bash\
set -e\
runsvdir -P /opt/opscode/service &\
sleep 5\
if \[ ! -f /var/opt/opscode/bootstrapped \]; then\
chef-server-ctl reconfigure\
touch /var/opt/opscode/bootstrapped\
else\
echo \"Skipping reconfigure; already bootstrapped.\"\
fi\
tail -f /dev/null

\### Chef Workstation Dockerfile (chef-workstation/Dockerfile)

FROM ubuntu:20.04\
ENV DEBIAN_FRONTEND=noninteractive\
RUN apt-get update && apt-get install -y curl gnupg unzip lsb-release &&
curl -L -o /tmp/chef-workstation.deb
https://packages.chef.io/files/stable/chef-workstation/23.12.1055/ubuntu/20.04/chef-workstation_23.12.1055-1_amd64.deb
&& dpkg -i /tmp/chef-workstation.deb && rm -f /tmp/chef-workstation.deb\
CMD \[ \"bash\" \]

# 4. Kubernetes Manifests

\### Persistent Volume (chef-server/chef-pv.yaml)

apiVersion: v1\
kind: PersistentVolume\
metadata:\
name: chef-pv\
spec:\
capacity:\
storage: 10Gi\
accessModes:\
- ReadWriteOnce\
hostPath:\
path: /mnt/data/chef\
persistentVolumeReclaimPolicy: Retain

\### Persistent Volume Claim (chef-server/chef-pvc.yaml)

apiVersion: v1\
kind: PersistentVolumeClaim\
metadata:\
name: chef-pvc\
namespace: chef-server\
spec:\
volumeName: chef-pv\
accessModes:\
- ReadWriteOnce\
resources:\
requests:\
storage: 10Gi

\### Chef Server Deployment & Service (chef-server/chef-server.yaml)

apiVersion: apps/v1\
kind: Deployment\
metadata:\
name: chef-server\
namespace: chef-server\
spec:\
replicas: 1\
selector:\
matchLabels:\
app: chef-server\
template:\
metadata:\
labels:\
app: chef-server\
spec:\
containers:\
- name: chef-server\
image: ghcr.io/aqeel1387/my-chef-server:latest\
ports:\
- containerPort: 443\
readinessProbe:\
exec:\
command: \[\"chef-server-ctl\", \"status\"\]\
initialDelaySeconds: 30\
periodSeconds: 20\
timeoutSeconds: 10\
failureThreshold: 5\
volumeMounts:\
- name: chef-data\
mountPath: /var/opt/opscode\
volumes:\
- name: chef-data\
persistentVolumeClaim:\
claimName: chef-pvc\
\-\--\
apiVersion: v1\
kind: Service\
metadata:\
name: chef-server\
namespace: chef-server\
spec:\
selector:\
app: chef-server\
type: NodePort\
ports:\
- port: 443\
targetPort: 443\
nodePort: 32351

# 5. Deployment Steps

kubectl create namespace chef-server\
kubectl apply -f chef-server/chef-pv.yaml\
kubectl apply -f chef-server/chef-pvc.yaml\
kubectl apply -f chef-server/chef-server.yaml\
kubectl get pods -n chef-server\
kubectl logs -f -n chef-server deploy/chef-server

# 6. Validation and Access

\- Access via NodePort: https://\<node-ip\>:32351

\- CLI Test: \`knife ssl fetch\`, \`knife status\`

# 7. Backup & Restore

\- Backup: \`tar -czvf chef-backup.tar.gz /mnt/data/chef\`

\- Restore: \`tar -xzvf chef-backup.tar.gz -C /mnt/data/chef\`

# 8. Known Limitations

\- Manual reconfigure required after image changes

\- No HTTPS certificate management included

\- Not production-grade HA setup

# 9. Upload Project to GitHub

cd chef-k8s-deployment\
git init\
git remote add origin
https://github.com/\<your-username\>/chef-k8s-deployment.git\
git add .\
git commit -m \"Initial commit: Chef Infra Server and Workstation on
Kubernetes\"\
git push -u origin master

# 10. Chef Workstation Deployment

Chef Workstation is packaged in a container and deployed as a separate
pod within the Kubernetes cluster. This pod is used to interact with the
Chef Infra Server using tools such as \`knife\`, \`chef-client\`, and
cookbook management commands.

## Recommended Deployment (Restartable)

Using a Kubernetes Deployment ensures the workstation pod automatically
restarts if the container crashes or the node reboots. This is a more
resilient and maintainable approach.

Save the following manifest as \`chef-workstation.yaml\`:

apiVersion: apps/v1\
kind: Deployment\
metadata:\
name: chef-workstation\
namespace: chef-server\
spec:\
replicas: 1\
selector:\
matchLabels:\
app: chef-workstation\
template:\
metadata:\
labels:\
app: chef-workstation\
spec:\
containers:\
- name: chef-workstation\
image: ghcr.io/aqeel1387/my-chef-workstation:latest\
command: \[ \"tail\", \"-f\", \"/dev/null\" \]\
volumeMounts:\
- name: chef-home\
mountPath: /root/.chef\
volumes:\
- name: chef-home\
emptyDir: {}
