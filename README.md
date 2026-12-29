# Linux 권한 관리 및 접근 통제 실습 (아무나 내 문서를 삭제하지 못하게 하기)

리눅스 환경에서 사용자·그룹 생성, 파일과 디렉토리의 `rwx` 권한 차이, 읽기 전용 파일 삭제 메커니즘, 그룹 기반 공유 디렉토리 경계, 권한 거부 3종 재현 및 복구, 프로세스 실행 계정과 `sudo` 사용 범위를 직접 실험하고 기록한 저장소입니다.

## 실습 환경

- **OS**: Ubuntu 22.04.5 LTS (Docker 컨테이너 `codyssey-linux`, `--cap-add NET_ADMIN`, 포트 매핑 `20022:22`, `15034:15034`)
- **기본 일반 계정**: `csj` (`sudo` 그룹 소속)
- **생성한 계정 및 그룹**:
  - 그룹: `devteam`
  - 계정: `devuser` (`devteam` 소속), `guestuser` (`devteam` 미소속)
- **실습 경로**: `/srv/practice`, `/srv/practice/shared`

## 폴더 구조

```text
.
├── docs/
│   ├── checklist.md         # 산출물 1: 계정과 권한 점검 체크리스트 1장
│   ├── failure-recovery.md  # 산출물 2: 권한 관련 실패 3종의 재현과 복구 기록
│   └── bonus.md             # 보너스 과제: 계정별 접근 범위 비교표
└── README.md
```

## 산출물 바로가기

1. [계정과 권한 점검 체크리스트](docs/checklist.md)
   - 서버 권한 상태 점검 체크리스트 표
   - 사용자(`devuser`, `guestuser`)·그룹(`devteam`) 소속 및 전환 확인
   - 파일과 디렉토리 `rwx` 권한 대응표 및 숫자 표기
   - 읽기 전용 파일(`444`) 두 차례 삭제 실험 및 원인 분석
   - 공유 디렉토리(`/srv/practice/shared`) 그룹 경계 확인
   - 프로세스 실행 계정 비교(`csj` vs `root`) 및 `kill` 거부 확인
2. [권한 관련 실패 3종의 재현과 복구 기록](docs/failure-recovery.md)
   - 읽기 거부(`/srv/practice/secret.txt`), 실행 거부(`/srv/practice/run.sh`, 종료 코드 `126`), 디렉토리 진입 거부(`/srv/practice/locked_dir`)
   - 동일한 `Permission denied` 오류의 원인을 구분하기 위한 확인 명령어 및 4단계 점검 절차
3. [보너스 과제: 계정별 접근 범위 비교](docs/bonus.md)
   - 3개 계정(`csj`, `devuser`, `guestuser`) × 2개 디렉토리(`/srv/practice`, `/srv/practice/shared`)의 목록 읽기·파일 만들기·진입 비교표

## 보안 확인

- 모든 명령어와 출력은 실제 Ubuntu 22.04 컨테이너에서 일반 계정(`csj`)으로 직접 실행한 표준 출력 원문입니다.
- 비밀번호, API 키, 개인 키 파일 등 민감 정보는 저장소에 포함하지 않았습니다.
