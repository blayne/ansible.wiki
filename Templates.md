Templates are written in Jinja2 format.

Example - Writing a config file based on a given template
```
tasks:
- name: ensure apache is at the latest version
  yum: name=httpd state=latest

- name: write the apache config file
  template: src=templates/httpd.j2 dest=/etc/httpd.conf

- name: ensure apache is running
  service: name=httpd state=started
```

Example - Copy a file by evaluating a template to produce it
```
- name: Copy ansible inventory file to client
  template: src=templates/motd               # Jinja2 templates directory
            dest=/etc/motd
            owner=root group=root mode=0644
```