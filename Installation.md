This page showcases how to install the MySQL Operator onto a existing Kubernetes cluster:

# Prerequisites
For this operator its required to have [cert-manager](https://cert-manager.io/docs/installation/) present on the cluster. This is needed for the webhook within the operator.

# Helm (Reccomended)
The reccomended option for now is to install the operator via an helm chart. This is the easiest way to manage a installation of the operator. OLM is maybe planned for a future release. But for now the recommendation is to use this option.

```sh
# Clone the repo
$ git clone https://github.com/elninotech/mysql-operator.git

# Install
$ helm install <appname> ./helm/mysql-operator/ -n <namespace>

# Create MySQL cluster using example CR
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

# Create MySQL cluster using example CR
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


