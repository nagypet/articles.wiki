Recently I was given a new Windows domain account for my company laptop. To my suprise previous docker containers and images were gone. What to do? 

Containers, images and volumes are stored within the WSL subsystem, but the underlaying files are stored within the Users folder:

```
C:\Users\NagyPeter\AppData\Local\Docker\wsl>dir /S

 Directory of C:\Users\NagyPeter\AppData\Local\Docker\wsl

2020. 12. 05.  13:49    <DIR>          .
2020. 12. 05.  13:49    <DIR>          ..
2020. 12. 05.  13:49    <DIR>          data
2020. 12. 05.  13:47    <DIR>          distro
               0 File(s)              0 bytes

 Directory of C:\Users\NagyPeter\AppData\Local\Docker\wsl\data

2020. 12. 05.  13:49    <DIR>          .
2020. 12. 05.  13:49    <DIR>          ..
2022. 01. 07.  08:09    31 719 424 000 ext4.vhdx
               1 File(s) 31 719 424 000 bytes

 Directory of C:\Users\NagyPeter\AppData\Local\Docker\wsl\distro

2020. 12. 05.  13:47    <DIR>          .
2020. 12. 05.  13:47    <DIR>          ..
2022. 01. 07.  08:09       108 003 328 ext4.vhdx
               1 File(s)    108 003 328 bytes
```

One only have to copy those two files into the corresponding subfolder of the new account. 

1. Create a new local admin account, let's call it dockerrescue
1. Start ones Docker Desktop within your new account in order to initialize the file storage
1. Reboot your computer
1. Log in with dockerrescue
1. Copy both vhdx files into your new account
1. Replace permissions on the two new files with ones of the AppData\Local\Docker folder
1. Log out dockerrescue, log in with your new account. That's it.