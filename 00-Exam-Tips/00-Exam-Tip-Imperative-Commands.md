# Exam Tip — Imperative Commands & Dry Run

Avoid writing YAML from scratch in the exam. Use `--dry-run=client -o yaml` to generate a template, tweak it, then apply.

## Editing Pods and Deployments

### What you CAN edit on a running Pod
Only these fields are editable in-place:
- `spec.containers[*].image`
- `spec.initContainers[*].image`
- `spec.activeDeadlineSeconds`
- `spec.tolerations`

Everything else (env vars, resource limits, service accounts, etc.) **cannot be changed on a running pod**.

### To change an immutable pod field — 2 options

**Option 1 — kubectl edit (auto-saves temp file)**
```bash
kubectl edit pod webapp
# make changes, try to save → will be denied
# Kubernetes saves your edits to a temp file, e.g. /tmp/kubectl-edit-ccvrq.yaml

kubectl delete pod webapp
kubectl create -f /tmp/kubectl-edit-ccvrq.yaml
```

**Option 2 — export, edit, recreate**
```bash
kubectl get pod webapp -o yaml > my-new-pod.yaml
vi my-new-pod.yaml
kubectl delete pod webapp
kubectl create -f my-new-pod.yaml
```

**Option 3 — replace in one step**
```bash
kubectl get pod webapp -o yaml > my-new-pod.yaml
vi my-new-pod.yaml
kubectl replace --force -f my-new-pod.yaml
# --force = delete the existing pod, then create it again from the file
```

### Editing Deployments — always easy
Any field in the pod template can be edited directly. The deployment automatically kills and recreates pods with the new spec.
```bash
kubectl edit deployment my-deployment
```

---

## Pods

```bash
# Create directly
kubectl run nginx --image=nginx

# Generate YAML without creating
kubectl run nginx --image=nginx --dry-run=client -o yaml
```

### More `kubectl run` flags

```bash
# Port, labels, env vars, namespace
kubectl run nginx --image=nginx --port=80 --labels=app=web,tier=frontend --env=MODE=prod -n dev

# Pod + a ClusterIP Service with the same name, in one command
kubectl run nginx --image=nginx --port=80 --expose

# Arguments after "--" become the container's args
kubectl run busybox --image=busybox --restart=Never --dry-run=client -o yaml -- sleep 3600

# With --command, they become the container's command instead
kubectl run busybox --image=busybox --restart=Never --dry-run=client -o yaml --command -- sh -c "echo hi; sleep 3600"

# Throwaway test pod, deleted when you exit
kubectl run tmp --rm -it --restart=Never --image=busybox:1.28 -- sh
```

| Flag | Meaning |
|---|---|
| `--image` | Container image |
| `--port` | Sets `containerPort` (and the Service port when used with `--expose`) |
| `--labels=a=b,c=d` | Pod labels (short form `-l`) |
| `--env=KEY=VALUE` | One env var; repeat the flag for more |
| `--restart=Never` | `restartPolicy: Never` (`kubectl run` always creates a Pod) |
| `--expose` | Also create a ClusterIP Service (needs `--port`) |
| `--` | Everything after it is the container's args |
| `--command` | Treat what comes after `--` as the command instead of args |

> [!note]
> `kubectl run` no longer has flags for resource requests/limits or service account. Generate YAML with `--dry-run=client -o yaml` and add them, or set them afterwards on a Deployment with `kubectl set` (below).

## Deployments

```bash
# Create directly
kubectl create deployment nginx --image=nginx

# With replicas
kubectl create deployment nginx --image=nginx --replicas=4

# Scale existing deployment
kubectl scale deployment nginx --replicas=4

# Generate YAML without creating
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml

# Save to file, edit, then apply
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx-deployment.yaml
kubectl apply -f nginx-deployment.yaml
```

### Changing a Deployment without editing YAML

```bash
# Change the image (container name = image name when made with "create deployment")
kubectl set image deployment/nginx nginx=nginx:1.27

# Requests and limits (-c picks the container)
kubectl set resources deployment nginx -c nginx --requests=cpu=100m,memory=128Mi --limits=cpu=200m,memory=256Mi

# Env vars: one value, or every key from a ConfigMap/Secret
kubectl set env deployment/nginx MODE=prod
kubectl set env deployment/nginx --from=configmap/app-cfg
kubectl set env deployment/nginx --from=secret/db-cred

# Service account
kubectl set serviceaccount deployment nginx app-sa

# Expose port in the template while creating
kubectl create deployment nginx --image=nginx --replicas=3 --port=80
```

### Autoscaling (HPA)

```bash
kubectl autoscale deployment nginx --min=2 --max=5 --cpu-percent=80
kubectl get hpa
```

Creates a HorizontalPodAutoscaler (needs metrics-server). `--cpu-percent` is the long-standing flag; some newer kubectl versions mark it deprecated in favour of `--cpu`. `kubectl autoscale --help` shows what your version accepts. For memory targets or custom behaviour, generate YAML and edit it (`autoscaling/v2`).

### Rollouts

```bash
kubectl rollout status deployment/nginx            # wait until the rollout finishes (or fails)
kubectl rollout history deployment/nginx           # list revisions
kubectl rollout history deployment/nginx --revision=2   # details of one revision
kubectl rollout undo deployment/nginx              # back to the previous revision
kubectl rollout undo deployment/nginx --to-revision=1   # back to a specific revision
kubectl rollout restart deployment/nginx           # recreate all pods (e.g. to pick up a changed ConfigMap)
kubectl rollout pause deployment/nginx             # stop rolling out changes
kubectl rollout resume deployment/nginx

# Record why a revision exists (shows in CHANGE-CAUSE; replaces the old --record flag)
kubectl annotate deployment nginx kubernetes.io/change-cause="update to nginx 1.27"
```

`rollout` also works on DaemonSets and StatefulSets.

---

## Services

### ClusterIP

```bash
# Best option — auto-uses pod's labels as selectors
kubectl expose pod redis --port=6379 --name=redis-service --dry-run=client -o yaml

# Alternative — does NOT use pod labels (assumes app=redis); avoid unless labels match
kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml
```

### NodePort

```bash
# Best option — auto-uses pod's labels as selectors, BUT cannot set nodePort directly
kubectl expose pod nginx --type=NodePort --port=80 --name=nginx-service --dry-run=client -o yaml
# → save to file, manually add nodePort, then kubectl apply

# Alternative — can set nodePort, BUT does NOT use pod labels as selectors
kubectl create service nodeport nginx --tcp=80:80 --node-port=30080 --dry-run=client -o yaml
```

> **Rule of thumb:** prefer `kubectl expose` (gets selectors right). If you need a specific `nodePort`, use `kubectl expose --dry-run=client -o yaml > svc.yaml`, add `nodePort` manually, then apply.

### More Service options

```bash
# Expose a Deployment (uses the Deployment's selector)
kubectl expose deployment nginx --port=80 --target-port=8080 --name=nginx-svc

# LoadBalancer / UDP
kubectl expose deployment nginx --type=LoadBalancer --port=80
kubectl expose deployment dns --port=53 --protocol=UDP

# Headless Service (no ClusterIP; DNS returns the pod IPs)
kubectl create service clusterip db --clusterip="None" --tcp=5432:5432

# ExternalName (DNS alias to an outside name)
kubectl create service externalname ext-db --external-name=db.example.com

# Did the selector match any pods? Empty = wrong labels
kubectl get endpoints nginx-svc
kubectl get endpointslices -l kubernetes.io/service-name=nginx-svc
```

| Flag | Meaning |
|---|---|
| `--port` | Port the Service listens on |
| `--target-port` | Port on the pod to forward to (defaults to `--port`) |
| `--type` | `ClusterIP` (default), `NodePort`, `LoadBalancer` |
| `--protocol` | `TCP` (default), `UDP`, `SCTP` |
| `--name` | Service name (defaults to the exposed object's name) |

---

## Ingress and Gateway API

```bash
# Host + path → service:port. A trailing * = pathType Prefix; without it = Exact
kubectl create ingress web --class=nginx --rule="shop.example.com/cart*=cart-svc:80"

# Several rules
kubectl create ingress web --class=nginx \
  --rule="shop.example.com/cart*=cart-svc:80" \
  --rule="shop.example.com/pay*=pay-svc:8080"

# TLS (secret must exist)
kubectl create ingress web --class=nginx --rule="shop.example.com/*=web-svc:443,tls=web-tls"

kubectl get ingressclass
```

Gateway API has no `kubectl create` shortcut. Copy YAML from the Gateway API docs and edit it. Inspect with:

```bash
kubectl get gatewayclass
kubectl get gateway,httproute -A
kubectl describe httproute web     # Status shows whether the route was accepted by the Gateway
```

---

## ConfigMaps and Secrets

```bash
# ConfigMap from literal values
kubectl create configmap app-cfg --from-literal=MODE=prod --from-literal=LOG_LEVEL=debug

# From a file (key = file name) or with your own key name
kubectl create configmap app-cfg --from-file=app.conf
kubectl create configmap app-cfg --from-file=config=app.conf

# From an env file (KEY=VALUE per line)
kubectl create configmap app-cfg --from-env-file=app.env

# Generic Secret (kubectl does the base64 encoding)
kubectl create secret generic db-cred --from-literal=user=admin --from-literal=password=pass

# TLS Secret
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key

# Registry credentials for imagePullSecrets
kubectl create secret docker-registry regcred --docker-server=registry.example.com \
  --docker-username=me --docker-password=secret --docker-email=me@example.com

# Read a Secret value back
kubectl get secret db-cred -o jsonpath='{.data.password}' | base64 -d
```

---

## Namespaces

```bash
kubectl create namespace dev
kubectl config set-context --current --namespace=dev    # make dev the default for your context
kubectl get pods -A                                     # all namespaces
```

---

## Jobs and CronJobs

```bash
# Job (runs to completion)
kubectl create job pi --image=perl:5.34 -- perl -Mbignum=bpi -wle 'print bpi(200)'

# CronJob (schedule in cron format: minute hour day month weekday)
kubectl create cronjob backup --image=busybox --schedule="*/5 * * * *" -- sh -c 'date'

# Run a CronJob once, right now
kubectl create job backup-manual --from=cronjob/backup
```

`completions`, `parallelism`, `backoffLimit` and `activeDeadlineSeconds` have no flags: use `--dry-run=client -o yaml` and add them.

---

## Labels, annotations, taints, node maintenance

```bash
kubectl label pod web env=prod                  # add
kubectl label pod web env=staging --overwrite   # change an existing label
kubectl label pod web env-                      # remove (key followed by -)
kubectl label node node01 disktype=ssd          # for nodeSelector / affinity

kubectl annotate pod web owner=team-a
kubectl annotate pod web owner-

kubectl taint nodes node01 dedicated=gpu:NoSchedule     # add
kubectl taint nodes node01 dedicated=gpu:NoSchedule-    # remove (same string + -)
kubectl taint nodes node01 dedicated-                   # remove every taint with this key
kubectl describe node node01 | grep -i taint            # check

kubectl cordon node01                                   # no new pods scheduled
kubectl drain node01 --ignore-daemonsets --delete-emptydir-data   # evict pods + cordon
kubectl uncordon node01                                 # schedulable again
```

| Taint effect | Meaning |
|---|---|
| `NoSchedule` | New pods without a matching toleration aren't scheduled here |
| `PreferNoSchedule` | Scheduler tries to avoid it, but may still use it |
| `NoExecute` | Also evicts running pods that don't tolerate it |

`drain` refuses pods not managed by a controller (bare pods) unless you add `--force`; those pods are deleted, not recreated.

---

## RBAC and service accounts

```bash
kubectl create serviceaccount app-sa -n dev

# Role (namespaced) and ClusterRole (cluster-wide)
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev
kubectl create role web-editor --verb=get,update --resource=deployments --resource-name=web -n dev
kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes

# Bindings: who gets the role
kubectl create rolebinding pod-reader-jane --role=pod-reader --user=jane -n dev
kubectl create rolebinding pod-reader-sa --role=pod-reader --serviceaccount=dev:app-sa -n dev
kubectl create rolebinding view-team --clusterrole=view --group=dev-team -n dev   # ClusterRole, but only in dev
kubectl create clusterrolebinding node-reader-jane --clusterrole=node-reader --user=jane

# Check permissions
kubectl auth can-i list pods --as=jane -n dev
kubectl auth can-i list pods --as=system:serviceaccount:dev:app-sa -n dev
kubectl auth can-i --list --as=jane -n dev       # everything jane can do in dev

# Short-lived token for a service account
kubectl create token app-sa -n dev
```

| Flag | Meaning |
|---|---|
| `--verb` | Actions: `get,list,watch,create,update,patch,delete` (or `*`) |
| `--resource` | Resource types; use `deployments.apps` style if a name is ambiguous |
| `--resource-name` | Limit to specific object names |
| `--user` / `--group` | Matches a certificate's CN / O |
| `--serviceaccount=ns:name` | Note the `namespace:name` format |

---

## Other objects with create commands

```bash
kubectl create quota dev-quota --hard=pods=10,requests.cpu=4,requests.memory=8Gi -n dev
kubectl create pdb web-pdb --selector=app=web --min-available=1
kubectl create priorityclass high --value=1000 --description="critical apps"
```

PV, PVC, StorageClass, NetworkPolicy, LimitRange, StatefulSet, DaemonSet and CRDs have **no** create command. Copy YAML from the docs. For a DaemonSet, a common trick: generate a Deployment with `--dry-run=client -o yaml`, change `kind` to `DaemonSet`, and delete `replicas`, `strategy` and `status`.

---

## Debugging pods and nodes

```bash
# Logs
kubectl logs web                      # main container
kubectl logs web -c sidecar           # a specific container (-c)
kubectl logs web -p                   # the PREVIOUS (crashed) container instance
kubectl logs web -f                   # follow live
kubectl logs web --tail=50 --since=10m --timestamps
kubectl logs -l app=web --all-containers    # all pods with a label
kubectl logs deploy/web               # a pod picked from the Deployment

# Run commands inside
kubectl exec web -- cat /etc/resolv.conf
kubectl exec -it web -c sidecar -- sh

# State and events
kubectl describe pod web
kubectl get events -n dev --sort-by=.metadata.creationTimestamp
kubectl get events --field-selector involvedObject.name=web
kubectl get pods -w                   # watch for changes (Ctrl+C to stop)

# Wait for a condition
kubectl wait --for=condition=Ready pod/web --timeout=60s

# Debug containers
kubectl debug web -it --image=busybox:1.28 --target=web    # ephemeral container sharing web's processes
kubectl debug node/node01 -it --image=busybox:1.28         # shell on the node; host disk mounted at /host

# Reach a pod/service from your terminal
kubectl port-forward svc/web 8080:80      # localhost:8080 → service port 80
kubectl port-forward pod/web 8080:80

# Copy files (needs tar inside the container)
kubectl cp web:/var/log/app.log ./app.log
kubectl cp ./config.yaml web:/tmp/config.yaml
```

> [!tip] CKA Exam
> For a CrashLoopBackOff pod, `kubectl logs <pod> -p` is usually the answer: the current container just restarted, so its own logs are often empty. Check `kubectl describe pod` for the exit code and the Events section.

---

## Applying, changing and deleting

```bash
kubectl apply -f file.yaml           # create or update (declarative)
kubectl apply -f ./manifests/        # every file in a folder
kubectl create -f file.yaml          # create only; fails if it already exists
kubectl replace --force -f file.yaml # delete + recreate
kubectl diff -f file.yaml            # preview what apply would change

# Patch a field without opening an editor
kubectl patch deployment web -p '{"spec":{"replicas":3}}'
kubectl patch deployment web --type=json -p '[{"op":"replace","path":"/spec/replicas","value":3}]'

kubectl delete -f file.yaml
kubectl delete pod web --force --grace-period=0     # immediately
kubectl delete pods -l app=web                      # by label
kubectl delete pods --all -n test
```

---

## Cluster info, contexts and discovery

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context cluster2
kubectl config view --minify            # only the current context's details
kubectl --kubeconfig=/root/other.kubeconfig get nodes

kubectl cluster-info
kubectl version
kubectl get nodes -o wide
kubectl get all -n dev                  # common workload types (not literally everything)

kubectl api-resources                   # every type: short name, API group, namespaced or not
kubectl api-resources --namespaced=false
kubectl api-versions
kubectl explain deployment.spec.strategy
kubectl get crd                         # installed CustomResourceDefinitions

kubectl certificate approve jane        # CSRs
kubectl certificate deny jane
```

> [!tip] CKA Exam
> When a task involves a resource you're not sure about (Gateway API, a CRD from an operator), `kubectl api-resources | grep -i <name>` gives the exact kind, short name and API group, and `kubectl explain <kind>.spec` shows the fields.

---

## The General Pattern

```bash
kubectl <command> <flags> --dry-run=client -o yaml > file.yaml
# edit file.yaml as needed
kubectl apply -f file.yaml
```

> [!tip] CKA Exam
> - `--dry-run=client` = validate locally, don't send to cluster
> - `-o yaml` = output the resource definition as YAML
> - `kubectl expose` auto-inherits pod labels as selectors — `kubectl create service` does not
> - Bookmarks for exam:
>   - https://kubernetes.io/docs/reference/kubectl/conventions/
>   - https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands
