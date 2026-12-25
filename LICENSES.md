# 라이선스와 권리 고지

이 문서는 Wind Fantasy 4 비공식 한국어 패치 배포 저장소와 공개 패치 패키지의 권리 경계 및 서드파티 구성요소 라이선스 고지 기준을 안내합니다.

## 원저작물의 권리

Wind Fantasy 4(風色幻想4)의 게임 본편, 실행 파일, 원본 리소스, 상표, 캐릭터, 텍스트, 이미지, 음악, 영상 등 모든 원저작물의 권리는 Fun Yours Technology Co., Ltd. 등 각 권리자에게 있습니다. 이 프로젝트는 비공식 팬 한국어 패치이며 원저작권자와 제휴, 후원 또는 공식 승인 관계가 없습니다.

원저작권자의 요청이 있을 경우 이 저장소와 배포 파일의 공개를 예고 없이 중단할 수 있습니다.

## 프로젝트 자료의 권리

Team-JHF가 작성한 런처, 패치 코드, 번역문, 런타임 데이터와 패치 데이터에는 별도 허가가 없는 한 오픈소스 라이선스가 부여되지 않습니다. 아래에 고지하는 서드파티 라이선스는 각 서드파티 구성요소에만 적용되며, 프로젝트 자료나 게임 원본 및 파생 자산의 재배포 권한을 부여하지 않습니다.

## 배포 경계

공개 ZIP 배포 파일은 사용자가 보유한 정식 Steam 설치본에 적용하는 차이 패치입니다.

- `Wind4.exe`, 완전한 원본 게임 파일, 완전한 패치 완료 게임 파일, 사용자 저장 데이터를 포함하지 않습니다.
- 패치 적용 시 사용자 PC의 설치본을 검증한 뒤 차이 데이터를 적용합니다.
- 원본 복원용 백업은 배포 파일에 넣지 않고, 패치 적용 시 사용자 PC의 설치본에서 로컬로 생성합니다.

## 서드파티 구성요소

최신 공개 배포본(`20261225-v6-beta-release`)의 컴파일된 패치 백엔드(`_runtime/wf4_patch_cli.exe`)와 게임용 한글 글리프 생성에 사용된 서드파티 구성요소는 다음과 같습니다. 각 구성요소의 원본 출처와 상세 정보는 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에서 확인할 수 있습니다.

| 구성요소 | 사용 범위 | 라이선스 또는 조건 | 전문 |
| --- | --- | --- | --- |
| CPython 3.11.17 | 내장 Python 런타임 | Python Software Foundation License | [`CPython-3.11.17-LICENSE.txt`](licenses/CPython-3.11.17-LICENSE.txt) |
| PyInstaller 6.22.2 | Python 런타임 패키징과 bootloader | GPL v2 이상 + PyInstaller Bootloader Exception | [`PyInstaller-6.22.2-COPYING.txt`](licenses/PyInstaller-6.22.2-COPYING.txt) |
| OpenSSL 3.5.9 | 내장 Python 런타임 암호화 라이브러리 | Apache License 2.0 | [`OpenSSL-3.5.9-LICENSE.txt`](licenses/OpenSSL-3.5.9-LICENSE.txt) |
| libffi | 내장 Python 런타임 FFI 라이브러리 | MIT 계열 라이선스 | [`libffi-LICENSE.txt`](licenses/libffi-LICENSE.txt) |
| Microsoft Visual C++ Runtime | Windows 실행 런타임 DLL | Microsoft 재배포 조건 (오픈소스 아님) | [`Microsoft-VC-Runtime-NOTICE.txt`](licenses/Microsoft-VC-Runtime-NOTICE.txt) |
| Pretendard | 게임용 한글 글리프 생성 입력 | SIL Open Font License 1.1 | [`Pretendard-OFL-1.1-LICENSE.txt`](licenses/Pretendard-OFL-1.1-LICENSE.txt) |
| NumPy 2.4.3 | 백엔드 번들 포함 패키지 (OpenBLAS 등 내장 라이브러리 포함) | BSD 3-Clause 및 포함 서드파티 라이선스 | [`NumPy-2.4.3-LICENSE.txt`](licenses/NumPy-2.4.3-LICENSE.txt) |
| Pillow 12.3.0 | 백엔드 번들 포함 패키지 | MIT-CMU License | [`Pillow-12.3.0-LICENSE.txt`](licenses/Pillow-12.3.0-LICENSE.txt) |
| openpyxl 3.1.5 | 백엔드 번들 포함 패키지 | MIT License | [`openpyxl-3.1.5-LICENCE.txt`](licenses/openpyxl-3.1.5-LICENCE.txt) |
| et_xmlfile 2.0.0 | 백엔드 번들 포함 패키지 | MIT License | [`et_xmlfile-2.0.0-LICENCE.txt`](licenses/et_xmlfile-2.0.0-LICENCE.txt) |
| PyYAML 6.0.3 | 백엔드 번들 포함 패키지 | MIT License | [`PyYAML-6.0.3-LICENSE.txt`](licenses/PyYAML-6.0.3-LICENSE.txt) |
| psutil 7.2.2 | 백엔드 번들 포함 패키지 | BSD 3-Clause License | [`psutil-7.2.2-LICENSE.txt`](licenses/psutil-7.2.2-LICENSE.txt) |
| pywin32 311 | 백엔드 번들 포함 패키지 | Python Software Foundation License | [`pywin32-311-LICENSE.txt`](licenses/pywin32-311-LICENSE.txt) |
| defusedxml 0.7.1 | 백엔드 번들 포함 패키지 | Python Software Foundation License | [`defusedxml-0.7.1-LICENSE.txt`](licenses/defusedxml-0.7.1-LICENSE.txt) |
| charset-normalizer 3.4.4 | 백엔드 번들 포함 패키지 | MIT License | [`charset-normalizer-3.4.4-LICENSE.txt`](licenses/charset-normalizer-3.4.4-LICENSE.txt) |
| typing_extensions 4.16.0 | 백엔드 번들 포함 패키지 | Python Software Foundation License 2.0 | [`typing_extensions-4.16.0-LICENSE.txt`](licenses/typing_extensions-4.16.0-LICENSE.txt) |

이미 발행된 `20261225-v6-beta-release` ZIP 파일은 동일 버전명으로 덮어쓰지 않고 그대로 유지하므로, ZIP 내부에 동봉된 구 고지 파일과 이 저장소 최신 고지 사이에 버전 및 번들 목록 차이가 있습니다. 이 저장소의 `LICENSES.md`, `THIRD_PARTY_NOTICES.txt`, `licenses/`가 `20261225-v6-beta-release` 바이너리의 실제 번들 구성요소를 반영한 정정 고지입니다.

## 폰트와 글리프

Pretendard 폰트 파일 자체는 공개 배포 파일에 포함하지 않으며, 해당 폰트에서 생성한 게임용 한글 글리프 패치만 포함합니다. Pretendard의 SIL Open Font License 1.1은 Pretendard와 그 파생 폰트에만 적용되며, 게임 원본 리소스, 게임 이미지, 프로젝트 번역문이나 다른 패치 데이터에는 적용되지 않습니다.

## 문의

권리 관련 문의나 서드파티 고지 누락 제보는 [GitHub Issues](https://github.com/Team-JHF-Patch/wf4-kr-release/issues)로 남겨 주세요.
