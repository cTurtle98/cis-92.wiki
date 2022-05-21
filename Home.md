Welcome to the cis-92 wiki!

full production deployment commands
```ShellSession

 kubectl apply -f deployment/postgres-pvc.yaml
 kubectl apply -f deployment/postgres-pod.yaml
 kubectl apply -f deployment/postgres-service.yaml

#helm repo add bitnami https://charts.bitnami.com/bitnami
#helm install helm-postgres bitnami/postgres --values deployment/values-postgres.yaml --debug --dry-run

kubectl apply -f deployment/mysite-pvc.yaml
kubectl apply -f deployment/mysite-pod.yaml
kubectl apply -f deployment/mysite-service.yaml

kubectl apply -f deployment/ingress.yaml

helm repo add external-dns https://kubernetes-sigs.github.io/external-dns/
helm repo update
helm install external-dns external-dns/external-dns --values deployment/values-external-dns.yaml

helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager --version v1.7.1 --values deployment/values-cert-manager.yaml

kubectl apply -f deployment/cluster-issuer.yaml
```


full production delete commands
```bash

kubectl delete all --all

helm uninstall helm-postgres
helm uninstall external-dns 
helm uninstall cert-manager

kubectl delete pvc/db
kubectl delete pvc/postgres
```