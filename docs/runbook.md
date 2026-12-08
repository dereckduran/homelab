# Debugging runbook

## 1. GET: what's broken?
k get pods -A | grep -vE 'Running|Completed'
flux get kustomizations
flux get helmreleases -A

## 2. DESCRIBE: why? (read the Events at the bottom)
k describe pod <pod> -n <ns>
k get events -n <ns> --sort-by=.lastTimestamp | tail -20
k describe helmrelease <name> -n <ns>

## 3. LOGS: what did it say?
k logs <pod> -n <ns> [-c <container>] [--previous]
flux logs --level=error

## 4. NODE: is everything failing at once?
k describe node | grep -A8 Conditions
df -h / ; free -h ; lsblk ; sudo vgs ; sudo lvs      # on the ThinkPad
journalctl -u k3s --since "1 hour ago"

## 5. VERIFY: did it really work?
helm get values <release> -n <ns>                    # what Helm received
k exec deploy/<x> -n <ns> -- grep ... <config file>  # what the app received
k get pvc -A                                         # volumes Bound?

## Before pushing
k explain <resource>.spec --api-version=<group/version>
k api-resources | grep -i <thing>
kubectl apply --dry-run=server -f <file>
flux diff kustomization <name> --path <that Kustomizations spec.path>
k explain resource.spec --recursive --api-version=<group/version>

## Linux basics
journalctl -u <unit>
systemctl status
dig
curl -v
df/du/free

## Better change management
Ask what changed
One change at a time
Hypothesis then test
Check for dependencies and where state lives
Snapshots before risky changes
Read the docs

## Write Postmortems
Symptom, cause and fix. What could have been done to catch it sooner

## Monitoring
Keeping sight of disk usage, CPU, memory failures

## Pod status decoder
Pending                    can't be scheduled → describe pod: Events (taints, resources, unbound PVC)
ContainerCreating (stuck)  volume or image problem → describe pod: Events
Init:N/M                   init containers running → logs -c <init-container-name>
CrashLoopBackOff           app crashes → logs --previous; check config, env vars, Secrets
ImagePullBackOff           wrong image tag, registry or auth → describe pod
CreateContainerConfigError missing Secret/ConfigMap/key → describe pod
OOMKilled                  in describe pod "Last State" → raise memory limit
Evicted                    node under pressure → describe node, df -h, free -h
Unknown / StatusUnknown    node was down or restarted → check node; clean up later
Error / Completed          Job or old pod → logs; delete when finished

## Symptom → cause → first command
"field not declared in schema"   key at the wrong level   k explain <kind>.spec... ; apply --dry-run=server
"no matches for kind X"          CRD not installed yet    k get crd | grep x ; add dependsOn
"namespace not specified/found"  no namespace set         namespace: in kustomization.yaml; Namespace manifest
"already registered id"          duplicate resource       wrong --path; use the Kustomization's spec.path
chart version not found          chart ≠ app version; tag vs semver   helm search repo ; check ref.semver
setting seems ignored            silent typo in values    helm get values -a ; grep the app's real config
namespace exists, no pods        HelmRelease failed       flux get helmreleases -A (follow the chain)
many unrelated pods failing      node problem             k describe node ; df -h ; free -h
config changed, pod unchanged    template didn't change   k rollout restart deploy/<x> -n <ns>
.sops error in flux diff         whole file encrypted     encrypted_regex in .sops.yaml
Tailscale URL won't load         service not approved     admin console → Services; operator logs

## Before pushing (in order)
1. pre-commit / yamllint
2. kubectl kustomize <path> | head          (does it build?)
3. flux diff kustomization <name> --path <spec.path>
   find spec.path: kubectl get kustomization <name> -n flux-system -o jsonpath='{.spec.path}{"\n"}'
4. git push, then flux reconcile kustomization <name> --with-source
5. Verify top-down: Kustomization → source → HelmRelease → pods → app config
# 0. Know what you pushed
git rev-parse --short=8 HEAD

# 1. Source: has Flux fetched your commit?
flux get sources git -A
#    REVISION should end in the same sha as above. If not, it hasn't fetched yet:
flux reconcile source git flux-system

# 2. Kustomization: was it applied?
flux get kustomizations
#    READY True and REVISION = your commit. MESSAGE shows build/apply errors.

# 3. HelmRelease (and its chart source, if the app uses Helm)
flux get sources helm -A        # or: flux get sources oci -A
flux get helmreleases -A
#    READY True, "Helm upgrade succeeded". MESSAGE shows chart or render errors.

# 4. Workload: are the pods actually up?
kubectl get pods -n <ns>
kubectl rollout status deploy/<name> -n <ns>

# 5. App config: did the setting arrive?
helm get values <release> -n <ns> -a
kubectl exec deploy/<name> -n <ns> -- grep <setting> <config file>

# 6. Behavior: use it
curl, log in, push a commit, whatever the app is for

## Useful controls
k kustomize <directory> > /dev/null && echo "ok"
flux reconcile helmrelease <n> -n <ns> --force   re-run an upgrade with no git change
k rollout restart deploy/<x> -n <ns>             safe way to restart pods
flux suspend / resume helmrelease <n> -n <ns>    pause Flux while testing a manual fix
helm get values <r> -n <ns> -a                   everything in effect, including chart defaults
helm search repo cnpg/plugin-barman-cloud --versions

## Safe vs careful
Safe:      get, describe, logs, explain, diff, dry-run, rollout restart, reconcile
Careful:   delete pod (ok if stateless), delete deployment, --force reconcile
DATA LOSS: delete PVC, delete the CNPG Cluster, delete a namespace (it deletes its PVCs)
Before anything in the last line: snapshot or backup, and confirm the restore works.

## Alerts worth having (add when you set up Alertmanager)
node disk > 80%   |   Flux object not Ready > 10 min   |   backup/snapshot older than 25h   |   pod CrashLooping

## Flux chain
Git → source → Kustomization → HelmRelease → pods

## Docs (bookmark these)

### Flux
- Troubleshooting cheatsheet: https://fluxcd.io/docs/cheatsheets/troubleshooting
- All cheatsheets: https://fluxcd.io/flux/cheatsheets
- CLI reference (every command): https://fluxcd.io/flux/cmd/
- flux diff kustomization: https://fluxcd.io/flux/cmd/flux_diff_kustomization
- flux debug helmrelease: https://fluxcd.io/flux/cmd/flux_debug_helmrelease/
- The chain, one page per link (source → Kustomization → HelmRelease):
  - Sources (Git, Helm, OCI): https://fluxcd.io/flux/components/source/
  - Kustomization: https://fluxcd.io/flux/components/kustomize/kustomizations/
  - HelmRelease: https://fluxcd.io/flux/components/helm/helmreleases/

### Helm
- All commands: https://helm.sh/docs/helm
- Cheat sheet: https://helm.sh/docs/v3/intro/CheatSheet
- helm get values: https://helm.sh/docs/helm/helm_get_values
- helm show (chart values, readme, CRDs): https://helm.sh/docs/helm/helm_show

### kubectl
- Quick reference: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- Full command reference: https://kubernetes.io/docs/reference/kubectl

## One-liners
flux get all -A --status-selector ready=false        # everything not Ready, whole chain
kubectl get events -n flux-system --field-selector type=Warning
helm get values <release> -n <ns> -a                 # merged values incl. chart defaults
helm show values <chart-or-oci-url> --version <v>   # the chart's own defaults and key names
