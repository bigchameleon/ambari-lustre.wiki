# 가상서버 3노드 러스터 설치
2017년 11월 24일
sangwan@kisti.re.kr


VirtualBox에서 가상서버로 리눅스 3대를 설치한다.
설치한 리눅스 버전은 CentOS 7.4 (64비트)로 설치한다.

***

## 1. 가상머신 설정관련 주의 사항

**네트워크 인터페이스의 이름을 eth0, eth1 으로 바꿔준다.**

바꾸는 방법:
- grub 에서 바이오스장치이름을 네트워크 인터페이스 이름으로 사용하지 않겠다고 선언
- `/etc/default/grub` 파일에서  `GRUB_CMDLINE_LINUX` 부분에 `net.ifnames=0 biosdevname=0`를 추가
- grub2 재생성 ( `grub2-mkconfig -o /boot/grub2/grub.cfg` )
- 네트워크 인터페이스 파일 변경 ( `cd /etc/sysconfig/network-scripts/ ; mv ifcfg-enp0s3 ifcfg-eth0` )



**NIC이 2개 이상일때 순서**

lustre 는 디폴트로 맨 첫번째 랜카드를 통하여 통신을 하다고 하니, virtualbox 에서 NIC1을 호스트 전용으로 클러스터간 통신용으로 잡아주고, NIC2 를 NAT 로 하여 외부 인터넷 접속용으로 잡아준다.

본 메뉴얼에서는 3개의 가상머신을 각각 MDS, OSS, 클라이언트로 설정한다.

MDS 와 OSS 에는 저장공간을 위한 두번째 하드디스크를 붙여준다.

- 가상머신 설정 >> 저장소 >> SATA 컨트롤러에 하드디스크 추가 >> 새로 생성 >> ..

![Add SATA Disk at Virtual Machine](http://150.183.249.51/lustre/2.png)

- selinux 는 호환이 안되므로 꺼준다.

- firewall 서비스는 중지하여 준다.
```
systemctl  stop firewalld ;  systemctl  disable firewalld
```

## 2. 러스터 설치 파일 다운 받기

다음 주소에서 다운 받는다.

  * https://wiki.hpdd.intel.com/display/PUB/Lustre+Releases
  * https://downloads.hpdd.intel.com/public/lustre/
  * https://downloads.hpdd.intel.com/public/e2fsprogs/ 

lustre 최신 버전인 2.10.1 >> el7 >> server 또는 client >> RPMS >> x86_64 으로 차례대로 들어간다.

다운로드 경로:
 - https://downloads.hpdd.intel.com/public/lustre/lustre-2.10.1/el7/server/RPMS/x86_64/ 
 - https://downloads.hpdd.intel.com/public/lustre/lustre-2.10.1/el7/client/RPMS/x86_64/ 

e2fsprog 는 리눅스에서 파일시스템을 관리하기위한 툴로 최신 버전을 다운 받아 준다.
1.42.13.wc6 >> sl7 >> RPMS >> x86_64 로 차례대로 들어간다.

다운로드 경로:
 - https://downloads.hpdd.intel.com/public/e2fsprogs/1.42.13.wc6/el7/RPMS/x86_64/

받은 파일을 lustre-2.10.1  폴더에 넣어둔다.

호스트 파일 설정하기

```
cat >> /etc/hosts <<EOS
192.168.56.120  mds1
192.168.56.121  oss1
192.168.56.122  client1
EOS
```

호스트명을 바꿔 준다.
```
mds1#
`echo "mds1" > /etc/hostname ; hostname mds1`

oss1#
`echo "oss1" > /etc/hostname ; hostname oss1`

clietn1#
`echo "client1" > /etc/hostname  ; hostname client1`
```

## 3. MDS1 서버 설치

debuginfo 와 devel 패키지를 제외한 나머지를 다 설치함

```
    yum localinstall -y \
    e2fsprogs-1.42.13.wc6-7.el7.x86_64.rpm \
    e2fsprogs-libs-1.42.13.wc6-7.el7.x86_64.rpm \
    e2fsprogs-static-1.42.13.wc6-7.el7.x86_64.rpm \
    kernel-3.10.0-693.2.2.el7_lustre.x86_64.rpm \
    kernel-tools-3.10.0-693.2.2.el7_lustre.x86_64.rpm \
    kernel-tools-libs-3.10.0-693.2.2.el7_lustre.x86_64.rpm \
    kmod-lustre-2.10.1-1.el7.x86_64.rpm \
    kmod-lustre-osd-ldiskfs-2.10.1-1.el7.x86_64.rpm  \
    kmod-lustre-tests-2.10.1-1.el7.x86_64.rpm \
    libcom_err-1.42.13.wc6-7.el7.x86_64.rpm \
    libnvpair1-0.7.1-1.el7.x86_64.rpm \
    libss-1.42.13.wc6-7.el7.x86_64.rpm \
    libuutil1-0.7.1-1.el7.x86_64.rpm  \
    libzpool2-0.7.1-1.el7.x86_64.rpm lustre-2.10.1-1.el7.x86_64.rpm  \
    lustre-iokit-2.10.1-1.el7.x86_64.rpm \
    lustre-osd-ldiskfs-mount-2.10.1-1.el7.x86_64.rpm  \
    lustre-resource-agents-2.10.1-1.el7.x86_64.rpm \
    perf-3.10.0-693.2.2.el7_lustre.x86_64.rpm \
    python-perf-3.10.0-693.2.2.el7_lustre.x86_64.rpm  
    rpm -qa 'e2fs*'
```

서버를 재부팅한다.
```
reboot
```

부팅후 커널 버전을 확인한다.

```
uname -r
3.10.0-693.2.2.el7_lustre.x86_64
```

커널이 자동 업데이트 되지 않도록 yum.conf 에 exclude 규칙을 넣어준다.

```
echo "exclude=kernel*" >> /etc/yum.conf
lnetctl net show
```


## 4. OSS1 서버 설치

MDS1 서버 설치 방법과 동일하다.

## 5. MDS 파일 시스템 만들어 주기

커널 모듈 올려주기

```
modprobe lustre
lsmod | egrep "lustre|lnet"
```

/dev/sdb1 이 만들어져 있다고 가정하고 해당 블럭 파티션에 러스터 파일스템을 만들어준다.

```
    mkfs.lustre --fsname=mylustre --mdt --mgs --index=0 /dev/sdb1
       Permanent disk data:
    Target:     mylustre:MDT0000
    Index:      0
    Lustre FS:  mylustre
    Mount type: ldiskfs
    Flags:      0x65
                  (MDT MGS first_time update )
    Persistent mount opts: user_xattr,errors=remount-ro
    Parameters:

    device size = 40959MB
    formatting backing filesystem ldiskfs on /dev/sdb1
	    target name   mylustre:MDT0000
        	4k blocks     10485504
	    options        -J size=1638 -I 1024 -i 2560 -q -O dirdata,uninit_bg,^extents,dir_nlink,quota,huge_file,flex_bg -E lazy_journal_init -F
    mkfs_cmd = mke2fs -j -b 4096 -L mylustre:MDT0000  -J size=1638 -I 1024 -i 2560 -q -O dirdata,uninit_bg,^extents,dir_nlink,quota,huge_file,flex_bg -E lazy_journal_init -F /dev/sdb1 10485504
    Writing CONFIGS/mountdata
```

마운트 하기

```
    mkdir /mnt/mdt1
    mount -t lustre /dev/sdb1 /mnt/mdt1
    mount.lustre: increased /sys/block/sdb/queue/max_sectors_kb from 512 to 16384
    mount.lustre: change scheduler of /sys/block/sdb/queue/scheduler from cfq to deadline
```

```
df -hT /mnt/mdt1
Filesystem     Type    Size  Used Avail Use% Mounted on
/dev/sdb1      lustre   23G   56M   21G   1% /mnt/mdt1

netstat -ant | grep 988
tcp        0      0 0.0.0.0:988             0.0.0.0:*               LISTEN   

lctl list_nids
192.168.56.120@tcp
```

## 6. OST 파일 시스템 만들어 주기

커널 모듈 올려주기
```
    modprobe lustre
    lsmod | egrep "lustre|lnet"
    lustre                829888  0 
    lmv                   217543  1 lustre
    mdc                   187889  1 lustre
    lov                   300850  1 lustre
    ptlrpc               2231427  10 fid,fld,lmv,mdc,lov,mgc,ost,osd_ldiskfs,lquota,lustre
    obdclass             1899919  11 fid,fld,lmv,mdc,lov,mgc,ost,osd_ldiskfs,lquota,lustre,ptlrpc
    lnet                  484580  5 mgc,lustre,obdclass,ptlrpc,ksocklnd
    libcfs                415815  14 fid,fld,lmv,mdc,lov,mgc,ost,osd_ldiskfs,lnet,lquota,lustre,obdclass,ptlrpc,ksocklnd
```
```
    modprobe ost
    lsmod | egrep "ost"
    ost                    14778  0 
    ptlrpc               2231427  10 fid,fld,lmv,mdc,lov,mgc,ost,osd_ldiskfs,lquota,lustre
    obdclass             1899919  11 fid,fld,lmv,mdc,lov,mgc,ost,osd_ldiskfs,lquota,lustre,ptlrpc
    libcfs                415815  14 fid,fld,lmv,mdc,lov,mgc,ost,osd_ldiskfs,lnet,lquota,lustre,obdclass,ptlrpc,ksocklnd
```
```
    mkfs.lustre --fsname=mylustre --ost  --mgsnode=mds1@tcp --index=0 --reformat /dev/sdb1
       Permanent disk data:
    Target:     mylustre:OST0000
    Index:      0
    Lustre FS:  mylustre
    Mount type: ldiskfs
    Flags:      0x62
              (OST first_time update )
    Persistent mount opts: ,errors=remount-ro
    Parameters: mgsnode=192.168.56.120@tcp
    device size = 40959MB
    formatting backing filesystem ldiskfs on /dev/sdb1
	target name   mylustre:OST0000
	4k blocks     10485504
	options        -J size=400 -I 512 -i 69905 -q -O extents,uninit_bg,dir_nlink,quota,huge_file,flex_bg -G 256 -E resize="4290772992",lazy_journal_init -F
    mkfs_cmd = mke2fs -j -b 4096 -L mylustre:OST0000  -J size=400 -I 512 -i 69905 -q -O extents,uninit_bg,dir_nlink,quota,huge_file,flex_bg -G 256 -E resize="4290772992",lazy_journal_init -F /dev/sdb1 10485504
    Writing CONFIGS/mountdata
```

마운트 하기

```
    mkdir /mnt/ost1
    mount -t lustre /dev/sdb1 /mnt/ost1
    mount.lustre: increased /sys/block/sdb/queue/max_sectors_kb from 512 to 16384
    mount.lustre: change scheduler of /sys/block/sdb/queue/scheduler from cfq to deadline
```
```
    df -hT /mnt/ost1
    Filesystem     Type    Size  Used Avail Use% Mounted on
    /dev/sdb1      lustre   40G   50M   37G   1% /mnt/ost1

이때 mds1 에서 988 포트 상태를 보면 세션이 연결된다.

    mds1# netstat -ant | grep 988
    tcp        0      0 0.0.0.0:988             0.0.0.0:*               LISTEN     
    tcp        0      0 192.168.56.120:988      192.168.56.121:1023     ESTABLISHED
    tcp        0      0 192.168.56.120:988      192.168.56.121:1021     ESTABLISHED
    tcp        0      0 192.168.56.120:988      192.168.56.121:1022     ESTABLISHED
```

## 7. 클라이언트 설치하기

```
    yum localinstall -y    \
        lustre-client-2.10.1-1.el7.x86_64.rpm \
        kmod-lustre-client-2.10.1-1.el7.x86_64.rpm 


    modprobe lustre
    lsmod | egrep "lustre|lnet"

    mkdir /lustre
    mount -t lustre  mds1@tcp:/mylustre  /lustre
    df -hT /lustre
    Filesystem                   Type    Size  Used Avail Use% Mounted on
    192.168.56.120@tcp:/mylustre lustre   40G   50M   37G   1% /lustre
```

이때 mds1 의 988 포트를 보면 oss1 와 client1 과 각각 3개의 커넥션으로 연결

```
    mds1# netstat -ant | grep 988
    tcp        0      0 0.0.0.0:988             0.0.0.0:*               LISTEN     
    tcp        0      0 192.168.56.120:988      192.168.56.121:1023     ESTABLISHED
    tcp        0      0 192.168.56.120:988      192.168.56.122:1023     ESTABLISHED
    tcp        0      0 192.168.56.120:988      192.168.56.121:1021     ESTABLISHED
    tcp        0      0 192.168.56.120:988      192.168.56.121:1022     ESTABLISHED
    tcp        0      0 192.168.56.120:988      192.168.56.122:1021     ESTABLISHED
    tcp        0      0 192.168.56.120:988      192.168.56.122:1022     ESTABLISHED
```

이때 oss1 의 988 포트를 보면 mds1 과 client1 과 각각 3개의 커넥션으로 연결
```
    oss1# netstat -ant | grep 988
    tcp        0      0 0.0.0.0:988             0.0.0.0:*               LISTEN     
    tcp        0      0 192.168.56.121:1021     192.168.56.120:988      ESTABLISHED
    tcp        0      0 192.168.56.121:988      192.168.56.122:1021     ESTABLISHED
    tcp        0      0 192.168.56.121:1023     192.168.56.120:988      ESTABLISHED
    tcp        0      0 192.168.56.121:988      192.168.56.122:1022     ESTABLISHED
    tcp        0      0 192.168.56.121:988      192.168.56.122:1023     ESTABLISHED
    tcp        0      0 192.168.56.121:1022     192.168.56.120:988      ESTABLISHED
```

client1는 mds1과 oss1 과 각각 3개의 커넥션이 연결됨
```
    client1# netstat -ant | grep 988
    tcp        0      0 0.0.0.0:988             0.0.0.0:*               LISTEN     
    tcp        0      0 192.168.56.122:1021     192.168.56.121:988      ESTABLISHED
    tcp        0      0 192.168.56.122:1022     192.168.56.120:988      ESTABLISHED
    tcp        0      0 192.168.56.122:1022     192.168.56.121:988      ESTABLISHED
    tcp        0      0 192.168.56.122:1021     192.168.56.120:988      ESTABLISHED
    tcp        0      0 192.168.56.122:1023     192.168.56.121:988      ESTABLISHED
    tcp        0      0 192.168.56.122:1023     192.168.56.120:988      ESTABLISHED
```

## 8. 재부팅 후에도 자동으로 마운트 되도록 하려면

`/etc/fstab` 에 등록한다.

mdt1 에서
```
/dev/sdb1 /mnt/mdt1  lustre defaults,_netdev 0 0
```

oss1 에서
```
/dev/sdb1 /mnt/ost1  lustre defaults,_netdev 0 0
```

client1 에서

```
mds1@tcp:/mylustre  /lustre  lustre defaults,_netdev 0 0
```

## 9. OSS2를 추가하기

호스트명 바꾸기

```
    echo "oss2" > /etc/hostname ; hostname oss2
```
설치
```
    yum localinstall ........
```
재부팅
```
    reboot
    uname -r

    echo "exclude=kernel*" >> /etc/yum.conf

    cat >> /etc/hosts <<EOS
    192.168.56.120  mds1
    192.168.56.121  oss1
    192.168.56.122  client1
    EOS
```
```
    mkfs.lustre --fsname=mylustre --ost  --mgsnode=mds1@tcp --index=1 --reformat /dev/sdb1
       Permanent disk data:
    Target:     mylustre:OST0001
    Index:      1
    Lustre FS:  mylustre
    Mount type: ldiskfs
    Flags:      0x62
              (OST first_time update )
    Persistent mount opts: ,errors=remount-ro
    Parameters: mgsnode=192.168.56.120@tcp
    device size = 40959MB
    formatting backing filesystem ldiskfs on /dev/sdb1
	target name   mylustre:OST0001
	4k blocks     10485504
	options        -J size=400 -I 512 -i 69905 -q -O extents,uninit_bg,dir_nlink,quota,huge_file,flex_bg -G 256 -E resize="4290772992",lazy_journal_init -F
    mkfs_cmd = mke2fs -j -b 4096 -L mylustre:OST0001  -J size=400 -I 512 -i 69905 -q -O extents,uninit_bg,dir_nlink,quota,huge_file,flex_bg -G 256 -E resize="4290772992",lazy_journal_init -F /dev/sdb1 10485504
    Writing CONFIGS/mountdata


    mkdir /mnt/ost2
    mount -t lustre /dev/sdb1 /mnt/ost2
    mount.lustre: increased /sys/block/sdb/queue/max_sectors_kb from 512 to 16384
    mount.lustre: change scheduler of /sys/block/sdb/queue/scheduler from cfq to deadline


    df -hT /mnt/ost2
    Filesystem     Type    Size  Used Avail Use% Mounted on
    /dev/sdb1      lustre   40G   50M   37G   1% /mnt/ost2
```

## 10. 유틸리티 사용법

MDT, OST 사용량 보기
```
     lfs df
    UUID                   1K-blocks        Used   Available Use% Mounted on
    mylustre-MDT0000_UUID    23299672       56460    21147704   0% /lustre[MDT:0]
    mylustre-OST0000_UUID    40900416     3050216    35736716   8% /lustre[OST:0]
    mylustre-OST0001_UUID    40900416     1050208    37736724   3% /lustre[OST:1]
    filesystem_summary:     81800832     4100424    73473440   5% /lustre
```

## 참고 사이트

- http://www.guldmyr.com/blog/setup-a-3-node-lustre-filesystem/
- http://www.whamcloud.com/ --> https://www.intel.com/content/www/us/en/homepage.html
- https://wiki.hpdd.intel.com/display/PUB/Create+and+Mount+a+Lustre+Filesystem

