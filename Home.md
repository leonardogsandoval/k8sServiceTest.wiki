To test if the FQDN of a service is reachable from another pod.

`$ oc run shell -it --rm \
--image registry.ocp4.example.com:8443/openshift4/network-tools-rhel8 \ --restart Never -- nc -z db-pod.deploy-services.svc.cluster.local 3306 && \ echo "Connection success to db-pod.deploy-services.svc.cluster.local:3306" \ || echo "Connection failed"`

The NC tool can be used, the FQDN can be used in the short format if the PODs are in the same namespace/project or the long format if they are in different namespaces 

SHORT: SVC-NAME.PROJECT-NAME

LONG: SVC-NAME.PROJECT-NAME.svc.CLUSTER-DOMAIN

