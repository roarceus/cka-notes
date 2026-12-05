
Beginner-level breakdown. Every command is split into its parts, and every flag is explained.

---

## 0. How to read any command

```bash
k get pods -n kube-system -o wide
```

| Part | Name | Meaning |
|---|---|---|
| `k` | program | Shortcut (alias) for `kubectl`. The exam sets it up for you. |
| `get` | subcommand / verb | What to do: `get`, `describe`, `create`, `delete`, `edit`, `logs`... |
| `pods` | resource type | What kind of thing: `pods`, `nodes`, `deploy`, `svc`, `pv`... |
| `-n kube-system` | flag + value | Option that changes behaviour. Here: "look in namespace kube-system". |
| `-o wide` | flag + value | "Output in the wide format". |

Rules for flags:

- **Short vs long form:** `-n` and `--namespace` are the same flag. One dash for single letters, two dashes for full words.
- **Value after a space or `=`:** `-o yaml` and `-o=yaml` are identical. `--sort-by=.x` and `--sort-by .x` are identical.
- **Order mostly doesn't matter:** `k get pods -n dev` = `k -n dev get pods`.

Three symbols you will see everywhere:

| Symbol | Meaning | Example |
|---|---|---|
| <code>&#124;</code> (pipe) | Send the output of the left command into the right command | <code>k get pods &#124; grep web</code> |
| `>` | Save output to a file (overwrite) | `k get pods > pods.txt` |
| `'...'` | Single quotes: bash passes everything inside untouched | `-o jsonpath='{.items[*]}'` |

> [!note] Why single quotes matter
> Characters like `*`, `?`, `(`, `)`, `{`, `"`, `$`, `|` have special meaning to bash (the shell). Wrapping text in single quotes tells bash "don't interpret anything in here, just hand it to kubectl as-is". Without them, bash may mangle your jsonpath or label selector before kubectl even sees it.

---

## 1. kubectl output shaping

### 1.1 First, understand what kubectl is showing you

Every Kubernetes object (pod, node, deployment) is stored as a structured document. The normal table you see from `k get pods` is just a summary. The full object looks like this (trimmed `k get nodes -o json`):

```json
{
  "kind": "List",
  "items": [
    {
      "metadata": { "name": "controlplane" },
      "status": {
        "addresses": [
          { "type": "InternalIP", "address": "192.168.1.10" },
          { "type": "Hostname",   "address": "controlplane" }
        ]
      }
    },
    {
      "metadata": { "name": "node01" },
      "status": {
        "addresses": [
          { "type": "InternalIP", "address": "192.168.1.11" },
          { "type": "Hostname",   "address": "node01" }
        ]
      }
    }
  ]
}
```

Two building blocks:

- **Object `{ }`**: a set of `"key": value` pairs. `metadata` is an object with a key `name`.
- **Array / list `[ ]`**: several items in order. `items` is a list of 2 nodes. `addresses` is a list of 2 address entries. Items are numbered from **0**: `items[0]` is controlplane, `items[1]` is node01.

When you `get` many things (`k get nodes`), kubectl wraps them in a list called **`items`**.
When you `get` one named thing (`k get node node01`), there is **no `items`**; you get the object directly.

The same data in YAML (`-o yaml`) uses indentation instead of braces, and `-` for list entries:

```yaml
status:
  addresses:
  - type: InternalIP
    address: 192.168.1.11
  - type: Hostname
    address: node01
```

### 1.2 `-o` – output format

| Command | What you get |
|---|---|
| `k get pods` | Default table |
| `k get pods -o wide` | Table + extra columns (pod IP, node it runs on). For nodes: internal IP, OS, container runtime. |
| `k get pod web -o yaml` | The full object in YAML |
| `k get pod web -o json` | The full object in JSON |
| `k get pods -o name` | Just `type/name`, e.g. `pod/web-7d9f` |
| `k get pods -o jsonpath='...'` | Only the exact values you ask for (1.4) |
| `k get pods -o custom-columns=...` | A table with columns you design (1.5) |

### 1.3 `k explain` – find out where a field lives

```bash
k explain pod.spec.tolerations
```

- `explain` = show the built-in documentation for a resource or field. Works offline.
- `pod.spec.tolerations` = the path. Each `.` steps one level deeper: pod → spec → tolerations.

```bash
k explain pod.spec --recursive | less
```

- `--recursive` = list every nested field name under `pod.spec` (names only, no descriptions).
- `| less` = open the output in a scrollable viewer. Arrow keys to scroll, `/word` to search, `q` to quit.

> [!tip] CKA Exam
> You can't write jsonpath or custom-columns without knowing the path. Get it from `k get <thing> -o yaml` (see real values) or `k explain` (see the structure).

### 1.4 jsonpath – pull out exact values

jsonpath is a small language for saying "walk down this path in the object and print what you find".

**Symbol reference:**

| Symbol | Meaning |
|---|---|
| `{ }` | The jsonpath expression goes inside curly braces |
| `.` | Go one level down. A leading `.` means "start from the top of the object" |
| `[0]` | The first element of a list (`[1]` = second, etc.) |
| `[*]` | **Every** element of a list (wildcard) |
| `[?( )]` | **Filter**: keep only the list elements where the condition inside is true |
| `@` | Inside a filter: "the element currently being checked" |
| `==` | Equals (text values go in double quotes: `"InternalIP"`) |
| `{range ...}...{end}` | Loop: for each element, print the part between `range` and `end` |
| `{"\n"}` / `{"\t"}` | Print a newline / a tab |

#### Example A: all node names

```bash
k get nodes -o jsonpath='{.items[*].metadata.name}'
```

| Step | Path so far | What it points at |
|---|---|---|
| 1 | `.items` | The list of all nodes |
| 2 | `.items[*]` | Each node, one by one |
| 3 | `.items[*].metadata` | Each node's metadata |
| 4 | `.items[*].metadata.name` | Each node's name |

Output: `controlplane node01` (all on one line, space-separated).

#### Example B: internal IPs of all nodes (the filter)

```bash
k get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}' > /root/node_ips.txt
```

Using the JSON from 1.1:

| Step | Path so far | What it points at |
|---|---|---|
| 1 | `.items[*]` | Each node |
| 2 | `.status.addresses` | Each node's address list (2 entries per node: InternalIP and Hostname) |
| 3 | `[?( ... )]` | "Look at each address entry and keep only the ones where the condition is true" |
| 4 | `@.type=="InternalIP"` | The condition. `@` = the address entry being checked right now. So: "is this entry's `type` equal to `InternalIP`?" The Hostname entries fail and are dropped. |
| 5 | `.address` | From the entries that survived, take the `address` value |
| 6 | `> /root/node_ips.txt` | Not jsonpath. Bash saves the output to that file. |

Output in the file: `192.168.1.10 192.168.1.11`

Think of `[?(@.type=="InternalIP")]` as: "from this list, give me the item **whose** type is InternalIP". `?` means "filter", `@` means "each item".

Why not just `addresses[0]`? Because the order of entries is not guaranteed. The filter picks by meaning, not by position.

#### Example C: one line per pod (range loop)

```bash
k get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'
```

| Piece | Meaning |
|---|---|
| `{range .items[*]}` | Start a loop over every pod |
| `{.metadata.name}` | Print this pod's name (path is now relative to the current pod) |
| `{"\t"}` | Print a tab |
| `{.spec.nodeName}` | Print the node this pod runs on |
| `{"\n"}` | Print a newline, so the next pod starts on a new line |
| `{end}` | End of loop |

Output:
```
web-7d9f    node01
db-0        controlplane
```

Use `range` whenever the task wants **one value per line**. `[*]` alone gives everything on one line.

#### Example D: one object, no `items`

```bash
k get pod web -o jsonpath='{.spec.nodeName}'
```

You asked for one named pod, so there is no list. Start directly at `.spec`.

#### Example E: first element only

```bash
k get pods -l app=web -o jsonpath='{.items[0].metadata.name}'
```

`[0]` = only the first pod in the list.

#### Example F: read a Secret value

```bash
k get secret db-cred -o jsonpath='{.data.password}' | base64 -d
```

- `.data.password` = the value stored under the key `password`.
- Secret values are stored **base64-encoded** (scrambled into safe text, not encrypted). Example: `cGFzcw==`
- `| base64 -d` = pipe that text into the `base64` tool, `-d` = decode. Output: `pass`

> [!tip] CKA Exam
> "Write X to /path/file" tasks: use jsonpath + `>`. Then always run `cat /path/file` to check what you actually wrote.

### 1.5 custom-columns – design your own table

```bash
k get pods -A -o custom-columns=NAME:.metadata.name,NS:.metadata.namespace,NODE:.spec.nodeName,IMAGE:.spec.containers[*].image
```

| Piece | Meaning |
|---|---|
| `-A` | All namespaces (long form: `--all-namespaces`) |
| `-o custom-columns=` | "Build a table with these columns" |
| `NAME:.metadata.name` | Column header `NAME`, filled from the path `.metadata.name` |
| `,` | Separates columns. **No spaces anywhere**, or bash splits it into separate words. |
| `IMAGE:.spec.containers[*].image` | A pod can have several containers; `[*]` takes all of them and joins with commas |

Paths here start at **each object**, not at `.items`. kubectl loops over the items for you.

Output:
```
NAME       NS          NODE     IMAGE
web-7d9f   default     node01   nginx:1.25
coredns-x  kube-system node01   registry.k8s.io/coredns/coredns:v1.11.1
```

If a field doesn't exist for an object, the cell shows `<none>`.

Add `--no-headers` to drop the header line when you only want values.

### 1.6 `--sort-by` – sort the output

```bash
k get pv --sort-by=.spec.capacity.storage > /opt/pv-sorted.txt
k get pods -A --sort-by=.metadata.creationTimestamp
```

- `--sort-by=` takes a path (relative to each object, like custom-columns).
- Sorting is **ascending**: smallest / oldest at the top, largest / newest at the bottom.
- `.metadata.creationTimestamp` = when the object was created, so the newest pod is the last line.
- Works together with `-o custom-columns`, `-o wide`, etc.

### 1.7 `-n` and `-A` – namespaces

| Flag | Meaning |
|---|---|
| (none) | Use the `default` namespace (or whatever your context is set to) |
| `-n dev` / `--namespace dev` | Only namespace `dev` |
| `-A` / `--all-namespaces` | Every namespace. Adds a NAMESPACE column as the **first** column. |

### 1.8 `-l` – label selectors

**Labels** are your own `key=value` tags in an object's `metadata.labels`:

```yaml
metadata:
  labels:
    app: web
    env: prod
```

`-l` (long form `--selector`) filters by labels:

| Selector | Matches |
|---|---|
| `-l app=web` | Label `app` equals `web` |
| `-l app!=web` | Label `app` is not `web` (also matches objects without `app`) |
| `-l app=web,env=prod` | Comma = **AND**: both must be true |
| `-l 'env in (prod,staging)'` | `env` is prod **or** staging |
| `-l 'env notin (dev)'` | `env` is anything except dev |
| `-l app` | Has a label called `app`, any value |
| `-l '!app'` | Does **not** have a label called `app` |

The `in`, `notin`, and `!` forms need quotes because `(`, `)`, spaces and `!` are special to bash.

**Viewing labels:**

| Flag | Effect |
|---|---|
| `--show-labels` | Adds one LABELS column showing **all** labels: `app=web,env=prod` |
| `-L app,env` | Adds **one column per key you name**, showing that label's value. Long form `--label-columns`. |

```bash
k get pods -L app,env
```
```
NAME       READY   STATUS    RESTARTS   AGE   APP   ENV
web-7d9f   1/1     Running   0          5m    web   prod
```

Lowercase `-l` = filter. Uppercase `-L` = display as a column.

### 1.9 `--field-selector` – filter by built-in fields

Labels are tags *you* add. Field selectors filter on fields Kubernetes itself fills in. Only a few fields are supported; the useful ones for pods are:

| Field | Example |
|---|---|
| `metadata.name` | `--field-selector metadata.name=web` |
| `metadata.namespace` | `--field-selector metadata.namespace!=kube-system` |
| `status.phase` | `--field-selector status.phase=Pending` |
| `spec.nodeName` | `--field-selector spec.nodeName=node01` (all pods on node01) |

Operators: `=` (or `==`) and `!=`. Comma = AND.

```bash
k get pods -A --field-selector status.phase!=Running
k get pods -A --field-selector spec.nodeName=node01
```

> [!warning] Phase vs STATUS column
> `status.phase` is one of: Pending, Running, Succeeded, Failed, Unknown. A pod in **CrashLoopBackOff usually still has phase Running**, so `status.phase!=Running` will *miss* it. To catch it, filter the STATUS column of the table with grep instead (section 5).

### 1.10 `k top` – live CPU / memory usage

Needs metrics-server installed in the cluster.

```bash
k top pod -n prod --sort-by=cpu --no-headers | head -1
```

| Piece | Meaning |
|---|---|
| `k top pod` | Show CPU and memory each pod is using right now |
| `-n prod` | In namespace prod |
| `--sort-by=cpu` | Sort by CPU (or `memory`). For `top`, the **highest is first**. |
| `--no-headers` | Remove the `NAME CPU(cores) MEMORY(bytes)` header line |
| <code>&#124; head -1</code> | Keep only the first line, i.e. the top consumer |

To print only the name (first column):

```bash
k top pod -n prod --sort-by=cpu --no-headers | head -1 | awk '{print $1}'
```

`awk '{print $1}'` = print the 1st column of each line (columns are separated by spaces). Covered properly later. With `-A`, the first column is NAMESPACE, so the name becomes `$2`.

```bash
k top node --sort-by=memory     # same idea for nodes
```

### 1.11 `--dry-run=client -o yaml` – generate YAML instead of writing it

```bash
k create deploy web --image=nginx --replicas=3 --dry-run=client -o yaml > web.yaml
```

| Piece | Meaning |
|---|---|
| `k create deploy web` | Create a Deployment named `web` |
| `--image=nginx` | Container image to use |
| `--replicas=3` | Run 3 pods |
| `--dry-run=client` | **Don't actually create it.** Build the object locally only. |
| `-o yaml` | Print the object as YAML |
| `> web.yaml` | Save it to a file |

Then edit `web.yaml` in vim to add what the imperative command can't (volumes, tolerations, etc.) and run `k apply -f web.yaml` to really create it.

For a pod: `k run nginx --image=nginx --dry-run=client -o yaml > pod.yaml`

### 1.12 `-o name`

```bash
k get pods -o name
# pod/web-7d9f
# pod/db-0
```

Short output in `type/name` form. Useful to feed into other commands. If a task wants names **without** the `pod/` prefix, use jsonpath (Example C) or `custom-columns=NAME:.metadata.name --no-headers` instead.

---

## 2. vim

### 2.1 Modes (the one thing that confuses everyone)

vim has modes. The same key does different things depending on the mode.

| Mode | What keys do | How to enter |
|---|---|---|
| **Normal** (start here) | Keys are commands: move, delete, copy | Press `Esc` (press it twice if unsure) |
| **Insert** | Keys type text, like a normal editor | Press `i` in Normal mode |
| **Command-line** | Type commands like save/quit at the bottom | Press `:` in Normal mode |
| **Visual line** | Select whole lines | Press `V` in Normal mode |

If something weird happens: press `Esc`, then think again.

### 2.2 Commands you need

| Do this | Keys (from Normal mode) | Explanation |
|---|---|---|
| Start typing before cursor | `i` | **i**nsert |
| New line below and type | `o` | **o**pen line |
| Type at end of line | `A` | **A**ppend |
| Stop typing | `Esc` | Back to Normal |
| Save | `:w` | **w**rite |
| Save and quit | `:wq` | write + **q**uit |
| Quit, throw away changes | `:q!` | `!` = force |
| Delete current line | `dd` | Also cuts it, so you can paste it |
| Delete 5 lines | `5dd` | Number before a command repeats it |
| Delete one character | `x` | |
| Copy current line | `yy` | **y**ank |
| Paste below | `p` | **p**ut |
| Undo / redo | `u` / `Ctrl+r` | |
| Go to top / bottom | `gg` / `G` | |
| Go to line 42 | `:42` | |
| Search | `/image` then `Enter` | `n` = next match, `N` = previous |
| Show line numbers | `:set nu` | Helps when an error says "line 17" |
| Indent a block | `V`, then `j` to extend down, then `>` (right) or `<` (left) | Shifts by `shiftwidth` spaces |

### 2.3 Find and replace

```vim
:%s/nginx:1.19/nginx:1.21/g
```

| Piece | Meaning |
|---|---|
| `:` | Enter command-line mode |
| `%` | Apply to the whole file (every line) |
| `s` | **s**ubstitute |
| `/nginx:1.19/` | Text to find |
| `nginx:1.21/` | Replace with this |
| `g` | **g**lobal: every match on each line, not only the first |

### 2.4 `.vimrc` – fix tabs once

YAML does **not** allow tab characters for indentation, only spaces. Create `~/.vimrc` with:

```vim
set expandtab tabstop=2 shiftwidth=2
```

| Setting | Meaning |
|---|---|
| `expandtab` | Pressing Tab inserts spaces instead of a tab character |
| `tabstop=2` | A tab is shown as 2 columns wide |
| `shiftwidth=2` | `>` and `<` indent by 2 spaces |

Quick way to create it from bash: `echo 'set expandtab tabstop=2 shiftwidth=2' > ~/.vimrc`

### 2.5 Pasting from the docs

When you paste YAML copied from kubernetes.io, vim's auto-indent can add extra spaces to each line, creating a "staircase".

```vim
:set paste      " before pasting: turns auto-indent off
:set nopaste    " after pasting: back to normal
```

Then press `i` and paste (right-click → Paste, or `Ctrl+Shift+V` in the terminal).

### 2.6 Where you'll use vim in the exam

```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

Files in `/etc/kubernetes/manifests/` are **static pods**. The kubelet watches this folder; when you save a change, it recreates that pod automatically. No `kubectl apply` needed.

```bash
k edit deploy web
```

Opens the live object in vim. When you `:wq`, the change is sent to the cluster. If your edit is invalid, kubectl reopens the file showing the error, or saves a copy in `/tmp` if the change isn't allowed on a running object. Use `KUBE_EDITOR=nano k edit deploy web` if you prefer nano.

> [!tip] CKA Exam
> The INSERT key is blocked in the exam's remote desktop. Use `i`. After editing a static pod manifest, kubectl may hang for ~30 seconds while the API server restarts. That's normal; check with `crictl ps | grep apiserver` (Tier 2).

---

## 3. Bash fundamentals

Bash is the **shell**: the program that reads what you type in the terminal and runs it.

### 3.1 Output channels and redirection

Every command has two output channels:

- **stdout** (channel `1`): normal output
- **stderr** (channel `2`): error messages

| Syntax | Meaning |
|---|---|
| `cmd > file` | Save stdout to file, **overwriting** it |
| `cmd >> file` | **Append** stdout to the end of file |
| `cmd 2>&1` | Send stderr (2) to wherever stdout (1) is going |
| <code>cmd &#124; other</code> | Feed stdout into another command |
| <code>cmd &#124; tee file</code> | Show on screen **and** save to file |

```bash
k get pods > out.txt            # file now contains the pod list
k get svc >> out.txt            # service list added below it
k logs web 2>&1 | grep -i err   # search errors in both channels
k get nodes | tee nodes.txt     # see it and save it
```

Without `2>&1`, error messages skip the pipe and go straight to the screen, so grep never sees them.

### 3.2 Heredoc – write a file without an editor

```bash
cat <<EOF > np.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes: [Ingress]
EOF
```

| Piece | Meaning |
|---|---|
| `cat` | A command that prints whatever it receives |
| `<<EOF` | "My input is the lines that follow, until a line that is exactly `EOF`" |
| `> np.yaml` | Save what cat prints into `np.yaml` |
| `EOF` (last line) | End marker. Must be alone on its line, no spaces before it. |

Apply directly without saving a file:

```bash
k apply -f - <<EOF
...yaml...
EOF
```

`-f -` means "read the file from stdin" (here, the heredoc). The `-` is a common Linux convention for "standard input".

If the YAML contains `$` (for example in a command), write `<<'EOF'` with quotes so bash doesn't try to replace `$something` with a variable.

### 3.3 Variables

```bash
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"
```

| Piece | Meaning |
|---|---|
| `export` | Create a variable available to commands you run |
| `do=` | Variable name. **No spaces around `=`.** |
| `"..."` | The value (quoted because it contains spaces) |
| `$do` | Use the variable: bash replaces it with its value |

```bash
k run tmp --image=nginx $do > pod.yaml
# bash turns this into: k run tmp --image=nginx --dry-run=client -o yaml > pod.yaml

k delete pod tmp $now
# = k delete pod tmp --force --grace-period=0
```

`--grace-period=0 --force` deletes immediately instead of waiting up to 30 seconds for the pod to shut down cleanly. It saves time in the exam.

### 3.4 Command substitution `$( )`

```bash
POD=$(k get po -l app=web -o jsonpath='{.items[0].metadata.name}')
k logs $POD
```

`$( ... )` runs the command inside and drops its output in that spot. So `POD` becomes `web-7d9f`, and `k logs $POD` becomes `k logs web-7d9f`.

### 3.5 Chaining commands

| Syntax | Meaning |
|---|---|
| `a ; b` | Run a, then b, no matter what |
| `a && b` | Run b **only if** a succeeded |
| <code>a &#124;&#124; b</code> | Run b **only if** a failed |

```bash
systemctl daemon-reload && systemctl restart kubelet
```

### 3.6 Speed keys

| Key / command | Effect |
|---|---|
| `Tab` | Autocomplete commands, resource names, file paths |
| `↑` | Previous command |
| `Ctrl+R` then type | Search your command history; `Enter` to run, `Ctrl+R` again for older matches |
| `!!` | Repeat the last command |
| `sudo !!` | Repeat the last command as root |
| `Ctrl+C` | Cancel the running command |
| `alias k=kubectl` | Create a shortcut (already done in the exam) |

### 3.7 Contexts – which cluster am I talking to?

The exam has several clusters. Your kubeconfig file (`~/.kube/config`) lists them; a **context** is one entry saying "use this cluster as this user".

```bash
k config get-contexts            # list all; * marks the current one
k config current-context         # show only the current one
k config use-context cluster2    # switch
```

> [!tip] CKA Exam
> Each task tells you which context or host to use. Run that command **every time**, even if you think you're already there. Correct work on the wrong cluster scores zero.

---

## 4. ssh and sudo -i

```bash
ssh node01        # log into the machine called node01
sudo -i           # become root on that machine
whoami            # prints: root
hostname          # prints: node01
exit              # stop being root
exit              # log out of node01, back to where you started
```

| Command | Meaning |
|---|---|
| `ssh <host>` | Open a terminal on another machine. Your prompt changes to show the new host. |
| `sudo -i` | Start a shell as **root** (admin). Prompt usually ends with `#` instead of `$`. |
| `whoami` / `hostname` | Who you are / which machine you're on |
| `exit` | Leave the current shell. Once to drop root, again to leave the ssh session. |

Root is needed for things like editing `/etc/kubernetes/`, `systemctl restart kubelet`, and `crictl`.

> [!tip] CKA Exam
> After finishing a task on a node, `exit` back to the base host. If you start the next task while still on a worker node, kubectl may not even be configured there.

---

## 5. grep

`grep PATTERN` prints only the lines that contain PATTERN.

```bash
k get pods -A | grep web
```

Every line of the pod list goes into grep; only lines containing `web` come out.

### 5.1 Flags

| Flag   | Meaning                                             | Example                                     |
| ------ | --------------------------------------------------- | ------------------------------------------- |
| `-i`   | Ignore upper/lowercase                              | `grep -i error` matches Error, ERROR        |
| `-v`   | Invert: show lines that **don't** match             | `grep -v Running`                           |
| `-E`   | Extended patterns; lets <code>&#124;</code> mean OR | <code>grep -E 'Error&#124;CrashLoop'</code> |
| `-A N` | Also print N lines **after** each match             | `grep -A10 Events`                          |
| `-B N` | Also print N lines **before**                       | `grep -B2 Error`                            |
| `-C N` | N lines before **and** after (context)              | `grep -C3 taint`                            |
| `-r`   | Search all files in a folder (recursive)            | `grep -r etcd /etc/kubernetes/`             |
| `-n`   | Show line numbers                                   | `grep -n image pod.yaml`                    |
| `-c`   | Print only the **count** of matching lines          | `grep -c Running`                           |
| `-o`   | Print only the matched part, not the whole line     | see 5.3                                     |
| `-w`   | Match whole words only                              | `grep -w web` won't match `webapp`          |
| `--`   | "Options end here"; everything after is the pattern | `grep -- --secure-port file`                |

### 5.2 Real uses

```bash
k get pods -A | grep -i crash                      # find crashing pods
k get pods -A | grep -v Running                    # everything not Running (header line too)
k get pods -A | grep -E 'Error|CrashLoop|Pending'  # any of three states
k describe pod web | grep -A10 Events              # the Events section + 10 lines
k describe node node01 | grep -i taint             # does the node have taints?
k api-resources | grep -i gateway                  # find kind, short name, apiVersion
```

- `-E 'Error|CrashLoop|Pending'`: the quotes are required, otherwise bash reads `|` as a pipe.
- `grep -v Running` on the table also prints the header line (it doesn't contain "Running"). Add `--no-headers` to kubectl if you're counting.

### 5.3 Searching config files on a node

```bash
grep -rn "etcd" /etc/kubernetes/manifests/
```

Every line in every file under that folder that mentions etcd, with file name and line number.

```bash
grep -- --service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml
```

The pattern starts with `--`, so without the leading `--` grep would think `--service-cluster-ip-range` is one of its own options and error out.

```bash
ps aux | grep kubelet | grep -o -- '--config=[^ ]*'
```

| Piece | Meaning |
|---|---|
| `ps aux` | List every running process with its full command line |
| `grep kubelet` | Keep the kubelet's line |
| `grep -o` | Print only the matching part |
| `--` | Pattern starts with dashes, so end options here |
| `--config=` | Literal text |
| `[^ ]` | Any one character that is **not** a space (`^` inside `[ ]` means "not") |
| `*` | Repeat the previous thing zero or more times |

Result: `--config=/var/lib/kubelet/config.yaml`. In plain words: "find `--config=` and keep going until the next space".

The `grep kubelet` process itself also shows up in `ps aux`. Ignore that line, or add `| grep -v grep`.

### 5.4 Pattern basics

| Pattern | Matches |
|---|---|
| `.` | Any single character |
| `*` | Previous character repeated 0+ times |
| `^web` | Lines **starting** with web |
| `Running$` | Lines **ending** with Running |
| `[abc]` | One of a, b, c |
| `[^ ]` | Any character except space |

### 5.5 Counting

```bash
k get pods -A --no-headers | grep -c Running
```

How many lines contain "Running". `--no-headers` keeps the header out of the count.

> [!tip] CKA Exam
> `k describe ... | grep -A` jumps straight to Events or Conditions of a broken object. `grep -- --flag` against a manifest answers questions like "what is the service CIDR" or "which etcd endpoint is configured".

---

## Drills

Try each one first, then open the answer.

**1.** Write the names of all pods in `kube-system`, one per line, without the `pod/` prefix, to `/tmp/sys-pods.txt`.

> [!example]- Answer
> ```bash
> k get pods -n kube-system -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' > /tmp/sys-pods.txt
> # or
> k get pods -n kube-system --no-headers -o custom-columns=NAME:.metadata.name > /tmp/sys-pods.txt
> cat /tmp/sys-pods.txt
> ```

**2.** Show a table of deployments in all namespaces with columns `NAME`, `REPLICAS`, `IMAGE`.

> [!example]- Answer
> ```bash
> k get deploy -A -o custom-columns=NAME:.metadata.name,REPLICAS:.spec.replicas,IMAGE:.spec.template.spec.containers[*].image
> ```
> In a Deployment, the containers live under `.spec.template.spec`, because the Deployment holds a pod *template*. Check with `k get deploy <name> -o yaml`.

**3.** Print only the name of the node using the least memory.

> [!example]- Answer
> ```bash
> k top node --sort-by=memory --no-headers | tail -1 | awk '{print $1}'
> ```
> `top` sorts highest first, so the least is the **last** line. `tail -1` = keep the last line.

**4.** Find the value of the API server's `--secure-port` by reading its manifest, not using kubectl.

> [!example]- Answer
> ```bash
> grep -- --secure-port /etc/kubernetes/manifests/kube-apiserver.yaml
> ```
> Run on the control plane node, as root if permission is denied.

**5.** List every pod in all namespaces that isn't Running, then count them.

> [!example]- Answer
> ```bash
> k get pods -A --no-headers | grep -v Running
> k get pods -A --no-headers | grep -vc Running     # count (-v and -c combined)
> ```
> This uses the STATUS column, so CrashLoopBackOff pods are caught, unlike `--field-selector status.phase!=Running`.
