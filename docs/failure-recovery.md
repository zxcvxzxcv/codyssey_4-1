# 권한 관련 실패 3종의 재현과 복구 기록

- **실습 환경**: Ubuntu 22.04.5 LTS (Docker 컨테이너 `codyssey-linux`)
- **수행 계정**: 일반 계정 `csj` (`uid=1000`, `root`/`sudo` 없이 권한 거부 재현)
- **실습 범위**: `/srv/practice` 디렉토리 내부

---

## 1. 실패 3종 요약 비교

| 구분 | 대상 경로 | 재현 권한 | 출력된 오류 메시지 원문 | 종료 코드 | 핵심 원인 확인 명령어 | 복구 명령어 |
|---|---|---|---|---|---|---|
| 읽기 거부 | `/srv/practice/secret.txt` | `044` (`----r--r--`) | `cat: /srv/practice/secret.txt: Permission denied` | `1` | `ls -l /srv/practice/secret.txt`, `id` | `chmod 644 /srv/practice/secret.txt` |
| 실행 거부 | `/srv/practice/run.sh` | `650` (`-rw-r-x---`) | `bash: line 1: ./run.sh: Permission denied` | `126` | `ls -l /srv/practice/run.sh`, `echo $?` | `chmod u+x /srv/practice/run.sh` |
| 디렉토리 진입 거부 | `/srv/practice/locked_dir` | `644` (`drw-r--r--`) | `bash: line 1: cd: /srv/practice/locked_dir: Permission denied` | `1` | `ls -ld /srv/practice/locked_dir` | `chmod 755 /srv/practice/locked_dir` |

---

## 2. 실패 1: 읽기 거부 재현과 복구 (`/srv/practice/secret.txt`)

### 2.1 재현 및 오류 메시지 원문

소유자(`csj`)의 권한만 모두 제거하고 그룹·기타에는 읽기 권한(`r`)을 남겨 둔 `044` 상태로 만들어 읽기 거부를 재현했다.

```bash
$ echo "confidential project note" > /srv/practice/secret.txt
$ chmod 044 /srv/practice/secret.txt
$ ls -l /srv/practice/secret.txt
----r--r-- 1 csj csj 26 Dec 29 09:43 /srv/practice/secret.txt

$ id
uid=1000(csj) gid=1000(csj) groups=1000(csj),27(sudo)

$ cat /srv/practice/secret.txt
cat: /srv/practice/secret.txt: Permission denied
```

### 2.2 원인 분석

- `ls -l` 결과 파일 유형이 일반 파일(`-`)이고 소유자가 `csj`이며, 권한 문자열은 `----r--r--`이다.
- 그룹과 기타 자리에는 `r--`가 켜져 있지만, **리눅스 권한 검사는 소유자 → 그룹 → 기타 순서에서 처음 일치하는 부류 하나만 적용하고 즉시 종료된다.**
- 현재 실행 계정 `csj`가 파일 소유자와 일치하므로 소유자 자리(`---`)에서 판정이 끝나며, `r` 비트가 없어 읽기가 거부되었다.

### 2.3 복구 명령어 및 확인

```bash
$ chmod 644 /srv/practice/secret.txt
$ ls -l /srv/practice/secret.txt
-rw-r--r-- 1 csj csj 26 Dec 29 09:43 /srv/practice/secret.txt

$ cat /srv/practice/secret.txt
confidential project note
```

---

## 3. 실패 2: 실행 거부 재현과 복구 (`/srv/practice/run.sh`)

### 3.1 스크립트 작성 및 정상 실행 확인

자기 계정 이름을 출력하는 2줄짜리 셸 스크립트를 작성하고, 먼저 실행 권한(`750`)을 부여해 정상 동작과 종료 코드 `0`을 확인했다.

```bash
$ printf "#!/bin/bash\nwhoami\n" > /srv/practice/run.sh
$ wc -l /srv/practice/run.sh
2 /srv/practice/run.sh
$ cat /srv/practice/run.sh
#!/bin/bash
whoami

$ chmod 750 /srv/practice/run.sh
$ ls -l /srv/practice/run.sh
-rwxr-x--- 1 csj csj 19 Dec 29 09:43 /srv/practice/run.sh

$ cd /srv/practice && ./run.sh
csj
$ echo "exit=$?"
exit=0
```

### 3.2 실행 권한 제거 후 재현 및 오류 메시지 원문

소유자의 실행 권한(`u-x`)을 제거한 뒤 직접 실행하여 오류 메시지와 종료 코드를 확인했다.

```bash
$ chmod u-x /srv/practice/run.sh
$ ls -l /srv/practice/run.sh
-rw-r-x--- 1 csj csj 19 Dec 29 09:43 /srv/practice/run.sh

$ cd /srv/practice && ./run.sh
bash: line 1: ./run.sh: Permission denied
$ echo "exit=$?"
exit=126
```

### 3.3 원인 분석

- `ls -l`에서 일반 파일(`-`)의 소유자 자리가 `rw-`로, **실행 비트(`x`)가 빠져 있다.**
- 그룹 자리에 `r-x`가 남아 있더라도 소유자 `csj`는 소유자 자리(`rw-`)에서 먼저 매칭되어 검사가 끝나므로 실행이 거부된다.
- 셸에서 직접 실행했을 때 종료 코드가 **`126`**으로 반환되는 것은 "명령 파일은 찾았지만 실행 권한이 없어 실행할 수 없음(Command invoked cannot execute)"을 뜻한다. (참고: `sudo -u <계정>`으로 실행하면 `sudo` 자체의 오류로 종료 코드 `1`과 `command not found`가 나올 수 있으므로, 실행 거부 확인은 본인 셸이나 전환된 셸에서 직접 실행하는 것이 정확하다.)

### 3.4 복구 명령어 및 확인

```bash
$ chmod u+x /srv/practice/run.sh
$ ls -l /srv/practice/run.sh
-rwxr-x--- 1 csj csj 19 Dec 29 09:43 /srv/practice/run.sh

$ cd /srv/practice && ./run.sh
csj
$ echo "exit=$?"
exit=0
```

---

## 4. 실패 3: 디렉토리 진입 거부 재현과 복구 (`/srv/practice/locked_dir`)

### 4.1 재현 및 오류 메시지 원문

디렉토리의 읽기(`r`)와 쓰기(`w`) 권한은 남기고 실행(`x`) 권한만 제거(`644`)한 뒤 `cd`와 내부 파일 접근을 시도했다.

```bash
$ mkdir -p /srv/practice/locked_dir
$ echo "inside locked_dir" > /srv/practice/locked_dir/info.txt
$ chmod 644 /srv/practice/locked_dir
$ ls -ld /srv/practice/locked_dir
drw-r--r-- 1 csj csj 16 Dec 29 09:43 /srv/practice/locked_dir

$ cd /srv/practice/locked_dir
bash: line 1: cd: /srv/practice/locked_dir: Permission denied

$ cat /srv/practice/locked_dir/info.txt
cat: /srv/practice/locked_dir/info.txt: Permission denied
```

### 4.2 원인 분석

- `ls -ld` 결과 첫 글자가 `d`(디렉토리)이며 소유자 자리가 `rw-`로 **디렉토리 실행(`x`) 비트가 빠져 있다.**
- 디렉토리에서 `x` 권한은 작업 디렉토리 이동(`cd`)과 경로를 통과해 내부 파일의 inode에 접근하는(search/traverse) 권한이다.
- 따라서 `r` 권한이 남아 있더라도 `x` 권한이 없으면 디렉토리 진입(`cd`)은 물론, 내부 파일 `info.txt` 자체에 읽기 권한이 있어도 경로를 통과할 수 없어 `Permission denied`가 발생한다.

### 4.3 복구 명령어 및 확인

```bash
$ chmod 755 /srv/practice/locked_dir
$ ls -ld /srv/practice/locked_dir
drwxr-xr-x 1 csj csj 16 Dec 29 09:43 /srv/practice/locked_dir

$ cd /srv/practice/locked_dir && pwd && cat info.txt
/srv/practice/locked_dir
inside locked_dir
```

---

## 5. 같은 오류 메시지(`Permission denied`)의 원인을 구분하는 점검 절차

읽기 거부, 실행 거부, 디렉토리 진입 거부(그리고 파일 삭제 거부) 모두 화면에는 동일한 **`Permission denied`** 문구가 출력된다. 오류 문구만으로는 어느 비트가 부족한지 알 수 없으므로 아래 순서와 확인 명령어로 원인을 구분한다.

### 1단계: 현재 명령을 실행하는 주체 확인
```bash
whoami
id
```
- 현재 계정의 사용자명(UID)과 소속 그룹 목록(GID, 추가 그룹)을 확인한다.

### 2단계: 대상의 파일 유형과 권한 비트 확인
```bash
ls -ld <대상경로>
stat -c "%a %A %U:%G %n" <대상경로>
```
- 디렉토리 자체가 대상일 때는 반드시 `-d` 옵션을 붙여 디렉토리 자체의 메타데이터를 확인한다.
- 맨 앞 한 글자로 **일반 파일(`-`)인지 디렉토리(`d`)인지** 먼저 구분한다.

### 3단계: 소유자 → 그룹 → 기타 순서로 처음 일치하는 부류 1개 판별
- `id` 결과와 `ls -ld`의 소유자·그룹을 대조한다.
  1. 현재 계정 == 파일 소유자 → **소유자 자리(2~4번째 문자)**만 검사하고 종료
  2. 소유자가 아니고, 현재 계정의 그룹 목록에 파일 그룹 포함 → **그룹 자리(5~7번째 문자)**만 검사하고 종료
  3. 둘 다 아니면 → **기타 자리(8~10번째 문자)**만 검사하고 종료
- 이번 실습의 `secret.txt`(`----r--r--`)와 `run.sh`(`-rw-r-x---`)처럼 뒤쪽 자리에 권한이 켜져 있어도 앞선 소유자 부류에서 검사가 끝나므로 반드시 "처음 일치하는 부류"만 봐야 한다.

### 4단계: 실패한 동작과 부족한 비트 및 종료 코드 대조
- **파일 읽기 실패 (`cat`, `less` 등)**: 대상이 `-`이고 해당 부류에 `r`이 없음 → `chmod u+r` 등으로 복구. (단, 경로 중간 디렉토리에 `x`가 없어 실패한 경우도 있으므로 상위 디렉토리도 `ls -ld`로 점검)
- **파일 실행 실패 (`./run.sh`)**: `echo $?`가 **`126`**이고, 대상이 `-`이며 해당 부류에 `x`가 없음 → `chmod u+x` 등으로 복구.
- **디렉토리 진입/내부 경로 접근 실패 (`cd`, 내부 파일 접근)**: 대상이 `d`이고 해당 부류에 `x`가 없음 → `chmod u+x` 또는 `chmod 755`로 복구.
- **파일 생성/삭제 실패 (`touch`, `rm`)**: 파일 자체가 아니라 **상위 디렉토리**를 `ls -ld <상위디렉토리>`로 확인해 `w`와 `x` 비트가 있는지 점검한다.
