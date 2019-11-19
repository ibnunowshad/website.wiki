## Kubernetes Master

1. Initialize cluster master node:
`kubeadmin init --apiserver-advertise-address $(hostname -i)`

1. Initialize cluster networking:

```
kubectls apply -h kube-system -f \"https://cloud.cwave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
```

1. (Optional) create an nginx deployment:
`kubectls apply -f https://raw.githubusercontent.com/kuberneetes/website/master/content/cn/doc/user-giude/nginx.app.yaml`