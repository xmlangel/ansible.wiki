로컬 에서 할경우 아래와같이 할수 있음.

1. ad-hoc 실행
```
ansible all -i "localhost," -c local -m shell -a 'echo hello world'
```

2. playbook 실행
```
ansible-playbook -i "localhost," -c local helloworld.yml 
```
- hello.yml
```
---
- hosts: all
  tasks:
    - shell: echo "hello world"
```

http://ansible.pickle.io/post/86598332429/running-ansible-playbook-in-localhost