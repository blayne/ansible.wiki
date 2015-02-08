Default host inventory location: ```/etc/ansible/hosts```.  The inventory file can also be specified with the environment variable ```ANSIBLE_HOSTS``` and on the ansible command line with the ```-i``` option.

### Basic Structure
```
[group-1]
host-1.example.com
host-2.example.com

[group-2]
host-3.example.com
host-4.example.com
```

### Ranges
```
[group1]
host-[01:05].example.com

[group2]
host-[a:f].example.com
```

### Non-standard SSH ports
```
[group1]
host-1.example.com:2222
```

### SSH tunnel
```
[group1]
# tunnel through the local host (ip: 192.168.0.1) on port 5555
# to get to myhost, the destination managed host
myhost ansible_ssh_port=5555
 ansible_ssh_host=192.168.0.1
```

### Nested Groups
```
[east]
host1
host2

[west]
host3
host4

[us:children]
east
west
```