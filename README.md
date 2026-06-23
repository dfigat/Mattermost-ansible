## OPENSTACK

Otwarte porty dla VM:

```
22, 80, 443
```
Do maszyny musi być podpięty dodatkowy 

```
VOLUME (>50 GB)
```

## ANSIBLE

### TRZEBA ZMIENIĆ:
> ./hosts

```
#IP only  
mattermost ansible_host=X.X.X.X ansible_user=rocky ansible_become=true
```
> ./host_vars/mattermost.yml

```
domain: "your_domain" 
admin_email: admin_email
```

### INSTALACJA ANSIBLE (kilka przykładów)


```
sudo dnf install epel-release
sudo dnf install ansible-core
```

---


```
sudo apt update
sudo apt install ansible
```
---

```
mkdir -p ~/.venv
python3 -m venv ~/.venv/ansible
source ~/.venv/ansible/bin/activate
pip install ansible
pip install molecule ansible-lint yamllint
```

### ODSZYFROWAĆ KLUCZ

```
echo "very stron password" > secrets-pass
ansible-vault decrypt ssh-keys/key
Decryption successful
```

Najlepiej podmień go na swój albo nowy klucz i zmień `secrets-pass`:

```
ansible-vault encrypt ssh-keys/ke
```

### INSTALACJA `requirements.yml`:

```
ansible-galaxy role install -r requirements.yml
```

### URUCHOMIENIE ANSIBLE:

```
ansible-playbook site.yml
```

#### Ansible może zatrzymać się dłużej na:

```
TASK [Install dependencies]
RUNNING HANDLER [Reboot host]
TASK [geerlingguy.docker : Install Docker packages (with downgrade option).]
```

#### A nawet długo na:

```
TASK [eosc.disk-configuration : Create ext4 filesystems]
TASK [eosc.disk-configuration : Create the ext4 filesystem with our label]
```