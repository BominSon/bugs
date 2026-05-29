# 오류 001: sudo xcodebuild -license 실행 실패

## 발생 상황

Claude Code (웹/원격 환경) 에서 Xcode 라이센스 동의 명령어 실행 시도

```bash
sudo xcodebuild -license
```

## 오류 메시지

```
sudo: a terminal is required to read the password; either use the -S option
to read from standard input or configure an askpass helper
sudo: a password is required
```

## 원인

Claude Code는 비밀번호 입력이 필요한 `sudo` 명령을 대화형으로 처리할 수 없음.  
Claude Code의 실행 환경이 비-대화형(non-interactive) 터미널이기 때문.

## 해결 방법

Mac의 **Terminal.app** 또는 **iTerm2**를 직접 열어서 실행:

```bash
sudo xcodebuild -license
```

1. 비밀번호 입력
2. 라이센스 화면에서 `agree` 입력
3. 이후 Claude Code로 돌아와서 작업 계속

## 참고

- Xcode 라이센스 동의는 Mac에서 한 번만 하면 되는 일회성 작업
- `sudo` 가 필요한 명령은 Claude Code 외부 터미널에서 직접 실행해야 함

## 날짜

2026-05-29
