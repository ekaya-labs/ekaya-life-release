# ekaya-life-release

Ekaya Life 배포용 레포입니다 — 소스코드는 없고, Windows 설치본(Releases)과 개인정보처리방침 페이지만 올라갑니다.

## 다운로드 (Windows)

[최신판](../../releases/latest)에서 받으세요. 판마다 릴리스가 하나씩(`v{버전}`) 있습니다.

| 파일 | 무엇 |
|---|---|
| `EkayaLife_Setup_v<버전>.exe` | 설치본 |
| `EkayaLife_v<버전>_Portable_x64.zip` | 설치 없이 푸는 포터블판 |
| `SHA256SUMS` | 내려받은 파일 확인용 해시 |

Android판은 이 레포로 내지 않습니다.

### winget

```
winget install EkayaLabs.EkayaLife
```

**winget 첫 등록이 심사 중이라 아직 동작하지 않습니다**([winget-pkgs#486394](https://github.com/microsoft/winget-pkgs/pull/486394)).

## 자동 업데이트

설치된 앱은 고정 릴리스 `latest`의 `latest.json`으로 새 판을 확인합니다. 새 판을 게시하면
[`promote-on-publish.yml`](.github/workflows/promote-on-publish.yml)이 이 포인터를 그 판으로 옮깁니다.
`latest` 릴리스는 지우지 않습니다.

## 개인정보처리방침

https://ekaya-labs.github.io/ekaya-life-release/privacy/
