# 계정과 권한 점검 체크리스트

- **실습 환경**: Ubuntu 22.04.5 LTS (Docker 컨테이너 `codyssey-linux`)
- **작업 일반 계정**: `csj` (`uid=1000`, `sudo` 그룹 소속)
- **실습 기준 경로**: `/srv/practice`

---

## 1. 계정과 권한 점검 체크리스트 (요약표)

> 모든 점검은 일반 계정(`csj`)에서 수행하였으며, 공유 디렉토리 접근 확인은 `devuser`로 전환하여 검증했습니다.

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 실습 디렉토리 소유자 및 권한 | `ls -ld /srv/practice` | `drwxr-xr-x 1 csj csj 88 Dec 29 09:44 /srv/practice` (`755`, 소유자 `csj:csj`) |
| 일반 작업 계정 소속 확인 | `id csj` | `uid=1000(csj) gid=1000(csj) groups=1000(csj),27(sudo)` |
| 팀 소속 계정(`devuser`) 생성 및 그룹 확인 | `id devuser` | `uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)` |
| 비소속 계정(`guestuser`) 생성 및 그룹 확인 | `id guestuser` | `uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)` |
| 계정 전환 주체 확인 | `sudo -i -u devuser whoami` / `sudo -i -u guestuser whoami` | 각각 `devuser`, `guestuser` 출력 (실행 주체 전환 확인) |
| 읽기 전용 파일(`444`) 권한 확인 | `stat -c "%a %A %U:%G %n" /srv/practice/readonly.txt` | `444 -r--r--r-- csj:csj /srv/practice/readonly.txt` |
| 읽기 전용 파일 삭제 시도 1 (상위 디렉토리 `755`) | `rm -f /srv/practice/readonly.txt && ls -l /srv/practice/readonly.txt` | 삭제 성공 (`ls: cannot access '/srv/practice/readonly.txt': No such file or directory`) |
| 읽기 전용 파일 삭제 시도 2 (상위 디렉토리 `555`) | `chmod 555 /srv/practice && rm -f /srv/practice/readonly.txt` | 삭제 거부 (`rm: cannot remove '/srv/practice/readonly.txt': Permission denied`), 파일 유지됨 |
| 공유 디렉토리 권한 및 SGID 확인 | `ls -ld /srv/practice/shared` | `drwxrws--- 1 csj devteam 16 Dec 29 09:44 /srv/practice/shared` (`2770`, 소유자 `csj`, 그룹 `devteam`) |
| 공유 디렉토리 접근 (`devuser`, 그룹 내) | `sudo -u devuser bash -c "echo 'hello from devteam' > /srv/practice/shared/memo.txt && cat /srv/practice/shared/memo.txt && ls -l /srv/practice/shared"` | 쓰기·읽기·목록 조회 모두 성공 (`-rw-rw-r-- 1 devuser devteam 19 ... memo.txt`) |
| 공유 디렉토리 접근 (`guestuser`, 그룹 외) | `sudo -u guestuser cat /srv/practice/shared/memo.txt` / `sudo -u guestuser touch /srv/practice/shared/guest.txt` | 읽기·쓰기 모두 거부 (`Permission denied`), `devuser`로 `ls -l` 시 파일 미생성 확인 |
| 실행 스크립트 및 기타 실습 대상 상태 | `ls -l /srv/practice` | `locked_dir`(`755`), `readonly.txt`(`444`), `run.sh`(`750`), `secret.txt`(`644`), `shared`(`2770`) 모두 정상 복구 |
| 프로세스 실행 계정 비교 (`csj` vs `sudo`) | `ps -eo user:20,pid,comm \| grep '[s]leep'` | 일반 실행 `csj (PID 407)`과 `sudo` 실행 `root (PID 410)`이 서로 다른 실행 계정으로 표시됨 |
| 일반 계정으로 `root` 프로세스 종료 시도 | `kill 410` | 거부 (`bash: line 30: kill: (410) - Operation not permitted`) |

---

## 2. 계정과 그룹 생성 및 소속 확인

### 실습 디렉토리 준비 및 계정/그룹 생성 명령어

```bash
$ whoami
csj
$ sudo mkdir -p /srv/practice
$ sudo chown csj:csj /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 1 csj csj 0 Dec 29 09:42 /srv/practice

$ sudo groupadd devteam
$ sudo useradd -m -s /bin/bash -G devteam devuser
$ sudo useradd -m -s /bin/bash guestuser
```

### 사용자별 그룹 소속(`id`) 및 계정 전환(`whoami`) 출력

```bash
$ id csj
uid=1000(csj) gid=1000(csj) groups=1000(csj),27(sudo)

$ id devuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)

$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)

$ sudo -i -u devuser whoami
devuser

$ sudo -i -u guestuser whoami
guestuser
```

- `devuser`는 기본 그룹 `devuser(1002)` 외에 추가 그룹으로 `devteam(1001)`에 소속되어 있다.
- `guestuser`는 기본 그룹 `guestuser(1003)`에만 속하며 `devteam`에는 속하지 않는다.

---

## 3. 파일과 디렉토리의 `rwx` 권한 대응표

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 파일 내용 읽기 (`cat /srv/practice/readonly.txt`, `cat /srv/practice/secret.txt`). 소유자 `r`을 끈 `044`에서는 읽기가 거부됨 | 파일 내용 수정·덮어쓰기 (`echo >>`). `444`에서는 내용 수정이 거부되었고, `644`로 복구 시 쓰기 가능 | 파일 직접 실행 (`./run.sh`). `x`가 빠진 `650`에서는 실행 거부(종료 코드 `126`), `750`에서는 정상 실행(종료 코드 `0`) | `444` (`r--r--r--`, 읽기 전용), `644` (`rw-r--r--`), `750` (`rwxr-x---`), `044` (`---r--r--`) |
| 디렉토리 | 디렉토리 내부 항목 이름 목록 조회 (`ls /srv/practice`). `shared`(`2770`)에서 `r`이 없는 기타 계정은 목록 조회 거부됨 | 디렉토리 내부 항목 생성(`touch`)·삭제(`rm`)·이름 변경. `555`로 `w`를 제거하자 내부의 `444` 파일 삭제가 거부됨 | 디렉토리 진입(`cd`) 및 내부 파일 경로 탐색·메타데이터 접근. `644`로 `x`를 제거하자 `cd`와 내부 파일 `cat`이 거부됨 | `555` (`r-xr-xr-x`, 쓰기 제거), `644` (`rw-r--r--`, 진입 제거), `755` (`rwxr-xr-x`), `2770` (`rwxrws---`, SGID 공유) |

### 숫자 표기 확인 출력 (`stat`)

```bash
$ stat -c "%a %A %U:%G %n" /srv/practice /srv/practice/readonly.txt /srv/practice/secret.txt /srv/practice/run.sh /srv/practice/locked_dir /srv/practice/shared /srv/practice/shared/memo.txt
755 drwxr-xr-x csj:csj /srv/practice
444 -r--r--r-- csj:csj /srv/practice/readonly.txt
644 -rw-r--r-- csj:csj /srv/practice/secret.txt
750 -rwxr-x--- csj:csj /srv/practice/run.sh
755 drwxr-xr-x csj:csj /srv/practice/locked_dir
2770 drwxrws--- csj:devteam /srv/practice/shared
664 -rw-rw-r-- devuser:devteam /srv/practice/shared/memo.txt
```

---

## 4. 읽기 전용 파일(`444`) 두 차례 삭제 실험 및 원인 분석

### 실험 결과 비교표

| 시도 | 결과 |
|---|---|
| 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | 파일 권한이 `444`(`-r--r--r--`)였지만 상위 디렉토리 `/srv/practice`가 `755`(`drwxr-xr-x`)여서 일반 계정 `csj`로 `rm -f /srv/practice/readonly.txt`가 종료 코드 `0`으로 성공했고, `ls -l /srv/practice/readonly.txt` 실행 시 `ls: cannot access '/srv/practice/readonly.txt': No such file or directory`가 출력되어 파일이 완전히 삭제되었음을 확인했다. |
| 같은 이름의 읽기 전용 파일을 다시 만들고, 그 파일이 들어 있는 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | `/srv/practice` 권한을 `555`(`dr-xr-xr-x`)로 변경한 뒤 `rm -f /srv/practice/readonly.txt`를 실행하자 `rm: cannot remove '/srv/practice/readonly.txt': Permission denied`가 출력되며 삭제가 거부되었고, `ls -l /srv/practice/readonly.txt`에서 `-r--r--r-- 1 csj csj 24 Dec 29 09:42 /srv/practice/readonly.txt`가 그대로 남아 있음을 확인했다. |

### 실행 명령어 및 표준 출력 원문

```bash
$ echo "do not delete this file" > /srv/practice/readonly.txt
$ chmod 444 /srv/practice/readonly.txt
$ ls -ld /srv/practice
drwxr-xr-x 1 csj csj 24 Dec 29 09:42 /srv/practice
$ ls -l /srv/practice/readonly.txt
-r--r--r-- 1 csj csj 24 Dec 29 09:42 /srv/practice/readonly.txt

# 시도 1: 상위 디렉토리 쓰기 권한(755)이 있는 상태에서 삭제
$ rm -f /srv/practice/readonly.txt
$ echo "exit=$?"
exit=0
$ ls -l /srv/practice/readonly.txt
ls: cannot access '/srv/practice/readonly.txt': No such file or directory

# 시도 2: 같은 444 파일 재생성 후 상위 디렉토리 쓰기 권한 제거(555)하고 삭제 시도
$ echo "do not delete this file" > /srv/practice/readonly.txt
$ chmod 444 /srv/practice/readonly.txt
$ chmod 555 /srv/practice
$ ls -ld /srv/practice
dr-xr-xr-x 1 csj csj 24 Dec 29 09:42 /srv/practice
$ ls -l /srv/practice/readonly.txt
-r--r--r-- 1 csj csj 24 Dec 29 09:42 /srv/practice/readonly.txt
$ rm -f /srv/practice/readonly.txt
rm: cannot remove '/srv/practice/readonly.txt': Permission denied
$ ls -l /srv/practice/readonly.txt
-r--r--r-- 1 csj csj 24 Dec 29 09:42 /srv/practice/readonly.txt

# 참고: 444 파일 자체의 내용 수정은 파일 권한에 의해 거부됨
$ cat /srv/practice/readonly.txt
do not delete this file
$ echo test >> /srv/practice/readonly.txt
bash: line 1: /srv/practice/readonly.txt: Permission denied

# 상위 디렉토리 쓰기 권한 복구
$ chmod 755 /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 1 csj csj 24 Dec 29 09:42 /srv/practice
```

### 두 시도의 결과가 달랐던 이유

1. **파일 삭제를 결정하는 권한은 파일 자체가 아니라 상위 디렉토리의 권한이다.**
   리눅스 파일 시스템에서 파일의 권한(`444`)은 그 **파일의 내용**을 읽고 수정하는 작업을 통제한다. 반면 파일을 삭제(`unlink`)하는 작업은 파일 내용을 고치는 것이 아니라, **상위 디렉토리가 들고 있는 "파일 이름 → inode" 목록(디렉토리 엔트리)에서 항목 하나를 지우는 작업**이다. 즉 디렉토리의 내용을 수정하는 행위이므로 **상위 디렉토리의 쓰기(`w`) 및 실행(`x`) 권한**이 필요하다.
2. **첫 번째 시도에서 삭제된 이유**: `readonly.txt` 자체는 `444`로 쓰기 권한이 없었지만, 상위 디렉토리 `/srv/practice`의 권한이 `755`(`drwxr-xr-x`)이고 소유자가 `csj`였기 때문에 소유자 `w`와 `x` 권한으로 디렉토리 엔트리를 제거할 수 있었다.
3. **두 번째 시도에서 거부된 이유**: 파일 자체의 이름과 권한(`444`)은 완전히 동일했지만, 상위 디렉토리 `/srv/practice`에서 쓰기 권한을 제거해 `555`(`dr-xr-xr-x`)로 만들자 디렉토리 엔트리를 수정할 수 없게 되어 커널이 `Permission denied`를 반환했다.
4. **일반 계정으로 실험해야 하는 이유**: `root` 계정은 일반 파일/디렉토리의 DAC 권한 검사를 우회(`CAP_DAC_OVERRIDE`)하므로 `555` 디렉토리에서도 파일을 삭제해 버려 두 시도의 차이를 관찰할 수 없다.

---

## 5. 공유 디렉토리 그룹 경계 확인 (`/srv/practice/shared`)

### 디렉토리 구성 및 권한 설정

```bash
$ mkdir -p /srv/practice/shared
$ sudo chgrp devteam /srv/practice/shared
$ sudo chmod 2770 /srv/practice/shared
$ ls -ld /srv/practice/shared
drwxrws--- 1 csj devteam 0 Dec 29 09:44 /srv/practice/shared
```

> **참고**: `csj`는 `devteam` 그룹 소속이 아니므로 일반 `chmod 2770`에서는 보안상 SGID 비트가 무시된다. `sudo chmod 2770`으로 SGID(`s`)를 설정해, 공유 디렉토리 안에 생성되는 새 파일이 자동으로 `devteam` 그룹 소유가 되도록 구성했다.

### 그룹 소속 계정(`devuser`) 접근 성공 출력

```bash
$ sudo -u devuser bash -c 'echo "hello from devteam" > /srv/practice/shared/memo.txt && cat /srv/practice/shared/memo.txt && ls -l /srv/practice/shared'
hello from devteam
total 4
-rw-rw-r-- 1 devuser devteam 19 Dec 29 09:44 memo.txt
```

### 그룹 비소속 계정(`guestuser`) 접근 거부 출력 및 미생성 재확인

```bash
$ sudo -u guestuser cat /srv/practice/shared/memo.txt
cat: /srv/practice/shared/memo.txt: Permission denied

$ sudo -u guestuser touch /srv/practice/shared/guest.txt
touch: cannot touch '/srv/practice/shared/guest.txt': Permission denied

$ sudo -u guestuser ls -l /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied

$ sudo -u devuser ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 19 Dec 29 09:44 memo.txt
```

### 소유자·그룹·기타 세 자리 중 허용과 거부를 만드는 자리

`/srv/practice/shared`의 권한은 `drwxrws---`(`2770`), 소유자는 `csj`, 그룹은 `devteam`이다.

- **소유자 자리 (`rwx`)**: `csj` 계정이 일치하여 읽기·쓰기·진입이 허용된다.
- **그룹 자리 (`rws`)**: `devuser`는 소유자가 아니므로 그룹을 검사하고, 보조 그룹에 `devteam`이 포함되어 있어 그룹 자리(`rwx`)로 읽기·쓰기·진입이 허용된다.
- **기타(other) 자리 (`---`)**: `guestuser`는 소유자도 아니고 `devteam` 소속도 아니므로 **세 번째 자리인 기타(`---`)**가 적용된다. `r`, `w`, `x`가 모두 꺼져 있어 목록 조회·파일 읽기·파일 생성·진입이 전부 거부된다.

---

## 6. 프로세스 실행 계정 확인 및 `sudo` 사용 범위

### 일반 계정 vs `sudo` 실행 프로세스 비교 및 `kill` 거부 출력

```bash
$ sleep 300 &
$ sudo sleep 300 &
$ ps -eo user:20,pid,comm | grep '[s]leep'
root                       1 sleep
csj                      407 sleep
root                     410 sleep

$ kill 410
bash: line 30: kill: (410) - Operation not permitted
```

> PID `1`은 컨테이너를 유지하기 위해 실행 중인 메인 프로세스(`sleep infinity`)이며, 실습에서 실행한 프로세스는 일반 계정 `csj`의 `PID 407`과 `sudo`로 실행한 `root` 소유의 `PID 410`이다. 확인을 마친 뒤 `kill 407`, `sudo kill 410`으로 실습용 프로세스를 정리했다.

### 실행 계정을 확인해야 하는 이유와 `sudo` 사용 범위

1. **실행 계정을 확인해야 하는 이유**: 리눅스에서 모든 프로세스는 자신을 실행한 계정의 권한(UID/GID)으로 파일·디렉토리·네트워크 자원·시그널을 다룬다. 같은 `sleep` 명령이라도 `csj`로 실행한 프로세스(`PID 407`)는 `csj`의 권한 범위에 머물지만, `sudo`로 실행한 프로세스(`PID 410`)는 `root` 권한을 갖는다. 따라서 서비스 장애나 파일 접근 오류가 발생했을 때 프로세스가 어느 계정으로 떠 있는지(`ps -eo user:20,pid,comm`) 확인해야 접근 가능 범위와 권한 부족 여부를 정확히 판단할 수 있다.
2. **일반 계정으로 `root` 프로세스를 `kill`하지 못하는 이유**: `csj`는 `root` 소유의 프로세스(`PID 410`)에 시그널을 보낼 권한이 없으므로 커널이 `Operation not permitted`로 차단한다.
3. **`sudo` 사용 범위 (최소 권한 원칙)**: 일상적인 파일 생성, 코드 실행, 권한 테스트는 반드시 일반 계정으로 수행해야 한다. `sudo`는 `/srv/practice` 생성, 소유권/그룹 변경(`chown`, `chgrp`), 사용자·그룹 관리(`useradd`, `groupadd`), 시스템 패키지 설치처럼 관리자 권한이 꼭 필요한 단일 작업에만 제한적으로 사용해야 실수로 인한 시스템 손상과 과도한 권한 부여를 막을 수 있다.
