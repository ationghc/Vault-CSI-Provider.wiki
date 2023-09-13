Welcome to the Vault-CSI-Provider wiki!
Objectives:
1. Upgrade vault to include Vaults CSI Provider using helm
2. Create an application deployment to use a CSI secret store volume
3. Add CSI Secret Store Repo 
4. Create a serviceAccount
4. Create a secretProviderClass
3.
3. 



1. update vault to use Vault CSI Provider DaemonSet and uninstall vault agent injector 
- helm upgrade vault hashicorp/vault -f vault-values.yaml --set csi.enabled=true --set injector.enabled=false

2. Deploy the app deployment-csi.yaml

https://developer.hashicorp.com/vault/tutorials/kubernetes/kubernetes-secret-store-driver#install-the-secrets-store-csi-driver
3. Add helm repo for csi secret driver
- helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts

4. Install CSI secret driver
- helm install csi secrets-store-csi-driver/secrets-store-csi-driver --set syncSecret.enabled=true

5. Create secretProviderClass vault-db
- kubectl apply -f secretProviderClass-db-creds.yaml






1. Error occurs after updating vault to use Vault CSI without installing kubernetes CSI-secret-store driver:

Events:
  Type     Reason       Age               From               Message
  ----     ------       ----              ----               -------
  Normal   Scheduled    10s               default-scheduler  Successfully assigned default/app-57457c9c6d-q5l5s to vault-test
  Warning  FailedMount  3s (x5 over 10s)  kubelet            MountVolume.SetUp failed for volume "vault-db-creds" : kubernetes.io/csi: mounter.SetUpAt failed to get CSI client: driver name secrets-store.csi.k8s.io not found in the list of registered CSI drivers


2. Error occurred after installing csi secret driver, because the secretProviderClass resource has not been created
Warning  FailedMount  88s                    kubelet            MountVolume.SetUp failed for volume "vault-db-creds" : rpc error: code = Unknown desc = failed to get secretproviderclass default/vault-db-creds, error: SecretProviderClass.secrets-store.csi.x-k8s.io "vault-db-creds" not found
  Warning  FailedMount  34s (x3 over 9m41s)    kubelet            Unable to attach or mount volumes: unmounted volumes=[vault-db-creds], unattached volumes=[vault-db-creds kube-api-access-2dt45]: timed out waiting for the condition


3. error occurred after creating the secretProviderClass resource, because the role Was missing from vault k8s auth.
Events:
  Type     Reason       Age               From               Message
  ----     ------       ----              ----               -------
  Normal   Scheduled    10s               default-scheduler  Successfully assigned default/app-57457c9c6d-jhk6k to vault-test
  Warning  FailedMount  2s (x5 over 10s)  kubelet            MountVolume.SetUp failed for volume "vault-db-creds" : rpc error: code = Unknown desc = failed to mount secrets store objects for pod default/app-57457c9c6d-jhk6k, err: rpc error: code = Unknown desc = error making mount request: couldn't read secret "dbUsername": failed to login: Error making API request.

URL: POST http://vault:8200/v1/auth/kubernetes/login
Code: 400. Errors:

* invalid role name "app"




Warning  FailedMount  9m31s (x6 over 27m)  kubelet            Unable to attach or mount volumes: unmounted volumes=[vault-db-creds], unattached volumes=[vault-db-creds kube-api-access-2dt45]: timed out waiting for the condition
  Warning  FailedMount  7m13s (x4 over 25m)  kubelet            Unable to attach or mount volumes: unmounted volumes=[vault-db-creds], unattached volumes=[kube-api-access-2dt45 vault-db-creds]: timed out waiting for the condition
  Warning  FailedMount  3m14s (x7 over 15m)  kubelet            MountVolume.SetUp failed for volume "vault-db-creds" : rpc error: code = Unknown desc = failed to mount secrets store objects for pod default/app-57457c9c6d-q5l5s, err: rpc error: code = Unknown desc = error making mount request: couldn't read secret "dbUsername": failed to login: Error making API request.

URL: POST http://%!!(MISSING)F(MISSING)var%!!(MISSING)F(MISSING)run%!!(MISSING)F(MISSING)vault%!!(MISSING)F(MISSING)agent.sock/v1/auth/kubernetes/login
Code: 400. Errors:

* invalid role name "app"














---
Error occurs when deploying application without creating the defined SA, output is from apps replicaset :
Events:
  Type     Reason        Age                     From                   Message
  ----     ------        ----                    ----                   -------
  Warning  FailedCreate  2m28s (x16 over 5m12s)  replicaset-controller  Error creating: pods "app-57457c9c6d-" is forbidden: error looking up service account default/app: serviceaccount "app" not foun


Error occurs after creating the pod and is because the vault-db-creds secretproviderclass resource has not been created yet.
MountVolume.SetUp failed for volume "vault-db-creds" : rpc error: code = Unknown desc = failed to get secretproviderclass default/vault-db-creds, error: SecretProviderClass.secrets-store.csi.x-k8s.io "vault-db-creds" not found


Error occurs after creating secret provider class, because vault address and vault role was not defined in the secretproviderclass yaml

Warning  FailedMount  57s (x6 over 12m)     kubelet            Unable to attach or mount volumes: unmounted volumes=[vault-db-creds], unattached volumes=[vault-db-creds kube-api-access-4g85g]: timed out waiting for the condition

  Warning  FailedMount  11s                   kubelet            MountVolume.SetUp failed for volume "vault-db-creds" : rpc error: code = Unknown desc = failed to mount secrets store objects for pod default/app-57457c9c6d-kwr49, err: rpc error: code = Unknown desc = error making mount request: couldn't read secret "dbUsername": failed to login: Error making API request.

URL: POST http://%!!(MISSING)F(MISSING)var%!!(MISSING)F(MISSING)run%!!(MISSING)F(MISSING)vault%!!(MISSING)F(MISSING)agent.sock/v1/auth/kubernetes/login
Code: 400. Errors:
* invalid role name "app"


This error occurs when vault csi provider is installed but kubernetes csi driver isn't installed

Events:
  Type     Reason       Age               From               Message
  ----     ------       ----              ----               -------
  Normal   Scheduled    12s               default-scheduler  Successfully assigned default/app-57457c9c6d-678fj to vault-test
  Warning  FailedMount  5s (x5 over 12s)  kubelet            MountVolume.SetUp failed for volume "vault-db-creds" : kubernetes.io/csi: mounter.SetUpAt failed to get CSI client: driver name secrets-store.csi.k8s.io not found in the list of registered CSI drivers


