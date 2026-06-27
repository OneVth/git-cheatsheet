# Git 치트시트

[English](README.md)

## 목차

1. [설정](#1-설정)
2. [기본 워크플로우](#2-기본-워크플로우)
3. [브랜치 & 병합](#3-브랜치--병합)
4. [원격 저장소](#4-원격-저장소)
5. [되돌리기](#5-되돌리기)
6. [스태시](#6-스태시)
7. [히스토리](#7-히스토리)
8. [태그](#8-태그)
9. [실전 복구 시나리오](#9-실전-복구-시나리오)
10. [실전 팁](#10-실전-팁)

---

## 1. 설정

```bash
git config --global user.name "이름"
git config --global user.email "이메일@example.com"
git config --global core.editor "vim"       # 기본 편집기 설정
git config --list                            # 전체 설정 확인
git config --global alias.co checkout        # 별칭 생성: git co
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
```

---

## 2. 기본 워크플로우

### 초기화 & 클론

```bash
git init                    # 현재 디렉토리에 새 저장소 생성
git clone <url>             # 원격 저장소 클론
git clone <url> <디렉토리>  # 특정 디렉토리로 클론
```

### 상태 & 차이 확인

```bash
git status                  # 작업 트리 상태 확인
git status -s               # 짧은 형식으로 확인
git diff                    # 마지막 커밋 대비 스테이징 안 된 변경
git diff --staged           # 마지막 커밋 대비 스테이징된 변경
```

### 스테이징

```bash
git add <파일>              # 특정 파일 스테이징
git add .                   # 모든 변경 스테이징
git add -p                  # 변경 덩어리(hunk)를 선택적으로 스테이징
```

### 커밋

```bash
git commit -m "메시지"      # 인라인 메시지로 커밋
git commit                  # 편집기를 열어 메시지 작성
git commit --amend          # 마지막 커밋 수정 (메시지 또는 내용)
```

> [!WARNING]
> `git commit --amend`는 히스토리를 재작성한다. 공유 브랜치에 이미 푸시한 커밋에는 사용하지 마라.

### 파일 이동 & 삭제

```bash
git rm <파일>               # 작업 트리와 인덱스에서 파일 삭제
git rm --cached <파일>      # 추적 해제 (파일은 디스크에 유지)
git mv <원본> <대상>        # 파일 이름 변경 또는 이동
```

---

## 3. 브랜치 & 병합

### 브랜치 관리

```bash
git branch                  # 로컬 브랜치 목록
git branch -a               # 전체 브랜치 목록 (로컬 + 원격)
git branch <이름>           # 새 브랜치 생성
git branch -d <이름>        # 병합된 브랜치 삭제
git branch -D <이름>        # 강제 삭제 (병합 안 된 경우)
```

### 브랜치 전환

```bash
git switch <브랜치>         # 기존 브랜치로 전환
git switch -c <새브랜치>    # 생성 후 전환
git checkout <브랜치>       # switch의 구버전 명령어
git checkout -b <새브랜치>  # switch -c의 구버전 명령어
```

### 병합

```bash
git merge <브랜치>          # 현재 브랜치에 병합
git merge --no-ff <브랜치>  # 병합 커밋 항상 생성
git merge --abort           # 진행 중인 병합 취소
```

### 리베이스

```bash
git rebase <브랜치>         # 현재 브랜치를 <브랜치> 위에 재배치
git rebase -i HEAD~3        # 최근 3개 커밋 대화형 편집
git rebase --abort          # 진행 중인 리베이스 취소
git rebase --continue       # 충돌 해결 후 계속
```

### 체리픽

```bash
git cherry-pick <커밋>            # 특정 커밋을 현재 브랜치에 적용
git cherry-pick <c1> <c2>         # 여러 커밋 적용
git cherry-pick <A>..<B>          # 범위 적용 (A 제외, B 포함)
git cherry-pick -n <커밋>         # 커밋 없이 변경만 적용 (--no-commit)
git cherry-pick -x <커밋>         # 원본 해시를 커밋 메시지에 기록
```

---

## 4. 원격 저장소

```bash
git remote -v                         # 원격 저장소 목록과 URL 확인
git remote add origin <url>           # origin이라는 원격 저장소 추가
git remote rename origin upstream     # 원격 저장소 이름 변경
git remote remove <이름>              # 원격 저장소 제거

git fetch                             # 변경 다운로드 (병합 안 함)
git fetch <원격>                      # 특정 원격에서 fetch
git pull                              # fetch + merge
git pull --rebase                     # fetch + rebase (깔끔한 히스토리)

git push                              # 현재 브랜치 푸시
git push -u origin <브랜치>           # 푸시 + 업스트림 추적 설정
git push --force-with-lease           # 안전한 강제 푸시 (원격이 변경됐으면 실패)
git push origin --delete <브랜치>     # 원격 브랜치 삭제
```

---

## 5. 되돌리기

### 작업 변경 취소

```bash
git restore <파일>          # 스테이징 안 된 변경 취소
git restore .               # 모든 스테이징 안 된 변경 취소
git restore --staged <파일> # 언스테이징 (변경은 작업 디렉토리에 유지)
```

### 리셋

```bash
git reset --soft <커밋>     # HEAD만 이동; 스테이징 상태 유지
git reset --mixed <커밋>    # HEAD + 인덱스 리셋; 변경은 언스테이징 상태로 (기본값)
git reset --hard <커밋>     # HEAD + 인덱스 + 작업 디렉토리 모두 리셋 (위험)
git reset HEAD~1            # 마지막 커밋 취소, 변경은 언스테이징 상태로 (--mixed)
```

### 리버트 & 클린

```bash
git revert <커밋>           # <커밋>을 되돌리는 새 커밋 생성 (공유 히스토리에 안전)
git revert HEAD             # 마지막 커밋 리버트
git clean -fd               # 추적 안 된 파일과 디렉토리 삭제
git clean -n                # 드라이런: 삭제될 항목 미리 보기
```

---

## 6. 스태시

```bash
git stash                   # 현재 변경 임시 저장
git stash push -m "설명"    # 메시지를 붙여 스태시
git stash -u                # 추적 안 된 파일도 포함
git stash list              # 스태시 목록 확인
git stash pop               # 최근 스태시 적용 후 삭제
git stash apply             # 최근 스태시 적용 (삭제 안 함)
git stash apply stash@{2}   # 특정 스태시 적용
git stash drop stash@{0}    # 특정 스태시 삭제
git stash clear             # 모든 스태시 삭제
```

---

## 7. 히스토리

```bash
git log                              # 전체 커밋 히스토리
git log --oneline                    # 커밋당 한 줄
git log --oneline --graph --all      # 브랜치 그래프 시각화
git log -p <파일>                    # 파일의 변경 이력 (패치 포함)
git log --author="이름"              # 작성자로 필터
git log --since="2 weeks ago"        # 날짜로 필터
git show <커밋>                      # 특정 커밋의 변경 내용 확인
git blame <파일>                     # 각 줄을 마지막으로 수정한 사람 확인
git reflog                           # HEAD 이동 전체 기록 (복구 핵심)
```

---

## 8. 태그

```bash
git tag                              # 태그 목록
git tag v1.0                         # 경량 태그 생성
git tag -a v1.0 -m "1.0 릴리스"     # 주석 태그 생성
git show v1.0                        # 태그 상세 확인
git push origin v1.0                 # 태그 하나 푸시
git push --tags                      # 모든 태그 푸시
git tag -d v1.0                      # 로컬 태그 삭제
git push origin --delete v1.0        # 원격 태그 삭제
```

---

## 9. 실전 복구 시나리오

### 방금 뭘 커밋했는지 확인

```bash
git show HEAD               # 마지막 커밋의 diff와 메시지 확인
git diff HEAD~1             # 현재 HEAD와 직전 커밋 비교
```

### 마지막 커밋 메시지 수정

```bash
git commit --amend          # 편집기가 열려 메시지를 재작성 (스테이징된 변경도 추가 가능)
```

### 마지막 커밋 취소 (변경 유지)

```bash
git reset --soft HEAD~1     # 커밋 취소; 변경은 스테이징 영역으로 이동
```

### 잘못된 브랜치에 커밋함 — 옮기기

```bash
# 방법 A: 올바른 브랜치에 체리픽
git switch 올바른브랜치
git cherry-pick <커밋해시>
git switch 잘못된브랜치
git reset --hard HEAD~1     # 잘못된 브랜치에서 제거

# 방법 B: 리셋으로 이동
git branch 올바른브랜치     # 현재 HEAD에 브랜치 생성
git reset --hard HEAD~1     # 현재 브랜치에서 커밋 제거
```

### 실수로 `--hard` 리셋해서 작업을 잃었을 때

```bash
git reflog                  # 리셋 직전 커밋 해시 찾기
git reset --hard <해시>     # 해당 시점으로 복원
# 또는
git checkout <해시>         # 먼저 해당 커밋 내용 확인
```

### 이미 푸시한 커밋을 안전하게 되돌리기

```bash
git revert <커밋>           # 되돌리는 새 커밋 생성 — 공유 브랜치에 안전
git push
```

### 커밋 안 한 변경 전부 버리기

```bash
git restore .               # 스테이징 안 된 변경 취소
git reset --hard            # 스테이징 + 언스테이징 변경 모두 마지막 커밋으로 리셋
```

### 추적 안 된 파일까지 전부 청소

```bash
git clean -n                # 먼저 드라이런으로 확인
git clean -fd               # 추적 안 된 파일과 디렉토리 삭제
git clean -fdx              # .gitignore가 무시하는 파일까지 삭제
```

---

## 10. 실전 팁

> [!IMPORTANT]
> **`reset`은 3단계로 동작한다** (Pro Git):
> 1. HEAD를 대상 커밋으로 이동 (`--soft`는 여기서 멈춤)
> 2. 인덱스를 HEAD와 일치 (`--mixed`, 기본값, 여기서 멈춤)
> 3. 작업 디렉토리를 인덱스와 일치 (`--hard`)
>
> `--hard`만이 진짜 위험하다 — 작업 디렉토리를 강제로 덮어써서 일반적인 방법으로는 복구할 수 없다. `--soft`와 `--mixed`는 포인터만 이동하므로 `git reflog`로 되돌릴 수 있다.

> [!NOTE]
> **cherry-pick은 새로운 커밋 SHA를 생성한다.** 원본과 동일한 diff를 적용하지만, 부모 커밋과 적용 시점이 다르기 때문에 Git은 새로운 해시를 만든다. 내용은 같고 식별자는 다르다.

> [!WARNING]
> **다른 사람이 작업 중인 브랜치는 rebase하지 마라.** Rebase는 커밋 히스토리를 재작성하므로, 기존 커밋을 기반으로 작업한 협업자와 충돌이 발생한다. 강제 푸시가 불가피하다면 `--force` 대신 `--force-with-lease`를 사용하라. 마지막 fetch 이후 원격에 새 커밋이 생겼으면 자동으로 거부해 타인의 작업을 보호한다.

> [!TIP]
> **뭔가 잃어버린 것 같으면 먼저 `git reflog`를 확인하라.** Git은 리셋, 리베이스, 브랜치 전환 등 HEAD의 모든 이동을 기록한다. "사라진" 커밋 대부분은 가비지 컬렉션(30~90일 후)이 돌기 전까지 해시로 접근할 수 있다.

---

*Sources: [arslanbilal/git-cheat-sheet](https://github.com/arslanbilal/git-cheat-sheet), [k88hudson/git-flight-rules](https://github.com/k88hudson/git-flight-rules) (CC-BY-SA-4.0), [Pro Git](https://git-scm.com/book) by Scott Chacon & Ben Straub (CC BY-NC-SA 3.0)*
