# DawooLISP

AutoCAD와 ZWCAD에서 사용하는 **DawooLISP · DawooCivilLISP 통합 프로그램**입니다.

**현재 정식 버전: 1.0.0 · 배포일: 2026-11-28**

[기존 1.0.0 설치기](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.0/DawooLISP_1.0.0_Setup.exe) · [도로 선형·S3P 수정 설치기](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.0/DawooLISP_1.0.0_Road_S3P_Setup.exe) · [1.0.0 릴리스](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.0)

## 도로 선형·S3P 수정판

AutoCAD·ZWCAD의 도로 선형 작성(`DW_DPL`)과 선형 표기(`DW_S3P`)에 표준 레이어를 적용한 수정판입니다. 설치 버전과 경로는 1.0.0·`C:\DAWOO\DawooLISP`입니다. 수정판은 수동 설치로 적용되며, `DW_OP` 자동 업데이트는 정식 ZIP을 사용합니다. [수정판 변경 사항](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.0)

이전 시험판 기록은 [도로 선형 표준레이어 시험판 1](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.0-road-layer-test.1)에서 볼 수 있습니다.

## 확인 환경

- AutoCAD 2021~2027 (Windows x64, 정규 AutoCAD; CAD 실기 검증 별도)
- ZWCAD 2024 (Windows)
- DLL 빌드 기준: AutoCAD 2021~2024 Framework / 2025~2026 .NET 8 / 2027 .NET 10 / ZWCAD 2024 Professional

다른 CAD 버전은 해당 환경에서 실행 확인이 필요합니다.

## 설치

1. AutoCAD와 ZWCAD를 모두 종료합니다.
2. 아래 배포 파일에서 기존 정식 설치기 또는 도로 선형·S3P 수정 설치기를 내려받아 실행합니다.
3. 설치가 끝나면 CAD를 다시 엽니다.

설치 경로는 **`C:\DAWOO\DawooLISP`**입니다.

설치기는 시작 로더와 신뢰 경로를 등록합니다. 사용자 CUIX를 백업한 뒤 Dawoo 관련 메뉴·리본 연결을 보완합니다. 기존 개인 단축키는 보존하고, 등록되지 않은 기본 단축키만 추가합니다.

기존 독립형 DawooLISP·DawooCivilLISP가 설치돼 있으면 중복 설치 검사가 적용됩니다. 기존 설정·자료를 백업하고 해당 제품을 제거한 뒤 통합판을 설치해 주세요.

## 메뉴·리본·도구막대

- 메뉴막대와 리본: **DawooLISP → DawooCivilLISP** 순서
- 공통 관리 기능: **DawooLISP**에서 제공
- 도구막대: 최초 CUIX 등록의 기본 표시를 사용하고, 이후 숨김 상태와 위치는 CAD 작업공간 저장에 맡김
- 도구막대 강제 순서·도킹·자동 배열·위치 초기화 기능 없음

## 공통 관리

`DW_OP` 또는 기본 단축키 **`DWOP`**를 실행합니다.

- 설치·백업 폴더 열기
- 버전 확인 및 업데이트
- 프로그램 다시 로드
- 환경설정 가져오기·내보내기
- 명령어 변경

명령어 변경은 **DawooLISP / DawooCivilLISP** 두 탭으로 관리합니다. 실제 명령어는 `DW_` 접두사를 사용하고, 실행 단축키를 변경할 수 있습니다.

프로그램 다시 로드는 현재 CAD용 통합 LISP를 다시 불러옵니다. UI DLL이나 메뉴 파일을 수정한 뒤에는 CAD를 다시 시작하세요.

## 기본 단축키

설치 시 같은 이름의 개인 단축키가 있으면 기존 등록을 유지합니다.

| 단축키 | CAD 명령 |
|---|---|
| DD | DIST |
| XX | XLINE |
| CC | COPY |
| 1 | PLINE |
| 2 | MATCHPROP |
| 3, 3D | 3DPOLY |
| 4 | LENGTHEN |
| DA | DIMLINEAR |
| DDA | DIMALIGNED |

주요 Dawoo 명령 예시:

| 실제 명령어 | 기본 단축키 | 기능 |
|---|---|---|
| DW_OP | DWOP | 공통 관리 |
| DW_JJJ | DWJ | 선·폴리선 연결 |
| DW_GRP | DWGRP | 종단 추출 |
| DW_VW | DWVW | VWorld 위성지도 |

## 업데이트·백업·제거

`DW_OP`의 최신 버전 확인·업데이트 기능을 사용하거나, [최신 릴리스](https://github.com/leecycle/DAWOOLISP/releases/latest)의 설치기를 실행합니다.

통합판 백업은 다음 폴더 바로 아래의 **`Previous-날짜`** 폴더에 저장합니다.

```text
%LOCALAPPDATA%\DAWOO\DAWOO-LISP\Backup
```

제거는 설치 폴더의 `Uninstall.exe` 또는 Windows의 설치된 앱에서 진행합니다.

## 배포 파일

| 파일 | 용도 |
|---|---|
| [`DawooLISP_1.0.0_Setup.exe`](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.0/DawooLISP_1.0.0_Setup.exe) | 기존 정식판 수동 설치 |
| [`DawooLISP_1.0.0_Road_S3P_Setup.exe`](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.0/DawooLISP_1.0.0_Road_S3P_Setup.exe) | 도로 선형·S3P 수정판 수동 설치 |
| [`DawooLISP.1.0.0.zip`](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.0/DawooLISP.1.0.0.zip) | 자동 업데이트용 ZIP, 내부에 `Install.exe` 포함 |

세 파일의 해시는 [1.0.0 릴리스의 SHA256 표](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.0#sha256)에서 확인할 수 있습니다.

## 1.0.0 확인 사항

사용자 환경에서 다음 항목을 확인했습니다.

- AutoCAD·ZWCAD의 Dawoo 메뉴·리본 표시
- AutoCAD 메뉴막대의 DawooLISP → DawooCivilLISP 순서와 두 리본 탭
- 두 CAD의 프로그램 다시 로드
- 다시 로드 시 메뉴·리본 중복 없음 및 도구막대 위치 유지

개별 명령의 실행 결과는 사용하는 도면과 CAD 환경에 따라 확인해 주세요.

## 문제 보고

[Issues](https://github.com/leecycle/DAWOOLISP/issues)에 CAD 이름·버전, 실행 명령어, F2 오류 로그와 재현 순서를 알려주세요. VWorld API 키 등 개인 인증 정보는 제외해 주세요.

