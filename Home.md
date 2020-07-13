------------------------------------------------------------------------------------------------------------------------------------------------
MINIKUBE INSTALLATION - All in one installation
-----------------------------------------------
1. Download minikube installer.exe file and install in D drive.
https://github.com/kubernetes/minikube/releases/latest/download/minikube-installer.exe
2. Download virtualbox or vmware workstation.
3. Download kubectl.exe.
4. Run installer.exe.
5. Launch git bash.
6. Set virtualbox driver.
7. Run minikube start --driver=<drivername>
8. Test cluster node and Pod status.
9. Deploy echo server test pod.
10. Enable dashboard and walk through component with GUI.

-------------------------------------------------------------------------------------------------------------------------------------------------
Dell@DESKTOP-GFUO6OS MINGW64 ~
$ cd d:

Dell@DESKTOP-GFUO6OS MINGW64 /d
$ cd minikube/

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ ls
logo.ico  minikube.exe*  uninstall.exe*  update_path.ps1

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube config set driver virtualbox
! These changes will take effect upon a minikube delete and then a minikube start

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube start --driver=virtualbox
* minikube v1.12.0 on Microsoft Windows 10 Home Single Language 10.0.18362 Build 18362
* Using the virtualbox driver based on existing profile
* Starting control plane node minikube in cluster minikube
* virtualbox "minikube" VM is missing, will recreate.
* Creating virtualbox VM (CPUs=2, Memory=4000MB, Disk=20000MB) ...
* Preparing Kubernetes v1.18.3 on Docker 19.03.12 ...
* Verifying Kubernetes components...
* Enabled addons: default-storageclass, storage-provisioner
* Done! kubectl is now configured to use "minikube"
* Kubectl not found in your path
  - You can use kubectl inside minikube. For more information, visit https://minikube.sigs.k8s.io/docs/handbook/kubectl/
* For best results, install kubectl: https://kubernetes.io/docs/tasks/tools/install-kubectl/

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.0/bin/windows/amd64/kubectl.exe
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 42.4M  100 42.4M    0     0  2389k      0  0:00:18  0:00:18 --:--:-- 2601k

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl get node
NAME       STATUS   ROLES    AGE    VERSION
minikube   Ready    master   111s   v1.18.3

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl get pod --all-namespaces
NAMESPACE     NAME                               READY   STATUS    RESTARTS   AGE
kube-system   coredns-66bff467f8-z4l8f           1/1     Running   0          112s
kube-system   etcd-minikube                      1/1     Running   0          118s
kube-system   kube-apiserver-minikube            1/1     Running   0          118s
kube-system   kube-controller-manager-minikube   1/1     Running   0          118s
kube-system   kube-proxy-jflnx                   1/1     Running   0          112s
kube-system   kube-scheduler-minikube            1/1     Running   0          118s
kube-system   storage-provisioner                1/1     Running   0          118s

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube addons list
|-----------------------------|----------|--------------|
|         ADDON NAME          | PROFILE  |    STATUS    |
|-----------------------------|----------|--------------|
| ambassador                  | minikube | disabled     |
| dashboard                   | minikube | disabled     |
| default-storageclass        | minikube | enabled Γ£à   |
| efk                         | minikube | disabled     |
| freshpod                    | minikube | disabled     |
| gvisor                      | minikube | disabled     |
| helm-tiller                 | minikube | disabled     |
| ingress                     | minikube | disabled     |
| ingress-dns                 | minikube | disabled     |
| istio                       | minikube | disabled     |
| istio-provisioner           | minikube | disabled     |
| kubevirt                    | minikube | disabled     |
| logviewer                   | minikube | disabled     |
| metallb                     | minikube | disabled     |
| metrics-server              | minikube | disabled     |
| nvidia-driver-installer     | minikube | disabled     |
| nvidia-gpu-device-plugin    | minikube | disabled     |
| olm                         | minikube | disabled     |
| pod-security-policy         | minikube | disabled     |
| registry                    | minikube | disabled     |
| registry-aliases            | minikube | disabled     |
| registry-creds              | minikube | disabled     |
| storage-provisioner         | minikube | enabled Γ£à   |
| storage-provisioner-gluster | minikube | disabled     |
|-----------------------------|----------|--------------|

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$


Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl create deployment hello-minikube --image=k8s.gcr.io/echoserver:1.10
deployment.apps/hello-minikube created

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl get deployments
NAME             READY   UP-TO-DATE   AVAILABLE   AGE
hello-minikube   0/1     1            0           12s

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl get pod --all-namespaces
NAMESPACE     NAME                               READY   STATUS              RESTARTS   AGE
default       hello-minikube-64b64df8c9-lm9kv    0/1     ContainerCreating   0          25s
kube-system   coredns-66bff467f8-z4l8f           1/1     Running             0          4m33s
kube-system   etcd-minikube                      1/1     Running             0          4m39s
kube-system   kube-apiserver-minikube            1/1     Running             0          4m39s
kube-system   kube-controller-manager-minikube   1/1     Running             0          4m39s
kube-system   kube-proxy-jflnx                   1/1     Running             0          4m33s
kube-system   kube-scheduler-minikube            1/1     Running             0          4m39s
kube-system   storage-provisioner                1/1     Running             0          4m39s

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl get pod --all-namespaces
NAMESPACE     NAME                               READY   STATUS    RESTARTS   AGE
default       hello-minikube-64b64df8c9-lm9kv    1/1     Running   0          57s
kube-system   coredns-66bff467f8-z4l8f           1/1     Running   0          5m5s
kube-system   etcd-minikube                      1/1     Running   0          5m11s
kube-system   kube-apiserver-minikube            1/1     Running   0          5m11s
kube-system   kube-controller-manager-minikube   1/1     Running   0          5m11s
kube-system   kube-proxy-jflnx                   1/1     Running   0          5m5s
kube-system   kube-scheduler-minikube            1/1     Running   0          5m11s
kube-system   storage-provisioner                1/1     Running   0          5m11s


Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube service list
|-------------|------------|--------------|-----|
|  NAMESPACE  |    NAME    | TARGET PORT  | URL |
|-------------|------------|--------------|-----|
| default     | kubernetes | No node port |
| kube-system | kube-dns   | No node port |
|-------------|------------|--------------|-----|

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl expose deployment hello-minikube --type=NodePort --port=8080
service/hello-minikube exposed

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube service hello-minikube -n default --url
http://192.168.99.118:30055

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$

Open this URL in browser: http://192.168.99.118:30055/

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube service list
|-------------|----------------|--------------|-----------------------------|
|  NAMESPACE  |      NAME      | TARGET PORT  |             URL             |
|-------------|----------------|--------------|-----------------------------|
| default     | hello-minikube |         8080 | http://192.168.99.118:30055 |
| default     | kubernetes     | No node port |
| kube-system | kube-dns       | No node port |
|-------------|----------------|--------------|-----------------------------|

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube service list
|-------------|----------------|--------------|-----------------------------|
|  NAMESPACE  |      NAME      | TARGET PORT  |             URL             |
|-------------|----------------|--------------|-----------------------------|
| default     | hello-minikube |         8080 | http://192.168.99.118:30055 |
| default     | kubernetes     | No node port |
| kube-system | kube-dns       | No node port |
|-------------|----------------|--------------|-----------------------------|

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl get svc
NAME             TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
hello-minikube   NodePort    10.100.0.215   <none>        8080:30055/TCP   4m19s
kubernetes       ClusterIP   10.96.0.1      <none>        443/TCP          12m

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ kubectl edit svc hello-minikube
service/hello-minikube edited

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$ minikube service list
|-------------|----------------|--------------|-----------------------------|
|  NAMESPACE  |      NAME      | TARGET PORT  |             URL             |
|-------------|----------------|--------------|-----------------------------|
| default     | hello-minikube |         8080 | http://192.168.99.118:31313 |
| default     | kubernetes     | No node port |
| kube-system | kube-dns       | No node port |
|-------------|----------------|--------------|-----------------------------|

Dell@DESKTOP-GFUO6OS MINGW64 /d/minikube
$


