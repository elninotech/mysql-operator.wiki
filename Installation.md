This page showcases how to install the MySQL Operator onto a existing MySQL cluster

# Prerequisites
For this operator its required to have [cert-manager](https://cert-manager.io/docs/installation/) present on the cluster.

# Helm (Reccomended)
Helm charts are available for this operator:
```sh
# Clone the repo
$ git clone https://github.com/elninotech/mysql-operator.git

# Install
$ helm install <appname> ./helm/mysql-operator/ -n <namespace>

# Create MySQL cluster with Custom Resource
$ kubectl apply -f config/samples/database_v1alpha1_mysql.yaml
```
# Makefile
If you want to apply the operator manually its also possible to do this with the provided makefile:
```sh
# clone the repo
$ git clone https://github.com/elninotech/mysql-operator.git

# Create the manifests & Build the images locally 
$ make generate
$ make manifests

$ make docker-build IMG=<IMAGE>:<TAG> INIT_IMG=<IMAGE>:<TAG>

# Deploy the operator
$ make deploy IMG=<IMAGE>:<TAG>

# Create MySQL cluster with Custom Resource
$ kubectl apply -f config/samples/database_v1alpha1_mysql.yaml
```
# Uninstall
## Helm
To uninstall via helm:
```sh
$ helm uninstall <appname>
```
## Makefile
To uninstall via makefile:
```sh
$ make undeploy
```


