## 1.9.0
*December 24th 2026*

- Add `--k8s-load-balancer-mode` argument in master script. Options are `layer2` (default) or `bgp`.
- Add `--k8s-bgp-peer-address`, `--k8s-bgp-peer-asn`, `--k8s-bgp-local-asn` and `--k8s-bgp-password` arguments in master script.
- When `--k8s-bgp-peer-address` is not specified and load-balancer mode is BGP, BGP will be enabled and the IP pool created but without peering configuration.
- Fix bug in which MetalLB was not announcing load balancer IPs on master nodes due to label. Now bypassed when `--k8s-allow-master-node-schedule` is `true`. 

## 1.8.1
*September 2nd 2026*

- Fix issue where for kubeadmin InitConfiguration in API kubeadm.k8s.io/v1beta3 has been removed in 1.37.0.
- Update master node doc with correct version parameter value.

## 1.8.0
*August 3rd 2026*

- Add Gateway API CRDs. Can be disabled with `--k8s-install-gateway-api=false`
- Add `--k8s-cni-options` argument in master script to pass additional options to `cilium install`.
- Add `--k8s-load-balancer` argument in master script. Options are `metallb` (default), `cilium` or `none`.
- When `--k8s-load-balancer` is `cilium`, kube-proxy replacement is enabled and the kube-proxy installation is skipped automatically (unless a custom kubeadm config file is provided).
- Cilium's Gateway API controller is enabled automatically when the Gateway API CRDs are installed and kube-proxy replacement is enabled.
- Add `--k8s-gateway-api-release` argument in master script to choose the release channel.
- Add `--k8s-gateway-api-version` argument in master script.
- Add `--k8s-cni-version` argument in master script.
- `--k8s-cni none` now warns that `--k8s-load-balancer` will be set to `none` (previously the MetalLB installation was skipped silently).
- `--k8s-load-balancer-ip-range` is no longer required when `--k8s-load-balancer` is `none`.

## 1.7.1
*July 7th 2026*

- Fix MetalLB Speaker and FFR tolerations not being applied.
- Fix race condition with MetalLB IPAddressPool resource creation and validating webhook

## 1.7.0
*October 17th 2025*

- Add new scripts and documentation for VMware CSI and CPI drivers.
- Add `--k8s-cloud-provider` argument in master and worker scripts to support VMware CPI driver.
- Add support for custom kubeadm config file join worker nodes.
- Generate kubeadm config file for worker nodes if not specified.
- Remove docker and move to containerd only.
- Fix bug in pick_pkg_ver which occurs only when running manually.
- Fix line endings from CRLF to LF.

### 1.6.1
*September 17th 2025*

- Fix kubernetes version parameter to allow and use patch version (1.23.45)
- Extract kubernetes version from kubeadm config file if provided.
- Only grab latest version from GitHub when `$k8sVersion` is `latest`.
- Packages kubeadm, kubelet and kubectl now marked `hold`. 

---
### 1.6.0
*September 14th 2025*

- Add support for Flux CD !
- Update documentation: wording, formatting, spelling mistakes and references.

---
### 1.5.0
*September 9th 2025*

- Includes an option to set the pod network and service CIDRs
- Includes option to provide a cluster name (triggers the creation of a config file for `kubeadm init`)

---
### 1.4.1
*September 6th 2025*

- Control-Plane taint toleration added to Hubble regardless of `--k8s-allow-master-node-schedule` parameter
- Control-Plane taint toleration added to MetalLB
- Control-Plane taint toleration added to Metrics server
- Adds 5 min wait to each apt-get command in case anther process is locking `/var/lib/dpkg/lock-frontend`

---
### 1.4.0
*September 5th 2025*

- Include option to provide kubeadm config file instead
- Add validation around new `--k8skubeadm-config` param
- Fix bug in which setting NFS default to true meant having two default storage classes

---
### 1.3.0
*April 26th 2025*

- Add installation of Metrics Server

---
### 1.2.0
*March 26th 2025*

- Add feature for installing Cilium CNI.
- Refactor control-plane node taint removal steps.
- Add 10 second sleep after any warning message.
- Fun improvements to splash screen.
- Hide output of `apt-get update`.

Tested with:

- Ubuntu Server 24.04
- Kubernetes Version 1.32.3

---
### 1.1.0
*March 24th 2025*

- Add feature for choosing CNI.

Tested with:

- Ubuntu Server 24.04
- Kubernetes Version 1.32.3

---
### 1.0.1
*March 23th 2025*

- Use community package repository (pkgs.k8s.io). (Google ones are dead)
- Use GitHub to determine latest version (required due to the above).
- Add validation for `--k8s-version` parameter.
- Reorder steps, placing prerequisite config between package install and `kubeadm [init|join]`. Also place splash and sudo checks at top of script.
- Add script version to banner.
- Change CIDR generator code so it doesn't break syntax highlighting.
- Added `--k8s-kubeadm-options` parameter.
- Added `set -euo pipefail` to terminate script on failure.
- Update documentation.
- Added 1 second sleep before `apt-get update` due to observed file locks / race conditions.
- Added changelog.md.

Tested with:

- Ubuntu Server 24.04
- Kubernetes Version 1.32.3
