# company-public

BRND 공개 자료. Claude Code 플러그인 마켓플레이스를 겸한다.

## 플러그인

| 플러그인 | 설명 | 저장소 |
|---|---|---|
| `x-viral` | 북미(US) X 바이럴 초안 작성기: 독자 인터뷰, 계정 세팅, 참고 글 분석, 글·스레드·답글·인용 작성과 윤문, 2주 실험표. 초안만 만들고 게시는 사람이 직접 한다 | [brnd-corp/x-viral](https://github.com/brnd-corp/x-viral) |

## 저장소 구조

- `x-viral/`: [brnd-corp/x-viral](https://github.com/brnd-corp/x-viral) git submodule. 받을 때 `git clone --recurse-submodules https://github.com/brnd-corp/company-public.git`, 최신으로 올릴 때 `git submodule update --remote x-viral`.
- `.claude-plugin/marketplace.json`: 플러그인 설치는 GitHub 저장소를 직접 가리킨다(submodule 을 받지 않아도 설치된다).

## 설치

```bash
claude plugin marketplace add brnd-corp/company-public
claude plugin install x-viral@company-public
```

설치 뒤 `/x-viral` 로 시작한다.
