Playbooks are written in YAML.

Example 1

```
---
- name: install and start apache  # name of the playbook
  hosts: webservers               # what hosts this playbook targets
  user: root                      # what system user Ansible will use to
                                  # execute the playbook
  tasks:                          # two tasks to execute

  - name: install httpd           # use yum to install an http server
    yum: name=httpd state=present

  - name: start httpd             # use the service module to set the state
    service: name=httpd state=running
```