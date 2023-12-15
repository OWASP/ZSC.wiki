## What is OWASP ZSC ?

<img src="https://camo.githubusercontent.com/25244200c371a611477ad97f0e91d8132a3b24d2/68747470733a2f2f7777772e6f776173702e6f72672f696d616765732f7468756d622f632f63662f5a7363312e706e672f32303070782d5a7363312e706e67" width="200"><img src="https://raw.githubusercontent.com/viraintel/OWASP-Nettacker/master/web/static/img/owasp.png" width="500">

OWASP ZeroDay Cyber Research Shellcoder [Generator] is an open source software in python language which lets you generate customized  shellcodes for listed operation systems. This software can be run on Linux/OSX under python [2.x and 3.x compatible].

![main](http://zsc.z3r0d4y.com/images/Snapshot_2015-07-26_191951.png)

## Usage of shellcodes

Shellcodes are small codes in assembly which could be use as the payload in software exploiting. Other usages are in malwares, bypassing antiviruses, obfuscated codes and etc.

## Why use OWASP ZSC ?

According to other shellcode generators same as metasploit tools and etc, OWASP ZSC using new encodes and methods which antiviruses won't detect.
OWASP ZSC encoderes are able to generate shellcodes with random encodes and that's lets you to get thousands new dynamic shellcodes with same job in just a second,that means you will not get a same code if you use random encodes with same commands, And that make OWASP ZSC one of the bests! otherwise it's gonna generate shellcodes for many operation systems in next versions. 

## Installation

Go to download page, and download last version in github. Extract and run installer.py, then you are able to run software with OWASP ZSC command or you can directly execute zsc.py without installing it.or you can follow these commands to install the last version:

`wget https://github.com/Ali-Razmjoo/OWASP-ZSC/archive/master.zip -O owasp-zsc.zip && unzip owasp-zsc.zip && rm -rf owasp-zsc.zip && mv OWASP-ZSC-master owasp-zsc && cd owasp-zsc && python installer.py`

## API

* New API URL [http://api.z3r0d4y.com/v2](http://api.z3r0d4y.com/v2)
* All inputs data could in GET or POST Method

* Show all payloads 
```
http://api.z3r0d4y.com/v2/?api_name=zsc&payload=show_all
```
* Search in payloads 
```
http://api.z3r0d4y.com/v2/?api_name=zsc&payload=show_all&limit=windows
```

* Generating shellcode

```
http://api.z3r0d4y.com/v2/?api_name=zsc&payload=windows_x86/add_admin/none&input=user~~~pass
http://api.z3r0d4y.com/v2/?api_name=zsc&payload=windows_x86/add_admin/xor_0x41424344&input=user~~~pass
```
* Generating obfuscate code
```
http://api.z3r0d4y.com/v2/
POST: api_name=zsc&payload=perl/simple_hex&input=print%20%22a%22%3B%0Aif%20%281%3D%3D1%29%7B%0Aprint%20%22b%22%3B%0A%7D
```

Maintainer: [https://www.secologist.com/](https://www.secologist.com/)