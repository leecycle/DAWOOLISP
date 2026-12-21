# DawooLISP

AutoCAD와 ZWCAD에서 사용하는 **DawooLISP · DawooCivilLISP 통합 프로그램**입니다.

## 3.0.0 정식버전 · DW_CALC 객체 길이·면적 연산

[**DawooLISP 3.0.0 정식버전 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v3.0.0/DawooLISP.3.0.0.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v3.0.0)

AutoCAD와 ZWCAD에서 확인한 2.1.3 공개베타를 정식 배포합니다. `DW_CALC`에서 여러 객체의 길이와 면적을 계산하고, 면적(점)에서는 여러 닫힌 영역의 안쪽을 차례로 지정할 수 있습니다. 더하기·빼기·곱하기·나누기·평균을 지원하며, 계산 기록에 연산과 반영 개수가 표시됩니다.

압축을 풀고 `Install.exe`를 실행합니다. 기존 통합판에서는 `DW_OP`에서 정식 업데이트를 확인할 수 있습니다.

## 3.0.8 공개베타 · DW_GRP 종단 추출

[**DawooLISP 3.0.8 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v3.0.8/DawooLISP.3.0.8.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v3.0.8)

AutoCAD와 ZWCAD의 `DW_GRP`에서 중심선 표고 계산에 영향이 없는 바깥쪽 교점 충돌은 지나갑니다. 표고를 확정하기 어려운 측점은 거리와 사유를 표시하고 다음 측점의 계산을 계속합니다.

중심선에서 단차의 진행 방향 앞뒤 표고가 확인되면 두 높이를 같은 측점에 기록해 종단 지반선을 수직으로 꺾어 그립니다.

압축을 풀고 `Install.exe`를 실행합니다. 자동 업데이트는 `DW_OP`에서 **공개베타** 채널을 선택하면 제공됩니다.

## 3.0.6 공개베타 · ZWCAD 2022 시작 등록

[**DawooLISP 3.0.6 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v3.0.6/DawooLISP.3.0.6.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v3.0.6)

ZWCAD 2022에서 사용자 메뉴 파일 `KTOOL.CUIX`를 보존하면서 해당 CAD 프로필에 Dawoo 시작 로더를 등록하도록 설치기를 수정했습니다. ZWCAD 2022에서 `DW_OP` 설정창이 열리고 기존 KTOOL 메뉴가 유지되는 것을 확인했습니다.

압축을 풀고 `Install.exe`를 실행합니다. 자동 업데이트는 `DW_OP`에서 **공개베타** 채널을 선택하면 제공됩니다.

## 3.0.5 공개베타 · DW_DEF 도면 환경설정

[**DawooLISP 3.0.5 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v3.0.5/DawooLISP.3.0.5.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v3.0.5)

`DW_DEF` 기본 환경에서 오른쪽 체크박스의 시작 위치를 맞추고, 단위 글자가 잘리지 않도록 도면 단위 선택 칸을 넓혔습니다.

AutoCAD와 ZWCAD에서 화면 배율을 바꿔도 단위 글자가 온전히 표시되고, 밀리미터(`INSUNITS=4`)와 미터(`INSUNITS=6`)가 각각 적용되는 것을 확인했습니다.

압축을 풀고 `Install.exe`를 실행합니다. 자동 업데이트는 `DW_OP`에서 **공개베타** 채널을 선택하면 제공됩니다.

## 3.0.2 공개베타 · DW_TIN 원지반 표면과 단축키

[**DawooLISP 3.0.2 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v3.0.2/DawooLISP.3.0.2.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v3.0.2)

- **DW_TIN 원지반 표면 만들기**. 저장 전에 도면 단위와 미터 환산값을 표시합니다. 선택한 면과 같은 레이어·도면 공간의 삼각면을 조회하며, 조회에 실패하면 저장을 중단합니다. XML 덮어쓰기에 실패하면 기존 파일을 복구하고, 복구할 수 없으면 `.bak` 파일에 보관합니다.
- **기본 단축키**. AutoCAD와 ZWCAD에서 개인 단축키를 유지하고 PGP에 빠진 기본 단축키만 추가합니다.

AutoCAD와 ZWCAD에서 단위 표시, XML 저장, 덮어쓰기 실패 시 기존 XML 보존, 단축키 등록을 확인했습니다. Civil 3D에서 LandXML 가져오기도 확인했습니다.

압축을 풀고 `Install.exe`를 실행합니다. 자동 업데이트는 `DW_OP`의 업데이트 채널을 **공개베타**로 선택하면 제공됩니다.

## 2.0.0 정식버전 · 통합 도움말

[**DawooLISP 2.0.0 정식버전 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v2.0.0/DawooLISP.2.0.0.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v2.0.0)

`DW_HELP`에서 DawooLISP와 DawooCivilLISP의 통합 도움말을 엽니다. 명령 안내 110개와 설치·지도 자료·브이월드·기타 설정 안내를 수록했습니다.

설정창과 보조 창에서도 **도움말** 버튼으로 해당 페이지를 열 수 있습니다. `DW_SLL`과 `DW_SLT`는 작은 화면에서 설정을 스크롤하고 하단 버튼을 계속 사용할 수 있습니다.

**이전 테스트 버전 1.0.0**

[**DawooLISP 1.0.0.zip 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.0/DawooLISP_1.0.0.zip) · [테스트 변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.0)

## 도로 선형·S3P 수정

AutoCAD·ZWCAD의 도로 선형 작성(`DW_DPL`)과 선형 표기(`DW_S3P`)에 표준 레이어를 적용했습니다. 이번 ZIP은 정식 배포 전 수동 설치용입니다. [수정 내역](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.0)

## 2.1.3 공개베타 · DW_CALC 객체 길이·면적 연산

[**DawooLISP 2.1.3 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v2.1.3/DawooLISP.2.1.3.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v2.1.3)

AutoCAD와 ZWCAD의 `DW_CALC`에서 여러 객체를 선택해 길이와 면적을 계산할 수 있습니다. 면적(점)은 닫힌 영역의 안쪽을 차례로 클릭한 뒤 Enter를 누르면 여러 영역의 면적을 계산합니다.

더하기, 빼기, 곱하기, 나누기, 평균을 지원합니다. 빼기와 나누기는 지정 순서를 따르며, 계산 기록에 연산과 반영 개수가 표시됩니다. 자동 업데이트는 `DW_OP`의 공개베타 채널에서 제공됩니다.

## 1.2.1 공개베타 · 리본과 메뉴 순서

[**DawooLISP 1.2.1 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.2.1/DawooLISP.1.2.1.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.2.1)

AutoCAD와 ZWCAD의 DawooCivilLISP 리본에서 뷰포트·문자·수정의 대표 명령을 큰 아이콘으로 배치하고, 나머지 작은 버튼을 오른쪽에 세 개씩 세로로 배열했습니다.

그리기 명령은 선형 수직선 작성 드롭다운에 모았으며, 메뉴막대와 도구막대의 명령 순서를 리본과 맞췄습니다. 자동 업데이트는 `DW_OP`의 공개베타 채널에서 제공됩니다.

## 1.2.0 공개베타 · DW_SLT 경사 표시

[**DawooLISP 1.2.0 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.2.0/DawooLISP.1.2.0.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.2.0)

AutoCAD와 ZWCAD의 DawooCivilLISP 그리기 메뉴막대·리본·도구막대에 경사 표시(`DW_SLT`)를 추가했습니다. 두 점, 선·폴리선 구간, 평면 두 점의 거리와 EL을 사용해 경사를 계산합니다.

조회는 경사를 창에 표시합니다. 도면 표기에서는 1:S, 퍼센트, 삼각 기호 형식을 선택할 수 있습니다. 자동 업데이트는 `DW_OP`의 공개베타 채널에서 제공됩니다.

## 1.1.1 공개베타 · DW_SLL 설정창과 사각 입력

[**DawooLISP 1.1.1 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.1.1/DawooLISP.1.1.1.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.1.1)

AutoCAD와 ZWCAD에서 `DW_SLL` 실행 중 `S`를 입력하면 경사선 설정창을 열 수 있습니다. 축척, 경사 입력 방식, 사각 적용, 수평 방향, 끝점 기준을 선택할 수 있습니다.

사각을 켜면 비율 경사에만 각도를 묻습니다. Enter를 누르면 0°가 적용됩니다. 자동 업데이트는 `DW_OP`의 공개베타 채널에서 제공됩니다.

## 1.1.0 공개베타 · 경사선 그리기

[**DawooLISP 1.1.0 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.1.0/DawooLISP.1.1.0.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.1.0)

AutoCAD와 ZWCAD에 경사선 그리기(`DW_SLL`)를 추가했습니다. 시작점과 방향점을 지정하고 `1.5`를 입력하면 1:1.5, `2*`를 입력하면 2% 경사선을 현재 도면층에 그립니다. 수평·수직 축척을 각각 설정할 수 있습니다.

DawooCivilLISP의 그리기 메뉴막대·리본·도구막대에서 실행할 수 있습니다. 공개베타 자동 업데이트는 `DW_OP`에서 공개베타 채널을 선택했을 때 제공됩니다.

## 1.0.19 공개베타 · AutoCAD DW_OP 첫 실행 수정

[**DawooLISP 1.0.19 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.19/DawooLISP.1.0.19.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.19)

AutoCAD를 다시 연 뒤 `DW_OP`를 한 번 입력하면 명령창 초기화와 설정창 열기를 순서대로 실행하도록 보완했습니다. 두 CAD의 로더와 명령 등록을 모의 검증했으며, 실제 첫 실행은 설치 후 확인합니다.

공개베타 자동 업데이트는 `DW_OP`의 공개베타 채널에서 제공됩니다.

## 1.0.18 공개베타 · DW_NUM 사각영역 새 도면 출력

[**DawooLISP 1.0.18 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.18/DawooLISP.1.0.18.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.18)

`DW_NUM`에서 사각영역으로 자른 지도 객체를 새 도면에 직접 복사하고 복사된 객체를 확인한 뒤 외곽선·도엽번호와 함께 표시합니다. 좌표 변환 시에는 변환된 객체를 도면에 추가한 뒤 원본 확장 데이터(XData)를 연결합니다.

공개베타 자동 업데이트는 `DW_OP`의 공개베타 채널에서 제공됩니다.

**수치지형도 최종** · AutoCAD와 ZWCAD에서 `DW_NUM` 가져오기 정상 동작을 확인했습니다.

두 CAD의 메뉴막대·리본·도구막대 이름은 **수치지형도**이며, 원본 좌표계는 도엽번호 자동판정으로 시작합니다. 이미 1.0.18을 사용 중이면 위 ZIP을 새로 내려받아 설치하세요.

## 1.0.17 공개베타 · DW_NUM 원본 자동판정과 새 도면 표기

[**DawooLISP 1.0.17 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.17/DawooLISP.1.0.17.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.17)

`DW_NUM`은 도엽별 원본 좌표계를 자동판정하며, 원본 직접 지정과 출력 좌표계 선택도 지원합니다. 사각영역을 새 도면에 출력하면 외곽 사각형과 오른쪽 위 도엽번호가 표시됩니다. `DW_NUM`과 `DW_JI`의 결과 도면 항목은 현재도면, 새도면 순서입니다.

공개베타 업데이트는 `DW_OP`의 공개베타 채널에서 제공됩니다.

## 1.0.16 공개베타 · DW_NUM 좌표 변환 로드

[**DawooLISP 1.0.16 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.16/DawooLISP.1.0.16.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.16)

AutoCAD는 `DW_NUM` 설정창을 열기 전에 좌표 변환 DLL을 로드합니다. ZWCAD는 선택한 원본·출력 좌표계를 결합 명령에 전달합니다. 두 CAD의 시작 로더 경로와 명령 등록을 모의 확인했으며, 실제 좌표 변환은 CAD에서 확인이 필요합니다.

공개베타 자동 업데이트는 `DW_OP`에서 공개베타 채널을 선택했을 때 제공됩니다.

## 1.0.15 공개베타 · DW_NUM 좌표 변환 보완

[**DawooLISP 1.0.15 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.15/DawooLISP.1.0.15.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.15)

AutoCAD와 ZWCAD의 `DW_NUM` 좌표 변환 DLL 자동 로드와 문자 축척 처리를 보완했습니다. 새 VLX·ZELX와 두 CAD 시작 로더의 명령 등록 경로를 확인했으며, 실제 좌표 변환 결과는 사용자 CAD 시험이 필요합니다.

공개베타 자동 업데이트는 `DW_OP`의 채널이 **공개베타**일 때 제공됩니다.

## 1.0.14 공개베타 · DW_JI 사각영역 수정

[**DawooLISP 1.0.14 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.14/DawooLISP.1.0.14.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.14)

AutoCAD와 ZWCAD에서 사각영역 가져오기 중 발생한 `INPUT_FORMAT` 오류를 수정했습니다. 두 CAD의 현재 도면 작성과 새 도면 복사를 사용자 시험 로그에서 확인했습니다. 귀둔리 법정주소 시험에서는 필지 615-1답의 지번 위치를 찾지 못해 한 건이 작성되지 않았습니다.

공개베타 자동 업데이트는 `DW_OP`에서 공개베타 채널을 선택했을 때 제공됩니다. 1.0.14는 기존 1.0.13 VLX·ZELX와 수정한 계산 DLL을 사용합니다.

## 1.0.13 공개베타 · 원본·출력 좌표계와 DW_JI

[**DawooLISP 1.0.13 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.13/DawooLISP.1.0.13.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.13)

`DW_JI`와 `DW_NUM`에서 원본 좌표계와 출력 좌표계를 각각 선택·저장합니다. 원본 기본값은 **중부(Zone2)**이며 서부(Zone1)·동부(Zone3)도 선택할 수 있습니다. `DW_NUM` 자동판정은 제거했고, 원점이 다르면 원본 DXF를 저장하지 않고 가져오기 형상을 실제로 변환합니다. `DW_JI`에는 시험한 계산 분리·좌표 전달과 명령 종료 후 새 도면 전환을 통합했습니다.

새 VLX·ZELX와 로더·명령 등록·지원 DLL 구성을 확인했습니다. 이번 통합본의 실제 CAD 동작은 사용자 시험 대기입니다. 공개베타 자동 업데이트는 `DW_OP`의 채널이 **공개베타**일 때 제공됩니다. 기존 **1.0.0 정식 버전** 안내는 유지합니다.


## 1.0.11 공개베타 · DW_JI 계산 선행

[**DawooLISP 1.0.11 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.11/DawooLISP.1.0.11.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.11)

AutoCAD·ZWCAD의 `DW_JI`는 지번 위치 계산을 먼저 모두 마친 뒤 경계선과 지번을 작성합니다. 원래 좌표 변환·위치 계산식, 링 순서와 지번·PNU·주소, 필지 속성 저장 및 현재/새 도면 출력 흐름을 유지합니다. 지번을 만들지 못한 필지의 번호·지번·PNU와 사유를 명령창에 최대 20건 표시하며, 위치를 임의 좌표로 대체하지 않습니다.

새 VLX·ZELX와 두 CAD의 로더·명령 102개 등록을 검증했습니다. 앞선 AutoCAD 2021 독립 시험은 속성 저장을 제외한 계산 선행 방식으로 경계 4,643개·지번 4,641개·지번 미작성 2건을 정상 반환했습니다. 이번 제품의 속성 저장 포함 동작과 두 CAD의 실제 결과는 사용자 시험 대기입니다. 공개베타 자동 업데이트는 `DW_OP`의 채널이 **공개베타**일 때만 제공됩니다.

## 1.0.10 공개베타 · AutoCAD DW_JI

[**DawooLISP 1.0.10 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.10/DawooLISP.1.0.10.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.10)

AutoCAD의 `DW_JI`가 설정창 처리를 마친 뒤 지적도를 작성하도록 실행 순서를 보완했습니다. 주소·사각영역의 현재 도면/새 도면 출력에 적용하며, 지적선·지번 배치·좌표계·속성 계산은 유지합니다. ZWCAD는 확인된 기존 출력 방식과 네이티브 런타임을 유지했습니다.

새 VLX·ZELX, AutoCAD 대응 DLL 3개, 두 CAD의 로더 경로·명령 102개씩과 격리 설치·복구 검사를 확인했습니다. AutoCAD 2021에서 북리 4,610필지를 가져올 때 발생한 액세스 위반의 실제 해소 여부는 사용자 CAD 시험 대기입니다. 공개베타 자동 업데이트는 `DW_OP`의 채널이 **공개베타**일 때만 제공됩니다.

## 1.0.9 공개베타 · 설치기 수정

[**DawooLISP 1.0.9 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.9/DawooLISP.1.0.9.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.9)

1.0.8 설치기에서 일반 사용자 등록·백업 작업이 관리자 임시 폴더에 결과 파일을 쓰지 못해 업데이트가 중단되는 오류를 수정했습니다. 실행 파일과 스크립트의 보호 권한은 유지하고 결과 파일 전용 폴더의 권한을 보완했습니다. 기존 사전 검사·설치 전 백업·등록 실패 시 복원 절차를 유지합니다.

1.0.8 설치 전 검사에서 중단됐다면 1.0.9 설치기로 다시 진행하세요. 제품 버전·설치기·태그는 **1.0.9**, CAD 명령 런타임은 **1.0.8** 컴파일 파일을 그대로 사용하므로 재컴파일은 필요 없습니다. 공개베타 자동 업데이트는 `DW_OP`의 채널이 **공개베타**일 때만 제공됩니다. 실제 CAD 재시작 후 메뉴·명령 확인은 사용자 시험 대기입니다.

## 1.0.8 공개베타

[**DawooLISP 1.0.8 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.8/DawooLISP.1.0.8.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.8)

새 설치·업데이트의 리본 패널 생성과 누락·중복 참조 복구, 실제 CUIX 경로와 등록 실패 처리를 보완했습니다. 등록 실패 시 이전 제품 파일·제거 프로그램·소유 등록 정보를 복원합니다. 도구막대 위치·숨김 상태와 개인 패널은 유지합니다.

`DW_OP`에서 DawooLISP·DawooCivilLISP 설정을 선택해 기존 `.dwsettings`·`.dwcsettings` 형식으로 저장·복원합니다. `DW_PP` 종료 판정, `DW_CALS` 가져오기 완료·취소 시 Excel 참조 정리, `DWJJJ` 끝점 캐시와 설정·INI 읽기 및 메뉴 캐시 처리를 보완했습니다. Excel 닫기 이벤트와 다른 Excel 작업의 강제 종료는 추가하지 않았습니다.

두 CAD용 새 컴파일 결과와 로더·명령 등록, 설정·연결 모의 검사 및 격리 Inno 복구 검증을 통과했습니다. 실제 CAD의 메뉴·도면 결과와 소요 시간은 사용자 시험 대기입니다. 공개베타 업데이트는 `DW_OP`의 업데이트 채널이 **공개베타**일 때 제공됩니다. CAD 사용자 프로필이 없는 PC는 CAD를 한 번 실행해 프로필을 만든 뒤 설치 등록을 적용하세요.

## 1.0.7 공개베타

[**DawooLISP 1.0.7 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.7/DawooLISP.1.0.7.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.7)

`DW_PEL`에서 이동거리 **0**을 입력해도 기준 위치에 작성합니다. `DW_CL`은 설정창 처리가 끝난 뒤 CAD 명령으로 저장과 정리를 실행하도록 수정해 AUDIT 호출 경로를 보완했습니다. 정리 전 저장을 선택하면 저장 완료를 확인하며, 실패·취소 시 정리를 중단합니다.

두 CAD의 새 컴파일 결과와 관련 DLL, 로더 경로·명령 등록 및 모의 검증을 확인했습니다. 실제 CAD 동작은 사용자 시험 대기입니다. 공개베타 업데이트는 `DW_OP`의 업데이트 채널이 **공개베타**일 때 제공됩니다.

## 1.0.6 공개베타

[**DawooLISP 1.0.6 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.6/DawooLISP.1.0.6.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.6)

`DW_S3P`에서 횡단 축척과 평면 축척을 각각 적용합니다. 3D 점 표기의 인식 영역은 기본 **한 영역 내 문자 인식**, 측점·지반고 작성은 기본 **각각 지정**으로 나눠 저장합니다. 작성 문자스타일과 크기는 기본 **일반문자**, **0.5**이며 별도로 바꿀 수 있습니다.

두 CAD용 빌드, 축척 계산과 모의 배율 100~200%의 설정 저장·화면 배치를 검증했습니다. 실제 CAD 실행은 사용자 확인 대기입니다. 공개베타 업데이트는 `DW_OP`에서 업데이트 채널을 **공개베타**로 선택했을 때 제공됩니다.

## 1.0.5 공개베타

[**DawooLISP 1.0.5 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.5/DawooLISP.1.0.5.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.5)

`DW_LON` 레이어 모두 켜기와 `DW_LOL` 선택 레이어만 켜기는 변경할 레이어를 한 트랜잭션으로 처리합니다. `DW_LOF` 선택 레이어 끄기는 객체를 클릭하면 해당 레이어를 바로 끄고 다음 선택을 받으며, Enter 또는 Esc로 종료합니다.

두 CAD용 빌드와 모의 검증을 통과했습니다. 실제 도면에서의 처리 시간과 화면 반영은 사용자 확인 대기입니다. 공개베타 업데이트는 `DW_OP`에서 업데이트 채널을 **공개베타**로 선택했을 때 제공됩니다.

## 1.0.4 공개베타

[**DawooLISP 1.0.4 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.4/DawooLISP.1.0.4.zip) · [변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.4)

`DW_S3P`의 측점·지반고 작성에서 샘플 중심선과 문자 영역을 한 번 지정하고 여러 횡단을 범위 선택해 처리하도록 인식을 보완했습니다. 같은 행의 측점과 지반고를 중심선에 연결하며, 후보가 누락되거나 겹치는 횡단은 제외합니다. 원본 선과 문자를 보존합니다.

첨부 도면 데이터의 131개 측점 매칭과 두 CAD용 DLL 빌드를 검증했습니다. 실제 CAD 동작 확인은 진행 중입니다. 공개베타 자동 업데이트는 `DW_OP`의 업데이트 채널을 **공개베타**로 선택했을 때 제공됩니다.

## 1.0.1 공개베타

[**DawooLISP 1.0.1 공개베타 ZIP 다운로드**](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.1/DawooLISP.1.0.1.zip) · [공개베타 변경 사항 및 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.1)

`DWJJJ`에서 경사진 일반선을 3D 폴리선과 연결할 때 원래 XYZ 좌표를 유지합니다. 같은 높이의 수평선은 기존 2D 방식으로 연결됩니다. 두 동작을 AutoCAD와 ZWCAD에서 확인했습니다.

## 확인 환경

- AutoCAD 2021~2027 (Windows x64, 정규 AutoCAD; CAD 실기 검증 별도)
- ZWCAD 2024 (Windows)
- DLL 빌드 기준: AutoCAD 2021~2024 Framework / 2025~2026 .NET 8 / 2027 .NET 10 / ZWCAD 2024 Professional

다른 CAD 버전은 해당 환경에서 실행 확인이 필요합니다.

## 설치

1. AutoCAD와 ZWCAD를 모두 종료합니다.
2. [DawooLISP 3.0.0 정식버전 ZIP](https://github.com/leecycle/DAWOOLISP/releases/download/v3.0.0/DawooLISP.3.0.0.zip)을 내려받아 압축을 풀고 `Install.exe`를 실행합니다.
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

기존 통합판은 `DW_OP`에서 새 버전을 확인할 수 있습니다. 수동 설치에는 상단의 정식버전 ZIP을 사용합니다.

통합판 백업은 다음 폴더 바로 아래의 **`Previous-날짜`** 폴더에 저장합니다.

```text
%LOCALAPPDATA%\DAWOO\DAWOO-LISP\Backup
```

제거는 설치 폴더의 `Uninstall.exe` 또는 Windows의 설치된 앱에서 진행합니다.

## 테스트 파일

[DawooLISP 1.0.0.zip](https://github.com/leecycle/DAWOOLISP/releases/download/v1.0.0/DawooLISP_1.0.0.zip)에는 두 CAD에서 사용하는 통합 설치기 `Install.exe`가 들어 있습니다. [ZIP의 SHA256](https://github.com/leecycle/DAWOOLISP/releases/tag/v1.0.0#sha256)

## 1.0.0 확인 사항

사용자 환경에서 다음 항목을 확인했습니다.

- AutoCAD·ZWCAD의 Dawoo 메뉴·리본 표시
- AutoCAD 메뉴막대의 DawooLISP → DawooCivilLISP 순서와 두 리본 탭
- 두 CAD의 프로그램 다시 로드
- 다시 로드 시 메뉴·리본 중복 없음 및 도구막대 위치 유지

개별 명령의 실행 결과는 사용하는 도면과 CAD 환경에 따라 확인해 주세요.

## 문제 보고

[Issues](https://github.com/leecycle/DAWOOLISP/issues)에 CAD 이름·버전, 실행 명령어, F2 오류 로그와 재현 순서를 알려주세요. VWorld API 키 등 개인 인증 정보는 제외해 주세요.

