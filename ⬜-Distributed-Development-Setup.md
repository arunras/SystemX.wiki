# 1. Fundamental System Configuration & Package Manager
Before writing code, configure your OS environment and install a package manager to handle dependencies efficiently.  
* **Command Line Tools:** Download Apple's essential compilers and build tools:  
```Bash
xcode-select --install
```

* **Package Manager:** Install [Homebrew](https://brew.sh/) to automate installation of development utilities:
```Bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

* **Terminal & Shell:** Swap the default Terminal for a modern tool like [iTerm2](https://iterm2.com/) or [Warp](https://www.warp.dev/) to utilize split panes, advanced search, and AI-assisted workflows. Enhance your shell using [Oh My Zsh](https://ohmyz.sh/).

# 2. Distributed Version Control System (DVCS)
Distributed development mandates a robust version control foundation to safely branch and merge across asynchronous teams.  

1. **Install Git via Homebrew:**
```Bash
brew install git
```
2. Configure Global Credentials:
```Bash
git config --global user.name "Arun"
git config --global user.email "arunrasx@gmail.com"
```
3. SSH Key Authentication: Generate a secure cryptographic keys to securely connect to remote repository hosts (like Github or Gitlab):  
```Bash
ssh-keygen -t ed25519 -C "arunrasx@gmail.com"
```
Add the generated public key (`~/.ssh/id_ed25519.pub`) to your repository host's settings to bypass password authentication securely.

# 3. Containerization & Virtualization
Distributed applications rely on running uniform components isolated across multiple nodes.  

| Technology Type | Recommended Mac Tool | Best Used For |
| :----------- | :------------: | :------------ |
| Containerization         |     [Docker Desktop](https://www.docker.com/products/docker-desktop/) or [OrbStack](https://orbstack.dev/)       |  Microservices architectures, local container orchestration and Kubernetes environments |
|ARM Virtualization|[UTM](https://mac.getutm.app/)|Running Linux/ARM distributions locally with near-native speed on Apple Silicons Macs|
|Intel Virtualization|[VirtualBox](https://www.virtualbox.org/) or [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor.html)|Running legacy x86 system VMs or multi-node Linux network architectures on Intel chips|

