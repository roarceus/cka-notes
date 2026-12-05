# CKA CLI Tools – Tier 4 (text processing and helpers)

Tools for reshaping text: picking columns, replacing words in files, counting, sorting, and running a command for each line. Numbering continues from Tier 3.

---

## Background: when to use these instead of kubectl flags

kubectl's own output flags (Tier 1) are usually the cleanest way to get data out. Reach for these tools when:

- you're working with **files on a node** (manifests, configs, logs) where kubectl flags don't exist,
- you need to **edit** a file without opening vim (sed),
- you need to **count, group, or sort** in ways kubectl can't (`sort | uniq -c`),
- you need to **run a command for every item** in a list (xargs).

> [!warning] Table columns shift
> `k get pods` columns are split by spaces, so anything that "counts columns" (awk, cut) can break when a cell contains a space. The RESTARTS column can show `3 (2m ago)`, which is **three** space-separated words. Everything after it moves right. With `-A`, a NAMESPACE column is added at the front. When accuracy matters, get the exact field with `-o custom-columns` or `-o jsonpath` first, then process that.

---

## 22. jq – query JSON

jq reads JSON and pulls out or transforms parts of it. It's preinstalled in the exam. You feed it `-o json` output.

### 22.1 Basics

| Filter | Meaning |
|---|---|
| `.` | The whole input, pretty-printed and coloured |
| `.metadata.name` | Walk down by key (same idea as jsonpath) |
| `.items[]` | **Every** element of the list (jq uses `[]`, jsonpath uses `[*]`) |
| `.items[0]` | First element |
| <code>&#124;</code> | Inside jq: pass the result to the next filter (like a bash pipe, but inside the quotes) |

| Flag | Meaning |
|---|---|
| `-r` | **Raw** output: print strings without quotes. Use this when writing to files. |
| `-c` | Compact: one line per result |

```bash
k get pod web -o json | jq .                                  # readable view of the whole object
k get pods -o json | jq '.items[].metadata.name'              # "web"  "db"   (with quotes)
k get pods -o json | jq -r '.items[].metadata.name'           # web    db     (raw, one per line)
k get pods -o json | jq '.items | length'                     # how many pods
k get pod web -o json | jq '.spec | keys'                     # which fields exist under spec
```

`length` = number of elements; `keys` = list of key names in an object.

### 22.2 select – filter

`select(condition)` keeps an item only if the condition is true. It's jq's version of jsonpath's `[?(@...)]`.

```bash
# Internal IPs (same as the Tier 1 jsonpath example)
k get nodes -o json | jq -r '.items[].status.addresses[] | select(.type=="InternalIP") | .address'
```

| Step | Meaning |
|---|---|
| `.items[]` | Each node |
| `.status.addresses[]` | Each address entry of that node |
| `select(.type=="InternalIP")` | Keep only entries whose type is InternalIP. Inside `select`, `.` is the entry being checked (like `@` in jsonpath). |
| `.address` | Take the IP |

More:

```bash
# Pods that aren't in phase Running
k get pods -A -o json | jq -r '.items[] | select(.status.phase != "Running") | .metadata.name'

# Pods scheduled on node01
k get pods -A -o json | jq -r '.items[] | select(.spec.nodeName == "node01") | .metadata.name'
```

Operators: `==`, `!=`, `>`, `<`, `and`, `or`, `not`.

### 22.3 Building output lines

```bash
k get pods -o json | jq -r '.items[] | "\(.metadata.name) \(.spec.nodeName)"'
```

`"\( ... )"` puts a value inside a string (string interpolation). Output: `web node01`. A missing value prints as `null` instead of crashing.

Tab-separated columns:

```bash
k get pods -o json | jq -r '.items[] | [.metadata.name, .status.containerStatuses[0].restartCount] | @tsv'
```

`[a, b]` makes a list; `@tsv` prints it as tab-separated text.

### 22.4 Handy tricks

```bash
# Decode every key of a Secret at once
k get secret db-cred -o json | jq '.data | map_values(@base64d)'

# List every path in an object, then grep for the field you can't find
k get pod web -o json | jq -c 'paths | map(tostring) | join(".")' | grep -i volume
```

- `map_values(@base64d)` = apply base64-decode to every value.
- `paths` lists every location in the JSON; `map(tostring) | join(".")` turns `["spec","volumes",0]` into `spec.volumes.0`.

### 22.5 jq or jsonpath?

| | jsonpath (`-o jsonpath`) | jq |
|---|---|---|
| Built into kubectl | Yes | Separate tool (preinstalled in exam) |
| All elements | `[*]` | `[]` |
| Filter | `[?(@.type=="X")]` | `select(.type=="X")` |
| One per line | `{range ...}...{"\n"}{end}` | automatic with `-r` |
| Count / keys / decode | No | `length`, `keys`, `@base64d` |

Either is fine in the exam. Use whichever you can write correctly faster. yq (the YAML version) isn't in the official preinstalled list, so don't depend on it.

---

## 23. awk – work with columns

awk reads input **line by line**, splits each line into **fields** (columns), and runs your program on every line.

### 23.1 The model

```bash
awk 'PATTERN { ACTION }'
```

- **PATTERN**: which lines to act on (optional; no pattern = every line)
- **ACTION**: what to do (optional; no action = print the line)
- Always wrap the program in **single quotes** (it contains `$`, which bash would otherwise replace).

Built-in variables:

| Variable | Meaning |
|---|---|
| `$0` | The whole line |
| `$1`, `$2`, ... | Field 1, field 2, ... (split on spaces/tabs by default; multiple spaces count as one separator) |
| `$NF` | The **last** field (NF = Number of Fields) |
| `$(NF-1)` | Second to last |
| `NR` | Current line number (Number of Record), starting at 1 |

### 23.2 Printing columns

Input (`k get pods`):

```
NAME       READY   STATUS             RESTARTS   AGE
web-7d9f   1/1     Running            0          5d
db-0       0/1     CrashLoopBackOff   12         5d
```

| Command | Output |
|---|---|
| `awk '{print $1}'` | `NAME`, `web-7d9f`, `db-0` |
| `awk '{print $1, $3}'` | `web-7d9f Running` (comma = add a space between) |
| `awk '{print $1 "\t" $3}'` | Same but tab-separated (no comma = glue together) |
| `awk '{print $NF}'` | Last column: `AGE`, `5d`, `5d` |
| `awk 'NR>1 {print $1}'` | Skip line 1 (the header): `web-7d9f`, `db-0` |
| `awk 'NR==2'` | Only line 2 (pattern with no action prints the line) |

`NR>1` and kubectl's `--no-headers` do the same job. Use whichever you remember.

### 23.3 Patterns: choosing lines

| Pattern                     | Lines it matches                                                 |
| --------------------------- | ---------------------------------------------------------------- |
| `$3 == "Running"`           | Field 3 is exactly Running                                       |
| `$3 != "Running"`           | Field 3 is anything else                                         |
| `/Crash/`                   | The line contains "Crash" anywhere (like grep)                   |
| `$1 ~ /^web/`               | Field 1 **matches** the pattern: starts with web (`~` = matches) |
| `$1 !~ /^kube/`             | Field 1 doesn't match                                            |
| `$4 > 5`                    | Field 4 as a number is greater than 5                            |
| `NR > 1 && $3 != "Running"` | Both conditions (`&&` = and, <code>&#124;&#124;</code> = or)     |

```bash
k get pods --no-headers | awk '$3 != "Running" {print $1}'     # names of non-running pods
k get pods --no-headers | awk '$4 > 5 {print $1, $4}'         # pods restarted more than 5 times
k get pods -A --no-headers | awk '$4 != "Running" {print $1 "/" $2}'   # with -A: ns is $1, status is $4
```

`$4 > 5` still works when RESTARTS shows `12 (3m ago)`, because field 4 is `12`. Only the fields **after** it shift.

### 23.4 `-F` – choose the separator

`-F` sets what splits fields. Very useful for `key=value` lines in manifests.

```bash
grep -- --etcd-servers /etc/kubernetes/manifests/kube-apiserver.yaml
#     - --etcd-servers=https://127.0.0.1:2379

grep -- --etcd-servers /etc/kubernetes/manifests/kube-apiserver.yaml | awk -F= '{print $2}'
# https://127.0.0.1:2379
```

`-F=` = split on `=`. Field 1 is `    - --etcd-servers`, field 2 is the value.

```bash
awk -F: '{print $1}' /etc/passwd        # usernames (fields split by :)
k get pods -o name | awk -F/ '{print $2}'   # strip "pod/" → web-7d9f
```

### 23.5 Doing maths: END blocks

`END { ... }` runs **once, after the last line**. Use it for totals.

```bash
# Total CPU of all pods in a namespace
k top pod -n prod --no-headers | awk '{sum += $2} END {print sum "m"}'
```

| Piece | Meaning |
|---|---|
| `{sum += $2}` | For every line, add field 2 to a variable called `sum` (starts at 0 automatically) |
| `$2` | The CPU column, e.g. `250m`. awk reads the leading number (`250`) and ignores the `m`. |
| `END {print sum "m"}` | After all lines, print the total with `m` (millicores) appended |

```bash
k get pods --no-headers | awk 'END {print NR}'     # count lines (same as wc -l)
k top node --no-headers | awk '{print $1, $3}'     # node + CPU%
```

> [!tip] CKA Exam
> The most common awk use is just `awk '{print $1}'` at the end of a pipe to extract a name, like `k top pod --sort-by=cpu --no-headers | head -1 | awk '{print $1}'`. Double-check the column number when you add `-A`.

---

## 24. sed – find and replace in text and files

sed is a **s**tream **ed**itor: it reads text line by line, changes it according to your script, and prints the result.

### 24.1 Substitute (the 90% use case)

```bash
sed 's/nginx:1.19/nginx:1.21/' deploy.yaml
```

| Piece | Meaning |
|---|---|
| `s` | Substitute |
| `/nginx:1.19/` | Find this (a pattern) |
| `nginx:1.21/` | Replace with this |
| (no flag) | Only the **first** match on each line |

Add `g` at the end to replace **every** match on each line: `s/old/new/g`.

**By default sed does not change the file.** It prints the changed text to the screen. That makes it safe to preview.

### 24.2 `-i` – edit the file in place

```bash
sed -i 's/nginx:1.19/nginx:1.21/' deploy.yaml      # file is changed, nothing printed
```

Recommended habit: run without `-i` first, look at the output, then add `-i`.

> [!warning] Never back up inside the manifests folder
> `sed -i.bak ...` keeps a backup next to the file. In `/etc/kubernetes/manifests/`, the kubelet tries to run **every** file in that folder, so a `kube-apiserver.yaml.bak` there causes trouble. Back up elsewhere: `cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/`.

### 24.3 Real edits you might need

```bash
# Container runtime setup: switch containerd to the systemd cgroup driver
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd

# Kubelet config: fix a wrong value
sed -i 's/cgroupDriver: cgroupfs/cgroupDriver: systemd/' /var/lib/kubelet/config.yaml
systemctl restart kubelet

# Static pod: fix a wrong port flag (kubelet restarts the pod on save)
sed -i 's/--secure-port=6444/--secure-port=6443/' /etc/kubernetes/manifests/kube-apiserver.yaml
```

Dashes at the start of a pattern are fine in sed because the pattern is inside the quoted script, not a separate argument. (grep needed `--` because there the pattern **is** an argument.)

### 24.4 Patterns that contain `/`

Image names and paths contain `/`, which is also sed's separator. Use a different separator character; sed accepts whatever comes right after `s`:

```bash
sed 's|registry.k8s.io/pause:3.8|registry.k8s.io/pause:3.10|' /etc/containerd/config.toml
sed 's#/var/lib/etcd#/var/lib/etcd-from-backup#' /etc/kubernetes/manifests/etcd.yaml
```

### 24.5 Pattern characters

The "find" part is a pattern (regular expression), same basics as grep:

| Character | Meaning | To match it literally |
|---|---|---|
| `.` | Any one character | `\.` |
| `*` | Previous character repeated 0+ times | `\*` |
| `^` | Start of line | |
| `$` | End of line | |
| `[0-9]` | One digit | |

`s/nginx:1.19/.../` technically also matches `nginx:1x19` because `.` means any character. It rarely matters; write `1\.19` if you want to be strict.

```bash
sed 's/image: nginx:.*/image: nginx:1.27/' pod.yaml    # replace whatever tag is there
```

`.*` = "any characters, as many as possible", so the rest of the line is replaced.

### 24.6 Only on certain lines

Put an **address** before the command to limit which lines it applies to:

| Command | Meaning |
|---|---|
| `sed '/image:/s/1.19/1.21/'` | Substitute only on lines containing `image:` |
| `sed '5s/old/new/'` | Only on line 5 |
| `sed '3d'` | Delete line 3 |
| `sed '/^#/d'` | Delete lines starting with `#` (comments) |
| `sed '/^$/d'` | Delete empty lines |

### 24.7 Printing parts of a file

`-n` = don't print every line automatically; `p` = print this one.

| Command | Prints |
|---|---|
| `sed -n '5p' file` | Only line 5 |
| `sed -n '10,20p' file` | Lines 10 to 20 |
| `sed -n '/Events:/,$p'` | From the line containing `Events:` to the end (`$` = last line) |

```bash
k describe pod web | sed -n '/Events:/,$p'     # just the Events section, however long
```

### 24.8 Adding a line

```bash
sed -i '/- --advertise-address/a\    - --enable-admission-plugins=NodeRestriction' kube-apiserver.yaml
```

| Piece | Meaning |
|---|---|
| `/- --advertise-address/` | Find the line with this text |
| `a\` | **Append** a new line after it (`i\` = insert before it) |
| `    - --enable...` | The new line. Spaces after `a\` are kept, so match the file's indentation exactly. |

For YAML, getting indentation right by hand in a one-liner is error-prone. vim is usually safer for adding lines; sed shines at replacing values.

> [!tip] CKA Exam
> sed is most useful for one precise value change in a config file (`SystemdCgroup`, `cgroupDriver`, an image tag, a data path). Preview without `-i`, then apply with `-i`, then verify with `grep`.

---

## 25. sort, uniq, wc, cut, tr, xargs – small glue tools

### 25.1 sort

| Command | Meaning |
|---|---|
| `sort` | Alphabetical |
| `sort -n` | Numeric (so `10` comes after `9`, not after `1`) |
| `sort -r` | Reverse |
| `sort -h` | Human sizes: understands `512Mi < 1Gi < 2Gi` |
| `sort -k3` | Sort by column 3 (columns split by spaces) |
| `sort -k3 -n` | Column 3, numerically |
| `sort -t: -k3 -n` | Columns split by `:` (`-t` = separator) |

```bash
k get pods --no-headers | sort -k4 -n -r | head -3     # 3 most-restarted pods (RESTARTS = col 4)
```

### 25.2 uniq

Collapses **adjacent** duplicate lines, so always `sort` first.

| Command | Meaning |
|---|---|
| <code>sort &#124; uniq</code> | Unique lines |
| <code>sort &#124; uniq -c</code> | Each unique line with a count in front |

```bash
# How many pods per node?
k get pods -A --no-headers -o custom-columns=NODE:.spec.nodeName | sort | uniq -c
#   12 controlplane
#    7 node01
```

Using custom-columns instead of `-o wide | awk '{print $8}'` avoids the shifting-column problem.

### 25.3 wc

| Command | Counts |
|---|---|
| `wc -l` | Lines |
| `wc -w` | Words |
| `wc -c` | Bytes (characters) |

```bash
k get pods -A --no-headers | wc -l                     # total pods
k get pods -A --no-headers | grep -v Running | wc -l   # non-running pods
```

### 25.4 cut

Cuts out fields separated by **one specific character**.

| Flag | Meaning |
|---|---|
| `-d/` | Delimiter is `/` |
| `-f2` | Take field 2 (`-f1,3` = fields 1 and 3) |

```bash
k get pods -o name | cut -d/ -f2            # pod/web → web
cut -d: -f1 /etc/passwd                     # usernames
```

cut treats every single space as a separator, so it breaks on kubectl tables with multiple spaces between columns. Use awk for tables, or squeeze the spaces first with `tr -s ' '`.

### 25.5 tr

Replaces or deletes **characters** (not words).

| Command | Meaning |
|---|---|
| `tr ' ' '\n'` | Every space becomes a newline (one item per line) |
| `tr 'a-z' 'A-Z'` | Lowercase to uppercase |
| `tr -d '\n'` | Delete all newlines |
| `tr -s ' '` | Squeeze runs of spaces into one |

```bash
# Every image in the cluster, with how many containers use it, most used first
k get pods -A -o jsonpath='{.items[*].spec.containers[*].image}' | tr ' ' '\n' | sort | uniq -c | sort -rn
```

| Step | What happens |
|---|---|
| jsonpath | All images on one line, space-separated |
| `tr ' ' '\n'` | One image per line |
| <code>sort &#124; uniq -c</code> | Group identical images and count |
| `sort -rn` | Biggest count first |

### 25.6 xargs

Takes lines from its input and turns them into **arguments** for a command.

```bash
echo "web db" | xargs kubectl delete pod
# runs: kubectl delete pod web db
```

| Flag | Meaning |
|---|---|
| `-n1` | One argument per command run |
| `-I{}` | Put each input line where `{}` appears |
| `-r` | Don't run at all if the input is empty |

```bash
# Delete all Completed pods in the namespace
k get pods --no-headers | awk '$3=="Completed" {print $1}' | xargs -r kubectl delete pod

# Label every pod on node01
k get pods --field-selector spec.nodeName=node01 -o name | xargs -I{} kubectl label {} zone=a
```

> [!warning] xargs can't see the `k` alias
> Aliases only exist in your interactive shell. xargs runs programs directly, so `xargs k delete` fails with "k: No such file or directory". Write `kubectl` after xargs.

### 25.7 diff

```bash
diff original.yaml new.yaml            # lines starting < are only in the first file, > only in the second
k diff -f new.yaml                     # what would change in the cluster if you applied this file
```

---

## 26. tmux – several terminals in one window

tmux splits one terminal into panes and windows. It's preinstalled, but the exam's remote desktop can lag, so many people skip it. It's useful for watching logs in one pane while editing in another.

Every tmux shortcut starts with the **prefix** `Ctrl+b`: press Ctrl+b, release, then press the next key.

| Keys | Meaning |
|---|---|
| `tmux` | Start tmux (type in the terminal) |
| `Ctrl+b %` | Split into left / right panes |
| `Ctrl+b "` | Split into top / bottom panes |
| `Ctrl+b ←↑→↓` | Move between panes |
| `Ctrl+b z` | Zoom the current pane to full screen (again to unzoom) |
| `Ctrl+b x` | Close the current pane (confirm with `y`) |
| `Ctrl+b c` | New window (like a tab) |
| `Ctrl+b n` / `Ctrl+b p` | Next / previous window |
| `Ctrl+b [` | Scroll mode (arrow keys / PgUp). `q` to leave. |
| `Ctrl+b d` | Detach (tmux keeps running in the background) |
| `tmux attach` | Reattach |

Example layout: left pane `journalctl -u kubelet -f`, right pane `vim /var/lib/kubelet/config.yaml` and `systemctl restart kubelet`. You watch the error disappear as you fix it.

---

## 27. man and --help – documentation in the terminal

| Command | Meaning |
|---|---|
| `man grep` | Full manual page. `/word` search, `n` next match, `q` quit. |
| `grep --help` | Short summary of flags |
| <code>grep --help &#124; grep -- -A</code> | Find one flag quickly |
| `kubectl create deployment --help` | Flags **and an Examples section** you can copy |
| `k create --help` | List everything `create` can make (deployment, secret, role, ...) |
| `k explain pod.spec.affinity` | Field documentation (Tier 1) |
| `k api-resources` | Every resource type, its short name, API group, namespaced or not |
| `k options` | Flags that work with every kubectl command |
| `helm install --help`, `etcdctl snapshot save --help` | Same idea for other tools |

> [!tip] CKA Exam
> `--help` is often faster than searching the docs. For anything you'd create imperatively (`k create role`, `k create rolebinding`, `k create ingress`, `k expose`), the Examples section shows the exact syntax.

---

## Drills

**1.** Print, one per line and without quotes, the names of all pods with more than 3 restarts in namespace `prod` (use jq).

> [!example]- Answer
> ```bash
> k get pods -n prod -o json | jq -r '.items[] | select(.status.containerStatuses[0].restartCount > 3) | .metadata.name'
> ```

**2.** Print only the value of `--service-cluster-ip-range` from the API server manifest.

> [!example]- Answer
> ```bash
> grep -- --service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml | awk -F= '{print $2}'
> ```

**3.** Total memory used by all pods in `kube-system`, using `k top`.

> [!example]- Answer
> ```bash
> k top pod -n kube-system --no-headers | awk '{sum += $3} END {print sum "Mi"}'
> ```
> Column 3 is MEMORY (e.g. `25Mi`). awk reads `25` and ignores `Mi`.

**4.** In `/etc/containerd/config.toml`, set `SystemdCgroup` to true. Preview first, then apply, then verify.

> [!example]- Answer
> ```bash
> sed 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml | grep SystemdCgroup
> sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
> grep SystemdCgroup /etc/containerd/config.toml
> systemctl restart containerd
> ```

**5.** Count pods per namespace, largest first.

> [!example]- Answer
> ```bash
> k get pods -A --no-headers | awk '{print $1}' | sort | uniq -c | sort -rn
> ```
> Namespace is column 1 with `-A`, before any column that could shift.

**6.** Show only the Events section of `k describe pod web`, however long it is.

> [!example]- Answer
> ```bash
> k describe pod web | sed -n '/Events:/,$p'
> ```

**7.** Delete every pod whose STATUS is `Error` in namespace `test`.

> [!example]- Answer
> ```bash
> k get pods -n test --no-headers | awk '$3=="Error" {print $1}' | xargs -r kubectl delete pod -n test
> ```
> `kubectl`, not `k`, after xargs.
