# Kubernetes Commands

    # set kubeconfig
    export KUBECONFIG=/home/rancher/kube_config_rancher-cluster.yml

    # optionally, kubeconfig can be passed with every command
    kubectl --kubeconfig /home/rancher/kube_config_rancher-cluster.yml <command>

    # get config
    kubectl get config

    # get nodes
    kubectl get nodes

    # get all namespaces
    kubectl get namespaces

    # create namespace
    kubectl create namespace cert-manager

    # get pods
    kubectl get pods --all-namespaces
    kubectl get pods -A
    kubectl get pods -n <namespace>

    # get logs

    # get deployed charts
    helm list -n <namespace>

    # helm delete chart
    helm delete <chart> -n <namespace>

## Cert Manager

    # delete cert manager crds
    kubectl delete -f https://github.com/jetstack/cert-manager/releases/download/v1.2.0/cert-manager.crds.yaml

    # create cert manager crds
    kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.2.0/cert-manager.crds.yaml

    # add cert-manager repository
    helm repo add jetstack https://charts.jetstack.io

    # check if namespace exists
    kubectl get namespaces | grep cert-manager

    # create cert-manager namespace
    kubectl create namespace cert-manager

    # install cert-manager
    helm install cert-manager jetstack/cert-manager -n cert-manager --version v1.2.0
    kubectl rollout status deploy/cert-manager -n cert-manager 

    # get cert-manager helm charts
    helm list -n cert-manager

    # get cert-manager pods
    kubectl get pods -n cert-manager

    # get list of resources
    kubectl api-resources

# Rancher

    # add cert-manager repository
    helm repo add rancher-stable https://releases.rancher.com/server-charts/stable

    # check if namespace exists
    kubectl get namespaces | grep cattle-system

    # create rancher namespace
    kubectl create namespace cattle-system

    # install rancher chart
    helm install rancher rancher-stable/rancher --version 2.5.7 --namespace cattle-system --set auditLog.level=1 --set hostname=rancher-ha-jw-mgmt.bylightsdc.bylight.com --set ingress.tls.source=letsEncrypt --set letsEncrypt.email=jonathan.whetsell@bylight.com --set 'extraEnv[0].name=CATTLE_TLS_MIN_VERSION' --set 'extraEnv[0].value=1.2' 
    kubectl rollout status deploy/rancher -n cattle-system

    # get cattle-system helm charts
    helm list -n cattle-system

    # get cattle-system pods
    kubectl get pods -n cattle-system

    # delete rancher
    helm delete rancher -n cattle-system

## Learning

    kubectl get nodes
    kubectl get namespaces
    kubectl get pods -n default
    kubectl get pods -n nginx-ingress
    kubectl get pods -n kube-node-lease
    kubectl get pods -n kube-public
    kubectl get pods -n kube-system

   

