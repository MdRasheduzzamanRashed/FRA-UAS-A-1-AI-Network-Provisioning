# Setup guide (x86 / Intel-AMD VM)

> Written by Zaria Fahamida. **Status: in progress.** The network has not been run on the VM yet.
> Items marked "planned" or "open" are not done or not tested.

## Machine
| Item | Value |
|---|---|
| Host OS | Windows 10 Pro (build 19045) |
| Host hardware | Intel Core i5-6200U (2 cores / 4 threads), 8 GB RAM |
| VM software | Hyper-V (planned) |
| VM | Ubuntu Server 26.04, 4 virtual CPUs, about 4 GB RAM, 50 GB disk on `D:` (planned) |
| Docker / Compose version | open |

### Why the VM is smaller than recommended
The README recommends 4 cores and 8 GB RAM. The host has only 8 GB in total, and Windows
needs part of it. The plan is therefore a VM with about 4 GB RAM and Ubuntu Server, which has no
desktop and needs less memory. Whether this is enough for the 2-UE network still has to be tested.
WSL is not used because of its known problems with SCTP (see README).

## Steps
- [x] Check the host hardware and free disk space
- [ ] Turn on Hyper-V
- [ ] Create the VM and install Ubuntu Server 26.04
- [ ] Install Docker, mongosh and PyYAML in the VM
- [ ] Set the Docker network address and `HOST_IP_ADDRESS`
- [ ] Run the offline tests in the VM
- [ ] Start the 2-UE network and check registration, PDU session and ping

## Problems and solutions
| Problem (exact error message) | Cause | Solution |
|---|---|---|
| `ModuleNotFoundError: No module named 'yaml'` (offline tests on the Windows host) | PyYAML is not installed | `python -m pip install -r requirements.txt` (open: still to be run) |

## Result
Open. A screenshot will be added after the first successful run.
