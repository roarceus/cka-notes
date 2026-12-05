# CKA CLI Tools – Tier 3 (networking and verification)

Tools for proving things work: reaching Services, resolving DNS, checking ports, reading certificates, and encoding Secrets. Numbering continues from Tier 2.

---

## Background: test from the right place

Kubernetes networking looks different depending on **where** you run a test from.

| From where | What you can reach | How |
|---|---|---|
| Base host / your terminal | Node IPs, NodePorts, Ingress/Gateway on a node port | `curl http://<node-ip>:<port>` |
| A node (after `ssh`) | Same, plus pod IPs and Service ClusterIPs (via kube-proxy rules on the node) | `curl http://10.96.x.x` |
| **Inside a pod** | Everything in-cluster, **including DNS names** like `web.default.svc.cluster.local` | Temporary test pod (below) |

Service DNS names only resolve inside pods, because pods use CoreDNS and your terminal doesn't. So most Tier 3 testing happens in a throwaway pod.

### The temporary test pod

```bash
k run tmp --rm -it --restart=Never --image=busybox:1.28 -- sh
```

| Piece | Meaning |
|---|---|
| `k run tmp` | Create a pod named `tmp` |
| `--rm` | Delete the pod automatically when the command finishes |
| `-i` | Keep input open (so you can type into it) |
| `-t` | Give it a terminal (so the prompt and output look normal) |
| `-it` | `-i` and `-t` together. Needed for an interactive shell. |
| `--restart=Never` | Make a plain Pod (not something that restarts) |
| `--image=busybox:1.28` | Small image with `sh`, `wget`, `nslookup`, `nc`. Version 1.28 because newer busybox `nslookup` behaves oddly with cluster DNS. |
| `--` | **End of kubectl's own flags.** Everything after this is the command to run inside the container. |
| `sh` | The command: open a shell. Type `exit` to leave (and the pod is deleted). |

Run a single command instead of a shell:

```bash
k run tmp --rm -it --restart=Never --image=busybox:1.28 -- wget -qO- http://web
```

Useful variations:

| Need | Add |
|---|---|
| Test from a specific namespace | `-n dev` |
| Test as a pod with certain labels (NetworkPolicy) | `--labels=role=frontend` |
| curl instead of wget | `--image=curlimages/curl` then `-- curl -s http://web` |

If the pod you want to test from already exists:

```bash
k exec -it web -- sh                    # shell into it
k exec web -- wget -qO- http://db:8080  # run one command
```

`k exec` only works if the tool (wget, curl, nc) exists in that container's image. Many minimal images don't have them; then use a temporary busybox pod in the same namespace with the same labels.

---

## 16. curl and wget – make HTTP requests

Both send a request to a URL and show the response. curl is more flexible; wget is what busybox has.

### 16.1 curl flags

| Flag | Meaning |
|---|---|
| `-s` | Silent: hide the progress bar |
| `-v` | Verbose: show the connection, request headers and response headers. Best for debugging. |
| `-I` | Fetch **headers only** (shows `HTTP/1.1 200 OK`, etc.) |
| `-o file` | Save the response body to a file |
| `-o /dev/null` | Throw the body away |
| `-w '%{http_code}'` | After the request, print just the status code |
| `-k` | Accept any HTTPS certificate (self-signed, cluster CA). Skip verification. |
| `-H "Host: app.example.com"` | Add a request header. Used to test host-based Ingress/Gateway rules. |
| `-L` | Follow redirects |
| `-m 3` / `--max-time 3` | Give up after 3 seconds instead of hanging |

### 16.2 curl examples

```bash
curl -s http://192.168.1.11:30080                # NodePort from the base host
curl -s -o /dev/null -w '%{http_code}\n' http://192.168.1.11:30080   # just "200"
curl -k https://127.0.0.1:6443/livez             # is the API server alive? prints "ok"
curl -v http://web.default.svc.cluster.local     # from inside a pod: full debug
```

Breaking down `curl -s -o /dev/null -w '%{http_code}\n' URL`: be quiet, discard the page, and print only the status code followed by a newline. Handy for "check the app returns 200".

### 16.3 Testing Ingress and Gateway routes

Ingress and Gateway API rules often match on the **hostname** in the request. If DNS for that name doesn't exist, send the header yourself:

```bash
curl -H "Host: shop.example.com" http://192.168.1.11:30080/cart
```

| Piece | Meaning |
|---|---|
| `-H "Host: shop.example.com"` | Pretend you typed `shop.example.com` in a browser |
| `192.168.1.11` | A node IP |
| `30080` | The NodePort of the ingress controller / gateway Service (<code>k get svc -A &#124; grep -iE 'ingress&#124;gateway'</code>) |
| `/cart` | The path, to test path-based rules |

Alternative that also sets the hostname in the URL itself:

```bash
curl --resolve shop.example.com:30080:192.168.1.11 http://shop.example.com:30080/cart
```

`--resolve host:port:ip` = "when connecting to this host and port, use this IP".

### 16.4 wget (busybox)

| Command | Meaning |
|---|---|
| `wget -qO- http://web` | Print the page. `-q` = quiet, `-O-` = output (`-O`) to the screen (`-`) |
| `wget -qO- -T 2 http://web` | Same, timeout after 2 seconds (`-T`) |
| `wget --spider http://web` | Only check it exists, don't download |

Note `-O` is capital O. `-o` (lowercase) means something else (log file).

> [!tip] CKA Exam
> Always add a timeout (`-T 2` for wget, `-m 3` for curl) when testing NetworkPolicies. A blocked connection usually **hangs** instead of failing quickly, and you don't want to wait a minute per test.

---

## 17. nslookup and dig – test DNS

### 17.1 How cluster DNS names work

| Thing | DNS name |
|---|---|
| Service | `<service>.<namespace>.svc.cluster.local` |
| Pod | `<ip-with-dashes>.<namespace>.pod.cluster.local` (pod `10.244.1.5` → `10-244-1-5.default.pod.cluster.local`) |
| StatefulSet pod (with headless Service) | `<pod-name>.<service>.<namespace>.svc.cluster.local` |

Inside a pod, short names work because of the search list in the pod's `/etc/resolv.conf`:

```bash
k exec web -- cat /etc/resolv.conf
```
```
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

| Line | Meaning |
|---|---|
| `nameserver 10.96.0.10` | Send DNS questions to this IP: the `kube-dns` Service (CoreDNS) |
| `search ...` | If a name is short, try appending these endings one by one. So `web` → `web.default.svc.cluster.local`. |
| `ndots:5` | Names with fewer than 5 dots are treated as "short" and get the search endings tried first |

So from a pod in `default`: `web` works, `web.dev` works (finds `web.dev.svc.cluster.local`), and the full name always works.

### 17.2 nslookup

```bash
k run tmp --rm -it --restart=Never --image=busybox:1.28 -- nslookup web.default
```

Output:

```
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      web.default
Address 1: 10.105.32.7 web.default.svc.cluster.local
```

| Part | Meaning |
|---|---|
| `Server` | Which DNS server answered (CoreDNS's Service IP) |
| `Name` / `Address` | The name you asked about and the IP it resolves to (the Service's ClusterIP) |

For a **headless** Service (`clusterIP: None`), you get one Address line **per pod** instead of a single ClusterIP.

Errors:

| Message | Meaning |
|---|---|
| `can't resolve 'web'` / `NXDOMAIN` | Name doesn't exist: wrong name or namespace, or the Service doesn't exist |
| `connection timed out; no servers could be reached` | CoreDNS itself is unreachable or down |

### 17.3 Save nslookup output to a file

Typical task: "look up Service X and pod Y and save the output to a file".

```bash
k run tmp --rm -i --restart=Never --image=busybox:1.28 -- nslookup nginx-svc > /root/nginx.svc
k run tmp --rm -i --restart=Never --image=busybox:1.28 -- nslookup 10-244-1-5.default.pod.cluster.local > /root/nginx.pod
cat /root/nginx.svc
```

The `>` is outside the `--` part, so **your** terminal saves the output, not the pod. Use `-i` **without** `-t` when saving to a file: a terminal (`-t`) adds hidden carriage-return characters (`\r`) to every saved line. `--rm` still works with `-i` alone. With `--rm`, the file may end with an extra `pod "tmp" deleted` line. If you want a clean file, start a test pod once (`k run tmp --image=busybox:1.28 -- sleep 3600`) and use `k exec tmp -- nslookup nginx-svc > /root/nginx.svc`.

### 17.4 dig

dig gives more detail. It's not in busybox; it's in images like `registry.k8s.io/e2e-test-images/jessie-dnsutils:1.3`, and often installed on nodes.

| Command | Meaning |
|---|---|
| `dig web.default.svc.cluster.local` | Full answer with sections |
| `dig +short web.default.svc.cluster.local` | Only the IP(s) |
| `dig @10.96.0.10 web.default.svc.cluster.local` | Ask a specific DNS server (`@server`). From a node, this queries CoreDNS directly. |

dig does **not** use the search list by default, so give it the full name.

### 17.5 When DNS is broken

```bash
k get pods -n kube-system -l k8s-app=kube-dns    # CoreDNS pods running?
k get svc -n kube-system kube-dns                # Service exists, IP matches nameserver?
k get endpoints -n kube-system kube-dns          # Service has pod IPs behind it?
k logs -n kube-system -l k8s-app=kube-dns        # CoreDNS errors
k get cm coredns -n kube-system -o yaml          # CoreDNS config (Corefile)
```

CoreDNS pods have the label `k8s-app=kube-dns` (a leftover from the older kube-dns) even though they run CoreDNS.

---

## 18. ss (and netstat) – what's listening on which port

### 18.1 Command

```bash
ss -tlnp
```

| Flag | Meaning                                                      |
| ---- | ------------------------------------------------------------ |
| `-t` | TCP connections                                              |
| `-u` | UDP (add it if needed: `-tulnp`)                             |
| `-l` | Only **listening** sockets (servers waiting for connections) |
| `-n` | Show numbers (`6443`), don't translate to names              |
| `-p` | Show the **process** that owns each socket (needs root)      |

Output:

```
State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
LISTEN  0       4096    *:6443               *:*                users:(("kube-apiserver",pid=2101,fd=3))
LISTEN  0       4096    127.0.0.1:2379       0.0.0.0:*          users:(("etcd",pid=1990,fd=8))
```

| Column | Meaning |
|---|---|
| `Local Address:Port` | Where it listens. `*` or `0.0.0.0` = all interfaces. `127.0.0.1` = only reachable from this machine. |
| `Process` | Program name and PID |

```bash
ss -tlnp | grep 6443          # is the API server listening?
ss -tlnp | grep kubelet       # which ports does the kubelet use?
```

`netstat -tulnp` gives the same information, but netstat is from an older package (`net-tools`) that may not be installed.

### 18.2 Ports to know

| Port | Component |
|---|---|
| 6443 | kube-apiserver |
| 2379 | etcd (clients, e.g. API server, etcdctl) |
| 2380 | etcd (peer-to-peer between etcd members) |
| 10250 | kubelet API |
| 10257 | kube-controller-manager |
| 10259 | kube-scheduler |
| 30000–32767 | NodePort Service range |

> [!tip] CKA Exam
> "Which port does etcd listen on for clients?" type questions: `ss -tlnp | grep etcd` or `grep -- --listen-client-urls /etc/kubernetes/manifests/etcd.yaml`.

---

## 19. openssl – read and create certificates

Kubernetes uses certificates (TLS) everywhere: the API server proves its identity with one, and users and components prove theirs with client certificates.

### 19.1 Reading a certificate

```bash
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text
```

| Piece | Meaning |
|---|---|
| `openssl` | The toolkit |
| `x509` | The sub-tool for certificates (X.509 is the certificate standard) |
| `-in <file>` | Which certificate to read |
| `-noout` | Don't print the encoded certificate blob |
| `-text` | Print it in human-readable form |

Parts of the output you care about:

```
        Issuer: CN = kubernetes
        Validity
            Not Before: Jan 10 08:00:00 2026 GMT
            Not After : Jan 10 08:05:00 2027 GMT
        Subject: CN = kube-apiserver
        ...
            X509v3 Subject Alternative Name:
                DNS:controlplane, DNS:kubernetes, DNS:kubernetes.default, ..., IP Address:10.96.0.1, IP Address:192.168.1.10
```

| Field | Meaning |
|---|---|
| `Issuer` | Who signed it (the CA). `kubernetes` = the cluster CA. |
| `Not After` | Expiry date |
| `Subject: CN = ...` | Who the cert belongs to. For **client** certs, `CN` = username and `O` = group in Kubernetes RBAC. |
| `Subject Alternative Name` | The names/IPs this server cert is valid for. If you connect using a name not listed, TLS fails. |

Shortcuts:

```bash
openssl x509 -in apiserver.crt -noout -enddate    # only expiry: notAfter=...
openssl x509 -in apiserver.crt -noout -subject    # only subject
openssl x509 -in apiserver.crt -noout -issuer     # only issuer
openssl x509 -in apiserver.crt -noout -text | grep -A1 "Alternative Name"
```

### 19.2 Creating a user with a certificate (CSR flow)

**Step 1 – key and signing request (CSR):**

```bash
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane/O=dev-team"
```

| Piece | Meaning |
|---|---|
| `genrsa -out jane.key 2048` | Generate a private key (2048-bit RSA) and save it. This stays secret. |
| `req -new` | Create a new certificate **signing request** |
| `-key jane.key` | Using this private key |
| `-out jane.csr` | Save the request |
| `-subj "/CN=jane/O=dev-team"` | Set the subject without interactive questions. CN = user `jane`, O = group `dev-team`. |

**Step 2 – send the CSR to Kubernetes:**

```bash
cat <<EOF | k apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: $(base64 -w0 jane.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages:
  - client auth
EOF
```

| Field | Meaning |
|---|---|
| `request` | The CSR file, base64-encoded on one line. `$( )` runs the command and inserts its output (section 20 explains `-w0`). |
| `signerName: kubernetes.io/kube-apiserver-client` | "Sign this as a client cert for talking to the API server" |
| `expirationSeconds` | How long the signed cert is valid (86400 = 1 day) |
| `usages: client auth` | The cert will be used to log in as a client |

This heredoc is unquoted (`<<EOF`), so bash runs `$(base64 -w0 jane.csr)` and puts the result in. That's intentional here.

**Step 3 – approve and collect the certificate:**

```bash
k get csr                       # CONDITION: Pending
k certificate approve jane      # now Approved,Issued
k get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
```

**Step 4 – add jane to your kubeconfig and test:**

```bash
k config set-credentials jane --client-key=jane.key --client-certificate=jane.crt --embed-certs=true
k config set-context jane --cluster=kubernetes --user=jane
k auth can-i list pods --as=jane       # RBAC check without switching
```

`--embed-certs=true` copies the cert contents into the kubeconfig instead of storing file paths. `kubernetes` is the default cluster name in kubeadm clusters; check with `k config get-clusters`.

> [!tip] CKA Exam
> CN = user, O = group. If a RoleBinding uses `kind: Group, name: dev-team`, the user's cert needs `O=dev-team`. To deny a request instead: `k certificate deny <name>`.

---

## 20. base64 – encode and decode text

base64 turns any data into safe plain text made of letters, digits, `+`, `/`, `=`. It's an **encoding, not encryption**: anyone can decode it. Kubernetes stores Secret values and CSR contents this way.

| Command | Meaning |
|---|---|
| <code>echo -n 'mypass' &#124; base64</code> | Encode. Prints `bXlwYXNz` |
| <code>echo 'bXlwYXNz' &#124; base64 -d</code> | Decode (`-d`). Prints `mypass` |
| `base64 -w0 file` | Encode a file on **one line** (`-w0` = wrap at 0, i.e. never wrap). Needed for YAML fields. |

> [!warning] The `-n` trap
> `echo` adds a newline at the end by default. `echo 'mypass' | base64` encodes `mypass` + newline → `bXlwYXNzCg==`. The Secret then contains a hidden newline and passwords mysteriously fail. `echo -n` = no newline.

Secrets in practice:

```bash
# Let kubectl do the encoding for you (no -n mistakes possible)
k create secret generic db-cred --from-literal=user=admin --from-literal=password=mypass

# Read one value back
k get secret db-cred -o jsonpath='{.data.password}' | base64 -d

# See all keys at once (values still encoded)
k get secret db-cred -o jsonpath='{.data}'
```

In YAML you can skip encoding entirely with `stringData:` instead of `data:`; Kubernetes encodes it for you on create.

---

## 21. ip, nc, ping – low-level network checks

### 21.1 ip

| Command | Short | Meaning |
|---|---|---|
| `ip addr` | `ip a` | All network interfaces and their IP addresses |
| `ip a show eth0` | | One interface only |
| `ip link` | `ip l` | Interfaces with state (UP/DOWN) and MAC address |
| `ip route` | `ip r` | Routing table: where packets for each network go |
| `ip route show default` | | Only the default route (the gateway) |

Reading `ip a`:

```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    link/ether 02:42:c0:a8:01:0a brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.10/24 brd 192.168.1.255 scope global eth0
```

| Part | Meaning |
|---|---|
| `eth0` | Interface name |
| `UP` | Interface is on |
| `link/ether 02:42:...` | MAC address |
| `inet 192.168.1.10/24` | IPv4 address, `/24` = its network size |

Typical questions:

```bash
k get nodes -o wide                       # find the node's INTERNAL-IP, e.g. 192.168.1.10
ip a | grep -B2 192.168.1.10              # which interface has that IP? (-B2 = 2 lines before)
ip route show default                     # what's the default gateway?
ip link show eth0                         # MAC address and state
```

You'll also see interfaces created by the CNI: `cni0`, `flannel.1`, `cali...`, `vxlan.calico`, and `veth...` (one end of a virtual cable to each pod).

### 21.2 nc (netcat) – is a TCP port reachable?

```bash
nc -zv -w 2 db 5432
```

| Flag | Meaning |
|---|---|
| `-z` | Just check if the port is open; don't send data |
| `-v` | Verbose: print "open" / "succeeded" or the error |
| `-w 2` | Timeout after 2 seconds |
| `db 5432` | Host (DNS name or IP) and port |

Results:

| Result | Meaning |
|---|---|
| `open` / `succeeded` | Port reachable |
| `Connection refused` | Reached the machine, but nothing listens on that port (wrong port, app down, Service has no endpoints) |
| Timeout | Packets are being dropped, typically by a **NetworkPolicy** or firewall |

The refused-vs-timeout difference tells you where the problem is. Not every image's `nc` supports all flags; if it complains, use `wget -T 2` or `curl -m 3` against an HTTP port instead.

### 21.3 ping

```bash
ping -c 3 10.244.1.5
```

`-c 3` = send 3 packets then stop (without it, ping runs forever; `Ctrl+C` to stop).

> [!warning] Don't ping Services
> A Service ClusterIP is a virtual IP: kube-proxy only forwards TCP/UDP/SCTP traffic for its **ports**. ping uses ICMP, which has no port, so pinging a ClusterIP usually fails even when the Service works fine. Test Services with curl/wget/nc. Pinging pod IPs and node IPs is fine.

---

## Drills

**1.** From inside the cluster, check that Service `web` in namespace `shop` answers on port 80, with a 2-second timeout.

> [!example]- Answer
> ```bash
> k run tmp --rm -it --restart=Never --image=busybox:1.28 -- wget -qO- -T 2 http://web.shop
> ```
> `web.shop` works from any namespace because of the search list (`web.shop` → `web.shop.svc.cluster.local`).

**2.** An Ingress routes host `app.example.com` path `/api`. The ingress controller's Service is NodePort `30080`. Test it from the base host and print only the status code.

> [!example]- Answer
> ```bash
> k get nodes -o wide        # pick a node INTERNAL-IP
> curl -s -o /dev/null -w '%{http_code}\n' -H "Host: app.example.com" http://<node-ip>:30080/api
> ```

**3.** Look up Service `nginx-svc` with nslookup and save the result to `/root/nginx.svc`.

> [!example]- Answer
> ```bash
> k run tmp --rm -i --restart=Never --image=busybox:1.28 -- nslookup nginx-svc > /root/nginx.svc
> cat /root/nginx.svc
> ```

**4.** When does the API server's certificate expire? Which IPs is it valid for?

> [!example]- Answer
> ```bash
> openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate
> openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text | grep -A1 "Alternative Name"
> ```

**5.** A NetworkPolicy should allow only pods labelled `role=frontend` to reach `db:5432` in namespace `prod`. Test both an allowed and a blocked client.

> [!example]- Answer
> ```bash
> # allowed
> k run fe --rm -it --restart=Never -n prod --labels=role=frontend --image=busybox:1.28 -- nc -zv -w 2 db 5432
> # blocked (no label) – should time out
> k run other --rm -it --restart=Never -n prod --image=busybox:1.28 -- nc -zv -w 2 db 5432
> ```

**6.** Create a Secret `api-key` with key `token=abc123` and read the value back decoded.

> [!example]- Answer
> ```bash
> k create secret generic api-key --from-literal=token=abc123
> k get secret api-key -o jsonpath='{.data.token}' | base64 -d
> ```

**7.** On the control plane, confirm which process listens on 2379 and whether it's reachable from other machines.

> [!example]- Answer
> ```bash
> sudo -i
> ss -tlnp | grep 2379
> ```
> If the local address is `127.0.0.1:2379` only, other machines can't reach it on that address; if the node IP is also listed, they can.
