# Deploy Jenkins

## Create NFS Mount Path on teh NFS Server
```
sudo mkdir -p /exports/jenkins
sudo chown -R 1000:1000 /exports/jenkins
sudo chmod 755 /exports/jenkins
```
Restart the service after updating `/etc/exports`


## Create Jenkins 
```
kubectl apply -f jenkins-deployment.yaml
```
## Get Jenkins Password
```
kubectl -n jenkins exec --stdin --tty svc/jenkins-ui-svc -- cat /var/jenkins_home/secrets/initialAdminPassword
```

## Jenkins UI Login
Check the Load Balancer Address and login in. Use the ID from above

## Install Kubernetes Plugin
```
Go to Manage Jenkins –> Manage Plugins -> [Kubernetes Plugin]
-->  Manage Jenkins –> Manage Node & Clouds
```
