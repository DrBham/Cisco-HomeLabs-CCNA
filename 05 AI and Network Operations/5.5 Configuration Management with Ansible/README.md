# 5.5 Configuration Management with Ansible

**Exam topic:** Use configuration management mechanisms such as Ansible to execute commands.

**Domain:** 5.0 AI, and Network Operations and Management (10%) · **Status:** Baseline theory · **Lab:** planned (GNS3: Linux host with Ansible + IOS/IOS XE routers; Packet Tracer cannot run Ansible)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Ansible is a tool that runs the same task on many devices at once from one computer. You list your devices in an inventory file, write the steps in a playbook (a YAML text file), and run it. For Cisco devices Ansible simply logs in over SSH and types the commands for you, then collects the output. It needs no software installed on the routers, which is one reason it is popular in networking.

## 📚 Theory

### Key ideas

| Term | Meaning |
|---|---|
| **Control node** | The Linux/macOS machine (or WSL) where Ansible is installed and run |
| **Managed nodes** | The routers and switches it manages |
| **Agentless** | Nothing is installed on managed nodes [1]. Network devices are reached over SSH [5] or an API |
| **Inventory** | File listing devices and groups, plus variables such as OS type and username [2] |
| **Playbook** | YAML file with one or more **plays**, each with **tasks** [3] |
| **Module** | The unit of work a task calls, e.g. `cisco.ios.ios_command` [4] |
| **Collection** | A package of modules and plugins, e.g. `cisco.ios`, `ansible.netcommon` |
| **Connection plugin** | How Ansible reaches the device: `ansible.netcommon.network_cli` for CLI over SSH [5] |

### Inventory

```yaml
# inventory.yml
all:
  children:
    ios_routers:
      hosts:
        R1:
          ansible_host: 192.168.56.11
        R2:
          ansible_host: 192.168.56.12
      vars:
        ansible_connection: ansible.netcommon.network_cli
        ansible_network_os: cisco.ios.ios
        ansible_user: admin
```

`ansible_network_os` tells Ansible which platform it talks to; the connection is SSH via `network_cli` [2][5]. Passwords belong in an encrypted **Ansible Vault** file, not in the inventory [2].

### Executing commands: `ios_command`

`cisco.ios.ios_command` sends commands to an IOS device and returns the output. It is meant for **exec (show) commands**, not configuration mode [4]:

```yaml
# show_version.yml
- name: Collect version and interface status
  hosts: ios_routers
  gather_facts: false
  tasks:
    - name: Run show commands
      cisco.ios.ios_command:
        commands:
          - show version | include uptime
          - show ip interface brief
      register: output

    - name: Print the result
      ansible.builtin.debug:
        var: output.stdout_lines
```

```text
ansible-playbook -i inventory.yml show_version.yml -k
```

`-k` asks for the SSH password. `register` stores the result; `stdout_lines` holds the output split into lines [4]. `wait_for` can make the task wait until the output matches a condition (for example an interface is up) [4].

### Changing configuration

Configuration uses other modules, e.g. `cisco.ios.ios_config` (sends configuration lines) or resource modules such as `cisco.ios.ios_interfaces` that describe the desired state [6]:

```yaml
    - name: Set the login banner
      cisco.ios.ios_config:
        lines:
          - banner motd ^Authorized access only^
```

Most resource modules are **idempotent**: running the playbook again reports `ok` instead of `changed` if the device already matches (see 5.3).

### Ad-hoc commands

One-off tasks without a playbook:

```text
ansible ios_routers -i inventory.yml -m cisco.ios.ios_command -a "commands='show clock'" -k
```

### Reading the results

| Status | Meaning |
|---|---|
| `ok` | Task ran; nothing changed |
| `changed` | Task changed the device |
| `failed` | Error: read the message (authentication, unreachable, command rejected) |
| `unreachable` | SSH connection failed |

`PLAY RECAP` at the end counts each status per host.

## 🧪 Lab

Planned in GNS3: an Ubuntu VM with Ansible and two or three Cisco IOS routers; run `ios_command` to collect `show` output from all of them, then change a banner with `ios_config` and show idempotence.

## 📖 Glossary

| Term | Meaning |
|---|---|
| YAML | A human-readable text format using indentation; Ansible playbooks and inventories are written in it |
| Control node | Where Ansible runs |
| Module | A reusable task unit, such as `ios_command` |
| Idempotent | Safe to run repeatedly; only changes what is different |
| Ansible Vault | Ansible's tool for encrypting secrets |
| FQCN | Fully qualified collection name, e.g. `cisco.ios.ios_command` |

## 🔗 Sources

1. Ansible Community Documentation, *Network Automation: Basic Concepts* (control node, managed nodes without Ansible installed, inventory, playbooks, modules): <https://docs.ansible.com/projects/ansible/latest/network/getting_started/basic_concepts.html>
2. Ansible Community Documentation, *Build Your Inventory* (groups, `ansible_network_os`, `ansible_connection`, protecting passwords with ansible-vault): <https://docs.ansible.com/projects/ansible/latest/network/getting_started/first_inventory.html>
3. Ansible Community Documentation, *Run Your First Command and Playbook*: <https://docs.ansible.com/projects/ansible/latest/network/getting_started/first_playbook.html>
4. Ansible Community Documentation, *cisco.ios.ios_command module* (parameters `commands`, `wait_for`, return values `stdout`, `stdout_lines`, notes on configuration mode): <https://docs.ansible.com/projects/ansible/latest/collections/cisco/ios/ios_command_module.html>
5. Ansible Community Documentation, *ansible.netcommon.network_cli connection*: <https://docs.ansible.com/projects/ansible/latest/collections/ansible/netcommon/network_cli_connection.html>
6. Ansible Community Documentation, *Cisco.Ios collection index* (list of modules including `ios_config` and resource modules): <https://docs.ansible.com/projects/ansible/latest/collections/cisco/ios/index.html>
