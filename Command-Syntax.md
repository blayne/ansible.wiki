**Ping all Ansible monitored hosts with the remote user 'vagrant'**

`ansible -m ping -u vagrant all`

**Running a Playbook**

`ansible-playbook basic-playbook-1.yml -e "uservar=vagrant"`