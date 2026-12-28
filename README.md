# Argo CD rollback demo

## 1. Push to GitHub
Create an empty public repo named `argocd-rollback-demo`, then:

    git init -b main
    git add .
    git commit -m "version 1"
    git remote add origin https://github.com/manojkumarsahoo-dev/argocd-rollback-demo.git
    git push -u origin main

## 2. Install Argo CD (skip if installed)

    kubectl create namespace argocd
    kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
    kubectl -n argocd rollout status deploy/argocd-server
    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
    kubectl -n argocd port-forward svc/argocd-server 8080:443

Open https://localhost:8080 (user: admin).

## 3. Deploy version 1
In a new terminal:

    kubectl apply -f argocd/application.yaml

In the UI open demo-app, click SYNC, then SYNCHRONIZE.

    kubectl -n demo port-forward svc/demo-app 9090:80
    curl http://localhost:9090      # VERSION 1

## 4. Update to version 2, then 3

    sed -i 's/VERSION 1/VERSION 2/' k8s/app.yaml
    git commit -am "version 2" && git push

In the UI: REFRESH, then SYNC. Repeat for version 3:

    sed -i 's/VERSION 2/VERSION 3/' k8s/app.yaml
    git commit -am "version 3" && git push

Restart the 9090 port-forward after each sync, then curl again.

## 5. Rollback
UI: demo-app > HISTORY AND ROLLBACK > pick the "version 2" or "version 1"
entry > menu (three dots) > Rollback.

The app will show OutOfSync. That is expected: the cluster has the old
version, Git still has version 3. Clicking SYNC brings version 3 back.

## 6. Permanent rollback (usual GitOps way)

    git revert --no-edit HEAD
    git push

Then REFRESH and SYNC. This undoes the last commit with a new commit.
