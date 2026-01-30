To configue the operator to your liking the following guide can be used as a base of what is possible to be edited within the operator.

# API Overview
The operator makes use of [Operator-SDK](https://sdk.operatorframework.io/) this project helps with scaffolding and building the initial API for the custom resource.

The following 2 fields contain basic API options to configure the operator.

General MySQL Specification:
```go
type MySQLSpec struct {
	// +kubebuilder:default="percona/percona-server:8.4"
	Image string `json:"image,omitempty"`
	// +kubebuilder:default="ghcr.io/elninotech/mysql-operator/init:latest"
	InitImage        string `json:"initImage,omitempty"` // Fills in Identity and GR Specific Variables
	StorageClassName string `json:"storageClassName,omitempty"`
	// +kubebuilder:default="10Gi"
	StorageSize string `json:"storageSize,omitempty"`
	// +kubebuilder:default=3306
	Port                   int32     `json:"port,omitempty"`
	RootPasswordSecretName string    `json:"rootPasswordSecretName,omitempty"`
	MysqlConf              MysqlConf `json:"mysqlConf,omitempty"`
	// +kubebuilder:default=3
	Replicas         int32                `json:"replicas,omitempty"`
	GroupReplication GroupReplicationSpec `json:"groupReplication,omitempty"`
}
```

Group Replication Options:
```go
type GroupReplicationSpec struct {
	// +kubebuilder:validation:Pattern=`^[0-9a-fA-F-]{36}$`
	GroupName string `json:"groupName,omitempty"` // Note: UUID
	// +kubebuilder:default=SinglePrimary
	Mode                  GroupReplicationMode `json:"mode,omitempty"` // SinglePrimary / MultiPrimary
	ReplicationUserSecret string               `json:"replicationUserSecret,omitempty"` // K8s Secret
	SeedCount             int32                `json:"seedCount,omitempty"`
	ForceBootstrap        bool                 `json:"forceBootstrap,omitempty"`
	MemberWeight          int32                `json:"memberWeight,omitempty"`
}
```

Using these fields we can create the following Custom Resource:
```yml
apiVersion: database.elnino.tech/v1alpha1
kind: MySQL
metadata:
  labels:
    app.kubernetes.io/name: yamo
    app.kubernetes.io/managed-by: kustomize
  name: mysql-sample
  namespace: mysql-operator-test 
spec:
 image: percona/percona-server:8.4 # Preferably Percona images (MySQL)
 initImage: ghcr.io/elninotech/yet-another-mysql-operator/init:latest # Optional: host init image yourself
 storageClassName: rook-cephfs # Adjust to setup
 storageSize: 10Gi # Default 10Gi scale to desired need.
 port: 3306 # Optional: Change MySQL port
 replicas: 3 # Optional: scale to more or less replicas (max 9.)
 rootPasswordSecretName: mysql-sample-root-credentials # Optional: root secret name
 mysqlConf: # Optional: Example config options (https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html)
   max-connections: 800
   innodb-buffer-pool-size: 1G 
 groupReplication:
   groupName: 123e4567-e89b-12d3-a456-426614174000 # UUID (Optional)
   mode: SinglePrimary # Change Mode (Optional)
   forceBootstrap: false # Optional Force the bootstrap
   replicationUserSecret: mysql-sample-repl-creds # Optional: Set replication secret name
```

With using above CR you are able to setup a 3 node MySQL cluster. Editing mysqlConf directly edits the `my.cnf` file present on the MySQL node. Make sure to reapply the changes once this file is edited.