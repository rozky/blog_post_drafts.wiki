# Kubernetes Aliases 


```bash
alias k="kubectl"
alias kp="k get pods --sort-by=.metadata.name"
alias kpa="k get pods --all-namespaces"
alias kgd="k get deployments"
alias kgn="k get namespaces"
alias kgs="k get secrets"
alias kgss="k get sealedsecret.bitnami.com"
alias kgcm="k get configmaps"
alias c="kubectx"

kdp() {
  k describe pod "$1"
}

kds() {
  k describe service "$1"
}

kecm() {
  k edit configmap "$1"
}

kes() {
  k edit secret "$1"
}

kpy() {
  k get pod "$1" -o yaml
}

kex() {
  k exec -it "$1" -- /bin/bash
}

kl() {
  k logs -f "$1"
}

kc() {
  kubectx "$1"
}
```