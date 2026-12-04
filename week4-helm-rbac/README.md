# Week 4: Helm + RBAC mini project ("secure-web")

One Helm chart that deploys an nginx web app and a **read-only** ServiceAccount
(Role + RoleBinding). Tested ideas: install, upgrade, rollback, least privilege.

## Prerequisites
minikube running, kubectl, Helm (`winget install Helm.Helm`, then reopen the terminal).

## 1. Check the chart before installing
```
helm lint secure-web
helm template myweb secure-web
helm install myweb secure-web --dry-run
```

## 2. Install (revision 1)
```
helm install myweb secure-web
helm list
kubectl get pods,svc,sa,role,rolebinding
```

## 3. Upgrade (revision 2)
```
helm upgrade myweb secure-web --set replicaCount=2 --set image.tag=1.27-alpine
helm history myweb
kubectl get pods
```

## 4. Bad upgrade, then rollback (revisions 3 and 4)
```
helm upgrade myweb secure-web --set replicaCount=2 --set image.tag=doesnotexist
kubectl get pods                      # new Pod: ImagePullBackOff, old Pods keep serving
helm rollback myweb 2
helm history myweb
kubectl get pods
```

## 5. RBAC: least privilege
```
kubectl auth can-i list pods     --as=system:serviceaccount:default:myweb-viewer   # yes
kubectl auth can-i delete pods   --as=system:serviceaccount:default:myweb-viewer   # no
kubectl auth can-i list secrets  --as=system:serviceaccount:default:myweb-viewer   # no
kubectl auth can-i list pods -n kube-system --as=system:serviceaccount:default:myweb-viewer   # no
kubectl auth can-i --list --as=system:serviceaccount:default:myweb-viewer
kubectl get pods --as=system:serviceaccount:default:myweb-viewer
kubectl delete pod <pod-name> --as=system:serviceaccount:default:myweb-viewer     # Forbidden
```

## 6. Clean up
```
helm uninstall myweb
minikube stop
```
