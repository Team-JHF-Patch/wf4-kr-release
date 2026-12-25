# 20261225-v6-beta-release

직전 공개 베타(`20261225-v5-beta-release`) 기준선 위에 `TEAM-JHF` 팀 로고 스플래시 스크린을 추가한 공개 베타(`beta`, `latest`) 릴리즈입니다.

## 주요 변경사항

- **팀 로고 스플래시 스크린 추가 (`TEAM-JHF`)**:
  - 게임 실행 시 `TITLE\logo_01.bmp`(Fun Yours)와 `TITLE\logo_02.bmp`(風色幻想4) 사이에 `TEAM-JHF` 스플래시(`TITLE\logo_team_jhf.bmp`, 800×600 24bpp BI_RGB, 30프레임 약 2.70초, 총 89프레임)를 표시합니다.
  - `d3d9.dll`에 `XC_PackFile_JBF::GetFile`(RVA `0x0002BE60`) 인라인 훅과 PackBits-style 바이트 RLE로 압축된 정본 자산을 내장해 `Ani.JBF`, `AniTexture.JBF`, `Game.ini` 수정 없이 동작합니다.
  - `<game_dir>\_runtime_patch\splash\` 또는 `tooling\assets\splash\` 경로에 외부 파일이 있으면 외부 파일을 우선 로드하며, 환경변수 `WF4_SPLASH_OVERRIDE_ENABLED=0`으로 비활성화할 수 있습니다.
  - `XC_PackFile_JBF::GetFile`(RVA `0x0002BE60`), `operator new`(RVA `0x001C7044`), `operator delete`(RVA `0x001C706F`) 프롤로그 검증이 실패하면 fail-closed로 원본 경로를 유지하며, PE 마커(`WF4_CAP_SPLASH_OVERRIDE_V1`, 자산 SHA-256)로 무결성을 봉인합니다.
- **직전 `20261225-v5-beta-release` 기준선 유지**:
  - `Team-JHF-Patch/wf4-kr-release` 자동 업데이트 경로, WF3 최신 정본 동기화(`1,083`자 커스텀 글리프 `PretendardVariable.ttf` 18px AA, `registry_sha256: 00D8BECC…`), 스토리 전 루트(`7,514/7,514`), 한국어 식질 UI 이미지 41장(`wfw_06.bmp` 타이틀 부제 하단 경계선 잔재 제거본 `A0CD44AA…`, `AniTexture.JBF` `AE4EE90C…` 포함), `wrapper_4418e0` 메뉴 컬럼 정렬, `dinput8.dll` 리맵, `save_surface` v3 세이브 복구 등 33개 타깃 구성을 그대로 유지합니다.

## 포함 내용

- WF3-parity 배포 런처 3종:
  - `Wind Fantasy 4 Korean Patch Launcher.exe`
  - `windconfig.exe`
  - `Wind Fantasy 4 Korean Patch Updater.exe` (`Team-JHF-Patch/wf4-kr-release` 대상)
- 런타임 구성 요소:
  - `_runtime\wf4_patch_cli.exe` (패키지 트랜잭션·세이브 복구 CLI 백엔드)
  - `_runtime\dinput8.dll` (입력 리맵·카메라·보조 기능 프록시)
  - `_runtime\save_surface_truth.json` (v3 세이브 복구용 이름 정본)
- 패키지 페이로드: 33개 타깃(W3BP3 델타, manifest v2 트랜잭션, `generation_id: DB4057C7…`)
  - `d3d9.dll`(`2,315,264` bytes, `TEAM-JHF` 스플래시 훅 내장), `Font/16_20.fon`(`PretendardVariable.ttf` 18px AA + 전체 CP949 + `1,083`자 커스텀 글리프), `AniTexture/AniTexture.JBF`, `Texture/Texture.JBF`, `Template/TemplateData/{00,01,02}/FixedData_*.DATA` 등 KWLM 모듈·템플릿, `WindConfig.exe` 한국어화
- 안전 장치: apply/restore/save-repair 시 `Wind4.exe` `STOPPED` 게이트, 트랜잭션 백업·원복, `checksums.sha256` 무결성 검증, 세이브 크기 및 FILETIME 보존

## 검증 요약

- 집중 단위 테스트 7개 모듈: `50 passed, 1 skipped, 163 subtests passed` (`test_wf4_splash_override` 포함; `skipped` 1건은 기존 라이브 DLL 로더 조건).
- 오프라인 빌드 게이트(`validate_wf4_build_gates.py --skip-unittest`, 31개 비-UI 타깃 기준 `id=14861A35…`): `7/7 OVERALL: PASS`.
- Stage 2 패키지 빌드(UI 이미지 2개 아카이브 포함 33개 타깃): `generation_id=DB4057C7A9E24DF517B9BF1C78794EB955FCA12EEF6ED7BEA9168D94BFAE6A9B`, `d3d9.dll` PE 마커 3종(`WF4_CAP_SPLASH_OVERRIDE_V1`, `logo.ant`/`logo_team_jhf.bmp` SHA-256) 각 `count=1`, `AniTexture.JBF` `wfw_06.bmp` 수정본(`A0CD44AA…`) 포함 확인.
- 격리 QA 환경(`wf4_qa_env_20261223`, 외부 `splash\` 미배치) `wf4_freefall` L4 실기 검증: `source=embedded`로 `title\logo.ant`(`17,814 B`) 및 `title\logo_team_jhf.bmp`(`1,440,054 B`) 서빙 로그와 `logo_01 → TEAM-JHF → logo_02 → 타이틀` 시퀀스 및 실기 육안 확인 완료.

## 미포함 / 알려진 사항

- 원본 게임 파일, 저장 데이터(`Save\`), 번역 워크북, 개발 도구는 포함하지 않습니다.
- 공개 베타 단계이므로 버그·오역·미번역 화면 제보를 받습니다. 거점·월드맵 일부 화면은 추가 확인 대상입니다.
- 세이브 슬롯 98/99는 게임이 정상적으로 재작성하는 자동 슬롯입니다.
- 기존 순정 `XFile.JBF`의 `effect\提高alpha測試wm.xef` 로드 경고(`hr=80004005`)는 `d3d9.dll` 프록시가 팝업을 억제합니다.
- 외부 디스크 오버라이드(`source=disk`) 경로는 별도로 실기 테스트하지 않았으며, 배포 기본 경로는 `d3d9.dll` 내장 RLE 폴백(`source=embedded`)입니다.
- 버전·라이선스 정책은 저장소 `VERSIONING.md`, `LICENSES.md`, `THIRD_PARTY_NOTICES.txt`를 참고하세요.

## 배포 자산 정보

- 배포 파일: `wf4-korean-patch-20261225-v6-beta-release.zip`
- 파일 크기: `54,969,136` bytes (`54969136`)
- SHA-256: `D95AEE37E2C94BC308BDDBDE31525A310AB7F72D26ECB46751017D79510F6429`
- ArtifactId: `2E27F224A2069C300871E94A92F545706ED2D814CD4096CBA56DF083F4D9EEFF`
- Source tag: `20261225-v6-beta-release` (`89d42bc8ee795381ccae6263da9ad37155a6ef81`)
- 체크섬 파일: `SHA256SUMS.txt`
