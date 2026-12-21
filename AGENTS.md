# Remote Access Watch 작업 지침

## 먼저 읽을 것

1. `README.md` : 무엇을 하는 제품인지, 설치·제거·개발 명령.
2. `docs/architecture.md` : 상태 앱과 root 감시 엔진의 경계, 복구 제한, 설치 파일 위치.
3. `SECURITY.md` : 보안 경계. 복구 동작을 건드리기 전에 읽는다.
4. 릴리스 기록은 `docs/releases/`(원장 `release-ledger.json`, 버전별 검증 문서)와 `CHANGELOG.md`에 있다.

## 확인 명령

- `python3 -m unittest discover -s tests -v` : 감시 엔진(`watchdog/watchdog.py`) 테스트. 저장소 맨 위에서 돌린다.
- `cd app/RemoteAccessWatch && swift test` : 메뉴 막대 앱 테스트.
- `python3 scripts/release_ledger.py check --project-root .` : 릴리스 원장과 README 표가 맞는지 검사(읽기만 한다).

## 규칙

- 복구 범위를 넓히지 않는다. Mac 재부팅, Wi-Fi 전원 토글, 임의 명령 실행, 외부 메신저·서버 전송은 넣지 않는다(`SECURITY.md`, `docs/architecture.md` "의도적으로 제외한 범위").
- 공개 저장소다. 개인 경로, 계정, 인증서·Apple ID·앱 전용 암호, 실제 로그를 코드나 문서에 넣지 않는다.

## 함정

- `README.md`의 `<!-- project-release-ledger:start -->`와 `end` 사이는 자동으로 만드는 표다. 손으로 고치지 않는다. `docs/releases/release-ledger.json`을 고친 뒤 `python3 scripts/release_ledger.py sync --project-root .`로 다시 만들고 `check`로 확인한다. 이 표는 README의 첫 일반 `##` 절보다 앞에 있어야 검사를 통과한다.
- 버전은 `VERSION` 파일이 기준이다(패키징 스크립트가 읽어 앱과 안내문에 넣는다). `config/policy.example.json`의 `product_version`과 `app/RemoteAccessWatch/scripts/build-macos.sh`의 기본값에도 같은 버전이 적혀 있으니 올릴 때 함께 보고, `CHANGELOG.md`와 릴리스 원장에도 적는다.
- `scripts/install.sh`, `uninstall.sh`는 sudo로 이 Mac에 실제 설치·제거를 한다(root launchd 작업 등록 포함). 확인용으로 돌리지 않는다.
- `scripts/notarize-release.sh`는 Developer ID 서명과 Apple 공증 제출까지 한다. 릴리스 관리자가 돌린다. `scripts/package-release.sh`는 로컬 패키지만 만든다(서명 값을 주지 않으면 ad-hoc 서명).
- `dist/`, `app/RemoteAccessWatch/.build/`, `app/RemoteAccessWatch/dist/`는 생성물이다(git에 올리지 않는다).
- `packaging/README.txt`는 배포 압축 파일에 들어가는 안내문이다. `__VERSION__`은 패키징할 때 바뀌므로 그대로 둔다. 설치·제거 방법을 바꾸면 `README.md`와 이 파일을 같이 고친다.
