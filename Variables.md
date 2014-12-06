Variables can come from several sources
* Playbooks
* Inventory (group vars, host vars)
* Command line
* Discovered variables (facts)

### Example 1

Playbook variables

```
---
- name: webserver configuration play
  hosts: webservers

  vars:
    http_port: 80
    max_clients: 200

  tasks:
  - name: ensure that apache is installed
    yum: name=httpd state=present

  - name: write the apache config file
    template: src=httpd.j2 dest=/etc/httpd.conf
    notify:
    - restart apache

  - name: ensure apache is running
    service: name=httpd state=started

  handlers:
    - name: restart apache
      service: name=httpd state=restarted
```

### Example 2

Command line variables  
`ansible-playbook basic-playbook-1.yml -e "uservar=vagrant"`

Accessing the `uservar` variable that was set
```
---
- name: install and start apache
  hosts: tag_Demo_webservers
  remote_user: "{{ uservar }}"
  sudo: true
  sudo_user: root

  tasks:

  - name: install httpd
    yum: name=httpd state=present

  - name: start httpd
    service: name=httpd state=running
```

### Iterating

Use `with_items`.
```
---
- hosts: webservers
  vars:
    vhosts:
    - myhost.com
    - myhost2.com
    - myhost3.com

  tasks:
  - name: create a virtual host file for {{ item }}
    template: src={{ item }}.j2 dest=/etc/httpd/conf.d/{{ item }}
    with_items: vhosts

  - name: do something against {{ inventory_hostname }}
    command: echo "I'm on {{ inventory_hostname }}"
```

Also available: `with_together`, `with_subelements`, `with_sequence`, `with_random_choice`, `with_first_found`, `with_lines`, `with_flattened`

### Discovered Variables

To discover variables on 'host1' from the command line  
`ansible -m setup <hostname>`

Output
```
"ansible_os_family": "RedHat",
"ansible_distribution": "CentOS",
"ansible_hostname": "webserver1",
"ansible_default_ipv4": {
    "address": "172.16.183.141",
    "alias": "eth0",
    ...
}
```

### Variables File

```
mode: http
listenport:8888
daemonname: myapplb
balance: roundrobin
iface: '{{ ansible_default_ipv4.interface }}'
```