There are currently over 2,000 built-in modules.

Examples
* Package management: yum, apt
* Remote execution: command, shell
* Service management: service
* File handling: copy, template
* SCM: git, subversion

Example - command and shell
```
- name: turn off selinux
  command: /sbin/setenforce 0               # executes the command without a shell
                                            # (or environment)
- name: ignore return code
  shell: /usr/bin/somecommand && /bin/true  # actually launches a shell
```

### Wrapping

Long lines can wrap.

Example
```
- name: Copy ansible inventory file to client
  copy: src=/etc/ansible/hosts
        dest=/etc/ansible/hosts
        owner=root group=root mode=0644
```