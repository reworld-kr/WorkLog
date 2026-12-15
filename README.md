# WorkLog

> Windows용 일일·주간 업무보고 앱

WorkLog는 작업 폴더에서 바뀐 파일을 기준으로 하루 동안 한 일을 정리합니다. 이 저장소에서 [ReWorld](https://reworld.kr)의 Windows 설치 프로그램과 포터블 실행 파일을 배포합니다.

## 다운로드

[**최신 설치 프로그램 다운로드**](https://github.com/reworld-kr/WorkLog/releases/latest/download/WorkLog_Setup.exe) · [릴리스 노트 및 전체 파일](https://github.com/reworld-kr/WorkLog/releases/latest)

| 파일 | 용도 |
|---|---|
| [WorkLog_Setup.exe](https://github.com/reworld-kr/WorkLog/releases/latest/download/WorkLog_Setup.exe) | 현재 Windows 사용자 계정에 설치하고 시작 메뉴와 바탕화면에 바로가기를 만듭니다. |
| [WorkLog.exe](https://github.com/reworld-kr/WorkLog/releases/latest/download/WorkLog.exe) | 설치 없이 쓸 수 있는 포터블 실행 파일입니다. 쓰기 가능한 폴더에 저장하세요. |
| [checksums.txt](https://github.com/reworld-kr/WorkLog/releases/latest/download/checksums.txt) | 두 파일의 SHA-256 확인값입니다. |

## 시작하기

1. Windows 10 또는 11(x64)에서 WorkLog를 실행하고 ReWorld 계정으로 로그인합니다. **WorkLog 이용 권한이 필요합니다.**
2. **더보기 → 작업 폴더 → 폴더 추가**에서 기록할 폴더를 고르고 프로젝트에 연결합니다.
3. 등록이 끝난 다음 문서를 편집해 저장합니다. 기존 파일은 등록 시점의 기준으로만 사용합니다.
4. **일일 업무보고** 또는 **주간 업무보고**에서 내용을 확인하고 필요한 설명을 덧붙여 저장합니다.

## 주요 기능

- 한 프로젝트에 여러 폴더를 연결하고, 같은 날 반복한 업무를 한 건으로 정리합니다.
- 보고서에 포함할 업무를 선택하고 자동 갱신 후에도 직접 저장한 내용을 유지합니다.
- **상세 이력**에서 문서별 변경 내용을 확인합니다. 수정 전후 비교 범위는 파일 형식에 따라 다릅니다.
- Codex와 Claude Code 편집은 각 도구의 훅을 연동한 경우에 기록합니다.
- 작업 폴더를 등록하는 동안 진행률과 예상 남은 시간을 확인하고 중간에 취소할 수 있습니다.

업무 이력과 보고서는 현재 PC의 `%LOCALAPPDATA%\ReWorld\WorkLog`에 저장합니다. 실행할 때 GitHub에서 최신 버전을 확인합니다.

## 문의

[ReWorld 문의](https://reworld.kr/contact) · [버그 및 기능 요청](https://github.com/reworld-kr/WorkLog/issues)

공개 이슈에는 실제 업무 문서, 보고서 내용, 개인 정보가 포함된 화면을 올리지 마세요.
