# Istio / Kubernetes upgrade checklist
1. Confirm target Kubernetes minor version against Istio's currently supported window
   (each Istio minor only supports a 5-version K8s range — verify before every upgrade).
2. Do not assume the previous pairing still holds after a K8s bump.
3. Update infra/terraform/modules/istio version constraints accordingly.
