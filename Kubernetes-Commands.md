# Kubernetes Commands

    # set kubeconfig
    export KUBECONFIG=/home/rancher/kube_config_rancher-cluster.yml

    # optionally, kubeconfig can be passed with every command
    kubectl --kubeconfig /home/rancher/kube_config_rancher-cluster.yml <command>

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

    # create cert-manager namespace
    kubectl create namespace cert-manager

    # install cert-manager
    helm install cert-manager jetstack/cert-manager -n cert-manager --version v1.2.0
    kubectl rollout status deploy/cert-manager -n cert-manager 

    # get cert-manager helm charts
    helm list -n cert-manager

    # get cert-manager pods
    kubectl get pods -n cert-manager


    


kubectl api-resources



    

