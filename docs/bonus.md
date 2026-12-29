# 보너스 과제: 계정별 접근 범위 비교

요구사항 1과 3에서 생성한 계정(`csj`, `devuser`, `guestuser`)과 디렉토리(`/srv/practice`, `/srv/practice/shared`)를 그대로 사용하여, 각 계정으로 **목록 읽기(`ls`)**, **파일 만들기(`touch`)**, **진입(`cd`)**을 시도한 결과를 정리했다.

---

## 1. 대상 디렉토리 권한 상태

```bash
$ ls -ld /srv/practice /srv/practice/shared
drwxr-xr-x 1 csj csj     88 Dec 29 09:44 /srv/practice
drwxrws--- 1 csj devteam 16 Dec 29 09:44 /srv/practice/shared
```

- `/srv/practice`: `755` (`drwxr-xr-x`), 소유자 `csj`, 그룹 `csj`
- `/srv/practice/shared`: `2770` (`drwxrws---`), 소유자 `csj`, 그룹 `devteam`
- 계정별 소속:
  - `csj`: `groups=csj, sudo`
  - `devuser`: `groups=devuser, devteam`
  - `guestuser`: `groups=guestuser`

---

## 2. 계정별 접근 범위 비교표

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 (`csj`) | `/srv/practice` | 됨 | 됨 | 됨 |
| 자기 계정 (`csj`) | `/srv/practice/shared` | 됨 | 됨 | 됨 |
| `devuser` | `/srv/practice` | 됨 | `touch: cannot touch '/srv/practice/test.txt': Permission denied` | 됨 |
| `devuser` | `/srv/practice/shared` | 됨 | 됨 | 됨 |
| `guestuser` | `/srv/practice` | 됨 | `touch: cannot touch '/srv/practice/test.txt': Permission denied` | 됨 |
| `guestuser` | `/srv/practice/shared` | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/test.txt': Permission denied` | `bash: line 1: cd: /srv/practice/shared: Permission denied` |

---

## 3. 실제 확인 명령어 및 표준 출력 원문

### 3.1 계정별 전체 동작 검증 로그

```bash
=== 보너스 과제: 계정별 접근 범위 테스트 ===
--- ACCOUNT=csj DIR=/srv/practice ---
[목록 읽기] 됨
[파일 만들기] 됨
[진입] 됨
--- ACCOUNT=csj DIR=/srv/practice/shared ---
[목록 읽기] 됨
[파일 만들기] 됨
[진입] 됨
--- ACCOUNT=devuser DIR=/srv/practice ---
[목록 읽기] 됨
[파일 만들기] touch: cannot touch '/srv/practice/.bonus_test_devuser': Permission denied
[진입] 됨
--- ACCOUNT=devuser DIR=/srv/practice/shared ---
[목록 읽기] 됨
[파일 만들기] 됨
[진입] 됨
--- ACCOUNT=guestuser DIR=/srv/practice ---
[목록 읽기] 됨
[파일 만들기] touch: cannot touch '/srv/practice/.bonus_test_guestuser': Permission denied
[진입] 됨
--- ACCOUNT=guestuser DIR=/srv/practice/shared ---
[목록 읽기] ls: cannot open directory '/srv/practice/shared': Permission denied
[파일 만들기] touch: cannot touch '/srv/practice/shared/.bonus_test_guestuser': Permission denied
[진입] bash: line 1: cd: /srv/practice/shared: Permission denied
```

### 3.2 거부 케이스 개별 명령어 및 원문

```bash
$ sudo -u devuser touch /srv/practice/test.txt
touch: cannot touch '/srv/practice/test.txt': Permission denied

$ sudo -u guestuser touch /srv/practice/test.txt
touch: cannot touch '/srv/practice/test.txt': Permission denied

$ sudo -u guestuser ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied

$ sudo -u guestuser touch /srv/practice/shared/test.txt
touch: cannot touch '/srv/practice/shared/test.txt': Permission denied

$ sudo -u guestuser bash -c "cd /srv/practice/shared"
bash: line 1: cd: /srv/practice/shared: Permission denied
```

---

## 4. 접근 범위 차이 분석

1. **`/srv/practice` (`755`, `csj:csj`)**
   - `csj`는 소유자 자리(`rwx`)가 적용되어 목록 읽기·파일 만들기·진입이 모두 허용된다.
   - `devuser`와 `guestuser`는 모두 소유자도 `csj` 그룹도 아니므로 기타 자리(`r-x`)가 적용된다. 따라서 목록 읽기(`r`)와 진입(`x`)은 허용되지만 쓰기(`w`)가 없어 파일 만들기가 거부된다. 상위 디렉토리 `/srv/practice`에 `x`가 열려 있기 때문에 `devuser`가 하위 경로 `/srv/practice/shared`로 통과해 들어갈 수 있다.
2. **`/srv/practice/shared` (`2770`, `csj:devteam`)**
   - `csj`는 소유자 자리(`rwx`)로 모든 동작이 허용된다.
   - `devuser`는 소유자는 아니지만 `devteam` 그룹 소속이므로 그룹 자리(`rws`)가 적용되어 목록 읽기·파일 만들기·진입이 모두 허용된다.
   - `guestuser`는 기타 자리(`---`)가 적용되어 `r`, `w`, `x`가 모두 없으므로 목록 읽기·파일 만들기·진입이 전부 `Permission denied`로 차단된다.
