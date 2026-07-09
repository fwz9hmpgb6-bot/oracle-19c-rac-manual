# Oracle 19c RAC (2-Node) 설치 실전 매뉴얼 — VirtualBox / Oracle Linux 8.10

> 실제 설치 과정에서 겪은 모든 에러와 해결 과정을 기록한 실전 문서입니다.
> 구성: **제1부 클린 설치 런북** · **제2부 에러 카탈로그** · **제3부 개념 노트** · **제4부 일일 점검 명령**
>
> 환경: VirtualBox + Oracle Linux 8.10, Oracle Grid Infrastructure & Database 19.3 (19c)
> 작성 기준일: 2026-07

---

## 목차

- [환경 요약](#환경-요약)
- [제1부 — 클린 설치 런북](#제1부--클린-설치-런북)
- [제2부 — 에러 카탈로그](#제2부--에러-카탈로그)
- [제3부 — 개념 노트](#제3부--개념-노트)
- [제4부 — 일일 점검 명령](#제4부--일일-점검-명령)

---

## 환경 요약

| 항목 | 값 |
|------|-----|
| 하이퍼바이저 | VirtualBox (NAT Network + Host-only) |
| OS | Oracle Linux 8.10 |
| 노드 | rac1, rac2 (각 7.5GB RAM, 4 vCPU) |
| 도메인 | racdomain.com |
| Public 네트워크 | enp0s3, 10.10.20.0/24 |
| Private(인터커넥트) | enp0s8, 10.10.30.0/24 |
| DNS | rac1의 BIND (10.10.20.111) |
| 설치 미디어 | LINUX.X64_193000_grid_home.zip / LINUX.X64_193000_db_home.zip |
| 접속 도구 | MobaXterm (SSH + X11 forwarding) |

### IP 배치

```
rac1  public  10.10.20.111    private 10.10.30.111
rac2  public  10.10.20.112    private 10.10.30.112
rac1-vip      10.10.20.113
rac2-vip      10.10.20.114
SCAN (3개)    10.10.20.115 / .116 / .117
```

### 디스크 배치 (양 노드 동일)

```
sda   25G   OS      (sda1=/boot 500M ← 나중에 꽉 차서 장애 원인이 됨!)
sdb   40G   LVM     → VG db / LV u01 → /u01 (xfs)
--- 공유 디스크 (VirtualBox Shareable) ---
sdc1   5G   ASM     → CRS 디스크그룹 (OCR + Voting Disk)
sdd1  20G   ASM     → DATA 디스크그룹
sde1  15G   ASM     → FRA 디스크그룹
```

### 유저/디렉터리

```
grid   → Grid Infrastructure 소유자
oracle → Database 소유자 (역할 분리 구성)
admin  → 일반 로그인용

GRID_HOME   = /u01/19c/grid/grid_home
GRID_BASE   = /u01/19c/grid/grid_base   (HOME 밖에 위치해야 함!)
ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1
ORACLE_BASE = /u01/app/oracle
```

---

# 제1부 — 클린 설치 런북

> "처음부터 다시 한다면 밟을 정확한 순서". 각 단계에 **왜 하는지**와 **건너뛰면 어떤 에러가 나는지**를 함께 적었습니다.

## 1. VM 및 네트워크 준비

VirtualBox에서 노드당 NIC 2개:

- **어댑터 1 (enp0s3)** → NAT Network, 10.10.20.0/24 대역 → Public
- **어댑터 2 (enp0s8)** → Host-only, 10.10.30.0/24 대역 → Private(인터커넥트)

공유 디스크 3개(sdc/sdd/sde)는 **고정 크기(Fixed)** VDI로 만들고 **Shareable** 설정 후 양 VM에 연결.

**왜:** RAC는 public(사용자 접속)과 private(노드 간 heartbeat/캐시퓨전) 네트워크를 반드시 분리해야 하고, ASM 디스크는 두 노드가 동시에 접근해야 한다.

## 2. /etc/hosts 구성 (양 노드 동일)

```
10.10.20.111  rac1.racdomain.com   rac1
10.10.20.112  rac2.racdomain.com   rac2
10.10.20.113  rac1-vip.racdomain.com  rac1-vip
10.10.20.114  rac2-vip.racdomain.com  rac2-vip
10.10.30.111  rac1-priv
10.10.30.112  rac2-priv
10.10.20.115  rac-scan.racdomain.com  rac-scan
10.10.20.116  rac-scan.racdomain.com  rac-scan
10.10.20.117  rac-scan.racdomain.com  rac-scan
```

SCAN은 정석대로면 DNS(BIND)에서 3개 IP를 라운드로빈으로 반환하게 구성. 이 랩에서는 rac1에 BIND를 세워 사용.

**⚠️ VIP와 SCAN IP는 설치 전에 ping이 안 되는 게 정상.** Clusterware가 설치된 후 직접 이 IP들을 올린다. 이름 해석(name resolution)만 되면 된다. (→ 제3부 참고)

## 3. OS 사전 설정 ⭐ 건너뛰면 반드시 사고남

양 노드에서 root로:

```bash
# (1) 방화벽 OFF — 안 끄면 runcluvfy/설치가 "무응답"으로 멈춤 (에러 카탈로그 E-01)
systemctl stop firewalld
systemctl disable firewalld

# (2) SELinux Permissive
setenforce 0
sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config

# (3) resolv.conf에서 외부 DNS(8.8.8.8) 제거 — 폐쇄망에서 조회 timeout 유발
sed -i '/8.8.8.8/d' /etc/resolv.conf
# 영구 적용: nmcli connection modify enp0s3 ipv4.dns "10.10.20.111"
#            nmcli connection modify enp0s3 ipv4.ignore-auto-dns yes

# (4) 타임존 (필요시)
timedatectl set-timezone America/Los_Angeles

# (5) 사전 설치 패키지 (OL 제공 preinstall RPM이 커널 파라미터/유저/limits까지 처리)
dnf install -y oracle-database-preinstall-19c
```

**시간 동기화:** OL8은 ntpd가 없고 chronyd를 쓴다. 랩에서는 chronyd를 꺼서 Clusterware의 CTSS가 Active 모드로 동작하게 하거나, chronyd를 쓸 경우 slew 모드(`OPTIONS="-x"` in /etc/sysconfig/chronyd)로. 설치 후 CVU가 "ntpd not running (PRVF-7590)"으로 Fail을 내지만 무시 가능 (→ E-10).

## 4. /u01 파일시스템 (양 노드)

```bash
fdisk /dev/sdb        # n → p → 전체 → t → 8e (Linux LVM) → w
pvcreate /dev/sdb1
vgcreate db /dev/sdb1
lvcreate -l 100%FREE -n u01 db
mkfs -t xfs /dev/mapper/db-u01
mkdir /u01
echo "/dev/mapper/db-u01 /u01 xfs defaults 0 0" >> /etc/fstab
mount -a
```

## 5. 공유 디스크 파티션 + UDEV 규칙 ⭐ (AFD는 OL8.10에서 사용 불가)

19.3 설치 미디어의 AFD(ASM Filter Driver)는 OL8.10 커널을 지원하지 않아 **INS-41223**이 난다(→ E-03). 따라서 **UDEV 방식**을 쓴다.

```bash
# (1) 한쪽 노드에서만 파티션 생성
fdisk /dev/sdc   # n, p, 전체, w  → sdc1
fdisk /dev/sdd   # → sdd1
fdisk /dev/sde   # → sde1
# 다른 노드에서: partprobe

# (2) 각 디스크의 scsi_id 확인
/usr/lib/udev/scsi_id -g -u -d /dev/sdc
/usr/lib/udev/scsi_id -g -u -d /dev/sdd
/usr/lib/udev/scsi_id -g -u -d /dev/sde
```

`/etc/udev/rules.d/99-oracle-asmdevices.rules` (양 노드 동일, RESULT는 실제 scsi_id 값으로):

```
KERNEL=="sd?1", SUBSYSTEM=="block", PROGRAM=="/usr/lib/udev/scsi_id -g -u -d /dev/$parent", RESULT=="1ATA_VBOX_HARDDISK_VB4360b284-025ed507", SYMLINK+="asm-crs1",  OWNER="grid", GROUP="asmadmin", MODE="0660"
KERNEL=="sd?1", SUBSYSTEM=="block", PROGRAM=="/usr/lib/udev/scsi_id -g -u -d /dev/$parent", RESULT=="1ATA_VBOX_HARDDISK_VB5f60dec3-5fa6512f", SYMLINK+="asm-data1", OWNER="grid", GROUP="asmadmin", MODE="0660"
KERNEL=="sd?1", SUBSYSTEM=="block", PROGRAM=="/usr/lib/udev/scsi_id -g -u -d /dev/$parent", RESULT=="1ATA_VBOX_HARDDISK_VB081f5a1c-85406b4d", SYMLINK+="asm-fra1",  OWNER="grid", GROUP="asmadmin", MODE="0660"
```

```bash
udevadm control --reload-rules
udevadm trigger
ls -l /dev/asm-*        # 심볼릭 링크 확인
ls -l /dev/sdc1         # brw-rw---- grid asmadmin 이어야 함
```

**참고:** `/dev/asm-crs1` 링크 자체가 `lrwxrwxrwx root root`로 보이는 건 정상. 심볼릭 링크의 권한은 의미가 없고, 가리키는 실제 디바이스(sdc1)의 소유권이 grid:asmadmin이면 된다.

## 6. 유저/그룹/sudoers

preinstall RPM이 oracle 유저와 그룹(oinstall, dba 등)을 만든다. 역할 분리 구성이면 grid 유저와 asmadmin/asmdba/asmoper 그룹을 추가하고:

```bash
# grid: oinstall(주), asmadmin, asmdba, asmoper, dba
# oracle: oinstall(주), dba, oper, asmdba  ← asmdba 누락 시 DBCA에서 StorageUtil 에러 의심 (E-08)
id grid
id oracle
```

sudoers는 반드시 visudo로 (양 노드):

```bash
visudo -f /etc/sudoers.d/oracle
# 내용:
#   grid   ALL=(ALL) NOPASSWD: ALL
#   oracle ALL=(ALL) NOPASSWD: ALL
chmod 440 /etc/sudoers.d/oracle
visudo -c   # 문법 검증
```

## 7. SSH 신뢰 관계 ⭐ 자기 자신 포함 4방향

grid와 oracle **각각** 설정해야 한다. 크로스 방향만 하고 **자기 자신(rac1→rac1, rac2→rac2)을 빠뜨리면 runcluvfy가 조용히 멈춘다** (→ E-01).

```bash
# 양 노드, grid 유저로
ssh-keygen -t rsa                    # 전부 엔터

# 크로스 등록
ssh-copy-id grid@rac2.racdomain.com  # rac1에서
ssh-copy-id grid@rac1.racdomain.com  # rac2에서

# 자기 자신 등록 (양 노드에서 각각) ⭐
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys

# 검증 — 8개 조합 전부 비번 없이 날짜가 나와야 함 (yes/no 프롬프트도 미리 처리)
ssh grid@rac1 date; ssh grid@rac2 date
ssh grid@rac1.racdomain.com date; ssh grid@rac2.racdomain.com date
```

oracle 유저로도 동일하게 반복.

### scp 래퍼 (INS-06006 예방, root로, 양 노드)

최신 OpenSSH의 scp 동작 변화 때문에 19c 설치기가 INS-06006을 낸다. 미리 우회:

```bash
cp -p /usr/bin/scp /usr/bin/scp.bkp
echo "/usr/bin/scp.bkp -T \$*" > /usr/bin/scp
chmod +x /usr/bin/scp
# 설치가 다 끝나면 원복: mv /usr/bin/scp.bkp /usr/bin/scp
```

## 8. Grid 소프트웨어 압축 해제 ⭐ 절대 root로 풀지 말 것

```bash
# 디렉터리 생성 (root)
mkdir -p /u01/19c/grid/grid_home /u01/19c/grid/grid_base
chown -R grid:oinstall /u01/19c
chmod -R 775 /u01

# zip 소유권을 grid로 바꾸고, grid 유저로 압축 해제
chown grid:oinstall LINUX.X64_193000_grid_home.zip
su - grid -c "unzip -q /path/LINUX.X64_193000_grid_home.zip -d /u01/19c/grid/grid_home"
```

**왜:** root로 풀면 모든 파일이 root 소유가 되어 설치 중 권한 에러가 속출한다. **rac2에는 grid 압축을 풀 필요가 없다** — 설치기가 자동으로 복사한다.

**구조 규칙:** ORACLE_BASE(grid_base)는 ORACLE_HOME(grid_home) **밖**에 있어야 한다. 어기면 INS-32026/40109 (→ E-04).

## 9. runcluvfy 사전 검증

```bash
# grid 유저, rac1에서. OL8이므로 반드시:
export CV_ASSUME_DISTID=OL7        # 안 하면 INS-08101 (→ E-02)

/u01/19c/grid/grid_home/runcluvfy.sh stage -pre crsinst -n rac1,rac2 \
  -networks enp0s3:10.10.20.0:PUBLIC/enp0s8:10.10.30.0:cluster_interconnect \
  -verbose
```

**중요 포인트:**
- `-networks`에는 **개별 IP가 아니라 서브넷(.0으로 끝나는 대역)**을 넣는다.
- `-method root`를 쓰면 root 비밀번호를 물어보는데, 입력해도 화면에 아무것도 안 보이는 게 정상이다.
- 출력이 한동안 안 나와도 백그라운드에서 java(CluvfyDriver)가 돌고 있을 수 있다. `ps -ef | grep CluvfyDriver`와 `top`으로 CPU 사용을 확인하라. 여러 번 재실행하면 좀비 프로세스가 쌓인다: `pkill -9 -f CluvfyDriver`로 정리.
- 파일로 저장하며 백그라운드 실행이 편하다:
  ```bash
  .../runcluvfy.sh ... -verbose > /tmp/cvu_result.txt 2>&1 &
  tail -f /tmp/cvu_result.txt
  ```

**무시 가능한 Fail:** Physical Memory(7.5GB<8GB), ntpd/chrony 관련, resolv.conf Integrity(실제 resolve가 되면).

## 10. Grid 설치 (gridSetup.sh)

```bash
# grid 유저로 직접 SSH 접속 (su 말고! X11 문제 회피 → E-13)
export CV_ASSUME_DISTID=OL7
export DISPLAY=localhost:10.0        # MobaXterm이 자동 설정하는 값 확인: echo $DISPLAY
cd /u01/19c/grid/grid_home
./gridSetup.sh
```

GUI 진행 요점:

1. **Configure Grid Infrastructure for a New Cluster** → Standalone Cluster
2. SCAN 이름: rac-scan (hosts/DNS와 일치)
3. **노드 화면: rac2는 자동으로 안 나타난다. Add 버튼으로 직접 추가** (rac2-vip 포함). 자동 탐지가 없는 게 정상.
4. SSH connectivity 테스트 — INS-06009(느림 경고)가 나오면 Yes로 진행 (VM에서 흔함)
5. **Network Interface Usage:** enp0s3 = Public, enp0s8 = **ASM & Private** (Flex ASM이 ASM 네트워크를 private과 겸용)
6. **Create ASM Disk Group:** 이름 CRS, External Redundancy, Discovery Path를 `/dev/asm-*`로 변경, 디스크 `/dev/asm-crs1` 선택. **"Configure Oracle ASM Filter Driver" 체크 해제** ⭐ (OL8.10에서 AFD 미지원 → E-03)
7. 디스크가 Candidate로 보여야 함. 안 보이면 이전 설치 흔적 — dd로 헤더 제거 필요 (→ E-05)
8. Prerequisite Checks에서 무시 가능: Physical Memory, 일부 RPM. **Device Checks for ASM이 Fail이면 무시하지 말고** 디스크 권한과 cvuqdisk RPM을 확인 (`rpm -q cvuqdisk`, 미디어의 cv/rpm에서 설치)
9. **root 스크립트는 자동 실행 설정하지 말고 수동으로**

### root.sh 실행 ⭐ 순서 엄수

```bash
# (1) rac1에서 root로 orainstRoot.sh → root.sh
/u01/app/oraInventory/orainstRoot.sh
/u01/19c/grid/grid_home/root.sh

# (2) rac1이 완전히 성공(CLSRSC-325)한 뒤에만 rac2에서 실행. 절대 동시 실행 금지!
```

모니터링:

```bash
# 로그 실시간 확인
find /u01 -name "rootcrs*log" 2>/dev/null
tail -f /u01/app/grid/crsdata/rac1/crsconfig/rootcrs_rac1_*.log

# 스택 올라오는 과정 관찰
watch /u01/19c/grid/grid_home/bin/crsctl stat res -t -init
```

성공 표시: `CLSRSC-325: Configure Oracle Grid Infrastructure for a Cluster ... succeeded`

### 설치 마무리 화면

Config tools에서 Root Scripts / Update Inventory / NetCA / ASMCA는 Succeeded, **CVU만 Failed**로 남는데 원인이 PRVF-7590(ntpd)뿐이면 무시하고 닫는다 (→ E-10).

### 설치 검증

```bash
/u01/19c/grid/grid_home/bin/crsctl stat res -t
# 양 노드에서 asm, LISTENER, VIP, SCAN 전부 ONLINE이어야 함
# ora.asmgroup의 "3 OFFLINE"은 정상 (Flex ASM cardinality 3, 노드는 2개 → 제3부)
```

## 11. DB 소프트웨어 설치

```bash
# oracle 유저로 직접 SSH 접속
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1   # oracle 소유로
chown oracle:oinstall LINUX.X64_193000_db_home.zip
su - oracle -c "unzip -q /path/LINUX.X64_193000_db_home.zip -d /u01/app/oracle/product/19.0.0/dbhome_1"

export CV_ASSUME_DISTID=OL7
cd /u01/app/oracle/product/19.0.0/dbhome_1
./runInstaller
```

- **Set Up Software Only** → **Oracle RAC database installation** → 노드 rac1, rac2 모두 선택
- Prereq에서 **compat-libcap1 Warning은 무시 가능** — OL8 저장소에 아예 없는 패키지 (→ E-11)
- 완료 후 양 노드에서 root.sh 실행

## 12. DATA / FRA 디스크그룹 생성 (asmca)

```bash
# grid 유저로
export ORACLE_HOME=/u01/19c/grid/grid_home
export ORACLE_SID=+ASM1
$ORACLE_HOME/bin/asmca
```

DATA(/dev/asm-data1), FRA(/dev/asm-fra1) 생성, External Redundancy. 확인:

```bash
$ORACLE_HOME/bin/asmcmd lsdg    # CRS, DATA, FRA 모두 MOUNTED
```

## 13. DBCA — 데이터베이스 생성

```bash
# oracle 유저로
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH
dbca
```

주요 선택:

- **Create Database** → Advanced → RAC, Admin-Managed, 노드 둘 다
- **Global database name:** `orcl` (또는 orcl.racdomain.com — 이러면 DB_NAME=orcl + DB_DOMAIN=racdomain.com으로 분리 저장)
- **SID Prefix:** `orcl` (도메인 없이!) → 인스턴스는 orcl1, orcl2가 됨
- CDB 사용 + PDB 이름 지정 (예: orclpdb1)
- Storage: +DATA, Recovery: +FRA
- 메모리: SGA 약 2294MB / PGA 765MB (7.5GB 노드 기준 적정)

**진행 중 나올 수 있는 경고 (클릭해서 통과 가능한 것):** INS-06005(SSH 세부), StorageUtil 초기화 실패 경고, INS-08109. 단 Clusterware가 비정상이면 StorageUtil이 실제 블로커가 된다 (→ E-08). 시작 전 `crsctl check crs`로 스택 정상 확인.

## 14. 최종 검증

```bash
crsctl stat res -t                      # ora.orcl.db 포함 전부 ONLINE
srvctl status database -d orcl          # 양 인스턴스 running
srvctl config database -d orcl
sqlplus / as sysdba
  SELECT inst_id, instance_name, status FROM gv$instance;
```

---

# 제2부 — 에러 카탈로그

> 형식: **증상 → 원인 → 해결 → 교훈**. 실제로 이번 설치에서 전부 만난 에러들이다.

## E-01. runcluvfy가 아무 응답 없이 멈춤 ⭐ 최대 난관

**증상:** `runcluvfy.sh` 실행 후 화면에 아무것도 출력되지 않음. `-method root`를 빼도 동일. `Enter "ROOT" password:` 후에도 무한 대기처럼 보임.

**진단 과정 (재사용 가치 높음):**
```bash
ps -ef | grep CluvfyDriver | grep -v grep   # java 프로세스 살아있고 CPU 시간 증가 → 멈춘 게 아니라 뭔가 기다리는 중
top -b -n 1 | grep java
strace -f -p <PID> 2>&1 | grep -i timed     # → ETIMEDOUT (Connection timed out) 무한 반복 발견
ss -tnp state syn-sent                       # 어느 IP:포트로 연결 못 하는지
```

**원인 (복합):**
1. **rac2의 firewalld가 active** — SSH(22)와 ICMP는 허용이라 ping/ssh는 됐지만, CVU가 쓰는 다른 포트는 조용히 DROP → 무한 timeout
2. **resolv.conf의 두 번째 nameserver 8.8.8.8** — 폐쇄망이라 응답 없음 → DNS 조회마다 추가 timeout
3. **자기 자신 SSH(rac1→rac1, rac2→rac2) 미등록** — CVU는 자기 자신에게도 SSH를 하므로 여기서 비번 대기
4. 여러 번 재실행으로 좀비 CluvfyDriver 3개가 동시에 돌며 출력 꼬임

**해결:**
```bash
# 양 노드 root
systemctl stop firewalld; systemctl disable firewalld
sed -i '/8.8.8.8/d' /etc/resolv.conf
setenforce 0
# 양 노드 grid — 자기 자신 SSH
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
# 좀비 정리
pkill -9 -f CluvfyDriver
```

**교훈:** "SSH와 ping이 되니까 네트워크는 정상"이라고 단정하지 말 것. 방화벽은 포트 단위로 막는다. `Connection timed out` 반복은 방화벽 DROP의 전형적 증상. 그리고 "무응답"처럼 보여도 `ps`/`top`/`strace`로 실제 상태를 확인하라.

## E-02. INS-08101: unexpected error in supportedOSCheck

**증상:** gridSetup/runInstaller 시작 직후 INS-08101.

**원인:** 19.3 설치기가 OL8을 모른다(19.3 출시 당시 OL8이 없었음).

**해결:** 설치기를 띄우는 **같은 터미널에서**:
```bash
export CV_ASSUME_DISTID=OL7
```
터미널마다 다시 설정해야 하므로 `.bash_profile`에 넣어두는 게 안전.

**교훈:** 구버전 설치기 + 신버전 OS 조합에서는 배포판 위장 변수가 필요하다.

## E-03. INS-41223: ASM Filter Driver(AFD)가 이 플랫폼에서 미지원

**증상:** ASM 디스크그룹 생성 화면에서 INS-41223.

**원인:** 19.3 미디어의 AFD가 OL8.10 커널(UEK7/RHCK 4.18 최신)을 지원하지 않음.

**해결:** AFD를 포기하고 **UDEV 방식**으로 전환 (제1부 5단계). 디스크그룹 화면에서 **"Configure Oracle ASM Filter Driver" 체크 해제**, Discovery Path를 `/dev/asm-*`로.

**교훈:** OL8.10 + 19.3 base 조합에서 디스크 준비는 UDEV가 정답. (최신 RU를 merge한 gold image라면 AFD가 될 수도 있지만, base 미디어로는 불가.)

## E-04. INS-32026 / INS-40109 / INS-44002 / INS-32070: 디렉터리 구조 위반

**증상:** ORACLE_BASE/HOME 경로 지정 화면에서 연쇄 에러.

**원인:**
- ORACLE_BASE(grid_base)가 ORACLE_HOME(grid_home) 안에 있거나 형제 구조가 규칙 위반
- 이전 설치 시도의 잔여 파일이 rac2에 남아 있음 (INS-40109)
- 설치 도중 디렉터리 이름을 바꿔서(grid_base→grid_base1) 상태가 더 꼬임

**해결:** 전체 클린업 후 재설치 (E-05의 절차). BASE는 HOME 밖에, 표준 OFA 구조를 지킬 것.

**교훈:** 설치 도중에 디렉터리 이름을 바꾸는 건 최악의 수. 막히면 깨끗이 지우고 처음부터가 빠르다.

## E-05. root.sh가 32%에서 멈춤 + 재설치 클린업 절차

**증상:** 첫 설치 시도에서 root.sh가 32%에서 정지. OHASD/CSSD/EVMD는 떴지만 CRSD가 CRS-4535로 실패. gridSetup 창까지 사라짐.

**원인:** 위 E-04의 구조 문제로 부분 설치 상태가 됨.

**해결 — 클린 재설치 9단계:**
```bash
# 1. rac2에서 deconfig
/u01/19c/grid/grid_home/crs/install/rootcrs.sh -deconfig -force
# 2. rac1에서 lastnode 포함 deconfig
/u01/19c/grid/grid_home/crs/install/rootcrs.sh -deconfig -force -lastnode
# 3. ASM 디스크 헤더 제거 (양쪽에서 보이는 공유 디스크, 한쪽에서만)
dd if=/dev/zero of=/dev/sdc1 bs=1M count=100
dd if=/dev/zero of=/dev/sdd1 bs=1M count=100
dd if=/dev/zero of=/dev/sde1 bs=1M count=100
# 4. 잔재 삭제 (양 노드)
rm -rf /etc/oracle /etc/oraInst.loc /opt/ORCLfmap
rm -rf /var/tmp/.oracle /tmp/.oracle
rm -f /etc/init.d/init.ohasd /etc/init.d/ohasd 2>/dev/null
# 5. 설치 트리 삭제 (양 노드)
rm -rf /u01/19c /u01/app/oraInventory
# 6. 디렉터리 재생성 + 소유권
mkdir -p /u01/19c/grid/grid_home /u01/19c/grid/grid_base
chown -R grid:oinstall /u01/19c
# 7. OS 사전 설정 재확인 (방화벽/SELinux/DNS)
# 8. grid 유저로 압축 해제 (rac1만)
# 9. 재설치
```

**교훈:** 부분 설치 상태에서 억지로 이어가지 말 것. deconfig → 디스크 헤더 zero → 잔재 삭제 → 재설치가 정석. 디스크 헤더를 안 지우면 재설치 때 디스크가 Candidate로 안 보인다.

## E-06. INS-06006: Passwordless SSH connectivity not set up

**증상:** SSH를 완벽히 설정했는데도 설치기가 INS-06006.

**원인:** 최신 OpenSSH의 scp 프로토콜 변경. 19c 설치기가 구식 scp 동작을 기대.

**해결:** scp 래퍼 (제1부 7단계). root로, **양 노드**. 설치 후 원복.

## E-07. INS-06009 / INS-06005: SSH 검증 느림·세부 경고

**증상:** 노드 SSH 테스트가 느리다는 경고 또는 세부 검증 실패 팝업.

**해결:** VM 환경에서 흔한 성능 문제. Yes/무시로 진행 가능. 실제 8방향 SSH가 수동으로 되는지만 확인돼 있으면 안전.

## E-08. DBCA: "Could not initialize class ...StorageUtil"

**증상:** DBCA 진행 중 StorageUtil 초기화 실패 팝업 반복.

**원인 후보:**
1. **Clusterware(특히 CRSD)가 비정상 상태** — CRSD가 죽어있으면 스토리지 조회 자체가 불가 (실제로 장애 중 DBCA를 돌리면 이 에러가 남)
2. oracle 유저의 asmdba 그룹 누락 (`id oracle`로 확인)

**해결:** 먼저 `crsctl check crs`로 스택 정상 확인. 그룹 누락이면 `usermod -aG asmdba oracle` 후 재로그인.

**교훈:** DBCA 에러는 DBCA만의 문제가 아닐 수 있다. 하부(Clusterware/ASM) 상태부터 본다.

## E-09. INS-08109: ConfigurationParams 검증 실패

**증상:** DBCA 메모리/파라미터 화면에서 INS-08109.

**해결:** SGA 2294MB / PGA 765MB (7.5GB 노드)는 적정 값. 대부분 클릭으로 통과 가능. 통과가 막히면 값을 소폭 조정.

## E-10. PRVF-7590: "ntpd" not running (설치 후 CVU Failed)

**증상:** 설치 마지막 CVU 단계가 Failed. 상세를 보면 ntpd 미실행뿐.

**원인:** OL8은 ntpd가 없고 chronyd 사용. CVU가 ntpd만 검사.

**해결:** **무시.** Clusterware의 CTSS가 시간 동기화를 담당한다. 확인:
```bash
crsctl check ctss    # Observer 또는 Active 모드 표시
```
chronyd가 돌면 CTSS는 Observer(감시만), chronyd가 없으면 Active(직접 동기화).

## E-11. compat-libcap1 누락 (DB 설치 Prereq Warning)

**증상:** DB 설치 사전 검사에서 compat-libcap1 없음.

**원인:** OL8 저장소에 아예 없는 패키지 (`dnf search`하면 libcap/libcap-ng만 나옴).

**해결:** Warning 수준이므로 무시하고 진행. 굳이 필요하면 yum.oracle.com의 OL7 RPM을 수동 설치할 수 있으나 불필요.

## E-12. CRS-4535/4530/4534 — 설치 다음 날 Clusterware 장애 ⭐ 실전 장애 사례

**증상 (시간순):**
```
crsctl check crs (rac1):
  CRS-4638: OHASD online
  CRS-4535: Cannot communicate with Cluster Ready Services      ← CRSD 다운
  (처음엔 CSSD/EVMD online → crsctl stop/start res ora.crsd -init 시도 후)
  CRS-4530: CSSD 통신 불가        ← 악화
  CRS-4534: EVMD 통신 불가        ← 악화
olsnodes -n -s → 무응답 (CRSD 의존 명령이라 당연)
rac2에서 crsctl query crs softwareversion → CRS-6749/6754
```

**원인 (복합, 둘 다 실재):**
1. **/boot 파티션(500MB) 100% 임박** — 132MB rescue initramfs + 커널 4벌(UEK 5.15.0-206/321, RHCK 4.18.0-553/553.137)이 쌓임. "Low Disk Space on boot" 경고.
2. **rac1의 enp0s8(인터커넥트)에 IP가 사라짐** — `ifconfig`에 MAC만 있고 inet 없음. rac2는 완전 정상(HAIP 169.254.x.x까지 살아있음). CSSD는 인터커넥트로 heartbeat를 하므로 rac1만 스택이 무너짐.

**진단의 결정적 단서:** `crsctl stat res -t -init`을 **양 노드에서 비교** — rac2는 전부 ONLINE, rac1만 비정상 → "클러스터 구성은 건강하고 rac1 로컬 문제"로 범위 축소. 이어서 `ifconfig -a` 비교로 enp0s8 IP 부재 발견.

**해결:**
```bash
# (1) /boot 정리
dnf install -y yum-utils
package-cleanup --oldkernels --count=2
# rescue 이미지도 필요시: rm /boot/initramfs-0-rescue-*.img → grub2-mkconfig -o /boot/grub2/grub.cfg
# ⚠️ 현재 커널(uname -r)은 절대 삭제 금지

# (2) 인터커넥트 IP 복구
ip addr add 10.10.30.111/24 dev enp0s8
nmcli connection up enp0s8
# 영구: ifcfg-enp0s8에 ONBOOT=yes, IPADDR 확인

# (3) 재부팅 후 검증
reboot
crsctl check crs
crsctl stat res -t -init     # 양 노드 전부 ONLINE 확인
```

**교훈:**
1. **개별 데몬을 crsctl stop/start res로 만지작거리면 악화될 수 있다.** 스택이 꼬였으면 reboot(또는 crsctl stop crs -f → start crs)로 처음부터 순서대로 올리는 게 안전.
2. 재부팅해도 안 고쳐지면 **일시적 문제가 아니라 구성 문제** — 로그와 상태 비교로 파고들 것.
3. **정상 노드와의 비교가 가장 빠른 진단 도구다.**
4. `ora.diskmon OFFLINE`은 Exadata 전용 리소스라 항상 정상.

## E-13. X11 GUI가 안 뜸 (su 이후 xhost/DISPLAY 문제)

**증상:** `su - grid` 후 gridSetup 실행 시 X11 display 에러. `xhost +`도 실패.

**원인:** SSH+X11 forwarding에서 DISPLAY 소유자는 처음 로그인한 유저다. su로 유저를 바꾸면 X 인증 쿠키(~/.Xauthority)가 없어 접근 불가. `export DISPLAY=:0.0`은 SSH 세션에서는 틀린 값.

**해결:** **MobaXterm에서 grid(또는 oracle) 유저로 직접 SSH 접속**하면 DISPLAY=localhost:10.0이 자동 설정되어 바로 GUI가 뜬다. su가 꼭 필요하면 xauth 쿠키 복사가 필요하지만, 직접 접속이 훨씬 간단.

## E-14. 좀비 CVU/설치 프로세스 정리

여러 번 실행이 겹쳤을 때:
```bash
pkill -9 -f CluvfyDriver
pkill -9 -f runcluvfy
ps -ef | grep -i cvu | grep -v grep
```

---

# 제3부 — 개념 노트

## 3-1. RAC 네트워크: Public / Private / VIP / SCAN

```
Public (enp0s3, 10.10.20.0/24)
  ├─ 노드 물리 IP: rac1 .111, rac2 .112      ← 관리 접속
  ├─ VIP: rac1-vip .113, rac2-vip .114        ← 장애 시 다른 노드로 이동하는 가상 IP
  └─ SCAN: .115/.116/.117 (이름 하나에 IP 3개) ← 클라이언트의 단일 접속 지점
Private (enp0s8, 10.10.30.0/24)
  └─ 인터커넥트: heartbeat + Cache Fusion + (Flex ASM 트래픽)
```

- **VIP가 필요한 이유:** 물리 IP로 접속 중 노드가 죽으면 클라이언트는 TCP timeout(수 분)을 기다린다. VIP는 생존 노드로 즉시 이동해 "connection refused"를 바로 돌려주므로 클라이언트가 빠르게 재접속한다.
- **SCAN:** 클라이언트는 rac-scan 하나만 알면 된다. DNS가 3개 IP를 라운드로빈으로 주고, SCAN 리스너가 부하에 따라 적절한 노드 VIP로 redirect한다. 노드를 추가/제거해도 클라이언트 설정 불변.
- **⭐ VIP/SCAN은 설치 전 ping 불가가 정상.** 이 IP들은 Clusterware가 설치 후 직접 올린다(설치 후 `ifconfig`를 보면 enp0s3:1~5 같은 alias로 올라와 있음 — 현재 rac2에 몰려있는 것도 확인함). 설치 전에는 이름→IP 해석만 되면 된다. 만약 설치 전에 ping이 된다면 오히려 IP 충돌(다른 장비가 사용 중)이라는 뜻이다.
- **Network Interface Usage에서 "ASM & Private":** Flex ASM 구조에서 ASM 트래픽 네트워크를 인터커넥트와 겸용하는 기본 구성. `oifcfg getif` 출력에 `cluster_interconnect,asm`으로 표시된다. 프로덕션에서는 ASM 전용망 분리나 이중 인터커넥트(HAIP)를 쓰기도 한다.

## 3-2. Flex ASM과 "3 OFFLINE"의 의미

19c 기본은 Flex ASM: ASM 인스턴스가 모든 노드에 있을 필요가 없고, **cardinality(기본 3)**개만 클러스터 어딘가에 뜨면 된다. DB 인스턴스는 원격 ASM에도 접속 가능.

2노드 클러스터에서 `crsctl stat res -t`의 ora.asmgroup에 슬롯이 3개 보이고 그중 1개가 OFFLINE인 것은 **"cardinality 3인데 노드가 2개뿐"이라서 생기는 정상 상태**다.

## 3-3. 디스크 준비 3가지 방식: UDEV vs AFD vs ASMLib

| 방식 | 원리 | 장단점 | 이번 랩 |
|------|------|--------|---------|
| **UDEV** | OS 규칙으로 디바이스 이름/소유권 고정 | 커널 의존성 없음, 어디서나 동작, 수동 작성 필요 | ✅ 채택 |
| **AFD** | Oracle 커널 필터 드라이버, 라벨 기반, 비ASM I/O 차단 | 보호 기능 우수하나 커널 버전 민감 | ❌ INS-41223 (OL8.10 미지원) |
| **ASMLib** | 구형 커널 라이브러리 (oracleasm) | 레거시, AFD로 대체 추세 | 미사용 |

디스크 준비의 본질: (1) 재부팅해도 **일관된 이름**, (2) **grid:asmadmin 0660** 소유권 유지, (3) ASM이 디스크를 발견할 수 있는 경로 제공. 셋 다 UDEV로 충분히 달성된다.

## 3-4. crsctl stat res -t -init vs -t : 두 개의 관리 계층

```
[OHASD 계층]  crsctl stat res -t -init
  ora.cssd / ora.crsd / ora.evmd / ora.asm / ora.gipcd / ora.gpnpd /
  ora.mdnsd / ora.ctssd / ora.storage / ora.cluster_interconnect.haip
  = 클러스터의 기초 인프라 (건물의 전기·수도)

[CRSD 계층]   crsctl stat res -t
  ora.*.dg(디스크그룹) / ora.LISTENER / ora.orcl.db / VIP / SCAN
  = 실제 서비스 (건물의 입주 업무)
```

부팅 순서: OHASD → (gpnpd, gipcd, mdnsd) → CSSD → ASM → CRSD → CRSD가 상위 리소스 기동. **CRSD가 죽으면 상위 계층 전체가 관리 불능**이 되고, `olsnodes` 같은 CRSD 의존 명령은 무응답이 된다. 장애 진단 시 반드시 `-init`부터 보고, 기초가 정상일 때 상위를 본다.

`ora.diskmon`은 Exadata 전용이라 일반 환경에서 OFFLINE이 정상.

## 3-5. 시간 동기화: ntpd vs chronyd vs CTSS

- OL8은 ntpd가 제거되고 **chronyd**가 표준.
- Clusterware의 **CTSS(Cluster Time Synchronization Service)**는 외부 NTP가 감지되면 **Observer 모드**(감시만), 없으면 **Active 모드**(직접 노드 간 시각 정렬)로 동작. `crsctl check ctss`로 확인.
- RAC에서 시간을 점프시키면 안 되므로, chronyd를 쓰려면 **slew 모드**(`OPTIONS="-x"`)로.
- CVU의 PRVF-7590(ntpd not running)은 OL8에서 무시.
- 폐쇄망에서 `pool.ntp.org`류는 이름 해석이 안 됨 — IP 기반 서버, 로컬 NTP(local stratum 10), 또는 CTSS-only 중 선택.

## 3-6. CDB/PDB와 이름 체계 (DB_NAME / DB_DOMAIN / SID Prefix)

```
Global database name: orcl.racdomain.com
  → DB_NAME  = orcl            (최대 8자)
  → DB_DOMAIN = racdomain.com
SID Prefix: orcl               ← 도메인 없이!
  → 인스턴스: orcl1 (rac1), orcl2 (rac2)
CDB: orcl  /  PDB: orclpdb1
```

- RAC에서 **데이터베이스는 하나, 인스턴스는 노드 수만큼**. SID Prefix + 노드 번호 = 인스턴스명.
- DBCA 제목의 "Create 'orcl1' database"는 현재 노드 기준 인스턴스명이 보이는 것일 뿐, DB 이름은 orcl.
- CDB/PDB: 19c 표준 아키텍처. CDB(컨테이너)가 인프라를 담당하고 PDB(플러거블)가 실제 업무 데이터를 담는다.

## 3-7. grid vs oracle 유저와 그룹 (역할 분리)

| | grid | oracle |
|---|------|--------|
| 담당 | Grid Infrastructure + ASM | Database |
| 주 그룹 | oinstall | oinstall |
| 핵심 보조 그룹 | asmadmin(SYSASM), asmdba, dba | dba(SYSDBA), oper, **asmdba** ⭐ |

**oracle에 asmdba가 없으면** DB가 ASM 디스크그룹에 접근할 수 없어 DBCA/DB 기동에서 스토리지 관련 에러가 난다. SSH 신뢰 관계도 grid와 oracle **각각 별도로** 구성해야 한다.

## 3-8. orainstRoot.sh vs root.sh — 왜 root로 실행하나

- **orainstRoot.sh:** 인벤토리(/u01/app/oraInventory) 권한 설정. 노드당 최초 1회.
- **root.sh (Grid):** 진짜 핵심 — OS 레벨 작업(init/systemd 서비스 등록, /etc/oracle 생성, OCR/Voting Disk 초기화, 전체 스택 첫 기동)이라 root 권한 필수.
- **순서 규칙:** rac1에서 완전히 끝난 뒤(CLSRSC-325) rac2 실행. 첫 노드가 클러스터를 "창설"하고 이후 노드는 "합류"하기 때문. 동시 실행하면 둘 다 창설을 시도해 깨진다.

## 3-9. OCR과 Voting Disk

- **OCR(Oracle Cluster Registry):** 클러스터 구성 정보 저장소 (리소스 정의, 노드 정보). CRSD가 읽는다.
- **Voting Disk:** 노드 생존 투표 기록. CSSD가 heartbeat와 함께 사용해 split-brain을 방지.
- 이 랩에서는 둘 다 **CRS 디스크그룹(sdc1)**에 저장. 그래서 CRS 디스크그룹이 안 올라오면 CSSD/CRSD가 못 뜬다 — 스택 장애 시 디스크그룹 상태부터 보는 이유.

## 3-10. (참고) 업그레이드/패치 로드맵 — 이전 학습 내용 요약

- 19c RU는 **누적(cumulative)** — 19.3에서 최신 RU로 바로 적용 가능. GI/RAC 패치는 `opatchauto`, OPatch(p6880880)는 **릴리스별**로 받아야 함(21c용은 19c에 사용 불가).
- 19c → 23ai/26ai는 **AutoUpgrade**가 유일 지원 경로. GI는 먼저 상위 버전으로 업그레이드.
- 23ai GI/DB 바이너리는 edelivery.oracle.com (V1043786-01 / V1043785-01), OL8에서는 `_exadata_feature_on=true` 필요.
- RU 다운로드에는 MOS 계정 필요. 연습 환경: Mike Dietrich HOL OVA, Tim Hall Vagrant RAC.

---

# 제4부 — 일일 점검 명령

```bash
# ===== 매일 아침 5종 =====
crsctl check crs                          # 4줄 모두 online
crsctl stat res -t                        # DB/리스너/VIP/SCAN 전부 ONLINE
olsnodes -n -s                            # 양 노드 Active
srvctl status database -d orcl            # 양 인스턴스 running
asmcmd lsdg                               # CRS/DATA/FRA MOUNTED + 여유 공간

# ===== 조금 더 깊이 =====
crsctl stat res -t -init                  # 하부 스택 (장애 시 여기부터)
crsctl check ctss                         # 시간 동기화 모드
crsctl query css votedisk                 # Voting Disk
ocrcheck                                  # OCR 상태 (root)
oifcfg getif                              # 네트워크 인터페이스 등록 상태
srvctl config database -d orcl            # DB 등록 구성
df -h /boot /u01 /                        # ⭐ /boot 포함 디스크 점검 (실전 장애 원인!)
ip addr show enp0s8                       # ⭐ 인터커넥트 IP 존재 확인 (실전 장애 원인!)

# ===== SQL 레벨 =====
# sqlplus / as sysdba
#   SELECT inst_id, instance_name, status FROM gv$instance;
#   SELECT name, open_mode FROM v$pdbs;

# ===== 로그 위치 =====
# Clusterware alert: $ORACLE_BASE(grid)/diag/crs/<node>/crs/trace/alert.log
# 찾기: find /u01 -name "alert*.log" -path "*crs*"
# root.sh 로그: find /u01 -name "rootcrs*log"
```

---

## 부록 — 최종 상태 기록란

> 아래 명령 결과를 캡처해 붙여넣으면 이 매뉴얼의 "검증된 최종 상태"가 완성됩니다.

```bash
crsctl query crs activeversion
crsctl stat res -t
srvctl config database
asmcmd lsdg
sqlplus -V
```

*(결과 붙여넣기 자리)*
