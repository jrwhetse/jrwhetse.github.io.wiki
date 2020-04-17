    # helm create package
    helm create <package>
    
    # check syntax packages
    helm lint <package>; helm lint .
    
    # create packages (this might be right before nexus upload rather than before git check in. Not sure if tgz needs to exist before the index.yaml is created)
    helm package <package> => ./<package>-0.1.0.tgz
    or
    cd <package>; helm package <package> => <package>-0.1.0.tgz
    
    # build your index.yaml
    helm repo index --url https://nexus/repository/helm-local .
    cat index.yaml shows all packages under helm-repo directory
    
    # check in
    git add --all; git commit -m 'built packages'; git push;
    
    # view online
    https://github/Jonathan-Whetsell/helm-repo/blob/master/index.yaml
    
    #### TEST DEPLOY ####
    
    # login to rancher
    rancher login --token token-1111:1111111111 https://rancher/v3
    
    # manual deployment
    cd /home/user/helm-repo
    rancher apps install -n services ./<package> <package>
    or
    rancher apps install -n services /<package>/Chart.yml <package>
    
    
    # PUSH ARTIFACTS TO NEXUS
    
    # add repo to your help repo list
    helm repo add --username <username> --password <password> helm-local https://nexus/repository/helm-local
     
    # verify its added
    helm repo list
     
    # login to nexus helm repo
    helm nexus-push helm-local -u <username> -p <password>
     
    # upload chart
    helm nexus-push helm-local <package> -u <username -p <password>
    
    # view in nexus
    https://nexus/#browse/browse:helm-local:<package>%2F0.1.0%2F<package>-0.1.0.tgz
    
    # RANCHER DEPLOY FROM CATALOG
    
    # dev/tools/catalog
    
    # add catalog
    Name: helm-repo
    Scope: Cluster
    URL: 
    https://pat@github/Jonathan-Whetsell/helm-repo.git
    
    # click Apps/Launch and filter by apps in Helm-Repo
    
    # click view details and make sure Templates contains templates
    
    # make sure namespace matches mhv-national-services because it has to match the namespace defined in the deployment.yaml https://github/Jonathan-Whetsell/helm-repo/blob/master/<package>/templates/deployment.yaml
    
    # click Launch
    
    # IT WORKS!
    
   test 
