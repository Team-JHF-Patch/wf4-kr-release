# 20261225-v5-beta-release

첫 공개 베타(`beta`, `latest`) 통합 릴리즈입니다. 기존 알파 기준선(`20260814-v2-alpha`) 이후 스토리·UI·용어·런타임·세이브·배포 파이프라인 전반을 통합했고, 배포 및 자동 업데이트 저장소를 `Team-JHF-Patch/wf4-kr-release`로 이전했습니다.

## 주요 변경사항

- **배포·자동 업데이트 저장소 이전**:
  - 소스 저장소를 `Team-JHF-Patch/wf4-kr-patch`(private)로, 공개 배포 저장소를 `Team-JHF-Patch/wf4-kr-release`(public)로 GitHub 공식 Transfer 이전했습니다.
  - 런처 업데이터(`DefaultRepository`)와 `launcher_version.json`의 `repository` 필드를 `Team-JHF-Patch/wf4-kr-release`로 갱신했습니다. 기존 알파(`20260814-v1-alpha`/`v2-alpha`)는 GitHub 301 리다이렉트를 통해 새 저장소로 자동 연결됩니다.
- **WF3 최신 정본 기준 스킬·아이템·장비·보석 설명 동기화 및 잔여 표기 정규화 (`v9_r4b`)**:
  - 정본 워크북 5종에서 `translation` 값이 변경된 실측 기준 행 수: `gem` 47행, `skill` 562행(설명 394행 + 습득 조건 168행), `tool` 75행, `weapon` 215행, `wearing` 106행.
  - 확장 사전(`wf4_coverage_extensions.json`): `skill_explain_short` 1,354건, `tool_explain_ext` 16키(32스팬, `FixedData_Tool.DATA` `ExplainEx`/`ExplainShort` 및 `g_aux_save_explainex`).
  - 전각 영숫자·기호(`ＨＰ`, `ＳＰ`, `０-９`, `＋`, `－`, `％`) 및 `LearnConditionExplain` 168건의 전각 구두점(`（`, `）`, `，`)을 반각으로 통일하고 `, ` / `; ` / ` (` 띄어쓰기를 복구했습니다.
  - `gem` `Explain` 6건 `내성 → 속성 저항`, `땅 속성 → 대지 속성` 통일(`gem` `id=19` `ExplainEx` `"무기에 '대지' 속성 부여"` 포함), 6원소 보석 `InlayExplain`(`id=19..24`) 짧은 각인 표기 복구, `wearing` `id=28` 원문 `MaxHP` 보존.
  - `타일 → 칸`(149건)만 커스텀 글리프 `874f`로 최소 확장했습니다(`1,082 → 1,083`자, `SHA-256: 00D8BECC…`). `꽝`/`넉`/`쏜`/`쏴` 7행은 기존 레지스트리 내 자연 표현(`쏘아`/`발사한다`/`날린다`/`익살스러워`/`여유로운`)으로 교정했습니다.
- **스토리·UI·고유명사·런타임 통합**:
  - 스토리 전 루트 L4 검수 완료(`7,514/7,514`, `93/93`), 화자·카테고리 exact/suffix 브리지 및 상태창 콜론 접두사 합성 브리지.
  - 고유 인명·지명 음차 11종 교정(WF1 계승 `아시스`/`원아`, `펜리르`, `영무`, `베루드`, `시루루`, `시구르드`, `메르세데스`, `비도니크`, `베르자크`, `카엘사하린. 니찬. 세라핌`) 및 `니이 디아노엘` 정본·구 세이브 호환 브리지(`Battle 1 니이 디아노예루 → Battle 1 니이 디아노엘`).
  - 한국어 식질 UI 이미지 41장 `append-before-index` 통합(`wfw_06.bmp` 타이틀 부제 하단 경계선 잔재 제거 포함).
  - `d3d9.dll` `wrapper_4418e0` 전투 특기·협공·도구 메뉴 고정 컬럼 정렬 훅(`140.0f`, `HRESULT` 반환 보존) 및 XEF 팝업 억제·DPI/정수 창모드 훅.
  - `dinput8.dll` 입력 리맵·카메라·보조 기능 프록시, `save_surface` v3 세이브 복구(FILETIME·크기 보존), `clean-stock` 세이브 독립 트랜잭션.
  - `build.py`에서 `runtime_exact_bridge`가 없는 빌드 경로는 `runtime_exact_legacy_ko` 글리프를 강요하지 않도록 수정했습니다.

## 포함 내용

- WF3-parity 배포 런처 3종:
  - `Wind Fantasy 4 Korean Patch Launcher.exe`
  - `windconfig.exe`
  - `Wind Fantasy 4 Korean Patch Updater.exe` (`Team-JHF-Patch/wf4-kr-release` 대상)
- 런타임 구성 요소:
  - `_runtime\wf4_patch_cli.exe` (패키지 트랜잭션·세이브 복구 CLI 백엔드)
  - `_runtime\dinput8.dll` (입력 리맵·카메라·보조 기능 프록시)
  - `_runtime\save_surface_truth.json` (v3 세이브 복구용 이름 정본)
- 패키지 페이로드: 33개 타깃(W3BP3 델타, manifest v2 트랜잭션, `v9_r4b` 기준)
  - `d3d9.dll`, `Font/16_20.fon`(`PretendardVariable.ttf` 18px AA + 전체 CP949 + `1,083`자 커스텀 글리프), `AniTexture/AniTexture.JBF`, `Texture/Texture.JBF`, `Template/TemplateData/{00,01,02}/FixedData_*.DATA` 등 KWLM 모듈·템플릿, `WindConfig.exe` 한국어화
- 안전 장치: apply/restore/save-repair 시 `Wind4.exe` `STOPPED` 게이트, 트랜잭션 백업·원복, `checksums.sha256` 무결성 검증, 세이브 크기 및 FILETIME 보존

## 검증 요약

- 오프라인 빌드 게이트 `7/7 OVERALL: PASS`, R26 독립 교차감사 `APPROVE`(Critical/High/Medium 0건), 집중 pytest 11모듈 `209 passed, 371 subtests passed`.
- 클린 클론 E2E(체크섬 `85/85`, `apply` `33/33`, `save-repair`/`save-restore` 168파일 크기·해시·FILETIME 일치, C# 런처 `--status-patch`/`--restore-patch` 원복 및 `d3d9.dll` 삭제).
- 실게임 L4 스모크 타깃 1~5 전원 `PASS`(타이틀·로드 `디아노엘`·특기 `칸` 글리프 및 `lv` 정렬·도구 반각 `HP +200` 및 `x` 정렬·상태창 `J.LV 15, 검무연격(5), 속도(20)`).

## 미포함 / 알려진 사항

- 원본 게임 파일, 저장 데이터(`Save\`), 번역 워크북, 개발 도구는 포함하지 않습니다.
- 공개 베타 단계이므로 버그·오역·미번역 화면 제보를 받습니다. 거점·월드맵 일부 화면은 추가 확인 대상입니다.
- 세이브 슬롯 98/99는 게임이 정상적으로 재작성하는 자동 슬롯입니다.
- 기존 순정 `XFile.JBF`의 `effect\提高alpha測試wm.xef` 로드 경고(`hr=80004005`)는 `d3d9.dll` 프록시가 팝업을 억제합니다.
- 버전·라이선스 정책은 저장소 `VERSIONING.md`, `LICENSES.md`, `THIRD_PARTY_NOTICES.txt`를 참고하세요.

## 배포 자산 정보

- 배포 파일: `wf4-korean-patch-20261225-v5-beta-release.zip`
- 파일 크기: `54,924,656` bytes (`54924656`)
- SHA-256: `A7AAEF975925C6F765784778A0D9D3C05D2723F1C9DCCA42D9698AC07299D324`
- ArtifactId: `AABC1ECB99830816C975EF3C7A9BE900AC0DA1A4616F447F9A90D2A22F980FAE`
- Source tag: `20261225-v5-beta-release` (`5cb31a7021c50c5c0f0ec03f901d169e6d6dd1c2`)
- 체크섬 파일: `SHA256SUMS.txt`
