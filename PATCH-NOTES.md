# 시행령 공포(상한 103% 연동·약 70,568원) 대응 패치 초안 — 배포 금지(공포 전)

- 만든 때: 2026-12-26 18:16 KST (라운드24 합의)
- 상태: **초안. gh-pages에 병합·배포하지 않음.** 브랜치 `decree-70568-draft`에만 보관.
- 적용 조건(모두 충족돼야 반영):
  1. 국가법령정보센터 고용보험법 시행령 제68조 **공포된 원문**에서 기초일액 상한 변경 확인 (관보 공고일·대통령령 번호 기록)
  2. 부칙의 **시행일·적용 시점**(2027-01-01 이후 이직자부터인지) 원문 확인
  3. (주간) 고용24 공지도 같은 내용인지 교차 확인
- 반영 순서:
  1. `apply_decree_patch.py`의 6번 항목 `YYYY-MM-DD`를 공포 확인일로 바꿔 `deploy-site/index.html`에 적용(또는 같은 변경을 `prototype/index.html`에 반영 후 `build_site.py`로 재빌드)
  2. `git push origin main gh-pages` → Pages 빌드 후 라이브 200·문구 확인
  3. `sitemap.xml` lastmod 갱신, Google Search Console 색인 재요청(URL 검사 → 색인 생성 요청)
  4. 지식iN 초안 3건(`work/warroom-1226-1000/kin-drafts-2026-12-26.md`)의 "공포 전" 문구를 공포 내용으로 교체
  5. 프로젝트 56 상태·기록 갱신
- 이 브랜치는 공포 확인 전까지 열지 않는다.

## 라운드25(2026-12-27) 추가 확인 항목 (뮤즈 제안)
- 6. 부칙의 **소급 적용 여부**를 따로 확인 — 2027-01-01 이후 이직자에게 새 상한이 적용되는지(페이지 문구의 핵심).
- 7. 이미 게시된 지식iN 답변이 있으면 **수정 가능 여부**를 그때 같이 확인.
- 8. 2026-12-27 main(`00dcdfe`)에서 JSON-LD(FAQPage) 추가됨 — FAQ 문구를 고치면 **prototype/index.html을 패치한 뒤 `build_site.py`로 재빌드**해서 JSON-LD가 자동으로 다시 생성되게 할 것(deploy-site만 직접 패치하면 JSON-LD에 '공포 전' 문구가 남음).
- 9. 패치 브랜치 `decree-70568-draft`(ae7d447)는 558f518 기준이므로, 공포 시 main(`00dcdfe`) 기준으로 리베이스/재적용 필요.

## 라운드26(2026-12-27 18:00) 추가 확인 항목 (클로드 제안)
- 10. 공포 후 숫자·문구가 들어가는 곳을 **한꺼번에** 바꿀 것: 본문 FAQ, JSON-LD FAQPage(본문 FAQ 문구가 한 번 더 들어 있음), `<title>`, meta description, `og:title`·`og:description`·`og:image:alt`, `twitter:title`·`twitter:description`. 하나만 바뀌면 검색 결과·미리보기와 본문 숫자가 달라짐.
- 11. 반영 뒤 순서에 `sitemap.xml` lastmod 갱신 → GSC URL 검사 '색인 생성 요청'(재색인)까지 포함.
- 12. 색인·재색인 이력: 12-26 16:04:33 Googlebot 스마트폰 크롤링 → 색인 생성됨(초기 버전). 12-27 18:19 `색인 생성 요청` 재요청(FAQ·SEO 보강본 반영 목적). 공포 패치 뒤 재요청은 그 다음 단계.

## 라운드27(2026-12-28 10:00) — main 68b2029 기준 리베이스 (ae7d447 대체)
- 이 브랜치의 이전 커밋 ae7d447(558f518 기준)을 main `68b2029` 위로 리베이스했다. **병합·배포 아님(초안 전용).**
- `work/warroom-1228-1000/decree-patch/apply_decree_patch_v2.py`로 main index.html(22,913B)에 적용 → 22,641B.
  - v1은 본문 HTML만 바꿨지만(JSON-LD FAQPage 문구가 '공포 전'으로 남음), v2는 HTML 6곳 + JSON-LD FAQPage 2곳(같은 문구)을 함께 바꿔 index.html 안에 '공포 전' 0회·JSON-LD 파싱 ok.
- ★ 아직 남은 작업(공포 확인 후):
  1. 공포 원문에서 확정할 값: **대통령령 번호·공포일(YYYY-MM-DD)·시행일·부칙 경과조치·확정 상한액**(개정안 산식 117,614.4×60%=70,568.64원 — 원 미만 처리 방식에 따라 70,568 또는 70,569).
  2. `YYYY-MM-DD` 자리(기준 확인일)를 공포 확인일로 채운다.
  3. **서브페이지 3개(`dec-vs-jan/`·`contract-end/`·`part-time/`)는 아직 '공포 전' 문구가 그대로**다. `work/seo-auto-1227/build_seo.py`의 페이지 데이터(문구)를 공포 내용으로 고쳐 재생성(또는 서브 HTML+JSON-LD 일괄 교체). 대상: 각 페이지 meta/og:description·twitter:description·Article description의 '시행령 공포 전 안내' 문구, 본문 '2026년 12월 27일 기준 아직 공포 전…' 문단, 상한 68,100원·역전(380원) 문단, FAQ, JSON-LD Article description·FAQPage.
  4. main 하단 '기준 확인일 2026-12-26'과 서브 3개 '기준 확인일 2026-12-27' 불일치 → 패치 때 공포 확인일로 전 페이지 통일.
  5. 반영 순서: 서브 문구 수정(`build_seo.py`) → main 패치(`apply_decree_patch_v2.py`) → 커밋 → main·gh-pages 푸시 → `verify_seo.py live` → IndexNow → GSC 4개 URL 색인 생성 요청 → 지식iN 초안 3건 '공포 전' 문구 교체 → 미니앱 project 56 갱신.
- 2026-12-28 10:00 시점: 국가법령정보센터 현행 = 대통령령 제36588호(시행 2026-9-18) 그대로, 캣벨(12-28 09:00 확인) = '공포 미정'. 12-29(화) 국무회의 상정 예정 단서(비공식 보도) → 확인 창 12/29 18:00·12/30 10:00.
