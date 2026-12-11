# Analizar diferentes archivos de registro y conocer su importancia.
La [sesión de terminal](terminal.md) recoge el estado del sistema en ejecución. Los registros conservan actividad anterior y ayudan a reconstruir lo ocurrido.  
Estos archivos de registro también pueden agregarse al [informe de la práctica](report-file.md) o almacenarse por separado.   
- `auth.log` recoge mensajes de autenticación y autorización.
- `btmp` conserva intentos fallidos de inicio de sesión registrados.
- `wtmp` conserva el historial de inicios y cierres de sesión. Para consultar las sesiones actuales se puede usar `who`.

## auth.log
```bash
[root@secOps analyst]# cat /var/log/auth.log | less

May  8 12:49:14 labvm systemd-logind[479]: Watching system buttons on /dev/input/event3 (QEMU QEMU USB Keyboard)
May  8 12:49:15 labvm lightdm: pam_unix(lightdm-greeter:session): session opened for user lightdm(uid=112) by (uid=0)
May  8 12:49:15 labvm systemd-logind[479]: New session c1 of user lightdm.
May  8 12:49:15 labvm systemd: pam_unix(systemd-user:session): session opened for user lightdm(uid=112) by (uid=0)
May  8 12:49:15 labvm lightdm: pam_succeed_if(lightdm:auth): requirement "user ingroup nopasswdlogin" not met by user "analyst"
May  8 12:49:15 labvm sshd[826]: Server listening on 0.0.0.0 port 22.
May  8 12:49:15 labvm sshd[826]: Server listening on :: port 22.
May  8 10:49:41 labvm lightdm: pam_unix(lightdm:session): session opened for user analyst(uid=1002) by (uid=0)
May  8 10:49:41 labvm systemd-logind[479]: New session c2 of user analyst.
May  8 10:49:41 labvm systemd-logind[479]: Removed session c1.
May  8 10:49:41 labvm systemd: pam_unix(systemd-user:session): session opened for user analyst(uid=1002) by (uid=0)
May  8 10:49:42 labvm polkitd(authority=local): Registered Authentication Agent for unix-session:c2 (system bus name :1.77 [/usr/lib/aarch64-linux-gnu/polkit-mate/polkit-mate-authentication-agent-1], object path /org/mate/PolicyKit1/AuthenticationAgent, locale en_US.UTF-8)
May  8 10:57:20 labvm sudo:  analyst : TTY=pts/0 ; PWD=/home/analyst ; USER=root ; COMMAND=/usr/bin/su
May  8 10:57:20 labvm sudo: pam_unix(sudo:session): session opened for user root(uid=0) by (uid=1002)
May  8 10:57:20 labvm su: (to root) root on pts/1
May  8 10:57:20 labvm su: pam_unix(su:session): session opened for user root(uid=0) by analyst(uid=0)
May  8 11:17:01 labvm CRON[2314]: pam_unix(cron:session): session opened for user root(uid=0) by (uid=0)
May  8 11:17:01 labvm CRON[2314]: pam_unix(cron:session): session closed for user root
May  8 11:38:19 labvm su: pam_unix(su:session): session closed for user root
May  8 11:38:19 labvm sudo: pam_unix(sudo:session): session closed for user root
May  8 12:17:01 labvm CRON[2379]: pam_unix(cron:session): session opened for user root(uid=0) by (uid=0)
May  8 12:17:01 labvm CRON[2379]: pam_unix(cron:session): session closed for user root
May  8 13:13:39 labvm sudo: pam_unix(sudo:auth): authentication failure; logname= uid=1002 euid=0 tty=/dev/pts/0 ruser=analyst rhost=  user=analyst
May  8 13:13:48 labvm sudo: pam_unix(sudo:auth): conversation failed
May  8 13:13:48 labvm sudo: pam_unix(sudo:auth): auth could not identify password for [analyst]
May  8 13:13:48 labvm sudo:  analyst : 2 incorrect password attempts ; TTY=pts/0 ; PWD=/home/analyst ; USER=root ; COMMAND=d
May  8 13:14:12 labvm sudo:  analyst : TTY=pts/0 ; PWD=/home/analyst ; USER=root ; COMMAND=/usr/bin/su
May  8 13:14:12 labvm sudo: pam_unix(sudo:session): session opened for user root(uid=0) by (uid=1002)
May  8 13:14:12 labvm su: (to root) root on pts/1
May  8 13:14:12 labvm su: pam_unix(su:session): session opened for user root(uid=0) by analyst(uid=0)
END
```
<a name="btmplog"></a>

## /var/log/btmp
En la salida siguiente no aparecen intentos fallidos registrados en `btmp`.
```bash
[root@secOps analyst]# last -f /var/log/btmp

btmp begins Fri May  8 12:49:13 2026
[root@secOps analyst]# 
```
<a name="wtmplog"></a>

## /var/log/wtmp

```bash

[root@secOps analyst]# last -f /var/log/wtmp
analyst  tty7         :0               Fri May  8 10:49    gone - no logout
reboot   system boot  5.15.0-60-generi Fri May  8 12:49   still running
analyst  tty7         :0               Wed Apr  8 12:32 - 15:14 (1+02:42)
reboot   system boot  5.15.0-60-generi Wed Apr  8 12:32 - 15:15 (1+02:43)
analyst  tty8         :1               Wed Apr  8 10:26 - 10:28  (00:02)
cisco    tty7         :0               Wed Apr  8 10:26 - down   (00:02)
reboot   system boot  5.15.0-60-generi Wed Apr  8 12:23 - 10:28  (-1:54)
cisco    tty8         :1               Wed Apr  1 10:53 - down   (08:52)
analyst  tty7         :0               Wed Apr  1 10:37 - down   (09:07)
reboot   system boot  5.15.0-60-generi Wed Apr  1 12:37 - 19:45  (07:08)
analyst  pts/1        localhost        Tue Mar 31 18:36 - 18:39  (00:03)
analyst  tty7         :0               Tue Mar 31 18:32 - down   (00:33)
reboot   system boot  5.15.0-60-generi Tue Mar 31 18:32 - 19:05  (00:33)
analyst  tty8         :1               Tue Mar 31 17:25 - 18:31  (01:06)
cisco    tty7         :0               Tue Mar 31 19:00 - down   (-00:28)
reboot   system boot  5.15.0-60-generi Tue Mar 31 19:00 - 18:31  (-00:28)
joe      tty9         :2               Mon Mar 16 16:52 - down   (00:08)
jenny    tty8         :1               Mon Mar 16 16:22 - down   (00:37)
cisco    tty7         :0               Mon Mar 16 16:01 - down   (00:59)
reboot   system boot  5.15.0-60-generi Mon Mar 16 16:59 - 17:00  (00:00)
analyst  tty8         :1               Thu Feb 19 21:20 - 18:04  (20:44)
cisco    tty7         :0               Thu Feb 19 21:14 - down   (20:49)
analyst  tty7         :0               Wed Feb 18 17:42 - 21:14 (1+03:32)
reboot   system boot  5.15.0-60-generi Wed Feb 18 18:41 - 18:04 (1+23:22)
analyst  tty7         :0               Fri Jan  2 17:22 - crash (47+01:18)
reboot   system boot  5.15.0-60-generi Fri Jan  2 18:22 - 18:04 (48+23:41)
analyst  tty7         :0               Sun Dec 21 20:14 - crash (11+22:07)
reboot   system boot  5.15.0-60-generi Sun Dec 21 21:01 - 18:04 (60+21:02)
analyst  tty7         :0               Fri Dec 19 13:36 - down  (2+04:44)
reboot   system boot  5.15.0-60-generi Fri Dec 19 14:35 - 18:20 (2+03:44)
analyst  tty7         :0               Thu Dec 18 19:50 - crash  (18:44)
reboot   system boot  5.15.0-60-generi Thu Dec 18 19:50 - 18:20 (2+22:29)
analyst  tty7         :0               Thu Dec 18 19:37 - 18:43  (-00:53)
reboot   system boot  5.15.0-60-generi Thu Dec 18 19:37 - 18:43  (-00:53)
analyst  tty7         :0               Sun Dec 14 21:59 - 18:35 (3+20:36)
reboot   system boot  5.15.0-60-generi Sun Dec 14 21:58 - 18:35 (3+20:36)
analyst  tty7         :0               Sun Dec 14 22:47 - down   (-00:48)
reboot   system boot  5.15.0-60-generi Sun Dec 14 22:47 - 21:58  (-00:48)
analyst  tty7         :0               Sun Dec 14 18:16 - crash  (04:31)
reboot   system boot  5.15.0-60-generi Sun Dec 14 19:15 - 21:58  (02:43)
cisco    tty8         :1               Mon Dec  1 21:14 - crash (12+22:01)
analyst  tty7         :0               Mon Dec  1 21:12 - crash (12+22:02)
reboot   system boot  5.15.0-60-generi Mon Dec  1 22:11 - 21:58 (12+23:47)
cisco    tty7         :0               Mon Dec  1 19:00 - crash  (03:10)
reboot   system boot  5.15.0-60-generi Mon Dec  1 19:56 - 21:58 (13+02:02)
cisco    tty7         :0               Mon Dec  1 19:45 - 18:53  (-00:51)
reboot   system boot  5.15.0-60-generi Mon Dec  1 19:45 - 18:53  (-00:51)
reboot   system boot  5.15.0-60-generi Mon Dec  1 19:43 - 18:44  (-00:59)
cisco    tty7         :0               Mon Dec  1 18:41 - crash  (01:02)
reboot   system boot  5.15.0-60-generi Mon Dec  1 19:41 - 18:44  (-00:56)
reboot   system boot  5.15.0-60-generi Fri Feb 10 20:32 - 20:37  (00:04)

wtmp begins Fri Feb 10 20:32:29 2023
[root@secOps analyst]# 
```
