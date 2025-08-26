# cks-build
Build Kubernetes ISO for Cloudstack

# Prequisite
Tested using ubuntu 24.04. Just run command:  
```shell
sudo apt install genisoimage  
sudo curl https://raw.githubusercontent.com/rosi-achmad/cks-build/refs/heads/main/install-docker.sh | sh  
sudo curl https://raw.githubusercontent.com/rosi-achmad/cks-build/refs/heads/main/create-kubernetes-binaries-iso.sh -o create-kubernetes-binaries-iso.sh && sudo chmod +x create-kubernetes-binaries-iso.sh
```

# Eg: To generate the latest kubernetes iso
1.33.4,		kubernetes version, see https://github.com/kubernetes/kubernetes/releases  
1.7.1,		CNI version, see https://github.com/containernetworking/plugins/releases  
1.33.0,		cri-tools version, see https://github.com/kubernetes-sigs/cri-tools/releases  
3.30.3,		calico addon for kubernetes, see https://github.com/projectcalico/calico/releases  
2.7.0,		kubernetes dashboard version, see https://github.com/kubernetes/dashboard/release

# Usage:  
```shell
./create-kubernetes-binaries-iso.sh OUTPUT_PATH KUBERNETES_VERSION CNI_VERSION CRICTL_VERSION NETWORK_YAML_CONFIG DASHBOARD_YAML_CONFIG [OPTIONAL_OUTPUT_FILENAME]
```

# Example:  
CNI using Calico:
```shell
./create-kubernetes-binaries-iso.sh ./ 1.33.4 1.7.1 1.33.0 https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/calico.yaml https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml setup-v1.32.1-calico  
```

CNI using Cilium:
```shell
./create-kubernetes-binaries-iso.sh ./ 1.33.4 1.7.1 1.33.0 https://raw.githubusercontent.com/rosi-achmad/cks-build/refs/heads/k8s-v1.33.4/cilium-install.yaml https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml setup-v1.32.1-cilium
```
