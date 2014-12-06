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