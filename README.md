<div align="center">
  <h1>Wind Fantasy 4 한국어 패치</h1>
  <p>풍색환상 4: 성전의 종언 (Steam) 비공식 한국어 패치</p>
</div>

<div align="center">

[![릴리스][release-shield]][release-url]
[![대상][platform-shield]][repo-url]
[![상태][status-shield]][release-url]
[![권리 고지][license-shield]][license-url]

</div>

<div align="center">
  <a href="#다운로드">다운로드</a> &middot;
  <a href="#설치-방법">설치 방법</a> &middot;
  <a href="#주요-기능">주요 기능</a> &middot;
  <a href="#주의사항">주의사항</a> &middot;
  <a href="#라이선스와-권리-고지">라이선스와 권리 고지</a> &middot;
  <a href="#문의">문의</a>
</div>

---

Wind Fantasy 4(풍색환상 4: 성전의 종언) Steam 버전을 한국어로 플레이하기 위한 비공식 패치 배포 저장소입니다. 스토리 전 루트, 스킬·아이템·장비·보석 설명, 한국어 UI 이미지 41종, 한글 폰트, 화면 설정과 입력 보조 기능을 포함합니다.

이 저장소와 배포 파일은 게임 본편이나 원본 게임 리소스를 포함하지 않습니다. 사용자가 보유한 정식 Steam 설치본 위에 패치를 적용해 사용합니다.

## 다운로드

| 버전 | 배포 파일 | 크기 | 체크섬 | 변경사항 |
| --- | --- | --- | --- | --- |
| [`20261225-v6-beta-release`][latest-release-url] (공개 베타) | [`wf4-korean-patch-20261225-v6-beta-release.zip`][latest-zip-url] | `54,969,136` bytes | [`SHA256SUMS.txt`](SHA256SUMS.txt) | [릴리즈 노트][latest-release-url] |

- SHA-256: `D95AEE37E2C94BC308BDDBDE31525A310AB7F72D26ECB46751017D79510F6429`

> 배포 저장소가 `Team-JHF-Patch/wf4-kr-release`로 이전되었습니다. 이전 알파 버전(`20260814-v1-alpha`, `20260814-v2-alpha`)의 자동 업데이트 요청도 GitHub 리다이렉트를 통해 새 저장소로 자동 연결됩니다.

## 설치 방법

1. 위 표에서 `wf4-korean-patch-20261225-v6-beta-release.zip`을 내려받아 원하는 폴더에 압축을 풉니다.
2. `Wind Fantasy 4 Korean Patch Launcher.exe`를 실행합니다.
3. `Wind4.exe`가 있는 Steam 게임 폴더를 선택한 뒤 `패치 적용`을 누릅니다.
4. 이전 알파 버전에서 만든 세이브의 구 표기 이름을 갱신하려면 런처의 `세이브 복구` 기능을 사용하세요.
5. 패치를 되돌리려면 같은 런처에서 `원본 복원`을 실행합니다.

기존 `20261225-v5-beta-release` 이상 사용자는 런처의 `업데이트` 기능으로 최신 버전을 받을 수 있습니다.

## 주요 기능

패치를 적용하면 스토리 전 루트, 시스템 텍스트, 스킬·아이템·장비·보석 설명, 한국어 UI 이미지 41종, 한글 폰트, `WindConfig.exe` 한국어화와 게임 시작 시 TEAM-JHF 팀 로고 화면이 반영되며, 실행 시 표시되던 순정 효과 파일 경고 팝업이 숨겨집니다.

| 구분 | 런처 기능 |
| --- | --- |
| 게임 실행 및 설정 | `게임 실행`, `화면 설정`, `입력 / 오토` |
| 패치 관리 | `상태 확인`, `패치 적용`, `원본 복원` |
| 세이브 관리 | `세이브 검사`, `세이브 복구`(변경 전 자동 백업), `세이브 복원` |
| 지원 및 업데이트 | `진단 기록`, `오류 보고 ZIP`, `버전 정보`, `업데이트` |

<details>
<summary>화면 설정 및 입력 / 오토 상세 옵션</summary>

- 화면 설정: 표시 방식(`전체 창모드`, `창 모드`, `독점 전체화면`), 전체 화면 배율(`화면 맞춤`, `정수 배율`), 창/독점 해상도, 마우스를 게임 창 안에 가두기 옵션을 설정할 수 있습니다.
- 입력 / 오토: 키보드 카메라 조작 리맵(`dinput8.dll` 설치, 이동·확대/축소·90도 회전·기울임·층 전환, Ctrl 자동 유지)과 테스트용 보조 도구(자동 클릭 토글, 전투 즉시 승리)를 설정할 수 있습니다.
- `windconfig.exe`: 패치를 적용하면 게임 폴더의 순정 설정 도구를 백업한 뒤 개선판으로 교체하며, 런처와 같은 화면·입력 설정을 지원합니다.

</details>

## 주의사항

- 패치를 적용하거나 원본 복원, 세이브 복구를 실행하기 전에 게임을 완전히 종료해 주세요.
- 중요한 저장 데이터는 별도로 백업해 두시는 것을 권장합니다.
- 세이브 슬롯 98, 99는 게임이 자동으로 다시 쓰는 슬롯입니다.
- 공개 베타 단계입니다. 버그, 오역, 미번역이나 화면 이상을 발견하시면 런처의 `오류 보고 ZIP`과 함께 제보해 주세요.
- 비공식 한국어 패치이며 모든 PC 환경에서 동일한 동작을 보장하지 않습니다.

### 포함하지 않는 것

- Wind Fantasy 4 게임 실행 파일(`Wind4.exe`)
- 원본 게임 리소스 전체
- 사용자 저장 데이터
- 내부 번역 워크북, 테스트 로그 및 개발 중간 산출물

## 라이선스와 권리 고지

- Wind Fantasy 4(風色幻想4)의 게임 본편, 실행 파일, 원본 리소스, 상표, 캐릭터, 텍스트, 이미지, 음악, 영상 등 모든 원저작물의 권리는 Fun Yours Technology Co., Ltd. 등 각 권리자에게 있습니다. 이 프로젝트는 비공식 팬 한국어 패치이며 원저작권자와 제휴, 후원 또는 공식 승인 관계가 없습니다.
- 이 프로젝트가 작성한 런처, 패치 코드, 번역문, 런타임 데이터와 패치 데이터에는 별도 허가가 없는 한 오픈소스 라이선스가 부여되지 않습니다.
- 패치 적용과 사용으로 발생하는 문제에 대한 책임은 사용자에게 있습니다.
- 본 패치는 비공식 팬 창작물이며, 원저작권자의 요청이 있을 경우 예고 없이 배포를 중단할 수 있습니다.
- 권리 경계와 배포 패키지에 포함된 서드파티 구성요소 고지는 [LICENSES.md](LICENSES.md), [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt), [licenses/](licenses/)에서 확인할 수 있습니다.

## 문의

버그 제보, 오역·미번역 신고, 개선 의견, 저작권 관련 문의는 [GitHub Issues](https://github.com/Team-JHF-Patch/wf4-kr-release/issues)로 남겨 주세요.

[release-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf4-kr-release?style=flat-square&color=5B5BD6
[release-url]: https://github.com/Team-JHF-Patch/wf4-kr-release/releases
[latest-release-url]: https://github.com/Team-JHF-Patch/wf4-kr-release/releases/tag/20261225-v6-beta-release
[latest-zip-url]: https://github.com/Team-JHF-Patch/wf4-kr-release/releases/download/20261225-v6-beta-release/wf4-korean-patch-20261225-v6-beta-release.zip
[platform-shield]: https://img.shields.io/badge/Steam-Windows-1F2937?style=flat-square
[repo-url]: https://github.com/Team-JHF-Patch/wf4-kr-release
[status-shield]: https://img.shields.io/badge/channel-Public_Beta-0F9D58?style=flat-square
[license-shield]: https://img.shields.io/badge/rights_%26_notices-LICENSES.md-2563EB?style=flat-square
[license-url]: LICENSES.md
