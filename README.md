# murmir-bot

This page identifies the automated requests sent by **murmir**, a student project building a mobile audio guide for museum artworks.

## What it does
- Looks up public information about artworks and artists (e.g. Wikidata, Wikipedia, museum collection pages and public open-data APIs).
- Uses the facts only to write short audio guide text. Source text is not republished.

## How it behaves
- User-Agent: `murmir-fetch/0.1 (+https://github.com/chictimin/murmir-bot)` (research tools use `murmir-research/0.1`).
- At least 2 seconds between requests to the same host; low daily volume.
- Respects robots.txt and published API terms.
- Does not retry on 403, 404 or bot challenges, and never changes its User-Agent to get around a block.

## Contact
If these requests cause any problem for your site, please open an issue in this repository and we will stop or adjust them.

---

# murmir-bot (한국어)

**murmir**(미술관 작품 오디오 가이드를 만드는 학생 프로젝트)가 보내는 자동 요청을 알리는 페이지입니다. 작품 · 작가에 관한 공개 정보를 조회해 짧은 해설의 사실 근거로만 쓰고, 원문을 다시 게시하지 않습니다. 같은 사이트에는 최소 2초 간격으로 보내며, 403 · 404 · 봇 확인 화면은 다시 보내지 않습니다. 문제가 있으면 이 저장소에 이슈를 남겨 주세요.
