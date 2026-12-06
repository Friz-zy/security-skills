# Kubernetes Sandboxes

Contents: [Workload](#configure-the-workload) · [Job](#job-template) ·
[Network](#network-mode) · [Sources](#sources)

Use only an approved sandbox namespace, service account, and runtime
profile. Creating a scoped sandbox Job does not authorize changes to
cluster security policy or access to production resources.

## Configure the Workload

- Retain Restricted Pod Security controls and any configured stronger
  runtime. Do not install gVisor/Kata or change the CNI for routine tests.
- Prefer `hostUsers: false` where the existing runtime supports it.
  If it is unsupported and separate user namespaces are not required by
  the approved profile, omit the field; do not disable an enforced policy.
- Drop all capabilities, disallow privilege escalation, use non-root,
  and preserve seccomp/AppArmor/SELinux enforcement.
- Disable automatic service-account token mounting. Use no hostPath,
  host devices, host PID/IPC/network namespaces, runtime socket, or unnecessary secrets.
- Use task-scoped PVC/emptyDir storage; apply [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts)
  and [Git protection](filesystem-git-caches.md#git-protection) to mounted inputs.
- Use existing namespace limits, quotas, and network controls. A manifest
  alone is not evidence that the CNI enforces network restrictions.

## Job Template

Replace the namespace and image placeholder with approved values before
submission. Choose limits suitable for the task. This example assumes
configured user-namespace support and an image containing `sh`.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  generateName: agent-sandbox-
  namespace: sandbox
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 600
  ttlSecondsAfterFinished: 300
  template:
    metadata:
      labels:
        workload: agent-sandbox
    spec:
      restartPolicy: Never
      automountServiceAccountToken: false
      hostUsers: false
      hostNetwork: false
      hostPID: false
      hostIPC: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: workload
          image: "registry.example/approved/toolchain@sha256:REPLACE_WITH_APPROVED_MANIFEST_DIGEST"
          command: ["sh", "-c", "id; pwd"]
          securityContext:
            privileged: false
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          env:
            - name: HOME
              value: /tmp
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: "2"
              memory: 2Gi
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 1Gi
```

Use the authorized create workflow for `generateName`, record the returned
Job identity for targeted cleanup under [Caches and outputs](filesystem-git-caches.md#caches-outputs).

## Network Mode

Prefer an existing default-deny sandbox policy. The following is an
example for an authorized namespace configuration, not an instruction to
change cluster policy as part of every run:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent-sandbox-isolation
  namespace: sandbox
spec:
  podSelector:
    matchLabels:
      workload: agent-sandbox
  policyTypes: [Ingress, Egress]
  ingress: []
  egress: []
```

NetworkPolicy requires an enforcing network plugin; allow policies are
additive. It does not by itself prove isolation from node endpoints or
provide the same guarantee as a disconnected VM. Reuse known cluster
configuration instead of auditing the CNI for every Job. Use a configured
fetch profile for necessary egress; keep later execution offline when possible.

Image pulls are performed by the node/runtime and are separate from Pod
egress. Apply [Private registries](private-registries.md) at the image-pull layer.

## Targeted Read-Only Inspection

In the approved context and namespace, compare the named Job and admitted
Pod with the launch record. Check only necessary security, mount, service
account, and runtime settings for the relevant containers, including init
containers. For the named policy, check that it selects the Pod and use
trusted evidence that the CNI enforces it. Do not list the namespace, read
Secret objects, or execute in the Pod as part of this review.

## Sources

- [Pod user namespaces](https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [kubectl get](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/)
