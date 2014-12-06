![Playbooks/Plays/Tasks](https://raw.githubusercontent.com/blayne/ansible/master/images/Playbook_Play_Task.png)

Playbooks are written in YAML.

Playbooks(Plays(Tasks(Modules)))

#### Playbook Directory Structure

```
webserver/
|- files
|  |- epel.repo.j2
|  |- RPM-GPG-KEY-EPEL-6
|- handlers
|  |- main.yml
|- tasks
|  |- main.yml
|- templates
|  |- httpd.conf.j2
```

* Each component executes in order, top-to-bottom.
* Handlers can be triggered by tasks and will run once at the end of a playbook.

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

Example 2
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