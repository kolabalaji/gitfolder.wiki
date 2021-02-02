Last login: Tue Feb  2 20:28:18 on ttys000
The default interactive shell is now zsh.
To update your account to use zsh, please run `chsh -s /bin/zsh`.
For more details, please visit https://support.apple.com/kb/HT208050.

# **Required PIP below installing Ansible:**

(base) SriGanesh:~ ganeshbalaji$ **curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py**
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 1884k  100 1884k    0     0  31482      0  0:01:01  0:01:01 --:--:-- 33604

(base) SriGanesh:~ ganeshbalaji$ **python get-pip.py --user**
Collecting pip
  Downloading pip-21.0.1-py3-none-any.whl (1.5 MB)
     |████████████████████████████████| 1.5 MB 35 kB/s 
Installing collected packages: pip
  WARNING: The scripts pip, pip3 and pip3.7 are installed in '/Users/ganeshbalaji/.local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed pip-21.0.1

**# Installing Ansible**

(base) SriGanesh:~ ganeshbalaji$ **python -m pip install --user ansible**
Collecting ansible
  Downloading ansible-2.10.6.tar.gz (29.6 MB)
     |████████████████████████████████| 29.6 MB 3.4 MB/s 
Collecting ansible-base<2.11,>=2.10.5
  Downloading ansible-base-2.10.5.tar.gz (5.7 MB)
     |████████████████████████████████| 5.7 MB 3.2 MB/s 
Requirement already satisfied: jinja2 in /opt/anaconda3/lib/python3.7/site-packages (from ansible-base<2.11,>=2.10.5->ansible) (2.11.1)
Requirement already satisfied: PyYAML in /opt/anaconda3/lib/python3.7/site-packages (from ansible-base<2.11,>=2.10.5->ansible) (5.3)
Requirement already satisfied: cryptography in /opt/anaconda3/lib/python3.7/site-packages (from ansible-base<2.11,>=2.10.5->ansible) (2.8)
Requirement already satisfied: packaging in /opt/anaconda3/lib/python3.7/site-packages (from ansible-base<2.11,>=2.10.5->ansible) (20.1)
Requirement already satisfied: cffi!=1.11.3,>=1.8 in /opt/anaconda3/lib/python3.7/site-packages (from cryptography->ansible-base<2.11,>=2.10.5->ansible) (1.14.0)
Requirement already satisfied: six>=1.4.1 in /opt/anaconda3/lib/python3.7/site-packages (from cryptography->ansible-base<2.11,>=2.10.5->ansible) (1.14.0)
Requirement already satisfied: pycparser in /opt/anaconda3/lib/python3.7/site-packages (from cffi!=1.11.3,>=1.8->cryptography->ansible-base<2.11,>=2.10.5->ansible) (2.19)
Requirement already satisfied: MarkupSafe>=0.23 in /opt/anaconda3/lib/python3.7/site-packages (from jinja2->ansible-base<2.11,>=2.10.5->ansible) (1.1.1)
Requirement already satisfied: pyparsing>=2.0.2 in /opt/anaconda3/lib/python3.7/site-packages (from packaging->ansible-base<2.11,>=2.10.5->ansible) (2.4.6)
Building wheels for collected packages: ansible, ansible-base
  Building wheel for ansible (setup.py) ... done
  Created wheel for ansible: filename=ansible-2.10.6-py3-none-any.whl size=48356568 sha256=c11fcbf9b6a064530f38ef907a0bfcf9a890e56e7baa5c46f36fba8d20fcf29d
  Stored in directory: /Users/ganeshbalaji/Library/Caches/pip/wheels/11/e8/3e/5b61545104d6ef59138aaab5dba69ffe21bc4575d86b140528
  Building wheel for ansible-base (setup.py) ... done
  Created wheel for ansible-base: filename=ansible_base-2.10.5-py3-none-any.whl size=1870022 sha256=f9d735779ecc6e9cc76c7e537ff3e14df83cf0a85486c204893af2248c2580e4
  Stored in directory: /Users/ganeshbalaji/Library/Caches/pip/wheels/15/35/1e/aed68a68d11bc538e1962939b077cc21150946eb34460819f2
Successfully built ansible ansible-base
Installing collected packages: ansible-base, ansible
Successfully installed ansible-2.10.6 ansible-base-2.10.5

**# As per my requirement I am installing Paramiko**

(base) SriGanesh:~ ganeshbalaji$ **python -m pip install --user paramiko**
Collecting paramiko
  Downloading paramiko-2.7.2-py2.py3-none-any.whl (206 kB)
     |████████████████████████████████| 206 kB 85 kB/s 
Collecting pynacl>=1.0.1
  Downloading PyNaCl-1.4.0-cp35-abi3-macosx_10_10_x86_64.whl (380 kB)
     |████████████████████████████████| 380 kB 14 kB/s 
Collecting bcrypt>=3.1.3
  Downloading bcrypt-3.2.0-cp36-abi3-macosx_10_9_x86_64.whl (31 kB)
Requirement already satisfied: cryptography>=2.5 in /opt/anaconda3/lib/python3.7/site-packages (from paramiko) (2.8)
Requirement already satisfied: cffi>=1.1 in /opt/anaconda3/lib/python3.7/site-packages (from bcrypt>=3.1.3->paramiko) (1.14.0)
Requirement already satisfied: six>=1.4.1 in /opt/anaconda3/lib/python3.7/site-packages (from bcrypt>=3.1.3->paramiko) (1.14.0)
Requirement already satisfied: pycparser in /opt/anaconda3/lib/python3.7/site-packages (from cffi>=1.1->bcrypt>=3.1.3->paramiko) (2.19)
Installing collected packages: pynacl, bcrypt, paramiko
Successfully installed bcrypt-3.2.0 paramiko-2.7.2 pynacl-1.4.0

**# Verifying Ansible installation:**

(base) SriGanesh:~ ganeshbalaji$ ansible --version
WARNING: Executing a script that is loading libcrypto in an unsafe way. This will fail in a future version of macOS. Set the LIBRESSL_REDIRECT_STUB_ABORT=1 in the environment to force this into an error.
ansible 2.7.0
  config file = None
  configured module search path = [u'/Users/ganeshbalaji/.ansible/plugins/modules', u'/usr/share/ansible/plugins/modules']
  ansible python module location = /Library/Python/2.7/site-packages/ansible
  executable location = /usr/local/bin/ansible
  python version = 2.7.16 (default, Nov 23 2020, 08:01:20) [GCC Apple LLVM 12.0.0 (clang-1200.0.30.4) [+internal-os, ptrauth-isa=sign+stri
(base) SriGanesh:~ ganeshbalaji$ 
