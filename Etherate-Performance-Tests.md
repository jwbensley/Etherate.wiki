## Scenario 1
Etherate Version: 1.15 2017-10  
CentOS 7.4.1708  
Kernel: 3.10.0-693.5.2.el7.x86_64  
NIC: HPE Ethernet 10Gb 2-port 562SFP+ Adapter (`lspci -nn`: Intel Corporation Ethernet Controller X710 for 10GbE SFP+ [8086:1572])  
NIC ROM: 1.1375  
NIC Firmware: 4.61  
NIC Driver: 1.6.27-k  

### Scenario 1 - 1514 byte Frames
```
$ gcc -o etherate etherate.c -Wall -Werror -ftrapv -pedantic -lrt -lm -std=gnu11 -O3
$ sudo taskset -c 3 ./etherate -g -G -i ens2f0 -t 30 -f 1500
...
Frame size is 1514 bytes
...
Test frames transmitted: 21459261
...
Maximum speed during test: 8711.90Mbps, 719278Fps
Average speed during test: 8663.82Mbps, 719278Fps
Data transmitted during test: 30984MBs
```

## Scenario 2
Etherate Version: 1.15 2017-10  
CentOS 7.4.1708  
Kernel: 3.10.0-693.5.2.el7.x86_64  
NIC: HPE Ethernet 10Gb 2-port 562SFP+ Adapter (`lspci -nn`: Intel Corporation Ethernet Controller X710 for 10GbE SFP+ [8086:1572])  
NIC ROM: 1.1752  
NIC Firmware: 5.60  
NIC Driver: 2.3.6  

### Scenario 2 - 1514 Byte Frames
```
$ gcc -o etherate etherate.c -Wall -Werror -ftrapv -pedantic -lrt -lm -std=gnu11 -O3
$ sudo taskset -c 3 ./etherate -g -G -i ens2f0 -t 30 -f 1500
...
Frame size is 1514 bytes
...
Test frames transmitted: 20895256
...
Maximum speed during test: 8616.48Mbps, 711400Fps
Average speed during test: 8436.11Mbps, 711400Fps
Data transmitted during test: 30169MBs
```

### Scenario 2 - 64 Byte Frames
```
$ gcc -o etherate etherate.c -Wall -Werror -ftrapv -pedantic -lrt -lm -std=gnu11 -O3
$ sudo taskset -c 3 ./etherate -g -G -i ens2f0 -t 30 -f 50
...
Frame size is 64 bytes
...
Test frames transmitted: 22314574
...
Maximum speed during test: 387.71Mbps, 757244Fps
Average speed during test: 380.84Mbps, 757244Fps
Data transmitted during test: 1361MBs
```