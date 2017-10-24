원격 머신과 통신할 때 Ansible은 기본적으로 SSH 키를 사용하고 있다는 가정하에 동작한다. 

### Parallelism and Shell Commands <https://github.com/xmlangel/ansible/wiki/Ansible-%EC%8B%9C%EC%9E%91#parallelism-and-shell-commands>
### File Transfer <https://github.com/xmlangel/ansible/wiki/Ansible-%EC%8B%9C%EC%9E%91#file-transfer>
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

# Parallelism and Shell Commands
가이드에서는 비밀번호를 입력하는 거 보다 ssh-agent를 이용해서 key 기반인증을 하는게 낳다고 한다.
-a 옵션을 이용하거나 -m 을 이용해서 shell command를 직접 입력할 수 있다.

```
ansible -i hosts all -a "/bin/bash /root/ansible_test/test.sh"

ansible -i hosts all -m shell -a  "/root/ansible_test/test.sh"

```
```
result
10.122.37.211 | SUCCESS | rc=0 >>
this is test
```

http://docs.ansible.com/ansible/latest/intro_adhoc.html#parallelism-and-shell-commands

```
Let’s use Ansible’s command line tool to reboot all web servers in Atlanta, 10 at a time. First, let’s set up SSH-agent so it can remember our credentials:

$ ssh-agent bash
$ ssh-add ~/.ssh/id_rsa
If you don’t want to use ssh-agent and want to instead SSH with a password instead of keys, you can with --ask-pass (-k), but it’s much better to just use ssh-agent.
```

Now to run the command on all servers in a group, in this case, atlanta, in 10 parallel forks:
```
$ ansible atlanta -a "/sbin/reboot" -f 10
```

/usr/bin/ansible will default to running from your user account. If you do not like this behavior, pass in “-u username”. If you want to run commands as a different user, it looks like this:

```
$ ansible atlanta -a "/usr/bin/foo" -u username
```

Often you’ll not want to just do things from your user account. If you want to run commands through privilege escalation:

```
$ ansible atlanta -a "/usr/bin/foo" -u username --become [--ask-become-pass]
```

Use --ask-become-pass (-K) if you are not using a passwordless privilege escalation method (sudo/su/pfexec/doas/etc). This will interactively prompt you for the password to use. Use of a passwordless setup makes things easier to automate, but it’s not required.

It is also possible to become a user other than root using --become-user:

```
$ ansible atlanta -a "/usr/bin/foo" -u username --become-user otheruser [--ask-become-pass]
```


The -f 10 in the above specifies the usage of 10 simultaneous processes to use. You can also set this in Configuration file to avoid setting it again. The default is actually 5, which is really small and conservative. You are probably going to want to talk to a lot more simultaneous hosts so feel free to crank this up. If you have more hosts than the value set for the fork count, Ansible will talk to them, but it will take a little longer. Feel free to push this value as high as your system can handle!

You can also select what Ansible “module” you want to run. Normally commands also take a -m for module name, but the default module name is ‘command’, so we didn’t need to specify that all of the time. We’ll use -m in later examples to run some other About Modules.


Note
The command - Executes a command on a remote node module does not support extended shell syntax like piping and redirects (although shell variables will always work). If your command requires shell-specific syntax, use the shell module instead. Read more about the differences on the About Modules page.
Using the shell - Execute commands in nodes. module looks like this:


```
$ ansible raleigh -m shell -a 'echo $TERM'
```


When running any command with the Ansible ad hoc CLI (as opposed to Playbooks), pay particular attention to shell quoting rules, so the local shell doesn’t eat a variable before it gets passed to Ansible. For example, using double rather than single quotes in the above example would evaluate the variable on the box you were on.



So far we’ve been demoing simple command execution, but most Ansible modules are not simple imperative scripts. Instead, they use a declarative model, calculating and executing the actions required to reach a specified final state. Furthermore, they achieve a form of idempotence by checking the current state before they begin, and if the current state matches the specified final state, doing nothing. However, we also recognize that running arbitrary commands can be valuable, so Ansible easily supports both.


# File Transfer

Ansible 은 SCP를 이용해서 많은 파일을 패러럴하게 복사할수 있다.
```
ansible -i hosts all -m copy -a  "src=test.txt  dest=/root/ansible_test/test.txt"
```
```
result
10.122.37.211 | SUCCESS => {
    "changed": true,
    "checksum": "e10b20a1a89efae352e2a60ae5b904792190f9ce",
    "dest": "/root/ansible_test/test.txt",
    "failed": false,
    "gid": 0,
    "group": "root",
    "md5sum": "cc95ede37809d2f1803980dd42506a31",
    "mode": "0644",
    "owner": "root",
    "size": 73,
    "src": "/root/.ansible/tmp/ansible-tmp-1508860461.32-204845801831980/source",
    "state": "file",
    "uid": 0

.
├── test.sh
└── test.txt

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
# Managing Packages

```
There are modules available for yum and apt. Here are some examples with yum.

Ensure a package is installed, but don’t update it:

$ ansible webservers -m yum -a "name=acme state=present"
Ensure a package is installed to a specific version:

$ ansible webservers -m yum -a "name=acme-1.5 state=present"
Ensure a package is at the latest version:

$ ansible webservers -m yum -a "name=acme state=latest"
Ensure a package is not installed:

$ ansible webservers -m yum -a "name=acme state=absent"
Ansible has modules for managing packages under many platforms. If there isn’t a module for your package manager, you can install packages using the command module or (better!) contribute a module for your package manager. Stop by the mailing list for info/details.
```