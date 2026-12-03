## Known issue: Postgres crash-loops on Ubuntu 26.04 + k3s (AppArmor)

*Documented 2026-12-03. Revisit when upgrading k3s.*

### Environment

| Component | Version |
|---|---|
| OS | Ubuntu Server 26.04.1 LTS |
| Kernel | 7.0.0-44-generic |
| k3s | v1.37.2+k3s1 |
| CloudNativePG operator | 1.26.0 |
| PostgreSQL image | `ghcr.io/cloudnative-pg/postgresql:17.5` |

### Symptoms

- The `postgres-cluster-1` pod goes into `CrashLoopBackOff`.
- Postgres logs show `FATAL: could not signal for checkpoint: Permission denied` right after crash recovery.
- `dmesg` on the node shows lines like:

  ```
  apparmor="DENIED" operation="signal" class="signal" profile="cri-containerd.apparmor.d" ... peer="cri-containerd.apparmor.d//&unconfined"
  ```

### Cause

Ubuntu enables `kernel.apparmor_restrict_unprivileged_unconfined=1` by default. With it on, container processes get a stacked AppArmor label (`cri-containerd.apparmor.d//&unconfined`) instead of the plain `cri-containerd.apparmor.d`. A kernel change now enforces that stacked label as a distinct peer, but containerd's default AppArmor profile only allows signals between processes with the plain label. As a result, processes inside the same container (here, Postgres's startup process and checkpointer) can't signal each other.

Nothing is wrong with Postgres, the manifests or the data. This is a mismatch between Ubuntu's kernel/AppArmor behavior and the containerd profile bundled with k3s.

Reference: https://blog.nuvotex.de/sometimes-things-only-work-because-apparmor-does-not/ (see also containerd issues #14485 and #14487).

### Workaround (applied)

On the node (`gensou`):

```bash
echo 'kernel.apparmor_restrict_unprivileged_unconfined = 0' | sudo tee /etc/sysctl.d/99-apparmor-unconfined.conf
sudo sysctl --system
```

Then recreate the affected pods so they get the plain label:

```bash
kubectl delete pod postgres-cluster-1 -n postgres-db
```

Verify:

```bash
sysctl kernel.apparmor_restrict_unprivileged_unconfined   # expect 0
ps -eZ | grep -E "postgres|manager"                       # labels should not end in //&unconfined
dmesg -T | grep 'apparmor="DENIED"' | tail                # no new signal denials
```

**Tradeoff:** this turns off an Ubuntu hardening setting for the whole node. It's Ubuntu-specific; most other distributions default it to 0. Treat it as temporary.

### Permanent fix (TODO)

containerd needs to allow signals from the stacked peer label (containerd #14487). Once a k3s release bundles that containerd fix:

1. Check the bundled version: `kubectl get node gensou -o wide` (CONTAINER-RUNTIME column).
2. Upgrade k3s.
3. Test with the setting back on, without making it permanent:
   ```bash
   sudo sysctl -w kernel.apparmor_restrict_unprivileged_unconfined=1
   kubectl delete pod postgres-cluster-1 -n postgres-db
   ```
4. If Postgres starts cleanly and `dmesg` shows no new denials, delete `/etc/sysctl.d/99-apparmor-unconfined.conf` and reboot the node.
5. If it crashes again, run `sudo sysctl -w kernel.apparmor_restrict_unprivileged_unconfined=0`, delete the pod, and keep the workaround.

### Notes

- The `container.apparmor.security.beta.kubernetes.io/postgres: unconfined` annotation in the Cluster `inheritedMetadata` was tried earlier and never reached the pod. It isn't needed and can be removed from the Cluster YAML.
- Other multi-process containers on this node may hit the same denial, so check `dmesg` if something else starts failing mysteriously.
