### Package Management

Example - Ensure that packages are present
```
# yum
- name: install httpd
  yum: name=httpd state=present

# apt
- name: install httpd
  apt: name=httpd-2.0 state=present
```

Example - Install a set of packages in one transaction
```
- name: install a set of packages
  yum: name={{ item }} state=present
  with_items:
    - httpd
    - php
    - git
    - mysql-client
```

Advanced keywords: `failed_when`, `changed_when`, `until`, `ignore_errors`

### Rolling Updates/Orchestration

`serial`

Example
```
- hosts: tag_Demo_webservers
  remote_user: "{{ uservar }}"
  sudo: true
  serial: 1
```

`pre_tasks` and `delegate_to`

Example
```
- hosts: tag_Demo_webservers
  remote_user: "{{ uservar }}"
  sudo: true
  serial: 1

  pre_tasks:
  - name: disable nagios alerts for this host webserver service
    nagios: action=disable_alerts host={{ ansible_hostname }} services=webserver

  - name: disable the server in haproxy
    shell: echo "disable server myapplb/{{ ansible_hostname }}" | socat stdio /var/lib
    delegate_to: "{{ item }}"
    with_items: groups.tag_Demo_lbservers
```

`post_tasks`

Example
```
- hosts: tag_Demo_webservers
  remote_user: "{{ uservar }}"
  sudo: true
  serial: 1

  pre_tasks:
  - name: disable nagios alerts for this host webserver service
    nagios: action=disable_alerts host={{ ansible_hostname }} services=webserver

  - name: disable the server in haproxy
    shell: echo "disable server myapplb/{{ ansible_hostname }}" | socat stdio /var/lib
    delegate_to: "{{ item }}"
    with_items: groups.tag_Demo_lbservers

  roles:
  - common
  - base-apache
  - web

  post_tasks:
  - name: Enable the server in haproxy
    shell: echo "enable server myapplb/{{ ansible_hostname }}" | socat stdio /var/lib
    delegate_to: "{{ item }}"
    with_items: groups.tag_Demo_lbservers

  - name: re-enable alerts
    nagios: action=enable_alerts host={{ ansible_hostname }} services=webserver
    delegate_to: "{{ item }}"
    with_items: groups.tab_Demo_monitoring
```

### Lookups

Example - Lookup of a public SSH key to be used in a playbook
```
- name: set up authorized keys for demo boxes
  authorized_key: user=vagrant key="{{ lookup('file', 'id_rsa.pub') }}"
                  manage_dir=yes state=present
```