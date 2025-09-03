To install helm 
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

helm version ---> to see the version
  
helm repo add bitnami http://charts.bitnami.com/bitnami
  
helm repo update
helm search repo nginx
  
  
helm install my-nginx bitnami/nginx
  
helm list
helm status my-nginx
helm upgrade my-nginx bitnami/nginx -f custom-values.yaml
helm rollback my-nginx 1 Revision value
  
  
helm install my-nginx .
kubectl get all
vi values.yaml
helm upgrade my-nginx .
kubectl get all
helm uninstall my-nginx
mv values.yml dev-values.yml
ls -la
mv values.yaml dev-values.yaml
ls -la
cp dev-values.yaml qa-values.yaml
cp qa-values.yaml ppd-values.yaml
kubectl create ns dev
kubectl create ns qa
kubectl create ns ppd
kubectl get ns
helm install dev-nginx . -f dev-values.yaml --namespace dev
helm install qa-nginx . -f dev-values.yaml --namespace qa
helm install ppd-nginx . -f dev-values.yaml --namespace ppd
helm list
helm list --namespace dev
helm list --namespace qa
helm list --namespace ppd
kubectl get all -n dev
