# reply-marketing-sns-sample-report

![SNS 리포트 미리보기](docs/preview.png)

# 마케터의 SNS 레퍼런스 리서치, 이제 복붙 말고 리포트로 봅시다.

이 저장소는 **Codex로 만든 Instagram 레퍼런스 SNS 리포트 샘플**입니다.

마케터라면 자주 하는 일이 있습니다.

- 요즘 잘하는 브랜드 인스타그램 들어가기
- 게시일, 좋아요, 댓글 수 확인하기
- 카드뉴스인지 릴스인지 구분하기
- 반응 좋은 게시물 캡처하기
- “그래서 뭘 참고하면 좋을까?” 정리하기

문제는 이 일이 매번 반복된다는 점입니다.

그래서 이 샘플은 SNS 레퍼런스 리서치 흐름을 아래처럼 바꿔보는 실험입니다.

```text
Instagram 계정 지정
→ 기간 내 게시물 수집
→ 게시일/좋아요/댓글/유형/캡션 정리
→ 브랜드별 성과 비교
→ 게시물 이미지가 포함된 웹 리포트 생성
→ GitHub Pages / Vercel로 공유
```

## Demo

- GitHub Pages: https://mypower95.github.io/reply-marketing-sns-sample-report/
- Vercel: https://reply-marketing-sns-sample-report.vercel.app

## 이번 샘플 기준

- 리포트 제목: `2026-05-29 레퍼런스 SNS Bi-weekly 리포트`
- 수집 기간: `2026-05-18 ~ 2026-05-28`
- 플랫폼: Instagram only
- 수집 대상:
  - 응답하라 마케팅
  - 롱블랙
  - 뉴닉
  - 주말토리

## 리포트에서 볼 수 있는 것

- 브랜드별 Instagram 게시물 수
- 총 좋아요 / 평균 좋아요 / 총 댓글
- 이미지, 캐러셀, 릴스·영상 유형 구분
- 최고 성과 게시물
- 게시물별 이미지, 게시일, 좋아요, 댓글, 캡션 요약
- 브랜드별 콘텐츠 운영 포인트

좋아요 수가 비공개인 게시물은 `비공개`로 표시하고, 총 좋아요와 평균 좋아요 계산에서는 제외했습니다.

## 폴더 구조

```text
reply-marketing-sns-sample-report/
├── index.html
├── README.md
├── report-generation-prompt.md
├── data/
│   ├── 2026-05-18.json
│   └── weeks.json
├── assets/
│   └── generated/
│       └── Instagram 게시물 이미지
└── docs/
    └── preview.png
```

## 직접 열어보기

저장소를 다운로드한 뒤 `index.html`을 브라우저에서 열면 됩니다.

```bash
git clone https://github.com/Mypower95/reply-marketing-sns-sample-report.git
cd reply-marketing-sns-sample-report
open index.html
```

## 프롬프트

리포트를 생성할 때 사용한 전체 프롬프트는 아래 파일에 정리해두었습니다.

```text
report-generation-prompt.md
```

새로운 계정이나 다른 기간으로 리포트를 만들고 싶다면 이 프롬프트에서 아래 항목을 바꾸면 됩니다.

- 리포트 제목
- 수집 기간
- 수집 대상 Instagram 계정
- 비교 기준
- 배포 방식

## 왜 만들었나

이 샘플은 “비개발자도 Codex를 활용하면 반복 업무를 직접 자동화할 수 있다”는 것을 보여주기 위해 만들었습니다.

단순히 글을 대신 쓰는 AI 사용법보다, 실제 업무의 반복 흐름을 정의하고 결과물까지 만들어내는 방식에 가깝습니다.

```text
반복 업무를 찾고
→ 원하는 결과물의 형태를 설명하고
→ 데이터 수집과 정리를 맡기고
→ 바로 공유 가능한 산출물로 만든다
```

마케터에게 필요한 AI 활용은 결국 “프롬프트를 잘 쓰는 것”에서 끝나지 않고, 업무를 작은 시스템으로 바꾸는 능력이라고 생각합니다.

## 참고

- 이 저장소는 샘플 공유용입니다.
- 실제 자동화 스케줄 작업과는 별개로 관리합니다.
- Instagram 데이터는 수집 시점과 공개 여부에 따라 달라질 수 있습니다.
- 게시물 이미지 asset은 샘플 리포트 표시를 위해 저장소에 포함했습니다.
