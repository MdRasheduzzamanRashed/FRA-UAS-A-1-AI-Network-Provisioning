# Setup guide (x86 / Intel-AMD VM)

> Written by Zaria Fahamida from her own installation on 30 December 2026.
> **Status: done.** The 2-UE network runs on the VM.

## Machine
| Item | Value |
|---|---|
| Host OS | Windows 10 Pro (build 19045) |
| Host hardware | Intel Core i5-6200U (2 cores / 4 threads), 8 GB RAM |
| VM software | VMware Workstation Pro |
| VM | Ubuntu Server 26.04.1 with Xfce desktop, 4 virtual CPUs, 4 GB RAM, 50 GB disk on `D:`, NAT network |
| Docker / Compose version | Docker 29.10.2 / Compose v5.8.1 |

### Why the VM is smaller than recommended
The README recommends 4 cores and 8 GB RAM. The host has only 8 GB in total, and Windows
needs part of it, so the VM has 4 GB. This was enough for the 2-UE network: about 1.4 GB
was in use while all 15 containers were running. Larger scenarios are not tested yet.
WSL is not used because of its known problems with SCTP (see README).

## Steps

### 1. Checks on the Windows host
The offline tests (11 of 11 pass) and a dry run of the 2-UE scenario were done on Windows first.

### 2. Create the VM
Create a VM in VMware with NAT and the disk on `D:`, then install Ubuntu Server 26.04.1.
Use the whole virtual disk for the root file system (the installer uses only about half of it):
```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

### 3. SSH and desktop
SSH is used to run commands from the Windows terminal. Xfce is optional.
```bash
sudo apt update
sudo apt install openssh-server
sudo apt install xorg xfce4 lightdm open-vm-tools-desktop
```

### 4. Docker
Install Docker from Docker's own repository, as described in the README. Then:
```bash
sudo usermod -aG docker $USER      # log out and in again afterwards
echo '{ "bip": "172.20.0.1/24" }' | sudo tee /etc/docker/daemon.json
sudo systemctl restart docker
docker run --rm hello-world
```

### 5. Other tools
```bash
sudo apt install git python3-yaml dkms curl
```
Install `mongodb-mongosh` from the MongoDB repository as described in the README.
`open5gs-dbctl` needs it to add the subscribers.

### 6. Project
```bash
git clone https://github.com/MdRasheduzzamanRashed/FRA-UAS-A-1-AI-Network-Provisioning.git
cd FRA-UAS-A-1-AI-Network-Provisioning
git checkout Zaria-Fahamida
git merge origin/main
```
Set `HOST_IP_ADDRESS` in `build-files/open5gs.env` to the address of the VM (`ip -4 addr`,
here `192.168.56.129`). The value is different on every machine, so it is not committed:
```bash
git update-index --assume-unchanged build-files/open5gs.env
```

### 7. Offline tests in the VM
```bash
python3 -m unittest discover -s tests -t .
```

### 8. Download the images
One image at a time, because the parallel download failed (see the problems below):
```bash
for image in $(docker compose --env-file build-files/open5gs.env \
    -f compose-files/basic/ueransim/docker-compose.yaml config --images | sort -u); do
  docker pull "$image"
done
```

### 9. Start the 2-UE network
```bash
python3 -m src.provisioning.agent --no-llm --intent tests/intents/two_ues.json | tee /tmp/z1.json
```

### 10. Stop the network
```bash
docker compose --env-file build-files/open5gs.env -f compose-files/generated/two-ues/docker-compose.yaml down
```

## Problems and solutions
| Problem (exact error message) | Cause | Solution |
|---|---|---|
| `ModuleNotFoundError: No module named 'yaml'` (offline tests on the Windows host) | PyYAML is not installed | `python -m pip install -r requirements.txt` in a virtual environment; afterwards all 11 tests pass |
| `C:` had only about 10 GB free | Visual Studio 2022 and package caches | Removed Visual Studio 2022 and stored the VM on `D:` |
| Windows had only 0.6 GB RAM free while the VM was running | The VM was set to 8 GB, which is all the memory of the host | Reduced the VM to 4 GB |
| Root file system had only 24 GB of the 50 GB disk | The Ubuntu Server installer leaves part of the LVM volume group unused | `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` |
| SSH to the VM: `No connection could be made because the target machine actively refused it` | The OpenSSH server was not installed | `sudo apt install openssh-server` |
| Copy and paste did not work in the VM window | The text console has no shared clipboard | Used SSH from the Windows terminal |
| Image download: `dial tcp [2600:...]:443: connect: network is unreachable` | The connection to Docker's download server failed while all 14 images were downloading in parallel | Downloaded the images one at a time; every image then worked |

## Result
The run took 65.8 seconds and all steps returned `ok`.

| UE | registered | pdu_session | IP | Packet loss | Average round-trip time |
|---|---|---|---|---|---|
| ue1 | true | true | 10.45.0.3 | 0 % | 33.2 ms |
| ue2 | true | true | 10.45.0.2 | 0 % | 19.9 ms |

![Successful run with two UEs](../results/screenshots/z1-two-ues-ok.png)
