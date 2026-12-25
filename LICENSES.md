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

현재 공개 배포본(`20261225-v6-beta-release`)의 컴파일된 패치 백엔드(`_runtime/wf4_patch_cli.exe`)와 게임용 한글 글리프 생성에 포함된 서드파티 구성요소(오픈소스 라이브러리 및 실행 런타임)는 다음과 같습니다.

| 구성요소 | 사용 범위 | 라이선스 또는 조건 | 전문 |
| --- | --- | --- | --- |
| CPython 3.11.17 | 내장 Python 런타임 | Python Software Foundation License | [`CPython-3.11.17-LICENSE.txt`](licenses/CPython-3.11.17-LICENSE.txt) |
| PyInstaller 6.22.2 | Python 런타임 패키징과 bootloader | GNU GPL v2 이상 + PyInstaller Bootloader Exception (상세 조건은 전문 기준) | [`PyInstaller-6.22.2-COPYING.txt`](licenses/PyInstaller-6.22.2-COPYING.txt) |
| OpenSSL 3.5.9 | 내장 Python 런타임의 암호화 라이브러리 | Apache License 2.0 | [`OpenSSL-3.5.9-LICENSE.txt`](licenses/OpenSSL-3.5.9-LICENSE.txt) |
| libffi | 내장 Python 런타임 구성요소 | MIT 계열 라이선스 | [`libffi-LICENSE.txt`](licenses/libffi-LICENSE.txt) |
| Microsoft Visual C++ Runtime | Windows 실행 런타임 | Microsoft 재배포 조건 (오픈소스 아님) | [`Microsoft-VC-Runtime-NOTICE.txt`](licenses/Microsoft-VC-Runtime-NOTICE.txt) |
| Pretendard | 게임용 한국어 글리프 생성 | SIL Open Font License 1.1 | [`Pretendard-OFL-1.1-LICENSE.txt`](licenses/Pretendard-OFL-1.1-LICENSE.txt) |
| NumPy 2.4.3 | 백엔드 번들 포함 패키지 | BSD 3-Clause 및 포함 서드파티 라이선스 | [`NumPy-2.4.3-LICENSE.txt`](licenses/NumPy-2.4.3-LICENSE.txt) |
| Pillow 12.3.0 | 백엔드 번들 포함 패키지 | MIT-CMU License | [`Pillow-12.3.0-LICENSE.txt`](licenses/Pillow-12.3.0-LICENSE.txt) |
| openpyxl 3.1.5 | 백엔드 번들 포함 패키지 | MIT License | [`openpyxl-3.1.5-LICENCE.txt`](licenses/openpyxl-3.1.5-LICENCE.txt) |
| et_xmlfile 2.0.0 | 백엔드 번들 포함 패키지 | MIT License | [`et_xmlfile-2.0.0-LICENCE.txt`](licenses/et_xmlfile-2.0.0-LICENCE.txt) |
| PyYAML 6.0.3 | 백엔드 번들 포함 패키지 | MIT License | [`PyYAML-6.0.3-LICENSE.txt`](licenses/PyYAML-6.0.3-LICENSE.txt) |
| psutil 7.2.2 | 백엔드 번들 포함 패키지 | BSD 3-Clause License | [`psutil-7.2.2-LICENSE.txt`](licenses/psutil-7.2.2-LICENSE.txt) |
| pywin32 311 | 백엔드 번들 포함 패키지 | Python Software Foundation License | [`pywin32-311-LICENSE.txt`](licenses/pywin32-311-LICENSE.txt) |
| defusedxml 0.7.1 | 백엔드 번들 포함 패키지 | Python Software Foundation License | [`defusedxml-0.7.1-LICENSE.txt`](licenses/defusedxml-0.7.1-LICENSE.txt) |
| charset-normalizer 3.4.4 | 백엔드 번들 포함 패키지 | MIT License | [`charset-normalizer-3.4.4-LICENSE.txt`](licenses/charset-normalizer-3.4.4-LICENSE.txt) |
| typing_extensions 4.16.0 | 백엔드 번들 포함 패키지 | Python Software Foundation License 2.0 | [`typing_extensions-4.16.0-LICENSE.txt`](licenses/typing_extensions-4.16.0-LICENSE.txt) |

각 구성요소의 배포처 주소와 상세 고지는 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt)에서 확인할 수 있습니다.

## 폰트와 생성 글리프

Pretendard 폰트 파일 자체는 공개 배포 패키지에 포함하지 않으며, 해당 폰트에서 생성한 게임용 한글 글리프 패치만 포함합니다.

Pretendard의 SIL Open Font License 1.1은 Pretendard와 그 파생 폰트에만 적용됩니다. 게임 원본 폰트 리소스, 이미지, 번역문이나 다른 패치 데이터까지 오픈소스로 전환하지 않습니다.

## 버전별 적용 기준

이미 발행된 `20261225-v6-beta-release` ZIP 파일은 동일 버전명으로 덮어쓰지 않고 유지하므로, 해당 바이너리의 실제 번들 구성요소를 반영한 정정 고지는 이 저장소의 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt)와 [`licenses/`](licenses/) 파일이 기준입니다.
