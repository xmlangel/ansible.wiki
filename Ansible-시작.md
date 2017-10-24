원격 머신과 통신할 때 Ansible은 기본적으로 SSH 키를 사용하고 있다는 가정하에 동작한다. 

SSH키를 사용하는 것이 권장되지만 –ask-pass 옵션을 사용하여 패스워드 인증을 사용하는 것도 가능하다. 

만약 sudo 기능을 사용하고 이때에 비밀번호를 입력할 필요가 있다면 –ask-become-pass 옵션을 이용하여 이용 가능

Ansible은 단순한 방법으로 SSH를 원격 접속하지 않고, 전송은 Pluggable Transport를 지원하며 chroot, lxc, jail 컨테이너를 사용하여 관리되는 요소들을 로컬에서 관리한다고 한다.



