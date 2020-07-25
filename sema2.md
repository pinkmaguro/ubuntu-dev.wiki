
## passwd 강화  libpam-cracklib 설치

```
sudo apt install libpam-cracklib
```

```
grep cracklib -r /etc/pam.d/
---
password        requisite                       pam_cracklib.so retry=3 minlen=8 difok=3
```