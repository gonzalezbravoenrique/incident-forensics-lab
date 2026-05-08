# Report.txt
Utilizamos el comando **cat** y el comando **less** para ver report.txt por página o línea a línea.  
- Si presionamos **SPACE** se desplazara página a página.  
- Si presionamos **INTRO** nos desplazaremos línea a línea.  
- Cuando hayamos terminado presionaremos **q** para salir.
```bash
[root@secOps analyst]# cat report.txt | less

Informe de Incidente del Investigador
===== Fecha y Hora de Inicio ======
Fri May  8 11:01:22 AM UTC 2026
===== Información del Sistema =====
Linux labvm 5.15.0-60-generic #66-Ubuntu SMP Fri Jan 20 14:34:57 UTC 2023 aarch64 aarch64 aarch64 GNU/Linux
===== Interfaces de red =====
enp0s1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.27  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::4805:4eff:fe5a:2f5a  prefixlen 64  scopeid 0x20<link>
        ether 4a:05:4e:5a:2f:5a  txqueuelen 1000  (Ethernet)
        RX packets 2422  bytes 326415 (326.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 411  bytes 32762 (32.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 44  bytes 5426 (5.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 44  bytes 5426 (5.4 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

===== Tabla de Enrutamiento =====
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    100    0        0 enp0s1
192.168.1.0     0.0.0.0         255.255.255.0   U     100    0        0 enp0s1
192.168.1.1     0.0.0.0         255.255.255.255 UH    100    0        0 enp0s1
===== Procesos =====
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.5 102012 10856 ?        Ss   10:49   0:00 /sbin/init splash
root           2  0.0  0.0      0     0 ?        S    10:49   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        I<   10:49   0:00 [rcu_gp]
root           4  0.0  0.0      0     0 ?        I<   10:49   0:00 [rcu_par_gp]
root           5  0.0  0.0      0     0 ?        I<   10:49   0:00 [slub_flushwq]
root           6  0.0  0.0      0     0 ?        I<   10:49   0:00 [netns]
root           8  0.0  0.0      0     0 ?        I<   10:49   0:00 [kworker/0:0H-events_highpri]
root          10  0.0  0.0      0     0 ?        I<   10:49   0:00 [mm_percpu_wq]
root          11  0.0  0.0      0     0 ?        S    10:49   0:00 [rcu_tasks_rude_]
root          12  0.0  0.0      0     0 ?        S    10:49   0:00 [rcu_tasks_trace]
root          13  0.0  0.0      0     0 ?        S    10:49   0:00 [ksoftirqd/0]
root          14  0.0  0.0      0     0 ?        I    10:49   0:00 [rcu_sched]
root          15  0.0  0.0      0     0 ?        S    10:49   0:00 [migration/0]
root          16  0.0  0.0      0     0 ?        S    10:49   0:00 [idle_inject/0]
root          17  0.0  0.0      0     0 ?        I    10:49   0:00 [kworker/0:1-events]
root          18  0.0  0.0      0     0 ?        S    10:49   0:00 [cpuhp/0]
root          19  0.0  0.0      0     0 ?        S    10:49   0:00 [cpuhp/1]
root          20  0.0  0.0      0     0 ?        S    10:49   0:00 [idle_inject/1]
root          21  0.0  0.0      0     0 ?        S    10:49   0:00 [migration/1]
root          22  0.0  0.0      0     0 ?        S    10:49   0:00 [ksoftirqd/1]
root          24  0.0  0.0      0     0 ?        I<   10:49   0:00 [kworker/1:0H-events_highpri]
root          25  0.0  0.0      0     0 ?        S    10:49   0:00 [kdevtmpfs]
root          26  0.0  0.0      0     0 ?        I<   10:49   0:00 [inet_frag_wq]
root          28  0.0  0.0      0     0 ?        S    10:49   0:00 [kauditd]
root          29  0.0  0.0      0     0 ?        S    10:49   0:00 [khungtaskd]
root          30  0.0  0.0      0     0 ?        S    10:49   0:00 [oom_reaper]
root          31  0.0  0.0      0     0 ?        I<   10:49   0:00 [writeback]
root          32  0.0  0.0      0     0 ?        S    10:49   0:00 [kcompactd0]
root          33  0.0  0.0      0     0 ?        SN   10:49   0:00 [ksmd]
root          34  0.0  0.0      0     0 ?        SN   10:49   0:00 [khugepaged]
root          80  0.0  0.0      0     0 ?        I<   10:49   0:00 [kintegrityd]
root          81  0.0  0.0      0     0 ?        I<   10:49   0:00 [kblockd]
root          82  0.0  0.0      0     0 ?        I<   10:49   0:00 [blkcg_punt_bio]
root          83  0.0  0.0      0     0 ?        I<   10:49   0:00 [tpm_dev_wq]
root          84  0.0  0.0      0     0 ?        I<   10:49   0:00 [ata_sff]
root          85  0.0  0.0      0     0 ?        I<   10:49   0:00 [md]
root          86  0.0  0.0      0     0 ?        I<   10:49   0:00 [edac-poller]
root          87  0.0  0.0      0     0 ?        I<   10:49   0:00 [devfreq_wq]
root          88  0.0  0.0      0     0 ?        S    10:49   0:00 [watchdogd]
root          90  0.0  0.0      0     0 ?        I<   10:49   0:00 [kworker/0:1H-kblockd]
root          91  0.0  0.0      0     0 ?        S    10:49   0:00 [kswapd0]
root          92  0.0  0.0      0     0 ?        S    10:49   0:00 [ecryptfs-kthrea]
root          94  0.0  0.0      0     0 ?        I<   10:49   0:00 [kthrotld]
root          95  0.0  0.0      0     0 ?        S    10:49   0:00 [irq/49-ACPI:Ged]
root          96  0.0  0.0      0     0 ?        I<   10:49   0:00 [acpi_thermal_pm]
root          98  0.0  0.0      0     0 ?        I<   10:49   0:00 [mld]
root          99  0.0  0.0      0     0 ?        I<   10:49   0:00 [kworker/1:1H-kblockd]
root         100  0.0  0.0      0     0 ?        I<   10:49   0:00 [ipv6_addrconf]
root         102  0.0  0.0      0     0 ?        I    10:49   0:00 [kworker/u4:3-flush-252:0]
root         103  0.0  0.0      0     0 ?        I    10:49   0:00 [kworker/u4:4-events_unbound]
root         111  0.0  0.0      0     0 ?        I<   10:49   0:00 [kstrp]
root         114  0.0  0.0      0     0 ?        I<   10:49   0:00 [zswap-shrink]
root         115  0.0  0.0      0     0 ?        I<   10:49   0:00 [kworker/u5:0]
root         122  0.0  0.0      0     0 ?        I<   10:49   0:00 [charger_manager]
root         162  0.0  0.0      0     0 ?        S    10:49   0:00 [hwrng]
root         204  0.0  0.0      0     0 ?        S    10:49   0:00 [jbd2/vda2-8]
root         205  0.0  0.0      0     0 ?        I<   10:49   0:00 [ext4-rsv-conver]
root         241  0.0  0.7  64780 14512 ?        S<s  10:49   0:00 /lib/systemd/systemd-journald
root         274  0.0  0.0      0     0 ?        I    10:49   0:00 [kworker/0:5-events]
root         277  0.0  0.2  25556  5624 ?        Ss   10:49   0:00 /lib/systemd/systemd-udevd
root         410  0.0  0.0      0     0 ?        I<   10:49   0:00 [cryptd]
root         458  0.0  0.3 237260  6784 ?        Ssl  10:49   0:00 /usr/libexec/accounts-daemon
root         461  0.0  0.1   5212  2092 ?        Ss   10:49   0:00 /usr/sbin/anacron -d -q -s
avahi        462  0.0  0.1   7892  3036 ?        Ss   10:49   0:00 avahi-daemon: running [labvm.local]
root         463  0.0  0.0   6540  1084 ?        Ss   10:49   0:00 /usr/sbin/cron -f -P
message+     464  0.0  0.2   9192  4384 ?        Ss   10:49   0:00 @dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
root         471  0.0  0.1  82132  3248 ?        Ssl  10:49   0:00 /usr/sbin/irqbalance --foreground
root         472  0.0  0.9  39224 20068 ?        Ss   10:49   0:00 /usr/bin/python3 /usr/bin/networkd-dispatcher --run-startup-triggers
syslog       476  0.0  0.2 222052  4400 ?        Ssl  10:49   0:00 /usr/sbin/rsyslogd -n -iNONE
root         479  0.0  0.3  15708  7344 ?        Ss   10:49   0:00 /lib/systemd/systemd-logind
root         482  0.0  0.5 393980 11760 ?        Ssl  10:49   0:00 /usr/libexec/udisks2/udisksd
avahi        490  0.0  0.0   7708  1656 ?        S    10:49   0:00 avahi-daemon: chroot helper
root         500  0.0  0.2  87024  4984 ?        Ssl  10:49   0:00 /usr/sbin/spice-webdavd -p 9843
root         510  0.0  0.0      0     0 ?        I    10:49   0:00 [kworker/1:5-cgroup_destroy]
root         525  0.0  0.4 236296  8332 ?        Ssl  10:49   0:00 /usr/libexec/polkitd --no-debug
systemd+     575  0.0  0.3  16464  7700 ?        Ss   10:49   0:00 /lib/systemd/systemd-networkd
systemd+     615  0.0  0.5  26100 12020 ?        Ss   10:49   0:00 /lib/systemd/systemd-resolved
root         634  0.0  0.2  11068  5152 ?        S<s  10:49   0:00 ovsdb-server /etc/openvswitch/conf.db -vconsole:emer -vsyslog:err -vfile:info --remote=punix:/var/run/openvswitch/db.sock --private-key=db:Open_vSwitch,SSL,private_key --certificate=db:Open_vSwitch,SSL,certificate --bootstrap-ca-cert=db:Open_vSwitch,SSL,ca_cert --no-chdir --log-file=/var/log/openvswitch/ovsdb-server.log --pidfile=/var/run/openvswitch/ovsdb-server.pid --detach
root         689  0.0  0.6  13612 12672 ?        S<Ls 10:49   0:00 ovs-vswitchd unix:/var/run/openvswitch/db.sock -vconsole:emer -vsyslog:err -vfile:info --mlockall --no-chdir --log-file=/var/log/openvswitch/ovs-vswitchd.log --pidfile=/var/run/openvswitch/ovs-vswitchd.pid --detach
root         708  0.0  0.1  10024  3432 ?        Ss   10:49   0:00 /usr/sbin/vsftpd /etc/vsftpd.conf
root         716  0.0  0.3 306872  6964 ?        SLsl 10:49   0:00 /usr/sbin/lightdm
ntp          722  0.0  0.2  75396  5632 ?        Ssl  10:49   0:00 /usr/sbin/ntpd -p /var/run/ntpd.pid -g -u 117:128
root         727  1.2  8.4 855340 170732 tty7    Ssl+ 10:49   0:11 /usr/lib/xorg/Xorg -core :0 -seat seat0 -auth /var/run/lightdm/root/:0 -nolisten tcp vt7 -novtswitch
root         791  0.0  0.3 164216  7704 ?        Sl   10:49   0:00 lightdm --session-child 12 19
root         826  0.0  0.3  15204  7900 ?        Ss   10:49   0:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
root         846  0.0  0.1   9668  2424 ?        Ss   10:49   0:00 /usr/sbin/xinetd -pidfile /run/xinetd.pid -stayalive -inetd_compat -inetd_ipv6
root         916  0.0  0.0   5236   796 ttyAMA0  Ss+  10:49   0:00 /sbin/agetty -o -p -- \u --keep-baud 115200,57600,38400,9600 ttyAMA0 vt220
root         918  0.0  0.0   5612   808 tty1     Ss+  10:49   0:00 /sbin/agetty -o -p -- \u --noclear tty1 linux
analyst      961  0.0  0.4  17428  9120 ?        Ss   10:49   0:00 /lib/systemd/systemd --user
analyst      962  0.0  0.2 105912  5236 ?        S    10:49   0:00 (sd-pam)
analyst      968  0.0  0.9 1409236 18176 ?       Ssl  10:49   0:00 /usr/bin/pulseaudio --daemonize=no --log-target=journal
analyst      969  0.0  1.2 268340 24708 ?        Ssl  10:49   0:00 mate-session
analyst      976  0.0  0.2   8996  4396 ?        Ss   10:49   0:00 /usr/bin/dbus-daemon --session --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
analyst     1162  0.0  0.3 237964  7128 ?        Ssl  10:49   0:00 /usr/libexec/gvfsd
analyst     1168  0.0  0.3 309764  7008 ?        Ssl  10:49   0:00 /usr/libexec/at-spi-bus-launcher
analyst     1174  0.0  0.2   8716  4048 ?        S    10:49   0:00 /usr/bin/dbus-daemon --config-file=/usr/share/defaults/at-spi2/accessibility.conf --nofork --print-address 11 --address=unix:path=/run/user/1002/at-spi/bus_0
analyst     1193  0.0  0.2 156788  5324 ?        Ssl  10:49   0:00 /usr/libexec/dconf-service
analyst     1198  0.0  1.8 947496 36604 ?        Sl   10:49   0:00 /usr/bin/mate-settings-daemon
analyst     1200  0.0  0.3 163060  7208 ?        Sl   10:49   0:00 /usr/libexec/at-spi2-registryd --use-gnome-session
analyst     1236  0.1  2.1 808064 43376 ?        Sl   10:49   0:01 marco
analyst     1245  0.0  1.6 432580 32480 ?        Sl   10:49   0:00 mate-panel
analyst     1259  0.0  0.4 313460  8220 ?        Ssl  10:49   0:00 /usr/libexec/gvfs-udisks2-volume-monitor
analyst     1265  0.0  0.2 233964  5872 ?        Ssl  10:49   0:00 /usr/libexec/gvfs-goa-volume-monitor
analyst     1269  0.0  0.3 235156  6408 ?        Ssl  10:49   0:00 /usr/libexec/gvfs-gphoto2-volume-monitor
analyst     1278  0.0  0.2 233840  5024 ?        Ssl  10:49   0:00 /usr/libexec/gvfs-mtp-volume-monitor
analyst     1282  0.0  0.3 312412  6536 ?        Ssl  10:49   0:00 /usr/libexec/gvfs-afc-volume-monitor
analyst     1287  0.1  3.5 1552316 70972 ?       Sl   10:49   0:00 /usr/bin/caja
analyst     1290  0.0  2.0 547188 41280 ?        Sl   10:49   0:00 /usr/lib/aarch64-linux-gnu/brisk-menu/brisk-menu
analyst     1292  0.0  1.5 436040 31268 ?        Sl   10:49   0:00 /usr/lib/mate-panel/wnck-applet
analyst     1294  0.9  1.3 342460 26648 ?        Sl   10:49   0:08 /usr/lib/mate-applets/mate-multiload-applet
analyst     1315  0.0  1.3 498900 27348 ?        Sl   10:49   0:00 mate-power-manager
analyst     1322  0.3  1.9 821620 39824 ?        Sl   10:49   0:03 mate-terminal
analyst     1344  0.0  1.0 193188 20652 ?        Sl   10:49   0:00 /usr/lib/aarch64-linux-gnu/polkit-mate/polkit-mate-authentication-agent-1
analyst     1347  0.0  1.1 197396 23696 ?        Ssl  10:49   0:00 /usr/bin/spice-vdagent
root        1373  0.0  0.1  86652  3492 ?        Ssl  10:49   0:00 /usr/sbin/spice-vdagentd
analyst     1394  0.0  0.3 312032  7176 ?        Sl   10:49   0:00 /usr/libexec/gvfsd-trash --spawner :1.7 /org/gtk/gvfs/exec_spaw/0
root        1403  0.0  0.3 313316  7872 ?        Ssl  10:49   0:00 /usr/libexec/upowerd
analyst     1420  0.0  0.1   7148  3720 pts/0    Ss   10:49   0:00 bash
analyst     1435  0.0  0.2 160400  5780 ?        Ssl  10:49   0:00 /usr/libexec/gvfsd-metadata
root        2261  0.0  0.2  13148  5096 pts/0    S+   10:57   0:00 sudo su
root        2262  0.0  0.0      0     0 ?        I    10:57   0:00 [kworker/u4:0-ext4-rsv-conversion]
root        2263  0.0  0.0  13148  1916 pts/1    Ss   10:57   0:00 sudo su
root        2264  0.0  0.1  11672  3660 pts/1    S    10:57   0:00 su
root        2265  0.0  0.1   7284  4020 pts/1    S    10:57   0:00 bash
root        2274  0.0  0.0      0     0 ?        I    10:58   0:00 [kworker/1:0-events]
root        2286  0.0  0.0      0     0 ?        I    11:03   0:00 [kworker/u4:1-writeback]
root        2287  0.0  0.0      0     0 ?        I    11:03   0:00 [kworker/0:0-mm_percpu_wq]
root        2290  0.0  0.0      0     0 ?        I    11:04   0:00 [kworker/1:1-events]
root        2292  0.0  0.0   9448  1636 pts/1    R+   11:04   0:00 ps axu
===== Estadísticas de Red =====
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       Timer
tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN      off (0.00/0/0)
tcp        0      0 0.0.0.0:21              0.0.0.0:*               LISTEN      off (0.00/0/0)
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      off (0.00/0/0)
tcp        0      0 127.0.0.1:9843          0.0.0.0:*               LISTEN      off (0.00/0/0)
tcp6       0      0 :::22                   :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 :::23                   :::*                    LISTEN      off (0.00/0/0)
udp        0      0 127.0.0.53:53           0.0.0.0:*                           off (0.00/0/0)
udp        0      0 192.168.1.27:68         0.0.0.0:*                           off (0.00/0/0)
udp        0      0 192.168.1.27:123        0.0.0.0:*                           off (0.00/0/0)
udp        0      0 127.0.0.1:123           0.0.0.0:*                           off (0.00/0/0)
udp        0      0 0.0.0.0:123             0.0.0.0:*                           off (0.00/0/0)
udp        0      0 0.0.0.0:5353            0.0.0.0:*                           off (0.00/0/0)
udp        0      0 0.0.0.0:50756           0.0.0.0:*                           off (0.00/0/0)
udp6       0      0 fe80::4805:4eff:fe5:123 :::*                                off (0.00/0/0)
udp6       0      0 ::1:123                 :::*                                off (0.00/0/0)
udp6       0      0 :::123                  :::*                                off (0.00/0/0)
udp6       0      0 :::5353                 :::*                                off (0.00/0/0)
udp6       0      0 :::58748                :::*                                off (0.00/0/0)
raw6       0      0 :::58                   :::*                    7           off (0.00/0/0)
Active UNIX domain sockets (servers and established)
Proto RefCnt Flags       Type       State         I-Node   Path
unix  2      [ ACC ]     STREAM     LISTENING     17691    /run/irqbalance/irqbalance471.sock
unix  2      [ ]         DGRAM                    21577    /run/user/1002/systemd/notify
unix  2      [ ACC ]     STREAM     LISTENING     21580    /run/user/1002/systemd/private
unix  2      [ ACC ]     STREAM     LISTENING     21586    /run/user/1002/bus
unix  2      [ ACC ]     STREAM     LISTENING     21588    /run/user/1002/gnupg/S.dirmngr
unix  2      [ ACC ]     STREAM     LISTENING     21590    /run/user/1002/gnupg/S.gpg-agent.browser
unix  2      [ ACC ]     STREAM     LISTENING     21592    /run/user/1002/gnupg/S.gpg-agent.extra
unix  2      [ ACC ]     STREAM     LISTENING     18395    @/tmp/.X11-unix/X0
unix  2      [ ACC ]     STREAM     LISTENING     21594    /run/user/1002/gnupg/S.gpg-agent.ssh
unix  2      [ ACC ]     STREAM     LISTENING     21596    /run/user/1002/gnupg/S.gpg-agent
unix  2      [ ACC ]     STREAM     LISTENING     21598    /run/user/1002/pk-debconf-socket
unix  2      [ ACC ]     STREAM     LISTENING     21600    /run/user/1002/pulse/native
unix  2      [ ACC ]     STREAM     LISTENING     21602    /run/user/1002/speech-dispatcher/speechd.sock
unix  2      [ ACC ]     STREAM     LISTENING     21807    /run/user/1002/at-spi/bus_0
unix  2      [ ACC ]     STREAM     LISTENING     18396    /tmp/.X11-unix/X0
unix  2      [ ACC ]     STREAM     LISTENING     21840    @/tmp/.ICE-unix/969
unix  2      [ ACC ]     STREAM     LISTENING     21841    /tmp/.ICE-unix/969
unix  2      [ ACC ]     STREAM     LISTENING     17985    /var/run/openvswitch/db.sock
unix  2      [ ACC ]     STREAM     LISTENING     17341    /var/run/openvswitch/ovsdb-server.634.ctl
unix  2      [ ACC ]     STREAM     LISTENING     18455    /run/systemd/resolve/io.systemd.Resolve
unix  2      [ ACC ]     STREAM     LISTENING     18065    /var/run/openvswitch/ovs-vswitchd.689.ctl
unix  3      [ ]         DGRAM      CONNECTED     13026    /run/systemd/notify
unix  2      [ ACC ]     STREAM     LISTENING     13029    /run/systemd/private
unix  2      [ ACC ]     STREAM     LISTENING     13031    /run/systemd/userdb/io.systemd.DynamicUser
unix  2      [ ACC ]     STREAM     LISTENING     13032    /run/systemd/io.system.ManagedOOM
unix  2      [ ]         DGRAM                    13040    /run/systemd/journal/syslog
unix  2      [ ACC ]     STREAM     LISTENING     13042    /run/systemd/fsck.progress
unix  22     [ ]         DGRAM      CONNECTED     13049    /run/systemd/journal/dev-log
unix  8      [ ]         DGRAM      CONNECTED     13051    /run/systemd/journal/socket
unix  2      [ ACC ]     STREAM     LISTENING     13053    /run/systemd/journal/stdout
unix  2      [ ACC ]     SEQPACKET  LISTENING     13056    /run/udev/control
unix  2      [ ACC ]     STREAM     LISTENING     15800    /run/systemd/journal/io.systemd.journal
unix  2      [ ACC ]     STREAM     LISTENING     16715    /run/avahi-daemon/socket
unix  2      [ ACC ]     STREAM     LISTENING     16717    /run/dbus/system_bus_socket
unix  2      [ ACC ]     STREAM     LISTENING     16719    /run/spice-vdagentd/spice-vdagent-sock
unix  2      [ ACC ]     STREAM     LISTENING     16721    /run/uuidd/request
unix  3      [ ]         STREAM     CONNECTED     21040    
unix  2      [ ]         DGRAM      CONNECTED     16871    
unix  3      [ ]         STREAM     CONNECTED     21268    
unix  3      [ ]         STREAM     CONNECTED     21152    /run/user/1002/bus
unix  2      [ ]         DGRAM      CONNECTED     13204    
unix  3      [ ]         DGRAM      CONNECTED     13027    
unix  3      [ ]         STREAM     CONNECTED     18398    
unix  3      [ ]         DGRAM      CONNECTED     17909    
unix  3      [ ]         STREAM     CONNECTED     21240    
unix  3      [ ]         STREAM     CONNECTED     21171    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     16847    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     30742    
unix  3      [ ]         STREAM     CONNECTED     21995    
unix  3      [ ]         STREAM     CONNECTED     21582    
unix  3      [ ]         STREAM     CONNECTED     21195    
unix  2      [ ]         DGRAM      CONNECTED     15940    
unix  3      [ ]         STREAM     CONNECTED     21970    
unix  3      [ ]         STREAM     CONNECTED     21922    
unix  3      [ ]         STREAM     CONNECTED     22088    
unix  3      [ ]         STREAM     CONNECTED     21863    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     20845    
unix  2      [ ]         DGRAM      CONNECTED     16920    
unix  3      [ ]         STREAM     CONNECTED     21128    
unix  3      [ ]         STREAM     CONNECTED     21371    
unix  3      [ ]         STREAM     CONNECTED     21815    
unix  3      [ ]         STREAM     CONNECTED     17100    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21930    
unix  3      [ ]         STREAM     CONNECTED     17871    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     22137    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21653    
unix  3      [ ]         STREAM     CONNECTED     18059    
unix  3      [ ]         DGRAM      CONNECTED     17910    
unix  2      [ ]         DGRAM      CONNECTED     30757    
unix  3      [ ]         STREAM     CONNECTED     21996    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     18591    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21170    
unix  3      [ ]         STREAM     CONNECTED     17639    
unix  3      [ ]         STREAM     CONNECTED     21213    
unix  3      [ ]         STREAM     CONNECTED     21524    
unix  3      [ ]         STREAM     CONNECTED     22055    
unix  3      [ ]         STREAM     CONNECTED     21044    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21971    
unix  3      [ ]         STREAM     CONNECTED     21107    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     21043    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     16748    
unix  3      [ ]         STREAM     CONNECTED     21150    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     16881    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21144    
unix  3      [ ]         STREAM     CONNECTED     21346    
unix  3      [ ]         STREAM     CONNECTED     21158    
unix  3      [ ]         STREAM     CONNECTED     17643    
unix  3      [ ]         STREAM     CONNECTED     22138    
unix  3      [ ]         STREAM     CONNECTED     21977    
unix  3      [ ]         STREAM     CONNECTED     18452    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21131    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     18350    
unix  3      [ ]         STREAM     CONNECTED     21263    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     20916    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21950    
unix  3      [ ]         STREAM     CONNECTED     21876    
unix  3      [ ]         STREAM     CONNECTED     22073    
unix  3      [ ]         STREAM     CONNECTED     21845    /run/dbus/system_bus_socket
unix  2      [ ]         DGRAM      CONNECTED     18933    
unix  3      [ ]         STREAM     CONNECTED     21205    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     17700    
unix  3      [ ]         STREAM     CONNECTED     16990    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21086    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     20990    
unix  3      [ ]         STREAM     CONNECTED     21118    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     20994    
unix  3      [ ]         STREAM     CONNECTED     21345    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     21140    
unix  3      [ ]         STREAM     CONNECTED     30741    
unix  3      [ ]         STREAM     CONNECTED     22030    
unix  2      [ ]         DGRAM      CONNECTED     18593    
unix  3      [ ]         STREAM     CONNECTED     21187    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     22034    
unix  3      [ ]         STREAM     CONNECTED     20991    
unix  2      [ ]         DGRAM      CONNECTED     17896    
unix  3      [ ]         STREAM     CONNECTED     22083    
unix  3      [ ]         STREAM     CONNECTED     21856    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     21967    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     21923    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21197    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21813    
unix  2      [ ]         DGRAM                    21299    
unix  3      [ ]         STREAM     CONNECTED     21931    
unix  3      [ ]         STREAM     CONNECTED     13195    
unix  3      [ ]         STREAM     CONNECTED     20913    
unix  3      [ ]         STREAM     CONNECTED     16747    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21083    
unix  3      [ ]         STREAM     CONNECTED     17016    
unix  3      [ ]         STREAM     CONNECTED     18895    
unix  3      [ ]         STREAM     CONNECTED     21211    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     17111    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21962    
unix  3      [ ]         STREAM     CONNECTED     21904    
unix  3      [ ]         STREAM     CONNECTED     22077    
unix  3      [ ]         STREAM     CONNECTED     21074    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     18413    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     18058    
unix  3      [ ]         STREAM     CONNECTED     21214    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21002    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21178    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     16775    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     22008    
unix  3      [ ]         STREAM     CONNECTED     21347    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     17027    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     16855    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     20914    
unix  3      [ ]         STREAM     CONNECTED     19449    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21095    
unix  3      [ ]         STREAM     CONNECTED     21186    
unix  3      [ ]         STREAM     CONNECTED     17304    
unix  2      [ ]         DGRAM      CONNECTED     21535    
unix  3      [ ]         STREAM     CONNECTED     22076    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21857    
unix  3      [ ]         STREAM     CONNECTED     21956    @/tmp/.ICE-unix/969
unix  3      [ ]         STREAM     CONNECTED     21241    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21007    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     18412    
unix  3      [ ]         STREAM     CONNECTED     18060    
unix  3      [ ]         STREAM     CONNECTED     22106    
unix  3      [ ]         STREAM     CONNECTED     22027    
unix  3      [ ]         STREAM     CONNECTED     18451    
unix  3      [ ]         STREAM     CONNECTED     21179    /run/systemd/journal/stdout
unix  2      [ ]         DGRAM      CONNECTED     17653    
unix  3      [ ]         STREAM     CONNECTED     21940    
unix  3      [ ]         DGRAM      CONNECTED     13208    
unix  3      [ ]         STREAM     CONNECTED     17110    
unix  3      [ ]         STREAM     CONNECTED     20891    
unix  3      [ ]         STREAM     CONNECTED     21169    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     22074    /run/user/1002/at-spi/bus_0
unix  2      [ ]         DGRAM      CONNECTED     21847    
unix  3      [ ]         DGRAM      CONNECTED     21578    
unix  2      [ ]         DGRAM      CONNECTED     22094    
unix  3      [ ]         STREAM     CONNECTED     16943    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21944    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     17668    
unix  3      [ ]         STREAM     CONNECTED     21352    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     22031    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     21790    /run/systemd/journal/stdout
unix  2      [ ]         DGRAM      CONNECTED     18062    
unix  3      [ ]         STREAM     CONNECTED     17258    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21220    
unix  3      [ ]         STREAM     CONNECTED     21795    
unix  3      [ ]         STREAM     CONNECTED     21936    
unix  3      [ ]         DGRAM      CONNECTED     13209    
unix  3      [ ]         STREAM     CONNECTED     22058    /run/spice-vdagentd/spice-vdagent-sock
unix  3      [ ]         STREAM     CONNECTED     16989    
unix  3      [ ]         STREAM     CONNECTED     20899    
unix  3      [ ]         STREAM     CONNECTED     21313    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21844    
unix  3      [ ]         STREAM     CONNECTED     21163    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21925    @/tmp/.ICE-unix/969
unix  2      [ ]         DGRAM      CONNECTED     22045    
unix  2      [ ]         DGRAM                    17727    
unix  3      [ ]         STREAM     CONNECTED     21531    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     22110    /run/user/1002/pulse/native
unix  3      [ ]         STREAM     CONNECTED     22005    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     18363    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21176    
unix  2      [ ]         DGRAM      CONNECTED     17646    
unix  3      [ ]         STREAM     CONNECTED     21219    
unix  3      [ ]         STREAM     CONNECTED     21656    
unix  3      [ ]         STREAM     CONNECTED     17961    
unix  3      [ ]         STREAM     CONNECTED     21812    
unix  3      [ ]         STREAM     CONNECTED     21185    
unix  3      [ ]         STREAM     CONNECTED     17684    
unix  3      [ ]         STREAM     CONNECTED     22016    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     18582    
unix  3      [ ]         STREAM     CONNECTED     21208    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     17699    
unix  3      [ ]         STREAM     CONNECTED     21963    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     21877    
unix  3      [ ]         STREAM     CONNECTED     22078    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21858    
unix  3      [ ]         STREAM     CONNECTED     20989    
unix  3      [ ]         STREAM     CONNECTED     16744    
unix  3      [ ]         STREAM     CONNECTED     21096    /run/user/1002/pulse/native
unix  3      [ ]         STREAM     CONNECTED     16945    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21143    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     22024    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     21945    
unix  3      [ ]         STREAM     CONNECTED     21791    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21252    
unix  3      [ ]         STREAM     CONNECTED     21010    
unix  3      [ ]         STREAM     CONNECTED     18353    /run/systemd/journal/stdout
unix  2      [ ]         DGRAM      CONNECTED     30739    
unix  2      [ ]         DGRAM      CONNECTED     17324    
unix  3      [ ]         STREAM     CONNECTED     17282    
unix  3      [ ]         STREAM     CONNECTED     21204    
unix  3      [ ]         STREAM     CONNECTED     22056    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21838    
unix  3      [ ]         STREAM     CONNECTED     21972    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21924    
unix  2      [ ]         DGRAM      CONNECTED     19679    
unix  3      [ ]         STREAM     CONNECTED     17019    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21078    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     22053    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     21948    
unix  3      [ ]         STREAM     CONNECTED     16802    
unix  3      [ ]         STREAM     CONNECTED     22038    /run/user/1002/at-spi/bus_0
unix  2      [ ]         DGRAM      CONNECTED     17642    
unix  3      [ ]         STREAM     CONNECTED     22115    /run/user/1002/gvfsd/socket-PZIXlofY
unix  3      [ ]         STREAM     CONNECTED     22004    
unix  3      [ ]         DGRAM      CONNECTED     17908    
unix  3      [ ]         STREAM     CONNECTED     21203    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21090    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     21343    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21862    
unix  2      [ ]         DGRAM      CONNECTED     21552    
unix  3      [ ]         STREAM     CONNECTED     21207    
unix  3      [ ]         STREAM     CONNECTED     17702    
unix  3      [ ]         STREAM     CONNECTED     21130    
unix  3      [ ]         STREAM     CONNECTED     16879    
unix  3      [ ]         STREAM     CONNECTED     21782    @/tmp/.X11-unix/X0
unix  3      [ ]         DGRAM      CONNECTED     16726    
unix  3      [ ]         STREAM     CONNECTED     21934    
unix  3      [ ]         STREAM     CONNECTED     17222    
unix  3      [ ]         STREAM     CONNECTED     17777    
unix  3      [ ]         STREAM     CONNECTED     21363    
unix  3      [ ]         STREAM     CONNECTED     21978    @/tmp/.ICE-unix/969
unix  3      [ ]         STREAM     CONNECTED     18615    
unix  3      [ ]         STREAM     CONNECTED     21161    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     17283    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21998    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     18067    
unix  3      [ ]         STREAM     CONNECTED     17912    
unix  2      [ ]         DGRAM      CONNECTED     22059    
unix  3      [ ]         STREAM     CONNECTED     21975    
unix  3      [ ]         STREAM     CONNECTED     21194    
unix  2      [ ]         DGRAM      CONNECTED     17749    
unix  3      [ ]         STREAM     CONNECTED     16880    
unix  3      [ ]         STREAM     CONNECTED     21942    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21785    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21615    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21941    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     17026    
unix  3      [ ]         STREAM     CONNECTED     22130    /run/user/1002/pulse/native
unix  3      [ ]         STREAM     CONNECTED     20885    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21188    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     17707    
unix  3      [ ]         STREAM     CONNECTED     21976    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     22068    
unix  3      [ ]         STREAM     CONNECTED     18061    
unix  3      [ ]         STREAM     CONNECTED     17962    
unix  3      [ ]         STREAM     CONNECTED     21234    
unix  3      [ ]         STREAM     CONNECTED     21794    
unix  3      [ ]         STREAM     CONNECTED     22037    
unix  3      [ ]         STREAM     CONNECTED     16732    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     22109    
unix  2      [ ]         DGRAM                    21997    
unix  3      [ ]         STREAM     CONNECTED     18590    
unix  3      [ ]         STREAM     CONNECTED     21271    
unix  3      [ ]         STREAM     CONNECTED     21949    
unix  2      [ ]         DGRAM                    17034    
unix  2      [ ]         DGRAM      CONNECTED     20912    
unix  2      [ ]         DGRAM      CONNECTED     17690    
unix  3      [ ]         STREAM     CONNECTED     21196    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21981    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     18069    /var/run/openvswitch/db.sock
unix  3      [ ]         DGRAM      CONNECTED     17911    
unix  3      [ ]         STREAM     CONNECTED     22114    
unix  3      [ ]         STREAM     CONNECTED     22028    @/tmp/.ICE-unix/969
unix  2      [ ]         DGRAM      CONNECTED     17387    
unix  3      [ ]         STREAM     CONNECTED     22039    
unix  3      [ ]         STREAM     CONNECTED     21315    
unix  3      [ ]         DGRAM      CONNECTED     13028    
unix  3      [ ]         STREAM     CONNECTED     21126    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     16806    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     16790    
unix  3      [ ]         STREAM     CONNECTED     21657    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     16941    
unix  3      [ ]         STREAM     CONNECTED     21077    
unix  3      [ ]         STREAM     CONNECTED     21966    
unix  3      [ ]         STREAM     CONNECTED     22084    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21855    
unix  3      [ ]         STREAM     CONNECTED     19764    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     16942    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21177    
unix  3      [ ]         STREAM     CONNECTED     21374    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21238    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     17309    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21799    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21982    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     21935    /run/user/1002/pulse/native
unix  3      [ ]         STREAM     CONNECTED     16032    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     21816    /run/user/1002/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     21344    
unix  3      [ ]         STREAM     CONNECTED     21084    /run/user/1002/at-spi/bus_0
unix  3      [ ]         DGRAM      CONNECTED     16725    
unix  3      [ ]         STREAM     CONNECTED     22075    
unix  3      [ ]         STREAM     CONNECTED     21073    @/tmp/.X11-unix/X0
unix  3      [ ]         STREAM     CONNECTED     21955    
unix  3      [ ]         STREAM     CONNECTED     21093    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21210    
unix  2      [ ]         DGRAM      CONNECTED     15802    
unix  3      [ ]         DGRAM      CONNECTED     21579    
unix  3      [ ]         STREAM     CONNECTED     22015    
unix  3      [ ]         STREAM     CONNECTED     18614    
unix  3      [ ]         STREAM     CONNECTED     22040    @/tmp/.ICE-unix/969
unix  2      [ ]         DGRAM      CONNECTED     21251    
unix  3      [ ]         STREAM     CONNECTED     20915    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     18399    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     21121    /run/user/1002/bus
unix  3      [ ]         STREAM     CONNECTED     21316    /run/user/1002/gvfsd/socket-aENpStlJ
unix  3      [ ]         STREAM     CONNECTED     21085    
unix  3      [ ]         STREAM     CONNECTED     16771    /run/systemd/journal/stdout
===== Fecha y Hora de Finalización =====
Fri May  8 11:06:25 AM UTC 2026
```
