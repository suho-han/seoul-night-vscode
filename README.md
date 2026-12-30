<p align="center"><img src="images/icon.png" width="128" alt="Seoul Night 로고"></p>

# Seoul Night for VS Code

서울의 밤을 담은 VS Code 다크 테마입니다. 기와빛 밤하늘 위에 한지색 글씨와 단청의 색을 올렸습니다.

A dark theme inspired by Seoul at night, covering the workbench, syntax, diff and terminal colors.

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=suho-han.seoul-night"><img src="images/install-in-vscode.png" height="92" alt="Install this theme in VS Code"></a>
</p>

![편집기와 터미널](images/workspace.png)

![변경 비교](images/diff.png)

## 설치

1. VS Code 확장 탭에서 **Seoul Night**을 검색해 설치합니다. [마켓플레이스](https://marketplace.visualstudio.com/items?itemName=suho-han.seoul-night)에서 바로 설치해도 됩니다.
2. **Preferences: Color Theme**에서 **Seoul Night**을 고릅니다.

터미널에서는 이렇게 설치합니다.

```bash
code --install-extension suho-han.seoul-night
```

`.vsix` 파일은 [릴리스](https://github.com/suho-han/seoul-night-vscode/releases)에 있습니다.

## 추천 글꼴

미리보기의 코드와 터미널은 [Monoplex CJK Nerd Font](https://github.com/y-kim/monoplex/releases)입니다. 따로 설치한 뒤 `settings.json`에 넣으세요.

```json
{
  "editor.fontFamily": "Monoplex CJK Nerd Font",
  "terminal.integrated.fontFamily": "Monoplex CJK Nerd Font"
}
```

## 팔레트

서울대표색 10을 어두운 화면에 맞게 밝힌 색에 네 가지를 더했습니다. 서울시 공식 색값은 아닙니다.

| 이름 | 색 | 쓰임 |
| --- | --- | --- |
| 기와진회색 | `#11151e` | 바탕 |
| 삼베연미색 | `#ebe6da` | 본문, 변수 |
| 한강은백색 | `#b9c2d2` | 연산자, 구두점 |
| 돌담회색 | `#8b96ad` | 주석 |
| 단청빨간색 | `#f5837a` | 키워드, 제목 |
| 남산초록색 | `#92d48f` | 문자열 |
| 서울하늘색 | `#78bbf7` | 함수, 링크, 커서 |
| 은행노란색 | `#f0ca6b` | 숫자, 상수 |
| 꽃담황토색 | `#e8aa72` | 매개변수 |
| 고궁갈색 | `#cfa988` | 매크로, 문서 태그 |
| 단청 옥색 | `#6fd3c0` | 타입, 클래스 |
| 스카이코랄 | `#f9a48f` | `this`/`self`, HTML 태그 |
| 네온 보라 | `#b9a5f7` | `true`/`null`, 데코레이터 |
| 벚꽃 분홍 | `#f59cc3` | 이스케이프, 정규식 |

## 다른 앱

- [Seoul Night for Orca](https://github.com/suho-han/seoul-night-orca)

## 라이선스

MIT
