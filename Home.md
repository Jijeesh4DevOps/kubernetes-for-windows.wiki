Welcome to the kubernetes-for-windows wiki!

# setup ansible in windows system

Setup WSL with ubuntu in windows

<pre>
apt-get update
apt-get -y dist-upgrade
apt-get -y install software-properties-common
apt-add-repository -y ppa:ansible/ansible
apt-get update
apt-get install -y ansible python-pip 
pip install pywinrm
</pre>
# To view the current listeners that are running on the WinRM service, run the following command:
<pre>
To use this script, run the following in PowerShell:

$url = "https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1"
$file = "$env:temp\ConfigureRemotingForAnsible.ps1"

(New-Object -TypeName System.Net.WebClient).DownloadFile($url, $file)

powershell.exe -ExecutionPolicy ByPass -File $file
winrm enumerate winrm/config/Listener
</pre>



create user in  linux
<pre>
adduser ubuntu
password= ubuntu

enable sudo
ubuntu ALL=(ALL:ALL) ALL
</pre>
<pre>
enable ports 5986 and 5985 on windows to access WinRm
 </pre>
install chocolety package manager in windows
<pre>
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
</pre>

Edit username and password is located under
ansible/group_vars/

also edit inventory file for the host system
# Install Kubernetes packages using install-kubernetes.yml playbook 
In order to install basic Kubernetes packages on Windows and Linux nodes, run install-kubernetes.yml playbook:
<pre>
sh installk8s-node.sh
or
ansible-playbook -i inventory install-kubernetes.yml
</pre>
#  Create Kubernetes cluster with kubeadm using create-kubeadm-cluster.yml

<pre>
sh create-kubeadm-cluster.sh

Or

ansible-playbook -i inventory create-kubeadm-cluster.yml --tags=init
</pre>


