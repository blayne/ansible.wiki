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