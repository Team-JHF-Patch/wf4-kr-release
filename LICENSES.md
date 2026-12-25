# 서드파티 구성요소 및 배포 정책

이 문서는 Wind Fantasy 4 한국어 패치 공개 배포 패키지의 권리 경계와 서드파티 구성요소 고지 원칙을 안내합니다.

## 원본 게임과 패치의 권리

Wind Fantasy 4 게임 본편, 실행 파일, 원본 리소스, 상표, 캐릭터, 텍스트, 이미지, 음악, 영상 등 원저작물의 권리는 Fun Yours Technology Co., Ltd. 등 각 원저작권자에게 있습니다. 이 패치는 비공식 현지화 배포물이며 원저작권자와 제휴하거나 승인을 받지 않았습니다.

패키지에 포함된 서드파티 라이선스는 해당 서드파티 구성요소에만 적용되며, 이 패치의 번역문과 배포 파일이나 원본 게임 자산의 재배포·수정 권한을 부여하지 않습니다.

## 공개 배포 패키지의 구성 원칙

공개 배포 ZIP은 사용자가 보유한 Steam 정식 설치본에 적용하는 차이 패치입니다.

- 변경된 부분만 담은 차이 패치 데이터만 배포합니다.
- `Wind4.exe`, 완전한 원본 게임 파일, 완전한 패치 게임 파일을 포함하지 않습니다.
- 사용자가 보유한 정식 설치본에서 대상 파일을 검증한 뒤 패치를 적용합니다.
- 원본 복구용 전체 게임 파일은 패키지에 넣지 않고, 패치 적용 시 사용자 PC의 설치본에서 로컬 백업을 생성합니다.

## 서드파티 구성요소

공개 배포 패키지에는 다음 서드파티 구성요소(오픈소스 라이브러리 및 실행 런타임)의 고지와 라이선스 전문이 함께 포함됩니다.

| 구성요소 | 사용 범위 | 라이선스 또는 조건 | 전문 |
| --- | --- | --- | --- |
| CPython 3.11.8 | 내장 Python 런타임 | Python Software Foundation License | [`CPython-3.11.8-LICENSE.txt`](licenses/CPython-3.11.8-LICENSE.txt) |
| PyInstaller 6.20.0 | Python 런타임 패키징과 bootloader | GNU GPL v2 이상 + PyInstaller Bootloader Exception (상세 조건은 전문 기준) | [`PyInstaller-6.20.0-COPYING.txt`](licenses/PyInstaller-6.20.0-COPYING.txt) |
| OpenSSL 3.0.13 | 내장 Python 런타임의 암호화 라이브러리 | Apache License 2.0 | [`OpenSSL-3.0.13-LICENSE.txt`](licenses/OpenSSL-3.0.13-LICENSE.txt) |
| libffi | 내장 Python 런타임 구성요소 | MIT 계열 라이선스 | [`libffi-LICENSE.txt`](licenses/libffi-LICENSE.txt) |
| Microsoft Visual C++ Runtime | Windows 실행 런타임 | Microsoft 재배포 조건 (오픈소스 아님) | [`Microsoft-VC-Runtime-NOTICE.txt`](licenses/Microsoft-VC-Runtime-NOTICE.txt) |
| Pretendard | 게임용 한국어 글리프 생성 | SIL Open Font License 1.1 | [`Pretendard-OFL-1.1-LICENSE.txt`](licenses/Pretendard-OFL-1.1-LICENSE.txt) |

각 구성요소의 배포처 주소와 상세 고지는 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt)에서 확인할 수 있습니다.

## 폰트와 생성 글리프

Pretendard 폰트 파일 자체는 공개 배포 패키지에 포함하지 않으며, 해당 폰트에서 생성한 게임용 한글 글리프 패치만 포함합니다.

Pretendard의 SIL Open Font License 1.1은 Pretendard와 그 파생 폰트에만 적용됩니다. 게임 원본 폰트 리소스, 이미지, 번역문이나 다른 패치 데이터까지 오픈소스로 전환하지 않습니다.

## 버전별 적용 기준

특정 배포 버전에 실제 적용되는 고지는 내려받은 배포 ZIP 안에 포함된 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt)와 [`licenses/`](licenses/) 파일이 기준입니다.
