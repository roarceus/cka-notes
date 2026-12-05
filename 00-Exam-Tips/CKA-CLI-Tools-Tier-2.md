# CKA CLI Tools – Tier 2 (troubleshooting and cluster admin)

Tools for working **on the nodes themselves**: services, logs, containers, packages, kernel settings, Helm, Kustomize, kubeadm, and etcd. Numbering continues from Tier 1.

---

## Background: what actually runs on a node

You need this picture, or the tools won't make sense.

```
┌─────────────────────── Control plane node ───────────────────────┐
│  systemd (Linux service manager)                                  │
│   ├── containerd   ← container runtime (runs containers)          │
│   └── kubelet      ← Kubernetes agent, a normal Linux service     │
│          │                                                        │
│          └── reads /etc/kubernetes/manifests/ and starts:         │
│                kube-apiserver, etcd, kube-scheduler,              │
│                kube-controller-manager   (static pods)            │
└───────────────────────────────────────────────────────────────────┘
```

- **kubelet and containerd are Linux services**, not pods. You manage them with `systemctl` and read their logs with `journalctl`.
- **The control plane components are containers** started by the kubelet. If the API server is down, `kubectl` can't help you, so you look at the containers directly with `crictl`.

That gives the standard troubleshooting order:

> [!tip] CKA Exam – broken cluster workflow
> 1. `kubectl get nodes` hangs or errors → the API server is likely down.
> 2. `systemctl status kubelet` → is the kubelet running?
> 3. `journalctl -u kubelet` → why not?
> 4. `crictl ps -a | grep kube-apiserver` → is the API server container running, or exiting?
> 5. `crictl logs <id>` → why is it crashing?
> 6. Fix the file (usually in `/etc/kubernetes/manifests/` or `/var/lib/kubelet/config.yaml`), restart what's needed, check again.

All of these need root: `sudo -i` first.

---

## 6. systemctl – manage Linux services

**systemd** is the program that starts and supervises services on Linux. **systemctl** is the command you use to talk to it. A service is described by a **unit file** (e.g. `kubelet.service`).

### 6.1 Commands

| Command | Meaning |
|---|---|
| `systemctl status kubelet` | Is it running? Shows state, recent log lines |
| `systemctl start kubelet` | Start it now |
| `systemctl stop kubelet` | Stop it now |
| `systemctl restart kubelet` | Stop + start (use after changing its config) |
| `systemctl enable kubelet` | Start automatically at every boot |
| `systemctl disable kubelet` | Don't start at boot |
| `systemctl enable --now kubelet` | Enable at boot **and** start right now |
| `systemctl daemon-reload` | Re-read unit files after you edited one |
| `systemctl is-active kubelet` | Prints just `active` or `inactive` |
| `systemctl cat kubelet` | Print the unit file and all its add-on files (drop-ins) |
| <code>systemctl list-units --type=service &#124; grep -E 'kube&#124;containerd'</code> | List running services and filter |

`.service` is optional: `kubelet` = `kubelet.service`.

### 6.2 Reading `systemctl status`

```
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/lib/systemd/system/kubelet.service; enabled; preset: enabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: activating (auto-restart) (Result: exit-code) since ...
   Main PID: 1234 (code=exited, status=1/FAILURE)
```

| Line | What to look for |
|---|---|
| `Loaded: ... enabled` | `enabled` = starts at boot. `disabled` = it won't come back after a reboot. |
| `Drop-In:` | Extra config files layered on top of the unit. kubeadm puts the kubelet's startup flags here. |
| `Active: active (running)` | Healthy |
| `Active: inactive (dead)` | Stopped. Someone ran `stop`, or it never started. |
| `Active: activating (auto-restart)` / `failed` | It keeps crashing. Go to `journalctl`. |

Press `q` to exit the status view if it opens in a pager.

### 6.3 When do I need `daemon-reload`?

- You edited a **unit file or drop-in** (e.g. `10-kubeadm.conf`) → `systemctl daemon-reload && systemctl restart kubelet`
- You edited the **kubelet's own config** (`/var/lib/kubelet/config.yaml`) → only `systemctl restart kubelet`

Running `daemon-reload` when it isn't needed is harmless, so when in doubt, do both.

> [!tip] CKA Exam
> A classic task: a node is `NotReady` because the kubelet is stopped or disabled. Fix: `ssh` to the node, `sudo -i`, `systemctl enable --now kubelet`, then check `k get nodes` from the base host. `enable` matters because a stopped-and-disabled service won't survive a reboot.

---

## 7. journalctl – read service logs

systemd collects every service's output into one log called the **journal**. `journalctl` reads it.

| Command | Meaning |
|---|---|
| `journalctl -u kubelet` | Logs of the kubelet unit only (`-u` = unit). Oldest first, opens in a pager. |
| `journalctl -u kubelet -e` | Same, but jump to the **end** (newest) |
| `journalctl -u kubelet -f` | **Follow**: keep printing new lines live. `Ctrl+C` to stop. |
| `journalctl -u kubelet -n 50` | Only the last 50 lines |
| `journalctl -u kubelet --no-pager` | Print straight to the terminal (no pager), so you can pipe it |
| `journalctl -u kubelet --since "10 min ago"` | Only recent entries |
| `journalctl -u kubelet -p err` | Only error-level messages and worse |

Combine with pipes:

```bash
journalctl -u kubelet --no-pager | tail -50
journalctl -u kubelet --no-pager | grep -i error | tail -20
```

`tail -50` keeps the last 50 lines. Errors at the end are the most recent ones, which is usually what you want.

Typical messages and what they mean:

| Message contains | Likely cause |
|---|---|
| `failed to load Kubelet config file /var/lib/kubelet/config.yaml` | Typo or wrong path in kubelet config |
| `unable to load client CA file` | Wrong certificate path in kubelet config |
| `connection refused` to `:6443` | API server is down (look at it with crictl) |
| `failed to run Kubelet: ... cgroup driver` | kubelet and containerd disagree on cgroup driver |
| `no such file or directory` | A path in some config is wrong |

---

## 8. crictl – look at containers directly

**crictl** talks to the container runtime (containerd) through the **CRI** (Container Runtime Interface). It works even when the API server is dead. Docker is not installed on the exam nodes, so `docker ps` won't work; crictl is the replacement.

Two levels:

- **Pod sandbox** = the "box" for a pod (shared network). `crictl pods`
- **Container** = the actual process inside it. `crictl ps`

### 8.1 Commands

| Command | Meaning |
|---|---|
| `crictl ps` | Running containers |
| `crictl ps -a` | **All** containers, including exited ones. Use this for crashing components. |
| `crictl ps --name kube-apiserver` | Only containers whose name matches |
| <code>crictl ps -a &#124; grep apiserver</code> | Same idea using grep |
| `crictl logs <container-id>` | Logs of that container |
| `crictl logs --tail 20 <id>` | Only the last 20 lines |
| `crictl inspect <id>` | Full details (JSON): image, mounts, exit code, state |
| `crictl pods` | List pod sandboxes |
| `crictl images` | Images on this node |
| `crictl pull nginx:1.27` | Download an image |
| `crictl rmi <image>` | Delete an image |
| `crictl info` | Runtime status and config |

You only need the first few characters of an ID, as long as they're unique: `crictl logs 3f2a`.

### 8.2 Reading `crictl ps -a`

```
CONTAINER   IMAGE        CREATED          STATE    NAME             ATTEMPT  POD ID
3f2a9c...   a1b2c3...    20 seconds ago   Exited   kube-apiserver   7        9d8e...
```

| Column | Meaning |
|---|---|
| `STATE` | `Running` or `Exited` |
| `ATTEMPT` | How many times it has been restarted. A high number = crash loop. |
| `NAME` | Container name (matches the container name in the manifest) |

Workflow:

```bash
crictl ps -a | grep kube-apiserver     # get the ID of the latest attempt
crictl logs 3f2a                       # read why it died
```

If the API server container doesn't appear at all, the manifest is probably invalid YAML, so the kubelet couldn't even create it. Check `journalctl -u kubelet` instead, or the log files in `/var/log/pods/` (section 9).

`crictl` knows where containerd is from `/etc/crictl.yaml` (`runtime-endpoint: unix:///run/containerd/containerd.sock`). If crictl complains it can't connect, check that file.

---

## 9. File navigation and the paths you must know

### 9.1 Commands

| Command                             | Meaning                                                                      |
| ----------------------------------- | ---------------------------------------------------------------------------- |
| `pwd`                               | Print the folder you're in                                                   |
| `cd /etc/kubernetes`                | Change folder. `cd ..` = up one level, `cd ~` = your home folder             |
| `ls -l`                             | List files with details (`-l` = long format: permissions, owner, size, date) |
| `ls -la`                            | Also show hidden files (names starting with `.`)                             |
| `cat file`                          | Print a whole file                                                           |
| `less file`                         | Scrollable view. `/word` search, `q` quit.                                   |
| `head -n 20 file`                   | First 20 lines                                                               |
| `tail -n 20 file`                   | Last 20 lines                                                                |
| `tail -f file`                      | Follow a file as it grows (live logs). `Ctrl+C` to stop.                     |
| `find / -name "*.conf" 2>/dev/null` | Search the whole disk for files by name                                      |
| `cp a b` / `mv a b`                 | Copy / move (also used to rename)                                            |

In the `find` command, `/` = start at the top of the disk, `-name "*.conf"` = names ending in `.conf` (`*` = anything), and `2>/dev/null` = throw away "permission denied" errors (`/dev/null` is a bin that discards everything).

### 9.2 Paths (kubeadm clusters)

| Path                                 | What's there                                                                                                |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `/etc/kubernetes/manifests/`         | Static pod YAMLs: `kube-apiserver.yaml`, `etcd.yaml`, `kube-scheduler.yaml`, `kube-controller-manager.yaml` |
| `/etc/kubernetes/admin.conf`         | Admin kubeconfig (what `~/.kube/config` is copied from)                                                     |
| `/etc/kubernetes/kubelet.conf`       | The kubelet's own kubeconfig for talking to the API server                                                  |
| `/etc/kubernetes/pki/`               | Cluster certificates: `ca.crt`, `apiserver.crt`, ... and `etcd/` for etcd's                                 |
| `/var/lib/kubelet/config.yaml`       | Kubelet settings: `staticPodPath`, `clusterDNS`, `cgroupDriver`, CA file path                               |
| `/var/lib/kubelet/kubeadm-flags.env` | Extra kubelet startup flags written by kubeadm                                                              |
| `/var/lib/etcd/`                     | etcd's database files                                                                                       |
| `/var/log/pods/`                     | Container log files, one folder per pod: `<namespace>_<pod>_<uid>/<container>/0.log`                        |
| `/var/log/containers/`               | Shortcuts (symlinks) to the same logs, one per container                                                    |
| `/etc/cni/net.d/`                    | CNI (pod network) config files                                                                              |
| `/opt/cni/bin/`                      | CNI plugin programs                                                                                         |
| `/etc/containerd/config.toml`        | containerd config (e.g. `SystemdCgroup = true`)                                                             |
| `/etc/crictl.yaml`                   | Tells crictl how to reach containerd                                                                        |
| `~/.kube/config`                     | Your kubeconfig (clusters, users, contexts)                                                                 |

Reading API server logs straight from disk when it's crashing:

```bash
ls /var/log/pods/ | grep apiserver
tail -n 30 /var/log/pods/kube-system_kube-apiserver-controlplane_*/kube-apiserver/*.log
```

The `*` fills in the parts of the name you don't want to type.

> [!tip] CKA Exam
> Check where the kubelet looks for static pods: `grep staticPodPath /var/lib/kubelet/config.yaml`. A "the static pod isn't being created" task often comes down to a wrong path there, or the file being in the wrong folder.

---

## 10. Helm – package manager for Kubernetes

### 10.1 Vocabulary

| Word | Meaning |
|---|---|
| **Chart** | A package: a folder of YAML templates with placeholders, plus default settings |
| **Values** | The settings that fill the placeholders (replica count, image tag, ...). Defaults live in the chart's `values.yaml`. |
| **Release** | One installed copy of a chart in your cluster, with a name you choose. You can install the same chart twice as two releases. |
| **Repository (repo)** | A website that hosts charts |
| **Revision** | Every install/upgrade/rollback of a release gets a number: 1, 2, 3... |

### 10.2 Repos

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami   # nickname + URL
helm repo update                                           # refresh the list of charts
helm repo list                                             # which repos are added
helm search repo nginx                                     # find charts in added repos
helm search repo bitnami/nginx --versions                  # every available version
```

### 10.3 Install

```bash
helm install web bitnami/nginx -n web --create-namespace --version 18.1.0 --set replicaCount=3
```

| Piece | Meaning |
|---|---|
| `helm install` | Create a new release |
| `web` | Release name (your choice) |
| `bitnami/nginx` | Chart: `<repo nickname>/<chart name>`. Can also be a local folder like `./mychart`. |
| `-n web` | Namespace to install into |
| `--create-namespace` | Create that namespace if it doesn't exist |
| `--version 18.1.0` | Chart version (not the app version). Without it, the latest. |
| `--set replicaCount=3` | Override one value. Nested values use dots: `--set image.tag=1.27` |

Other ways to set values:

```bash
helm install web bitnami/nginx -f my-values.yaml       # values from a file (-f = --values)
helm show values bitnami/nginx > defaults.yaml         # see every setting the chart accepts
helm show values bitnami/nginx | grep -i -A3 service   # find a specific setting
```

If you use both `-f` and `--set`, `--set` wins.

### 10.4 See what's installed

| Command | Meaning |
|---|---|
| `helm list -n web` | Releases in namespace web (`ls` also works) |
| `helm list -A` | Releases in all namespaces |
| `helm list -A -a` | Also show releases that failed or are stuck pending |
| `helm status web -n web` | State of one release + its notes |
| `helm history web -n web` | Every revision, with status and description |
| `helm get values web -n web` | Values **you** set (not the defaults) |
| `helm get manifest web -n web` | The actual YAML Helm applied |

Helm's `-n` refers to where the **release** lives. If you forget it, Helm looks in `default` and says the release doesn't exist.

### 10.5 Change, undo, remove

```bash
helm upgrade web bitnami/nginx -n web --set replicaCount=5     # new revision
helm upgrade --install web bitnami/nginx -n web                # install if missing, else upgrade
helm rollback web 1 -n web                                     # go back to revision 1
helm uninstall web -n web                                      # remove the release and its objects
```

Watch the values on upgrade: if you pass **any** `--set` or `-f`, values you set in earlier revisions but don't repeat go back to the chart defaults. Add `--reuse-values` to keep the old ones and change only what you pass. (If you pass no values at all, Helm reuses the previous release's values.) Check with `helm get values` afterwards.

### 10.6 Render without installing

```bash
helm template web bitnami/nginx --set replicaCount=3 > out.yaml   # just print the YAML
helm install web bitnami/nginx --dry-run                          # simulate install
helm pull bitnami/nginx --untar                                   # download chart folder to inspect
```

> [!tip] CKA Exam
> Common shapes: install a chart at a given version into a given namespace with some values set, upgrade or roll back a release, find and fix a failed release (`helm list -A -a`, then `helm history`, `helm status`). Always pass `-n`. The Helm docs site is allowed during the exam.

---

## 11. Kustomize – customize YAML without templates

Helm uses templates with placeholders. Kustomize takes **plain YAML** and layers changes on top. It's built into kubectl.

### 11.1 Base and overlays

```
myapp/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    └── prod/
        ├── kustomization.yaml
        └── patch.yaml
```

- **base** = the common YAML.
- **overlay** = an environment-specific set of changes applied on top of the base (prod, dev...).
- Every folder has a **`kustomization.yaml`** saying what to include and what to change.

`base/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
```

`resources` = the files (or folders) to include.

`overlays/prod/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../../base          # start from the base
namespace: prod       # put everything in namespace prod
namePrefix: prod-     # web → prod-web
labels:
- pairs:
    env: prod         # add this label to every object
images:
- name: nginx         # every container using image nginx...
  newTag: "1.27"      # ...now uses nginx:1.27
replicas:
- name: web           # Deployment named web (original name, before prefix)
  count: 5
patches:
- path: patch.yaml    # merge this partial YAML on top
```

`overlays/prod/patch.yaml` only contains the parts you want to change, plus enough to identify the object:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    spec:
      containers:
      - name: web
        resources:
          limits:
            memory: 256Mi
```

Kustomize finds the Deployment `web`, then the container `web`, and adds the limits.

You may still see `commonLabels:` in older examples. It still works but is deprecated in favour of `labels:`.

### 11.2 Commands

| Command | Meaning |
|---|---|
| `k kustomize overlays/prod` | **Preview**: print the final YAML, change nothing |
| `k apply -k overlays/prod` | Build and apply. `-k` = "this is a kustomization folder" (vs `-f` for a file) |
| `k delete -k overlays/prod` | Delete everything it would create |
| `k kustomize overlays/prod > final.yaml` | Save the result to a file |

> [!tip] CKA Exam
> Run `k kustomize <dir>` before `apply -k` and check the output. Most mistakes (wrong path in `resources`, patch not matching because the name or kind is wrong) are obvious in the preview.

---

## 12. kubeadm – build and maintain the cluster

### 12.1 Create and join

```bash
kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=192.168.1.10
```

| Piece | Meaning |
|---|---|
| `kubeadm init` | Turn this machine into a control plane: certs, static pod manifests, kubeconfigs |
| `--pod-network-cidr` | IP range for pods. Must match what your CNI plugin expects. |
| `--apiserver-advertise-address` | This node's IP that the API server listens on |
| `--control-plane-endpoint` | (HA) shared address/load balancer for multiple control planes |
| `--cri-socket` | Which runtime to use, if more than one is installed |

After init, set up kubectl for your user (kubeadm prints this):

```bash
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config
```

Then install a CNI, or nodes stay `NotReady`.

Joining a worker:

```bash
kubeadm token create --print-join-command     # run on control plane: prints the full join command
kubeadm join 192.168.1.10:6443 --token abc.123 --discovery-token-ca-cert-hash sha256:...   # run on worker
```

The token proves the worker is allowed to join; the hash proves the worker is talking to the real control plane. Tokens expire after 24 hours by default, which is why `token create` exists.

### 12.2 Upgrade (one minor version at a time)

**Control plane node:**

```bash
# 1. Point apt at the new minor version's package repo
vim /etc/apt/sources.list.d/kubernetes.list     # change v1.XX to the target minor version

# 2. Upgrade the kubeadm tool
apt-get update
apt-cache madison kubeadm                        # list available versions
apt-mark unhold kubeadm
apt-get install -y kubeadm='1.XX.Y-*'
apt-mark hold kubeadm

# 3. Upgrade the cluster components
kubeadm upgrade plan                             # shows what will change
kubeadm upgrade apply v1.XX.Y

# 4. Upgrade kubelet + kubectl (move workloads off first)
kubectl drain controlplane --ignore-daemonsets
apt-mark unhold kubelet kubectl
apt-get install -y kubelet='1.XX.Y-*' kubectl='1.XX.Y-*'
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon controlplane
```

**Each worker:** same package steps, but use `kubeadm upgrade node` instead of `upgrade plan/apply`. Run `drain` and `uncordon` from a machine where kubectl works (usually the control plane).

| Command | Meaning |
|---|---|
| `kubeadm upgrade plan` | Check what versions you can upgrade to |
| `kubeadm upgrade apply v1.XX.Y` | Upgrade control plane components (first control plane only) |
| `kubeadm upgrade node` | Upgrade the local kubelet config (workers, extra control planes) |
| `kubectl drain <node> --ignore-daemonsets` | Evict pods and mark unschedulable. DaemonSet pods can't move, so they're skipped. |
| `kubectl uncordon <node>` | Allow scheduling again |

`kubeadm upgrade` does **not** upgrade the kubelet. That's why step 4 exists. The `apt` commands are explained in section 13.

### 12.3 Certificates

```bash
kubeadm certs check-expiration      # table of every cert and when it expires
kubeadm certs renew all             # renew everything (or name one: renew apiserver)
```

After renewing, the control plane pods must restart to load the new certs. An easy way: move a manifest out of `/etc/kubernetes/manifests/`, wait ~20 seconds, move it back.

```bash
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate   # check one cert (Tier 3)
```

> [!tip] CKA Exam
> Upgrade tasks are long. The kubernetes.io page "Upgrading kubeadm clusters" has every command; keep it open and follow it in order. Make sure you're on the right node at each step.

---

## 13. apt and dpkg – install software on Ubuntu nodes

- **dpkg** installs a single `.deb` package file you already have. It doesn't download anything.
- **apt** (`apt-get`, `apt-cache`, `apt-mark`) downloads packages from repositories and handles dependencies.

### 13.1 dpkg

| Command | Meaning |
|---|---|
| `dpkg -i file.deb` | Install a package file (`-i` = install) |
| <code>dpkg -l &#124; grep kube</code> | List installed packages, filter (`-l` = list) |
| `dpkg -L cri-dockerd` | List the files a package installed (`-L` = files) |
| `dpkg -S /usr/bin/kubelet` | Which package owns this file (`-S` = search) |
| `dpkg -r pkgname` | Remove a package |

### 13.2 apt

| Command | Meaning |
|---|---|
| `apt-get update` | Refresh the list of available packages (doesn't install anything) |
| `apt-get install -y kubelet` | Install. `-y` = answer "yes" automatically |
| `apt-get install -y kubeadm='1.XX.Y-*'` | Install a specific version. `*` matches the build suffix. |
| `apt-cache madison kubeadm` | List every version available from the repos |
| `apt-mark hold kubelet` | Freeze the version so a normal upgrade won't change it |
| `apt-mark unhold kubelet` | Unfreeze it |
| `apt-mark showhold` | Show frozen packages |

Kubernetes packages are held on purpose: an accidental `apt-get upgrade` shouldn't jump your cluster to a new version.

### 13.3 Example: install a container runtime from a .deb

Tasks like "install cri-dockerd from the provided .deb and start it":

```bash
dpkg -i /root/cri-dockerd_*.deb              # install the file
systemctl enable --now cri-docker.service    # start now and at boot
systemctl status cri-docker.service          # check it's active
```

The service is called `cri-docker`, not `cri-dockerd`. If unsure: `dpkg -L cri-dockerd | grep service` shows the unit file names.

---

## 14. sysctl and modprobe – kernel settings for Kubernetes

Before `kubeadm init`/`join`, the Linux kernel needs a few networking features turned on.

- **Kernel module** = an optional piece of the kernel that can be loaded. `modprobe` loads one.
- **sysctl** = read/change kernel settings while the system is running.

### 14.1 Commands

| Command | Meaning |
|---|---|
| `modprobe br_netfilter` | Load the module now (lets iptables see bridged pod traffic) |
| <code>lsmod &#124; grep br_netfilter</code> | Check if it's loaded |
| `sysctl net.ipv4.ip_forward` | Read a setting (`1` = on, `0` = off) |
| `sysctl -w net.ipv4.ip_forward=1` | Change it **now** (lost on reboot) (`-w` = write) |
| `sysctl --system` | Re-apply all settings from config files in `/etc/sysctl.d/` and others |
| `sysctl -p /etc/sysctl.d/k8s.conf` | Apply settings from one file |

### 14.2 Make it permanent

```bash
cat <<EOF > /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
modprobe overlay
modprobe br_netfilter

cat <<EOF > /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sysctl --system
```

| Setting | Why |
|---|---|
| `net.ipv4.ip_forward = 1` | Let the node pass packets between interfaces (pod ↔ pod across nodes). Required by kubeadm's preflight checks. |
| `net.bridge.bridge-nf-call-iptables = 1` | Make bridged pod traffic go through iptables, so Service rules apply. Needs `br_netfilter` loaded. |

Files in `/etc/modules-load.d/` load modules at boot; files in `/etc/sysctl.d/` set values at boot. `sysctl --system` applies them now without rebooting.

> [!tip] CKA Exam
> "Persist" or "survive reboot" in the task = write the file in `/etc/sysctl.d/`. `sysctl -w` alone is not enough. Verify with `sysctl net.ipv4.ip_forward`.

---

## 15. etcdctl and etcdutl – back up and restore etcd

etcd is the database holding all cluster state. **etcdctl** talks to a running etcd over the network (backup, health). **etcdutl** works on etcd's files directly (restore, check a snapshot file). In newer etcd versions, `etcdctl snapshot restore`/`status` are deprecated in favour of etcdutl; use whichever is installed.

### 15.1 Find the connection details

etcd only accepts clients with the right certificates. The paths are in its manifest:

```bash
grep -E -- '--(listen-client-urls|cert-file|key-file|trusted-ca-file)' /etc/kubernetes/manifests/etcd.yaml
```

Typical result:

```
- --cert-file=/etc/kubernetes/pki/etcd/server.crt
- --key-file=/etc/kubernetes/pki/etcd/server.key
- --listen-client-urls=https://127.0.0.1:2379,https://192.168.1.10:2379
- --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
```

In the grep pattern, `--(a|b|c)` means `--` followed by a **or** b **or** c (`-E` enables the `( | )` syntax).

### 15.2 Backup

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/etcd-backup.db
```

| Piece | Meaning |
|---|---|
| `ETCDCTL_API=3` | Use API version 3. Default in modern etcdctl; harmless to include. |
| `\` at line end | "Command continues on the next line" (just for readability) |
| `--endpoints` | Where etcd listens (from `--listen-client-urls`) |
| `--cacert` | CA to verify etcd's certificate (from `--trusted-ca-file`) |
| `--cert` / `--key` | Your client certificate and key (from `--cert-file` / `--key-file`) |
| `snapshot save <file>` | Write a full copy of the database to that file |

Check the backup:

```bash
etcdutl snapshot status /opt/etcd-backup.db -w table    # -w table = output as a table
```

### 15.3 Restore

```bash
etcdutl snapshot restore /opt/etcd-backup.db --data-dir /var/lib/etcd-from-backup
```

- `--data-dir` = where to write the restored database. Use a **new** folder.

Then tell etcd to use the new folder: edit `/etc/kubernetes/manifests/etcd.yaml` and change the **hostPath** of the data volume:

```yaml
  volumes:
  - hostPath:
      path: /var/lib/etcd-from-backup   # was /var/lib/etcd
      type: DirectoryOrCreate
    name: etcd-data
```

The kubelet sees the manifest change and restarts etcd with the restored data. Wait a minute, then check `k get pods -A`. Use `crictl ps -a | grep etcd` if kubectl hangs.

### 15.4 Health checks

```bash
etcdctl --endpoints=https://127.0.0.1:2379 --cacert=... --cert=... --key=... endpoint health
etcdctl ... member list -w table
```

> [!tip] CKA Exam
> Don't memorise the cert paths: grep them from `etcd.yaml`. The kubernetes.io page "Operating etcd clusters for Kubernetes" has the backup/restore commands. Since the 2025 curriculum revision this topic gets less emphasis than Helm, Kustomize, and troubleshooting, but it's still worth one practice run.

---

## Drills

**1.** On `node01`, the kubelet is stopped and won't start after reboot. Fix it.

> [!example]- Answer
> ```bash
> ssh node01
> sudo -i
> systemctl status kubelet          # see it's inactive/disabled
> systemctl enable --now kubelet
> systemctl status kubelet          # active (running)
> exit; exit
> k get nodes                       # node01 Ready after a few seconds
> ```
> If it starts and immediately fails, read `journalctl -u kubelet -n 50 --no-pager`.

**2.** `kubectl get nodes` hangs on the control plane. Find out why the API server isn't running.

> [!example]- Answer
> ```bash
> sudo -i
> crictl ps -a | grep kube-apiserver     # Exited, high ATTEMPT?
> crictl logs <id>                       # read the error
> # No container at all? The manifest may be broken:
> journalctl -u kubelet --no-pager | grep -i apiserver | tail -20
> vim /etc/kubernetes/manifests/kube-apiserver.yaml   # fix the bad flag/path
> ```

**3.** Install chart `bitnami/nginx` as release `web` in namespace `web` (which doesn't exist yet) with 2 replicas, then roll it back after upgrading to 4 replicas.

> [!example]- Answer
> ```bash
> helm repo add bitnami https://charts.bitnami.com/bitnami && helm repo update
> helm install web bitnami/nginx -n web --create-namespace --set replicaCount=2
> helm upgrade web bitnami/nginx -n web --set replicaCount=4
> helm history web -n web           # revisions 1 and 2
> helm rollback web 1 -n web
> ```
> Bitnami is only an example repo. Bitnami changed how its free images are published in 2025, so some of its charts may fail to pull images in practice labs. Use whatever repo and chart the lab or task gives you; the commands are the same.

**4.** Preview, then apply, the kustomization in `/opt/app/overlays/dev`.

> [!example]- Answer
> ```bash
> k kustomize /opt/app/overlays/dev
> k apply -k /opt/app/overlays/dev
> ```

**5.** Make IP forwarding persistent on a node and confirm it.

> [!example]- Answer
> ```bash
> echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/k8s.conf
> sysctl --system
> sysctl net.ipv4.ip_forward        # net.ipv4.ip_forward = 1
> ```

**6.** Back up etcd to `/opt/backup.db`.

> [!example]- Answer
> ```bash
> grep -E -- '--(listen-client-urls|cert-file|key-file|trusted-ca-file)' /etc/kubernetes/manifests/etcd.yaml
> ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
>   --cacert=/etc/kubernetes/pki/etcd/ca.crt \
>   --cert=/etc/kubernetes/pki/etcd/server.crt \
>   --key=/etc/kubernetes/pki/etcd/server.key \
>   snapshot save /opt/backup.db
> etcdutl snapshot status /opt/backup.db -w table
> ```
