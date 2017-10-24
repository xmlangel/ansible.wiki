원격 머신과 통신할 때 Ansible은 기본적으로 SSH 키를 사용하고 있다는 가정하에 동작한다. 

SSH키를 사용하는 것이 권장되지만 –ask-pass 옵션을 사용하여 패스워드 인증을 사용하는 것도 가능하다. 

만약 sudo 기능을 사용하고 이때에 비밀번호를 입력할 필요가 있다면 –ask-become-pass 옵션을 이용하여 이용 가능

Ansible은 단순한 방법으로 SSH를 원격 접속하지 않고, 전송은 Pluggable Transport를 지원하며 chroot, lxc, jail 컨테이너를 사용하여 관리되는 요소들을 로컬에서 관리한다고 한다.

# 인벤토리(Inventory)

기본적으로 /etc/ansible/hosts 에 인벤터리를 생성하지만 -i 옵션으로 지정해서 사용하는것이 편하다.

호스트 아이피만 지정하는 거
```
   192.168.122.221
   192.168.122.222
   192.168.122.223
```

전체에대해서 비밀번호를 지정 가능
```
[all:vars]
ansible_connection=ssh
#ansible_ssh_user=root
#ansible_ssh_pass=비밀번호
```

key 기반이용

```
[master]
10.122.38.189 ansible_ssh_private_key_file=/home/test.pem ansible_ssh_user=ubuntu
```

비밀번호 이용
```
[slave]
10.122.37.211 ansible_ssh_user=root ansible_ssh_pass=비밀번호
```

```
[vagrant]
#10.0.2.15
```

이제 모든 노드에 핑을 때리려면 아래와 같이 하면된다.
```
ansible all -m ping
```

인벤토리 지정 master 에 대해서만 ping
```
ansible -i host master -m ping
```

#Parallelism and Shell Commands


# File Transfer

Ansible 은 SCP를 이용해서 많은 파일을 패러럴하게 복사할수 있다.
```
ansible atlanta -m copy -a "src=/etc/hosts dest=/tmp/hosts"
```

http://docs.ansible.com/ansible/latest/intro_adhoc.html#file-transfer

```
Here’s another use case for the /usr/bin/ansible command line. Ansible can SCP lots of files to multiple machines in parallel.


To transfer a file directly to many servers:

$ ansible atlanta -m copy -a "src=/etc/hosts dest=/tmp/hosts"
If you use playbooks, you can also take advantage of the template module, which takes this another step further. (See module and playbook documentation).

The file module allows changing ownership and permissions on files. These same options can be passed directly to the copy module as well:

$ ansible webservers -m file -a "dest=/srv/foo/a.txt mode=600"
$ ansible webservers -m file -a "dest=/srv/foo/b.txt mode=600 owner=mdehaan group=mdehaan"
The file module can also create directories, similar to mkdir -p:

$ ansible webservers -m file -a "dest=/path/to/c mode=755 owner=mdehaan group=mdehaan state=directory"
As well as delete directories (recursively) and delete files:

$ ansible webservers -m file -a "dest=/path/to/c state=absent"
```