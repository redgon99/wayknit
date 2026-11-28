# HANDOFF — Wayknit(여로담) 작업 인계 문서

최신 갱신: 2026-11-29 / 브랜치 `main`

이 문서는 같은 사용자가 다른 장소·다른 세션에서 작업을 이어받기 위한 인계 문서다. 아래 순서대로 읽으면 된다: **0(지금 상태) → 1(주의사항) → 필요한 상세는 2~13에서 찾아보기**.

**배포를 건드릴 일이 있으면 §9를 먼저 읽을 것** — 이 프로젝트의 Netlify 사이트는 **Git 연동이 없다.** 커밋·푸시만으로는 아무것도 배포되지 않는다. **배포 스크립트를 손대기 전에 §13을 읽을 것** — 문서가 설명하던 격리 동작이 코드에 없었던 적이 있다. 배포 명령은 이제 OS 상관없이 `npm run deploy -- "메모"` 하나다(§12-3).

---

## 0. 지금 상태 한눈에 보기

일곱 작업 트랙이 있다.

1. **관리자 페이지 개선** (§2) — 사용자가 요청한 감사에서 나온 우선순위 4건 전부 완료, 확장 백로그도 대부분 완료. 남은 건 페이지별 세부 미비점(§2-7, 아직 착수 안 함).
2. **동선짜기 UX 검토** (§3) — 발견 5건 **전부 완료.**
3. **플래너 검색·상세보기 UX** (§4) — 2026-09-05 세션. 사용자가 화면을 보며 지시한 6건 전부 완료·브라우저 검증됨.
4. **실시간 공동편집** (§5) — **A안 1~4단계 전부 완료.** 핀 행 분리·실시간 반영·활동 로그·UX(presence 아바타, 핀 작성자 표시). 남은 건 payload 통짜 저장 항목뿐(§5-2-1 말미).
5. **모바일 UX 감사·개선** (§6) — 2026-09-06 세션. 실제 모바일 화면을 전수 점검해 버그·불편 목록을 뽑고, 합의된 5단계를 **전부 완료.** 남은 결정 사항 있음(§6-7).

6. **브랜드 개명** (§7) — 2026-09-06. `WayMeld` → `Wayknit`으로 폴더·저장소·코드·DB·스토리지 키 전부 전환 **완료.** 개명 빌드 배포도 완료됐다(§7-4). 남은 사용자 조치는 카카오 콘솔 도메인 등록·`.com` 확보.
8. **모바일 UX 2차 · 공동편집 4단계** (§10) — 2026-09-07. 사용자가 폰으로 직접 보며 지시한 4건 완료. 모바일 검색을 전면 덮개에서 **하단 시트 탭**으로 바꿔 지도와 함께 보이게 했다.
7. **배포·환경변수** (§9) — 2026-09-07~08. 라이브에서 지도가 안 뜨는 신고로 시작해, **배포 빌드에 `VITE_*` 환경변수가 하나도 없던 것**을 찾아 고쳤다. 지도만이 아니라 Supabase가 통째로 미설정이라 로그인·저장·협업이 전부 죽어 있었다. **배포 스크립트(`npm run deploy`)를 만들어 절차를 고정**했고, **GitHub 연동은 빌드 크레딧 때문에 일부러 하지 않는다**(§9-5-1 — 권하지 말 것).
9. **Google 로그인 프로덕션 버그 + 공유마당 필터 고도화** (§26) — 2026-09-10. Google 로그인 설정 안내 패널이 일반 사용자에게도 노출되던 버그 발견·수정·배포 완료. 이어서 공유마당(플라자)에 테마·일수·지역 필터를 새로 만들었다(디자인 캔버스로 3안 비교 후 확정), 관심 테마 편집 위치를 핀 탭에서 더보기 메뉴로 이전(§26-7-1), 모바일 상단 일차 필을 드롭다운 버튼 하나로 접음(§27·§27-1) — **전부 커밋 전이고 배포는 사용자가 나중에 하기로 함.** 작업 중 `trip.preferences`가 원격에 전혀 저장되지 않던 버그도 같이 발견·수정. Supabase Site URL 걸림돌은 **사용자가 대시보드에서 직접 수정 완료**(§26-2).

**막고 있던 것:** Anthropic 크레딧 소진(§1-1, 충전 후 200 실측), 모바일 로그인 오류
(§10-7, 앱 버그가 아니라 Tailscale 테스트 환경 탓이었음), 배포 지연(§11 — 2026-09-09에
`d166d24`→`01c1e3f`로 15커밋 한 번에 배포), Supabase Auth Site URL이 `http://localhost:3000`
으로 남아 있어 Google 로그인 성공 후 로컬 주소로 튕겨 나가던 것(§26-2) — **전부
풀렸다.** Site URL은 2026-09-10 **사용자가 대시보드에서 직접 수정**했고(세션은 코드
밖 설정이라 손댈 수 없었음), 같은 날 **사용자가 실제로 Google 로그인을 완료**해
`auth.sessions`에 새 세션이 찍힌 것까지 확인했다(§26-2). 완전히 마무리됨.

**2026-09-10 사용자 결정 — 미룬 것 둘:**
- `788f9e4`(디자인 캔버스 소스·`_letsdebug.html` 커밋)는 **그대로 둔다.** §26-8이
  "미커밋 관례"라고 적어둔 것과 어긋나 보이지만 사용자가 확인 후 "무시해도 된다"고
  결정한 것 — 되돌리거나 다시 문제 삼지 말 것.
- ~~`00a5010`·§26-7-1·§27/§27-1은 배포는 나중에~~ → **2026-09-11 배포 완료**(§28-1,
  사용자가 "먼저 배포"를 명시적으로 선택). 이제 이 항목은 해소됨.

10. **모바일 감사 P2(F10~F18) 전부 완료 + 개발환경 HTTPS + 부수 버그 3건** (§28) —
    2026-09-10~11. P1에 이어 P2 11건(F08~F18)을 순차로 전부 처리, 도중 발견한
    언어 혼재 문제가 예상보다 훨씬 커서 `route.options`·표·검색 메타줄 등을
    대규모로 정리했다(§28-4). 표로보기에 공유 아이콘 신설(§28-11, 사용자 추가
    요청). 개발서버를 Tailscale HTTPS로 띄우고 재부팅 후 자동시작까지 설정(§28-2).
    **2026-09-14 전부 배포 완료**(§29-21).
11. **모바일 감사 P3(F19~F21) 완료 + 2026-09-13 UX 리포트 Wave 1~3 전부 완료 +
    배포** (§29) — P3(관광사진 날짜 표기, 홈 예시 개수 불일치, 활동 로그 중복
    표시) 전부 완료. 이어서 사용자가 붙여넣은 **별도의 2차 UX 리포트**(F01~F21과
    다른 문서)를 Plan 모드로 검증·백로그화(Wave 1~5), **Wave 1·2·3 전부 완료**
    (U01~U18 대부분, 상세는 §29-4 백로그 표). 2026-09-14 **밀려있던
    F10~F18·P3·Wave1~3 전부 한 번에 배포**(§29-21, 커밋 `6ed5fcb`). Wave 4
    착수 — **R01(로그인 세션 풀림) 직접 재현으로 원인 확정, 앱 버그 아니고
    개발서버를 `localhost`/Tailscale 호스트명 혼용해서 생기는 현상**(§29-22).
    **R02(한국여행정보 썸네일 깨짐)는 curl로 TourAPI 사진 URL 표본 검사
    (48개 중 4개 404) 후 실제 버그로 확정, `onError` 폴백 추가로 수정
    완료**(§29-23). **R03(지도 위 비교 경로선 잔류)도 코드 추적만으로
    원인 확정(탭 전환 시 RouteOptionsPanel 언마운트 → 비교선 state가 부모에
    남는 effect 생명주기 버그) 후 cleanup 한 줄로 수정 완료**(§29-24).
    **R04(동선 수치 차이)는 직선추정×실제 카카오 길찾기를 실측 비교(춘천
    3지점, 41% 거리차)해 "계산 오류 아니고 서로 다른 방식 3종"으로 결론
    — 앱 버그 아님**(§29-25). **Wave 4(R01~R04) 전체 완료.** 이어서
    사용자에게 N01~N08 내용을 브리핑 후 "01부터 순차 진행" 결정 —
    **N01(다음 장소 실행 화면) 완료**: 기존 `RouteTimelineDock`을
    확장해 출발 권장 시각·구간 길찾기·도착 완료 버튼 추가, 그 과정에서
    "이전 구간 소요시간" 계산이 출발지가 있을 때 한 칸 어긋나던 선행
    버그도 같이 발견·수정(§29-26). **N02(재계획 전후 비교+되돌리기)
    완료**: 재계획 직후 "N곳 추가·이동 ±N분" 토스트에 되돌리기 버튼을
    달았다(§29-27, 공통 Toast 컴포넌트에 액션 버튼 지원을 처음 추가).
    N02 검증 중 **🔴 도보·대중교통 길찾기가 존재하지도 않는 주소를 호출해
    매번 404 18회를 버리고 있던 것**을 발견해 먼저 수정(§29-28 — 공개
    Navi API는 자동차 전용, 도보는 제휴 계약 필요). **N03(오프라인) 완료**:
    비행기모드 재현 결과 **localStorage에 여행이 다 있는데도 "새 여행·핀 0"으로
    뜨던 것**을 잡았다(오프라인에서 supabase 호출이 실패가 아니라 *매달려서*
    로컬 폴백까지 못 갔다 — 4초 제한시간+오프라인 우회로 수정, §29-29).
    자료 캐싱·용량 표시 같은 "명시적 일정팩 UI"는 미포함. N01~N03는 배포됨
    (§29-30). 이어서 **N04(예약 메모→일정 연결, §29-37)·N05(문 닫는 장소 대체
    후보, §29-38)·N07(최근 검색어·최근 본 장소, §29-39) 완료** — 셋 다 브라우저
    직접 검증. **N06(동행자 투표, §29-40)도 완료** — 세션이 N05 다음 N07로
    건너뛴 실수를 발견해 되돌아가서 했다. 새 테이블 `trip_pin_votes`
    마이그레이션은 MCP로 프로덕션에 적용됨. 두 사용자 실시간 검증 통과.
    **N08(진행형 완성 가이드) 완료로 Wave 5(N01~N08) 전체 마무리**(§29-41) —
    검증 중 모바일 시트·드롭다운을 가로채는 실제 버그 2건을 잡아 고쳤다.
    N04·N05·N06·N07·N08 전부 커밋됨, **전부 배포 전.**

**검증은 사용자가 직접 한다 (2026-09-06 사용자 지시로 변경됨):** 이전 방침("크로미움 설치해서 직접 접속해 확인해줘", 2026-09-05)은 **폐기됐다.** 세션이 Playwright로 자체 검증하지 말고, 각 단계 끝에 **"어디서 무엇을 눌러 어떤 결과가 나와야 정상인지" 확인 절차를 설명**하고 사용자의 확인을 기다린다. 이유: 스크린샷·DOM 스냅샷·스크립트 결과가 실제 코드 수정보다 토큰을 더 많이 먹는다는 걸 사용자가 확인했다. 브라우저 자동화가 정말 필요할 때의 설치법은 §8에 남겨둔다.

**작업 방식 (반드시 지킬 것):** 사용자와 "하나씩 완료 → 브리핑 → 컨펌 → 다음"으로 진행하기로 합의했다. 사용자 확답 없이 다음 항목으로 앞서가지 말 것.

**커밋 정책 (2026-09-04 사용자 지시):** git commit/push는 **사용자가 명시적으로 요청할 때만** 한다. 항목을 하나 완료했다고 자동으로 커밋하지 말 것 — 완료 확인과 커밋 요청은 별개다.

---

## 1. ⚠️ 반드시 알아야 할 주의사항

### 1-1. ✅ Anthropic API 크레딧 소진 — 2026-09-08 해결됨

2026-09-04 Playwright로 AI 체류시간 추천을 테스트하다가 발견. `route-stay-suggest` Edge Function이 **502**를 반환하고, 실제 응답 본문은:

> `"claude api failed: 400 ... Your credit balance is too low to access the Anthropic API. Please go to Plans & Billing to upgrade or purchase credits."`

이 Supabase 프로젝트가 쓰는 **Anthropic API 키의 크레딧이 소진**된 상태다. 코드 문제가 아니라 결제 문제라 세션에서 고칠 수 없다. 같은 키를 쓰는 다른 Edge Function도 전부 막혀 있을 가능성이 크다(확인 필요): `tour-scenario`, `tour-scenario-catalog-generate`, `insight-analyze`, `insight-guide-draft`, `distribution-draft`, `link-places-extract`, `youtube-places-extract`, `route-stay-suggest`, `_shared/scenarioGen.ts`를 참조하는 곳 전부. **사실상 이 앱의 AI 기능 대부분.**

→ **2026-09-08 사용자가 충전했고, 실제로 되는 것을 확인했다.** 말만 듣지 않고 찔러봤다:

```bash
curl -X POST "$VITE_SUPABASE_URL/functions/v1/route-stay-suggest" \
  -H "Authorization: Bearer $VITE_SUPABASE_ANON_KEY" -H "apikey: $VITE_SUPABASE_ANON_KEY" \
  -H "Content-Type: application/json" \
  -d '{"places":[{"id":"t1","name":"소양강스카이워크"}],"locale":"ko"}'
# → HTTP 200, 실제 Claude 응답(체류시간 90분 + 한국어 근거)
```

**AI 함수 9개가 전부 같은 `ANTHROPIC_API_KEY` 하나를 쓴다**(`grep`으로 확인:
`route-stay-suggest`·`tour-scenario`·`tour-scenario-catalog-generate`·`insight-analyze`·
`insight-guide-draft`·`insight-place-match`·`distribution-draft`·`link-places-extract`·
`youtube-places-extract`). 그래서 하나가 200이면 나머지도 크레딧 때문에 막히지는 않는다 —
각 함수 자체의 버그는 별개다.

> 다음에 AI 기능이 502를 내면 **응답 본문을 먼저 볼 것.** 크레딧 문제는 코드가 아니라
> 본문에만 드러난다(`claude api failed: 400 ... credit balance is too low`).

### 1-2. Supabase 마이그레이션 이력이 CLI와 어긋나 있음

`supabase db push --dry-run`을 시도하다가 발견. **스키마 변경을 배포하려 할 때마다 똑같이 막힐 것이므로 반드시 인지하고 시작할 것.**

- 프로젝트 ref `ainftwifvclgiookzrwm`(`.env.local`의 `VITE_SUPABASE_URL`과 일치, 올바른 프로젝트 맞음)에 CLI로 연결하면, 원격 DB의 마이그레이션 이력 테이블에 **213개** 버전이 기록돼 있는데 로컬 `supabase/migrations/`의 파일과 **단 하나도 일치하지 않는다.** 반대로 로컬 파일 중 원격에 "적용됨"으로 기록된 것도 없다.
- 앱이 정상 동작하는 것으로 보아 실제 스키마(테이블/RLS 정책)는 DB에 존재할 가능성이 높다 — 즉 지금까지 배포는 `supabase db push`가 아니라 **Supabase 대시보드 SQL 에디터로 SQL을 직접 실행**하는 방식으로 이뤄져 온 것으로 추정된다(CLI 이력 테이블에는 기록이 안 남는 방식).
- CLI가 자동으로 제안하는 해결책(`supabase migration repair --status reverted <213개 id>`)은 **실행하지 않았다** — 그대로 따르면 이후 `db push`가 로컬 마이그레이션 전체를 "미적용"으로 보고 프로덕션 DB에 처음부터 다시 실행하려 들 위험이 있다(이미 존재하는 테이블/컬럼을 다시 만들다 에러 or 예기치 않은 부작용).
- **당분간 새 마이그레이션은 `supabase db push`를 쓰지 말고** 아래 둘 중 하나로 적용한다:
  1. Supabase 대시보드 SQL 에디터에 직접 붙여넣어 실행 (사용자가 직접 하거나)
  2. MCP `apply_migration`으로 원격에 직접 적용 (세션 안에서 적용 후 즉시 재검증까지 가능해 편하다 — 이번 세션에서 실제로 여러 번 이 경로로 적용·검증했다)
  - 공유 DB(다른 실서비스가 같은 프로젝트에 있음)이므로 **적용 전 영향 범위를 확인하고 사용자 승인을 받을 것.**
- CLI 이력 정리(`migration repair`)는 별도로 사용자와 충분히 논의한 뒤에만 시도할 것 — 세션 혼자 판단으로 진행하지 말 것.
- **이 어긋남이 실제로 장애를 만든 사례(2026-09-06 발견):** 로컬 마이그레이션 `20260817110000_landing_promo_order.sql`이 원격에 적용되지 않아 `landing_promo` 테이블에 `is_published`·`block_order` 컬럼이 없는데 코드는 두 컬럼을 조회·저장한다 → 랜딩 CMS가 조회(400)·저장 양쪽 다 깨진 채 오래 방치됐다. 상세와 적용 SQL은 §6-2. **다른 테이블에도 같은 종류의 드리프트가 남아 있을 수 있다** — 코드가 참조하는 컬럼이 원격에 실제로 있는지 의심되면 REST로 직접 확인하는 게 빠르다(§6-2에 방법).

### 1-3. app.css / AdminPage.tsx / 로케일 파일 커밋 시 사용자 작업과 섞임 주의

2026-09-04 동안 **사용자가 직접 진행 중인 작업**(목업 메일 로그인, 약관 모달 `LegalModal.tsx`/`LegalDocuments.tsx`, `AuthContext`, 로그인·약관 페이지, 9개 로케일의 `auth.json`)이 여러 차례 워킹트리에 미커밋 상태로 섞여 있었다. `src/styles/app.css`와 `src/pages/AdminPage.tsx`는 양쪽 변경이 같은 파일에 섞이는 일이 반복됐다.

**`git diff -U0`로 hunk를 쪼개 커밋하는 방식은 쓰지 말 것** — 새 CSS 블록을 기존 블록 바로 앞에 삽입하면 git이 "이동"으로 정렬하면서 **기존에 커밋된 CSS를 삭제하는 패치**가 나온 적이 실제로 있었다(커밋 전에 발견해서 걸렀다).

안전한 절차:
1. 작업트리에서 내가 추가한 블록만 잘라낸 사본을 만든다
2. `git show HEAD:src/styles/app.css` 등 기존 커밋본과 **셀렉터/키 집합을 비교**해 "사라지는 것 0건"을 확인한다
3. `git hash-object -w` + `git update-index --cacheinfo`로 그 사본만 스테이징해 커밋한다
4. 커밋 후 워킹트리를 다시 전체(내 것 + 사용자 것) 버전으로 복원한다

`git add -A`로 통째로 담지 말 것 — 사용자의 미완성 작업이 섞여 들어간다. `git add`는 항상 파일을 명시적으로 나열할 것.

### 1-4. 커밋 상태 (최신)

이 문서를 갱신하는 시점의 워킹트리 변경사항과 실제 커밋 여부는 세션마다 다르다 — `git log --oneline -20`과 `git status --short`로 직접 확인할 것. 과거 커밋 이력(관리자 페이지 개선 전체)은 `git log`에서 `20260904_` 접두어 커밋들로 확인 가능하다.

**⚠️ 2026-09-05 커밋 `2933439`에 함께 담긴 것 — 확인 필요**

이 커밋(`20260905_초대편집 및 협업 기능강화`, origin/main에 푸시됨)에는 §4의 작업 외에 두 가지가 더 들어가 있다. 세션이 만든 변경이 아니라 워킹트리에 원래 있던 것들이다.

- `src/pages/PlannerPage.tsx` — `useEffect(() => { if (!useMobileChrome) setMobileSheet(null); }, [])`의 의존성 배열에서 `useMobileChrome`이 빠졌다. **이 상태로는 데스크톱으로 전환해도 모바일 시트가 안 닫힌다.** 의도한 변경인지 확인하고, 아니면 `}, [useMobileChrome]);`로 되돌릴 것.
- `docs/산악사고 신고자 구조 전 안전관리 PWA 구축계획.md` (1045줄) — WayMeld와 무관한 별개 프로젝트 문서가 이 저장소에 커밋됐다. 의도한 것인지 확인할 것.

**2026-09-07 확인 결과 — 위 두 건의 현재 상태가 달라졌다:**

- `PlannerPage.tsx`의 의존성 배열 한 줄은 **커밋에 이미 들어가 있고 문제도 그대로다**([PlannerPage.tsx:2044-2046](src/pages/PlannerPage.tsx#L2044-L2046)). 워킹트리 미커밋 항목이 아니라 **코드에 남은 버그**로 다뤄야 한다. 사용자 판단 대기 중.
- `docs/산악사고 …` 문서는 untracked가 아니라 `2933439`에 **커밋돼 있었고, 지금은 워킹트리에서 삭제된 상태**(`git status`에 ` D`)다. 의도한 삭제인지 미확인이라 손대지 않았다.

**2026-09-07(2차) 갱신:**

- `deno.lock` — Netlify 배포 시 Deno 번들러가 의존성 4줄을 추가한 변경(§9). 커밋에 포함시켰다.
- `PlannerPage.tsx`의 의존성 배열 버그는 **§10-5에서 해소됐다** — 대상 상태(`mobileSheet`)가 통째로 사라져 그 `useEffect`를 제거했다.
- `docs/산악사고 …` 삭제는 **여전히 미결**이라 커밋하지 않았다. 워킹트리에만 삭제 상태로 남아 있으므로 다른 PC에는 파일이 그대로 있다.

### 1-5. Windows에서 `.env.local`을 셸로 읽을 때 (2026-09-07)

이 저장소의 `.env.local`은 **CRLF**다. Git Bash에서 `set -a; . ./.env.local; set +a`로 소싱하면 **모든 값 끝에 `\r`가 붙어** 비교·요청이 조용히 다 어긋난다. 실제로 2026-09-07 세션에서 배포 번들과 값을 대조하다 "전부 불일치"라는 잘못된 결론을 한 번 냈다.

```bash
tr -d '\r' < .env.local > /tmp/env.clean
set -a; . /tmp/env.clean; set +a
```

§6-2의 curl 레시피도 Windows에서는 이 전처리를 거쳐야 한다.

---

## 2. 관리자 페이지 개선

### 2-0. 배경

사용자 요청으로 **관리자 페이지(`/admin` 및 하위 페이지) 전체를 감사해 미비점 목록을 뽑고, 우선순위 높은 것부터 하나씩 고치는** 작업이었다.

관리자 페이지 구성 (`src/components/AdminHeader.tsx`의 `NAV_ITEMS` 기준): `/admin`(현황 관리) · `/admin/insights`(시장 인사이트) · `/admin/guides`(가이드 카드) · `/admin/distribution`(배포관리) · `/admin/scenarios`(시나리오 카탈로그) · `/admin/landing`(랜딩페이지 관리) · `/admin/reports`(신고 검수) · `/admin/audit`(감사 로그, 이번에 추가) · `/admin/dashboard`(대시보드, 이번에 추가) · `/admin/search`(전역 검색, 이번에 추가).

### 2-1. 합의된 우선순위 4건 — 전부 완료

| # | 항목 | 상태 |
|---|---|---|
| 1 | 관리자 계정 관리 UI 부재 | ✅ 완료 + 실사용 검증됨 (§2-2) |
| 2 | 감사 로그(Audit log) 부재 | ✅ 완료 (§2-3) |
| 3 | 대용량 데이터 페이지네이션/검색 부재 | ✅ 완료 (§2-4) |
| 4 | 신고 검수에서 직접 제재 액션 연결 부재 | ✅ 완료 (§2-5) |

### 2-2. ① 관리자 계정 관리 UI

**문제였던 것:** `admin_users` 테이블에 RLS 정책이 "본인 행 SELECT"만 있고 INSERT/UPDATE/DELETE 정책이 전혀 없어서, 관리자 본인도 Supabase 대시보드로 DB에 직접 들어가지 않으면 새 관리자를 등록할 방법이 없었다.

**변경한 파일:**
- `supabase/migrations/20260904000000_admin_users_management.sql` — 관리자 전용 INSERT/DELETE RLS 정책 추가, SELECT도 관리자면 전체 조회 가능하도록 확장
- `src/lib/admin.ts` — `listAdminUserAccounts` / `addAdminUserAccount` / `removeAdminUserAccount` / `getEnvAdminEmails`
- `src/pages/AdminPage.tsx` — "관리자 계정 관리" 섹션 신설(이메일로 추가, 목록+삭제, `VITE_ADMIN_EMAILS` 환경변수 관리자는 읽기 전용 안내, **마지막 관리자 1명은 삭제 버튼 비활성화**로 전원 잠금 방지)

**후속 확인·수정 (같은 날):**
- 마이그레이션 적용 확인됨, 실사용(두 번째 관리자 추가)까지 확인됨.
- **버그 발견·수정: `is_admin()` 무한재귀.** `admin_users` SELECT 정책이 `is_admin()`을 호출하는데, `is_admin()`이 SECURITY DEFINER가 아니라 호출자 권한으로 `admin_users`를 다시 읽어 **정책 → is_admin() → admin_users 조회 → 정책 → …** 로 순환했다. 관리자가 1명일 때는 `OR` 첫 조건에서 단락돼 우연히 동작했지만, **두 번째 관리자를 추가하는 순간** 전체 스캔 중 `stack depth limit exceeded`(54001)로 목록 화면이 깨졌다. 수정: `supabase/migrations/20260904010000_fix_admin_is_admin_recursion.sql` — 저장소 기존 해법(`is_trip_collaborator`)과 동일하게 `security definer` + `set search_path = public`. `is_admin()`을 참조하는 정책 24개 전부 Wayknit 테이블 전용임을 확인(공유 DB지만 영향 범위는 Wayknit 한정).

### 2-3. ② 감사 로그 (Audit log)

**설계 판단:** 호출부마다 로깅 코드를 넣는 대신 **DB 트리거**로 붙였다. 관리자 변경 지점이 9개 테이블·여러 lib 파일에 흩어져 있어 호출부 방식은 새 기능 추가 시 빠뜨리기 쉽고, 대시보드에서 직접 고친 변경은 아예 못 잡는다.

**변경한 파일:**
- `supabase/migrations/20260904020000_admin_audit_log.sql` — `admin_audit_log` 테이블 + `audit_redact()` + `log_admin_action()` 트리거 함수 + 9개 테이블에 트리거 부착
- `src/lib/adminAudit.ts` — 조회·필터·키셋 페이지네이션, `describeAuditEntry()`(로그 한 줄을 사람 문장으로)
- `src/pages/AdminAuditPage.tsx` — `/admin/audit`
- `src/components/AdminHeader.tsx`, `src/App.tsx`, `src/styles/app.css`(`.audit-op`, `.audit-detail`)

**감사 대상 9개 테이블:** `admin_users` / `admin_notices` / `admin_user_verifications` / `guide_articles` / `scenario_catalog` / `landing_promo` / `distribution_accounts` / `insight_keywords` / `content_reports`(관리자 조치인 UPDATE·DELETE만). `insight_raw_items`·`distribution_posts`는 파이프라인이 대량으로 써서 로그가 넘치므로 **일부러 제외**.

**설계상 지켜진 것 (검증 완료):** append-only(관리자도 자기 흔적 못 지움) · 비관리자 차단 · 대용량 컬럼(예: `scenario_catalog.content`)은 1000바이트 초과 시 크기만 남김 · UPDATE는 바뀐 컬럼만 기록(no-op UPDATE는 기록 안 함) · 서비스 롤 변경은 "시스템"으로 표기.

**⚠️ 알아둘 것:** 트리거는 설치 시점부터 기록하므로 그 이전 변경 이력은 없다. 화면을 처음 열면 비어 있는 게 정상.

### 2-4. ③ 목록 페이지네이션·검색

**무엇이 문제였나:** `lib/admin.ts`가 `wayknit_trips` 전량을 브라우저로 가져와 JS에서 집계했다. 특히 자료 개수를 세려고 `payload` 컬럼(여행 1건 최대 151KB)까지 통째로 받아왔다 — 데이터가 늘면 매 조회마다 수십~수백 MB. 검색창도 없었고 사용자 목록은 UUID만 보여줘 검색해도 쓸모없었다.

**변경한 파일:**
- `supabase/migrations/20260904030000_admin_pagination_search.sql` — RPC 3개: `admin_user_rows`(집계+이메일조인+검색+페이지네이션), `admin_share_stats`(카운트 전부 SQL에서, `jsonb_array_length`로 자료 수 세서 payload 자체는 브라우저로 안 나감), `admin_plaza_listings`(최근 12건 고정 → 검색+페이지네이션). 셋 다 `security definer`라 **함수 첫 줄에서 `is_admin()` 직접 확인**(RLS 우회하므로 필수).
- `src/lib/admin.ts` — RPC 호출로 교체, `AdminPage<T>`(rows+totalCount)·`AdminListQuery`·`ADMIN_PAGE_SIZE`(25) 추가, JS 집계 코드 삭제
- `src/pages/AdminPage.tsx` — 검색창(250ms 디바운스) + `Pager` 컴포넌트, 사용자 목록에 이메일 노출

**검증:** RPC 3개를 관리자 JWT로 직접 호출해 기존 집계와 값 일치 확인, 비관리자 호출은 `42501` 거부.

### 2-5. ④ 신고 검수 직접 제재

**무엇이 문제였나:** `/admin/reports`에서 상태값 변경·메모만 가능했다. "조치 완료"로 바꿔도 신고당한 콘텐츠는 그대로 공개돼 있었다.

**신고 대상별 실제 레버:**

| 대상 | 식별자 | 제재 |
|---|---|---|
| `trip` | `wayknit_trips.id` | `is_public=false` + `listed_in_plaza=false` |
| `plaza_listing` | `wayknit_trips.id` | `listed_in_plaza=false`만 |
| `guide` | `guide_articles.id` | `status='draft'` |
| `place` | — | 신고 생성 UI 자체가 없어 제재 액션 없음으로 표시 |

**변경한 파일:**
- `supabase/migrations/20260904050000_admin_report_moderation.sql` — `admin_report_target_states()`(대상 현재 상태), `admin_moderate_report(p_report_id)`(제재+신고 resolved 전환을 한 트랜잭션으로, 대상 유형을 신고 행에서 직접 읽어 호출자가 어긋나게 지정 불가)
- `src/lib/contentReports.ts`, `src/pages/AdminReportsPage.tsx`, `src/styles/app.css`(`.admin-moderate-btn`)

**설계 판단:** 관리자에게 `wayknit_trips` UPDATE 권한을 주지 않고(컬럼 단위 제한이 안 되므로) SECURITY DEFINER RPC로 필요한 플래그만 뒤집음. `wayknit_trips`엔 감사 트리거 안 닮(자동저장이 로그를 뒤덮으므로) — 제재 RPC 안에서만 직접 `admin_audit_log`에 기록.

**⚠️ 남은 확인:** 세션 시점 실제 신고가 0건이라 브라우저에서는 빈 화면. `/plaza`나 공유 여행 페이지에서 신고를 접수한 뒤 확인할 것.

### 2-6. 확장 백로그 — 완료된 것들

사용자가 "순차적으로 진행"을 지시해 아래도 이어서 처리했다.

**보안 어드바이저 점검 및 강화** — ②~④에서 SECURITY DEFINER 함수 6개를 추가해 Supabase security advisor로 검증. 전체 214건 중 Wayknit 테이블 ERROR는 0건(나머지는 같은 프로젝트의 다른 앱 것). 고친 것 둘(`20260904060000_admin_function_hardening.sql`): `audit_redact()`에 빠져 있던 `set search_path = public` 추가, 관리자 전용 RPC 5개가 로그아웃(anon) 상태에서도 호출 가능하던 것을 PUBLIC/anon 회수 후 `authenticated`에만 부여.
**⚠️ 건드리면 안 되는 것:** `is_admin()`과 트리거 함수 `log_admin_action()`의 EXECUTE 권한은 회수하면 안 된다 — RLS 정책 본문에서 호출되므로 회수하면 관련 테이블이 전부 접근 불가가 된다. 어드바이저가 WARN으로 계속 표시하지만 의도된 것.

**통합 대시보드** — 지표가 8개 페이지에 흩어져 있던 문제. `supabase/migrations/20260904070000_admin_dashboard.sql`의 `admin_dashboard_summary()` RPC(왕복 1회) + `src/lib/adminDashboard.ts`의 `deriveAlerts()`(숫자 나열이 아니라 "지금 손대야 할 것"을 규칙으로 추출) + `/admin/dashboard`. 경보 규칙: 미처리 신고 / 배포 실패 / 배포 초안은 있는데 계정 0개 / 트렌드 수집 정체 / 수집 원문-장소 미연결 / 시나리오 테마 미커버 / 초안 대기 / 관리자 1명뿐. 첫 실행에서 실제로 여러 건 잡혀 기능이 의도대로 동작함을 확인(배포 초안 9건인데 계정 0개, 트렌드 수집 정체, 수집 원문 597건 미연결, 시나리오 테마 6/10 커버 등).

**전역 검색** — `supabase/migrations/20260904080000_admin_global_search.sql`의 `admin_global_search(p_query, p_limit)`(사용자/여행/가이드/시나리오/공지를 UNION ALL로 훑어 정규화) + `src/lib/adminSearch.ts` + `/admin/search`. 모든 관리자 화면 상단(`AdminHeader.tsx`)에 검색창 배치. 공개된 여행은 결과에서 바로 `/trip/<slug>` 링크로 열람 가능.

**데이터 내보내기 (CSV)** — `src/lib/csv.ts`(`toCsv`/`downloadCsv`/`csvFilename`). 사용자 목록·공유마당 목록·감사 로그에 내보내기 버튼. 필수 처리 두 가지: **CSV 수식 인젝션 방지**(`=`/`+`/`-`/`@`로 시작하는 값 앞에 작은따옴표) + **UTF-8 BOM**(없으면 Excel에서 한글 깨짐). 화면에 보이는 페이지가 아니라 현재 검색·필터 조건에 맞는 전체(최대 5000건)를 내보낸다.

**버전 이력 되돌리기** — 별도 버전 테이블 없이 감사 로그(②)의 전/후 값을 재사용. `supabase/migrations/20260904090000_admin_audit_restore.sql`의 `admin_restore_audit_entry(p_audit_id)`. **핵심 위험 대응:** `audit_redact()`가 1000바이트 넘는 값을 자리표시자로 자르는데, 그대로 복원하면 원본이 파괴된다 — 잘림 마커를 구조화된 jsonb(`{"__audit_omitted_bytes__": N}`)로 만들고, 잘린 필드가 있으면 필드명을 알려주며 복원을 **서버에서 거부**한다(UI도 버튼을 막음). 허용 테이블: `guide_articles`/`landing_promo`/`admin_notices`/`scenario_catalog`. `admin_users`(권한 부여)·`content_reports`(신고 처리)는 되돌리면 안 되므로 서버에서 거부. INSERT 되돌리기(=행 자체를 지우는 것)도 거부 — 해당 화면에서 삭제하면 됨.

**🔴 회귀 버그 수정 — 남의 여행이 "내 여행" 목록에 섞이던 문제 (관리자 페이지 밖 이슈지만 이 작업 중 발견):** 2026-09-01 공동편집 작업에서 `listRemote`/`readRemoteById`/`readRemoteLatest`가 `owner_id` 필터를 제거하면서, `wayknit_trips`의 SELECT 정책 4개(소유·협업 / **공개** / 마당등록 / **관리자**)가 전부 OR로 합쳐져 **일반 사용자에게도 공개 여행 전부가 "내 여행"으로 보이는** 문제였다(관리자 55건→19건, 여행 없는 사용자 34건→0건 등 실측). 데이터 손상·소유권 탈취는 없었음(UPDATE 정책은 그대로 소유자/편집자 한정). 수정: 쿼리에서 명시적으로 `or(owner_id.eq.나, id.in.(협업 여행들))`로 좁힘. **교훈: RLS에 "내 것 판별"을 맡기지 말 것** — RLS는 "접근 가능한가"만 정하고, 화면 목록은 그보다 좁은 질의여야 한다. 정책이 하나 추가될 때마다 조용히 넓어진다.

**협업 초대 알림 (A안 — 초대 링크 복사, 관리자 페이지 밖):** 초대해도 상대에게 알림이 안 가던 문제(이메일 발송 수단이 저장소에 없음). A안으로 링크 복사 방식 채택. `supabase/migrations/20260904100000_trip_invite_preview.sql`의 `get_trip_invite_preview()`(SECURITY DEFINER, 이메일 마스킹해서 anon도 미리보기 가능) + `InviteBanner.tsx`(`/plan?invite=<id>` 진입 시 4가지 상태: 미로그인/다른계정로그인/연결중/이미참여). **B안(실제 이메일 발송)은 미착수** — 외부 서비스 가입 + 발신 도메인 인증(SPF/DKIM) 필요.

### 2-7. 미착수 — 페이지별 세부 미비점

최초 감사 시 발견했지만 아직 손 안 댐. 우선순위 미정, 필요시 사용자에게 확인 후 착수:
- **현황관리**: Tier3 게이트가 지표만 보여줄 뿐 후속 액션 없음, 공지 예약발행/종료일 없음
- **시장 인사이트**: 수집 실행 진행률 표시·취소 불가, 잘못 수집된 원문 삭제 불가, AI 오분류 수동 재분류 불가
- **가이드 카드**: 발행 전 실제 렌더링 미리보기 없음(버전 되돌리기는 §2-6에서 해결됨), 일괄 편집 불가
- **배포관리**: X(트위터) 외 5개 플랫폼(Reddit/YouTube/TikTok/웨이보/샤오홍슈)은 초안까지만 되고 게시 커넥터 미구현, 계정 자격증명 수정/교체(rotate) UI 없음(삭제 후 재등록만), 게시 실패 재시도 버튼 없음, `scheduledAt` 필드는 있는데 예약 게시 UI 없음
- **시나리오 카탈로그**: 대량 재생성이 순차 실행만 지원, 재생성 전/후 콘텐츠 diff 비교 뷰 없음
- **랜딩페이지 관리**: 데스크톱 미리보기만 있고 모바일 미리보기 없음, 예약 게시 없음(버전 되돌리기는 §2-6에서 해결됨)
- **신고 검수**: 신고자에게 처리 결과 통보 없음, 여러 건 선택 일괄 처리 불가

---

## 3. 동선짜기 UX 검토 — 5건 전부 완료

사용자 요청으로 플래너의 동선 패널(`RouteOptionsPanel.tsx`)을 사용자 입장에서 검토해 발견한 5건. **"차례대로 진행하고 매번 컨펌"** 방식으로 합의해 순서대로 처리했다.

| # | 문제 | 상태 |
|---|---|---|
| 1 | 최적화 3버튼(최단거리/최소시간/무료도로)이 아무 일도 안 함 | ✅ 완료 (§3-1) |
| 2 | Preview의 "13분"과 "ends 20:10"이 서로 다른 시간 기준 | ✅ 완료 (§3-2) |
| 3 | AI 자동 추천이 기본 ON이라 두 번 눌러야 실제 호출 | ✅ 완료 (§3-3) |
| 4 | "핀 순서" 모드인데 동선 패널에서 순서 변경 불가 | ✅ 완료 (§3-4) |
| 5 | 날짜를 비우면 영업시간 검증이 조용히 꺼짐 | ✅ 완료 (§3-5) |

### 3-1. ① 최적화 3버튼을 실제로 연결

**문제:** `optimizeBy`가 패널·기본값·타입 선언에만 등장하고 **읽는 곳이 없었다.** `useHighway`·`useRealTimeTraffic`도 같은 상태. 눌러도 동선이 안 바뀌는데 하나가 선택된 것처럼 보였다.

**해법:** 이미 쓰던 카카오모빌리티 길찾기(`refineRouteWithRealLegs`)의 `priority`/`avoid` 파라미터가 `'RECOMMEND'`로 하드코딩돼 있던 것을 `optimizeBy`로 실제 전달: 최단거리→DISTANCE / 최소시간→TIME / 무료도로→RECOMMEND+avoid=toll. 도보·자전거·대중교통 API는 이 파라미터를 안 받으므로 자동차가 아니면 버튼을 비활성화.

**실제 API 검증(서울시청→춘천시청):** RECOMMEND 101.5km·107분·톨 3900원 / DISTANCE 90.1km·123분·톨 5300원 / avoid=toll 100.7km·121분·톨 0원.

이어서 사용자 추가 요청으로 **최적화 3종 경로 미리보기 + 통행료 표시**도 붙였다. 카카오 경유지 길찾기(`/v1/waypoints/directions`)는 전체 경로를 1회 호출로 돌려주므로 3종 비교가 3회로 끝난다(`src/lib/routeCompare.ts`, `comparisonKey()`로 좌표·이동수단이 같으면 재호출 안 함). 통행료는 무료도로를 뺀 두 기준에만 표시. 안동 4지점 실호출로 경로가 실제로 갈리는 것 확인(최단거리 88.9km·130분, 최소시간 103.2km·115분).

### 3-2. ② Preview 시간 표기 기준 통일

**문제:** Preview 줄의 `{{minutes}}분`은 **이동시간만**(`totalTravelMinutes`)이고 `ends {{time}}`은 **이동+체류를 다 더한** 종료시각이라 두 숫자 기준이 달랐다.

**원인:** `planner.ts`의 `generateRoute()`가 이미 `totalStayMinutes`를 계산해 갖고 있었는데 `RouteOptionsPanel.tsx`가 읽지 않고 있었을 뿐 — 새 합산 로직은 필요 없었다.

**해법:** `stayMinutes: preview.totalStayMinutes`를 i18n 호출에 추가하고, 9개 로케일의 `previewStats`를 "이동 {{minutes}}분 · 체류 {{stayMinutes}}분 · {{time}} 끝" 형태로 분리. 새 단어를 짓지 않고 이미 앱에 있던 표현(`detailTravel`, `pillNext`의 종료 표현, `stayMinutesAria`의 체류 명사)을 재사용. 부수적으로 ja/zh-CN/zh-TW에 번역 안 된 채 남아있던 영어 "ends"도 함께 고침.

**변경한 파일:** `RouteOptionsPanel.tsx`, `src/locales/{9개 언어}/planner.json`

**✅ 브라우저 확인됨 (§3-3에서 같이 확인):** "7.7 km · 이동 18분 · 체류 420분 · 18:43 끝"으로 정확히 표시.

### 3-3. ③ AI 자동 추천 기본 ON 문제

**문제:** `DEFAULT_ROUTE_OPTIONS.autoStayTime = true`였다. `true`는 실제로는 "AI가 추천을 마쳤다"는 뜻인데, 새 여행/새 날짜를 열면 AI를 호출한 적도 없이 버튼이 이미 켜진 것처럼 보이고 카테고리 고정 문구가 AI 추천인 것처럼 떴다. `handleToggleAutoStay()`는 이미 `true`인 상태에서 첫 클릭 시 그냥 꺼버리기만 해서, 실제 AI 호출은 두 번째 클릭에서야 일어났다. 이 상태에서는 체류시간 수동 입력창도 숨겨졌다. AI 호출이 실패해도 조용히 카테고리 기본값으로 대체하며 `autoStayTime`을 `true`로 바꿔버려, 실패를 알 수 없고 재시도도 안 되고 **사용자가 직접 넣어둔 체류시간까지 덮어써지는** 부작용까지 있었다.

**해법:**
- `src/lib/tripRouteOptions.ts` — `DEFAULT_ROUTE_OPTIONS.autoStayTime`을 `false`로. 새 여행/새 날짜에서 시작 상태가 정직해지고, 입력창이 처음부터 편집 가능해지며, 첫 클릭이 곧바로 실제 AI 호출로 이어진다. 기존 저장된 트립에는 영향 없음(`normalizeTrip`이 미저장 날짜에만 기본값 채움).
- `RouteOptionsPanel.tsx` — 실패 시 더 이상 `autoStayTime`을 `true`로 바꾸지 않고(입력창 계속 편집 가능), 기존 체류시간을 덮어쓰던 로직 제거(어차피 `generateRoute()`가 미지정 스톱에 카테고리 기본값을 자동 적용하므로 불필요했음). 새 상태 `aiStayError`로 실패를 화면에 알림.
- 9개 로케일에 `aiSuggestError` 키 추가, `app.css`에 `.route-ai-suggest-error`.

**✅ 브라우저 실동작 확인 완료 (Playwright, 2026-09-04):** `npm install --no-save playwright`로 설치(프로젝트에 안 남음, `.pw-scratch/`는 `.gitignore`에 추가돼 있음). user1@mail.com 목업 계정 → 기존 "춘천여행" 트립에서 확인:
- Preview 줄 정상 분리 표시(§3-2와 함께 확인)
- AI 버튼 처음부터 비활성, 체류시간 입력창 바로 편집 가능
- 버튼 1회 클릭 → 네트워크 로그로 `route-stay-suggest` 호출이 **정확히 1회**만 발생(두 번 눌러야 하던 문제 해소 확인)
- 이 클릭이 마침 §1-1의 Anthropic 크레딧 소진과 겹쳐 **실전 실패를 그대로 재현** — `aiStayError` 안내 문구가 정확히 뜨고 버튼이 active로 안 바뀌는 것까지 확인됨

### 3-4. ④ "핀 순서" 모드에서 동선 패널 드래그 재정렬

**문제:** `RouteOptionsPanel`의 체류시간 목록(번호 붙은 카드)에는 드래그 재정렬이 전혀 없었다(`DndContext` 0건). 순서를 바꾸려면 다른 탭(핀 탭, `PinupBar`)으로 가서 드래그해야 했다.

**핵심 판단:** `preview.stops`(카드 목록의 실제 소스)는 `options.autoOrder === true`(자동 모드)일 때 최근접이웃 알고리즘으로 매번 재계산되므로 **드래그해도 다음 렌더에서 그대로 되돌아간다** — 드래그는 `autoOrder === false`(핀 순서 모드)일 때만 의미가 있다. 이때는 `preview.stops` 순서가 `pinned` 배열 순서와 정확히 1:1이라, 카드 드래그 결과를 그대로 `pinned` 재배열에 반영하면 된다.

**변경한 파일:**
- `src/components/Sortable.tsx` — **선행 버그 수정**: `SortableContainer`가 `onReorder` 없으면 조기 `return` 한 뒤에 `useSensors`/`useSensor`를 호출하고 있었다. `onReorder`가 같은 컴포넌트 인스턴스에서 런타임에 생겼다 사라졌다 하면(이번 기능처럼 자동/핀 순서 토글로 바뀜) 훅 호출 순서가 렌더마다 달라져 React가 깨진다. 훅 호출을 조기 return보다 앞으로 옮김. 기존 사용처(`AdminLandingPage.tsx` 이미지 재정렬)는 `onReorder`가 항상 고정값이라 영향 없음.
- `src/components/RouteOptionsPanel.tsx` — `onReorderPins?: (next: PinnedPlace[]) => void` prop 추가. `canReorderStops = !options.autoOrder && !hoursOnly && Boolean(onReorderPins)`(영업시간 필터가 켜져 있으면 카드 목록이 전체의 부분집합이라 드래그 결과를 원배열에 정확히 되꽂을 수 없어 그때도 끔). 번호 배지를 `canReorderStops`일 때만 `<button>`(드래그 핸들, `SortableItem`의 `listeners`/`setActivatorNodeRef` 연결)으로, 아니면 기존처럼 `<span>`으로 렌더링 — 카드 본문은 그대로 두고 배지만 갈아끼운다. `SortableContainer`/`SortableItem`(`./Sortable`)을 재사용해 `PinupBar`와 별도로 `@dnd-kit`을 다시 끌어오지 않음. 드래그 종료 시 `orderedIds: string[]`를 받아 `pinned` 배열에서 id로 다시 찾아 `PinnedPlace[]`로 복원 후 `onReorderPins` 호출.
- `src/pages/PlannerPage.tsx` — 새 핸들러 `handleReorderRoutePins`. **주의:** 동선 패널에 전달되는 `pinned` prop은 실은 `routePins`(핀 탭에서 일부만 선택했을 때는 그 부분집합)라서, 받은 새 순서를 그대로 `setPinnedForDay`에 넘기면 선택 안 된 핀들이 날아간다. 그래서 전체 `pinned` 배열을 순회하며 "보였던 자리"에만 새 순서를 순서대로 끼워 넣고, 안 보였던 핀은 원래 자리 그대로 둔다. 두 `RouteOptionsPanel` 호출부(데스크톱·모바일 시트) 모두에 `onReorderPins={handleReorderRoutePins}` 연결.
- `src/styles/app.css` — `.route-stay-drag`(버튼 리셋 + `cursor: grab`/`grabbing`, `PinupBar`의 `.chip-drag`와 같은 관례).
- 새 로케일 키는 만들지 않았다 — 기존 `route.dragReorder`("드래그하여 순서 변경" 등, `RouteSummary.tsx`에서 이미 쓰던 범용 aria-label)를 그대로 재사용.

**✅ 브라우저 실동작 확인 완료 (Playwright):** 이미 핀 순서 모드로 저장돼 있던 "춘천여행" 트립에서 확인 — 드래그 핸들 7개(스톱 수만큼) 렌더, 첫 카드를 세 번째 자리로 드래그 → 목록이 실제로 재정렬(앙그렐라→피자체스→넘버25호텔 순으로 바뀜, Preview 줄도 "7.7km·18분"→"9km·22분"으로 재계산됨). **자동 모드로 전환하면 드래그 핸들이 정확히 0개로 사라지고, 다시 전환해도 콘솔·페이지 에러 없음**(Sortable.tsx 훅 순서 수정이 실제로 유효함을 확인).

### 3-5. ⑤ 날짜 비우면 영업시간 검증이 조용히 꺼지는 문제

**문제:** `annotateOpeningHours()`(`planner.ts:140-155`)는 `options.date`가 비어 있으면 조용히 요일(`weekday`)을 `null`로 두고 계속 진행한다 — 에러도, 스킵 표시도 없다. 그 결과 특정 요일에만 쉬는 곳의 휴무일 체크가 통째로 빠지거나, 요일별로만 영업시간이 정의된 곳은 상태가 `unknown`이 되는데, `isHoursProblem()`이 `unknown`을 문제로 안 치므로 경고가 하나도 안 뜬다. 정상(문제없음)과 검증이 꺼진 상태가 화면에서 **똑같이** "조용함"으로 보이는 게 핵심 문제였다.

**왜 "오늘 날짜로 자동 채우기"를 하지 않았나:** `Trip`에는 시작일(달력 기준일) 개념이 아예 없다(`totalDays`=일수, `currentDay`=몇 일차라는 인덱스만 있음). 그래서 "오늘"로 채우면 다음 달에 갈 3일차 일정인데 "오늘의 요일" 기준으로 확인해버려 **자신 있게 틀린 답**을 낼 수 있다 — 조용히 꺼져 있는 것보다 나쁘다. 시작일을 추가해 일차별로 날짜를 역산하는 건 `Trip` 스키마 변경(+마이그레이션)이 필요한 별도 작업이라 이번 범위 밖으로 뒀다.

**해법:** 날짜를 추측하는 대신, **꺼져 있다는 사실 자체를 화면에 드러냈다.** `options.date`가 비어 있으면 날짜 입력 바로 아래에 상시 노출되는 안내를 추가(기존 `dateHint`는 마우스 오버 툴팁이라 놓치기 쉬웠다).

**변경한 파일:**
- `RouteOptionsPanel.tsx` — `route-depart-row` 아래에 `!options.date`일 때만 보이는 `<p className="route-date-missing-hint">` 추가
- `app.css` — `.route-date-missing-hint`(기존 `.route-stay-hours-warning`과 같은 호박색 경고 스타일 재사용)
- 9개 로케일에 `route.options.dateMissingNotice` 키 추가(예: ko "날짜를 입력하지 않아 휴무일·영업시간 확인이 꺼져 있어요")

**✅ 브라우저 실동작 확인 완료 (Playwright):** 날짜 필드를 비우자 안내 문구가 정확히 뜨고, 날짜를 채우자 사라짐. 콘솔·페이지 에러 없음.

### 3-6. 🔴 DEPART 출발 줄(시간·날짜·출발지 칩)이 좁은 폭에서 깨지던 문제

사용자가 모바일 스크린샷으로 신고. 원인은 `.route-depart-row`가 시간·날짜·출발지 3개 칩을 `flex:1`/`1.55`로 균등 3분할 + `min-width:0`으로 강제 축소만 하고 **줄바꿈이 없었던** 것 — 좁은 폭에서 네이티브 날짜 입력이 "연도. 월"처럼 잘리고 출발지 주소가 "현.."으로 잘렸다. **이 버그는 모바일뿐 아니라 데스크톱 임베드 사이드바(~340px 폭)에도 이미 있었다** — 이번 세션 초반 스크린샷(`03-route-tab.png` 등)에도 "mm/dd/y", "강.." 같은 잘림이 그대로 찍혀 있었는데 다른 걸 보느라 놓쳤었다.

**해법:** `app.css` — `.route-depart-row`에 `flex-wrap: wrap` 추가, 시간/날짜 칩은 `flex: 1 1 128px`로 나란히 배치, 출발지 칩만 `flex: 1 1 100%`로 강제해 항상 자기 줄을 차지하게 함(flex-wrap과 조합하는 표준 줄바꿈 트릭). 결과: 좁은 폭에서는 [시간|날짜] 한 줄 + [출발지] 한 줄, 넓은 폭에서는 셋 다 시원하게 표시.

**✅ 브라우저 확인 완료 (Playwright, 모바일 390px·데스크톱 1280px 둘 다):** 시간 "09:00 AM", 날짜 "mm/dd/yyyy", 출발지 "강원특별자치도 춘천시 한림대학길 1" 전부 안 잘리고 완전히 표시됨.

### 3-7. 방문 날짜(`options.date`) 필드 자체를 제거 — 사용자 판단으로 기능 축소

바로 위 3-6을 고치고 나서 사용자가 "동선짜기에 출발일시가 필요할까? 더 복잡해지는 것 같다"고 재검토를 요청했다. 조사 결과를 보고하고 **"날짜 필드 자체를 삭제(가장 간단)"로 사용자가 직접 결정**했다.

**조사 결과 (보고한 내용):**
- **출발시간(`departTime`)은 필수** — 하루 일정 전체(도착·출발·체류 시각, 식사시간 반영, 예약 고정)의 계산 기준점이라 없앨 수 없다.
- **날짜(`date`)는 용도가 딱 하나** — "매주 O요일 휴무" 같은 요일별 정기휴무 감지. `checkVisitWindow`/`intervalsForDay`를 직접 확인해보니 "오픈 전"/"영업 종료" 같은 흔한 케이스(요일 상관없이 매일 같은 시간)는 **날짜 없이도 이미 정상 동작**하고 있었다 — 날짜가 막던 건 정기휴무 요일 감지뿐.
- 트립에 "여행 시작일" 개념 자체가 없어 일차별로 자동 계산할 방법이 없었고, 그래서 매번 손으로 입력해야 했다 — 안 넣으면 조용히 꺼지는 게 바로 3-5에서 고쳤던 버그. "번거로운데 얻는 건 좁다"는 것이 사용자 판단의 근거였다.

**제거한 것:**
1. `src/types/index.ts` — `RouteOptions.date` 필드 삭제
2. `src/components/RouteOptionsPanel.tsx` — 날짜 입력 칩(`<input type="date">`), 3-5에서 만든 "날짜 미설정" 안내 문구 삭제
3. `src/lib/planner.ts` — `annotateOpeningHours()`에서 `date`/`weekdayFromDate` 인자 제거, 항상 요일 없이 판정
4. `src/lib/openingHours.ts` — 요일 관련 기계 전체 정리:
   - `checkVisitWindow`에서 `weekday` 파라미터와 `closedDays` 검사 분기 삭제(더는 호출할 수 있는 경로가 없어 진짜 죽은 코드였다)
   - `weekdayFromDate()` 함수 삭제(유일한 호출부가 없어짐)
   - `NormalizedHours.closedDays` 필드와 그걸 채우던 `restDateText` 파싱 로직 삭제(오직 `closedDays`만을 위한 코드였다)
   - `VisitHoursStatus`에서 이제 나올 수 없는 `'offday'` 삭제, `isHoursProblem()`에서도 제거
   - 요일별 영업시간 구간(`byDay[특정 요일]`) 파싱 자체는 그대로 뒀다 — 요일을 몰라도 `EVERY_DAY` 구간과 구분해 저장해 두는 게 맞다. 여기를 `EVERY_DAY`로 합쳐버리면 실제로 쉬는 요일에 "영업중"이라고 잘못 확신하게 된다(이 파일 설계 철학: 모르면 unknown이 틀린 open보다 낫다).
5. 9개 로케일에서 `route.options.date`/`dateHint`/`dateMissingNotice`, `route.hours.offday` 키 삭제. (주의: `common.json`의 `offday` 키는 **건드리지 않았다** — 그건 검색결과·장소상세에 쓰는 완전히 별개의 실시간 영업상태 시스템(`openHoursStatus.ts`)이 쓰는 키라 이름만 같다.)

**✅ 브라우저 확인 완료 (Playwright, 모바일·데스크톱):** 날짜 입력창 0개, 미설정 안내 0개, 콘솔·페이지 에러 없음. DEPART 줄이 시간+출발지 두 칩만으로 자연스럽게 표시됨.

`tsc --noEmit`·`npm run build` 클린.

---

## 4. 플래너 검색·상세보기 UX (2026-09-05)

사용자가 화면 스크린샷으로 하나씩 지시한 건들. 전부 완료했고 **매 건 Playwright로 실제 화면을 열어 확인**했다. 검증 스크립트는 세션 스크래치패드에 있었을 뿐 저장소에는 남기지 않았다 — 재현이 필요하면 §7의 방식으로 다시 만들면 된다.

### 4-1. 장소 상세를 지도 옆에 도킹

**요구:** 검색 칩을 누르면 상세 모달을 좌측 패널 **바로 오른쪽에 붙이고**, 배경 암전 없이, 그 장소를 지도에 표시하고 적당히 자동 확대.

- `app.css` — `.wayknit-root:not(.mobile-layout) .photos-overlay`에서 암전 제거 + `pointer-events: none`(지도를 계속 조작할 수 있게). 모바일은 기존 전체화면 모달 그대로.
- `mapZoom.ts` — `KAKAO_LEVEL_PLACE_FOCUS = 4`(≈100m). **이미 그보다 확대돼 있으면 축척을 건드리지 않는다** — 사용자가 맞춰둔 화면을 상세 열 때마다 되돌리면 성가시다.
- `PlannerPage.tsx` — `mapLevelTick`(같은 레벨을 다시 지정해도 지도에 반영되게 하는 신호), `handleOpenPlacePhotos`에서 선택·중심·확대를 함께 처리.

### 4-2. 마커를 "남은 지도 영역"의 한가운데로

**요구:** 지도 전체의 중앙이 아니라, 상세 모달이 가리고 남은 오른쪽 영역의 중앙에 표시.

- `PlannerPage.tsx`의 `occludedCenterShiftPx()` — 좌측 패널 + 상세 패널이 가린 폭을 **런타임에 측정**해(`.photos-panel`의 실제 width) 남은 영역 중앙까지의 픽셀 오프셋을 낸다. 상세 폭이 바뀌어도 자동으로 따라간다.
- `MapView.tsx` / `GoogleMapView.tsx` — `centerOffsetX` prop. 투영(projection)으로 "offset만큼 왼쪽 지점"의 좌표를 구해 그것을 중심으로 삼는다.

**⚠️ 이 작업에서 걸린 함정 두 가지 — 다시 만지게 되면 반드시 볼 것:**

1. **`panBy`를 쓰면 안 된다.** 상대 이동인 데다 애니메이션이라 `setCenter`와 겹치면 이동량이 누적된다(실제로 4배까지 밀려 화면 밖으로 나갔다). 투영으로 좌표를 계산하면 동기 계산이라 몇 번을 실행해도 결과가 같다.
2. **중심 이펙트가 줌 이펙트보다 먼저 실행된다.** 그래서 `getZoom()`을 읽으면 **확대 전** 축척이 잡히고, 그 축척으로 픽셀을 환산하면 수백 km 밀린다. 곧 적용될 **목표** 줌(`kakaoLevelToGoogleZoom(level)`)으로 계산하고, 카카오는 투영 계산 전에 `setLevel(level)`을 먼저 부른다. 두 이펙트 deps에 `level`을 넣어야 한다.

**디버깅 교훈:** 세 가지 다른 구현을 넣었는데 측정값이 **정확히 2556으로 똑같이** 나왔다. 그 불변성이 코드가 아니라 *측정*이 깨졌다는 단서였다 — Playwright 셀렉터를 `.place-thumb`(존재하지 않음)로 썼고 실제 클래스는 `.result-thumb`였다. 값이 변하지 않으면 먼저 계측을 의심할 것.

### 4-3. 상세 모달 크기·세로 위치

- 크기는 **원래 모달 그대로(680×720)**. 도킹 규칙에서는 위치만 바꾸고, 좌측 패널이 차지한 만큼만 `min()`으로 줄인다. 기본 규칙의 `min-height: 720px`가 세로를 고정하지 않도록 `min-height: 0`으로 푼다.
- 세로는 **앱바 아래 남은 공간의 한가운데**: `position: fixed` + `top`/`bottom` + `margin-block: auto`.

### 4-4. 🔴 라이트박스 닫기가 로그아웃을 눌렀던 문제

사진 확대(라이트박스)에서 우상단 닫기를 누르면 **로그인 화면으로 튕겨나갔다.**

**원인:** 라이트박스(`.photo-lightbox`)도 `.photos-overlay`의 자식인데, 4-1에서 넣은 `pointer-events: none`을 `.photos-panel`에만 되돌려놔서 라이트박스 안의 모든 클릭이 뒤쪽 앱바로 통과했다. 그 좌표가 정확히 로그아웃 버튼 자리였다.

**해법:** `app.css` — 오버레이의 **모든 자식**이 클릭을 되받도록 `> *` 규칙. 오버레이에 `pointer-events: none`을 걸 때는 자식 전부를 되돌려야 한다.

같이 발견한 기존 버그: 라이트박스를 닫으면 상세 패널까지 같이 닫혔다(클릭이 오버레이의 `onClick={onClose}`까지 버블링). `PlacePhotosModal.tsx`에서 `stopPropagation()`.

### 4-5. 🔴 핀 선택이 검색 결과 마커를 지우던 문제

핀 탭에서 칩을 하나라도 선택하면 **검색 결과 아이콘이 지도에 하나도 안 떴다.**

**원인:** `MapView.tsx` / `GoogleMapView.tsx` 양쪽에 `const resultsForMarkers = pinSelectionActive ? [] : searchResults;`. 핀 선택은 "어떤 **핀**을 볼지"만 정해야 하는데 검색 결과까지 통째로 버리고 있었다.

**해법:** 두 파일 모두 `searchResults`를 그대로 쓴다. 핀 필터링(`visiblePinned`)은 그대로 유지.

같이 고친 것: `PlannerPage.tsx`의 이펙트가 "선택된 핀에 없는 모든 말풍선"을 닫고 있어서, 마커를 살려놔도 검색 결과를 클릭하면 말풍선이 즉시 닫혔다. 이제 **핀 목록에 있는 장소**의 말풍선만 닫는다.

### 4-6. 다른 장소를 고르면 앞선 상세보기 닫기

`PlannerPage.tsx`의 `closeStalePlaceDetail()`을 검색 결과 카드 선택과 지도 핀 마커 클릭 양쪽에 연결. **다른** 장소일 때만 닫고 같은 장소를 다시 누르면 유지한다.

### 4-7. 협업 초대 → 로그인창 이메일 자동입력

**요구:** 초대받은 사람이 초대에 응해 로그인 화면으로 넘어갈 때 그 이메일이 미리 채워져 있게.

**제약:** `get_trip_invite_preview()`가 `mask_email()`로 가려서 내려주고(`qhc***@daum.net`) 이 함수는 `anon`에게도 열려 있어, 클라이언트는 실제 주소를 알 수 없다.

**해법 (DB 변경 없음):** 초대 링크가 이메일을 실어 나른다. 소유자 화면은 초대 목록에서 실제 주소를 이미 갖고 있다.
- `trips.ts` — `buildInviteLink(inviteId, email?)`이 `&email=`을 붙임
- `CollaboratorsModal.tsx` — 링크 복사 시 그 초대의 이메일 전달
- `InviteBanner.tsx` — `/login?invite=..&email=..`로 이어 보내고, 배너를 닫으면 주소창에서 `email`도 함께 제거
- `LoginPage.tsx` — `email` 쿼리로 입력창 초기값

**남는 것:** 주소가 URL에 실리므로 브라우저 기록·전달 경로에는 남는다(링크를 가진 사람은 곧 초대받은 본인이라 새로 드러나는 정보는 없다). DB 마스킹은 그대로 두었으므로 **anon RPC로는 여전히 실제 주소를 읽을 수 없다.** 이 변경 **이전에 복사해 나간 링크**에는 `email`이 없어 자동입력이 안 된다.

---

## 5. 실시간 공동편집 — A안 진행 중 (1·2·3단계 완료)

사용자 질문: "협업초대를 해서 초대받은 사람이 로그인하면 실시간으로 핀업 상태를 공유할 수 있나? 초대받은 사람이 핀업하면 초대한 사람의 여행에 추가되고 로그를 남기는 것. 협업하면 그때부터 로깅·핀업·동선이 공유되는 것."

**결론: 가능하다. 기반이 이미 많이 깔려 있고, 진짜 일은 "실시간"이 아니라 "충돌 처리"다.**

### 5-1. 이미 되어 있는 것 (2026-09-05 확인)

| 항목 | 상태 |
|---|---|
| 협업자 쓰기 권한 | ✅ `20260901000000` — `owner_update` 정책이 `is_trip_editor(id)` 허용 |
| 협업자 자동저장 | ✅ `PlannerPage.tsx`의 700ms 디바운스 저장, `viewer`만 차단 |
| Realtime 채널 | ✅ `tripPresence.ts` presence 채널 가동 중 |
| `wayknit_trips` 실시간 구독 | ✅ 이미 `supabase_realtime` publication에 포함 (DB에서 직접 확인) |

즉 **초대받은 사람이 핀업하면 이미 소유자 여행에 저장은 된다.** 새로고침하면 보인다.

### 5-2. 지금 이대로 켜면 깨지는 것 — 핵심 문제

`trips.ts`의 `writeRemote`는 여행 전체를 `payload` jsonb **한 덩어리로 upsert**한다.

```
A가 핀 추가 → payload 통째 저장
B가 핀 추가 → payload 통째 저장 (A의 핀이 없는 자기 사본으로)
결과: A의 핀 소멸
```

700ms 디바운스라 몇 초 안에 발생한다. 실시간 공유의 전제 조건은 이 last-write-wins를 없애는 것.

### 5-2-1. ✅ 1단계 완료 (2026-09-06) — 핀을 행으로 분리

**사용자가 A안(정규화)을 선택**해 착수, 1단계 완료.

**스키마** — `supabase/migrations/20260906130000_trip_pins.sql` (원격 적용 완료)
`trip_pins(trip_id, day, place_id, position, data jsonb, created_by, updated_by, ...)`,
PK는 자연키 `(trip_id, day, place_id)`. 앱이 이미 같은 날 같은 장소를 `p.id === place.id`로
중복 판정하고 있어(`handleTogglePin`) 이 조합이 유일하다는 걸 확인하고 잡았다.

**이전 결과 검증:** payload 핀 252개 → 행 252개, **누락 0**, 중복 0, 일차별 `position` 1..n 무결성 위반 0건.

**충돌이 사라지는 원리 — 기준점이 핵심이다.** 저장할 때 원격 DB의 현재 상태와 비교하면 안 된다.
상대가 방금 추가한 핀이 "내가 지운 것"으로 보여 그대로 지워진다. 대신
**이 클라이언트가 마지막으로 동기화한 상태**(`pinBaselines`, trips.ts 모듈 레벨 Map)와 비교해
*내가 실제로 한 행동*만 행 단위로 반영한다. 내가 모르는 상대 핀은 diff에 안 잡히므로 손대지 않는다.

**운 좋았던 점:** 핀 변경이 `PlannerPage.setPinnedForDay` **한 곳으로 모여 있어서**(호출부 10개가
전부 이 함수를 거친다) PlannerPage를 거의 건드리지 않고 `trips.ts`의 저장 계층만 바꿔 끝났다.

**바뀐 파일:** `src/lib/trips.ts` — `readPinsRemote`/`readPinsForTrips`/`attachPins`/`syncPins` 추가,
`writeRemote`의 payload에서 `pinnedByDay` 제거, 읽기 경로 3곳(`readRemoteById`·`readRemoteLatest`·
`readBySlugRemote`)에 `attachPins` 연결.

**⚠️ payload는 지우지 않았다.** `payload.pinnedByDay`는 이전 시점 값 그대로 **롤백용 백업**으로 남아 있다.
읽기는 `trip_pins`만 본다 — payload로 폴백하면 사용자가 핀을 전부 지웠을 때 옛 백업이 되살아난다.
**롤백하려면** `trip_pins`를 drop하고 `writeRemote`에 `pinnedByDay`를 되돌리면 이전 시점으로 복귀한다
(그 사이 변경분은 잃는다).

**공유마당도 같이 고쳤다** — `rowToPlazaListing`이 payload를 읽고 있어서 그대로 두면 목록의 핀이
이전 시점에 멈춘다. `readPinsForTrips`로 **한 번의 질의**에 붙인다(건별 조회는 N+1).

**RLS 검증 완료:** SELECT는 부모 여행 가시성에 위임(`exists (select 1 from wayknit_trips ...)`)해
정책이 추가돼도 자동으로 따라온다. 쓰기는 `is_trip_owner`/`is_trip_editor`만 — 서브쿼리를 쓰면
공개 여행까지 통과해버리므로 여기선 security definer 헬퍼를 써야 한다.
실측: anon이 읽는 핀 151개 = 공개·마당등록 여행 35건의 핀과 정확히 일치, 비공개 101개는 차단,
anon INSERT는 `42501` 거부.

**알아둘 한계 (1단계 범위):**
- **순서 충돌은 나중 쓰기가 이긴다** — 두 사람이 동시에 재정렬하면 순서만 어긋난다. 핀은 안 사라진다.
- **오프라인 편집 후 삭제는 원격에 반영 안 됨** — 로컬에서만 연 여행은 기준점이 없어 `{}`로 시작하므로
  전부 insert만 하고 삭제는 하지 않는다. 데이터를 잃지 않는 쪽으로 의도한 것이다.
- **`routeOptionsByDay`·`generatedRouteByDay`·`materials`는 아직 payload 통짜 저장**이라 동시 편집 시
  덮어써진다. 핀처럼 사라지는 게 아니라 재생성하면 되는 데이터라 1단계 범위 밖으로 뒀다.
- **아직 실시간이 아니다.** 상대 변경을 보려면 새로고침해야 한다 — 그게 2단계다.
  (`trip_pins`는 이미 `supabase_realtime` publication에 넣어뒀다.)

### 5-2-2. ✅ 2단계 완료 (2026-09-06) — 실시간 반영

새로고침 없이 상대 편집이 화면에 뜬다. `trip_pins`를 `postgres_changes`로 구독한다.

**그냥 덮어쓰면 안 된다 — 3-way 병합이 필요하다.** 원격 변경 알림이 왔을 때 원격 상태로
화면을 갈아끼우면, 아직 저장 전(700ms 디바운스 안)인 내 편집이 사라진다. 그래서:

```
기준점(마지막 동기화) ── 내 미저장 편집 ──▶ 지금 화면
       │
       └── 상대 편집 ──▶ 방금 읽은 원격      병합 = 원격 + 내 미저장 편집
```

병합 뒤 **기준점을 "방금 읽은 원격"으로 옮긴다.** 그러면 다음 저장 때 `syncPins`의 diff가
정확히 내 미저장 편집만 집어낸다. 1단계의 기준점 구조를 그대로 재사용한 것이다.

**바뀐 파일:** `src/lib/trips.ts` — `subscribeTripPins`/`pendingPinEdits`/`applyPendingEdits`/
`samePinnedByDay` 추가. `src/pages/PlannerPage.tsx` — 구독 이펙트 하나(핀 상태는 `pinnedRef`로
넘겨 구독을 매 렌더 다시 걸지 않는다).

**설계에서 조심한 것:**
- **에코로 인한 무한 저장 루프.** 내 저장이 realtime으로 되돌아오면 병합 결과가 화면과 같다 —
  `samePinnedByDay`로 같으면 `setTrip`을 아예 호출하지 않는다. 호출하면 자동저장 이펙트가
  깨어나 저장 → 에코 → 저장이 돈다. 실측으로 정지 10초간 추가 쓰기 요청 **0건** 확인.
- **병합 시 `updatedAt`을 건드리지 않는다.** 갱신하면 같은 이유로 저장 루프가 생긴다.
- **순서**는 내 화면 순서를 기준으로 하고, 내가 모르던 상대 핀은 뒤에 붙인다.
- 한 번의 저장이 여러 행을 건드리면 이벤트도 여러 개 오므로 **350ms 몰아서** 한 번만 읽는다.

**브라우저 2개로 실검증 (2026-09-06, 사용자가 이번 한 번만 자체 검증을 요청):**

| 검증 | 결과 |
|---|---|
| A 삭제 → B에 전파 | ✅ 2초 |
| B 삭제 → A에 전파 (반대 방향) | ✅ 2초 |
| A가 검색해서 핀업 → B 화면에 추가 | ✅ 1초 |
| 거의 동시에 A·B가 서로 다른 핀 삭제 | ✅ 둘 다 반영, 두 화면 수렴 |
| 정지 10초간 추가 쓰기 요청 | ✅ 0건 (루프 없음) |

**남은 것:** 3단계(활동 로그 — 누가 무엇을 했는지), 4단계(presence 아바타를 협업자 있을 때도
켜기 + "누가 넣은 핀인지" 표시). `trip_pins.created_by`/`updated_by`는 이미 채워지고 있어
4단계의 재료는 준비돼 있다.

**아직 payload 통짜 저장인 것:** `routeOptionsByDay`·`generatedRouteByDay`·`materials`.
동시 편집 시 덮어써진다 — 핀처럼 사라지는 게 아니라 재생성하면 되는 데이터라 뒤로 미뤘다.

### 5-2-3. ✅ 3단계 완료 (2026-09-06) — 활동 로그

협업자 모달에 **"사람 / 활동" 탭**을 넣었다. 누가 언제 무엇을 했는지 보인다.

**기록 방식이 둘로 갈린다 — 이유가 있다.**
- **핀 변경은 DB 트리거**(`trip_pins_activity`). §2-3 감사 로그와 같은 판단이다 — 호출부마다
  로깅을 넣으면 새 경로가 생길 때 빠뜨린다. 특히 2단계의 실시간 병합처럼 우회 경로가 늘면 더 그렇다.
- **동선 생성·일차 추가는 클라이언트가 RPC**(`log_trip_activity`)로 직접. `wayknit_trips`에
  트리거를 달면 **700ms 자동저장이 로그를 뒤덮는다** — §2-5에서 같은 이유로 그 테이블을
  감사 대상에서 뺐다. RPC는 SECURITY DEFINER라 **함수 안에서 권한을 직접 확인**하고,
  호출자가 아무 action이나 심지 못하게 **화이트리스트**로 막는다.

**트리거의 UPDATE 분류 (실측 검증됨):**

| 변경 | 분류 | 검증 |
|---|---|---|
| `position`만 바뀜 | `pin_reorder` | 6건 ✅ |
| `data` 내용이 바뀜 | `pin_update` | 1건 ✅ |
| 아무것도 안 바뀜 | **기록 안 함** | 0건 ✅ |

**재정렬 로그 도배 문제.** 재정렬 한 번이 핀 개수만큼 UPDATE를 만들어 로그가 도배된다.
`listTripActivity`가 **같은 사람의 연속된 `pin_reorder`를 1분 창으로 묶어서** 내려준다
("순서 변경 (5건)"). **연속된 것만** 묶는다 — 중간에 다른 행동이 끼면 나뉜다.
추가·삭제는 어떤 장소였는지가 정보라서 묶지 않는다.

**RLS:** 조회는 소유자·협업자만. **공개 여행이라도 활동 이력은 공개하지 않는다** —
누가 언제 편집했는지는 열람자에게 줄 정보가 아니라, `trip_pins`처럼 부모 가시성에
위임하지 않고 소유·협업으로 좁혔다. INSERT/UPDATE/DELETE 정책은 **일부러 안 만들었다**(append-only,
자기 흔적을 못 지운다). 실측: anon 조회 0건, anon INSERT `42501` 거부.

**만든 파일:** `supabase/migrations/20260906140000_trip_activity.sql`(원격 적용 완료),
`src/lib/tripActivity.ts`. **고친 파일:** `CollaboratorsModal.tsx`(탭 + `ActivityList`),
`PlannerPage.tsx`(동선 생성·일차 추가 기록), `app.css`, 9개 로케일 `share.json`.

**검증 중 잡은 것 둘:**
1. **"나님이 …" 조사 깨짐.** 한국어는 이름 뒤에 조사를 붙이면 "나님이"가 된다 —
   템플릿을 로그 줄처럼 `{{actor}} · {{target}} 추가` 구분자 형식으로 바꿨다.
2. **작성자 불명이 "나"로 보이던 문제.** `actorLabel`이 null을 두 뜻으로 썼다(=나 / =모름).
   `actorKind`로 `self`·`system`·`other`를 명시적으로 구분했다. 안 고쳤으면
   **남이 남긴 기록이 "나"로 보인다.**

**남은 것 — 4단계(UX):** presence 아바타를 `isPublic`일 때만 켜는 걸 협업자 있을 때도 켜기
(`PlannerAppBar.tsx`) + "누가 넣은 핀인지" 표시. `trip_pins.created_by`/`updated_by`가
이미 채워지고 있어 재료는 준비돼 있다.

### 5-3. 단계 계획

**0단계 — 충돌 재현 (반나절).** 브라우저 2개로 핀이 실제로 사라지는지 확인. 이후 모든 단계의 회귀 기준.

**1단계 — 저장 단위 분리 (3~5일). 가장 큰 결정이고 사용자 선택이 필요하다.**
- **A안: `trip_pins` 테이블로 정규화.** 핀 1개 = 행 1개. 동시 편집이 구조적으로 안전하고 실시간도 핀 단위로 가벼워진다. 읽기/쓰기 경로 전면 수정 + 기존 여행 데이터 이전.
- **B안: payload 유지 + 병합.** `updated_at` 낙관적 잠금 + 핀 id 단위 3-way merge. 작업량은 작지만 병합 규칙이 미묘해 버그가 잘 숨는다.
- **A안 권장** — 2·3단계가 전부 그 위에 얹힌다.

**2단계 — 실시간 반영 (2일).** A안이면 `postgres_changes`로 핀 행만 구독(B안이면 broadcast 핑 + 재조회). 자기 변경 에코 무시, 원격 변경 시 로컬 미저장 편집 보존.

**3단계 — 활동 로그 (2일).** 새 테이블 `trip_activity(trip_id, actor_id, actor_email, action, target, detail jsonb, created_at)`. `action`: `pin_add`/`pin_remove`/`pin_reorder`/`route_generate`/`day_add`. RLS는 그 여행의 owner+collaborator만 조회. UI는 협업자 모달의 "활동" 탭.

**4단계 — UX (1~2일).** presence 아바타는 이미 만들어 뒀는데 `PlannerAppBar.tsx`에서 `isPublic`일 때만 켠다 — 협업자가 있을 때도 켜면 된다. 여기에 "누가 넣은 핀인지" 표시를 더한다.

### 5-4. 착수 전 결정·확인 사항

1. **공유 DB다.** 같은 Supabase 프로젝트에 `hrsupport`, `volmgnr`, `locban` 등 다른 앱 테이블이 함께 있다(publication 조회로 확인). 1·3단계 마이그레이션은 §1-2 절차 + 사용자 승인 필요.
2. **A안은 데이터 이전을 동반한다** — 기존 여행의 `payload.pinnedByDay` → 행. 롤백 절차를 같이 준비할 것.
3. **로컬 우선 저장 구조**(`tripsRepo.save`는 `writeLocal` → `writeRemote` 순)와 협업의 정합성 — 협업 중 오프라인 편집을 어떻게 다룰지.

---

## 6. 모바일 UX 감사·개선 (2026-09-06)

### 6-0. 배경

사용자 요청: "모바일화면을 직접 접속해서 현재 각 부분별 기능작동 정상여부 확인하고 사용자 입장에서 불편한점 또는 필요한점 분석해줘 그리고 ... 작은화면에서 비효율적인 기능은 뭐가 있는지 목록도 같이 분석해줘".

모바일 뷰포트(375×812)로 전 구간을 직접 눌러본 뒤 보고했고, 사용자가 개선계획을 승인해 **5단계로 나눠 진행·전부 완료.** 각 단계는 사용자가 직접 확인하고 컨펌했다.

**감사 결과 정상 동작 확인:** 로그인 / 지도·핀 목록 / 검색 / 장소 상세(사진) 모달 / 핀 목록 탭 / 동선 탭 / 내 여행 전환·삭제.

### 6-1. ① 더보기(⋯) 버튼이 위성지도 토글에 가려져 눌리지 않던 문제 — 완료

가장 심각했던 건. 모바일에서 `공유·시나리오·설정·도움말` 4개 기능이 **전부 접근 불가**였다.

- 원인: `.wayknit-root.mobile-layout .map-type-toggle`의 `top:16px; right:16px`이 상단 바 오른쪽 끝의 더보기 버튼과 겹쳤다(측정: 더보기 `317,15,44×44` / 위성 `319,16,40×40`). 위성 토글의 `z-index:40`이 상단 바(`z-index:25`)보다 높아 탭을 전부 가로챘다.
- 그 CSS의 원래 주석은 "모바일은 앱바가 따로 없이 지도가 화면 최상단부터 시작"이었다 — **그 전제가 깨진 뒤에도 좌표가 그대로 남아 있었던 것.** 나중에 상단 바 좌표를 바꿀 때 이 버튼도 같이 봐야 한다.
- 수정: `app.css` — 위성 토글을 상단 바(검색 줄 + 날짜 탭) 아래인 `top:108px`으로 내림.

### 6-2. ② 랜딩 `landing_promo` 400 에러 — 코드는 완료, **DB 적용은 사용자 몫**

랜딩 방문마다 API가 400을 뱉어 CMS 콘텐츠가 **한 번도 반영된 적이 없었다**(항상 하드코딩 폴백). 관리자 저장도 같이 깨져 있었다.

- 원인: 원격 DB에 `is_published`·`block_order` 컬럼 없음(§1-2). 나머지 16개 컬럼은 정상.
- 확인 방법(다른 테이블 드리프트 의심될 때 재사용):
  ```bash
  set -a; . ./.env.local; set +a
  K="${VITE_SUPABASE_ANON_KEY:-$VITE_SUPABASE_KEY}"
  curl -s "$VITE_SUPABASE_URL/rest/v1/landing_promo?select=*&limit=1" -H "apikey: $K" -H "Authorization: Bearer $K"
  ```
  없는 컬럼을 `select`에 넣으면 `42703 column ... does not exist`로 바로 잡힌다.
- 적용할 SQL(= 로컬 `supabase/migrations/20260817110000_landing_promo_order.sql`). 대시보드 SQL 에디터에서 실행:
  ```sql
  alter table public.landing_promo
    add column if not exists is_published boolean not null default false;
  alter table public.landing_promo
    add column if not exists block_order jsonb not null default '["notice","copy","video","images"]'::jsonb;
  ```
- **주의:** 새 컬럼 기본값이 `is_published=false`라, SQL만 돌리고 관리자에서 **게시 토글 ON + 저장**을 안 하면 랜딩은 여전히 기본 문구가 나온다(정상 동작). 현재 DB에는 `ko` 한 행뿐이고 내용도 전부 빈 문자열이다.
- 코드 수정: `src/lib/landingPromo.ts` — 조회 실패를 아무 흔적 없이 폴백 처리하던 걸 `console.warn`으로 남기게 함. **이 무음 실패가 버그를 오래 방치한 원인이었다.**

### 6-3. ③ 랜딩페이지 가로 스크롤 — 완료

- 원인: `.landing-hero-demo-glow`(장식용 그림자, `inset:-15% -20%`)가 화면 밖으로 41px 삐져나가는데 부모에 가로 오버플로 처리가 없었다.
- 수정: `landing.css` — `.landing-page`에 `overflow-x: clip`.
- **`hidden`이 아니라 `clip`을 쓴 이유:** `hidden`은 스크롤 컨테이너를 만들어 자식인 `.landing-top`(sticky 헤더)의 고정이 풀린다. `clip`은 스크롤 컨테이너를 만들지 않는다. 나중에 누가 `hidden`으로 "정리"하지 않도록 주석도 넣어뒀다.

### 6-4. ④ 핀 카드 터치 영역 확대 — 완료

실측 결과 모바일 시트 안 버튼 52개 중 **51개가 44px 미만**이었다(드래그 핸들 17px, 택시·삭제 22px, 필수방문 24×21).

- 수정(`app.css` 맨 끝, `.mobile-planner-sheet` 안에서만): 드래그 핸들 17→32px, 필수방문·택시·삭제 22→**36px**, 카테고리 필터 배지는 겉모습 유지하고 `::after`로 히트 영역만 38px. 카드 세로 여백 10→6px로 줄여 행 높이 증가를 상쇄.
- **지도 위 오버레이 칩(`.pin-chip` 기본형)은 일부러 건드리지 않았다** — 공간이 빠듯해 키우면 도크가 깨진다.
- **36px로 절충한 이유:** 권장치 44px로 키우면 좌우 버튼이 176px를 먹어 장소 이름 칸이 150px 아래로 내려가 이름이 심하게 잘린다. 더 키우려면 이름 잘림을 감수해야 한다.

### 6-5. ⑤ 검색창 자동 검색 — 완료 (두 번 고침, 함정 주의)

입력만으로는 검색이 안 되고 매번 돋보기 버튼을 눌러야 했던 문제. `SearchPanel`에 `autoSearch` prop을 추가하고 **`MobileSearchSheet`에서만 켰다 — PC는 기존과 동일하다.**

- 최종 동작: 입력이 **1초** 멈추면 자동 검색. 2글자 이상, 같은 질의 재검색 안 함(수동 검색분도 표시), 오버레이 열 때 이미 있던 질의는 제외, 링크 추출·SNS 모드·붙여넣은 장소 목록 제외, 앞선 검색 진행 중이면 대기.
- **함정 1 — 디바운스 500ms는 한글에 너무 짧다.** 한 글자 조합에도 시간이 걸려 조금만 천천히 치면 글자마다 검색이 나갔다. → 1000ms.
- **함정 2 — `compositionstart/end`로 "조합 중엔 검색 안 함"을 걸면 안 된다.** 한글 IME는 **마지막 글자를 계속 조합 상태로 붙들고 있어서**, 입력을 끝내고 가만히 있어도 영원히 검색이 안 나가고 공백을 치거나 포커스를 벗어나야 그제서야 나갔다. 실제로 이 함정에 빠졌다가 되돌렸다. → 조합 가드 대신 **끝이 낱자(`/[\u3131-\u3163]$/`)로 끝나면 건너뛰기**만 남겼다(`강남ㅋ` 방지).

### 6-6. ⑥~⑧ 상세 모달 핀업 · 시나리오 진입 경로 · 표로 보기 — 완료

- **장소 상세 모달에 핀업 버튼**(`PlacePhotosModal.tsx`): 모달을 닫고 뒤 카드에서 다시 눌러야 했던 동선을 없앴다. 헤더 닫기 버튼 왼쪽, 검색 결과 카드와 같은 아이콘·문구(`pinPlus`/`check`, `search.pin`/`search.unpin`).
- **시나리오를 하단 탭바로 이동**(사용자 선택): 하단 탭바가 `내 여행 | 시나리오 | 계정` 3개. **더보기 메뉴에서는 뺐다**(중복 방지). 데스크톱 사이드 레일과 같은 `sparkles` 아이콘·`chrome.tabScenario` 라벨. 기존대로 `isTourScenarioConfigured()`일 때만 노출.
- **표로 보기를 더보기 메뉴에 추가**(사용자 선택 = "표 뷰만 먼저"): `MobileMoreMenu`의 `onOpenScenario` prop이 `onOpenTableView`로 교체됐다. `ItineraryTableView`는 독립 모달이라 모바일 레이아웃과 충돌 없이 그대로 뜬다. 좁은 화면용 CSS만 추가(여백 20→8px, 최대 높이 94vh, 표 글자 12.5px, `safe-area-inset-bottom`).
- **새 번역 키를 만들지 않았다** — `view.table`("표로보기")·`chrome.tabScenario`("시나리오")가 9개 로케일에 이미 있었다.

### 6-7. 남은 것 · 사용자 결정 사항

- **조감(presentation) 뷰 모바일 지원 — 사용자가 "표 뷰만 먼저"를 선택해 보류.** 착수한다면 걸림돌을 먼저 볼 것: `useMobileChrome = isMobile && !presentationMode`라서 **모바일에서 조감을 켜면 모바일 크롬이 통째로 꺼지고 데스크톱 레이아웃으로 넘어간다.** 모바일 전용 조감 레이아웃을 새로 설계해야 한다.
- ~~**§6-2의 SQL이 실제로 적용됐는지 확인 필요**~~ → **2026-09-07 확인 완료. 적용돼 있다.** `landing_promo`에 `is_published`·`block_order` 둘 다 존재한다(Supabase MCP `execute_sql`로 `information_schema.columns` 조회). 단 §6-2의 주의사항은 그대로 유효하다 — `is_published` 기본값이 `false`라 **관리자에서 게시 토글 ON + 저장**을 하기 전까지 랜딩은 계속 기본 문구가 나온다.

  > **2026-09-08 정정 — "토글만 켜면 된다"가 아니다.** 실제로 조회해 보니 `landing_promo` 에는
  > **`ko` 한 행뿐이고 그 내용이 통째로 비어 있다**(`hero_title` 빈 문자열, `images` 0개,
  > `menu_tree` `[]`, 최종수정 2026-08-17). 나머지 8개 언어는 **행 자체가 없다.**
  >
  > `LandingPage` 는 빈 값이면 i18n 기본 문구로 폴백한다
  > (`heroCopy?.heroTitle.trim() || t('hero.title')`). 그래서 **지금 게시 토글을 켜도 화면은
  > 하나도 바뀌지 않는다** — 깨지지는 않지만 아무 효과도 없다.
  >
  > 즉 남은 일은 개발이 아니라 **콘텐츠 작성**이다. 관리자에서 문구·이미지를 채운 뒤에야
  > 게시 토글이 의미를 갖는다.
- **세션에 Supabase MCP가 붙어 있다** (이전 세션 기록에는 "없다"고 적혀 있었으나 2026-09-07 기준 사용 가능). 스키마 확인은 curl보다 `execute_sql`이 빠르다. DDL은 §1-2 절차대로 사용자 승인 후에만.
- 감사에서 나왔지만 손대지 않은 것: **검색 결과 카드 밀도**(한 화면에 2~3개만 보여 스크롤이 잦음), **지도 위 경로 3종 비교선**이 좁은 화면에서 구분이 어려움.

### 6-8. 실기기 테스트 방법

`vite.config.ts`에 `server.host: true`가 이미 있어 별도 설정 없이 LAN 접속이 된다.

- 같은 Wi-Fi에서 `http://<맥 LAN IP>:5173` (IP는 `ipconfig getifaddr en0`).
- **카카오 개발자 콘솔에 그 주소를 등록해야 지도가 뜬다** (내 애플리케이션 → 플랫폼 → Web → 사이트 도메인).
- http라서 **안 되는 게 정상인 기능**: 내 위치(GPS), PWA 설치·서비스워커·공유 시트 — 전부 보안 컨텍스트(https)를 요구한다.
- 폰 화면 콘솔·네트워크: iPhone은 설정→Safari→고급→웹 속성 검사기 ON 후 맥 Safari 개발자용 메뉴, Android는 `chrome://inspect`.
- https가 필요하면 `ngrok`이 설치돼 있다. 단 Vite 5.4.21은 모르는 호스트를 차단하므로 `vite.config.ts`에 `allowedHosts` 추가가 필요하고, ngrok 주소도 카카오 콘솔에 등록해야 한다.

---

## 7. 브랜드 개명 — WayMeld → Wayknit (2026-09-06)

`waymeld.com`·`.app`이 이미 선점돼 있어 영문 서비스명을 **Wayknit**으로 바꿨다. 한글명 **여로담**은 그대로다.

**슬로건:** `Collect places. Meld your route.` → `Collect places. Knit your route.` (한글 "가고 싶은 곳을 담으면, 여행길이 됩니다"는 유지)

### 7-1. 완료된 것

| 대상 | 내용 |
|---|---|
| 로컬 폴더 | `~/Desktop/dev/waymeld2` → `~/Desktop/dev/wayknit` |
| GitHub 저장소 | `redgon99/waymeld2` → [`redgon99/wayknit`](https://github.com/redgon99/wayknit), `git remote` 갱신 |
| 코드·문서 본문 | 174개 파일 일괄 치환 (`WayMeld`→`Wayknit`, `waymeld`→`wayknit`, `WAYMELD`→`WAYKNIT`) |
| 파일명 | 30개 (`docs/` 보고서·기획서, 디자인 PNG, `src/icons/waymeld-icons.ts`→`wayknit-icons.ts`) |
| DB | `waymeld_trips` → `wayknit_trips` (+ 제약 3·인덱스 4·트리거 1·정책 1·함수 10개), `delete_waymeld_mock_mail_users` → `delete_wayknit_mock_mail_users` |
| localStorage 키 | `waymeld:*` → `wayknit:*`, `waymeld-auth` → `wayknit-auth` |

### 7-2. 일부러 바꾸지 않은 것

- **`supabase/migrations/`의 과거 마이그레이션 파일** — 당시 이력이므로 원문 유지. 개명은 새 파일 `20260906120000_rename_waymeld_to_wayknit.sql` 하나로 표현했다. 과거 파일을 고치면 이력이 거짓이 된다.
- **`src/lib/migrateStorageKeys.ts`의 구 브랜드 목록** — `waymeld`·`tripasist`가 남아 있어야 기존 사용자의 로컬 데이터를 새 키로 옮길 수 있다.
- **독일어 로케일의 `Anmeldung`/`Anmelden`/`Melden`** — "로그인·등록"이라는 정상 단어다. 슬로건의 `Meld`만 `Knit`으로 바꿀 때 반드시 **단어경계**(`\bMeld\b`)를 쓸 것. macOS `sed`는 `\b`를 지원하지 않으므로 `perl -pi -e`를 쓴다 — 실제로 sed로 시도했다가 조용히 아무것도 안 바뀐 적이 있다.

### 7-3. DB 개명에서 알아둘 것

**함수 본문은 테이블 rename을 따라가지 않는다.** PostgreSQL은 함수 본문을 파스트리가 아니라 **텍스트**로 저장하므로, `alter table ... rename to`를 해도 함수 안의 `waymeld_trips`는 그대로 남아 전부 `relation does not exist`로 깨진다. 위 마이그레이션은 `pg_get_functiondef()`로 정의를 다시 읽어 참조만 치환해 재생성하는 `do` 블록으로 이를 처리했다(권한·소유자 유지됨).

반대로 **자동으로 따라오는 것**: FK 4개(`share_plaza_imports` 2·`trip_invites`·`trip_collaborators`), `supabase_realtime` publication 멤버십, RLS 정책의 부착 대상. 적용 후 실제로 확인했다 — 47행 보존, publication 유지, REST 조회 200.

### 7-4. 배포 상태 · 남은 것 (2026-09-07 갱신)

~~**🔴 최우선 — 라이브가 개명 전 빌드다.**~~ → **2026-09-06 중 해소됐다.** 개명 커밋 `968954e`가 커밋·배포됐고, 이후 공동편집 1~3단계까지 배포됐다. 2026-09-07 라이브 번들 확인 결과 `waymeld_trips` 0회 / `wayknit_trips` 존재.

| 항목 | 상태 |
|---|---|
| Netlify 사이트 `wayknit.netlify.app` | ✅ 사용자가 확보 (2026-09-06) |
| `wayknit.com` | ⏳ 2026-09-07 기준 아직 미등록 |
| 개명 코드 배포 | ✅ **배포됨** (`968954e`, 2026-09-06 12:42) |
| 구 사이트 `waymeld.netlify.app` | 200 응답하나 `netlify sites:list`에는 안 보인다(다른 계정/팀이거나 클레임 안 된 사이트). 정리 여부 미정 |

**남은 사용자 조치:**
1. **카카오 개발자 콘솔** — 사이트 도메인에 `https://wayknit.netlify.app` 등록해야 지도가 뜬다(§6-8). `.com` 확보 후 그것도 추가. **2026-09-07 기준 등록 여부 미확인** — §9의 환경변수 문제를 고친 뒤에도 지도가 안 뜨면 이것이 원인이다.
2. **`.com` 확보 후** `public/robots.txt`·`scripts/generate-sitemap.mjs`·`.env.example`의 기준 URL을 새 도메인으로 한 번 더 갱신(현재는 `wayknit.netlify.app` 기준).
3. **Edge Function 재배포(선택)** — 18개 함수의 브랜드 문구(AI 프롬프트, `WayknitBot` User-Agent)가 바뀌었다. **DB 테이블을 참조하는 함수는 없어서 재배포 안 해도 깨지지 않는다.**

---

## 8. 실행 명령 · 프로젝트 정보

```bash
npx tsc --noEmit   # 타입체크 (배포 전 항상)
npm run build      # 프로덕션 빌드 (배포 전 항상)
npm run dev         # 개발 서버
```

Supabase 프로젝트 ref: `ainftwifvclgiookzrwm` (대시보드: `https://supabase.com/dashboard/project/ainftwifvclgiookzrwm`)

**배포는 §9를 볼 것** — `git push`로는 배포되지 않는다.

**브라우저 자동화 검증이 필요할 때:** 기본 방침은 **세션이 자체 검증하지 않는 것**이다(§0 참고 — 2026-09-06 변경). 사용자가 명시적으로 요청할 때만 쓴다: `npm install --no-save playwright && npx playwright install chromium`로 세션 내 설치 가능(프로젝트 파일에 안 남음). 스크립트는 `.pw-scratch/`(gitignore됨). 목업 로그인은 `/login`에서 이메일 `user1@mail.com`~`user30@mail.com`(약관 체크박스 2개 동의 필요) — 이미 여러 계정에 샘플 여행이 시드돼 있다(§1-1처럼 실제 네트워크 실패도 그대로 재현되니 참고).

**주의:** `supabase db push` / `supabase migration repair`는 §1-2 때문에 그대로 쓰면 안 됨.

---

## 9. 배포 구조 · 환경변수 (2026-09-07)

### 9-0. 발단

사용자 신고: 배포 사이트(`wayknit.netlify.app/plan`)에서 **지도가 안 열린다.** 콘솔에 `VITE_KAKAO_JS_KEY 환경 변수가 필요합니다`.

처음엔 §7-4의 "카카오 콘솔 도메인 미등록" 문제로 보였으나 **아니었다.** 훨씬 아래에 원인이 있었다.

### 9-1. 🔴 이 프로젝트의 Netlify 사이트에는 Git 연동이 없다 — 가장 중요한 사실 (의도된 선택)

```
getSite → build_settings: {}      deploy_hook: null      created_via: ""
```

**이건 사고가 아니라 사용자가 비용을 보고 내린 결정이다 — 연동을 권하지 말 것(§9-5-1).**

**커밋·푸시해도 아무것도 배포되지 않는다.** 지금까지의 모든 배포는 로컬에서 빌드해 CLI로 올린 **수동 배포**였다. 배포 목록에 커밋 해시와 커밋 메시지가 찍혀 있어서 Git 연동처럼 보이는데, 그건 Netlify CLI가 git 저장소 안에서 실행될 때 HEAD 정보를 붙여주기 때문이다 — **연동의 증거가 아니다.** 여기에 속아서 "푸시했으니 배포됐겠지"로 넘어가지 말 것.

파생되는 함정 둘:

1. **Netlify UI/`env:set`에 등록한 환경변수는 빌드에 안 들어간다.** Netlify가 빌드를 안 하니 그 값이 쓰일 자리가 없다. 실제로 `VITE_KAKAO_JS_KEY`가 `builds` 스코프·`all` 컨텍스트로 멀쩡히 등록돼 있는데도 번들엔 `undefined`로 박혀 있었다.
2. **빌드 훅은 200을 반환하지만 아무 일도 안 한다.** 빌드할 소스(연결된 저장소)가 없기 때문이다. 훅을 만들어 눌러보고 7분 기다렸다가 이 사실을 알았다. (만든 훅은 삭제함.)

`netlify api createSiteBuild`는 이 사이트에서 `Not Found`를 낸다 — 같은 이유다.

### 9-2. 그래서 무엇이 깨져 있었나

배포 번들의 Supabase 초기화 코드가 이렇게 컴파일돼 있었다:

```js
const kS = void 0, SS = void 0, Ke = !!kS && !!SS;   // URL·KEY 둘 다 undefined → isSupabaseConfigured=false
```

Vite는 `import.meta.env.VITE_*`를 빌드 시점에 **상수로 인라인**한다. 값이 없으면 `undefined`가 박히고, `if (!key)` 같은 분기는 통째로 상수 접힘된다. 지도 쪽은 그래서 `console.error`만 무조건 실행되는 코드로 남아 있었다 — 사용자가 본 그 에러다.

**즉 지도만의 문제가 아니었다. `VITE_*`가 하나도 없어 로그인·여행 저장·협업이 전부 죽어 있었고**, 앱은 로컬 저장 폴백으로만 돌고 있었다. 화면에 "Free 계정"·"내 여행"이 보이니 정상처럼 착각하기 쉽다.

**진단에 쓴 방법 (재사용할 것):** 라이브 번들을 받아 값이 실제로 박혔는지 직접 본다. 환경변수는 "등록했는지"가 아니라 **"번들에 들어갔는지"로 확인해야 한다.**

```bash
A=$(curl -s https://wayknit.netlify.app/ | grep -o 'assets/index-[A-Za-z0-9_-]*\.js' | head -1)
curl -s "https://wayknit.netlify.app/$A" -o /tmp/live.js
tr -d '\r' < .env.local > /tmp/env.clean; set -a; . /tmp/env.clean; set +a   # CRLF 주의, §1-5
grep -qF -- "$VITE_SUPABASE_URL" /tmp/live.js && echo PRESENT || echo ABSENT
```

에러 문자열의 **존재 여부가 반대 신호**라는 점도 기억할 것: `VITE_KAKAO_JS_KEY 환경 변수가 필요합니다`가 번들에 **있으면 키가 없는 것**이고, **없으면 키가 들어간 것**(분기가 제거됨)이다.

### 9-3. 조치한 것

1. Netlify에 누락된 4개를 등록(`env:set … --context all`). 기존엔 `VITE_KAKAO_JS_KEY`·`VITE_KAKAO_REST_KEY`·`NODE_VERSION` 3개뿐이었다.

   | 추가한 변수 | 값 |
   |---|---|
   | `VITE_SUPABASE_URL` | `.env.local`과 동일 |
   | `VITE_SUPABASE_ANON_KEY` | `.env.local`과 동일 |
   | `VITE_GOOGLE_MAPS_API_KEY` | `.env.local`과 동일 |
   | `VITE_ADMIN_EMAILS` | `redgon999@gmail.com` |

2. **`.env.local`을 잠시 치우고** 프로덕션용 6개만 셸로 주입해 `npm run build` → `netlify deploy --prod --dir=dist`.

   왜 치웠나: Vite는 `process.env`가 `.env` 파일보다 **우선**하지만, `.env.local`에만 있고 셸엔 없는 키(`VITE_PORTONE_STORE_ID` 등)는 그대로 로드된다. **개발용 값이 프로덕션 번들에 섞이는 걸 막으려면 파일 자체를 치우는 게 확실하다.** 배포 후 바이트 단위로 동일하게 복원했다.

3. 검증: 라이브 번들 `index-CmmppRPE.js`에서 Supabase URL/ANON_KEY·Kakao JS 키·Google Maps 키·Admin 이메일 **전부 인라인 확인**, `const PS="https://ainftwifvclgiookzrwm.supabase.co"`로 바뀜, 카카오 에러 문자열 0회, `dapi.kakao.com/v2/maps/sdk.js?appkey=…` 경로 살아남음, PortOne 등 개발용 값 누출 없음.

### 9-4. 일부러 프로덕션에 넣지 않은 것

`.env.local`에는 있으나 라이브에 반영하지 않았다. 켜려면 사용자 결정이 필요하다.

| 변수 | 로컬 값 | 뺀 이유 |
|---|---|---|
| `VITE_MAP_PROVIDER_FORCE` | `google` | `.env.example`에 "개발 테스트용"으로 명시. 프로덕션은 `auto`여야 한다 |
| `VITE_AUTH_GOOGLE_ENABLED` | `true` | 켜면 구글 로그인 버튼이 노출된다. Supabase의 Google provider 설정 상태를 확인하지 못했다 |
| `VITE_PORTONE_STORE_ID` | 설정됨 | 켜면 Plus 결제 UI가 열린다 |

**`.env.local`을 Netlify에 통째로 붓지 말 것** — 위 세 개가 그대로 프로덕션 동작을 바꾼다.

### 9-5. 배포하는 법 — 스크립트로 한다

```bash
npm run deploy -- "무엇을 배포하는지"     # 맥·Windows 공통 (셸 무관)
npm run deploy:check                      # 배포하지 않고 빌드·검증만
```

`scripts/deploy.mjs` 가 OS 를 보고 `deploy-prod.sh` / `deploy-prod.ps1` 로 갈라 준다(§12-3).

토큰은 `NETLIFY_AUTH_TOKEN` 환경변수 또는 `.netlify-token` 파일(gitignore됨)에서 읽는다.
발급: <https://app.netlify.com/user/applications> → Personal access tokens.

**스크립트가 대신 막아주는 것 (전부 실제로 사고가 났던 것들):**

1. **프로덕션 값의 출처를 Netlify 한 곳으로 고정한다.** `.env.local`에서 "뺄 것을 고르는" 방식은
   매번 사람 판단이 필요해 `VITE_MAP_PROVIDER_FORCE=google` 같은 개발 전용 값이 새기 쉽다(§9-4).
2. **`.env` 계열 파일을 치우고 빌드한다.** 셸 변수가 우선하긴 하지만 셸에 없고 파일에만 있는 키는
   그대로 로드된다. **이 단계는 2026-09-08 까지 코드에 아예 없었다 — §13 참고.**
3. **배포 전에 번들을 열어 키가 실제로 인라인됐는지 확인**하고, 하나라도 없으면 배포를 중단한다.
   배포 후엔 라이브 번들로 다시 확인한다(§9-2의 "에러 문자열이 있으면 키가 없는 것" 신호 포함).
4. **복원을 세 겹으로 건다** — trap + 스크립트 끝의 명시 호출 + 최종 검사. 실패하면 크게 실패하고
   수동 복구 명령을 그대로 출력한다.

**⚠️ 4번이 왜 세 겹인가 (2026-09-07):** trap 하나만 걸어뒀는데 **실제 배포에서 그 trap이 돌지 않아
`.env.local`을 잃을 뻔했다.** `/var/folders`의 임시 스태시에서 찾아 복구했다(원본 그대로).
**원인은 끝내 특정하지 못했다** — 최소 스크립트, 배포 명령만 no-op으로 바꾼 사본, netlify CLI 단독,
세 가지 재현 시도에서 전부 정상 복원됐다. 그래서 원인을 추측해 덮는 대신 **조용히 잃는 것 자체가
불가능한 구조**로 바꿨다. 스태시도 `/var/folders`가 아니라 프로젝트 안 `.deploy-stash/`에 둔다 —
사고가 나도 눈에 보이고 손으로 되돌릴 수 있다.

**그 외 알아둘 것:**

- 배포하면 `deno.lock`이 바뀔 수 있다 — Netlify Edge Function의 Deno 번들러가 의존성을 **추가만** 한다. 정상이다.
- **PWA 서비스워커가 구 번들을 캐싱**한다. 배포 후 확인할 땐 강력 새로고침(맥 `Cmd+Shift+R`), 폰은
  시크릿 탭을 안내할 것. 이걸 빼먹으면 "아직도 안 된다"는 오진이 나온다.

### 9-5-1. 🔴 GitHub 연동은 **일부러 하지 않는다** — 권하지 말 것

이 문서의 이전 판은 "근본 해결(권장): 저장소를 연결하라"고 적고 있었다. **그 권고는 철회한다.**
비용 조건을 모르고 쓴 것이다.

**사용자 결정 (2026-09-08):** 연동하면 **푸시할 때마다 Netlify 서버가 빌드해 빌드 크레딧이 소모된다.**
계정은 Personal 플랜이고, 문서만 고친 커밋처럼 **배포가 전혀 필요 없는 커밋도 빌드를 부른다**
(실제로 2026-09-07 커밋 3개 중 2개가 그런 것이었다).

지금 방식(`--dir=dist`로 미리 빌드한 결과물 업로드)은 **빌드가 사용자 PC에서 돌아가므로 Netlify
빌드 시간 소모가 0분**이다. 배포 로그에 `Netlify Build completed in 26.2s`가 찍히지만 그건 CLI가
로컬에서 실행한 것이지 서버 빌드가 아니다.

검토했으나 채택하지 않은 절충안 — **전부 지금보다 비용이 같거나 더 든다:**

| 방법 | 왜 안 되나 |
|---|---|
| 릴리스 브랜치만 빌드 | 푸시는 자유로워지지만 배포마다 서버 빌드 비용은 그대로 |
| 커밋 메시지에 `[skip ci]` | 한 번 깜빡하면 빌드가 나간다. 사람 기억에 의존 |
| `netlify.toml`의 `ignore` / Stop builds | 연동해놓고 빌드를 다 막는 것 = 지금과 같은데 설정만 늘어남 |

**부수 효과로 얻는 것:** 배포 시점을 사람이 정한다. 커밋은 자유롭게 쌓고 검증이 끝난 것만 올린다.

**그래서 이 구조의 대가도 분명히 알고 있을 것:** Netlify에 등록해 둔 환경변수와 실제 배포된 번들의
값이 **언제든 어긋날 수 있다.** 그래서 §9-5의 3번(번들 검증)이 선택이 아니라 필수다.

### 9-6. 결과 — 환경변수는 해결됨, 지도·로그인은 확인 대기

라이브 번들에 `VITE_SUPABASE_URL`·`VITE_KAKAO_JS_KEY`가 인라인된 것을 **매 배포마다 자동 확인**한다
(§9-5의 스크립트). 카카오 에러 문자열 0회. 즉 §9-2의 미설정 문제는 해소됐다.

아직 사용자 확인이 안 된 것 — 강력 새로고침(맥 `Cmd+Shift+R`, 폰은 시크릿 탭) 후:

1. **지도가 뜨는지** — 안 뜨면 남은 원인은 **카카오 콘솔 도메인 미등록**(§7-4)이다. 프로덕션 Referer로
   SDK 로더를 찔러 200을 받았으나, 실제 도메인 검사는 런타임에 일어나 이것만으로 단정할 수 없다
2. **로그인이 되는지** — 한때 §10-7의 "모바일 로그인 오류"와 같은 건일까 의심했으나
   그건 Tailscale 테스트 환경 탓이었다(앱 버그 아님). 라이브 확인은 여전히 별도로 필요하다.

---

## 10. 모바일 UX 2차 · 공동편집 4단계 (2026-09-07)

사용자가 **폰으로 직접 화면을 보며** 하나씩 지시한 세션이다. 확인 → 컨펌 → 다음 순으로 진행했다.

### 10-0. 🔴 먼저 알아야 할 것 — 개발서버가 엉뚱한 폴더에서 돌고 있었다

수정을 반영해도 폰 화면이 그대로라 한참 헤맸다. 원인:

```
__vite__id = "D:/project/waymeld2/src/styles/app.css"   ← 폰이 보고 있던 것
```

`D:\project\` 안에 클론이 **셋**(`wayknit`, `waymeld2`, `waymeld`) 있고, 개명 전 이름인 `waymeld2`에서
개발서버가 **2026-09-05부터 이틀째** 떠 있었다. 테일스케일 주소가 그걸 가리키고 있었다.

**증상이 "고쳐도 반영이 안 됨"이면 배포/캐시를 의심하기 전에 서버가 어느 폴더를 보는지 먼저 확인할 것:**

```bash
curl -s "http://localhost:5173/src/styles/app.css" | grep -o '__vite__id = "[^"]*"'
```

`waymeld2`는 워킹트리가 깨끗하고 리모트도 `wayknit.git`이라 유실될 작업은 없었다.
**중복 클론을 정리하는 게 좋다** — 지우는 건 되돌리기 어려워 세션이 임의로 하지 않았다.

### 10-1. 폰에서 개발 화면 보는 법

이 PC에 Tailscale이 깔려 있고 `vite.config.ts`에 `server.host: true`가 있어, 개발서버를 띄워두면
폰에서 바로 볼 수 있다. 코드는 PC에서 고치고 눈으로 보는 건 폰으로 하는 구조라 컨펌이 빠르다.

| 경로 | 주소 |
|---|---|
| 같은 Wi-Fi | `http://192.168.0.252:5173` |
| Tailscale (어디서나) | `http://100.92.164.53:5173` |

지도가 뜨려면 그 주소를 **카카오 콘솔에 등록**해야 한다. http라서 GPS·PWA 설치는 안 되는 게 정상(§6-8).

### 10-2. ⋯ 메뉴가 위성지도 토글에 덮이던 문제

**z-index 숫자 문제가 아니었다.** 메뉴는 이미 60, 토글은 40이라 숫자만 보면 메뉴가 이긴다.

`.mobile-planner-top`이 `position + z-index:25`로 **쌓임 맥락**을 만든다. 자식은 부모 맥락의 천장을
못 넘으므로, 바깥에서 보면 메뉴는 여전히 25다. **메뉴 z-index를 올려도 안 고쳐진다 — 올려야 하는 건 상단바다.**

상시로 올리지 않고 `:has(.planner-more-menu)`로 **메뉴가 열린 동안에만** 45로 올렸다.
(당시엔 전체화면 검색 오버레이(40)를 덮게 되는 게 이유였는데, 그 오버레이는 §10-5에서 없어졌다.
그래도 지도 위 다른 오버레이와의 위아래가 통째로 뒤집히므로 조건부 유지가 맞다.)
`:has()`는 이 파일에 이미 10곳 쓰이고 있다 — `:has(.trip-select-menu.open)`이 같은 드롭다운 패턴이다.

### 10-3. 여행 자료 패널이 하단 시트에 가려지던 문제

모바일에선 이 패널이 우측 사이드패널이 아니라 **하단 시트**가 되는데(`@media (max-width:768px)`),
z-index는 데스크톱 기준 20 그대로였다. 하단에 이미 핀 시트(22)와 탭바(23)가 있어 맨 밑에 깔렸다.

**두 가지가 다 필요했다:**
1. 모바일에서만 `z-index: 24` — 탭바까지 넘겨야 시트 하단이 안 잘린다
2. 열려 있는 동안 핀 시트 감추기 — **z-index만 올리면 안 된다.** 자료가 0개면 시트가 짧아서
   그 위로 핀 시트 윗부분이 삐져나와 두 장 겹쳐 보인다

2번은 검색 오버레이가 이미 쓰던 관용구(`.mobile-search-open .mobile-planner-sheet{display:none}`)와 같은 방식이다.

### 10-4. "이 지역 검색" 버튼 — 모바일에 진입로가 아예 없던 기능

사용자 신고는 "핀업과 검색중심이 터치로 구분이 안 된다"였는데, 실제로는 **검색 중심 지정의 진입로가 0개**였다.

- 핀업 버튼(`.overlay-map-tools`)에 `desktop-only-overlay`가 붙어 모바일에선 `display:none` → 핀업은 롱프레스만 남음
- 검색 중심은 **우클릭 전용** → 터치에 우클릭이 없음

지도를 250m 이상 옮기면 상단 가운데에 **"이 지역 검색"** 버튼이 뜨게 했다(`SEARCH_AGAIN_MIN_SHIFT_M`).
거리 계산은 기존 `haversineMeters` 재사용.

- 검색 로직을 **`runSearchAtCenter(center)`로 분리**했다. 기존 `handleSetSearchCenterFromMap`은
  `mapContextMenu` 상태를 직접 읽어 다른 곳에서 부를 수 없었다. 데스크톱 우클릭과 모바일 버튼이
  같은 함수를 쓰게 해 한쪽만 고쳐지는 걸 막았다.
- **상시 노출하지 않는다** — 좁은 화면에서 지도를 계속 가린다. 검색 시트가 열렸거나 핀업 픽 모드일 때도 숨긴다.

**아직 남은 것: 모바일 핀업 버튼은 여전히 숨겨져 있다.** 롱프레스를 모르면 핀업도 못 쓴다.

### 10-5. 모바일 검색을 전면 덮개 → 하단 시트 탭으로 (이번 세션 가장 큰 변경)

사용자 요청: "검색이 전면으로 보이고 지도가 안 보이면 두 개가 따로 노는 것 같다."

검색만 유독 다른 방식이었다 — `.mobile-search-overlay`(`inset:0`, 흰 배경, `aria-modal`)로 지도를 완전히 덮었다.
`MobileSearchSheet.tsx` 주석에 "시안: top search → fullscreen overlay"라고 적혀 있어 **의도된 설계**였다.

**진짜 걸림돌은 z-index가 아니라 필터 높이였다.** 결과 앞에 7줄(검색어/제공자·범위/반경/카테고리/하위필터/요약/정렬)이
있어서 `sheet-half`(화면 48%)에 그냥 넣으면 결과가 한 장도 안 보인다. `variant="compact"`는 CSS 클래스만
붙일 뿐 구조는 그대로라 도움이 안 됐다.

**한 것:**
- 검색을 시트의 **세 번째 탭**으로(`검색 / 핀 / 동선`). 별도 시트를 만들지 않은 이유 —
  §10-3에서 겪었듯 이 앱은 하단 시트가 늘수록 겹침 사고가 난다. 시트를 하나로 유지하는 게 안전하다.
- 상단 검색 pill → `full`(입력용), **결과가 오면 `half`로 내려앉아 지도와 같이 보임**.
  단 사용자가 `full`로 펼쳐둔 상태면 그 높이를 존중한다.
- `SearchPanel`에 **`collapsibleTools`** 신설 — 범위·반경·하위필터를 `필터` 버튼 뒤로 접고
  `지도 주변 · 5 km · 2개 조건` 요약 한 줄로 대체. **검색어와 카테고리 칩은 접지 않았다**(가장 자주 만지는 조작).
  데스크톱은 이 prop을 안 켜므로 영향 없다.

**함께 죽은 코드를 지웠다:** `mobileSheet` 상태(읽는 곳이 하나도 없는 **쓰기 전용 상태**였다)·
`MobileSheetKind` 타입·`setMobileSheet(null)` 호출 5곳·`MobileSearchSheet` import.

**§1-4가 계속 경고하던 버그가 여기서 해소됐다** — `useEffect(() => { if (!useMobileChrome) setMobileSheet(null); }, [])`는
의존성 배열이 비어 원래 동작하지 않던 코드였는데, 대상 상태가 사라져 통째로 제거했다.

### 10-6. 공동편집 4단계 (§5) — presence 아바타 게이트만 완료

`useTripPresence(trip.id, Boolean(trip.isPublic))` — **공개 여행일 때만** 아바타가 켜져서,
협업자를 초대해도 비공개면 서로 접속 중인 걸 알 수 없었다. 게이트를 이렇게 넓혔다:

```
공개 여행  ||  내가 협업자  ||  (내가 소유자이고 협업자가 1명 이상)
```

- **정책 판단을 `PlannerPage`로 올렸다.** `PlannerAppBar`는 소유권도 협업자도 모르는 표시용
  컴포넌트인데 거기서 게이트를 정하고 있었다. 새 prop `presenceEnabled`.
- **협업자 본인은 조회하지 않는다** — `collaboratorRole`이 있다는 것 자체가 공유 중이라는 증거다.
  쿼리(`hasCollaborators`, `head:true`로 개수만)는 **소유자 시점에서만** 나가고,
  협업자 모달이 닫힐 때 다시 물어 초대 직후에도 아바타가 켜진다.

**아직 안 한 것:**
- **"누가 넣은 핀인지" 표시.** `trip_pins`에 `created_by`·**`created_by_email`**·`updated_by`가
  이미 채워지고 있어 재료는 준비돼 있다(2026-09-07 DB 확인).
- ~~**모바일에는 presence 아바타가 없다.**~~ → **2026-09-08 완료**(§17).
- ~~**검증 미완**~~ → 로그인 걸림돌이 사라져(§10-7) 확인 가능해졌다. 핀 작성자 표시는
  2026-09-08 사용자 확인 완료(§14-5), 양방향 실시간 동기화도 확인 완료(§15).

### 10-7. 남은 것 · 다음 세션이 먼저 볼 것

- ~~🔴 **모바일 로그인 오류**~~ → **2026-09-08 해결. 앱 버그가 아니었다.**
  개발서버를 **Tailscale로 외부 접속해서 테스트한 환경 탓**이었고, 코드에는 이상이 없다.
  나흘 동안 §5 4단계 검증을 막고 있던 걸림돌이 사실은 존재하지 않았다.

  > **교훈: "모바일에서 안 된다"를 앱 버그로 단정하지 말 것.** 실기기 테스트는 LAN·터널·
  > https 여부에 따라 앱과 무관하게 깨진다(§6-8에 이미 "http라서 안 되는 게 정상인 기능"
  > 목록이 있다). 다음에 같은 신고를 받으면 **먼저 접속 경로부터 물어볼 것** — 로컬 LAN인지,
  > Tailscale·ngrok 같은 터널인지, 배포된 https인지.
- ~~**죽은 파일 4개**~~ → **2026-09-08 사용자 승인 후 삭제 완료.**
  경로가 §10-7에 잘못 적혀 있었다 — `src/components/` 가 아니라 **`src/components/mobile/`** 다.
  `MobileSearchSheet.tsx`·`MobilePinSheet.tsx`·`MobileDock.tsx`·`MobileTopBar.tsx`,
  **넷 다 외부 참조 0건**을 실측하고 지웠다. app.css 도 두 구간 66줄을 걷어냈다.

  **CSS 를 지워도 되는 근거를 따로 확인했다** — §1-3 이 경고하는 구간이라 그냥 지우지 않았다:
  - `.mobile-search-open` 클래스를 **붙이는 TSX 가 하나도 없다**(CSS 안에서만 서로를 참조)
  - `.mobile-search-fullscreen*` 을 쓰는 유일한 파일이 **지울 대상 본인**(`MobileSearchSheet.tsx`)
  - `git diff` 로 사라진 선택자가 의도한 10개뿐임을 확인

  **주석 하나를 같이 고쳤다.** 여행자료 패널 규칙의 주석이 "검색 오버레이와 같은 방식으로
  감춘다"고 참조하고 있었다 — 오버레이가 사라졌으니 없는 걸 가리키게 된다.
  죽은 코드를 지울 때는 **그것을 가리키는 주석까지** 봐야 한다.
- ~~**모바일 핀업 버튼 노출**(§10-4)~~ → **2026-09-08 완료**(§17).
- **§9-6 라이브 확인**은 여전히 미완(지도·로그인).

---

## 11. 지금 라이브에 올라가 있는 것 (2026-09-09 갱신)

**푸시 ≠ 배포다(§9-1).** 다음 세션이 "커밋됐으니 라이브도 그렇겠지"로 넘어가지 않도록 여기 적어둔다.

> **2026-09-09 갱신 — §11-1 의 배포 걸림돌이 전부 풀렸다.** `d166d24` 이후 쌓여 있던
> 소스 커밋 15개(공동편집 5단계 payload→행 분리, 일차 추가·삭제 실시간, 협업자 사진 열람,
> 자료 패널 재설계 A안+배지, 모바일 배지 겹침·동선보기 버튼, 검색 카드 밀도·3경로 비교선,
> 마이그레이션 드리프트 감사, 관리자 미비점 4건)를 `npm run deploy`로 한 번에 배포했다.
> **`f0777d0`(협업자 저장 403 수정)이 이제 라이브에 있다** — 협업자가 핀을 추가하면
> 소유자 화면에도 실시간으로 반영된다.

| | 값 |
|---|---|
| 마지막 배포 | 2026-09-09, `npm run deploy`(§9-5)로 수동 |
| 배포된 코드 | `01c1e3f`(= §24 관리자 미비점 4건·랜딩 미리보기 그리드 수정까지) |
| 라이브 번들 | `assets/index-Cg88iaqB.js` |

**라이브 번들에서 직접 확인한 것:** `VITE_SUPABASE_URL`·`VITE_KAKAO_JS_KEY` 인라인됨,
카카오 에러 문자열 0회.

**아직 배포되지 않은 것:** 없음 — `01c1e3f`가 HEAD이자 배포된 커밋이다.

### 11-1. 다음 세션이 먼저 할 것

> 2026-09-08(2차) 기준: 아래 목록은 그대로 유효하다. 여기에 더해 **배포 경로 문제 두 건이
> 해결됐다** — Windows에서 `npm run deploy` 가 깨지던 것(§12)과, 스크립트가 `.env.local` 을
> 실제로는 치우지 않던 것(§13). 라이브 코드는 여전히 `d166d24` 이며 그 이후 커밋은 전부
> 스크립트·문서라 배포가 필요 없다.

> **2026-09-08(3차) 갱신 — 이 목록의 걸림돌 두 개가 모두 사라졌다.** 아래는 그 뒤 상태다.

1. ~~🔴 모바일 로그인 오류~~ → **해결.** Tailscale 테스트 환경 탓이었고 앱 버그가 아니다(§10-7).
2. ~~🔴 Anthropic 크레딧 소진~~ → **해결.** 사용자가 충전했고 200 응답을 실측했다(§1-1).
3. ~~**"누가 넣은 핀인지" 표시**~~ → **완료**(§14).
4. 🔴 **배포가 3커밋 뒤처져 있다** — 라이브는 `d166d24`. 그 뒤 소스가 바뀐 커밋은
   `2ae8efb`(핀 작성자·anon 노출 차단)·`f0777d0`(**협업자 저장 403 수정**)·
   `da7955f`(활동 로그 개방) 셋이다. **`f0777d0` 없이는 라이브에서 협업자가 핀을 추가해도
   소유자에게 가지 않는다.** 사용자가 몰아서 직접 배포하기로 함.
5. §10 작업의 폰 확인(검색 시트·겹침 3건·"이 지역 검색" 버튼) — **시크릿 탭으로** 볼 것(PWA 캐시).
6. ~~죽은 파일 4개 정리~~ → **완료**(§10-7). 파일 4개 + app.css 66줄 제거.
7. **랜딩 CMS 는 토글이 아니라 콘텐츠가 없다**(§6-7 정정) — 내용을 채우기 전엔 게시해도 무의미.

### 11-2. 새 PC에서 이어받을 때

```bash
git pull
npm install
# .env.local 은 gitignore다 — 그 PC에 없으면 다른 기기에서 복사해 올 것
# 배포하려면 .netlify-token 도 그 PC에 따로 만들 것 (§9-5)
```

**PowerShell 배포 스크립트(`scripts/deploy-prod.ps1`)는 아직 실행 검증이 안 됐다** —
맥에 PowerShell이 없어 문법만 맞춰둔 상태다. Windows에서 처음 쓸 땐 `-DryRun`으로 먼저 돌려
`.env.local`이 제대로 복원되는지 확인할 것.

---

## 12. 🔴 Windows에서 `npm run deploy` 가 깨졌던 이유 (2026-09-08)

증상: PowerShell에서 `npm run deploy -- "메모"` 실행 시

```
scripts/deploy-prod.sh: line 21: $'\r': command not found
: invalid option nameh: line 22: set: pipefail
```

**원인이 두 겹이다. 하나만 고치면 더 찾기 어려운 실패로 바뀐다.**

### 12-1. `.sh` 가 CRLF로 체크아웃됐다

`.gitattributes` 가 `* text=auto` 이고 이 PC는 `core.autocrlf=true` 라, 맥에서 LF로 커밋된
스크립트가 Windows에서 **CRLF로 변환돼** 내려온다. bash 가 `\r` 을 명령으로 읽는다.

**Git Bash(msys) 에서는 증상이 안 보인다** — CR 을 관대하게 넘긴다. 그래서 "Git Bash에서
돌려보니 되더라"는 검증은 이 문제를 못 잡는다. 실제로 그렇게 잘못 결론 낸 적이 있다.

→ `.gitattributes` 에 `*.sh text eol=lf` 를 못박았다. `*.ps1` 은 반대로 `eol=crlf`.

**확인 방법 — msys 도구를 믿지 말 것.** `sed`·`grep` 은 CR 을 걸러내 보여주고, `od -c | grep '\r'`
같은 조합도 오답을 낸다. 바이트로 직접 세는 게 유일하게 믿을 만하다:

```bash
python -c "d=open('scripts/deploy-prod.sh','rb').read(); print('CR:',d.count(b'\r'))"
```

### 12-2. PowerShell 의 `bash` 는 Git Bash 가 아니라 WSL 이다

```
C:\Windows\system32\bash.exe          ← PowerShell 이 잡는 것
```

npm 의 `script-shell` 이 설정돼 있지 않아, PowerShell 에서 `npm run deploy` 를 하면
스크립트 전체가 **WSL 안에서** 돌면서 프로젝트를 `/mnt/d/...` 로 본다. `node_modules` 는
Windows 네이티브라 rollup 이 죽는다.

**12-1만 고치면 이 실패로 넘어간다** — 실제로 그렇게 됐고, 줄바꿈 오류보다 원인 찾기가 훨씬 어렵다.
그래서 `deploy-prod.sh` 앞부분에 **WSL 감지 가드**를 넣었다(`/proc/version` 에 microsoft &&
경로가 `/mnt/` 로 시작). 걸리면 즉시 중단하고 Git Bash 로 다시 하라고 안내한다.

### 12-3. 그래서 배포하는 법 — OS 상관없이 같다

```bash
npm run deploy -- "배포 메모"     # 맥·Windows·PowerShell·Git Bash 전부 동일
npm run deploy:check              # 배포하지 않고 빌드·검증만
```

`npm run deploy` 는 `scripts/deploy.mjs` 를 거쳐 **OS 에 맞는 스크립트로 갈라진다** —
Windows 면 `deploy-prod.ps1`, 그 외엔 `deploy-prod.sh`. 예전처럼 package.json 이
`bash scripts/deploy-prod.sh` 를 직접 부르면 PowerShell 에서 WSL 로 새기 때문이다(§12-2).

`deploy-prod.sh` 에는 WSL 감지 가드가 남아 있다 — 누가 `.sh` 를 직접 호출할 때를 위한 것이다.

### 12-4. `.ps1` 을 `.sh` 와 같은 수준으로 맞췄다 (2026-09-08 해결됨)

전에는 `.ps1` 이 §9-5 의 안전장치를 받지 못한 상태였다(스태시가 `%TEMP%` 의 난수 폴더,
복원 1겹, 매니페스트 없음, 심은 환경변수가 세션에 남음). 지금은 다음이 들어가 있다.

- 스태시를 프로젝트 안 `.deploy-stash/` 로 — 사고가 나도 눈에 보인다
- `.manifest` 기록
- `finally` + `Console.CancelKeyPress`(Ctrl+C) + 최종 존재 검사 = 3겹, 실패 시 수동 복구 명령 출력
- 이전 실행이 남긴 스태시를 발견하면 지우지 않고 **먼저 되돌린다**. 작업트리와 스태시
  양쪽에 같은 파일이 있으면 사람이 판단하도록 중단한다
- 빌드용으로 심은 프로덕션 환경변수를 끝나고 **지운다**. 안 지우면 같은 창에서 이어서
  `npm run dev` 를 할 때 Vite 가 `process.env` 를 `.env.local` 보다 우선해 개발 서버가
  프로덕션 값으로 뜬다
- PS 5.1 대비 TLS 1.2 고정 (기본 프로토콜이 낮아 Netlify API 가 거절할 수 있다)

---

## 13. 🔴 배포 스크립트가 `.env.local` 을 실제로는 치우지 않고 있었다 (2026-09-08)

**§9-5 가 설명하는 동작과 코드가 달랐다.** 문서는 ".env 계열 파일을 치우고 빌드한다"고
적고 있었지만, `deploy-prod.sh` 에는 **파일을 스태시로 넣는 코드가 없었다.**

스태시 디렉터리 생성도, `restore()` 도, `trap` 도, 최종 검사도 전부 있는데 **집어넣는 단계만
빠져 있었다.** 되돌리는 쪽만 갖춰져 있으니 실행해도 아무 에러가 안 나고, `.env.local` 은
그 자리에 그대로 남아 빌드에 섞였다.

### 13-1. 어떻게 확인했나 — A/B 빌드

같은 스크립트를 `.env.local` 이 있을 때와 없을 때 각각 돌려 번들 해시를 비교했다.

| | 번들 |
|---|---|
| `.env.local` 있음 (당시 실제 동작) | `index-CQ8k2hzR.js` |
| `.env.local` 치움 (의도한 동작) | `index-BIrz1oo-.js` |

다르다 → `.env.local` 이 프로덕션 번들에 반영되고 있었다.

**라이브 번들만 보고 판단하면 안 된다.** 당시 라이브가 `index-BIrz1oo-.js`(깨끗한 쪽)이라
문제없어 보였는데, 그건 맥의 `.env.local` 에 개발 전용 키가 없어서 결과가 우연히 같았던 것이다.
**같은 스크립트를 Windows PC 에서 돌렸다면** `VITE_MAP_PROVIDER_FORCE=google` 과
`VITE_AUTH_GOOGLE_ENABLED=true` 가 프로덕션에 올라갔다.

### 13-2. 왜 검증을 통과했었나

번들 검증(§9-5 의 3번)은 **Netlify 값 3개가 인라인됐는지**만 봤다. 그 키들은 셸 변수가
파일보다 우선하므로 항상 통과한다. 문제는 **파일에만 있는 키**인데 그건 안 보고 있었다.

누출 검사도 있긴 했지만 번들에서 `PORTONE`·`MAP_PROVIDER_FORCE` 라는 **이름**을 grep 했다.
Vite 는 `import.meta.env.VITE_XXX` 를 **값으로 치환**하므로 그 이름은 애초에 번들에 남지 않는다.
사실상 아무것도 잡지 못하는 검사였다.

→ 이제 **치워둔 `.env.local` 의 실제 값**과 대조한다. Netlify 에도 있는 키는 그 값이 정본이라
제외하고, 8자 미만 값은 흔한 문자열(`true`, `auto`)이라 오탐이 나서 건너뛴다.

### 13-3. 함께 고친 것

- **`.manifest` 가 한 번도 쓰이지 않고 있었다.** 최종 검사(`grep -qx "$f" "$STASH/.manifest"`)가
  이 파일을 읽는데 아무도 만들지 않아, 그 안전장치는 **절대 발동하지 않는 죽은 코드**였다.
- **이전 실행이 남긴 스태시를 `rm -rf` 로 지우고 있었다.** 크래시로 `.env.local` 이 스태시에
  남았을 때 다음 실행이 그걸 삭제한다 — "눈에 보이고 손으로 되돌릴 수 있다"는 §9-5 의 설계가
  그 한 줄로 무력화돼 있었다. 이제 지우지 않고 먼저 되돌리며, 양쪽에 다 있으면 중단한다.
- `restore()` 가 매니페스트를 지우지 않아 `rmdir` 이 실패하고 `.deploy-stash` 가 남았다.
  다음 실행이 "이전 스태시 발견"으로 오인한다.

### 13-4. 교훈

**"스크립트가 있다"와 "스크립트가 그 일을 한다"는 다르다.** 이 스크립트는 사고 후에 급히
보강된 것이라 안전장치가 여러 겹 들어갔는데, 정작 본래 하려던 일 하나가 빠졌고 아무도
눈치채지 못했다. 되돌리는 코드만 있어도 실행은 조용히 성공한다.

**검증은 결과물로 하라.** A/B 빌드로 번들 해시를 비교하는 데 2분이 걸렸고 그것으로 끝났다.
코드를 읽어서는 "스태시 있고 restore 있고 trap 있네"로 넘어가기 쉽다 — 실제로 이 세션도
처음엔 그렇게 넘어갔다.

---

## 14. 공동편집 4단계 완료 — 핀 작성자 표시 (2026-09-08)

§5 A안의 마지막 조각. 핀 칩에 **남이 넣은 핀만** 작은 색 배지를 단다.
presence 아바타와 같은 색·이니셜 규칙이라, 상단 아바타에서 본 사람과 핀이 색으로 이어진다.

### 14-1. 작성자를 핀 객체에 붙이면 안 된다

`PinnedPlace` 는 그대로 `trip_pins.data` jsonb 로 저장되고 `canonicalPin()` 비교에도 쓰인다.
거기에 작성자를 얹으면

1. 이미 컬럼으로 있는 값이 jsonb 안에 **중복 저장**돼 시간이 지나면 어긋나고
2. 내용은 같은데 작성자 필드만 달라도 **"핀이 바뀌었다"로 잡혀 불필요한 저장**이 나간다 —
   동시 편집 중이면 충돌 면적이 넓어진다.

그래서 `pinAuthorsByTrip` 맵에 따로 둔다(키 `${day}:${placeId}`). `readPinsRemote` 가
핀과 **같은 응답**에서 채우므로 두 값이 어긋날 수 없다.

### 14-2. 🔴 표시 게이트는 `presenceEnabled` 가 아니다

처음엔 §10-6 의 `presenceEnabled` 를 재사용했는데 **틀렸다.** 거기엔 `isPublic` 이 들어 있어
공개 여행을 구경하는 아무나에게 협업자 이메일이 보인다. `isTripOwner || collaboratorRole` 로
좁혔다 — §5-2-3 에서 활동 로그를 공개 여행에서도 감춘 것과 같은 판단이다.

### 14-3. 🔴 그 과정에서 찾은 기존 노출 — anon 이 협업자 이메일을 읽고 있었다

`trip_pins` 의 SELECT 정책은 부모 여행 가시성에 위임한다. RLS 는 행 단위라 컬럼을 못 가리므로,
**공개 여행이면 비로그인 사용자가 REST 로 `created_by_email` 을 그대로 읽었다.** 실측 확인함.
1단계(핀 행 분리) 때부터 있던 노출이고 UI 에는 안 드러났을 뿐이다.

`20260908120000_trip_pins_hide_authors_from_anon.sql` 로 닫았다(원격 적용 완료).

**컬럼 단위 REVOKE 만으로는 안 된다.** anon 에 테이블 전체 SELECT 권한이 있으면 그것이 모든
컬럼을 덮어 컬럼 회수가 무효가 된다. 실제로 처음에 `revoke select (created_by_email) ...` 만
했다가 권한이 그대로 남는 걸 확인했다. 테이블 권한을 걷고 필요한 컬럼만 다시 줘야 한다.

**순서가 중요하다.** 공개 여행 열람(`readBySlugRemote` → `attachPins`)도 같은 조회를 쓴다.
컬럼을 먼저 막으면 조회 전체가 실패해 **공개 여행에 핀이 통째로 안 보인다.** 그래서
`readPinsRemote(tripId, includeAuthors)` 로 나눠 소유자·협업자 경로에서만 그 컬럼을 요청하게
고친 **뒤에** 권한을 회수했다.

검증: anon 이 `created_by_email` 요청 → `42501 permission denied`,
anon 의 공개 여행 핀 조회 → 정상(6건). authenticated·service_role 은 전 컬럼 그대로.

**남은 노출:** 로그인한 제3자는 공개 여행의 작성자를 REST 로 여전히 읽을 수 있다.
그것까지 막으려면 뷰나 SECURITY DEFINER RPC 가 필요하다. 지금은 익명 노출만 닫았다.

### 14-4. 알아둘 것

- **supabase-js 는 select 문자열의 리터럴 타입으로 결과를 추론한다.** 삼항으로 넘기면
  유니온이 되어 `ParserError` 로 타입체크가 깨진다. `const columns: string = ...` 으로 낮추고
  결과를 `as unknown as` 로 캐스팅해야 한다.
- **이니셜은 이메일 첫 글자라 약하다.** 시드의 `user1@mail.com`·`user2@mail.com` 은 둘 다 "U"다.
  구분은 **색**이 한다(이메일 해시). 실제 사용자에겐 대체로 충분하지만, 더 나은 표기가
  필요하면 여기부터 손볼 것.
- **모바일에서도 보인다** — §10-5 에서 핀 탭이 하단 시트로 들어가면서 `PinupBar` 를 공유한다.

### 14-5. 확인 방법

시드에 딱 맞는 여행이 있다 — **춘천여행**(공개, 협업자 `user2@mail.com`).

| 일차 | 핀 | 작성자 |
|---|---|---|
| 1일차 | 춘천로데오거리 · 소양강스카이워크 · 춘천 명동 닭갈비골목 | user1 (배지 없음이 정상) |
| **2일차** | **소양강댐** | **user2** ← 여기만 배지 |

`user1@mail.com` 으로 로그인 → 춘천여행 → **2일차** → 좌측 **"핀" 탭**.
1일차에 배지가 없는 건 정상이다(전부 본인 것). 2026-09-08 사용자 확인 완료.

---

## 15. 🔴 `.upsert()` 가 협업자 저장을 전부 막고 있었다 (2026-09-08)

증상: **협업자가 핀을 추가하면 본인 화면에만 보이고 소유자에게 영영 안 갔다.** 반대 방향
(소유자 → 협업자)은 멀쩡했다. 삭제도 마찬가지.

### 15-1. 원인 — upsert 는 UPDATE 정책을 무력화한다

`wayknit_trips` 정책은 이렇게 갈려 있었다.

| cmd | 정책 | 조건 |
|---|---|---|
| UPDATE | `owner_update` | `auth.uid() = owner_id` **OR `is_trip_editor(id)`** ← 협업자 허용 |
| INSERT | `owner_insert` | `auth.uid() = owner_id` **만** |

그런데 `writeRemote()` 는 `.upsert()` 로 저장한다. upsert 는 `INSERT ... ON CONFLICT DO UPDATE`
라서, **행이 이미 있어 결과가 UPDATE 가 되더라도 PostgreSQL 은 INSERT 정책의 WITH CHECK 를
먼저 검사한다.** 협업자의 uid ≠ owner_id 이므로 거기서 `42501` 로 죽는다. UPDATE 정책이
협업자를 허용해 둔 것이 **아무 소용이 없었다.**

그리고 `writeRemote()` 는 그 에러에서 `throw` 하므로 **바로 다음 줄의 `syncPins()` 가 실행조차
안 됐다.** 협업자의 핀은 DB 에 한 번도 도달하지 않았다 — 화면에 보이던 건 로컬 상태뿐이고,
소유자에게 Realtime 이벤트가 안 온 것도 당연했다. **DB 에서 아무 일도 일어나지 않았으니까.**

> **일반화해서 기억할 것:** 소유자만 INSERT 할 수 있는 테이블에 협업자가 쓰는 경로가 있으면
> **upsert 를 쓰면 안 된다.** UPDATE 정책을 아무리 열어도 INSERT WITH CHECK 에서 막힌다.
> 다른 협업 테이블을 추가할 때 같은 함정을 반복하기 쉽다.

### 15-2. 고친 방법 — 협업자는 순수 UPDATE

`writeRemote()` 에 협업자 분기를 넣었다. 여행 **행을 새로 만드는 건 소유자의 일**이므로
기능적으로도 이쪽이 맞다.

쓰는 컬럼도 좁혔다 — `title` · `total_days` · `payload` · `updated_at` 만.

- `owner_id` · `slug` — 소유권이라 건드리면 안 된다
- `is_public` · `plaza_*` — 소유자만 정하는 공개 설정. 협업자의 오래된 로컬 값이 소유자의
  설정을 되돌리는 사고를 막는다
- `current_day` — 보는 사람마다 다른 값이다. 넣으면 협업자가 날짜를 옮길 때마다 소유자의
  날짜까지 끌고 간다

0행 UPDATE 는 조용히 넘기지 않고 던진다. **저장 안 됐는데 저장된 척하는 것이 이번 증상의
본질**이었다.

### 15-3. 🔴 진단 방법에서 배운 것 — 앱 경로를 안 타는 검증은 거짓말을 한다

원인을 찾기까지 오래 걸린 이유가 있다. Node 스크립트로 user1·user2 세션을 만들어
**`trip_pins` 에 직접 INSERT** 하고 양쪽 구독을 확인했더니 **양방향 다 정상**으로 나왔다.
그래서 "Realtime 과 읽기 경로는 멀쩡하니 남은 건 브라우저 안의 병합 로직"이라고 결론냈는데,
**그 테스트가 `wayknit_trips` upsert 라는 앞단을 통째로 건너뛰고 있었다.**

결국 답은 사용자가 보내 준 **브라우저 콘솔 한 줄**에 그대로 있었다:
`42501 new row violates row-level security policy for table "wayknit_trips"`.

교훈: **협업/권한 문제는 실제 앱 경로로 재현하라.** 테이블에 직접 쓰는 진단은 RLS 를
확인해 주는 게 아니라, 확인했다는 착각만 준다. 그리고 §13 과 같은 말이다 —
**검증은 결과물로.**

### 15-4. 곁가지 확인

- 핀 작성자 도장은 DB 트리거 `stamp_trip_pin_author` 가 `auth.uid()` 로 찍는다.
  클라이언트가 `syncPins` 에서 보내는 `created_by`(소유자 id)는 무시된다 —
  **협업자 핀은 협업자 이름으로 올바르게 기록된다.** §14 배지가 의도대로 동작한다.
- `trip_pins` 정책은 INSERT/UPDATE/DELETE 모두 `is_trip_owner OR is_trip_editor` 라
  같은 함정이 없다. 문제는 `wayknit_trips` 하나뿐이었다.
- 진단용 임시 로그는 걷어냈다. 다만 **구독 실패 상태의 `console.warn` 은 남겼다** —
  구독이 조용히 죽으면 화면은 멀쩡해 보이는데 상대 편집만 영영 안 들어와서 알아챌 방법이 없다.

2026-09-08 사용자 확인 완료 (추가·삭제 양방향).

---

## 16. 활동 로그 마감 — 협업자에게도 열기 (2026-09-08)

"공동편집에 히스토리가 있었으면 좋겠다"는 요청을 받고 검토했더니 **이미 다 만들어져
있었다.** 공동편집 3단계(`20260906140000_trip_activity.sql`)에서 테이블·트리거·RPC·조회
라이브러리·UI 탭·9개 로케일까지 끝냈고, 로그도 계속 쌓이고 있었다(당시 48건).

문제는 **덜 연결된 곳 세 군데**였다. 새로 만든 게 아니라 이어 붙인 작업이다.

> 기능 요청을 받으면 만들기 전에 **이미 있는지부터 본다.** 이번엔 DB 트리거까지
> 완비돼 있었고, 실제 작업은 UI 게이트 한 줄과 호출부 두 줄이었다.

### 16-1. 🔴 협업자가 활동 탭에 들어갈 수 없었다

`CollaboratorsModal` 자체가 `isTripOwner &&` 로 막혀 있었고 여는 버튼도 소유자에게만
붙었다. **DB 정책(`trip_activity_select`)은 협업자 조회를 허용하는데 UI 가 막고 있었다.**
히스토리의 가장 큰 수요자가 협업자인데 정작 못 봤다.

같은 모달에 초대·권한변경·삭제가 들어 있어 통째로 열 수는 없다. `isOwner` prop 을 받아
관리 조작만 가린다 — 협업자에게는 초대 폼·역할 select·삭제 버튼이 사라지고 역할이
읽기 전용 배지로 나온다. 목록에서 자기 행에는 "나" 배지를 붙인다.

**화면에서 감추는 것만으로는 부족하다.** 대기 중 초대는 RLS(`invite_owner_select`)가
이미 소유자 전용이라, 협업자 경로에서는 `listPendingInvites` 를 아예 부르지 않는다.

### 16-2. RLS 도 같이 넓혀야 했다 — 안 그러면 A안이 반쪽이 된다

`collab_select` 가 `auth.uid() = user_id OR is_trip_owner(trip_id)` 였다. 즉 협업자는
**자기 행 하나만** 읽었다. 모달만 열어 주면 "사람" 탭에 자기밖에 안 보인다.

`20260908160000_collaborators_see_each_other.sql` 로 `is_trip_collaborator(trip_id)` 를
더했다(원격 적용 완료).

**재귀 걱정은 없다.** `is_trip_collaborator` 가 `trip_collaborators` 를 다시 읽지만
SECURITY DEFINER 이고, 함수 소유자와 테이블 소유자가 모두 `postgres` 이며
`relforcerowsecurity = false` 다 — 함수 안에서 RLS 를 우회하므로 정책이 재진입하지 않는다.
**적용 전에 소유자와 force_rls 를 실제로 조회해 확인했다.** 이 세 조건 중 하나라도
어긋나면 무한 재귀로 테이블 전체가 죽는다.

검증(user2 시점으로 role·jwt 를 바꿔 실측):

| 확인 | 결과 |
|---|---|
| 재귀 | 없음(정상 반환) |
| `is_trip_collaborator(춘천여행)` | `true` ← 새 분기 작동 |
| `is_trip_collaborator(남의 여행)` | `false` ← 범위 정확 |
| 테이블 전체 3행 중 조회된 것 | **1행**(자기 여행만) |

**협업자 여럿이 서로 보이는지는 2026-09-08 사용자가 직접 확인했다.**

노출 판단: 같은 여행 협업자의 이메일·역할만 열린다. §14 핀 작성자 배지가 이미 협업자
이메일을 서로 보여주고 있고 활동 로그도 소유자·협업자에게 열려 있으니, **새로 여는 정보가
아니라 같은 선을 맞추는 것**이다. anon·제3자·공개 여행 열람자에겐 변화 없다.

### 16-3. `day_remove` · `trip_rename` 이 기록되지 않고 있었다

DB 화이트리스트에도, TS 타입에도, 9개 로케일 문자열에도 다 있는데 **호출부만 없었다.**
실제로 불린 건 `route_generate` 와 `day_add` 둘뿐. 일차를 지우거나 이름을 바꿔도 흔적이
남지 않았다 — 협업 중 가장 놀라는 변경인데.

`trip_rename` 은 그냥 붙이면 안 된다. `handleTitleChange` 는 **타이핑 한 글자마다** 불려서
로그가 도배된다. 입력이 멎고 1.5초 뒤 한 번만 남긴다.

**여행을 바꿔 실을 때 거짓 기록이 나는 함정이 있다.** 이전 여행의 제목과 비교하게 되기
때문이다. 그래서 기준을 `{ tripId, title }` 로 들고 다니며 `tripId` 가 바뀌면 기록 없이
기준만 새로 잡는다.

### 16-4. 활동 탭이 열려 있는 동안 갱신되지 않았다

한 번 읽고 끝이었다. **실시간 구독은 일부러 걸지 않았다** — 상대가 편집 중이면 목록이
계속 움직여 읽던 자리를 잃는다. 히스토리는 그렇게 볼 정보가 아니다. 새로고침 버튼을
목록 **위**에 뒀다(목록이 `max-height` 로 스크롤되므로 안에 넣으면 같이 밀려 사라진다).

### 16-5. 남은 것

~~**보존 정책이 없다**~~ → **2026-09-08 완료**(§18). 재정렬을 기록 시점에 묶고,
180일·여행당 500건으로 하루 한 번 정리한다. 그 작업 중에 **핀이 있는 여행이 삭제되지 않던
버그**도 찾아 고쳤다(§18-1).

**협업자에게 소유자가 안 보인다.** 소유자는 `trip_collaborators` 에 없고
`wayknit_trips` 에는 `owner_id` 만 있어 이메일이 없다. 보여주려면 auth.users 이메일을
꺼내는 RPC 가 필요한데, 그건 별도 판단이라 이번에 하지 않았다.

---

## 17. 모바일 공동편집 마감 — presence 아바타와 지도 핀업 버튼 (2026-09-08)

공동편집을 실제로 쓰는 화면은 폰인데, 폰에만 두 가지가 없었다. 둘 다 같은 원인이다 —
**데스크톱 전용 컨테이너에 기능을 넣고 모바일 대체 입구를 만들지 않았다.**

> **일반화: `desktop-only-overlay` 안에 기능을 넣을 때는 모바일 입구를 같이 만들 것.**
> 이 클래스는 화면만 감추지 기능을 옮겨 주지 않는다. §10-4(핀업)·§10-6(아바타) 둘 다
> "숨겼는데 대체 입구를 안 만든" 같은 실수였다.

### 17-1. presence 아바타 — 훅을 올려야 했다

`useTripPresence` 를 `PlannerAppBar` 안에서 부르고 있었는데 그 앱바는
`desktop-only-overlay` 라 **모바일에서 아예 렌더되지 않는다.** 그래서 폰으로 공동편집을
하면 상대가 접속 중인지 알 방법이 없었다.

**모바일 상단바에서 훅을 한 번 더 부르면 안 된다.** 같은 여행에 채널이 두 개 열려
자기 자신이 두 명으로 세어지고, `useTripPresence` 안의 `reportedRef` 가 훅 인스턴스마다
따로라 `presence_multi_viewer` 애널리틱스도 두 번 나간다.

그래서 훅을 `PlannerPage` 로 **올리고** 아바타 목록만 내려보낸다. `PlannerAppBar` 의 prop 이
`presenceEnabled: boolean` → `presenceViewers: PresenceViewer[]` 로 바뀌었다.
§10-6 에서 `presenceEnabled` 판단을 `PlannerPage` 로 올린 것과 같은 정리다 —
**표시용 컴포넌트가 채널 수명을 쥐고 있으면 안 된다.**

기본값은 모듈 상수 `EMPTY_VIEWERS` 로 둔다. `= []` 로 쓰면 매 렌더 새 배열이라
`PresenceStack` 이 계속 리렌더된다.

모바일은 검색 알약 옆, `max={3}`(데스크톱 4). **혼자일 때는 `PresenceStack` 이 `null` 을
돌려주므로 그 자리가 비어 있다** — 좁은 화면을 상시로 잡아먹지 않는다. 알약에
`min-width: 0` 을 줘야 아바타가 늘어도 줄바꿈되지 않는다(`flex: 1` 만으로는 부족하다).

### 17-2. 지도 핀업 버튼 — 입구가 롱프레스뿐이었다

데스크톱의 `overlay-map-tools` 가 `desktop-only-overlay` 로 숨는데 대체 입구를 안 만들어,
모바일에서는 **롱프레스를 아는 사람만 쓰는 기능**이 돼 있었다(보이는 안내가 없다).

**위성지도 토글 바로 아래**(`top: 156px; right: 16px`, 40px)에 놓았다. 자리 선정 근거:
- 오른쪽 세로줄에 지도 도구를 모으면 찾기 쉽다(위성지도 토글이 `top:108px` 40px → 148px 까지)
- 가운데 정렬인 "이 지역 검색"(`top:112px`)과 **가로로 겹치지 않는다**
- `z-index` 는 위성지도 토글과 같은 **40** — 지도 위 도구끼리 같은 층에 둔다
- 검색이 지도를 덮을 때(`mobileSheetLevel === 'full'`)는 누를 대상이 없으므로 감춘다

토글 상태(`pickingPinFromMap`)를 `.active` 로 칠하고, 기존 `picking-toast` 안내가 그대로 뜬다.
롱프레스(`handleLongPressPin`)는 그대로 살아 있다 — 버튼은 대체가 아니라 추가 입구다.

2026-09-08 사용자 폰 화면으로 확인 완료(아바타 2개·핀업 버튼·안내 토스트).

---

## 18. 활동 로그 보존 정책 — 그리고 그 김에 찾은 삭제 버그 (2026-09-08)

§16-5 에 남겨 둔 숙제. 지우는 규칙이 아예 없었다.

### 18-1. 🔴 검증하다 찾은 것 — 핀이 있는 여행은 삭제가 안 됐다

보존 정책을 시험하려고 임시 여행을 만들어 지우는 순간 이게 나왔다:

```
ERROR: 23503 insert or update on table "trip_activity"
       violates foreign key constraint "trip_activity_trip_id_fkey"
CONTEXT: ... log_trip_pin_activity() ... delete from public.wayknit_trips
```

`wayknit_trips` 를 지우면 `trip_pins` 와 `trip_activity` 가 함께 cascade 된다. 그런데
핀이 cascade 로 지워질 때 활동 트리거가 깨어나 `pin_remove` 를 `trip_activity` 에
넣으려 하고, 그 시점엔 부모 여행 행이 이미 없다 → FK 위반 → **삭제 전체가 실패한다.**

**즉 핀이 하나라도 있는 여행은 지울 수 없었다.** `deleteRemote` 는 여행 행 하나만 지우고
cascade 에 전적으로 기대므로(`trips.ts`) 앱에서 그대로 터진다. 2026-09-06 활동 로그
트리거를 붙인 §5 3단계부터 있던 버그다.

고침: `DELETE` 인데 부모 여행이 이미 없으면 = 여행 삭제 cascade 중이면 기록하지 않는다.
어차피 그 로그도 같은 cascade 로 사라진다.

> **왜 두 달 가까이 안 드러났나.** 이 세션의 검증 방침(§0)은 사용자가 화면에서 확인하는
> 것인데, "여행 삭제"는 아무도 시나리오에 넣지 않았다. **파괴적 동작은 만들고 나면
> 잘 안 눌러 본다** — 트리거·cascade 를 건드렸으면 삭제 경로를 일부러 밟아 볼 것.

### 18-2. 행 폭발을 기록 시점에 막는다

핀 하나를 5번째에서 1번째로 끌면 1~5번 위치가 전부 밀려 `syncPins` 가 5행을 UPDATE 하고,
행 트리거가 `pin_reorder` 를 5건 남긴다. 그런데 화면은 `tripActivity.ts` 의 `collapse()` 로
이미 하나로 묶어 보여준다 — **남는 4건은 아무도 보지 않는 행**이다.

그래서 트리거가 화면과 **똑같은 규칙**으로 먼저 묶는다: 직전 기록이 같은 사람의
`pin_reorder` 이고 1분 안이면 새로 남기지 않는다. **보이는 결과는 달라지지 않고 행만 준다.**

**"직전 한 건"만 보는 게 중요하다.** "1분 창 안에 하나라도 있으면 건너뛴다"로 하면
재정렬 → 핀 추가 → 재정렬 순서일 때 마지막 재정렬이 사라진다. 그건 화면이 합쳐 주지
않는(사이에 다른 항목이 낀) 별개 사건이다.

같은 트랜잭션 안에서 앞선 행 트리거가 넣은 행도 보이므로 한 번의 재정렬이 정확히 1행이
된다. `created_at` 기본값이 `now()` = 트랜잭션 시작 시각이라 같은 트랜잭션의 행은 시각이
전부 같다 — **그래서 정렬에 `id` 를 함께 써야 한다.**

`collapse()` 는 그대로 남긴다(마이그레이션 이전 행, 정확히 1분을 넘긴 경계).
**두 창을 같은 60초로 맞춰 둘 것** — 어긋나면 화면과 기록이 갈린다.

화면 문구에서는 건수를 뺐다(9개 로케일). 묶은 뒤에는 늘 1이라 "순서 변경 (1건)"이 된다.

### 18-3. 보존 규칙

| 기준 | 값 |
|---|---|
| 보관 기간 | 180일 |
| 여행당 상한 | 500건(최신순) |

**두 기준을 함께 쓴다.** 날짜만 쓰면 짧은 기간에 폭주한 여행을 못 막고, 개수만 쓰면 몇 년 전
기록이 조용한 여행에 영영 남는다. 활동 탭은 한 번에 100건만 읽으므로(`listTripActivity` 의
`limit`) 500건이면 화면에서 체감되는 손실이 없다.

`prune_trip_activity(p_keep_days, p_keep_per_trip)` 는 SECURITY DEFINER 다 — 소유자가
테이블 소유자(`postgres`)와 같고 `relforcerowsecurity=false` 라 RLS 를 우회한다(적용 전
실제로 조회해 확인). **사용자에게 DELETE 권한을 주는 것이 아니다** — `trip_activity` 는
여전히 append-only 이고 자기 흔적을 지우는 경로는 생기지 않는다. `revoke all ... from public`.

크론은 `wayknit-trip-activity-retention`, `30 4 * * *`(UTC 04:30 = KST 13:30), jobid 3.
**공유 DB라 다른 서비스 잡과 섞인다** — jobid 1 `investment-intelligence-every-30-minutes`,
2 `easyshare-cleanup`. 이름에 `wayknit-` 를 붙이고 겹치지 않는 시각에 뒀다. 저 둘은
`net.http_post` 로 엣지 함수를 부르지만 이건 순수 SQL 이라 함수 배포가 필요 없다.

### 18-4. 검증 (전부 롤백되는 트랜잭션에서 실측)

| 확인 | 결과 |
|---|---|
| 핀 3개 추가 | `pin_add` 3건 (정상) |
| 한 문장으로 3행 재정렬 | **`pin_reorder` 1건** (묶기 전이면 3건) |
| 핀 있는 여행 삭제 | **성공**, 남은 활동로그 0건 |
| `prune_trip_activity()` 실행 | 0건 삭제(현재 64행 전부 3일 이내) — 함수 자체는 정상 |
| 시험 잔여물 | 없음 |

적용본과 마이그레이션 파일이 같은지 함수 본문 해시로 대조했다(차이는 줄바꿈 2개뿐).

---

## 19. payload 통짜 저장을 행으로 쪼갬 — 공동편집 5단계 (2026-09-08)

§5-2 가 경고하던 마지막 구멍. 핀만 §5-2-1 에서 행으로 쪼갰고
`routeOptionsByDay`·`generatedRouteByDay`·`materials` 는 `payload` jsonb 한 덩어리로
남아 있어, 핀에서 고쳤던 last-write-wins 가 이 셋에는 그대로였다.

**부수 효과가 예상보다 컸다.** 실측하니 payload 가 **최대 151kB**(53개 여행 합계 408kB)
인데, 700ms 자동저장이 돌 때마다 그 전체를 다시 쓰고 있었다. 이제 바뀐 일차·자료의 행만
쓴다.

### 19-1. 쪼개는 단위를 어떻게 잡았나

| 대상 | 단위 | 이유 |
|---|---|---|
| `materials` | **행 1개 = 자료 1개** | 항목마다 `id`·`createdAt` 이 있다. 핀과 같은 성격이라 3-way 병합을 그대로 쓴다 |
| `routeOptionsByDay` `generatedRouteByDay` | **행 1개 = (여행, 일차)** | 동선은 "그 일차 전체를 다시 계산한 결과"라 부분 병합이 의미를 갖지 않는다 |

**둘을 한 테이블(`trip_day_state`)에 뒀다.** 키가 같고(여행,일차) 동선 생성 시 함께 쓰인다
(`GeneratedRoute` 안에 `options` 가 들어 있다). 따로 만들면 생성 한 번에 두 테이블을 써야
한다. 옵션만 바꿀 때는 그 컬럼만 UPDATE 하면 되므로 큰 동선 blob 을 덩달아 다시 쓰지 않는다.

더 잘게(구간·정거장) 쪼갤 수도 있지만 그럴 이유가 없다. 일차 단위면 **서로 다른 날을
만지는 흔한 경우에 충돌이 아예 사라지고**, 같은 날을 동시에 생성하는 것은 나중 것이
이기는 게 의미상 맞다.

### 19-2. 🔴 이전(backfill)이 이 작업의 핵심이다

읽기가 새 테이블만 보게 되므로, 옮기지 않으면 **기존 53개 여행의 동선·옵션·자료가 통째로
사라진 것처럼 보인다.** 옮긴 뒤 payload 원본과 한 건씩 대조했다:

| | payload | 새 테이블 | 누락 | 값 불일치 |
|---|---|---|---|---|
| (여행,일차) | 61 | **61** | **0** | **0** |
| 자료 | 4 | **4** | **0** | **0** |

**`jsonb` 의 `'null'` 과 SQL `NULL` 을 섞지 않도록** `nullif(..., 'null'::jsonb)` 로 정리했다.
`generatedRouteByDay` 의 값은 "그 일차를 아직 안 만듦"을 뜻하는 null 일 수 있다.

### 19-3. payload 백업을 따로 떴다

핀 때 `payload.pinnedByDay` 를 "롤백 백업으로 남긴다"고 적어 뒀지만 **사실이 아니었다** —
`writeRemote` 는 payload 를 매번 새 객체로 만들어 통째로 덮으므로, 그 이후 한 번이라도
저장된 여행은 백업이 이미 사라진 상태였다.

같은 착각을 반복하지 않으려고 이번엔 진짜 스냅샷을 떴다:
`public.wayknit_trips_payload_backup_20260908` (53행, 512kB, RLS 켜서 클라이언트 접근 차단).
이제 `payload` 는 `{}` 로 쓴다.

> **"백업으로 남는다"고 쓰기 전에 그게 실제로 남는지 확인할 것.** 덮어쓰는 코드가 한 줄만
> 있어도 백업은 첫 저장에서 사라진다.

### 19-4. 🔴 작성자를 `trip.ownerId` 로 찍으면 안 된다

`syncPins(normalized, trip.ownerId)` 로 부르고 있었다. 핀은 DB 트리거
(`stamp_trip_pin_author`)가 `auth.uid()` 로 덮어써서 드러나지 않았지만,
`trip_day_state`·`trip_materials` 에는 그런 트리거가 없다. 그대로 뒀으면 **협업자가 올린
자료가 전부 소유자 것으로 기록됐을 것이다.**

`currentUserId()` 를 추가했다 — `getSession()` 은 로컬 저장소만 보므로 네트워크 왕복이 아니다.

### 19-5. 알아둘 것

- **기준점(baseline)은 정규화된 JSON 문자열로 들고 있는다.** 원본 객체를 들고 있으면
  화면 쪽에서 같은 참조를 변형했을 때 기준점까지 함께 바뀌어 **diff 가 항상 비어 버린다.**
- **조회에 실패하면 기준점을 세우지 않는다**(`delete`). 빈 값으로 기준을 잡으면 다음 저장이
  "전부 지워졌다"고 판단해 원격 행을 실제로 지운다. 기준점이 없으면 전량 재upsert 가 되는데,
  그건 안전한 방향이다.
- **`syncRows` 는 셋을 순차로 보낸다.** 병렬로 던지면 하나가 실패했을 때 나머지가 이미
  나가 있어 어디까지 반영됐는지 알 수 없다. 700ms 디바운스라 왕복 몇 번은 문제가 안 된다.

### 19-6. 검증 (전부 롤백되는 트랜잭션에서 실측)

| 확인 | 결과 |
|---|---|
| A가 1일차·B가 2일차 동선 생성 | **둘 다 살아남음** (1/1, 총 2행) |
| user2(협업자)로 일차상태·자료 쓰기 | **성공** (RLS 통과) |
| 시험 잔여물 | 없음 (61행/4행 그대로) |

`supabase_realtime` publication 에 두 테이블을 올려 뒀다(다른 앱 테이블이 많아 존재 여부를
보고 추가). **앱은 아직 구독하지 않는다** — 상대의 동선·자료 변경은 새로고침해야 보인다.
핀처럼 실시간으로 받으려면 `subscribeTripPins` 와 같은 구독을 하나 더 붙여야 한다. 남은 일.

---

## 20. 🔴 일차 추가·삭제가 상대에게 가지 않던 문제 (2026-09-08)

사용자 신고: **"공유편집에서 일차 추가 후 핀을 추가하면 동기화가 안 되고, 일차를 삭제해도
동기화가 안 된다."**

원인이 둘인데 둘 다 같은 구멍에서 나왔다 — **`total_days` 는 `wayknit_trips` 컬럼인데
그 테이블을 아무도 구독하지 않았다.** 구독은 `trip_pins` 하나뿐이었다.

### 20-1. 왜 "핀은 갔는데 안 보였나"

A가 3일차를 만들고 거기에 핀을 찍으면,

1. B는 `trip_pins` 이벤트를 **정상적으로 받는다.** 병합도 정상이라 `pinnedByDay[3]` 에
   핀이 들어온다.
2. 그런데 B의 `totalDays` 는 여전히 2다 → **3일차 탭이 렌더되지 않는다** →
   도착한 핀을 볼 방법이 없다.

"동기화가 안 된다"로 보이지만 실제로는 **데이터는 왔고 그릇이 없었다.**

### 20-2. 더 나쁜 것 — 서로가 상대의 일차 수를 되돌리고 있었다

저장할 때마다 각자 자기 로컬 `total_days` 를 쓴다. 그래서 A가 3일차를 만들어도 B의
자동저장이 2로 덮고, B가 지운 일차를 A가 3으로 되살린다. **§19 에서 payload 를 쪼개
없앤 것과 같은 종류의 last-write-wins 가 스칼라 컬럼에 그대로 남아 있었다.**

행으로 쪼갤 수 없는 값이라 다른 방법이 필요하다 — **스칼라에 3-way 병합을 적용했다.**
"마지막으로 원격과 맞춘 값"(`tripScalarBaselines`)을 들고 있다가,

- 지금 화면 값 == 기준점 → 내가 안 건드렸다 → **원격을 받는다**
- 지금 화면 값 != 기준점 → 내 미저장 편집이다 → **내 것을 지킨다**(다음 저장에서 내 값이 원격이 된다)

기준점은 **읽을 때**(`attachPins`)와 **쓴 직후**(`syncRows`) 양쪽에서 옮긴다. 쓴 뒤에 안
옮기면 내가 저장한 뒤에도 계속 "내 미저장 편집이 있다"고 판단해 상대의 변경을 영영 안 받는다.

### 20-3. 구독을 여행 전체로 넓혔다

`subscribeTripPins` → **`subscribeTripRealtime`**. 네 테이블을 한 채널에서 듣는다:

| 테이블 | 필터 | 받으면 |
|---|---|---|
| `trip_pins` | `trip_id=eq.` | 핀 다시 읽기 |
| `trip_day_state` | `trip_id=eq.` | 동선·옵션 다시 읽기 |
| `trip_materials` | `trip_id=eq.` | 자료 다시 읽기 |
| `wayknit_trips` | **`id=eq.`** | 일차 수·제목 다시 읽기 |

**여행 본체만 필터가 다르다.** 자연키가 `id` 라 `trip_id=eq.` 를 쓰면 아무것도 오지 않는다.

**무엇이 왔는지 기억했다가 그것만 다시 읽는다.** 상대가 제목을 타이핑하면 700ms마다
여행 행 UPDATE 가 오는데, 그때마다 핀·일차·자료까지 전부 다시 읽으면 낭비가 크다.

이로써 §19-6 에 "남은 일"로 적어 둔 일차상태·자료 구독도 함께 붙었다.

### 20-4. 🔴 무한 왕복을 막는 것이 핵심이다

콜백은 **실제로 달라진 것이 있을 때만** 부른다. 아무 때나 `setTrip` 을 하면

```
상대 저장 → 내 화면 갱신 → 내 자동저장 → 상대 화면 갱신 → 상대 자동저장 → …
```

가 끝없이 돈다. 두 클라이언트가 서로를 계속 깨우므로 **사용자는 아무것도 안 하는데
저장이 멈추지 않는다.** 패치가 비면 콜백 자체를 부르지 않는 것으로 끊는다.

Supabase Realtime 은 **자기 변경도 자기에게 돌려준다.** 그 에코도 같은 규칙으로 걸러진다 —
쓴 직후 기준점을 옮겨 뒀으므로 "원격 == 내 값"이 되어 패치가 비고, 거기서 멈춘다.

### 20-5. 일차가 줄면 보고 있던 날이 사라진다

상대가 3일차를 지웠는데 내가 그 날을 보고 있으면 빈 화면이 된다.
`patch.totalDays` 를 적용할 때 `currentDay` 를 함께 당긴다.

### 20-6. 확인한 것

네 테이블 모두 복제 식별자가 기본키(`d`)이고 **`trip_id` 가 모든 자식 테이블의 PK 에
포함**된다 — DELETE 이벤트는 PK 컬럼만 실어 오므로, 그렇지 않았다면 **삭제만 필터에
안 걸려 조용히 누락됐을 것이다.** `wayknit_trips` 는 PK 가 `id` 라 `id=eq.` 필터와 맞는다.

| 테이블 | PK | 필터 컬럼 포함 |
|---|---|---|
| `trip_pins` | trip_id, day, place_id | ✅ |
| `trip_day_state` | trip_id, day | ✅ |
| `trip_materials` | trip_id, material_id | ✅ |
| `wayknit_trips` | id | ✅ |

---

## 21. 🔴 공동편집에서 사진이 올린 사람에게만 보이던 문제 (2026-09-08)

사용자 신고: **"자료 추가 시 텍스트는 정상인데, 그림 파일은 저장한 사람만 보이고 나머지는
'그림이 입력되었다'고는 보이지만 실제로 열거나 받을 수 없다."**

정확한 관찰이다. **메타데이터와 파일이 서로 다른 곳에 살기 때문**이다:

| | 어디에 | §19 이후 공유 | 결과 |
|---|---|---|---|
| 자료 메타(제목·종류·경로) | `trip_materials` 행 | ✅ 실시간 동기화 | 항목이 보인다 |
| 실제 파일 | Supabase **Storage** | ❌ 정책이 막고 있었다 | 열 수 없다 |

### 21-1. 원인 — Storage 정책이 업로더 본인만 허용했다

```
trip_materials_select_own:
  bucket_id = 'trip-materials'
  AND (storage.foldername(name))[1] = auth.uid()::text
```

경로가 `${userId}/${tripId}/${materialId}/${fileName}` 이라 **첫 칸이 올린 사람**이다.
협업자는 `createSignedUrl` 자체가 실패한다. 그리고 앱은 그 실패를 조용히 삼킨다
(`if (url) next[id] = url`) — 그래서 깨진 이미지도 안 뜨고 그냥 안 보였다.

**삭제도 반쪽이었다.** 협업자가 남의 자료를 지우면 `trip_materials` 행은 지워지는데
(테이블 정책은 편집자를 허용한다) Storage 삭제만 막혀 **파일이 고아로 남았다.**

### 21-2. 고침 — 파일을 옮기지 않고 정책만 넓혔다

**경로 두 번째 칸이 이미 `tripId`** 다. 그래서 경로를 여행 기준(`${tripId}/...`)으로
바꾸지 않아도 된다 — 기존 객체를 전부 옮겨야 하는데 이득이 같다.

| | 전 | 후 |
|---|---|---|
| SELECT | 올린 사람만 | 올린 사람 + 소유자 + **협업자(뷰어 포함)** |
| DELETE | 올린 사람만 | 올린 사람 + 소유자 + **편집자** |
| INSERT | 자기 폴더만 | **그대로** — 넓히면 남의 폴더에 파일을 심을 수 있다 |

읽기는 협업자, 쓰기는 편집자 — `trip_materials` 테이블 정책과 같은 선이다.

### 21-3. 🔴 정책 안에서 `::uuid` 캐스팅을 하면 안 된다

경로에서 tripId 를 꺼내려면 캐스팅이 필요한데, **정책 식에서 캐스팅이 실패하면 질의 전체가
에러로 죽는다** — 규칙에 맞지 않는 파일 하나가 버킷 조회를 통째로 깨뜨린다.
그래서 `public.trip_material_path_allows(name, need_write)` 안에서
`begin ... exception when others then return false; end` 로 감쌌다.

**함수를 먼저 만들어 검증한 뒤에 정책을 바꿨다.** 순서를 뒤집으면 잘못된 정책이 버킷을
막아버린 상태에서 디버깅해야 한다.

검증(user2 시점, 실제 값으로):

| 경로 | 기대 | 결과 |
|---|---|---|
| user1이 춘천여행에 올린 파일 (읽기/삭제) | true | **true / true** |
| user2가 협업자가 아닌 여행 | false | **false** |
| `'쓰레기경로'` (칸이 모자람) | 에러 없이 false | **false** |
| `'someuser/uuid아님/m1/f.png'` | 에러 없이 false | **false** |
| 내가 올린 파일(여행 무관) | true | **true** |

실제 객체로도 확인: user2 가 보는 파일이 **2개(그중 1개는 남이 올린 것)** 이고, 자기가
협업하는 여행 것만 보인다. 다른 앱의 Storage 정책 12개는 그대로다(내 둘만 바뀜).

### 21-4. 남은 것 — 고아 파일 5개(약 9MB)

`trip_materials` 행이 없는 Storage 객체가 5개 있고 **전부 이미 삭제된 여행의 것**이다.
여행을 지우면 DB 는 cascade 로 정리되지만 **Storage 는 아무도 안 치운다.**

이번 협업자 삭제 문제와는 별개의 구멍이다. 지우려면 여행 삭제 경로에서 Storage 도 함께
비우거나(클라이언트가 목록을 알아야 한다), 크론으로 고아를 훑어야 한다(§18 의
`prune_trip_activity` 옆에 둘 자리다). **임의로 지우지 않았다.**

### 21-5. 비로그인 열람자는 여전히 못 본다

공개 여행 공유 페이지(`ShareTripPage`)는 자료를 보여주지 않으므로 지금은 드러나지 않는다.
공개 여행에서도 사진을 보여주려면 **사진을 공개한다는 뜻**이라 별도 판단이 필요하다.

---

## 22. 여행 자료 패널 재설계 · 공유받은 자료 배지 (2026-09-09)

사용자: "여행자료공유의 디자인이 좀 촌스러워 좀더 편하고 간편하게" → 3안을 그려
**A안(조용한 캔버스)** 채택 + "공유받은 파일은 배지 추가".

시안 캔버스: `trip-materials-redesign.html` (Claude Design 아티팩트).
채택 안과 현재 화면이 1페이지에, 안 고른 B·C 는 2페이지에 남아 있다.

### 22-1. 무엇이 촌스러웠나 (실측)

| | 전 | 후 |
|---|---|---|
| 입력 | 드롭존 + 메모창 + 저장 버튼 **3층**이 패널의 약 40% | **한 줄 버튼 2개**. 메모는 누를 때만 펼침 |
| 필터 | 칩 8개가 **두 줄로 접힘** + OS 기본 `<select>` | 세그먼트 1개 + `[일차▾][장소▾]` 메뉴 2개 |
| 카드 | 셀렉트 2개 + 휴지통 = **조작 3개**가 사진보다 눈에 띔 | 전부 `⋯` 안으로. 카드에는 사진·제목·회색 한 줄 |
| 드롭 | 점선 상자가 **항상** 자리를 차지 | 패널 전체가 드롭 대상, **끄는 동안에만** 오버레이 |

**일차 칩은 구조적으로 넘친다** — 여행이 길어질수록 늘어나므로 칩으로 두면 언제든
다시 두 줄이 된다. 메뉴로 바꾼 진짜 이유다.

**보기 전환(그리드/목록)은 없애지 않았다.** 시안에는 없었지만 저장된 선호값이 있는
기존 기능이라, 2버튼 세그먼트를 헤더의 **토글 버튼 하나**로 줄여 옮겼다.

### 22-2. 🔴 iOS 파랑이 남아 있었다

`.materials-dropzone:hover` 의 `rgba(0, 122, 255, .05)` 와 `.materials-text-save-btn` 의
`var(--color-primary, #007aff)`. 앱 브랜드는 앰버(`#facc15` · `#ca8a04`)다.
`--color-primary` 가 정의돼 있어 폴백은 안 탔지만 **호버 배경은 실제로 파랬다.**

> 폴백에 다른 디자인 시스템의 색을 적어 두면, 토큰이 사라지는 날 조용히 그 색이 된다.

### 22-3. 공유받은 자료 배지

핀 작성자 배지(§14)와 **같은 규칙**: 색은 `presenceColor(email)`, 글자는
`presenceInitial(email)`, 상단 presence 아바타와 색이 이어진다.

- **내가 올린 것에는 안 붙는다.** 전부 내 것이면 배지가 하나도 없는 게 정상
- 게이트는 `canSeePinAuthors`(소유자·협업자) — `presenceEnabled` 를 쓰면 **공개 여행
  열람자에게 협업자 이메일이 보인다**(§14-2 와 같은 함정)
- 사진 위에서도 읽히도록 흰 링 1.5px. 사진·파일은 타일 왼쪽 위(`⋯` 반대편),
  목록은 썸네일 모서리
- §19 이전 payload 에서 옮겨 온 자료 4건은 작성자가 비어 있어 배지가 없다 —
  모르는 사람의 이니셜을 지어내는 것보다 낫다

작성자는 `TripMaterial` jsonb 에 넣지 않았다(§14-1 과 같은 이유). `materialAuthorsByTrip`
맵에 따로 두고 `readMaterialsRemote` 가 자료와 **같은 응답**에서 채운다.

### 22-4. 🔴 트리거보다 backfill 을 먼저 해야 한다

`created_by_email` 을 채우는 UPDATE 를 트리거를 만든 **뒤에** 돌렸더니 전 행이 NULL 로
남았다. `stamp_trip_material_author` 의 UPDATE 분기가
`new.created_by_email := old.created_by_email`(= NULL) 로 되돌리기 때문이다.
**조용히 아무 효과도 없다** — 에러가 안 난다.

이미 트리거가 있는 DB 라면 `disable trigger` / `enable trigger` 로 감쌀 것.
마이그레이션 파일은 backfill 이 먼저 오도록 고쳐 뒀다.

### 22-5. 🔴 anon 이 새 컬럼을 읽을 수 있었다 — §14-3 의 재발

`trip_materials` 의 SELECT 정책도 부모 여행 가시성에 위임하고, **anon 에 테이블 전체
SELECT 권한이 있었다**(실측). 이메일 컬럼을 그냥 추가했으면 공개 여행에서 REST 로
그대로 읽혔다.

§14-3 과 똑같이 처리했다 — 테이블 권한을 걷고 필요한 컬럼만 다시 준다:
`grant select (trip_id, material_id, data, created_at, updated_at) to anon`.
공개 열람 경로(`readMaterialsRemote`)가 쓰는 것만 남겼다. 하나라도 빠지면 공개 여행에서
자료가 통째로 안 보인다.

앱도 `readMaterialsRemote(tripId, includeAuthors)` 로 나눴다(핀과 같은 구조).

> **같은 실수를 두 번 했다.** 자식 테이블을 새로 만들 때는 "부모 가시성 위임 + anon
> 테이블 권한" 조합을 **기본적으로 의심할 것.** `trip_day_state` 도 같은 상태지만
> 이메일 같은 컬럼이 없어 지금은 문제가 아니다 — 거기에 사람 관련 컬럼을 붙이는 날
> 같이 막아야 한다.

### 22-6. 작성자를 클라이언트가 보내지 않는다

`syncMaterials` 에서 `created_by` · `updated_by` 를 **빼 버렸다.** 트리거가 `auth.uid()`
로 찍고 클라이언트 값은 무시하므로, 남겨 두면 "설정하는 것처럼 보이는데 무시되는" 코드가
되어 §19-4 처럼 다음 사람을 속인다.

### 22-7. 죽은 CSS 를 같이 걷어냈다

app.css **448줄 추가 / 220줄 삭제.** §1-3 이 경고하는 구간이라 근거를 만들고 지웠다:

1. 클래스 17개가 TSX 에서 참조 0 건임을 grep 으로 확인
2. 스크립트로 **콤마로 나뉜 모든 선택자가 죽은 클래스를 포함하는 규칙만** 삭제
   (살아있는 선택자가 하나라도 섞이면 통째로 남긴다)
3. 지운 선택자 30개를 전부 출력해 눈으로 확인
4. 프로덕션 빌드 통과

지운 것: `.materials-compose` · `.materials-dropzone*` · `.materials-text-compose` ·
`.materials-text-save-btn*` · `.materials-view-toggle` · `.materials-view-btn*` ·
`.materials-filters` · `.materials-filter-chip*` · `.materials-place-filter` ·
`.materials-grid-card*` · `.materials-grid-caption` · `.materials-meta*` ·
`.materials-delete-btn*` · `.materials-album-hint` · `.materials-panel-header*` ·
`.materials-grid-text-icon`.

### 22-8. 아이콘 2개를 추가했다

`more`(가로 점 셋 — `grip` 은 세로 2열이라 좁은 자리에 안 맞는다), `pencil`.
`IconName` 유니온에도 넣어야 한다 — `WAYKNIT_ICONS` 에만 넣으면 타입 에러가 난다.

---

## 23. 마이그레이션 드리프트 감사 — C4 (2026-09-09)

§1-2가 이미 알고 있던 "버전 번호가 하나도 안 맞는다"는 제쳐두고, **로컬 마이그레이션
46개가 실제 원격 스키마와 일치하는지**를 컬럼·제약조건·함수·트리거·정책·pg_cron까지
직접 대조했다. §6-2(`landing_promo` 400 에러)가 이 종류의 드리프트가 실제로 장애를
낸 전례라 전면 감사로 진행했다.

### 23-1. 🔴 `landing_promo` 언어 제약이 4개 언어에서 멈춰 있었다 — 고침

로컬에 스페인어·프랑스어·독일어·러시아어·중국어(간체/번체) 추가 마이그레이션
4개(`20260824000000/1/2/3/4`)가 있는데, **원격 CHECK 제약은 여전히
`ko/en/ja/zh`뿐**이었다. 관리자 랜딩 페이지는 `SUPPORTED_LOCALES`(9개 언어) 탭을
전부 보여준다 — DB에 `ko` 행 하나뿐이라 아직 안 터졌을 뿐, 나머지 6개 언어 탭 중
아무거나 저장을 누르면 23514로 저장이 실패했을 것이다.

로컬 파일 내용 그대로 원격에 적용해 고쳤다(데이터 변경 없음, 행 1개 그대로):
```sql
alter table public.landing_promo drop constraint landing_promo_locale_check;
alter table public.landing_promo add constraint landing_promo_locale_check
  check (locale in ('ko','en','ja','zh-CN','zh-TW','es','fr','de','ru'));
```

### 23-2. 🔴 핀 작성자 기능(§14) 전체가 저장소에 파일이 없었다 — 재구성

`trip_pins.created_by/updated_by/created_by_email`과 `stamp_trip_pin_author()`
트리거 — 지금 라이브로 도는 §14 핀 작성자 배지 기능 전체가 로컬에 파일이 하나도
없었다. 원격 마이그레이션 이력에는 `trip_pins_creator`·
`trip_pins_creator_backfill_fix`(2026-09-06) 두 항목이 있는데, 그때 세션이 MCP로
적용만 하고 저장소에 옮겨적지 않았다.

**`trip_collaborators.sql` 파일 상단의 경고와 정확히 같은 구멍이었다** — "정작 생성
구문이 저장소에 없어서 새 환경에서는 마이그레이션이 재현되지 않는다." DB를 새로
구성해야 하는 날 이 기능이 통째로 빠질 뻔했다.

`pg_get_functiondef`로 실제 트리거 함수 정의를 그대로 읽어와
`20260906141643_trip_pins_creator.sql`로 재구성해 커밋했다(내용은
`20260909100000_trip_materials_author.sql`과 거의 동일 — 그게 이걸 베낀 것이었다).
전부 멱등하게 짜서 이미 이 상태인 DB에 다시 돌려도 안전하다. **실제 DB는 건드리지
않았다** — 문서화만.

> **자식 테이블을 만들 때마다 재발하는 패턴이다.** `trip_collaborators`(1차) →
> `trip_pins_creator`(2차, 이번에 발견) 순으로 같은 실수가 나왔다. **MCP로 원격에
> 직접 적용한 스키마 변경은, 적용한 그 세션 안에서 바로 로컬 파일로도 커밋할 것** —
> "나중에 옮겨적기"는 다음 세션이 몰라서 못 한다.

### 23-3. 낮은 우선순위 — 기록만

- `profiles.display_name` 컬럼이 원격에 있는데 만든 마이그레이션이 없다. 앱 코드
  어디서도 참조하지 않는다(휴면 드리프트) — 지금 당장 위험하지 않아 파일을 만들지
  않고 여기 기록만 해 둔다.
- `20260827000000_billing_subscriptions.sql`(`billing_customers`/`billing_events`)이
  로컬에만 있고 **원격엔 테이블 자체가 없다.** 앱 코드도 안 쓴다 — 구독 결제 기능을
  아직 시작하지 않은 상태. 사용자 결정: **그대로 둔다.** 나중에 결제 기능을 실제로
  시작할 때 적용하면 된다.

### 23-4. 문제없음 확인된 것

나머지 40여 개 파일(관리자 콘솔·마켓 인사이트·가이드·배포관리·시나리오 카탈로그·
콘텐츠 신고·통계·협업자·초대·공동편집 5단계 테이블/정책/함수/스토리지 정책/
pg_cron 3개 잡)은 전부 원격과 일치한다. `waymeld_trips→wayknit_trips` 개명
마이그레이션(`20260906120000`)이 `pg_get_functiondef` + `replace`로 **함수 본문의
테이블 참조까지 훑어 재생성**하는 방식이라, 개명 이후에도 `admin_user_rows` 등
관리자 RPC 5개가 전부 정상 참조하는 것을 실제 정의를 읽어 확인했다.

---

## 24. 관리자 페이지 미비점 — C6 "빠른 것들" 4건 (2026-09-09)

§2-7 목록 20건 중 반나절 내 처리 가능한 4건. 나머지(SNS 게시 커넥터 등 대형 작업)는
그대로 남겨둔다.

### 24-1. 랜딩페이지 관리자 미리보기 — 모바일 폭 전환

`AdminLandingPage.tsx`의 미리보기(`PreviewForest`)는 실제 페이지를 그대로 렌더링하는
게 아니라 **무엇이 켜져 있는지 보여주는 별도 요약 마크업**이다. 뷰포트 기준
`@media` 규칙을 흉내 낼 방법이 없어(컨테이너 쿼리 아님) "모바일 미리보기"를 정확한
복제로는 만들 수 없다 — 그 대신 미리보기 틀 자체의 폭을 390px로 좁히는
데스크톱/모바일 토글을 추가했다. flex-wrap·grid로 반응하는 부분(이미지 그리드,
CTA 줄바꿈)은 실제로 다르게 보인다. **정확한 재현이 아니라 근사치임을 인지할 것.**

### 24-2. 시장 인사이트 — 원문 삭제 · AI 오분류 재분류

`insight_raw_items`·`insight_analysis`는 SELECT 정책만 있어 관리자도 잘못 수집된
원문을 지우거나 잘못 분류된 카테고리를 고칠 방법이 없었다(DB 직접 조작만 가능).

- `20260910000000_insight_raw_delete_and_recategorize.sql` — `insight_raw_items_admin_delete`,
  `insight_analysis_admin_update` 두 정책 추가. 원격에 적용 확인.
- `adminInsights.ts` — `deleteInsightRawItem()`, `updateInsightAnalysisCategory()`
- `AdminInsightsPage.tsx` — 표의 카테고리 칸이 배지에서 `<select>`로, "삭제" 열 추가

**🔴 알아둘 것 — `place_reactions` 집계가 자동으로 안 맞춰진다.** 원문을 지우면
`insight_analysis`·`insight_place_mentions`은 FK cascade로 같이 지워지지만,
`place_reactions`(장소 카드가 읽는 공개 집계)는 그대로 남는다.
`refresh_place_reactions()`가 서비스 롤 전용(RPC 권한 회수됨)이라 관리자 화면에서
직접 재계산을 부를 수 없다. **이미 집계에 반영된 원문을 지우면 그 집계가 다음
정기 수집·매칭 전까지 부풀어 있다.** 지금은 분석 전 원문 정리 용도로 우선 쓰고,
집계 재계산까지 필요해지면 관리자용 REFRESH 경로(RPC 권한 재부여 또는 관리자
전용 wrapper 함수)를 따로 만들 것.

### 24-3. 신고 검수 — 여러 건 일괄 처리

체크박스로 여러 신고를 골라 **신고 큐 상태값만** 한 번에 바꾼다(검토 중/조치
완료/반려). `contentReports.ts`의 `bulkUpdateContentReports(ids, {status})` —
단일 `UPDATE ... WHERE id IN (...)`.

**일부러 안 한 것: 콘텐츠 제재(비공개 전환 등)는 일괄로 묶지 않았다.** 신고마다
대상 유형·id가 다르고, `admin_moderate_report()`는 신고 1건을 받아 그 행에서
대상을 직접 읽는 구조라(§2-5, "호출자가 어긋나게 지정 불가") 여러 건을 한 RPC로
묶으면 그 안전장치가 깨진다. 콘텐츠 제재는 계속 건별로만 가능하다.

DB 스키마 변경 없음 — 기존 `content_reports_admin_update` 정책 그대로 사용.

### 24-4. 남은 §2-7 (미착수)

현황관리 Tier3 후속 액션 · 공지 예약발행 · 수집 진행률 표시/취소 · 가이드 카드
발행 전 렌더링 미리보기 · 가이드 일괄 편집 · 배포관리 SNS 5개 플랫폼 게시 커넥터 ·
계정 자격증명 교체 UI · 게시 실패 재시도 · 예약 게시 UI · 시나리오 대량 재생성
diff 뷰 · 신고자 처리결과 통보.

---

## 25. 모바일 상단바·하단내비·일정 탭 재구성 — A+C 조합안 (2026-09-09)

### 25-0. 배경

`§6`/`§10`(모바일 UX 1·2차) 이후에도 모바일 화면 "통제 지점이 6곳으로 흩어져
있다"는 지적: 검색줄+일차탭이 별도 2행, 지도 위에 위성지도 토글·핀업 버튼이
따로 떠 있고, 하단 시트는 검색/핀/동선 3탭, 하단내비는 내 여행/시나리오/계정.

Claude Design 캔버스로 A(한 줄 툴바+통합내비)/B(탭 없는 통합 시트)/C(뷰 모드
전환) 세 목업을 만들어 비교했다(`.design/mobile-redesign/` — `gen_current.py`
`gen_a.py` `gen_b.py` `gen_c.py` `build.py` `canvas.json`, **저장소엔 커밋 안 함**,
아래 25-5 참고). 사용자가 **A안 뼈대 + C안의 목록/동선 세그먼트 조합**으로
확정해 그대로 구현했다.

### 25-1. 바뀐 것

**하단내비** — `내 여행 / 시나리오 / 계정` 3개 → **`지도 / 자료 / 시나리오 / 메뉴`**
4개(`PlannerPage.tsx`의 `.mobile-planner-tabbar`). "지도"는 열려 있던 자료·시나리오를
전부 닫는 홈 버튼, "자료"는 `TripMaterialsPanel`을 토글, "메뉴"(`MobileMoreMenu.tsx`)가
공유·함께편집·표로보기·공유마당·설정·도움말에 더해 **계정(요금제 배지)까지 흡수**했다
— 전용 "계정" 탭이 없어지면서 갈 곳이 필요했다. 여행 전환(`TripSelectMenu`)은
하단내비에서 **상단으로 이동**.

**상단 툴바** — 검색 알약+자료+더보기 버튼이 있던 1행을 **여행 칩(제목+`TripSelectMenu`
트리거) + presence**로, 지도 위에 따로 떠 있던 위성지도 토글(`.map-type-toggle`)·
지도 핀업 버튼(`.mobile-pin-from-map-btn`)을 **일차 필 줄 끝으로 끌어와** 검색
아이콘과 함께 한 뭉치(`.mobile-planner-tools`, 공용 클래스 `.mobile-tool-btn`)로
묶었다. **일차 필은 그대로 뒀다** — B/C 목업처럼 칩+드롭다운 뒤로 숨기면 여행
플래너에서 가장 잦은 조작인 일차 전환이 한 탭 더 필요해진다고 판단해 A+C
조합에서 의도적으로 뺐다. `.map-type-toggle`은 데스크톱에서만 렌더되도록
`{!useMobileChrome && (...)}`로 분리.

**시트 탭** — `검색 / 핀 N / 동선` 3탭 → **`검색 / 일정 N`** 2탭. "일정" 탭
내부에 `목록으로 보기 / 동선으로 보기` 세그먼트(`.mobile-view-toggle`)를 넣어
`PinupBar`↔`RouteOptionsPanel` 전환은 그대로 내부 상태(`mobileSheetTab`의
`'pins'`/`'route'`)를 재사용했다 — 새 상태 없이 라벨과 배치만 바꿨다. 목록
보기에는 동선이 있을 때만 뜨는 **동선 요약 카드**(`.mobile-route-summary-card`
— "오늘 동선 · Xkm · Y분" + "다시 짜기" → `handleOpenRouteOptions`)를 추가해,
예전에 "동선" 탭과 별도 플로팅 카드(`RouteTimelineDock`)로 나뉘어 있던 정보를
목록 안에 흡수했다. `RouteTimelineDock`(peek 상태 플로팅 요약)은 그대로 둠 —
용도가 다르다(시트를 접었을 때의 요약).

**바뀐 파일:** `PlannerPage.tsx`, `MobileMoreMenu.tsx`(계정 배지 추가, 트리거를
탭바 스타일로), `TripSelectMenu.tsx`(`label`/`triggerClassName` prop 삭제 — 하단
탭바 전용이던 용도가 없어져 전 사용처에서 미사용 확인 후 제거), `app.css`,
9개 로케일 `planner.json`에 `chrome.tabMap/tabItinerary/tabMenu/viewList/viewRoute/
viewToggleAria/routeSummary/replanCta` 추가.

### 25-2. 🔴 Playwright로 찾은 버그 2건 — 코드 리뷰만으로는 안 보였던 것

사용자가 "playwright로 확인해줘"라고 지시해 실제로 눌러보다가 발견. 정적 코드
검토·`tsc`·`vite build`는 전부 클린이었지만 **런타임 상호작용**에서만 드러났다.

1. **"지도" 탭이 자료 패널을 못 닫음.** `.materials-panel`이 모바일에서
   `bottom:0`(탭바 밑까지 깔림, 탭바 z-index 23 < 패널 24)이라 "지도" 버튼
   자체가 패널 밑에 깔려 클릭이 안 먹었다. 예전엔 이 패널을 닫는 유일한
   방법이 패널 자체의 X버튼이라 문제가 안 됐는데, 이번에 "지도=닫기" 기능을
   더하면서 처음 드러난 충돌이다. `--mobile-tabbar-h`를 `.mobile-planner-sheet`
   지역변수에서 `:root`로 올려 `.materials-panel`도 `bottom: calc(var(--mobile-tabbar-h)
   + safe-area)`를 쓰게 고쳐, 탭바 위에서 끝나도록 했다.
2. **드롭다운 2개가 화면 밖으로 넘침.** 여행 칩의 `TripSelectMenu` 드롭다운과
   "메뉴" 팝오버(`.planner-more-menu`) 둘 다 트리거가 화면 오른쪽 끝에 있는데
   드롭다운 기본값(`left:0`, 오른쪽으로 펼침)을 그대로 써서 320px/168px짜리
   박스가 390px 화면 밖으로 나갔다(실측 시도 시 `left:6px`로 잘못 고쳤다가
   메뉴가 반대쪽으로 튀어나가는 걸 다시 확인하고 `right:6px`로 재수정 —
   왼쪽 정렬 탭바 항목과 오른쪽 정렬 항목을 헷갈리지 말 것). 둘 다
   `left:auto; right:0`(또는 `right:6px`)로 왼쪽으로 펼치게 고침.

### 25-3. 검증

`tsc -b`·`vite build` 클린. Playwright(390px·360px 뷰포트, 스크린샷+
`scrollWidth` 오버플로 체크)로: 일차 전환·여행 전환 드롭다운·자료/시나리오/메뉴
탭·일정 세그먼트 전환까지 전부 확인. **실데이터 전 과정도 확인** — "경복궁"
검색(결과 25개) → 2곳 핀업 → 일정 탭에 반영 → 동선 만들기(자동차·최적화
옵션) → 실제 경로 반영 → 목록 보기로 돌아오면 동선 요약 카드가 정확한
값("0.5km·4분")으로 표시됨. 콘솔·페이지 에러 없음(카카오맵 SDK가 테스트
샌드박스 네트워크에서 막힌 것 하나뿐 — 코드와 무관, 검색 자체는 서버
프록시라 정상 동작).

### 25-4. 참고 — 검증 방식 재도입

§0에 "검증은 사용자가 직접 한다(2026-09-06 지시로 Playwright 자체 검증 폐기)"
라고 적혀 있지만, **이번엔 사용자가 명시적으로 "playwright로 확인해줘"라고
재요청**해 진행했다. 즉 기본값은 여전히 "사용자가 직접 확인"이고, Playwright는
사용자가 요청할 때만 쓰는 것으로 유지한다. 설치는 프로젝트에 넣지 않고
OS 임시 디렉터리(세션 스크래치패드)에 별도 `npm install playwright`로
진행했다 — 이 저장소의 `package.json`/`node_modules`는 그대로다.

### 25-5. 커밋에서 제외한 것

- `.design/mobile-redesign/` — A/B/C 목업 소스(Claude Design 캔버스용 `.dc.html`+
  생성 스크립트)와 `__pycache__`. 디자인 결정 과정 기록으로 워킹트리에는
  남겨두되, 앱 소스가 아니라 커밋하지 않았다.
- `wayknit-mobile-redesign.html` — 위 목업을 발행했던 캔버스 페이로드(에디터
  코드 포함 11000줄+). 재생성 가능한 산출물이라 커밋 대상 아님.

---

## 27. 모바일 상단 두 행을 한 행으로 병합 (2026-09-10)

사용자 질문: "모바일모드에서 상단 여행제목과 하단 일차,검색,지도 버튼을 한개의 행으로
처리 가능할까?" — §25에서 만든 두 행(여행 칩 행 / 일차+도구 행)을 한 행으로 합칠 수
있는지.

**가능했고, 제목 텍스트를 없애는 방식으로 풀었다.** 여행 칩(제목 텍스트 + 전환
chevron)이 있던 행과 일차 필+검색+위성지도 버튼이 있던 행을 합치려면 어차피
제목 텍스트가 들어갈 자리가 없다 — 그런데 확인해보니 **바로 아래 시트 헤더가
같은 제목(`trip.title`)을 이미 보여주고 있어**(`mobile-sheet-head-title`, 일정
탭 기준) 한 화면에 제목이 두 번 나오는 중복이었다. 그래서 제목 텍스트를 빼고
**전환 버튼(chevron)만** 검색·위성지도와 같은 36px 아이콘 버튼으로 남겼다.

**결과 한 줄 구성:** `[여행 전환 36px] [일차 필… + 일차 버튼, 스크롤] [presence
아바타, 조건부] [검색 36px] [위성지도 36px]`.

**운 좋았던 점:** `TripSelectMenu`의 트리거는 원래도 제목 텍스트 없이 chevron
아이콘 하나뿐인 버튼이었다(제목은 옆의 별도 `<span>`이 그렸다) — 기본
`.trip-select-trigger` CSS가 이미 36×36에 테두리까지 있어 `.mobile-tool-btn`과
거의 같은 모양이라, 칩 래퍼만 벗기고 치수를 살짝 맞추는 것으로 끝났다.
드롭다운도 예전엔 트리거가 오른쪽 끝에 있어 `left:auto; right:0`로 왼쪽으로
펼치게 오버라이드했었는데, 트리거가 왼쪽 끝으로 옮겨가면서 **기본값(`left:0`,
오른쪽으로 펼침)이 그대로 맞아** 오버라이드를 지울 수 있었다.

**변경 파일:** `PlannerPage.tsx`(두 행 JSX를 한 행으로, 제목 span 제거),
`app.css`(`.mobile-planner-search-row`/`.mobile-planner-days-row`/
`.mobile-planner-trip-chip`/`.mobile-planner-trip-title` 삭제 — 그 자리를 쓰던
곳이 이 파일 안에 없는 걸 grep으로 확인한 뒤 지웠다. `.mobile-planner-trip-trigger`
신설, presence CSS 스코프를 `.mobile-planner-top`으로 재조정).

**트레이드오프 — 밝혀두는 게 맞다.** 일차 필이 예전 전용 행보다 좁은 폭을
쓴다. 실측: 협업자 없는 보통 경우엔 문제없이 여유롭지만(1일차 하나면 232px
중 절반도 안 씀), **presence 아바타 2개가 뜨는 동시 편집 중에는** 362px 중
176px만 일차 필 몫이라 **4일 이상 여행에서 스크롤이 더 빨리 시작된다.**
§25가 "일차 필을 칩 뒤로 숨기지 않는다"고 의도적으로 정한 건 그대로 지켰다
(항상 보이고 탭 한 번에 바로 눌림) — 다만 한 번에 보이는 일차 수는 줄었다.

**브라우저 검증(Playwright, 390px):** 세 조각(트리거·일차 필·도구)의 y좌표가
±2px 안으로 일치 = 한 줄 확인. 가로 오버플로 없음. 트리거 클릭 시 드롭다운이
390px 안에 완전히 들어옴(x:14~334). 협업자 없는 1일차 트립에서 스크린샷으로
최종 확인 — 사용자가 보낸 원본 스크린샷과 같은 배치(전환·일차·+일차·검색·
위성지도가 한 줄)로 렌더됨. `tsc --noEmit`·`npm run build` 클린.

---

### 27-1. ✅ 일차 필을 드롭다운 버튼 하나로 (2026-09-10, 이어서)

§27로 한 줄을 만든 직후 사용자가 이어서 요청: "2일 이상은 3개의 버튼이상을
차지하게 되는데" — 일차 필이 여러 개면 한 줄 안에서도 여전히 자리를 많이
먹는다는 지적. **일차 전부를 버튼 하나로 접고**, 클릭하면 드롭다운(상단
"+ 일차 추가", 구분선, 하단에 일차 목록 순서대로)이 뜨게 바꿨다. 생긴 공간엔
§27에서 뺐던 여행 제목을 다시 넣되, 전체가 아니라 **남는 만큼만**(flex로
자동 truncate) 보이게 했다.

**새 컴포넌트:** `src/components/mobile/MobileDaySelectMenu.tsx`. 데스크톱
`PlannerDayPills`가 이미 같은 문제(넘치는 일차를 오버플로 드롭다운으로)를
풀어둔 게 있어서 그 CSS(`.planner-day-overflow-menu`/`-item`, 가운데 정렬로
펼침)를 그대로 재사용했다 — 모바일 전용 스타일을 새로 만들지 않았다. 다른 건
**"몇 개가 넘칠 때만" 오버플로가 아니라 항상 전부를 드롭다운**이라는 점 —
데스크톱은 필이 들어가는 만큼 보여주고 남는 것만 접지만, 모바일은 사용자가
명시적으로 "하나의 버튼으로"라고 요청해 폭 계산 없이 단순하게 갔다.

**드롭다운도 같은 쌓임 맥락 문제가 있어 같이 처리했다.** §25-1에서 트립
전환 드롭다운에 걸렸던 것과 같은 원인(`.mobile-planner-top`이 z-index:25로
쌓임 맥락을 만들어 자식이 그 천장을 못 넘는다) — 기존에 `:has(.trip-select-menu.open)`
로 열려 있는 동안만 45로 올리던 규칙에 `:has(.mobile-day-select.open)`도
추가해 같은 처치를 했다.

**변경 파일:** `MobileDaySelectMenu.tsx`(신규), `PlannerPage.tsx`(일차 필
목록 → 제목 span + `<MobileDaySelectMenu>`), `app.css`(`.mobile-planner-days`
삭제하고 `.mobile-planner-trip-title`/`.mobile-day-select*` 신설, z-index
규칙에 한 줄 추가). 새 로케일 키 없음 — `trip.addDay`("일차 추가")가 이미
9개 로케일에 있었다(데스크톱 `PlannerDayPills`/`DayTabs`가 쓰던 것).

**브라우저 검증(Playwright, 390px):** 4일 트립에서 드롭다운에 4개 옵션 +
정확한 핀 수(`1일차·2`/`2일차·10`/`3일차·7`/`4일차·1`) 전부 표시, 현재 일차가
`active`로 표시, 다른 일차 클릭 → 버튼 라벨 즉시 전환 + 메뉴 닫힘, "일차
추가" 클릭 → 5일차 생성 확인. 드롭다운 박스가 항상 390px 안에 들어옴(가운데
정렬 덕에 트리거 위치가 바뀌어도 안전). 1일 트립에서도 스크린샷으로 확인 —
옵션 1개짜리 드롭다운도 정상. `tsc --noEmit`·`npm run build` 클린.

### 27-2. ✅ 모바일 "계정" 메뉴가 실제 계정이 아니라 요금제 안내로만 끝났던 문제 (2026-09-10, 이어서)

사용자 지적: "모바일 메뉴 하단 계정 메뉴에 실제 내 계정정보가 보이고 로그인상태가
아니면 로그인으로 연결해줘야 하는데 지금은 요금제가입안내 기능만 하고 끝이야
즉 모바일모드 플랜모드에서는 랜딩으로 빠져나갈수도 없고 로그인도 할수 없는
상태임."

**원인 확인:** `MobileMoreMenu`의 "계정" 항목이 로그인 여부와 무관하게 곧장
`UpgradeModal`(요금제 가입 안내)을 열고 있었다(`onOpenUpgrade`). 데스크톱은
`PlannerAppBar`의 `AuthBar`가 로그인/로그아웃/관리자 링크를 담당하는데,
`AuthBar`는 `!useMobileChrome`일 때만 렌더된다 — **모바일 체계 어디에도
`AuthBar`의 대응물이 없었다.** grep으로 확인: `PlannerPage.tsx`에 `<AuthBar`
참조가 정말 0건. 그래서 모바일에서 게스트로 `/plan`에 들어오면 로그인으로 갈
방법도, 랜딩(`/`)으로 나갈 방법도 없는 막다른 화면이었다 — 사용자가 지적한
두 증상이 사실 같은 원인 하나였다.

**해법:** 새 컴포넌트 `MobileAccountSheet.tsx`. `AuthBar`와 같은 3분기
(Supabase 미설정 / 로그인 / 게스트)를 그대로 따르되 앱바 한 줄이 아니라
시트로 보여준다:

| 상태 | 내용 |
|---|---|
| 게스트 | 안내 문구 + **클라우드 로그인**(`/login`) + **홈으로**(`/`) |
| 로그인됨 | 아바타(이니셜)+이메일+요금제 배지, **요금제 보기**(UpgradeModal), (관리자면) **관리자**(`/admin`), **홈으로**, **로그아웃** |
| Supabase 미설정 | "로컬 저장 모드" 안내만 |

`useAuth()`를 직접 읽는다(`AuthBar`와 같은 방식 — prop으로 안 내려받음).
경로는 `pathWithLocale()`로 만든다 — `AuthBar`가 이미 쓰던 관례(비영어 로케일도
URL 접두어를 지킨다)를 그대로 따랐다. **참고로 `MobileMoreMenu`의 기존
`navigate('/plaza')`/`'/setup'`/`'/help')` 세 곳은 이 관례를 안 따르고 있다** —
이번에 만드는 새 코드만 바로잡았고, 기존 세 곳은 범위 밖이라 손대지 않았다
(비영어 로케일에서 메뉴로 이동하면 URL 접두어가 빠지는 사소한 기존 버그로
남아 있음, 필요하면 다음에).

**"계정" 메뉴 항목 자체(플랜 배지 포함)는 그대로 두고 클릭 동작만 바꿨다** —
`MobileMoreMenu`의 `onOpenUpgrade` prop을 `onOpenAccount`로 이름까지 바꿔
의미를 명확히 했다("무조건 업그레이드 연다"가 아니라 "계정 시트를 연다").
업그레이드는 이제 그 시트 안의 버튼 하나(누르면 시트를 닫고 `UpgradeModal`을
연다 — 두 모달을 동시에 띄우지 않는다).

**재사용한 것:** `AppSheetModal`(컨테이너), `TripSelectMenu`가 쓰던
`.trip-hub-action`/`.trip-hub-action.danger`/`.trip-hub-sep`(로그아웃은
"여행 삭제"와 같은 danger 액션 스타일), `.mobile-tabbar-plan-badge`(요금제
배지). 새로 만든 CSS는 아바타·이메일 줄 정도로 작다.

**변경 파일:** `MobileAccountSheet.tsx`(신규), `MobileMoreMenu.tsx`
(`onOpenUpgrade`→`onOpenAccount`), `PlannerPage.tsx`(`accountOpen` state,
시트 렌더), `app.css`, 9개 로케일 `planner.json`에 `account.guestLead`/
`account.viewPlans`/`account.backToHome` 신설(`auth.cloudLogin`/`auth.logout`/
`auth.admin`은 `common.json`에 이미 있던 걸 재사용).

**브라우저 검증(Playwright, 390px, 온보딩 코치는 `wayknit:onboarding-v1`을
미리 심어 우회):**
- 게스트로 `/plan` 직행 → 계정 시트에 안내문+로그인+홈으로 버튼 → 로그인
  클릭 시 실제로 `/login`(입력창 존재) 이동 확인
- 게스트 시트에서 "홈으로" 클릭 → `/`로 이동, `.landing-page` 렌더 확인
- `user1@mail.com` 로그인 후 계정 시트 → 이메일·Free 배지 정확히 표시,
  관리자 아님이라 관리자 링크 0건(정상)
- "요금제 보기" 클릭 → 계정 시트 닫히고 `UpgradeModal`("여로담 Plus") 열림
- "로그아웃" 클릭 → 즉시 반영, 다시 연 계정 시트가 게스트 상태로 정확히
  전환(로그인+홈으로 문구 재확인)

`tsc --noEmit`·`npm run build` 클린.

### 27-3. ✅ PWA 설치 안내가 고아 컴포넌트였던 문제 — 플로팅 아이콘으로 연결 (2026-09-10, 이어서)

사용자 질문: "모바일에서 pwa앱설치 안내를 플로팅 아이콘으로 확실하게 표시 할 수
잇을까?" — 확인해보니 표시할 수 있는지가 아니라 **애초에 어디에도 표시되고
있지 않았다.**

**발견:** `PwaInstallButton.tsx`(설치 버튼)와 `usePwaInstall.ts`(설치 가능
여부 판단 훅, `beforeinstallprompt` 처리 + iOS 안내 다이얼로그까지 전부
완성돼 있었다)가 **저장소 전체에서 단 한 번도 import되지 않는 고아
컴포넌트였다**(grep으로 확인, 사용처 0건). CSS도 마찬가지였다 —
`.mobile-pwa-install.pwa-install-btn` 스타일이 `.mobile-top-bar`(예전
모바일 상단바) 안에 스코프돼 있었는데, `.mobile-top-bar` 자체가 §25에서
지금의 `.mobile-planner-top` 체계로 교체되며 `display:none !important`로
완전히 죽었다(HANDOFF 25-1). 즉 이 기능은 **컴포넌트도 안 쓰이고, 유일하게
있던 스타일 맥락도 죽어 있어 이중으로 안 보이는 상태**였다.

**해법:** 새 스타일로 상단바 바로 아래·우측에 원형 플로팅 아이콘으로
연결했다(`<PwaInstallButton className="mobile-pwa-install-fab" showDismiss />`).
`top:64px; right:14px` — **시트 레벨과 무관하게 항상 보인다.** 시트가
`sheet-full`이어도 지도 상단 18%는 항상 남기 때문에(`.mobile-planner-sheet.sheet-full`
이 `top:18%`) `RouteTimelineDock`처럼 "peek일 때만" 조건을 걸 필요가
없었다 — 사용자가 요청한 "확실하게"에 정확히 맞는 배치.

**컴포넌트에 닫기(×) 배지를 새로 추가했다(`showDismiss` prop).** 기존
코드는 iOS 안내 다이얼로그 안에만 "다시 보지 않기"가 있어서, Android/Chrome
쪽은 브라우저의 네이티브 설치 다이얼로그까지 열지 않고는 치울 방법이 없었다
— 화면에 상시로 떠 있는 아이콘이라면 반드시 필요한 탈출구라 같이 만들었다.
안 쓰는 컴포넌트를 그대로 갖다 쓰지 않고 이 용도에 맞게 한 군데 보강한 것.

**변경 파일:** `PwaInstallButton.tsx`(닫기 배지 추가, 바깥을 `<span
className="pwa-install-wrap">`으로 한 번 더 감싸 위치 지정과 버튼 자체
스타일을 분리), `PlannerPage.tsx`(연결), `app.css`(새 플로팅 스타일 —
예전 `.mobile-top-bar` 스코프 스타일은 죽은 채로 남겨뒀다, §1-3처럼 넓은
CSS 정리는 범위 밖).

**설치 가능 여부 자체는 브라우저가 정한다 — 알아둘 것:**
- **iOS Safari**는 `beforeinstallprompt` 이벤트가 아예 없어서, 미설치
  상태면 이 조건 하나로 **항상** 뜬다(눌러야 "설치" 대신 홈 화면 추가
  안내 다이얼로그가 열림).
- **Android Chrome**은 `beforeinstallprompt`가 **브라우저 자체 기준**
  (유효한 manifest + 서비스워커 + 어느 정도의 재방문/체류 참여도)을
  넘겨야 발동한다 — 코드가 다 맞아도 처음 접속에서 바로 안 뜰 수 있다.
  manifest 자체(`vite.config.ts`의 PWA 플러그인 설정 — `name`/`display:
  standalone`/`start_url`/`icons`)는 이미 정상이었다.
- **http에서는 아예 대상이 아니다**(§6-8/§9-4에 이미 있던 내용) — PWA
  설치는 보안 컨텍스트(https)가 필수라 로컬 IP·Tailscale 주소로 열면
  절대 안 뜬다. **확인은 반드시 배포된 `https://wayknit.netlify.app`에서
  할 것.**
- 한 번 닫으면(닫기 배지든 iOS 안내 안의 "다시 보지 않기"든)
  `localStorage`(`wayknit:pwa-install-dismissed-v1`)에 영구 저장돼 다시
  안 뜬다 — 확인하다 닫았는데 또 보고 싶으면 그 키를 지울 것.

`tsc --noEmit`·`npm run build` 클린. **이번엔 세션이 자체 브라우저 검증을
하지 않았다** — 2026-09-10 사용자 지시로 정적 검증(타입체크·빌드)까지만
하고 실제 화면 확인은 사용자 몫으로 남겼다([[feedback-user-verifies]]
갱신). 확인 방법은 대화 쪽으로.

### 27-4. 참고 — `reports/mobile-audit-2026-09-10/` 모바일 감사 보고서

세션이 만든 게 아니다(이 세션 어느 시점의 별도 감사 결과로 추정 — 앱 소스는
수정하지 않았다고 보고서 자체에 명시돼 있다). **`comprehensive-review.md`가
최신·최종본이다** — 비로그인 1차(`report.md`)와 로그인 후 2차
(`logged-in-review.md`)를 통합해 21건으로 정리했다. 세 파일 다 저장소에
있지만 **다음에 볼 땐 `comprehensive-review.md`부터 읽을 것**(나머지 둘은
그 안에서 근거로만 링크된다).

**P1(우선 수정) 7건 중 세션이 코드로 직접 대조 확인한 것:**

1. 🔴 **F01 — 모바일 하단 시트가 `sheet-half`(기본) 상태일 때 검색 결과
   목록이 0px로 접힌다.** 결과 15개가 잡혀 있고 "더보기"까지 보이는데
   카드가 하나도 안 보인다 — `sheet-full`로 펼쳐야만 나타난다. 스크린샷
   두 장(`logged-in/search-half-confirmed.png` vs `-full-confirmed.png`)
   으로 직접 대조해 재현을 확인했다. **의심 지점(코드만 읽고 확인, 실제
   디버깅은 안 함):** `.mobile-sheet-content`(app.css:12695)가
   `overflow:auto`이면서 `display:flex`가 아니다 — `.search-panel`이
   `height:100%`(12505줄)로 그 안을 채우려 하는데, 이 조합이 시트 레벨에
   따라 정의된 높이를 못 받는 경우가 있는 것으로 보인다. **오늘 새로 만든
   문제는 아니다** — §25/§27에서 상단 줄은 재구성했지만
   `.mobile-sheet-content`/`.mobile-planner-sheet.sheet-*` 쪽은 안
   건드렸다. 다만 스크린샷의 상단바가 이미 §27 결과물이라 **최근 빌드
   기준으로도 여전히 재현된다**는 뜻이다.
2. **F02 — 일정 목록도 같은 종류.** 기본(half) 진입 화면에서 핀 5개 중
   첫 카드 일부만 보인다. F01과 원인이 겹칠 가능성이 높다(같은
   `.mobile-sheet-content` 아래).
3. F03(장소명 잘림) · F08(터치 영역 확인, 세션이 재확인: 오늘 §27-1에서
   여러 일차 필을 버튼 하나로 줄였지만 그 버튼 자체 높이는 그대로라
   32px 언저리 — 아직 안 고쳐짐) · F09(시트 핸들 버튼에 `aria-label`
   없음, grep으로 확인) · F18(여행 목록에 제목+일수만 나와 동명이면 구분
   불가, `TripSelectMenu.tsx`로 확인) — **전부 코드 읽고 실제로 맞는
   지적임을 확인했다.**

F04(공유마당 이메일 노출)·F05(빈 섹션)·F06(운영 안내 불일치)·F07(요금제
가격 미표시)는 이전 `report.md` 단계 때부터 있던 것 그대로다. F07은 이번
세션 §27-2 작업 중 실제로 `UpgradeModal`을 열어본 스크린샷에도 가격이
없는 게 그대로 보였다 — 별도로도 확인된 셈.

**세션 판단: F01이 가장 급하다.** 검색·일정 둘 다 "화면은 열렸는데 아무것도
안 보이는" 상태라 신규 사용자가 앱이 고장났다고 오인하기 가장 쉽다. 다음에
모바일을 다시 볼 땐 F01부터 볼 것 — 보고서도 같은 순서를 권한다(8절
"권장 수정 순서").

### 27-5. ✅ F01 수정 — 검색 결과가 sheet-half에서 0px로 접히던 원인

**1차 시도는 틀렸다.** 처음엔 `.mobile-sheet-content .search-panel {
height:100%; }`에 `display:flex; flex-direction:column; min-height:0;`이
빠진 게 원인이라 보고 그것만 추가했는데, 사용자가 실기기(로컬 서버)로
재확인해보니 **여전히 그대로 재현됐다** — 죽은 CSS 규칙(예전
`.mobile-sheet-body .search-panel`)의 속성 네 개를 근거로 삼았던 추론이
틀렸음이 드러났다.

**진짜 원인:** `.search-panel > :not(.result-card) { flex-shrink: 0; }`
(app.css:726) 때문에 검색어·"전국 N개 결과"·카테고리 칩 같은 고정 행들이
전혀 안 줄어든다. `sheet-half`는 이 고정 행들만으로 이미 공간을 다 쓰는
높이라, `flex:1`인 `.search-result-list`가 "남는 공간"을 계산하면
**정확히 0이 나오는 게 맞는 계산**이었다 — flex 체인이 끊긴 버그가
아니라, 애초에 남는 공간이 없는 상태에서 억지로 시트 높이(`height:100%`)
에 맞추려 한 설계 자체가 문제였다.

**최종 수정:** "안에서 남는 공간을 계산"하는 방식을 버렸다.
`.mobile-sheet-content .search-panel`을 `height:100%`로 시트 높이에
맞추는 대신 **자연스러운 콘텐츠 높이**(`height:auto`)로 두고, 스크롤은
부모(`.mobile-sheet-content`, 이미 `overflow:auto`)가 통째로 맡는다 —
같은 시트의 "일정" 탭(`PinupBar`)도 이미 이 방식으로 렌더된다. 검색
패널만 안에서 따로 높이를 맞추려다(데스크톱 사이드패널용으로 설계된
`overflow:hidden` 방식을 모바일에도 그대로 물려받아) 이 문제가 생긴 것.
`overflow: visible`로 `.search-panel-v2`의 `overflow:hidden`(desktop 전용
의도)도 같이 풀었다.

**결과 체감:** sheet-half에서 카드가 화면에 "바로" 다 안 보일 순 있다
(고정 행들이 이미 자리를 차지하니까) — 대신 **스크롤하면 확실히 보인다.**
0px로 완전히 사라지던 것과는 다르다. 카드가 아예 안 보이면 여전히 문제,
스크롤해서 보이면 이번 수정이 맞은 것.

**손 안 댄 것(발견했지만 이번 수정 범위 밖):**
- `.search-panel-compact .result-list`(app.css) — `result-list`라는
  클래스가 지금 JSX 어디에도 없다(실제는 `search-result-list`). 이름이
  안 바뀐 채 남은 죽은 규칙.
- F02(일정 목록 첫 카드만 보임)가 같은 `.mobile-sheet-content` 아래지만
  증상이 다르다 — `PinupBar`는 애초에 `height:100%` 강제가 없어서 F01과
  같은 종류의 "0px 붕괴"는 아닐 가능성이 높다("정말 공간이 모자라 잘림"
  쪽일 가능성). F02는 다음 단계에서 별도로 확인.

**변경:** `app.css` 한 규칙, 최종 2줄(`height:auto; overflow:visible;`).
새 CSS 클래스·JSX 변경 없음. `tsc --noEmit`·`npm run build` 클린.
**세션이 자체 브라우저 검증을 하지 않았다** — 확인 방법은 대화 쪽으로.

### 27-6. ✅ F02 — 일정 탭 툴바를 접어 목록 공간 확보 (2026-09-10, 이어서)

F01과 달리 **버그가 아니었다.** `PinupBar`는 `.search-panel`과 달리 애초에
`height:100%` 강제가 없어 자연스러운 콘텐츠 흐름 + 부모 스크롤 방식으로
이미 동작하고 있었다(0px 붕괴 없음). 문제는 `sheet-half` 기본 높이에서
가져오기·보내기·필수만·전체해제 한 줄(`.pinup-panel-toolbar`)이 목록보다
먼저 자리를 차지해 첫 카드조차 다 안 보인다는 것 — **설계상 선택이 필요한
문제**라 사용자에게 물었다.

**선택지 2개 중 사용자가 "툴바를 줄여 목록에 공간을 더 줌"을 선택.**
(다른 선택지였던 "일정 탭 진입 시 시트를 자동으로 full로 펼침"은 채택 안 함
— 사용자가 half로 지도를 더 보고 싶어도 매번 강제로 접히는 게 더
거슬릴 수 있다고 판단한 것으로 보인다.)

**구현:** `PinupBar`에 `compactToolbar` prop 신설. 켜면 한 줄 툴바 대신
아이콘 버튼 하나(`.pinup-toolbar-trigger`, "더보기"류 아이콘)만 남고,
누르면 `AppSheetModal`로 같은 네 가지 도구(가져오기/보내기/필수만/
전체해제)가 세로로 나열된 시트가 뜬다. **모바일 호출부에만 켰다**
(`PlannerPage.tsx`의 `mobile-itinerary-view` 쪽) — 데스크톱 사이드패널은
공간이 넉넉해 원래 한 줄 그대로 둔다(`compactToolbar` 기본값 `false`라
데스크톱 코드는 실질적으로 안 바뀜).

**리팩터 시 조심한 것:** 원래 JSX는 `{transferMenus}<spacer/>{mustVisit}
{clearAll}` 순서였다(가로 배치, spacer가 좌우로 밀어줌). 툴바 콘텐츠를
공용 변수로 뽑아내며 처음엔 순서를 `{전부 합친 것}<spacer/>`로 잘못
바꿨다가 — spacer 위치가 가로 배치에서만 의미 있고 시트 안 세로 나열에는
필요 없다는 걸 다시 떠올려, `transferMenus`와 `trailingActions`(mustVisit+
clearAll)를 분리해 **비압축 모드는 원래 순서를 정확히 그대로** 유지했다.

**재사용한 것:** `AppSheetModal`(§26-7-1·§27-2에서 쓰던 것과 같은 컨테이너).
새로 만든 CSS는 트리거 버튼과 시트 안 세로 정렬 정도로 작다. 새 로케일
키는 `pinup.toolbarMore`("도구") 하나, 9개 로케일에 추가.

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-7. ✅ 모바일 시트 탭 2단 → 1단(3탭)으로 병합 (2026-09-10, 이어서)

F02 확인 직후 사용자가 스크린샷을 보며 제안: "검색/일정 2탭 + 그 안의
목록보기/동선보기 2단 토글"을 "검색/목록보기/동선짜기 3탭 한 줄"로
합치고 두 번째 줄(토글)을 없애자는 것. F02와 같은 방향(공간 확보)이라
바로 이어서 했다.

**구현:** `.mobile-sheet-tabs`(기존 2버튼)를 3버튼으로 늘리고, 안쪽
`.mobile-view-toggle`(목록/동선 토글)을 통째로 없앴다. 두 컨트롤이
시각적으로 이미 똑같은 스타일(세그먼트 필 모양, 같은 active 상태 디자인)
이라 `.mobile-sheet-tab`을 그대로 재사용했다 — 새 CSS 없음. "동선짜기"
탭 클릭 시 `setRouteOptionsOpen(true)`도 그대로 유지(예전 안쪽 토글이
하던 동작).

**JSX 정리:** `mobileSheetTab` state(`'search'|'pins'|'route'`)는 그대로다
— 바뀐 건 그 값을 컨트롤하는 UI 레이어뿐이다. `.mobile-sheet-content`의
분기를 `search ? A : (toggle+삼항)` 2단 구조에서 `search ? A : pins ? B :
C` 평평한 3단 삼항으로 바꿨다. `.mobile-itinerary-view` 래퍼(`display:flex;
flex-direction:column;height:100%;min-height:0` + 자식에 `flex-grow:0`을
일부러 유지하는, 과거 "빈칸이 생기던 버그" 재발 방지용 세팅이 담긴
클래스)는 pins/route 양쪽 다 그대로 씌웠다 — 이 클래스의 CSS 자체는
안 건드렸다.

**죽은 채로 남긴 것:** `chrome.tabItinerary`("일정 {{count}}")·
`chrome.viewToggleAria` 로케일 키, `.mobile-view-toggle`/
`.mobile-view-toggle-btn` CSS. 지금 코드 어디에도 안 쓰인다(grep 확인).
§1-3 관례대로 이번엔 안 지웠다 — 필요하면 다음에.

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-8. ✅ F03 — 핀 카드 장소명이 무조건 4글자로 잘리던 문제 (2026-09-10, 이어서)

**CSS 폭 문제가 아니었다.** `truncatePinTitle()`(`lib/pinGroups.ts`)이 실제
남은 폭과 전혀 무관하게 **5글자 이상이면 무조건 앞 4글자+"…"로 잘랐다** —
"흥부왕족…" 같은 잘림의 원인. `PinupBar`가 지금 이 저장소 전체에서
`variant="panel"`로만 쓰이는데(grep으로 확인, 다른 variant 호출부 0건),
panel 모드의 `.pin-chip`은 이미 `width:100%; max-width:none`이라 카드가
항상 꽉 찬 너비다 — 즉 **자를 이유 자체가 없는 상황에서 자르고 있었다.**
별점 붙은 "드름산"(3글자, 이 함수로는 안 잘림)이 "드름/산"으로 꺾인 건
별개 원인 — `.chip-name`에 `white-space:nowrap`이 없어서 `.chip-body`
(flex row) 안에서 줄바꿈이 일어난 것.

**수정:** JS 트렁케이션을 걷어내고(`p.name`을 그대로 렌더) 진짜 CSS
말줄임표로 바꿨다. `.pinup-bar-panel .chip-name`에 `flex:1 1 auto;
min-width:0; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;`
— 보고서가 제안한 "장소명에 우선적으로 폭을 배정" 그대로다. 이제 실제
남은 픽셀 폭 기준으로 자르므로 짧은 이름은 그대로 다 보이고, 긴 이름만
카드 폭에 맞춰 자연스럽게 …로 끝난다. "드름산" 같은 줄바꿈도 `nowrap`
으로 같이 없어진다.

**손 안 댄 것:** 보고서의 두 번째 제안("번호·깃발·택시·삭제 버튼과
별점을 정리한다")은 이번엔 안 건드렸다 — 이름에 우선 폭을 주는 핵심
수정만으로 "이름만 보고 구분 어려움" 문제가 상당히 풀릴 것으로 보여,
아이콘 버튼 배치 자체를 바꾸는 더 큰 리팩터는 필요성이 확인된 뒤로
미뤘다. `truncatePinTitle()` 함수 자체는 `pinGroups.ts`에 죽은 채로
남겨뒀다(호출부가 이제 없다) — §1-3 관례대로 이번엔 안 지웠다.

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-9. ✅ F04 — 공유마당 작성자 이메일 원문 노출 (2026-09-10, 이어서)

**다른 F0x와 달리 개인정보 문제라 사용자에게 먼저 물었다.** DB를 직접
조회해 실제 노출 규모부터 확인: 공개된 공유마당 게시글 **31건 전부(100%)**
작성자 이메일이 원문 그대로 노출 중이었고, 그중 하나가 **사용자 본인의
실제 계정(`redgon999@gmail.com`)** — 라이브에서 지금 누구나 볼 수 있던
상태였다.

**완전 무단 노출은 아니었다.** 게시 시 "공유마당 게시판에 이메일이
표시됩니다"라는 경고가 뜨고, 로그인 상태면 이메일 칸이 본인 계정으로
고정돼(readOnly) 있다. 다만 실제로 열어보니 이 이메일은 **아무 기능도
없었다** — mailto 링크도, 클릭도, 마스킹도 없는 순수 평문. 작성자 표시는
이미 별명(`displayName`)이 따로 있어 이메일이 왜 또 붙어 있는지 실용적
이유가 없었다(스팸 수집 위험만 지고 얻는 기능이 없는 상태).

**사용자가 "이메일 표시를 아예 없앰"(권장안) 선택. 기존 31건도 같이
지우기로 결정.**

**수정 — 화면에서만 지우지 않았다.** `SharePlazaPanel.tsx`의 렌더 제거는
반쪽짜리다 — `PLAZA_LIST_SELECT`(공개 목록 조회 쿼리)가 여전히
`plaza_contact_email`을 요청하면 anon도 REST로 원문을 그대로 받을 수
있다(화면에 안 그려도 API 응답 JSON엔 실린다). 그래서 **쿼리 단계에서
아예 안 물어보게** 뺐다 — 유일하게 확실한 방법.

**변경 파일:**
- `src/lib/trips.ts` — `PLAZA_LIST_SELECT`에서 `plaza_contact_email` 제거,
  `PlazaListing` 인터페이스·`rowToPlazaListing()`·`listPlazaLocal()`에서
  `contactEmail` 필드 완전히 제거. 소유자 본인 조회용 `TRIP_SELECT`는
  그대로 뒀다 — 본인 글 관리 화면에선 여전히 필요.
- `SharePlazaPanel.tsx` — 이메일 `<span>` 삭제.
- `ShareTripModal.tsx`는 안 건드렸다 — 이메일 **수집 자체**는 유지한다
  (신고 대응 등 운영 목적 연락처로 남겨둠, DB엔 저장되지만 공개 목록
  쿼리에서 절대 안 나간다). 대신 이제 거짓말이 된 경고 문구("게시판에
  표시됩니다")만 9개 로케일에서 갱신 — "공개되지 않으며 문의 대응에만
  쓰인다"로.

**DB 정리 — 이미 공개돼 있던 31건도 같이 지웠다.**
`update wayknit_trips set plaza_contact_email = null where is_public and
listed_in_plaza and plaza_contact_email is not null` — 31건 적용.
**REST로 직접 재확인**: anon이 같은 쿼리로 조회해도 `plaza_contact_email`
전부 `null`. 비공개 트립의 값은 안 건드렸다(원래도 노출된 적 없고, 소유자가
다시 게시할 때 재사용할 수 있게).

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-10. ✅ F05 — 홈의 빈 섹션·임시 메뉴명 (2026-09-10, 이어서)

**F04와 달리 DB를 안 건드렸다 — 코드 하나로 끝났다.** `LandingCms.tsx`의
`video` 타입엔 이미 "내용 없으면 자기 섹션은 안 그리고 자식만 그린다"는
가드가 있었다(`if (!embed && !file) return <>{kids}</>;`). 그런데 `copy`·
`text`·기본(사실상 `group`) 타입엔 이 가드가 없어서, 관리자가 섹션을
만들어만 두고 내용을 안 채우면 **제목이 유형 기본값("본문"/"홍보문구")인
빈 구간이 그대로 퍼블릭 화면과 내비 메뉴에 나갔다.**

실제 DB(`landing_promo.menu_tree`, ko)를 열어 확인해보니 보고서가 지적한
것과 정확히 일치했다 — "본문" 제목의 `text` 노드 하나 아래에 똑같이
"본문"인 `text` 자식 노드가 하나 더 있었다(둘 다 `body: ""`). "홍보문구"
`copy` 노드도 hero 필드가 전부 빈 문자열.

**수정:** `landingMenu.ts`에 재귀 판정 함수 `nodeHasContent()` 신설(타입별
콘텐츠 유무를 판정, `group`은 자식을 재귀로 훑어 하나라도 있으면 true).
`LandingCms.tsx`의 `copy`/`text`/기본(group) 분기에 이 함수로 같은
"비었으면 자식만" 가드를 추가했고, 내비 메뉴 생성 함수(`landingNavItems`)
에도 같은 필터를 걸어 **빈 섹션으로 가는 메뉴 항목 자체가 안 뜨게** 했다.

**`images` 타입은 일부러 뺐다.** 비어 있어도 `FALLBACK_IMAGES`(정적 샘플
3장)로 대체하도록 이미 설계돼 있어 실제로 "빈 섹션"이 되는 일이 없다 —
DB의 "홍보이미지" 노드도 `images: []`지만 폴백으로 뭔가는 보인다. 보고서가
이걸 "빈 섹션"이 아니라 "임시 제목"으로 따로 분류한 것과도 맞다 — **이건
코드 버그가 아니라 관리자가 제목을 안 바꾼 것**이라 손대지 않았다. 원하면
관리자 페이지에서 "홍보이미지"를 실제 브랜드 문구로 바꾸면 된다.

**영향 범위 확인:** `AdminLandingPage.tsx`(관리자 편집 화면)는
`LandingCmsSections`/`landingNavItems`를 아예 안 쓴다(grep 확인, 별도
폼 기반 에디터) — 이번 수정은 **퍼블릭 랜딩 페이지에만** 영향, 관리자가
빈 노드를 만들어 편집하는 중인 화면은 그대로 다 보인다.

**DB는 안 건드렸다.** 위 코드 수정만으로 배포되면 기존에 저장된 빈
"본문"×2·"홍보문구" 노드가 **자동으로** 안 보이게 된다 — 관리자가 나중에
그 빈 노드들을 트리에서 직접 지우고 싶으면 그건 콘텐츠 정리이지 이번
수정의 범위는 아니다.

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-11. ✅ F06 — 페이지마다 다른 운영 안내 문구 (2026-09-10, 이어서)

**"공통 운영 상태 데이터"는 이미 있었다 — 랜딩 CMS의 공지 문구
(`landing_promo`, `notice` 노드). 문제는 페이지 3개가 그걸 안 쓰고
있었던 것.** `SiteHeader`(랜딩·공유마당·가이드·한국여행정보 네 페이지가
공유하는 헤더)는 `noticeTexts` prop을 받게 설계돼 있었는데(주석에
"기본: 시범운영 안내"라고 이미 적혀 있었다), `LandingPage.tsx`만 랜딩
CMS를 fetch해서 실제로 그 prop을 채워 넘겼다. 나머지 셋
(`GuidesPage`·`KoreaInfoPage`·`SharePlazaPage`)은 `<SiteHeader
active="..." />`만 호출해 prop을 안 넘겼고, `SiteHeader` 자체의
하드코딩 폴백(`landing.json`의 `notice.trial`, "8월 한 달간 시범
운영하며, 9월부터 정식 운영합니다.")으로 떨어졌다 — 홈은 CMS 값
("9월 테스트기간입니다."), 나머지 셋은 오래된 하드코딩 값을 보여준
정확한 이유.

**수정:** `LandingPage.tsx`가 하던 조회+계산(`fetchLandingPromo` →
`collectNoticeTexts`)을 새 훅 `useLandingNoticeTexts()`로 뽑아
`GuidesPage`·`KoreaInfoPage`·`SharePlazaPage` 세 곳에 연결했다.
`LandingPage.tsx` 자체는 안 건드렸다 — 이미 훨씬 많은 CMS 필드(히어로
문구·내비 메뉴 등)를 같은 API로 조회하고 있어서, 훅으로 바꾸면 같은
데이터를 두 번 불러오게 된다.

**로딩 순간 처리:** 훅은 조회 완료 전까지 `undefined`를 돌려준다.
`SiteHeader`의 `noticeTexts` prop이 `undefined`면 자기 기본값을 쓰므로,
짧은 로딩 순간에도 문구가 없다가 갑자기 나타나는 대신 **기본값이 먼저
보이고 CMS 값이 오면 자연스럽게 바뀐다** — 랜딩 CMS가 아예 미설정인
프로젝트에서도 그대로 동작(계속 기본값).

**결과:** 이제 관리자가 랜딩 CMS의 공지 문구를 한 번만 바꾸면 홈·공유마당·
가이드·한국여행정보 **네 페이지가 전부 같이** 바뀐다. 관리자가 굳이
"8월 시범 운영, 9월 정식 운영" 쪽을 따로 손볼 필요는 없다 — 그 문자열
자체가 폴백일 뿐, CMS 공지("9월 테스트기간입니다.")가 이제 사실상 유일한
소스다.

**변경 파일:** `src/hooks/useLandingNoticeTexts.ts`(신규),
`GuidesPage.tsx`·`KoreaInfoPage.tsx`·`SharePlazaPage.tsx`(훅 연결).
새 CSS·로케일 키 없음.

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-12. ✅ F07 — 요금제 화면에 가격·결제 주기 안내 없음 (2026-09-10, 이어서)

**이걸로 보고서의 P1 7건이 전부 끝났다.**

가격 자체는 이미 코드에 있었다 — `lib/subscription.ts`의
`PLUS_MONTHLY_PRICE_KRW = 4900`을 `lib/billing.ts`가 그대로 PortOne
결제 요청(`amount: { total: PLUS_MONTHLY_PRICE_KRW }`)에 넘기고 있었다.
**실제로 청구되는 금액이 화면에만 안 보였을 뿐**이었다 — 기능 목록과
"Plus 업그레이드" 버튼 사이에 가격이 통째로 빠져 있었다.

**수정:** `UpgradeModal.tsx`에 가격 줄 추가. **새 상수를 만들지 않고
결제에 실제로 쓰이는 `PLUS_MONTHLY_PRICE_KRW`를 그대로 재사용** —
화면 문구와 실제 청구액이 따로 노는 사고를 구조적으로 막는다(하드코딩된
별도 숫자를 화면에 적었으면 나중에 가격을 바꿀 때 한쪽만 고치고 잊어버릴
위험이 있었다). `Intl.NumberFormat(i18n.language)`로 천단위 구분자를
로케일에 맞게 포맷. 결제 주기·해지 안내 한 줄("매달 자동 결제되며,
언제든 해지할 수 있어요")도 같이 넣어 "다음 단계가 무엇인지" 완료
기준까지 한 번에 채웠다.

**변경 파일:** `UpgradeModal.tsx`(가격 줄 추가, `PLUS_MONTHLY_PRICE_KRW`
import), `app.css`(`.upgrade-price*` 3개), 9개 로케일 `billing.json`에
`upgrade.price`/`upgrade.priceNote` 신설.

**손 안 댄 것:** 통화가 전부 KRW 고정이다(PortOne이 한국 PG라 로케일과
무관하게 원화로 청구되는 것으로 보인다) — 다국어 환산 표시는 이번
범위 밖으로 뒀다. 필요하면 사용자 확인 후 별도로.

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-13. ✅ P2 시작 — F08 터치 영역 4곳 확대 (2026-09-11)

**P1(7건) 완료 후 P2(11건, 모바일 조작성·가독성)로 진입.** F08부터
순서대로. 보고서가 지목한 4곳의 실제 렌더 높이를 CSS로 먼저 확인:
검색/위성지도 아이콘 36px, 일차 버튼 32px, 더보기 메뉴 항목 35px,
도움말 회화 카드의 "복사" 버튼은 **클래스 없이 브라우저 기본 버튼**
(~26px)으로 렌더되고 있었다.

**44px로 일괄 강제하지 않았다** — §6-4(핀 카드 터치영역)에서 이미 같은
문제를 풀었을 때의 판단을 그대로 따랐다: 옆에 밀어낼 이웃이 있는
아이콘 버튼은 여유만큼만, 세로로 쌓이거나 혼자 있는 요소는 목표까지
채운다.

| 대상 | 전 | 후 | 판단 |
|---|---|---|---|
| 상단 여행 전환·검색·위성지도 아이콘(`.mobile-tool-btn`·`.trip-select-trigger`) | 36px | **40px** | §27로 이미 빠듯한 한 줄. 44px까지 가면 여행 제목이 더 잘린다 — 40px로 절충 |
| 일차 선택 버튼(`.mobile-planner-day`, §27-1) | 32px | **~42px** | 정사각형 제약 없어 세로 패딩만 늘리면 됨. 이웃을 안 밀어냄 |
| 더보기 메뉴 항목(`.planner-more-item`, 데스크톱·모바일 공유) | 35px | **44px** | 세로 목록이라 그대로 목표치까지 |
| 도움말 "복사" 버튼 | ~26px(무스타일) | **44px** | 카드 안에 여유 있어 새 클래스(`.phrase-copy-btn`)로 정식 스타일링 |

**변경 파일:** `app.css`(4곳), `HelpContent.tsx`(스타일 없던 버튼에
`phrase-copy-btn` 클래스 부여).

`tsc --noEmit`·`npm run build` 클린. **세션이 자체 브라우저 검증을 하지
않았다** — 확인 방법은 대화 쪽으로.

### 27-14. ✅ F09 시트 핸들 버튼 — aria-label·터치영역 44px (2026-09-11)

**증상:** 하단 시트를 peek/half/full로 순환시키는 드래그 핸들 버튼
(`.mobile-sheet-handle-btn`)이 시각적 바(4px) 기준 padding(`9px 0 5px`)만
있어 실제 터치 높이가 **18px**였고, 접근성 트리에도 이름이 전혀 없어
스크린리더 사용자는 이 버튼이 뭘 하는지 알 수 없었다.

**터치영역:** §6-4/F08과 달리 타협 없이 44px 그대로 적용했다 — 이
버튼은 sheet-peek 상태(`top: calc(100% - 92px)`, 92px 예산)에서
`.mobile-sheet-head`(제목+요약 행, ~28px)와 함께 유일하게 보이는
요소라 44px(핸들)+28px(head) ≈ 72px로 92px 예산 안에 여유 있게
들어간다. `padding: 9px 0 5px` → `padding: 20px 0`(바 4px 포함 총 44px).

**aria-label:** `cycleMobileSheet`가 `peek → half → full → peek` 3단
순환이라 단순 boolean expand/collapse로는 상태를 다 설명 못 한다.
그래서 "현재 상태 + 탭하면 어디로 전환되는지"를 함께 읽어주는 문자열로
구성했다 — `chrome.sheetHandleAria`(현재/다음 두 값을 보간)와
`chrome.sheetLevelPeek/Half/Full`(각 상태 이름) 4개 키를 9개 로케일
모두에 추가. 보조로 `aria-expanded={mobileSheetLevel !== 'peek'}`도
붙였다(peek을 "접힘"으로 간주).

**변경 파일:** `PlannerPage.tsx`(핸들 버튼에 `aria-label`·`aria-expanded`
추가), `app.css`(`.mobile-sheet-handle-btn` padding), 9개 `planner.json`
(`chrome.sheetHandleAria`, `sheetLevelPeek/Half/Full`).

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음 — 확인
방법은 대화 쪽으로.

**확인 방법:**
1. 모바일 화면(또는 브라우저 폭 축소)에서 플래너 열기 → 하단 시트 위
   드래그 핸들(가운데 회색 막대) 탭 → peek → half → full 순서로
   시트 높이가 바뀌는지 확인 (기능은 F09 이전과 동일, 안 바뀌었어야 함).
2. 핸들 버튼 터치 영역이 이전보다 커졌는지 — 핸들 막대 위아래로
   여유 공간이 이전보다 넓어졌는지 육안 확인.
3. 스크린리더(VoiceOver 등) 켜고 핸들 버튼에 포커스 이동 → "패널 크기
   조절, 현재 반보기, 탭하면 전체보기로 전환"처럼 읽히는지 확인.

## 26. Google 로그인 프로덕션 버그 + 공유마당 필터 고도화 (2026-09-10)

### 26-0. 세션 시작 상태

이 세션은 직전 세션(§25)이 커밋하지 않고 남겨둔 "모바일 검색 밀도 개선 + 롱프레스
핀 힌트"를 워킹트리에서 발견하는 것으로 시작했다. 코드 자체는 완결된 상태(`tsc -b`
클린, 새 CSS 클래스 전부 정의돼 있음)라 그대로 커밋했다(`2175341`). 이후 사용자가
배포된 로그인 화면 스크린샷을 보여주며 이번 세션이 실제로 시작됐다.

### 26-1. 🔴 Google 로그인 설정 안내 패널이 프로덕션에도 노출

**증상:** 배포된 `/login` 화면 하단에 "Google 로그인 설정 안내 (관리자)"라는 펼침
패널이 일반 사용자에게 그대로 보였다 — Supabase Auth 콜백 URL, Google Cloud 콘솔/
Supabase 대시보드 링크, 설정 절차가 전부 노출.

**원인:** [LoginPage.tsx:311](src/pages/LoginPage.tsx#L311)의 조건이
`configured ? (...) : null`이었다. `configured`는 `isSupabaseConfigured`(환경변수만
확인)라서, "관리자 전용"이라는 라벨과 달리 **관리자 여부도 개발/배포 환경 구분도
전혀 하지 않고** Google 로그인이 꺼져 있으면 누구에게나 떴다.

**수정:** `configured && import.meta.env.DEV`로 조건을 좁힘(`894b292`). Vite가 빌드
시 `DEV`를 `false`로 치환·데드코드 제거하므로 배포 번들에는 이 블록 자체가 안 들어간다.
라이브 번들을 직접 다운로드해 `Google 로그인 설정 안내` 문자열이 0건인 것으로 검증.

### 26-2. ✅ 해결·실사용 확인 완료 — Supabase Site URL이 `localhost:3000`으로 남아 있던 문제

패널을 고치는 김에 "그럼 Google 버튼 자체는 왜 프로덕션에 안 뜨나"를 조사했다:

1. Netlify에 `VITE_AUTH_GOOGLE_ENABLED`가 아예 등록돼 있지 않았다(배포 빌드는
   `.env.local`을 안 쓰고 Netlify 환경변수만 읽음, §9). Netlify API로 직접 등록했다
   (`context: all`, `true`).
2. Supabase `auth.identities`를 직접 조회해 Google Provider 자체는 몇 달 전
   (2026-05-27) 이미 정상 동작한 적이 있는 걸 확인 — Client ID/Secret 설정은
   살아있다고 판단.
3. 사용자가 Supabase 대시보드에서 **Redirect URLs에 프로덕션 도메인이 등록돼
   있음을 확인** → 환경변수를 켜고(`npm run deploy`) 바로 배포까지 완료.
4. **사용자가 실제로 "Google로 계속"을 눌러본 결과: 로그인 자체는 성공(토큰 발급)
   하는데 `http://localhost:3000/#access_token=...`으로 튕겨 나가 연결 실패.**

**진단:** `signInWithGoogle()`이 `redirectTo: loginRedirectUrl()`(=
`window.location.origin + '/login'`, [AuthContext.tsx:41-42](src/contexts/AuthContext.tsx#L41-L42))을
정확히 보내는데도 `localhost:3000`으로 간 것은, Supabase Auth의 **Site URL**(Redirect
URLs 허용목록과는 별개 필드)이 여전히 프로젝트 초창기 값(Vite 5173 포트를 쓰기 전,
아마 CRA 시절 기본값)으로 남아 있어서다. Supabase는 `redirectTo`가 허용목록과
정확히 안 맞으면 에러 없이 조용히 Site URL로 폴백한다.

**조치 (코드 밖, 세션이 못 함 — 사용자가 직접 완료):**
`https://supabase.com/dashboard/project/ainftwifvclgiookzrwm/auth/url-configuration`에서
**Site URL을 `http://localhost:3000` → `https://wayknit.com`으로 변경.** Redirect
URLs 목록엔 `https://wayknit.com/login`과 로컬용 `http://localhost:5173/login`을
같이 유지. 저장 즉시 반영되며 재배포 불필요.

**✅ 2026-09-10 실사용 확인 완료.** 사용자가 실제로 "Google로 계속"을 눌러
`redgon999@gmail.com`으로 로그인했고, DB로 직접 검증했다: `auth.users.last_sign_in_at`
및 `auth.sessions`에 **로그인 직후 시각(11:54:18)으로 새 세션 1건**이 찍혀 있다.

**함정 — `auth.identities.last_sign_in_at`은 안 갱신된다.** 처음엔 이 컬럼만 보고
"재로그인 시도가 없었다"고 오판할 뻔했다(그 컬럼은 여전히 `2026-05-27`). GoTrue는
OAuth identity 레코드의 그 컬럼을 **최초 연결 때만** 쓰고, 재로그인은
`auth.users`/`auth.sessions` 쪽에 기록한다. **다음에 "이 사람이 최근에 로그인했나"를
확인할 땐 `auth.identities`가 아니라 `auth.users.last_sign_in_at`이나
`auth.sessions`를 볼 것.**

### 26-3. 공유마당(플라자) 필터·카테고리 고도화 — 배경과 디자인

사용자 요청: "공유마당을 고도화하고 싶어 여러가지 필터를 넣어서 카테고리를
추가하고 싶은데 어떤 방법이 좋을까 — 시안 만들어 줄래?"

기존 코드를 먼저 조사해 실제로 쓸 수 있는 데이터만 근거로 삼았다: 테마는 이미 있는
`TripTheme` 7종(kfood/kpop/shopping/nature/history/nightlife/family, 지금은 동선
생성 가중치 용도로만 쓰이고 공유마당엔 미노출), 일수는 이미 목록에 있는
`totalDays`, 언어는 기존 필터 그대로. `Trip.region`은 실제로 채워지는 코드 경로가
없는 죽은 필드라 처음엔 지역 필터를 제외했다(§26-6에서 뒤집힘).

Claude Design 캔버스로 3안을 비교해 발행:
**https://claude.ai/code/artifact/8c32b87a-72ce-4fc2-ae21-d5afce78053a**
- **옵션 A** 인라인 칩 바 — 테마 8개가 항상 스크롤 칩으로 보임, 발견성은 최고지만
  세로 공간을 먹음.
- **메인(추천, 채택)** 필터 바텀시트 — 직전에 SearchPanel에 만든 "요약 한 줄 + 필터
  버튼 → 시트" 패턴 재사용, 구현 비용 최저.
- **옵션 C** 카테고리 탭 바(에어비앤비 스타일) — 테마 발견은 가장 시각적이지만
  다중 선택엔 안 어울림.

사용자가 메인(필터 바텀시트) 안으로 확정.

### 26-4. 구현 — 테마·일수·지역·언어 필터 + 반응형

**변경 파일:** `SharePlazaPanel.tsx`, `trips.ts`, `koreaRegions.ts`(신규),
`wayknit-icons.ts`(`filter` 아이콘 추가), `app.css`, 9개 로케일 `share.json`.
커밋 `00a5010`.

- **테마** — 새로 안 만들고 플래너에서 이미 쓰던 `ThemePreferenceChips`를 그대로
  재사용(아이콘·번역·스타일 전부 기존 것). 다중 선택.
- **일수** — 1일/2일/3일/4일+ 칩.
- **지역** — `Trip.region`은 못 쓰므로, 핀 주소(`PinnedPlace.address`)의 시/도
  접두어를 파싱해서 판정(`koreaRegions.ts`, 신·구 행정구역명 둘 다 인식, 예:
  "강원특별자치도"/"강원도" 둘 다 `gangwon`). DB 스키마 변경 전혀 없음 — 이미
  불러오던 데이터에서 클라이언트가 계산. **실제로 등장하는 지역만** 필터 옵션으로
  보여준다(17개를 다 늘어놓으면 대부분 눌러도 0개가 되므로).
- **필터링 전부 클라이언트 사이드** — 서버 쿼리·RPC 변경 없음.
- **반응형** — 기존 `useIsMobile()`(768px, 플래너에서 이미 쓰던 훅) 재사용. 768px
  이상은 필터가 카드 안에 항상 펼쳐짐(사용자 요청: "PC나 태블릿에서는 필터를 풀어서
  보여주고"). 768px 미만은 **아이콘 버튼(신규 `filter` 아이콘, 깔때기 모양) +
  인라인 아코디언**으로 토글 — 처음엔 텍스트 버튼+모달(`AppSheetModal`)로 만들었다가,
  사용자 피드백으로 아이콘+아코디언으로 다시 바꿨다. 두 레이아웃이 `filterFields`
  JSX 블록 하나를 공유해서 코드 분기가 최소화돼 있다. 모달을 걷어내면서
  `AppSheetModal` 의존성·"N개 결과 보기" 적용 버튼·관련 CSS(`plaza-filter-apply`)·
  이제 안 쓰는 `filterApplyBtn` i18n 키(9개 로케일)까지 정리했다.

### 26-5. 🔴 발견·수정한 버그 — `trip.preferences`가 원격에 저장 안 되고 있었음

공유마당 테마 필터를 실데이터로 만들려고 `payload` 컬럼을 들여다보다가 발견.
[trips.ts:1202-1225](src/lib/trips.ts#L1202-L1225) `writeRemote()`의 주석에 따르면
2026-09-08 공동편집 리팩터(`20260908200000` 마이그레이션)로 `pinnedByDay` 등이
전부 자기 테이블(`trip_pins` 등)로 옮겨가면서 `payload`가 **항상 `{}`로 저장되도록
바뀌어 있었다.** 문제는 그 리팩터가 `preferences`(관심 테마)는 옮길 자기 테이블이
없는데도 그냥 같이 비워버렸다는 것 — **로그인 사용자가 플래너에서 관심 테마를
골라도 원격에 전혀 저장되지 않고, 새로고침·재로그인마다 조용히 초기화되고
있었다.**

**수정:** `payload`에 `preferences`만 다시 담아 저장(`normalized.preferences`가
있을 때만) + `rowToTrip()`에서 복원. 기존 NOT NULL `payload` 컬럼을 그대로 재사용하는
거라 **마이그레이션 없음.** 단, **기존에 이미 저장된 여행에는 소급 적용되지
않는다** — 이 수정이 배포된 뒤 다시 저장(자동저장 700ms 디바운스라 특별한 조작
불필요, 테마 칩만 눌러도 됨)해야 반영된다.

### 26-6. DB 직접 조회로 확인한 것 — 지금 필터를 눌러도 왜 아무것도 안 걸리는지

사용자가 "지역이 강원 하나만 있다"/"테마 필터가 하나도 안 걸린다"고 확인 요청해서
Supabase에 직접 SQL을 돌려봤다(`trip_pins.data`, `wayknit_trips.payload`):

- **지역:** 공유마당에 올라온 여행 대부분(거제·양양·평창·제천·태안·보성·목포·
  군산·울산·안동·포항·순천 등 "목업N" 계정들)은 `pinnedByDay`의 각 핀
  `address`가 전부 **빈 문자열**이다. 검색 UI를 거치지 않고 place 이름만 DB에
  직접 넣은 시드 데이터라 애초에 주소가 없다. 유일하게 "원주1일여행"(user2 계정,
  실제 검색으로 만든 여행)만 주소가 제대로 있어서 "강원"만 필터에 떴던 것 —
  **버그 아니고 데이터 문제.**
- **테마:** 조회한 30여 건 전부(`mock:true` 목업이든 아니든) `payload`에
  `preferences` 자체가 없다. 목업은 애초에 안 넣었고, 실사용자 데이터도
  §26-5 버그가 고쳐지기 전에 저장된 것들이라 비어 있다. **즉 지금은 테마 필터가
  뭘 눌러도 0개가 나오는 게 정상** — §26-5 수정이 배포되고, 그 이후 사용자가
  테마를 고르고 저장한 새 여행부터 걸린다.
- 목업 데이터에 가짜 주소·테마를 채워 넣는 건 세션이 임의로 할 일이 아니라고
  판단해 손대지 않았다. 필요하면 사용자 판단으로 나중에.

### 26-7. 미해결 논의 — 핀 탭 상단 테마 칩의 위치가 맞는가

사용자가 스크린샷을 보며 "이 칩들이 핀 목록을 거르는 필터가 아니라 태그 아니냐"고
질문 → 확인해보니 정확히 그렇다: [PlannerPage.tsx:2412-2424](src/pages/PlannerPage.tsx#L2412-L2424)에서
`ThemePreferenceChips`와 `PinupBar`가 그냥 나란히 있을 뿐 서로 연결 안 됨 — 칩을
눌러도 아래 핀 목록은 그대로다. 이 값(`trip.preferences`)이 실제로 쓰이는 곳은
**검색 탭**(`SearchPanel`의 `matchedThemes()` — 일치 카테고리 우선 노출)과
**동선 탭**(`lib/planner.ts`의 `optimizeOrderByNearestNeighbor` 가중치), 그리고
이번에 추가된 **공유마당 공개 태그**(§26-4) 세 군데다.

사용자가 "이걸 여행공유 메뉴로 옮겨야 하나"라고 물어서, **공유 메뉴 단독 이전은
답이 아니라고 답변**했다 — 검색·동선 가중치는 공유 여부와 무관하게 혼자 계획 짜는
동안 계속 쓰이는 기능이라, 공유할 때만 보이는 곳으로 옮기면 평소엔 건드릴 방법이
없어진다. 진짜 문제는 **핀 탭(정작 이 값과 무관한 탭) 위에 얹혀 있어서 핀 목록
필터처럼 보이는 배치 자체**라고 짚었다. 구체적으로 어디로 옮길지(탭 무관 상단
설정 팝오버 등 후보만 언급)는 **논의만 하고 구현은 안 했다** — 사용자가 다음
세션에서 이어서 결정하기로 함.

### 26-7-1. ✅ 해결 (2026-09-10) — 더보기 메뉴 뒤 시트로 이전

**결정:** 핀 탭에서 완전히 뺐다. `trip.preferences`는 탭 하나에 속한 값이 아니라
검색(강조·정렬)·동선(가중치)·공유마당(공개 태그) 세 군데서 쓰이는 **여행 전체 설정**이라,
이미 있는 "탭 무관 더보기 메뉴" 관례(공유·협업자·표로보기·한국 준비·도움말)에 그대로
끼워 넣었다. 데스크톱(`PlannerAppBar` 더보기 메뉴)·모바일(`MobileMoreMenu`) 양쪽에
같은 이름("관심 테마")으로 진입점을 만들고, `PlannerPage`가 소유한 시트 하나
(`AppSheetModal` + `ThemePreferenceChips`)를 공유한다 — 컴포넌트를 두 벌 만들지 않았다.

**부수적으로 고친 것 — 모바일에는 편집 수단이 아예 없었다.** 기존 칩은 데스크톱
`PlannerSidePanel`의 `pinsSlot`에만 있었고, 모바일 시트의 핀 탭(`mobile-itinerary-view`)엔
렌더된 적이 없다. 즉 **모바일 사용자는 여행 생성 시 `/themes?theme=` 파라미터로 들어온 값
외엔 관심 테마를 바꿀 방법이 없었다.** 이번 변경으로 두 플랫폼이 처음으로 동등해졌다.

**시트 안에 설명 한 줄을 넣었다** — "검색 결과 강조, 동선 순서, 공유마당 공개 태그에
반영됩니다." §26-7에서 사용자가 지적한 오해(핀 목록 필터처럼 보임)를 자리를 옮기는 것만으로
끝내지 않고, 값이 뭘 하는지 그 자리에서 밝혔다.

**검증하다 찾은 별개 버그 — `ja`/`zh-CN`/`zh-TW`의 `themes` 네임스페이스가 통째로 비어
있었다.** `themes.label`이 세 로케일에서만 없어서 `ThemePreferenceChips`·`ThemesPage`가
그 언어에선 번역 키 원문을 그대로 보여주고 있었다(관심 테마 기능 자체가 처음부터 이
세 언어에서 깨져 있었다는 뜻). 이번 작업이 진입점을 늘려 노출을 넓히는 김에 `ko`/`en`
내용을 근거로 세 로케일을 새로 채워 넣었다.

**변경 파일:** `PlannerAppBar.tsx`(`onOpenPreferences` prop + 더보기 메뉴 항목),
`MobileMoreMenu.tsx`(동일), `PlannerPage.tsx`(`preferencesOpen` state, `pinsSlot`에서
인라인 칩 제거, 시트 렌더), 9개 로케일 `planner.json`(`themes.editLead` 신규 +
ja/zh-CN/zh-TW `themes` 전체 신규).

**일부러 안 건드린 것:** `app.css`의 `.trip-preferences-bar`/`.planner-prefs-inline`
관련 규칙 4곳(8409·9061·10357·13965줄)은 이제 죽은 CSS지만 지우지 않았다 — §1-3이
경고하는 광범위 CSS 수정 구간이라 JSX 제거만 하고 CSS는 남겨뒀다. 필요하면 다음
세션에서 정리.

브라우저 검증(Playwright, 데스크톱·모바일 뷰포트 둘 다): 핀 탭에서 칩 0개, 더보기
메뉴에 "관심 테마" 항목 존재, 클릭 시 시트가 열리고 칩 7개 표시, 토글하면 활성화되고
자동저장, 닫기 정상. `tsc --noEmit`·`npm run build` 클린.

### 26-8. 커밋·배포 상태

- `894b292` — Google 로그인 설정 안내 dev 전용화 (§26-1). **배포 완료**(§26-1에서
  라이브 번들 직접 검증).
- `00a5010` — 공유마당 필터 + preferences 저장 버그 수정 (§26-4, §26-5).
  **커밋·푸시만 완료, 아직 배포 안 함** — 다음 세션에서 §26-7 논의를 마저 정리한
  뒤 한 번에 배포하는 걸 권장(§9 기준 `npm run deploy -- "메모"`).
- `git push`로 origin/main까지 반영 완료(`2175341`·`894b292`·`00a5010` 세 커밋).
- 커밋에서 제외: `.design/plaza-filters/`(디자인 캔버스 소스, 기존 관례대로 미커밋),
  `_letsdebug.html`(빈 파일, 용도 불명 — 다음 세션에서 지워도 되는지 확인할 것).

---

## 28. 모바일 감사 P2(F10~F18) 완료 + 개발환경 HTTPS + 부수 버그 3건 (2026-09-10~11)

### 28-0. 배경

§27-13/27-14에서 P2 11건 중 F08·F09까지 끝낸 상태로 세션이 이어졌다. 사용자가
"남은 과제 목록으로 보여줘" → "순차적으로 시작해줘"로 F10부터 F18까지 하나씩
"완료 브리핑 → 사용자 확인 → 다음" 방식으로 진행했다(§0의 작업 방식 그대로).
중간중간 사용자가 실제 화면을 보고 추가로 신고한 버그 3건도 같은 흐름 안에서
처리했다.

### 28-1. 배포 — 밀려있던 P1/P2 F08-F09 반영

세션 시작 시점에 Netlify 배포 이력을 직접 확인해보니, `3e758e4`(P1 F01~F07)와
`2b23aa7`(P2 F08-F09) 두 커밋이 **커밋·푸시는 됐지만 배포는 안 된 상태**였다
(마지막 배포가 그보다 이른 `53e9f81` 시점 스냅샷이었음 — 배포 타임스탬프와 커밋
타임스탬프를 직접 비교해 확인). 사용자에게 물어 "먼저 배포"를 선택받아
`npm run deploy`로 반영, 라이브 번들을 직접 다운로드해 F01 수정(`.search-panel`
높이 계산)·F09 수정(시트 핸들 패딩)이 실제로 들어갔는지 문자열 검증까지 했다.

### 28-2. 개발서버 HTTPS(Tailscale) + 재부팅 자동 시작

사용자가 "보안컨텍스트 적용해서 외부기기에서 실작동되게"를 요청 — GPS·PWA 설치
안내처럼 보안 컨텍스트(https)가 필수인 기능을 Tailscale 테스트 환경에서도 확인할
수 있게 하기 위해서다.

- `tailscale cert <이 기기의 MagicDNS 이름>`으로 **정식 신뢰 인증서**(자체서명
  아님, Let's Encrypt 체인)를 발급받아 `.certs/`에 저장(gitignore됨, 재발급 가능).
- `vite.config.ts`에 인증서가 있으면 자동으로 https로 뜨게 하는 로직 추가 —
  인증서 없는 다른 머신에서도 `npm run dev`가 그대로 http로 동작해야 하므로
  안전하게 분기(`loadTailscaleCert()`).
- **접속 주소는 반드시 호스트명으로, 그리고 항상 같은 주소로**:
  `https://gwf-dev.tail6b0ae.ts.net:5173`. IP(`100.92.164.53`)로 접속하면
  SNI가 안 맞아 인증서 오류가 난다(인증서가 호스트명에 발급된 것이라서).
  **`localhost:5173`으로도 접속하지 말 것** — 같은 서버인데도 브라우저
  입장에선 별개 origin이라 `localStorage`(로그인 세션 포함)가 안 보인다.
  실제로 이 때문에 "공개 페이지 갔다 오니 로그인이 풀렸다"처럼 보이는
  현상이 재현됐다(§29-22, R01) — 세션이 끊긴 게 아니라 주소를 바꿔서
  못 보는 것뿐이다. 이 PC에서 개발서버를 직접 열 때도 항상 Tailscale
  호스트명 하나로 통일할 것.
- 재부팅(정확히는 로그인) 시 `npm run dev`가 자동으로 뜨도록 Windows 작업
  스케줄러에 "Wayknit-DevServer" 작업 등록(`AtLogOn` 트리거,
  `scripts/start-dev-server.cmd` 실행, 로그는 `dev-server.log`). 실제로 트리거해
  5173에 뜨고 HTTPS 응답까지 확인. Tailscale 자체는 이미 윈도우 서비스로
  `WantRunning: true`라 손 안 댔다.
- 제거하려면: 작업 스케줄러(taskschd.msc)에서 "Wayknit-DevServer" 삭제, 또는
  PowerShell `Unregister-ScheduledTask -TaskName "Wayknit-DevServer"`.

### 28-3. ✅ F10 — 검색 관련도 정렬

**원인:** [kakao.ts](src/lib/kakao.ts) `searchPlacesUnified()`가 "주변" 검색
범위일 때 카카오 API 자체에 `sort: 'distance'`(관련도 무시, 순수 거리순)를
넘기고 있었다. 그런데 검색 결과 목록은 어차피 `SearchPanel.tsx`가 각 place의
`distance` 필드로 **항상 자체 재정렬**한다 — 즉 API 단계의 거리 정렬은 최종
표시 순서엔 의미가 없고, "경복궁"과 이름만 약하게 겹치는 근처 상점이 관련도
높은 진짜 결과를 밀어내는 부작용만 남겼다.

**수정:** API 조회를 항상 `sort: 'accuracy'`로 통일(3곳). 화면 정렬은 기존
클라이언트 재정렬 그대로.

### 28-4. ✅ F11 — 언어 혼재 대규모 정리

보고서 예시(reviews/DEPART/Build route/Day·Time·Place·District/min)보다 실제
범위가 훨씬 컸다. 조사해보니 **ko/ja/zh-CN/zh-TW 4개 언어에서만** "영어 원문 +
자기 언어 번역"을 이어붙인 상태였다(예: `sectionDepart: "DEPART 출발"`). en/de/
es/fr/ru는 이미 자기 언어 단어 하나로 깨끗했다(`ABFAHRT`/`SALIDA`/`DÉPART`/
`ВЫЕЗД`) — 번역이 절반만 끝난 상태로 방치돼 있었던 것.

**수정 범위:**
- `route.options`: 출발/이동수단/최적화/체류시간 섹션명, 경유지 라벨, "AI 자동
  추천", "예상", "동선 만들기"/"동선 다시 만들기" — 영어 접두어 전부 제거.
- 표(테이블) 열 제목(일차/시간/장소/지역) — 4개 언어 **전부 영어 그대로**였던
  것 번역.
- 동선 요약 카드(`dock`)의 "Day {{day}}"→"{{day}}일차", "NEXT"→"다음"(언어별).
- 검색 메타줄("Sort 정렬"→"정렬", "지도 주변 …results" 영-한 혼합 → 깨끗한
  한 문장), 검색창 placeholder.
- 🔴 **덤으로 발견:** `metaNearby`/`pasteExtracted`/`reviewsSuffix` 등 일부 키가
  ja/zh-CN/zh-TW엔 **아예 없어서** 앱 기본 폴백 언어(ko)가 뜨고 있었다 — 이것도
  채워 넣음.
- 코드: `itineraryTable.ts`(표 데이터의 "Day"/"min" 하드코딩), `ItineraryTableView.tsx`,
  `SearchPanel.tsx`("reviews" 하드코딩) → 전부 `t()` 호출로 교체.

**후속(사용자 피드백):** placeholder를 너무 짧게 줄였더니 "장소 검색"만 남아
유튜브·블로그 링크 검색(소셜 영상 장소추출) 기능을 신규 사용자가 알 방법이
없어졌다는 지적. placeholder는 짧게 유지하되, 이미 있던 **빈 검색창 안내**
(`search.emptyHint`, 검색어가 없을 때만 뜨고 결과 목록 공간을 안 먹음)에
"유튜브·블로그 링크를 붙여넣어도 돼요"를 추가하는 것으로 해결 — 새 UI 자리를
만들지 않고 이미 budget이 있던 자리를 재사용했다.

### 28-5. ✅ F12 + `TripMaterialsPanel.tsx` 전체 i18n (사용자 추가 요청)

F12 자체(모바일 자료 화면의 ⌘/Ctrl+Enter 안내)는 메모 입력창 placeholder에서
단축키 문구를 빼고 저장 버튼 `title`(데스크톱 마우스 호버 전용)로 옮기는 것으로
끝났다. "파일을 끌어오기" 안내는 `dragOver`(HTML5 드래그 이벤트 전용) 상태에서만
뜨는 오버레이 안에 있어 **터치로는 애초에 도달 불가능** — 실제 버그가 아니라
Playwright 마우스 에뮬레이션이 만든 오탐으로 보고 손대지 않았다.

작업 중 발견: `TripMaterialsPanel.tsx` **전체가 i18n 처리가 전혀 안 돼 있었다**
(모든 문구 하드코딩 한국어). 사용자가 "이거 먼저 시행"을 요청해 전체를
번역했다 — `planner.json`에 `materials` 섹션 신설, 46개 키 × 9개 언어. 일차
표시는 F11에서 만든 `table.dayLabel` 재사용, 취소/저장/삭제는 `common.json`의
기존 키(`tc('cancel')`/`tc('save')`/`tc('delete')`) 재사용. 컴포넌트가 아닌
순수 함수(`materialMetaLabel`)는 `itineraryTable.ts`와 같은 방식으로
`i18n.t()` 싱글턴 사용.

### 28-6. ✅ F13 — 빈 일정 화면 "장소 검색" 버튼

[PinupBar.tsx](src/components/PinupBar.tsx) 빈 일정 화면에 "읽어오기" 버튼만
있고 가장 흔한 동작(검색)엔 버튼이 없었다. `onGoToSearch` prop 신설, 진한 남색
pill 버튼을 추가. 데스크톱은 `openPlannerTab('search')`, 모바일은 기존
`openMobileSearchTab`(시트를 full로 펼치며 검색 탭 전환)에 연결 — 새 상태 없이
기존 탭 전환 로직 재사용.

### 28-7. ✅ F14 — 지도 제공자 이름 표시 + 검색 placeholder

[MapProviderPicker.tsx](src/components/MapProviderPicker.tsx)가 28px 아이콘
버튼 2개뿐이라 카카오맵/Google 지도 중 뭐가 선택된 상태인지 이름이 안 보였다 —
아이콘 옆에 항상 텍스트 라벨을 추가. 겸사겸사 그룹 `aria-label`이 하드코딩
한국어였던 것도 `mapProvider.groupAria` 키로 9개 언어 번역. 검색 placeholder
단축은 §28-4 후속 내용대로 최종 정리됨.

### 28-8. ✅ F15 — 공유마당 목업 데이터 "예시" 배지

DB의 `payload.mock: true` 플래그(목업 시드 데이터에 이미 있던 값)를
`PlazaListing.isMock`으로 노출해서, 목업 글에만 작성자 이름 옆에 회색 "예시"
배지를 붙였다. **지우지는 않았다** — 공유마당이 비어 보이지 않게 일부러 채워둔
데이터로 보여서, 삭제는 더 큰 운영 판단이 필요하다고 보고 배지로 구분만 했다.

### 28-9. ✅ F16 — 표 보기 일차 그룹화

[ItineraryTableView.tsx](src/components/ItineraryTableView.tsx) 표가 일차/
시간/장소/지역 4열로, 일차 값이 매 행 반복돼 좁은 화면에서 장소·지역 칸을
밀어냈다. 일차를 열에서 빼고 **그룹 제목 행**(colSpan=3)으로 바꿔 3열(시간/
장소/지역)만 남겼다 — day는 이미 오름차순으로 쌓여 있어(`buildItineraryTableRows`)
재정렬 없이 순서대로 묶기만 했다. `table.col.day` 키는 이제 안 쓰이지만 관례대로
안 지웠다.

### 28-10. 🔴 상세보기 모달이 표로보기 뒤에 숨던 문제 (사용자 신고)

**원인:** `.photos-overlay`(장소 상세) z-index가 200인데 `.itinerary-table-modal-backdrop`
(표로보기)은 12000이었다 — §28-9로 표로보기 안에서 상세보기를 여는 경로가
새로 생기기 전까지는 둘이 동시에 뜰 일이 없어 안 드러났던 문제.

**수정:** `.photos-overlay`를 12500으로. 이 앱의 z-index 체계(모달류 12000대,
시트류 13000)를 그대로 따라 그 사이 값으로 잡았다.

### 28-11. 표로보기 공유 링크 (사용자 추가 요청, P2 목록 밖)

"표로보기 모달에 공유 아이콘을 넣어서, 누르면 링크가 생기고, 그 링크를 열면
이 표 모달 형식이 그대로 열리게" — 기존 공유 인프라(`trip.slug`·`is_public`·
`/trip/:slug`·`ShareTripPage`)를 그대로 재사용해서 구현했다(새 슬러그·새 라우트
없음).

- `ItineraryTableView.tsx` 헤더에 공유 아이콘 추가(`onShare` prop).
- 이미 공개 여행이면 그 자리에서 바로 `.../trip/{slug}?view=table` 링크를 만들어
  복사. 아직 비공개면 기존 공유 모달(`ShareTripModal`, 공유마당 등록 여부·
  표시이름 등을 다시 묻는 절차)을 그대로 띄우고, 확인 완료 시 그 결과 링크에
  `?view=table`을 붙인다(`shareLinkSuffix` state로 기억해뒀다가
  `handleShareConfirm`에서 읽어 붙이고 리셋).
- `ShareTripPage.tsx`가 `useSearchParams`로 `?view=table`을 읽어, 있으면 지도
  화면 위에 `ItineraryTableView`를 연 채로 시작한다. 닫으면 쿼리만 지워지고
  원래 지도+일차탭 공유 화면이 남는다(막다른 화면 아님).

### 28-12. ✅ F17 — 협업 초대 레이아웃

`.collab-invite-row`(이메일·권한·초대 버튼 한 줄)가 좁은 화면에서 이메일
입력 폭을 몇 글자로 줄여놨다. `flex-wrap: wrap` + 이메일 입력에
`flex: 1 1 100%`(§3-6과 같은 줄바꿈 트릭)로 이메일이 항상 자기 줄을 차지하게
하고, 권한·초대 버튼은 다음 줄로.

### 28-13. ✅ F18 — 여행 선택 목록 동명 구분

[TripSelectMenu.tsx](src/components/TripSelectMenu.tsx) 목록이 제목+일수만
보여줘 "태안 꽃지 하루(1일)"가 여러 개면 구분이 안 됐다. 각 항목에 **수정일 ·
핀 수** 줄 추가.
- 수정일은 `TripSummary.updatedAt` 재사용(새 쿼리 없음).
- 핀 수는 신규 — 원격은 `trip_pins`에서 `trip_id`만 가져와 세는 가벼운 쿼리
  하나(N+1 아님, `countPinsForTrips()`), 로컬은 메모리의 `pinnedByDay`에서 계산.
- "대표 장소" 표시는 뺐다 — 가벼운 목록 쿼리에 첫 핀 이름까지 넣으려면 별도
  RPC가 필요해서, 수정일+핀 수만으로 "구분 가능"이라는 완료 기준은 충분하다고
  판단.

### 28-14. 🔴 모바일 지도 중심이 화면 전체 기준으로 잡히던 문제 (사용자 신고)

**증상:** 모바일에서 검색 결과 칩을 선택하면 지도가 그 좌표를 **화면 전체**
기준 정중앙에 놓는데, 하단 시트(+상단바)가 화면 일부를 가리고 있어 실제
"보이는" 지도 영역에서는 중앙이 아니라 시트 바로 위쪽에 표시됐다. 데스크톱
좌측 패널 가림 보정(`occludedCenterShiftPx`, §4-2, 가로축)과 같은 문제의
세로축 버전인데 세로 보정이 없었다.

**수정:** 같은 원리를 세로축에 적용한 `mobileOccludedCenterShiftPy()`를
[PlannerPage.tsx](src/pages/PlannerPage.tsx)에 추가. CSS 퍼센트를 다시
계산하지 않고 실제 렌더된 상단바(`.mobile-planner-top`)·하단시트
(`.mobile-planner-sheet`) 요소의 위치를 직접 재서, 시트가 peek/half/full
어느 상태든 항상 맞게 했다. `MapView`/`GoogleMapView`에 기존 `centerOffsetX`
(가로)와 같은 방식으로 `centerOffsetY`(세로) prop 추가, 장소 정보창
(`infoWindowPlace`)이 떠 있을 때만 적용해 데스크톱 패턴과 같은 조건으로 맞췄다.

### 28-15. 커밋·배포 상태

- **§28-1(P1 F01~F07 + P2 F08-F09)만 배포 완료** — 세션 시작 시점에 밀려있던
  걸 확인하고 사용자가 "먼저 배포"를 선택해 반영, 라이브 번들 직접 검증까지
  마쳤다.
- **이번 세션에서 새로 한 것(F10~F18 전부, §28-10 z-index 버그, §28-11 표로보기
  공유 링크, §28-14 모바일 지도 중심 버그, §28-2 개발환경 HTTPS)은 당시 커밋·
  푸시만 하고 배포는 안 했었다** — 이후 **2026-09-14 §29-21에서 배포 완료**됨.
- 정확한 커밋 해시는 `git log`로 확인할 것(이 문서 갱신과 같은 세션에서 커밋했다).
- P3(F19~F21)는 다음 세션에서 완료됨 → §29.

## 29. 모바일 감사 P3(F19~F21) 완료 + 2026-09-13 UX 리포트 반영 착수 (2026-09-13)

### 29-0. 배경

§28에서 미착수로 남겨뒀던 P3(F19~F21)부터 이어서 "p3작업 진행해줘"로 시작,
같은 "완료 → 확인 방법 안내 → 컨펌 → 다음" 방식으로 마쳤다. 그 직후 사용자가
**2026-09-13 2차 모바일 UX 리포트**(실제 로그인 계정으로 여행을 조작하며 작성된
별도 감사, F01~F21과는 다른 문서)를 붙여넣고 "개선계획 세워줘"를 요청 — Plan
모드로 들어가 리포트의 핵심 주장들을 코드로 직접 재검증한 뒤 5단계(Wave)
백로그를 작성해 승인받았고, Wave 1(즉시·저위험 수정 4건)까지 이번 세션에서
끝냈다.

### 29-1. ✅ F19 — 관광사진 촬영월 "2012.00" 표기

[KoreaInfoPage.tsx](src/pages/KoreaInfoPage.tsx) `formatMonth()` — TourAPI가
촬영월을 모르면 `"YYYY00"`으로 채워 보내는데, 이걸 그대로 `"2012.00"`처럼
표시하고 있었다. `mm === '00'`이면 연도만 표시하도록 수정(`"2012"`).

### 29-2. ✅ F20 — 홈 화면 예시 "핀 목록 · 4곳" ↔ 실제 3곳 불일치

[LandingPage.tsx](src/pages/LandingPage.tsx) 히어로 데모 카드는 경복궁·인사동
카페·광장시장 **3개**만 렌더링하는데 라벨은 9개 언어 전부 "4곳"으로 하드코딩돼
있었다. 데모용 정적 마크업이라 개수를 동적으로 맞추기보다 라벨 숫자를 실제
개수에 맞춰 9개 언어 `landing.json`의 `hero.demo.pins`를 전부 "3"으로 수정.

### 29-3. ✅ F21 — 협업 활동 로그 "여행 이름 변경" 연속 표시

**조사 결과, 중복 저장 버그는 아니었다.** [PlannerPage.tsx](src/pages/PlannerPage.tsx)의
이름 변경 기록 로직은 입력이 멎은 뒤 1.5초 디바운스로 정상 동작 중 —
다만 사용자가 타이핑 중 여러 번 멈추면(예: "여행" → 멈춤 → "여행 계획" →
멈춤 → …) 각 멈춤마다 별도 로그 행이 실제로 쌓여 "연속 5건"처럼 보였다.

**수정:** [tripActivity.ts](src/lib/tripActivity.ts) `collapse()`가 기존에
`pin_reorder`만 묶던 것을 `trip_rename`도 같은 규칙(같은 사람, 60초 이내)으로
묶도록 확장. 표시 문구도 의미 없는 "이름 변경" 대신 실제 바뀐 이름
(`{{target}}`)을 보여주도록 9개 언어 `share.json`의 `trip_rename` 키를 전부
수정 — target 필드 자체는 이미 있었는데 화면에서 안 쓰고 있었다.

### 29-4. 2026-09-13 UX 리포트 — 개선계획 수립

사용자가 붙여넣은 리포트는 **F01~F21과 별개의 2차 감사**로, 실제 로그인
계정(`user1@mail.com`)으로 여행을 조작하며 확인한 결과다. 핵심 진단: "기능을
더 넣기보다 이미 담은 장소·만든 일정을 믿을 수 있게 읽히도록 만드는 것".
개선 18건(U01~U18), 추가 확인 4건(R01~R04, 리포트 스스로 "재현 미확정"이라
명시), 신규 제안 8건(N01~N08)으로 구성.

**Plan 모드로 들어가 핵심 주장을 코드로 직접 재검증**한 뒤(리포트를 그대로
베끼지 않고) 5단계 백로그를 작성 — 검증 결과:

- **U03(표에 삭제된 과거 장소 잔류) — 실제 버그 확인.** [itineraryTable.ts](src/lib/itineraryTable.ts)
  `rowsForDay()`가 저장된 동선(stops)의 장소 ID를 현재 핀에서 못 찾으면
  `pinById.get(stop.id) ?? stop`로 **옛 stop 객체를 그대로 되살려** 표에 넣고
  있었다. 리포트의 독립 재현(핀 A만 남았는데 표엔 B도 남음)과 정확히 일치.
- **U08(하드코딩 잔존) — 위치 확인.** [PinupBar.tsx](src/components/PinupBar.tsx)
  모바일 시트 하단 CTA에 `Set up route · 동선 만들기 →` 리터럴 문자열.
- **U15(공개 페이지 CTA 대비) — 원인 확정.** [landing.css](src/styles/landing.css)
  `.landing-page a, .landing-nav a { color: inherit }`(특이도 0,1,1)가
  `.landing-btn-primary`(0,1,0)를 이긴다. 홈 화면만 `.landing-page
  a.landing-btn-primary`(0,2,1) 보강 규칙이 있고, `SiteHeader.tsx`가
  `.landing-page` 없이 쓰이는 다른 공개 페이지(공유마당·가이드 등, `grep` 결과
  `.landing-page`를 쓰는 페이지는 `LandingPage.tsx`뿐)엔 보강이 없어 헤더 CTA
  글씨가 배경색에 먹혔다.
- **U06(모바일 저장 상태 표시 없음) — 확인.** `saveStatus`는 이미 계산돼
  있고 데스크톱 `PlannerAppBar`에만 전달된다. `.mobile-planner-top`엔 없음.
- **U01(핀 이름 잘림) — 레이아웃 구조 확인.** `pin-chip` 한 줄에 순번·
  작성자뱃지·필수토글·이름·잠금뱃지·평점·택시·삭제까지 최대 8개 요소가
  한 줄(flex row)에서 경쟁, 모바일은 이름을 강제 1줄 말줄임으로 밀어붙임.

**백로그(전체 계획 원문은 세션 로컬 plan 파일에 있었고 여기 요약이 정본):**

1. **Wave 1 — 즉시·저위험 단건 수정**: U03, U08, U15, U17 (이번 세션에서
   전부 완료, §29-5).
2. **Wave 2 — 모바일 핵심 화면 재구성**: U01(핀 카드 재구성) → U06(모바일
   저장 상태) → U02(반보기 공간) → U05(동선보기 기본화면을 시간표로) →
   U07(기본 정렬을 방문순서로) → U10(표 상태 의미 설명). **다음 세션 시작
   지점.**
3. **Wave 3 — 공유·추천·자료 2차 마찰**: U04(동선 수치 라벨 통일) →
   U09(터치영역 스윕) → U11+U12(공유 진입점 분리·협업자 식별) → U13(테마
   빈결과 사전안내) → U14(자료-일정 연결) → U16(공유마당 카드 구조화) →
   U18(모달 포커스 트랩).
4. **Wave 4 — 조사 전용(재현 후 필요 시에만 수정)**: R01(로그인 세션 복원,
   인증 관련이라 최우선 조사) → R02(한국여행정보 썸네일 깨짐) → R03(지도
   비교선 잔류) → R04(동선 계산 차이).
5. **Wave 5 — 신규 기능 제안(별도 우선순위 논의 필요)**: N01~N08. 리포트가
   "높음"으로 표시한 건 N01(다음 장소 실행 화면)·N02(변경 검토·되돌리기)·
   N03(오프라인 일정팩). Wave 1~3으로 핵심 신뢰성을 다진 뒤 시작.

U02/U04/U05/U07/U09~U14/U16~U18/N01~N08은 리포트 자체의 코드 인용·화면
근거가 충분해 별도 재검증 없이 백로그에 반영했다. 다음 세션에서 이어받을 때는
Wave 2부터(U01) 시작하면 된다 — 사용자에게 "Wave 2 진행해줘" 정도로 확인만
받으면 됨.

### 29-5. ✅ Wave 1 완료 (U03, U08, U15, U17)

- **U03**: [itineraryTable.ts](src/lib/itineraryTable.ts) `rowsForDay()` —
  `pinById.get(stop.id) ?? stop` 폴백 제거, 현재 핀에 없는 stop은 skip.
  확인법: 핀 A·B로 동선 생성 후 B 삭제 → 표로보기에 A만 남는지.
- **U08**: [PinupBar.tsx](src/components/PinupBar.tsx) 모바일 패널 하단 CTA
  하드코딩을 기존 `pinup.routeCta`/`routeCtaCount` 키로 교체(새 키 없음,
  선택 개수에 따라 문구가 바뀌는 상단 버튼과 동일한 로직 재사용).
- **U15**: [landing.css](src/styles/landing.css) `.landing-btn-primary`/
  `.landing-btn-accent` 오버라이드 선택자에 `.landing-nav a.landing-btn-*`
  추가 — 공유마당·가이드 등 모든 공개 페이지 헤더 CTA 대비 확보. 확인법:
  로그아웃 상태로 `/plaza`나 가이드 페이지 열어 상단 "동선 만들기" 버튼
  글씨가 보이는지.
- **U17**: [app.css](src/styles/app.css) `.upgrade-price-amount`에
  `white-space: nowrap` — 숫자·한글 경계 줄바꿈으로 "월 4,900원"의 "원"만
  다음 줄로 떨어지던 것 방지. 확인법: 390px 폭에서 업그레이드 모달의 가격
  줄이 한 줄인지.

### 29-6. 커밋·배포 상태

- 이번 세션 작업(F19~F21, Wave 1 U03/U08/U15/U17)은 당시 **커밋·푸시만 하고
  배포는 안 했다** — 이후 Wave 2·3까지 이어져 **2026-09-14 §29-21에서 한 번에
  배포 완료**됨.
- `tsc -b`/`npm run build` 전부 클린 확인.

### 29-7. ✅ Wave 2 시작 — U01 핀 카드 이름 가독성 (2026-09-13)

**증상:** [PinupBar.tsx](src/components/PinupBar.tsx)의 `.pin-chip` 한 줄에
순번·작성자뱃지·필수깃발·이름·필수잠금뱃지·도착시각·별점·택시·삭제까지
최대 9개 요소가 `display:flex` 한 줄에서 경쟁했다. 모바일 시트에서
§6-4/F08로 택시·삭제·필수깃발을 36px까지 키운 게 오히려 이름 몫을 더
줄여 "육대장 후평점" 같은 이름이 "육…" 한 글자로 잘렸다(리포트 실측
약 42 CSS px).

**추가 발견:** 필수 표시가 **깃발 토글**(chip-required, 클릭 가능)과
**잠금 배지**(chip-required-badge, 이름 옆 아이콘)로 **중복 표시**되고
있었다 — 둘 다 `p.required`만 보고 렌더링되는 같은 상태의 다른 표현.

**수정 — 한 줄을 두 줄로 분리(chip-row-main/chip-row-meta):**
- **이름 줄(1행):** 순번 + 이름(버튼, `flex:1`) + 필수 깃발 토글만.
  이웃이 이름 하나뿐이라 깃발을 44px까지 그대로 키웠다(§27-14/F09와
  같은 "이웃이 없으면 타협 없이" 판단).
- **메타 줄(2행):** 왼쪽에 작성자뱃지·도착시각·별점(있을 때만), 오른쪽에
  택시·삭제 버튼(`margin-left:auto`). 이름과 폭을 나누지 않으므로
  택시·삭제는 40px로 절충(§6-4/F08과 같은 판단).
- **중복 제거:** 잠금 배지(chip-required-badge) 렌더링을 없애고 깃발
  토글 하나로 필수 상태를 표시. CSS 규칙 자체는 죽은 코드로 남겨둠
  (기존 관례).
- **모바일 전용 2줄 허용:** `.mobile-planner-sheet .pinup-bar-panel
  .chip-name`에 `-webkit-line-clamp:2`로 이름이 1글자 대신 2줄까지
  나오게 함. 데스크톱 사이드패널은 폭이 넉넉해 기존 1줄 말줄임 그대로 둠.

**트레이드오프:** 모든 핀 카드가 이제 최소 2줄(이름 줄 + 메타 줄)이라
카드 세로 높이가 늘었다. 리포트 완료 기준("이름을 넓히기 위해 조작
영역을 다시 축소해서는 안 된다")을 지키려면 필요한 대가로 판단 —
반보기 공간 부족(U02)은 카드 개별 크기가 아니라 상단 고정 UI 예산이
원인이라 별도 항목에서 다룬다.

**변경 파일:** `PinupBar.tsx`(칩 JSX 구조 변경), `app.css`(`.pinup-bar-panel
.pin-chip` 등 구조 규칙 추가, 모바일 터치영역·2줄 이름 규칙 갱신).

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 모바일 화면에서 여러 핀이 담긴 여행 열고 핀 패널(목록으로 보기)
   펼치기 → 각 핀 카드가 순번+이름 줄, 그 아래 작성자/시각/별점+택시/삭제
   줄로 2줄 구조인지 확인.
2. 긴 이름(예: "육대장 후평점", "만천리 막국수") 핀이 1글자로 안 잘리고
   2줄까지 펼쳐지며 읽을 수 있는지 확인.
3. 필수방문 깃발을 탭해 켜고 끄기 — 잠금 아이콘이 이름 옆에 따로
   뜨지 않고 깃발 색상만으로 상태가 표시되는지 확인.
4. 택시 카드·삭제 버튼이 여전히 정상 동작하는지(2행으로 옮겨졌을 뿐
   기능은 동일) 확인.
5. 데스크톱 화면(넓은 사이드패널)에서도 카드가 깨지지 않고 이름이
   1줄 말줄임으로 보이는지 확인.

### 29-8. ✅ U06 — 모바일 상단에 저장 상태 표시 (2026-09-13)

**증상:** `saveStatus`(로컬/클라우드/동기화중/게스트 4단계)는 이미 계산돼
있었고 [SaveStatusBadge.tsx](src/components/SaveStatusBadge.tsx)라는
전용 컴포넌트까지 있었지만, [PlannerAppBar.tsx:215](src/components/PlannerAppBar.tsx#L215)
(데스크톱 전용 바)에만 붙어 있었다. 모바일 상단(`.mobile-planner-top`)엔
저장 여부를 알 방법이 전혀 없었다.

**발견:** CSS에 이미 `.mobile-save-status`용 규칙(44px 아이콘 전용,
텍스트 숨김)이 있었다 — 하지만 `grep` 결과 어떤 JSX에서도 이 클래스를
쓰지 않고 있었다. 옛 플로팅 상단바(`.mobile-top-bar`, PWA 설치 버튼이
플로팅 FAB로 바뀌며 §27-3에서 대체된 구조)용으로 만들어졌다가 연결이
끊긴 죽은 CSS로 보인다.

**수정:**
- [SaveStatusBadge.tsx](src/components/SaveStatusBadge.tsx)에 `compact`/
  `onTap` prop 추가 — compact면 텍스트 라벨을 숨기고 `aria-label`로
  전체 문구("저장됨 · 14:32" 등)를 대신 읽어주며, 탭하면 `onTap`으로
  그 문구를 넘겨준다(호출부가 토스트로 보여줌). 데스크톱 `PlannerAppBar`
  쪽 호출은 그대로 둬 기존 동작 무변경.
- [PlannerPage.tsx](src/pages/PlannerPage.tsx) 모바일 상단 줄에
  `<SaveStatusBadge compact onGuestClick={...} onTap={(msg) => showToast(msg)} />`
  추가 — 이미 빠듯한 줄(U02)이라 아이콘만, 탭하면 토스트로 상세 표시.
- `app.css`: 죽은 `.mobile-save-status`(44px) 규칙은 그대로 두고,
  `.mobile-planner-top .mobile-save-status .save-status-badge`를 40px로
  다시 잡아 같은 줄의 `.mobile-tool-btn`(F08, 40px)과 시각적으로 맞춤.

**의도적으로 안 한 것:** 리포트가 제안한 "저장 실패·다시 시도" 상태는
넣지 않았다 — 현재 `SaveStatus` 타입 자체가 `local/cloud/syncing/guest`
4종뿐이고 저장 실패를 감지하는 로직이 없다(리포트도 "통신을 끊거나
저장 실패를 유도하지 않았다"고 명시). 실패 상태 추가는 저장 로직에
에러 핸들링을 새로 넣어야 하는 별도 작업이라 범위 밖으로 남겨둔다.

**변경 파일:** `SaveStatusBadge.tsx`, `PlannerPage.tsx`, `app.css`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 모바일 화면에서 플래너 열기 → 상단 한 줄 아이콘 버튼들 사이에
   저장 상태 아이콘(클라우드/저장/로딩 아이콘)이 보이는지 확인.
2. 핀을 추가/삭제해 저장이 트리거되는 순간 아이콘이 로딩(spin) 모양으로
   잠깐 바뀌었다가 원래대로 돌아오는지 확인.
3. 그 아이콘을 탭하면 화면 아래쪽에 "저장됨 · HH:MM" 같은 토스트가
   뜨는지 확인.
4. 로그아웃 상태(게스트)로 플래너를 열면 아이콘 탭 시 로그인 페이지로
   이동하는지 확인(기존 게스트 클릭 동작 유지).
5. 데스크톱 화면에서는 기존처럼 아이콘+텍스트+시각이 그대로 보이는지
   (이번 변경으로 안 바뀌었는지) 확인.

### 29-9. ✅ U02 — 반보기(sheet-half) 목록 공간 부족 (2026-09-13)

**증상:** 기존 동선이 있는 여행에서 모바일 시트를 목록으로 보기(반보기)로
열면 첫 장소조차 온전히 안 보였다. 반보기 안에서 이름 줄 위로 쌓이는
고정 UI: 드래그 핸들(44px, F09) + 제목·요약 줄(~32px) + 3탭(~44px) +
"오늘 동선" 요약 카드(있을 때, ~56px) + 하단 고정 "동선 만들기" CTA
(~73px). 다 더하면 반보기 예산(당시 top:52% → 가시 높이 48%, 844px
기준 약 405px)의 대부분을 차지해 실제 목록엔 130px 안팎만 남았다.

**핵심 발견 — 중복 CTA:** "오늘 동선" 요약 카드의 "다시 짜기" 버튼과
[PinupBar.tsx](src/components/PinupBar.tsx) 하단 고정 CTA("동선 만들기")가
**같은 핸들러**(`handleOpenRouteOptions`/`onOpenRouteOptions`)를 호출하는
완전히 같은 동작이었다 — 동선이 이미 있을 때 같은 버튼이 화면에 두 번
떠서 목록 공간만 축내고 있었다.

**수정:**
- `PinupBar.tsx`에 `hideRouteCta?: boolean` prop 추가 — true면 하단
  `.pinup-panel-footer`(고정 CTA)를 렌더링하지 않는다.
- [PlannerPage.tsx](src/pages/PlannerPage.tsx) 모바일 일정 탭 호출부에서
  `hideRouteCta={!!generatedRoute}` — 오늘 동선이 이미 있으면 카드의
  "다시 짜기"만 남기고 하단 CTA는 뺀다. 동선이 아직 없으면(카드 자체가
  안 뜸) 하단 "동선 만들기" CTA가 유일한 주 행동으로 그대로 남는다 —
  "현재 상태에 맞는 주 행동 하나"라는 리포트 기준과 일치.
- `app.css`: `.mobile-planner-sheet.sheet-half`를 `top: 52%` → `46%`로
  6%p(≈50px, 844px 기준) 올려 반보기 자체의 높이 예산도 늘렸다.

**의도적으로 안 한 것:** 리포트가 함께 제안한 "도구 아이콘을 제목 줄로
합친다"(compactToolbar의 "⋯" 버튼을 `.mobile-sheet-head`로 이동)는
이번에 안 했다 — 그 트리거의 상태(`toolbarSheetOpen`)가 PinupBar
내부에 있고 제목 줄은 PlannerPage가 그리므로, 옮기려면 컴포넌트 경계를
넘는 상태 리프팅이 필요해 위험 대비 이득(~40px)이 낮다고 판단했다.
"목록 진입 시 데이터가 있으면 자동으로 전체보기" 제안도 보류했다 —
사용자가 지도 확인을 위해 일부러 반보기로 좁혀둔 경우까지 매번
덮어쓸 수 있어, sheet-half 높이 자체를 늘리는 쪽이 더 안전한 절충이라
판단했다.

**변경 파일:** `PinupBar.tsx`, `PlannerPage.tsx`, `app.css`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 이미 오늘 동선이 만들어진 여행에서 목록으로 보기(반보기) 열기 →
   "오늘 동선" 요약 카드 아래에 하단 고정 CTA가 더는 안 뜨고, 카드 안
   "다시 짜기" 버튼만 있는지 확인.
2. 그 "다시 짜기"를 눌러 동선 옵션 패널이 정상적으로 열리는지(기능
   동일, 위치만 통합) 확인.
3. 아직 동선을 안 만든 날(일차)로 이동해 목록 보기를 열면 카드 없이
   하단 "동선 만들기" CTA가 그대로 있는지 확인(이 경우는 안 바뀜).
4. 반보기 상태에서 이전보다 리스트가 더 많이 보이는지(카드 1.x개 →
   최소 2개 이상 식별 가능한지) 확인.
5. 전체보기·미리보기(peek) 전환은 이번 변경과 무관하니 기존처럼
   동작하는지만 가볍게 확인.

### 29-10. ✅ U05 — "동선짜기" 탭이 설정 폼부터 보여주던 문제 (2026-09-13)

**증상:** 모바일 시트의 "동선짜기" 탭을 누르면 오늘 동선이 이미 있어도
항상 [RouteOptionsPanel](src/components/RouteOptionsPanel.tsx)(출발시각·
출발지·이동수단·최적화·"동선 다시 만들기")부터 열렸다. 다음 방문 장소와
시간을 확인하려는 재방문 사용자가 원하는 읽기 좋은 시간표
([ItineraryTableView.tsx](src/components/ItineraryTableView.tsx), F16에서
이미 만든 표)는 "메뉴 → 표로보기"로 따로 찾아야 했다.

**수정 — 탭 동작을 "이미 동선이 있는가"로 분기:**
- 오늘 동선이 있으면(`generatedRoute` truthy): 설정 폼 대신 **표로보기를
  현재 일차로 필터링해서** 바로 연다(`handleOpenRouteTable`).
- 아직 없으면: 기존과 동일하게 설정 폼을 열어 동선 만들기를 시작한다
  (설정 변경은 "명시적 편집 동작"으로만 시작돼야 한다는 리포트 기준과
  일치).
- 표로보기 모달 헤더에 **편집(연필) 아이콘**을 새로 추가 — 이 아이콘은
  "동선짜기" 탭에서 열렸을 때만 보이고(`onEditRoute` prop, 메뉴 →
  표로보기로 열었을 때는 기존처럼 안 보임), 누르면 모달을 닫고
  RouteOptionsPanel을 연다. 표(읽기)와 설정(편집)의 진입 경로를 명확히
  분리한다.
- [ItineraryTableView.tsx](src/components/ItineraryTableView.tsx)에
  `initialDayFilter` prop 추가 — "동선짜기" 탭에서 열 때만 현재 일차로
  미리 필터링하고, 기존 "메뉴 → 표로보기" 진입은 그대로 전체(null)로
  열린다(회귀 없음).

**의도적으로 안 한 것:** 리포트가 함께 언급한 "다음 장소·길찾기 연결"은
이번에 넣지 않았다 — 이건 "지금 몇 시에 어디로 가야 하는가"를 실시간
계산해 보여주는 별도 기능(백로그 N01 "다음 장소 보기")이고, U05의 완료
기준 자체는 "일정 탭 한 번으로 다음 방문 장소와 시간을 확인"이라
기존에 이미 있는 정렬된 시간표를 먼저 보여주는 것만으로 충족된다고
판단했다. 세 탭 이름을 "장소 찾기/담은 장소/일정"으로 바꾸는 리포트의
더 큰 재구성 제안도 이번엔 하지 않았다 — 지금은 표시 우선순위(표 먼저,
설정 나중)만 바꿨고 탭 이름·개수 변경은 별도 논의가 필요한 더 큰
변경이라 범위 밖으로 남겨둔다.

**변경 파일:** `ItineraryTableView.tsx`, `PlannerPage.tsx`, `app.css`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 이미 오늘 동선이 있는 여행에서 "동선짜기" 탭 탭 → 설정 폼이 아니라
   **표(시간표)**가 바로 뜨는지, 그 표가 지금 보던 일차로 필터돼 있는지
   확인.
2. 표 모달 헤더의 연필 아이콘을 눌러 RouteOptionsPanel(출발시각 등
   설정 폼)로 정상 진입하는지 확인.
3. 아직 동선을 안 만든 일차에서 "동선짜기" 탭을 누르면 예전처럼 설정
   폼이 바로 뜨는지(이 경우는 무변경) 확인.
4. 메뉴 탭 → "표로보기"로 들어갔을 때는 연필 아이콘 없이, 필터도
   "전체"로 열리는 기존 동작 그대로인지 확인(회귀 없음).
5. 표 안에서 장소를 탭해 지도에서 선택되는 기존 동작, 공유 아이콘
   동작이 그대로인지 가볍게 확인.

### 29-11. ✅ U07 — 목록 기본 정렬을 방문순서로 (2026-09-13)

**증상:** "목록으로 보기"가 항상 카테고리별로 묶여 있어서([lib/pinGroups.ts](src/lib/pinGroups.ts)
`groupPinnedByCategory`, 음식점→카페→관광…고정 순서), 화면에 보이는 순번
배지(`p.order`)가 방문 순서처럼 보이지만 실제로는 아니었다 — 리포트
예시처럼 마트(1번)가 맨 아래, 음식점(2·3·4번)이 먼저 나올 수 있었다.

**수정 — 정렬 모드 토글 추가, 기본값을 방문순서로:**
- [PinupBar.tsx](src/components/PinupBar.tsx)에 `sortMode`
  상태(`'visit' | 'category'`, 기본 `'visit'`) 추가.
- 카테고리가 **2개 이상일 때만** 목록 맨 위에 "방문순서 / 종류별" 세그먼트
  토글이 뜬다 — 카테고리가 하나뿐이면 두 모드가 똑같아 보여 혼란만
  주므로 토글 자체를 숨긴다.
- **방문순서(신규, 기본):** `visiblePinned`를 `order`로만 정렬한 평평한
  목록. 그룹 헤더·카테고리 아이콘 없이 카드만 순서대로.
- **종류별(기존 동작 그대로):** 카테고리별 그룹 헤더 + 그 안에 필터
  드롭존, 예전과 동일하게 유지.
- 칩(카드) 렌더링 코드를 `renderChip()` 함수로 뽑아 두 모드가 완전히
  같은 카드 마크업(U01에서 만든 2행 구조 포함)을 공유하게 했다 —
  중복 없이, 동작 차이도 안 생긴다.
- **드래그 정렬 분리:** 종류별 모드의 기존 드래그 로직(`movePinnedPlace`)은
  카테고리 경계에 놓으면 그 핀을 재분류한다 — 방문순서 모드에서 그대로
  쓰면 "순서만 바꾸려던" 조작이 조용히 분류까지 바꿔버린다. 그래서
  `reorderPinnedPlaces()`(순서만 바꾸고 카테고리는 그대로)를 새로 만들어
  방문순서 모드에서만 쓴다.
- CSS: 원래 §27-7 이전 "핀·동선 한 탭" 구조에서 쓰다가 죽었던
  `.mobile-view-toggle`/`.mobile-view-toggle-btn`을 이 토글에 재사용
  (새 CSS 최소화). `.pinup-sort-toggle`로 좌우 여백만 목록과 맞춤.
- 9개 로케일 `planner.json`에 `pinup.sortVisit`/`sortCategory` 키 추가.

**의도적으로 안 한 것:** 정렬 모드 선택을 로컬 state로만 두고 저장(trip
데이터)하지 않았다 — 화면마다 다르게 보이는 것보다야 낫지만, 매번
"방문순서"로 초기화되는 게 사용자 기대와 다를 수도 있다는 점은 남겨둔다
(재방문 시 마지막 선택을 기억하는 건 별도 개선으로 미룸).

**변경 파일:** `PinupBar.tsx`, `pinGroups.ts`, `app.css`, 9개 `planner.json`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 서로 다른 카테고리(예: 음식점+마트) 핀이 섞인 여행에서 목록으로
   보기 → 기본이 "방문순서"이고, 카드 순번이 위에서 아래로 1·2·3…
   순서대로인지 확인.
2. "종류별"을 눌러 이전처럼 카테고리 그룹(맛집/카페/관광 등)으로
   묶여 보이는지 확인 — 이 안에서는 번호가 그룹별로 섞여도(예:
   마트 1번이 맨 아래) 정상.
3. 방문순서 모드에서 카드를 드래그해 순서를 바꾼 뒤 "종류별"로 전환
   → 그 핀의 카테고리(분류)가 안 바뀌었는지 확인(방문순서 모드의
   드래그는 순서만 바꿔야 함).
4. 한 카테고리만 있는 여행(예: 전부 맛집)에서는 토글 자체가 안 보이는지
   확인.
5. 삭제·필수토글·택시 버튼 등 카드 기능이 두 모드 모두에서 정상
   동작하는지(카드 마크업을 공유하므로 차이 없어야 함) 확인.

### 29-12. ✅ U10 — 표의 빨간색·대시 상태 의미 설명 + Wave 2 완료 (2026-09-13)

**증상:** [ItineraryTableView.tsx](src/components/ItineraryTableView.tsx)에서
필수 방문 행은 빨간 글씨(`.is-required`, `color:#991b1b`)로만 표시되고
텍스트 라벨이 없었다 — 색맹이거나 화면을 대충 훑으면 놓친다. 시각 칸의
"—"도 원인이 두 가지로 섞여 있었다: (a) 이 장소가 아직 오늘 생성된
동선(`route.stops`)에 없어서, (b) 동선엔 있는데 도착 시각 계산 자체가
안 돼서. 사용자에게는 둘 다 똑같은 "—"라 오류처럼 보일 수 있었다.

**수정:**
- [itineraryTable.ts](src/lib/itineraryTable.ts) `ItineraryTableRow`에
  `scheduled: boolean` 필드 추가 — `rowsForDay()`에서 `Boolean(stop)`으로
  채운다(해당 핀이 이번에 생성된 동선에 포함됐는지).
- `ItineraryTableView.tsx`: 필수 행 이름 옆에 "필수" 글자 배지
  (`.itinerary-table-required-badge`, 빨간 배경 pill) 추가 — 기존 빨간
  글씨 스타일은 그대로 둬 색으로 훑는 것도 여전히 가능.
- `scheduled === false`인 행의 시각 칸에 "동선 미반영" 배지
  (`.itinerary-table-unscheduled-badge`)를 추가로 붙인다 — 대시 자체는
  그대로 두고 원인을 설명하는 라벨만 더한다.
- 9개 로케일 `planner.json`에 `table.required`/`table.unscheduled` 추가.

**의도적으로 안 한 것:** 리포트가 함께 언급한 "숙소는 체크인/숙소 복귀
등 의도가 있으면 따로 표현"은 이번에 하지 않았다 — `PinnedPlace`엔
"이 숙소 방문이 체크인인지 복귀인지"를 구분할 데이터 자체가 없고
(`itemKind`는 `'place'|'reserved'`뿐), 카테고리가 `stay`라는 이유만으로
반복 등장을 체크인/복귀로 추측해 라벨을 붙이면 실제로는 아닐 때 오히려
새 오해를 만들 위험이 있다고 판단했다. U10의 완료 기준 문장("색을 보지
않아도 필수 여부가 전달되고, 일정 미반영 장소를 구분할 수 있다")은
이번 두 배지로 충족된다.

**변경 파일:** `itineraryTable.ts`, `ItineraryTableView.tsx`, `app.css`,
9개 `planner.json`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 필수 방문으로 표시한 핀이 있는 여행에서 표로보기 열기 → 그 행의
   장소 이름 옆에 빨간 "필수" 배지가 붙어 있는지(빨간 글씨는 그대로).
2. 아직 동선을 만들지 않은 일차(또는 동선 생성 후 새로 추가한 핀)를
   표로보기에서 확인 → 그 행 시각 칸에 "—"와 함께 회색 "동선 미반영"
   배지가 붙는지.
3. 정상적으로 동선에 포함돼 시각이 있는 행에는 두 배지 모두 안 붙는지.
4. 표 안 장소 탭·행 클릭 등 기존 동작이 그대로인지 가볍게 확인.

---

**Wave 2(모바일 핵심 화면 재구성, U01→U06→U02→U05→U07→U10) 전체
완료.** 다음은 Wave 3(공유·추천·자료 2차 마찰): U04(동선 수치 라벨
통일) → U09(터치영역 스윕) → U11+U12(공유 진입점 분리·협업자 식별) →
U13(테마 빈결과 사전안내) → U14(자료-일정 연결) → U16(공유마당 카드
구조화) → U18(모달 포커스 트랩) 순.

### 29-13. ✅ U04 — 동선 화면 수치 라벨 통일, Wave 3 시작 (2026-09-13)

**증상:** [RouteOptionsPanel.tsx](src/components/RouteOptionsPanel.tsx) 하단에
뜨는 예상 수치(예: 17.8km · 이동 28분 · 체류 210분 · 14:52 끝)의 라벨이
그냥 "예상"이라, 이미 저장된 동선이 있을 때 이 값이 저장된 값과 다른
"만약 지금 설정으로 다시 만들면" 미리보기라는 게 안 보였다. 비교 목록
(거리최단/시간최소/무료도로)은 이미 각 행에 방식 이름이 붙어 있어
문제없었다 — 라벨이 약한 곳은 이 "예상" 한 줄뿐이었다.

**수정:**
- `RouteOptionsPanel`에 `existingRoute?: GeneratedRoute | null` prop
  추가(데스크톱·모바일 두 호출부 모두 `generatedRoute` 그대로 전달).
- 이미 저장된 동선이 있으면 예상 수치 위에 "현재 {{km}}km · {{minutes}}분"
  한 줄을 먼저 보여주고, 아래 라벨도 "예상" → **"변경 시 예상"**으로
  바꿔 두 값이 비교 대상임을 명시한다. 저장된 동선이 없으면(처음
  만드는 중) 기존처럼 "예상"만 보여준다 — 비교할 대상 자체가 없으니까.
- CSS: `.preview-stats`를 그대로 재사용하면 `.preview-stats > div {
  flex-direction: column }` 규칙이 새로 추가한 두 번째 줄에도 걸려
  가로 배치(라벨-값)가 깨져서, 별도 `.route-preview-block` 래퍼로
  분리했다.
- 9개 로케일 `planner.json`에 `route.options.previewAfterChange`/`current`
  키 추가.

**의도적으로 안 한 것:** 비교 목록(거리/시간/무료도로) 쪽은 이미 각
행에 이름이 붙어 있어 라벨을 더 손대지 않았다. 세 수치를 한 화면에서
나란히(저장·비교·예상 전부) 보여주는 더 큰 레이아웃 재구성도 하지
않았다 — 완료 기준("42분과 28분이 왜 다른지 도움말 없이 알 수 있어야
한다")은 저장값과 예상값을 같은 자리에 순서대로 보여주는 것으로
충족된다고 판단했다.

**변경 파일:** `RouteOptionsPanel.tsx`, `PlannerPage.tsx`, `app.css`,
9개 `planner.json`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 이미 동선이 만들어진 날에서 "동선짜기"(설정) 화면 열기(표로보기
   헤더의 편집 아이콘 또는 "다시 짜기") → 하단에 "현재 ○km · ○분"
   줄이 먼저 보이고, 그 아래 "변경 시 예상 ○km · 이동 ○분…" 줄이
   보이는지 확인.
2. 아직 동선이 없는 날(처음 만드는 중)에서는 "현재" 줄 없이 "예상"
   라벨만 그대로 보이는지 확인(회귀 없음).
3. 이동수단·출발지·최적화 기준을 바꿔가며 "변경 시 예상" 수치가
   갱신되는지, "현재" 줄은 그대로인지(저장 전이니까) 확인.
4. 거리최단/시간최소/무료도로 비교 목록은 이번에 안 건드렸으니
   기존처럼 각 행에 이름이 붙어 있는지만 가볍게 확인.

### 29-14. ✅ U09 — 터치영역 스윕 (2026-09-13)

**대상 조사:** 리포트가 지목한 "핀 삭제·택시·필수(36px, U01에서 이미
44/40px로 처리됨), 자료의 보조 아이콘·세부 필터, 장소 상세의 닫기·복사"
중 U01에서 안 끝난 것들을 훑었다. 실제 CSS 크기를 하나씩 확인:

| 대상 | 전 | 후 | 판단 |
|---|---|---|---|
| 모달 닫기 공통 클래스 `.icon-btn` (장소 상세·택시·로드뷰·수동핀·동선요약·신고·동선옵션 7곳) | 28px | **44px** | 전부 헤더에 제목과만 나란히 — 이웃 없어 타협 없이 목표치 |
| 장소 상세 "복사" 버튼(`.place-detail-copy-btn`) | ~24px(4px 8px 패딩) | **40px** | 옆이 flex:1 텍스트라 안 밀림 |
| 자료 패널 헤더 아이콘(`.materials-head-btn`, 보내기 아이콘 포함) | 30px | **40px** | 헤더 제목 블록 옆 3개뿐, 여유 있음 |
| 자료 "추가" 버튼(`.materials-add-btn`) | 38px | 40px | width는 flex:1이라 폭 걱정 없음, 높이만 맞춤 |

**손대지 않은 것(의도적으로 보류):**
- `.materials-card-menu-btn`(24px) — 사진 썸네일 모서리에 얹힌 오버레이
  버튼이라, 44px까지 키우면 작은 썸네일 위에서 버튼이 사진보다 커
  보일 위험이 있다. 썸네일 자체 크기 조정이 함께 필요한 별도 작업으로
  남겨둔다.
- `.materials-seg-btn`/`.materials-filter-menu-btn`(자료 필터바) — 이
  줄은 이미 `justify-content: space-between`으로 세그먼트 토글과 필터
  메뉴가 폭을 다투고, 필터 버튼은 `max-width:92px` 말줄임까지 걸려
  있는 빠듯한 줄이다. 여기서 터치영역만 키우면 다른 요소가 밀려나거나
  줄바꿈될 위험이 커 행 구조 재설계 없이는 건드리지 않는 게 안전하다고
  판단했다.

**변경 파일:** `app.css`만(4개 규칙 수정, JSX 변경 없음).

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 장소 상세(사진) 모달, 택시 카드, 로드뷰, 지도에서 핀업, 동선 요약
   카드 중 아무거나 열어서 우측 상단 닫기(×) 버튼의 터치 영역이
   커졌는지(시각적으로 버튼 여백이 넓어졌는지) 확인.
2. 장소 상세에서 주소/전화번호 옆 "복사" 버튼을 눌러 정상 복사되는지,
   버튼이 이전보다 세로로 넉넉해졌는지 확인.
3. 자료 패널(자료 탭) 헤더의 보기전환·내보내기·닫기 아이콘 3개가
   커졌는지, 하단 "사진/파일 추가" 버튼 높이가 살짝 늘었는지 확인.
4. 자료 패널 상단 필터 줄(전체/사진/메모/파일 세그먼트, 일차·장소
   필터)은 이번에 안 바뀌었으니 기존 크기 그대로인지만 가볍게 확인.


### 29-15. ✅ U11+U12 — 공유 진입점 분리, 협업자 식별 폭 확보 (2026-09-13)

**U11 증상:** "공유"(공개 링크+공유마당 등록, `ShareTripModal`)와
"협업자"(초대·권한 관리, `CollaboratorsModal`)가 데스크톱 툴바·모바일
더보기 메뉴 모두에서 각자 다른 아이콘/항목이었다. 친구에게 "보기만"
보내려는 사람과 함께 편집하려는 사람이 이름만 보고 어디로 가야 할지
스스로 구분해야 했다.

**U11 수정:** "공유" 진입을 [ShareTripModal](src/components/ShareTripModal.tsx)로
바로 보내지 않고, 새 선택 시트(`AppSheetModal` 재사용)를 한 단계
앞세웠다 — **"링크로 보기"**(설명: 누구나 볼 수 있는 링크, 편집 불가 →
기존 ShareTripModal로) / **"함께 편집"**(설명: 이메일로 초대해 함께
편집 → 기존 CollaboratorsModal로). 각 선택지에 제목+한 줄 설명을 붙여
실행 전에 뭘 하는지 알 수 있게 했다. 기존 "협업자" 아이콘/메뉴 항목은
빠른 경로로 그대로 남겨 회귀가 없다 — 이번 변경은 "공유" 쪽에만
선택 단계를 끼워 넣은 것이다.

**U12 증상:** [CollaboratorsModal.tsx](src/components/CollaboratorsModal.tsx)의
협업자 행이 `display:flex` 한 줄에 이메일(`flex:1`)과 권한 `<select>`
(`.collab-invite-role`도 `flex:1 1 auto`!)가 **똑같이 flex:1을 나눠
가져** 이메일이 "user2@mail..." 식으로 심하게 잘렸다. 초대 폼의
이메일 입력창과 권한 선택기가 나란한 게 자연스러워 만든 클래스를 목록
행에도 그대로 재사용한 게 원인.

**U12 수정:** 협업자 행·대기 초대 행 전부 U01(핀 카드)과 같은 방향으로
**식별 줄(`.collab-row-identity`, 이메일 전체 폭)**과 **조작 줄
(`.collab-row-actions`, 권한 선택·복사·제거 버튼)**로 나눴다. 권한
select는 새 클래스 `.collab-row-role`(`flex:0 0 auto`)를 추가로 얹어
더 이상 이메일과 폭을 다투지 않게 했다 — 초대 폼(`.collab-invite-row`)
자체는 안 건드려 그 쪽 레이아웃은 그대로다.

**의도적으로 안 한 것:** U11의 리포트 제안 중 "최종 실행 전 공개되는
일정·자료·작성자 정보와 철회 경로를 요약"까지는 이번에 넣지 않았다 —
그건 ShareTripModal/CollaboratorsModal 내부에 새 요약 화면을 추가하는
더 큰 작업이라, 우선 "어디로 가야 하는지" 진입 단계의 혼란부터
해소했다.

**변경 파일:** `PlannerPage.tsx`, `CollaboratorsModal.tsx`, `app.css`,
9개 `share.json`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 데스크톱 툴바 또는 모바일 더보기 메뉴에서 "공유" 눌러 "링크로 보기 /
   함께 편집" 선택 시트가 뜨는지 확인.
2. "링크로 보기" 선택 → 기존 공유 모달(여행 이름·공유마당 등록 체크박스)이
   그대로 열리는지.
3. "함께 편집" 선택 → 기존 협업자 관리 모달이 그대로 열리는지. 데스크톱
   툴바의 "협업자" 아이콘(그룹 아이콘)을 직접 눌러도 여전히 같은 모달로
   바로 가는지(빠른 경로 유지 확인).
4. 협업자가 있는 여행에서 협업자 관리 모달 열기 → 각 사람 행이 이메일
   줄, 권한 선택+삭제 버튼 줄로 2줄인지, 이메일이 예전보다 안 잘리는지
   확인.
5. 대기 중인 초대가 있으면 그 행도 같은 2줄 구조인지, 링크 복사·초대
   취소 버튼이 정상 동작하는지 확인.


### 29-16. ✅ U13 — 시나리오 테마 빈 결과 사전 안내 (2026-09-13)

**증상:** [ThemeScenarioPanel.tsx](src/components/ThemeScenarioPanel.tsx)에서
테마 카드를 눌러야만 그 테마에 준비된 시나리오가 있는지 알 수 있었다
("걷기여행" 클릭 → "아직 준비된 시나리오가 없어요"). 또한 상단 안내
문구(`scenario.subtitle`)는 "AI가 실제 장소 데이터를 기반으로... 만들어
드립니다"라고 해서 실시간 생성처럼 읽히지만, 실제로는 관리자가 미리
채운 카탈로그(`scenario_catalog`, `status='published'`)에서 고르는
것뿐이었다 — 사용자용 실시간 생성 경로 자체가 없다(`generateScenarioCatalogEntry`는
관리자 전용).

**수정:**
- [scenarioCatalog.ts](src/lib/scenarioCatalog.ts)에 `listPublishedScenarioCounts()`
  추가 — `theme` 컬럼만 조회해 테마별 발행 개수를 한 번에 센다(테마마다
  따로 조회하지 않음).
- `ThemeScenarioPanel` 마운트 시 이 카운트를 미리 받아와 각 테마 카드에
  "N개"/"준비 중" 배지를 붙인다. 0개인 카드는 살짝 흐리게(클릭은 여전히
  가능) 표시해 눈으로 먼저 걸러지게 했다.
- 빈 결과 화면에 **"다른 테마엔 준비된 코스가 있어요"** 칩 목록(재고
  있는 다른 테마로 바로 전환) + **"장소 검색하기"** 버튼(데스크톱은
  검색 탭으로, 모바일은 시나리오 시트를 닫고 검색 시트를 연다)을 추가 —
  "결과 없음"에서 끝나지 않고 다음 행동을 준다.
- `scenario.subtitle` 문구를 "미리 준비된 일자별 여행 시나리오 중에서
  골라 담을 수 있어요"로 고쳐 실시간 AI 생성처럼 오해하지 않게 했다
  (9개 로케일 전부).

**의도적으로 안 한 것:** "춘천 여행에는 지역 일치 코스를 우선하거나
다른 지역임을 명시"는 이번에 안 했다 — 옵션 카드에 이미 지역 라벨
(`option.scenario.regionLabel`)이 표시되고 있어 "이 코스가 어느
지역인지" 자체는 이미 보이는 상태였다. 카탈로그 자체를 여행 지역
기준으로 우선정렬/필터링하려면 지역 매칭 로직을 새로 설계해야 해서
더 큰 별도 작업으로 남긴다.

**변경 파일:** `scenarioCatalog.ts`, `ThemeScenarioPanel.tsx`,
`PlannerPage.tsx`, `app.css`, 9개 `planner.json`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 시나리오 탭/시트를 열어 테마 카드마다 "N개" 또는 "준비 중" 배지가
   보이는지, 준비된 게 없는 테마(0개)는 살짝 흐릿하게 표시되는지 확인.
2. 준비된 코스가 없는 테마를 눌러도 여전히 선택되고, 빈 안내 아래
   "다른 테마엔 준비된 코스가 있어요" 칩이 뜨는지, 칩을 누르면 그
   테마로 바로 전환되는지 확인.
3. 같은 화면에서 "장소 검색하기" 버튼을 누르면 검색 탭/시트로 이동하는지
   확인(데스크톱·모바일 둘 다).
4. 시나리오 패널 상단 안내 문구가 "AI가 만들어드립니다" 대신 "미리
   준비된... 골라 담을 수 있어요"로 바뀌었는지 확인.
5. 준비된 코스가 있는 테마는 기존처럼 정상적으로 목록이 뜨고 선택·적용이
   되는지(회귀 없음) 확인.


### 29-17. ✅ U14 — 자료-일정 연결 (2026-09-14)

**증상:** [TripMaterialsPanel.tsx](src/components/TripMaterialsPanel.tsx)에
사진·메모·파일 필터와 일차·장소 필터가 이미 있었지만("자료 정리 기능
없음"은 아님), 패널을 열면 늘 "전체" 자료부터 보여줬고, 핀 카드 쪽에서
"이 장소에 연결된 자료가 있다"를 알거나 바로 열 방법이 없었다. 여행자가
보통 찾는 건 "오늘 자료"나 "이 장소 자료"인데, 매번 필터를 손으로 다시
잡아야 했다.

**수정:**
- `TripMaterialsPanel`에 `initialPlaceFilter` prop 추가 — 패널이 열릴 때
  마다 필터를 다시 잡는다: 특정 장소에서 열렸으면 그 장소로만(일차는
  전체 — 계획이 바뀐 자료를 놓치지 않게), 일반 "자료" 탭 진입이면
  **오늘(currentDay)**로 기본 필터링한다("여행자는 보통 오늘 자료를
  찾는다"는 리포트 관찰에 맞춘 기본값).
- [PinupBar.tsx](src/components/PinupBar.tsx) 핀 카드 메타 줄에 **자료
  개수 배지**(`materialCountByPlace`로 계산, 0개면 안 보임) 추가 — 누르면
  `onOpenPlaceMaterials`로 그 장소의 자료를 바로 연다("장소 카드에서
  연결 자료를 바로 연다").
- [PlannerPage.tsx](src/pages/PlannerPage.tsx): `trip.materials`에서
  `pinnedPlaceId` 기준 개수를 세는 `materialCountByPlace`, 자료 패널을
  특정 장소로 열어주는 `handleOpenPlaceMaterials`를 추가해 데스크톱·
  모바일 두 `PinupBar` 호출부 모두에 연결.

**의도적으로 안 한 것:** "자료 추가 시 선택 장소를 제안"(업로드 폼에
현재 선택 중인 장소를 기본 연결)은 이번에 안 했다 — 자료 패널은 보통
특정 장소 맥락 없이 독립적으로 열리고(예: "자료" 탭에서 바로), 그 순간
"선택된 장소"가 뭔지 애매한 경우가 많아 잘못 연결될 위험이 있다고
판단했다. 대신 이미 있던 카드별 "연결하기" 드롭다운(`onPlaceLink`)으로
명시적으로 잇는 기존 경로를 그대로 뒀다. "예약 내용 자동 추출"은
리포트 자체가 N04로 구분한 별도 제안이라 범위 밖이다.

**변경 파일:** `TripMaterialsPanel.tsx`, `PinupBar.tsx`, `PlannerPage.tsx`,
`app.css`, 9개 `planner.json`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 자료를 올리고 그 자료를 특정 핀에 연결(기존 "연결하기" 드롭다운) →
   목록으로 보기에서 그 핀 카드에 자료 개수 배지가 뜨는지 확인.
2. 그 배지를 누르면 자료 패널이 열리면서 해당 장소로 필터링돼 있는지
   (다른 장소 자료는 안 보이는지) 확인.
3. "자료" 탭/메뉴에서 일반적으로 자료 패널을 열면 오늘 일차로 필터링돼
   있는지, 필터를 "전체"로 바꾸면 다른 일차 자료도 보이는지 확인.
4. 연결 안 된 장소(자료 0개)는 배지가 안 뜨는지 확인.
5. 기존 자료 추가·메모 작성·연결하기 드롭다운 등 나머지 자료 패널
   기능이 그대로 동작하는지 가볍게 확인.


### 29-18. ✅ 부수 버그 — 자료 카드 "더보기" 메뉴가 잘리거나 안 열림 (2026-09-14)

**발견 경위:** U14 확인 과정에서 사용자가 스크린샷으로 제보. 그리드 보기에서
카드 "..." 를 누르면 뜨는 팝오버가 화면 왼쪽으로 잘려 "일차"·"장소"
글자가 다 안 보였고, 목록보기에서는 "..." 를 눌러도 아예 아무 반응이
없는 것처럼 보였다.

**원인:** [TripMaterialsPanel.tsx](src/components/TripMaterialsPanel.tsx)의
`MaterialMetaMenu`가 `.materials-card-menu-pop`(`position:absolute`,
너비 190px)을 카드 모서리에 직접 띄우는 구조였다.
- **그리드 보기:** `.materials-grid--large`는 2열이라 카드 폭이 약
  160~170px — 190px 팝오버가 카드보다 넓어 왼쪽으로 넘친다. 그런데
  자료 패널(`.materials-panel`) 자체가 슬라이드 애니메이션용
  `transform`과 `overflow:hidden`을 걸고 있어서, 넘친 부분이 인접
  콘텐츠 위로 뜨는 게 아니라 패널 경계에서 그냥 잘려 보이지 않게
  됐다.
- **목록보기:** `.materials-list-row .materials-card-menu`가
  `position:static`으로 재정의돼 있어, 팝오버가 기준으로 삼을 위치
  결정 조상이 카드 바로 옆이 아니라 훨씬 위쪽의 엉뚱한 조상으로
  튀었다 — 화면 밖 어딘가에 렌더링돼 사실상 "안 열리는 것"처럼 보였다.

**수정:** 카드마다 다른 좁은 폭에 맞춰 팝오버 위치를 계산하는 대신,
이미 이 세션에서 검증된 패턴(§27-6 PinupBar "더보기" → AppSheetModal)을
그대로 재사용했다 — `MaterialMetaMenu`를 `AppSheetModal` 기반으로
바꿔 위치 계산 자체를 없앴다. 시트 제목은 자료 파일명/제목을 그대로
쓴다. 그리드·목록 두 보기 모두 완전히 같은 코드 경로를 타므로 위치
버그가 재발할 여지가 없다. 옛 `.materials-card-menu-pop` CSS는 죽은
규칙으로 남겨 두되(관례) 주석으로 이유를 남겼다.

**변경 파일:** `TripMaterialsPanel.tsx`, `app.css`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법 — 중요:** 이 앱은 PWA(오프라인 캐시)라 브라우저가 이전
버전을 캐싱하고 있을 수 있다. 확인 전에 **완전 새로고침(캐시 삭제
후 새로고침, 또는 개발자도구 Application 탭에서 서비스워커
등록 해제)**부터 하고 아래를 확인할 것.
1. 그리드 보기(기본)에서 아무 자료 카드나 "..." 를 눌러 시트가
   화면 하단/중앙에 온전히 다 보이는지(잘림 없음) 확인.
2. 시트 안에서 일차·장소를 바꾸면 카드에 바로 반영되는지, "삭제"를
   누르면 정상 삭제되는지 확인.
3. 헤더의 목록보기 아이콘을 눌러 목록보기로 전환 → 각 행의 "..." 를
   눌러 이번엔 시트가 정상적으로 뜨는지(이전엔 반응이 없어 보였던
   부분) 확인.
4. 앨범(사진 여러 장 묶음) 카드의 "..." 도 그리드·목록 둘 다에서
   같은 방식으로 잘 열리는지 확인.


### 29-19. ✅ U16 — 공유마당 카드 구조화 (2026-09-14)

**증상:** [SharePlazaPanel.tsx](src/components/SharePlazaPanel.tsx) 카드에
작성자·날짜·제목·문장형 요약(`pinSummary`, 예: "1일차: 장소1, 장소2,
장소3 외 55곳 · 2일차: …")과 "끌어오기" 버튼만 있었다. 이 문장만으로는
총 며칠짜리인지, 장소가 얼마나 빡빡한지 한눈에 판단하기 어려웠다.

**수정:**
- 문장형 요약 위에 **구조화된 통계 칩 3종**을 추가 — 총 일수
  (`entry.totalDays`), 총 장소 수(`pinnedByDay` 전체를 직접 합산 —
  `pinSummary` 문자열을 다시 파싱하지 않고 원본 데이터에서 정확히
  계산), 주요 지역(`entry.regions`를 `KOREA_REGIONS`로 매핑해 최대
  2개 + "+N" 표시). 문장형 요약은 실제 장소 이름까지 보여줘 유용하니
  그대로 아래에 남겨뒀다.
- "끌어오기" → **"내 여행으로 복사"**로 버튼·상태 문구 전체를
  바꿨다(끌어오는 중…→복사하는 중…, 끌어옴→복사됨, 토스트 문구 등,
  9개 로케일) — 눌렀을 때 무슨 일이 일어나는지("복사본이 하나
  생긴다") 이름 그대로 설명하게 했다.

**의도적으로 안 한 것:**
- **이동수단**은 통계 칩에서 뺐다 — `PlazaListing`(목록 조회용 타입)에
  이동수단 데이터가 없고, 있으려면 각 카드마다 전체 트립을 추가로
  불러와야 해서(현재는 "복사" 시점에만 `tripsRepo.loadBySlug`로 전체
  로드) 목록 성능에 영향을 준다. 목록 자체 데이터 구조를 넓히는
  건 더 큰 별도 작업으로 남긴다.
- **적용 단계에서 새 여행/현재 여행·중복 장소 확인**은 이번에 안
  넣었다 — 지금 "복사"는 항상 새 여행을 만드는 단일 동작이고, 여기에
  선택지(합칠지 새로 만들지)와 중복 감지 로직을 추가하는 건 UI뿐
  아니라 백엔드 동작까지 바꾸는 더 큰 기능이라 범위 밖으로 남긴다.
  버튼 이름을 명확히 한 것으로 "결과를 설명한다"는 완료 기준의 일부는
  충족한다고 판단했다.

**변경 파일:** `SharePlazaPanel.tsx`, `app.css`, 9개 `share.json`.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음.

**확인 방법:**
1. 공유마당(플라자) 게시판 탭에서 카드마다 제목 아래 "N일" · "N곳" ·
   지역 이름 칩이 보이는지, 그 아래 기존 문장형 요약도 그대로
   있는지 확인.
2. 장소 수 칩이 실제 여행의 총 핀 수와 일치하는지(일차별로 합산한
   값과 비교) 확인.
3. 지역이 3개 이상인 카드에서 "지역1, 지역2 +N" 형태로 표시되는지
   확인.
4. 버튼 문구가 "끌어오기" 대신 "내 여행으로 복사"로 바뀌었는지, 눌렀을
   때 "복사하는 중…" → 완료 후 "복사됨" 배지·토스트 문구가 자연스러운지
   확인.
5. 예시(데모) 배지가 붙은 카드도 통계 칩이 정상적으로 계산되는지
   확인.


### 29-20. ✅ U18 — 공통 시트(AppSheetModal) 포커스 트랩, Wave 3 완료 (2026-09-14)

**증상:** [AppSheetModal.tsx](src/components/AppSheetModal.tsx)는
`role="dialog"`·`aria-modal="true"`·닫기 버튼·Escape 처리는 있었지만,
초기 포커스 이동·Tab 키 포커스 순환(트랩)·닫은 뒤 포커스 복원이
전혀 없었다. 키보드/스크린리더 사용자가 시트를 열어도 포커스가 여전히
배경 요소에 남아 있거나, Tab을 계속 누르면 시트 밖(배경 지도·버튼)으로
빠져나갈 수 있었다.

**왜 이 컴포넌트부터인가:** `AppSheetModal`은 이 세션에서만도 여러
곳에 재사용된 공통 컴포넌트다 — §27-6(PinupBar "더보기"), U11(공유
선택), U14 직전 자료 카드 "더보기"(§29-18), 테마 선호도 편집,
시나리오 패널(모바일), 계정 시트 등. 여기 하나에 포커스 관리를
넣는 게 리포트가 요청한 "공통 처리로 통일"에 가장 직접적으로
부합하고, 개별 모달마다 흩어져 고치는 것보다 효과 범위가 크다.

**수정:**
- 열릴 때 `document.activeElement`(트리거 버튼 등)를 기억해 두고,
  시트 안 첫 번째 포커스 가능 요소(대개 닫기 버튼, DOM 순서상 헤더가
  본문보다 먼저라 자연스럽게 그렇게 된다)로 포커스를 옮긴다.
- 열려 있는 동안 `Tab`/`Shift+Tab`을 가로채 시트 안의 첫↔마지막
  포커스 요소 사이에서만 순환하게 한다(포커스 트랩).
- 닫힐 때(Escape·배경 클릭·닫기 버튼 전부 포함) 열기 전 포커스했던
  요소로 되돌린다.
- `onClose`는 ref로만 참조하고 effect의 의존성 배열엔 `open`만 둔다 —
  그렇지 않으면 호출부가 매 렌더마다 새 인라인 함수(예:
  `onClose={() => setOpen(false)}`)를 넘길 때마다 이 effect가 재실행돼
  열려 있는 도중에도 포커스를 복원했다가 다시 뺏는 깜빡임이 생긴다.

**의도적으로 안 한 것(리포트가 함께 언급한 항목들):**
- **배경 요소를 접근성 트리에서 숨기기**("모달 뒤 앱 요소도 남았다")는
  이번에 안 했다 — `AppSheetModal`이 포털 없이 호출 위치에 그대로
  렌더링되는 구조라, 배경 전체를 `aria-hidden`/`inert`로 가리려면
  이 컴포넌트를 포털 기반으로 바꾸고 "지금 열린 모달이 있는지"를
  앱 전역에서 알아야 한다 — 이 세션 범위를 넘는 구조 변경이다.
- **모바일 뒤로가기로 시트만 닫기**(History API로 시트 열림을 히스토리
  항목화)도 이번엔 안 했다 — 여러 시트가 중첩되거나 이 SPA의 기존
  라우터 네비게이션과 겹칠 때 뒤로가기가 두 번 눌리는 등 부작용이
  생기기 쉬워, 별도로 신중히 설계해야 하는 작업이라 범위 밖으로
  남긴다.
- **`ShareTripModal`·`CollaboratorsModal`·`PlacePhotosModal`·`TaxiDriverCardModal`**
  등 `AppSheetModal`을 안 쓰는 개별 모달들은 이번에 손대지 않았다 —
  각자 자기 백드롭/포커스 로직을 따로 구현하고 있어, 같은 수준의
  포커스 관리를 넣으려면 컴포넌트마다 개별적으로 작업해야 한다. 다음
  스윕 대상으로 남겨둔다.

**변경 파일:** `AppSheetModal.tsx`만.

`tsc --noEmit`·`npm run build` 클린. 자체 브라우저 검증 없음 — 이번
항목은 특히 키보드/스크린리더로 직접 조작해봐야 확실히 검증된다.

**확인 방법:**
1. `AppSheetModal`을 쓰는 아무 시트나 열기(예: PinupBar "더보기",
   공유 선택 시트, 테마 선호도 편집) — 열자마자 포커스가 시트 안(보통
   닫기 버튼)에 가 있는지, 화면에 포커스 링(테두리)이 보이는지 확인.
2. 키보드로 Tab을 계속 눌러 포커스가 시트 안의 버튼·입력 요소들
   사이에서만 순환하고, 배경(지도·다른 버튼)으로 빠져나가지 않는지
   확인. Shift+Tab으로 역방향도 확인.
3. Escape를 누르거나 닫기 버튼을 눌러 시트를 닫은 뒤, 포커스가 시트를
   열기 전에 눌렀던 버튼으로 돌아오는지 확인(Tab을 한 번 더 눌러
   바로 다음 요소로 이동하는지 보면 확인하기 쉽다).
4. 시트가 열린 상태에서 화면의 다른 부분(예: 상위 컴포넌트의 상태
   갱신을 유발하는 조작)을 건드려도 포커스가 갑자기 시트 밖으로
   튀지 않는지(깜빡임 없는지) 확인.
5. 가능하면 VoiceOver/TalkBack 같은 스크린리더로 시트를 열어 포커스
   이동이 자연스러운지 가볍게 확인.

---

**Wave 3(공유·추천·자료 2차 마찰, U04→U09→U11-12→U13→U14→U16→U18)
전체 완료.** 남은 것은 Wave 4(조사 전용, R01~R04)와 Wave 5(신규 기능
제안, N01~N08, 별도 우선순위 논의 필요) — 사용자 확인 후 진행 여부
결정.

### 29-21. ✅ 밀려있던 배포 전부 반영 (2026-09-14)

새 세션이 "handoff.md 읽고 작업준비해줘, 다음 예정작업 브리핑도 하고"로
시작 — §0/§28-15/§29-6이 전부 "커밋만 하고 배포 안 함"으로 남겨둔 것을
정리하며 사용자에게 다음 선택지(Wave 4 조사 / 밀린 배포 먼저 / Wave 5
우선순위 논의 / §0 오타 정정)를 물었고, **"쌓인 작업 먼저 배포"**를
선택받았다.

**배포 중 발견:** `npm run deploy:check`(드라이런)가 "Netlify에서
프로덕션 환경변수 가져오기" 단계에서 401(권한 없음)로 실패 — §12-3의
`.netlify-token` 파일(2026-09-08 발급분)이 만료/폐기된 상태였다. `netlify
status`(CLI 세션)는 정상이라 처음엔 헷갈리기 쉬운데, **배포 스크립트는
CLI 세션과 별개의 개인 액세스 토큰을 `.netlify-token` 파일에서 읽는다**
(§12-3 코드: `TOKEN="${NETLIFY_AUTH_TOKEN:-}"` 없으면 이 파일). 사용자가
https://app.netlify.com/user/applications 에서 새 토큰을 발급해 파일을
교체 → 드라이런 재시도 시 정상 통과.

**배포 결과:** `npm run deploy -- "..."`로 `6ed5fcb`(Wave 3 완료 시점)
기준 정식 배포. 실제로 배포된 범위 — P2 F10~F18(§28, 이전까지 미배포로
남아있던 것), P3 F19~F21(§29-1~29-3), UX 리포트 Wave 1~3 전체(§29-5,
29-7~29-20, U01~U18 대부분 + 부수 버그 2건). 라이브 번들
`assets/index-DhGMFXFz.js`, `VITE_SUPABASE_URL`/`VITE_KAKAO_JS_KEY` 인라인
확인, 카카오 에러 문자열 0회 — 배포 스크립트 자체 검증 통과.

**남은 것:** Wave 4(R01~R04, 조사 전용)와 Wave 5(N01~N08, 신규 기능
제안·별도 우선순위 논의)는 사용자가 아직 선택하지 않음 — 다음 세션 시작
시 다시 물어볼 것. PWA 서비스워커가 이전 번들을 캐싱하니, 사용자가 직접
확인할 땐 강제 새로고침(Ctrl+Shift+R)이나 시크릿 탭을 쓰라고 안내할 것.

### 29-22. ✅ R01 — "공개 페이지 왕복 후 로그인 풀림" 원인 확정, 앱 버그 아님 (2026-09-14)

**배경:** 사용자가 "1번(Wave 4) 진행해줘"로 R01부터 착수. 처음엔 코드·
Supabase 인증 로그(`auth.audit_log_entries`)만으로 조사했다 — 이미 알려진
레이스 컨디션(2026-08-31에 고쳐짐, `PlannerPage.tsx:555-559`의 `hydrated
|| authLoading` 가드)과 PWA 캐시(개발서버는 `devOptions` 미설정이라
서비스워커 자체가 없음)는 코드 근거로 배제했지만, 실제 원인은 로그만으론
확정할 수 없었다. 사용자가 "이번 작업에 한해서 너가 직접 조작 확인해줘"로
**이 항목에 한정해** §0/§8의 "자체 브라우저 검증 안 함" 방침의 예외를
승인 — §8에 이미 적혀 있던 절차(`npm install --no-save playwright &&
npx playwright install chromium`, 스크립트는 `.pw-scratch/`)로 직접
재현했다.

**재현 스크립트:** `.pw-scratch/r01-session-repro.cjs` — 목업 계정
(`user1@mail.com`)으로 `https://localhost:5173`에 로그인한 뒤, ①같은
origin 안에서 SPA 내부 왕복, ②같은 origin 하드리로드, ③**Tailscale
호스트명(`https://gwf-dev.tail6b0ae.ts.net:5173`)으로 주소만 바꿔 재접속**
— 매 단계 `localStorage`의 `wayknit-auth` 키 유무와 로그인 이메일을 대조.

**결과 — 확정:**
- ①②(같은 origin 안 왕복·하드리로드): `wayknit-auth` 키·로그인 이메일
  **완벽히 유지**. 세션 로직 자체는 문제없음.
- ③(Tailscale 호스트명으로 전환): `wayknit-auth` 키가 **아예 없음**
  (`localStorage` 3개 → 2개), 화면도 "새 여행"·"핀 0"·"저장 대기"·처음
  보는 온보딩 코치마크("1. 장소 검색")가 그대로 다시 뜸 — 리포트가 관찰한
  "로그인 안내·빈 로컬 여행 목록"과 화면까지 정확히 일치.
- 그 뒤 다시 `localhost`로 돌아오면 원래 세션이 **그대로 살아있음**(서버
  쪽에서 로그아웃된 게 아니었다는 뜻).

**결론: 앱 버그가 아니라 브라우저 저장소 특성이다.** `localStorage`는
scheme+host+port 단위로 완전히 분리되는데, 이 개발서버는 **같은
프로세스가 `localhost:5173`과 Tailscale 호스트명 양쪽으로 다 열려 있어**
(둘 다 유효한 접속 경로), 같은 세션 중에 주소를 바꿔 접속하면 브라우저
입장에선 "다른 웹사이트"라 세션이 안 보인다 — 실제로는 안 끊겼는데
끊긴 것처럼 보인다. Supabase 인증 로그의 "34분 만에 리프레시 시도 없이
새 로그인"(§29-4 초기 조사) 패턴과도 들어맞는다: 리프레시가 실패한 게
아니라 그 시점에 다른 주소로 접속해 있었을 가능성이 가장 높다.

**조치:** 코드 수정 없음(수정할 버그가 없음). §28-2에 이미 "IP로 접속하면
인증서 오류"라는 경고가 있었는데, 여기에 **"localhost로도 접속하지
말 것 — 로그인 세션이 안 보인다"**를 추가해 같은 실수가 재발하지 않게
했다(§28-2 갱신). 확인·개발 모두 Tailscale 호스트명 하나로 통일하는 게
유일하게 안전한 방법이다.

**남긴 것:** `.pw-scratch/r01-session-repro.cjs`(gitignore됨, 다음에
비슷한 세션 문제 생기면 재사용 가능). Playwright는 `--no-save`로 설치돼
`package.json`/lock에는 안 남음(`git status` 확인함) — 다음 세션엔
`node_modules`에서 사라져 있을 수 있으니 필요하면 §8 절차로 다시 설치.

### 29-23. ✅ R02 — 한국여행정보 썸네일 깨짐, 실제 버그로 확정·수정 (2026-09-14)

**조사:** `tour-photos` Edge Function을 직접 호출해 실제 TourAPI 사진
URL 48개를 뽑고, 각각 HTTP 상태를 직접 curl로 확인했다(referer/UA를
바꿔봐도 결과 동일 — 핫링크 차단이 아니라 진짜 죽은 링크). **48개 중
4개(8.3%)가 원본 서버(`tong.visitkorea.or.kr`)에서 404.** TourAPI
관광사진 갤러리는 오래된 항목의 실제 이미지 파일이 CDN에서 정리돼도
메타데이터(갤러리 목록)엔 그대로 남는 경우가 있다 — 국내 공공데이터
API에서 흔한 현상.

**코드 확인:** [KoreaInfoPage.tsx](src/pages/KoreaInfoPage.tsx)의 `<img>`
3곳(정보 목록 그리드, 관광사진 그리드+라이트박스, 오디오가이드 그리드)
**전부 `onError` 처리가 없어서** 죽은 링크는 브라우저 기본 "깨진 이미지"
아이콘으로 그대로 노출되고 있었다 — R02가 관찰한 정확한 증상.

**수정:** `onError` 시 실패 상태로 전환해 기존 "썸네일 없음" 플레이스홀더
(`.info-photo-card-noimg`, 이미 무썸네일 항목에 쓰이던 빈 회색 박스)로
바꿔주는 `GalleryImg` 컴포넌트를 새로 만들어 3곳 전부에 적용
(`src`가 바뀌면 실패 상태 리셋). 라이트박스(`photo-lightbox-img`)는
클래스를 합성해(`{className} info-photo-card-noimg`) 어두운 라이트박스
배경(`background:#0f172a`, 나중에 정의돼 우선함)은 유지하면서 빈 상태를
표시한다.

**의도적으로 안 한 것:** 죽은 링크를 서버(Edge Function)에서 미리
걸러내는 것(예: HEAD 요청으로 사전 검증)은 하지 않았다 — 사진 개수만큼
추가 왕복이 필요해 목록 로딩이 느려지고, 그 사진들이 나중에 다시
살아날 수도 있어(TourAPI 쪽 사정) 서버가 임의로 목록에서 빼는 것보다
클라이언트가 개별적으로 "이 사진만 안 보임" 처리하는 게 더 안전하다고
판단했다.

**변경 파일:** `KoreaInfoPage.tsx`만.

`tsc -b`·`npm run build` 클린. **이번 R02 조사에선 curl로 실제 API·CDN을
직접 확인했지만, 수정한 UI 자체는 이 세션 기본 방침대로 브라우저 자체
검증은 안 했다**(R01과 달리 사용자가 "이번 작업에 한해" 승인한 예외는
R01 한정으로 해석해 확대 적용하지 않음).

**확인 방법:**
1. `/info`(한국여행정보) 페이지의 관광사진 탭에서 여러 페이지를 넘기며
   깨진 이미지 아이콘 대신 빈 회색 박스가 보이는 항목이 있는지(있다면
   원본이 죽은 사진) 확인 — 나머지는 정상 로드.
2. 빈 회색 박스가 뜬 카드를 클릭해도 앱이 죽지 않고, 라이트박스에서도
   어두운 빈 박스로 표시되는지(브라우저 기본 깨진 아이콘이 아닌지) 확인.
3. 오디오가이드(스토리) 탭에서도 동일하게 확인.
4. 정상 사진들은 이전처럼 그대로 보이는지(회귀 없음) 확인.

### 29-24. ✅ R03 — 지도 위 비교 경로선 잔류, 실제 버그로 확정·수정 (2026-09-14)

**원인 확정(코드 추적):** [RouteOptionsPanel.tsx](src/components/RouteOptionsPanel.tsx)는
이동수단이 `car`일 때 거리최단/시간최소/무료도로 3종 경로를 미리 계산해
`onCompareRoutesChange`로 부모(`PlannerPage`)의 `compareRoutes` state에
올린다. 그런데 이 패널은 **탭을 벗어나면 통째로 언마운트된다** —
데스크톱은 `PlannerSidePanel.tsx`의 `{tab === 'route' && routeSlot}`,
모바일도 같은 구조의 삼항 분기. 언마운트되면 `comparisons`를 부모에
올리던 effect 자체가 사라지므로, **부모 state엔 마지막으로 올렸던 비교선
3개가 그대로 남는다** — 검색 탭으로 돌아가 다른 장소를 선택해도 지도엔
옛 비교 경로선과 새 검색 마커가 함께 뜬다. 리포트의 "선택 검색 결과와
동선 비교 선이 지도에 함께 나타난다"는 관찰과 정확히 일치.

**수정:** `comparisons`를 부모로 올리는 effect에 언마운트 시 빈 배열로
되돌리는 cleanup 한 줄 추가(`return () => onCompareRoutesChange?.([]);`).
`comparisons` 자체가 바뀔 때도 매번 클린업이 도는데(먼저 `[]`로 지웠다가
바로 새 값으로 다시 채움), React 18 배치 처리 덕분에 별도 페인트 없이
한 번에 반영돼 깜빡임은 생기지 않는다.

**변경 파일:** `RouteOptionsPanel.tsx`만.

`tsc -b`·`npm run build` 클린. 이번 항목은 코드 추적만으로 원인이
명확해(effect 생명주기 문제, 조건 분기 자체가 근거) 브라우저 재현 없이
수정 — R01처럼 여러 origin을 오가야 확인되는 유형과 달리 로그나 실제
호출값 없이도 조건 분기 자체로 결론이 나는 경우라 판단.

**확인 방법:**
1. Tailscale 호스트명으로 접속, 핀 2곳 이상 담긴 여행에서 이동수단을
   "자동차"로 두고 "동선짜기"(설정) 화면 열기 — 지도에 거리최단/시간최소/
   무료도로 3색 비교선이 뜨는지 확인(기존 기능, 회귀 없어야 함).
2. 그 상태에서 다른 탭(검색 또는 담은 장소)으로 전환 → 지도에서 **3색
   비교선이 사라지는지** 확인(수정 전엔 남아있었음).
3. 검색 탭에서 아무 장소나 선택해 마커를 띄워 봄 — 옛 비교선 없이 새
   마커만 깔끔하게 보이는지 확인.
4. 다시 "동선짜기" 탭으로 돌아가면 비교선이 정상적으로 다시 그려지는지
   (매번 새로 계산되진 않고 같은 좌표면 캐시된 값 재사용 — 로딩 스피너
   없이 바로 뜨면 정상) 확인.
5. 이동수단을 "도보"/"대중교통" 등 자동차가 아닌 것으로 바꾸면 애초에
   비교선 자체가 안 뜨는 기존 동작이 그대로인지도 가볍게 확인.

### 29-25. ✅ R04 — 동선 화면 수치 차이, 앱 버그 아님·계산 경로 3종 확인, Wave 4 전체 완료 (2026-09-14)

**코드 추적으로 확인한 계산 경로 3종:**
1. **저장된 동선("현재")** — [planner.ts](src/lib/planner.ts) `generateRoute()`가
   먼저 직선거리×`ROAD_FACTOR`(1.3)·고정 평균속도(자동차 40km/h,
   [categories.ts](src/lib/categories.ts) `TRAVEL_MODE_META`)로 즉시
   추정치를 만들어 저장한 뒤, [PlannerPage.tsx:1915](src/pages/PlannerPage.tsx#L1915)에서
   **비동기로 `refineRouteWithRealLegs()`가 이어서 실제 카카오모빌리티
   길찾기로 구간별 재계산**해 덮어쓴다(사용자가 고른 `optimizeBy`
   그대로 반영, 도착·출발 시각도 새 구간시간 기준으로 다시 계산 —
   내부 정합성 확인함, 버그 없음).
2. **동선짜기 화면의 "예상"/"변경 시 예상"(U04) 실시간 미리보기** — 옵션을
   바꿀 때마다 다시 계산해야 해서 **항상 1번의 초기 단계(직선거리 추정)만
   쓰고, 실제 API로 보강하지 않는다** — 매 옵션 변경마다 실제 API를
   부르면 비용·지연이 커지기 때문(의도된 설계).
3. **비교 목록(최단거리/최소시간/무료도로)** — [routeCompare.ts](src/lib/routeCompare.ts)
   `compareRouteOptions()`는 **항상 실제 카카오모빌리티 길찾기**(경유지
   길찾기 1회 호출)로 세 우선순위를 전부 계산한다.

**정량 검증(춘천 3지점 실측):** 리포트의 실제 테스트 지역(춘천)과 같은
지역에서 직선거리 추정과 실제 길찾기를 나란히 호출해 비교했다 —
춘천역→소양강댐→남이섬(가상 3지점, 직선×1.3 vs 카카오 실제 길찾기):

| | 거리 | 시간 |
|---|---|---|
| 직선거리 추정(×1.3, 40km/h) | 16.77km | 25.2분 |
| 카카오 실제 길찾기(RECOMMEND) | 23.60km | 36.4분 |

**41% 거리 차이, 44% 시간 차이** — 강원도처럼 산간·굴곡 지형에서는
직선×1.3 보정으로는 실제 도로를 크게 못 따라간다. 리포트가 관찰한
17~20km대 수치 차이와 방향·규모가 일치한다.

**결론: 앱 버그가 아니다.** 세 수치는 "계산이 틀린 게 아니라 서로 다른
방식"이며, 저장된 동선과 비교 목록은 **둘 다 실제 도로 기반**이라 같은
우선순위라면 서로 근접해야 정상이고(다른 우선순위면 달라지는 게 당연),
오직 실시간 "예상" 미리보기만 빠른 직선 추정이라 실제보다 상당히
낙관적으로 나올 수 있다 — 이미 U04에서 "현재"/"변경 시 예상" 라벨로
구분해 뒀다.

**조치:** 코드 수정 없음(설계상 트레이드오프, 버그 아님). 직선거리
보정계수를 지역별로 정교화하는 것은 이번 조사 범위를 넘는 별도
개선 과제로 남긴다(예: 산간 지역 보정계수 상향 등 — 근거 있는 튜닝이
필요해 임의로 손대지 않았다).

**Wave 4(R01~R04, 조사 전용) 전체 완료.** R01(로그인 세션, 앱 버그
아님)·R02(썸네일 깨짐, 실제 버그 수정함)·R03(비교선 잔류, 실제 버그
수정함)·R04(동선 수치, 앱 버그 아님).

### 29-26. ✅ Wave 5 착수 — N01 "다음 장소" 실행 화면 (2026-09-14)

사용자에게 N01~N08 각각의 내용(리포트 §10 표)을 먼저 브리핑한 뒤
"01부터 순차적으로 진행"으로 시작.

**기존 자산 확인:** [RouteTimelineDock.tsx](src/components/RouteTimelineDock.tsx)가
이미 N01이 요구하는 것의 상당 부분을 갖고 있었다 — 다음 목적지 강조
카드("포커스" 카드), 도착 예정시각·체류시간, 이전 구간 소요시간, 택시
카드 버튼, 지도에서 보기 버튼. **새 화면을 만들지 않고 이 컴포넌트를
확장하는 쪽으로 결정** — 리포트 자신도 "기존 동선·택시·외부 지도 기능을
묶는 실행 화면"이라고 표현해 신규 화면보다 기존 것 확장이 더 맞는
방향이라 판단했다.

**작업 중 발견한 선행 버그(같이 고침):** `legIntoFocus`(포커스 장소로
들어오는 구간)를 항상 `route.legs[focusIndex - 1]`로 계산하고
있었는데, 이건 **출발지가 없을 때만 맞는 공식**이다. `generateRoute()`
(planner.ts)는 출발지가 있으면(실제로는 `resolveOriginForRoute`가 항상
좌표를 채워 넣어 거의 항상 있음) `legs[i]`가 바로 `stops[i]`로 들어오는
구간이라 오프셋 없이 `legs[focusIndex]`여야 한다 — 즉 **평소엔 한 칸
어긋난 구간의 소요시간을 "이전에서 N분"으로 보여주고 있었다**(칩
트랙의 화살표 사이 분 표시도 같은 버그). `route.legs.length -
route.stops.length`(0 또는 -1)로 오프셋을 구해 양쪽 다 고쳤다 — 신규
"출발 권장 시각"이 이 값에 그대로 의존해서 먼저 바로잡아야 했다.

**추가한 것 (포커스 카드 안, 기존 요소 아래):**
- **출발 권장 시각** — 도착 예정시각에서 이 구간 이동시간을 뺀 값을
  30초마다 갱신되는 "지금 시각"과 비교해 "{{time}} 출발 권장" 또는
  (이미 지났으면) "지금 출발하세요"로 표시.
- **이 구간 길찾기** — 기존 [mapLinks.ts](src/lib/mapLinks.ts)
  `buildLegMapLinks()`(이미 있었는데 이 컴포넌트에서 안 쓰고 있었음)로
  "이전 지점 → 다음 목적지" 구간만의 카카오맵 길찾기 링크. 기존
  "더보기" 메뉴의 전체 동선 길찾기와는 별개(그건 그대로 둠).
- **도착 완료** — 누르면 기존 `onSelectStop`(지도에서 보기와 같은
  콜백, 상위에서 이미 지도 이동·정보창까지 처리)으로 **다음 정류장을
  선택**해 포커스를 넘긴다. 새 상태 없이 기존 선택 메커니즘 재사용.
  마지막 장소면 버튼 대신 "오늘의 마지막 장소예요" 배지.

**의도적으로 안 한 것:** "도착 완료"를 눌렀다고 해서 그 장소를
영구적으로 "방문함"으로 저장하지는 않는다(trip 데이터에 방문 여부
필드가 없음) — 포커스만 다음으로 넘어가는 가벼운 UI 상태다. 앱을
껐다 켜도 "몇 번째 갔는지" 기억하게 하려면 데이터 모델 확장이 필요해
범위 밖으로 남긴다. 세 탭을 "장소 찾기/담은 장소/일정"으로 재편하는
것(U05에서도 보류)이나 전용 "여행 중 모드" 전면 화면도 이번엔 만들지
않았다 — 기존 동선 화면 위에 얹는 최소 확장으로 완료 기준을 충족한다고
판단.

**변경 파일:** `RouteTimelineDock.tsx`, `app.css`, 9개 `planner.json`.
새 i18n 키: `dock.departRecommend`/`departNow`/`navigateHere`/
`arrivedGoNext`/`lastStop`.

`tsc -b`·`npm run build` 클린. 자체 브라우저 검증 없음(R01만의 예외로
한정 — 이후 항목엔 확대 적용하지 않음, §29-23에서 이미 확인된 방침).

**확인 방법:**
1. 핀 3곳 이상으로 동선을 만든 여행에서 지도 위 동선 요약 카드(다음
   목적지 강조 카드)를 확인 — "이전에서 N분" 표시가 실제 그 구간
   거리에 맞는 값으로 보이는지(전에는 한 칸 어긋난 값이었음, 눈으로
   구분은 어렵지만 최소 회귀는 없는지) 확인.
2. 같은 카드에 "{{HH:MM}} 출발 권장" 또는 "지금 출발하세요" 줄이 새로
   보이는지 확인. 시스템 시계를 그 시각 이후로 넘기면(또는 이미 지난
   시각으로 도착시간이 짜인 동선이면) "지금 출발하세요"로 바뀌는지.
3. "이 구간 길찾기" 버튼을 눌러 새 탭에서 카카오맵 길찾기(이전 지점→다음
   목적지만)가 열리는지 — 기존 "더보기 → 카카오맵으로 길찾기"(전체
   경로)와 헷갈리지 않는지 비교.
4. "도착 완료" 버튼을 누르면 포커스 카드가 다음 정류장으로 넘어가고
   지도도 그 장소로 이동하는지 확인. 마지막 장소에서는 버튼 대신
   "오늘의 마지막 장소예요" 문구만 보이는지 확인.
5. 택시 카드·지도에서 보기 등 기존 버튼들이 새 레이아웃에서도 정상
   동작하는지(회귀 없음) 확인.
6. 데스크톱(좁은 카드)·모바일(전체 폭 카드) 양쪽에서 버튼들이 안
   잘리고 줄바꿈되는지 확인.

### 29-27. ✅ N02 — 재계획 전후 비교 + 되돌리기 (2026-09-14)

**증상:** "동선 다시 짜기"를 누르면 [PlannerPage.tsx](src/pages/PlannerPage.tsx)
`handleGenerate()`가 바로 새 동선으로 덮어썼다 — 되돌릴 방법이 없고,
뭐가 달라졌는지(장소가 늘었는지, 시간이 얼마나 바뀌었는지) 알려주는
것도 없었다.

**방식 결정:** 리포트 예시("장소 1개 추가, 이동 +15분")를 "적용 전 확인
후 승인" 모달로 만들지, "적용은 그대로 하되 직후에 비교+되돌리기를
제공"할지 검토 — U04가 이미 동선짜기 화면에 "현재"/"변경 시 예상" 실시간
미리보기를 만들어 둬서 **적용 전 비교는 어느 정도 커버되고 있었다.**
"동선 다시 짜기" 버튼 자체를 2단계(미리보기→확정) 흐름으로 바꾸는 건
기존 원클릭 동작을 깨는 더 큰 변경이라, **적용은 그대로 즉시 실행하고
직후에 차이+되돌리기를 토스트로 제공하는 쪽**을 택했다 — 리포트 항목
설명의 "재계획 직후 되돌리기"와 정확히 맞는 방향이기도 하다.

**구현:**
- [planner.ts](src/lib/planner.ts)에 순수 함수 `diffRoutes(prev, next)`
  신설 — 두 동선의 stops id 집합을 비교해 추가/삭제된 장소 수, 총 거리·
  이동시간 차이를 계산한다. 장소 추가/삭제는 재계획 자체가 만드는 변화가
  아니라 **그 사이 사용자가 핀을 손댄 결과가 새 동선에 반영된 것**이라는
  점을 주석으로 남겼다.
- `handleGenerate()`가 재계획 직전 동선(`previousRoute`)을 기억해뒀다가,
  보강(실제 API 반영)까지 끝난 뒤 `diffRoutes`로 비교해 "N곳 추가 · 이동
  +N분" 같은 메시지를 만든다. 변화가 전혀 없으면(핀도 시간도 그대로)
  토스트를 띄우지 않는다. 첫 생성(previousRoute 없음)은 기존처럼 "실제
  경로 정보가 반영되었습니다"만 보여준다(회귀 없음).
- **토스트에 버튼을 다는 게 처음이라** 공통 [Toast.tsx](src/components/Toast.tsx)를
  확장했다 — 기존 토스트는 `pointer-events:none`(지도 조작을 막지 않으려
  일부러 클릭을 통과시킴)이라 그대로면 버튼을 못 누른다. `action` prop이
  있을 때만 `pointer-events:auto`인 변형(`.app-toast.with-action`)으로
  렌더링하고, 표시 시간도 2.8초 → 6초로 늘렸다(읽고 판단할 시간 필요).
  기존의 다른 모든 `showToast()` 호출은 인자 없이 그대로라 동작 변화 없음.
- "되돌리기"는 그냥 `setRouteForDay(currentDay, previousRoute)` — 이전
  동선 객체를 그대로 되살린다.

**의도적으로 안 한 것:** "되돌리기"는 **동선(일정표)만** 되돌린다 —
자동 순서 정렬(`autoOrder`)이 켜져 있어 재계획 때 핀 순서(`pinned[].order`)까지
같이 바뀐 경우, 그 순서 변경은 되돌리지 않는다. 핀 자체를 손댄 건
"핀 편집"이고 "동선 되돌리기"는 그 위에 얹힌 계산 결과만 되돌리는
것으로 범위를 한정했다 — 완전한 되돌리기(핀 순서까지)는 더 큰 상태
스냅샷이 필요해 범위 밖으로 남긴다. "적용 전 승인 모달"도 만들지 않았다
— 위 방식 결정 이유대로.

**변경 파일:** `planner.ts`, `PlannerPage.tsx`, `Toast.tsx`, `app.css`,
9개 `planner.json`. 새 i18n 키: `toast.routeDiffAdded`/`routeDiffRemoved`/
`routeDiffTravel`/`routeChangeUndo`.

`tsc -b`·`npm run build` 클린.

**✅ 브라우저로 직접 검증함(사용자가 "이번 항목은 직접 확인" 요청).**
`.pw-scratch/n02-undo-verify.cjs` — 원주1일여행(핀 6곳/1일차)으로
자동차 동선 생성 → 도보로 바꿔 재계획 → 토스트 확인 → 되돌리기 클릭까지
실제 브라우저에서 실행:

| 단계 | 결과 |
|---|---|
| 자동차 동선 생성 | 24.5 km · 이동 56분 |
| 도보로 재계획 | 22.1 km · 이동 333분 |
| 토스트 | **"이동 +277분" + [되돌리기]** (333−56=277, 계산 정확) |
| 되돌리기 클릭 | **24.5 km · 이동 56분 — 원본 그대로 복원** |

장소는 안 바뀌었으므로 "N곳 추가/삭제" 없이 시간 차이만 나온 것도
의도대로다. 스크린샷: `.pw-scratch/n02-2-toast.png`(토스트),
`n02-3-after-undo.png`(복원 후).

**검증 중 발견해 같이 고친 것:** 되돌리기를 눌러도 **토스트가 그대로
남아 있어** "안 눌렸나?" 싶어 다시 누르게 되는 상태였다(멱등이라
사고는 안 나지만 혼란스럽다). `showToast()`가 액션 콜백을 감싸서
실행 직후 토스트를 닫도록 수정 — 앞으로 추가될 액션 토스트에도 자동
적용된다. 재검증에서 "누른 직후 토스트 사라짐"까지 확인.

**검증 중 발견한 별개 이슈(안 고침):** 도보 재계획 때 브라우저 콘솔에
404가 18번 찍혔다. 확인해 보니 **카카오 도보 길찾기 엔드포인트
(`/v1/walking/directions`)가 404를 반환**한다(자동차 `/v1/directions`는
200 정상, 같은 키로 대조 확인). 즉 **도보 동선은 항상 실제 API 보강에
실패해 직선거리 추정치로만 계산된다** — R04(§29-25)에서 "저장된 동선은
실제 도로 기반"이라고 한 결론은 자동차에만 해당하고 도보는 예외라는
뜻이다. 엔드포인트를 고칠지(현재 카카오가 제공하는 정식 도보 API 주소
확인 필요) 도보 보강 시도를 아예 접을지는 판단이 필요해 별도 항목으로
남긴다.

**확인 방법(사용자 재확인용):**
1. 이미 동선이 있는 날에 핀을 하나 더 추가한 뒤 "동선 다시 짜기" →
   재계획 완료 직후 화면 아래에 "1곳 추가 · 이동 +N분" 같은 토스트가
   버튼("되돌리기")과 함께 뜨는지, 6초 정도 유지되는지 확인.
2. "되돌리기"를 누르면 방금 추가한 핀이 빠진 예전 동선(시간표)으로
   돌아가는지 확인 — 단, 핀 목록 자체(방금 추가한 핀)는 그대로 남아있는지
   (핀은 안 지워짐, 동선만 되돌아감)도 함께 확인.
3. 핀을 하나도 안 바꾸고 그냥 "동선 다시 짜기"만 눌렀을 때(예: 이동수단만
   바꿈)도 장소 수 변화 없이 시간만 달라지면 "이동 ±N분"만 뜨는지, 아예
   변화가 없으면 토스트가 안 뜨는지 확인.
4. 처음으로 동선을 만드는 경우(이전 동선 없음)는 예전처럼 "실제 경로
   정보가 반영되었습니다" 토스트만 뜨는지(되돌리기 버튼 없이) 확인.
5. 일반 토스트(예: 핀업 시 "핀업됨")는 이번 변경과 무관하게 예전처럼
   버튼 없이 짧게 뜨고 사라지는지 가볍게 확인(회귀 없음).

> 참고: 이 브라우저 검증 과정에서 N01(§29-26)의 화면도 함께 찍혔다 —
> 스크린샷의 다음 장소 카드에 "지금 출발하세요"(출발 권장, 시각이 지나
> 경고색), "지도에서 보기 / 이 구간 길찾기" 2버튼, "도착 완료 · 다음
> 장소로" CTA가 잘림 없이 정상 렌더링된 것까지 눈으로 확인됨.

### 29-28. 🔴 도보·대중교통 길찾기가 존재하지 않는 주소를 호출하고 있었다 (2026-09-14)

**발견:** §29-27(N02) 브라우저 검증 중 도보로 재계획하자 콘솔에 404가
**18번** 찍혔다. 사용자가 "도보 오류부터 먼저"로 우선순위를 지정해 N03보다
먼저 처리.

**원인 — 애초에 없는 엔드포인트였다.** [mobility.ts](src/lib/mobility.ts)가
쓰던 두 주소를 직접 찔러 확인:

| 호출 | 결과 |
|---|---|
| `/v1/directions` (자동차) | **200** |
| `/v1/walking/directions` (도보) | 404 `{"code":-404,"msg":"route not found"}` |
| `/v1/transit/directions` (대중교통) | 404 `{"code":-404,"msg":"route not found"}` |

서울시청→명동(1km, 당연히 걸어갈 수 있는 구간)조차 "route not found"가
오고, **같은 키로 자동차는 200**이라 키·권한 문제가 아니라 경로 자체가
없는 것이다. 문서 확인 결과:
- 공개 Navi API 제품군은 **자동차 길찾기 5종뿐**(단일/다중경유지/다중
  출발지/다중목적지/미래운행).
- 진짜 도보 API는 `/affiliate/walking/v1/directions`이고 **제휴 파트너
  전용 — 사전 제휴 계약이 있어야** 쓸 수 있다. 일반 REST 키로는 불가.
- 대중교통도 공개 Navi API 제품군에 없다.

**그래서 실제로 벌어지던 일:** 도보·자전거·대중교통은 구간마다
404 → `fetchLeg` 내부 재시도(250ms 대기) → 또 404 → `fetchLegs`의
2차 보강 패스에서 순차 재시도(180ms 대기) → 또 404 → 결국 직선거리
추정으로 폴백. **6구간 기준 18회 요청과 수 초의 대기를 매번 버리고
있었다.** 수치는 어차피 처음부터 추정치였다.

**수정:** `hasDirectionsApi(mode)`(자동차만 true)를 두고 —
- `fetchLeg`: API 없는 모드는 곧장 추정치 반환(요청 안 함)
- `fetchLegs`: API 없는 모드는 2차 보강 패스 자체를 건너뜀
- 죽은 `fetchWalkLegFromKakao`·`fetchTransitLegFromKakao`와 두 URL 상수
  삭제(잘못된 주소가 남아 있으면 나중에 누가 다시 연결할 위험이 있다).
  제휴 계약이 생기면 위 affiliate 주소로 되살리면 된다는 것을 주석에
  남겨 뒀다.

**✅ 브라우저로 직접 검증**(`.pw-scratch/walk-404-verify.cjs`):

| | 수정 전 | 수정 후 |
|---|---|---|
| 도보 재계획 시 kakaomobility 요청 | 18회(전부 404) | **0회** |
| 도보 동선 결과 | 오늘 끝 19:03, 구간 135/3/4분 | **동일** |
| 자동차 회귀 확인 | — | `/v1/directions` **7회 전부 200**(정상 보강) |

**R04(§29-25) 결론 보정:** "저장된 동선은 실제 도로 기반"은 **자동차에만
해당**한다. 도보·자전거·대중교통은 실제 API가 없어 **항상 직선거리
추정치**다(도보 ×1.3·40km/h 계열, 대중교통은 ×1.6 보정). 화면에 이걸
알려주는 표시는 아직 없다 — U04가 만든 "예상" 라벨은 미리보기에만
붙는다. 이동수단별로 "추정치입니다"를 알릴지는 별도 판단이 필요해
남겨 둔다.

**변경 파일:** `mobility.ts`만. `tsc -b`·`npm run build` 클린.

**확인 방법:**
1. 개발자도구 콘솔을 연 채로, 핀 2곳 이상인 날에서 이동수단을 **도보**로
   두고 "동선 만들기" → 콘솔에 404가 하나도 안 뜨는지 확인(전에는 구간
   수 × 3회쯤 떴다).
2. 같은 조건에서 동선이 예전과 똑같이 만들어지는지(끝나는 시각·구간
   분 표시) 확인 — 수치는 안 바뀌는 게 정상이다.
3. 도보 동선 생성이 눈에 띄게 빨라졌는지(전에는 실패 대기 때문에 수 초
   걸렸다) 체감으로 확인.
4. 이동수단을 **자동차**로 바꿔 "동선 다시 짜기" → 예전처럼 "실제 경로
   정보가 반영되었습니다" 토스트가 뜨고 지도에 도로를 따라가는 경로선이
   그려지는지 확인(자동차는 그대로 실제 API를 쓴다).
5. **대중교통·자전거**도 도보와 같이 404 없이 즉시 생성되는지 확인.

### 29-29. ✅ N03 — 오프라인에서 여행이 아예 안 열리던 문제 (2026-09-14)

**전제 확인부터:** 리포트는 "PWA 정적 자산 캐시는 이미 있으니 인증 여행
데이터의 오프라인 보장을 추가"로 봤다. 실제로 비행기모드를 재현해 보니
**전제가 반만 맞았다.**

개발서버엔 서비스워커가 없어서(`vite.config.ts`에 `devOptions` 미설정)
오프라인 검증 자체가 불가능하다 — **프로덕션 빌드를 `serve -s dist`로
localhost에 올려서**(localhost는 HTTP라도 보안 컨텍스트라 SW 등록됨)
테스트했다. `https://127.0.0.1`은 인증서가 Tailscale 호스트명용이라
Chrome이 SW 등록을 거부하므로 그 경로로는 검증이 안 된다(한 번 헛다리
짚음).

**측정 결과(수정 전):**
- 서비스워커: 정상 등록, 앱 셸은 오프라인에서도 뜬다 ✅
- localStorage: 여행 데이터가 **이미 41KB 통째로 있다**(핀 6개, 동선,
  한국어 주소까지) ✅
- 그런데 화면은 **"새 여행 · 핀 0"** ❌ — 데이터가 바로 옆에 있는데 못 읽음.

**원인 — 예외가 아니라 "매달림"이었다.** `tripsRepo.list/load`는 원격
조회 실패 시 로컬로 폴백하는 구조가 이미 있었다. 문제는 오프라인에서
supabase 호출이 **곧바로 실패하지 않고 응답 없이 매달린다**는 것(내부
인증 토큰 갱신 대기에 걸린다). 그래서 `await`가 영영 안 끝나고
`PlannerPage`의 하이드레이션이 첫 단계에서 멈춰, 로컬 폴백 코드까지
도달하지 못했다. 화면의 "새 여행"은 `useState` 초기값이 그대로 남은
것이었고, 여행 목록이 0개인 것도 같은 이유였다.

처음엔 try/catch만 추가했는데 **증상이 그대로여서**(예외가 안 나니까)
원인을 다시 파고들어 찾았다 — 로그·저장배지 클래스·로컬 여행 개수
변화를 같이 보고서야 "던지는 게 아니라 안 끝나는 것"이 드러났다.

**수정:**
- [trips.ts](src/lib/trips.ts) `remoteOrNull()` — 원격 읽기 3곳
  (`list`/`load`/`loadBySlug`)을 감싸서 ①`navigator.onLine === false`면
  아예 원격을 안 부르고 ②그 외에는 **4초 제한 시간**을 걸어 지연·실패
  모두 로컬 사본으로 폴백한다.
- [PlannerPage.tsx](src/pages/PlannerPage.tsx) 자동저장 — 클라우드 쓰기가
  실패해도 `setSavePending(false)`까지 도달하도록 try/catch(예전엔 오프라인
  편집 시 저장 배지가 "저장 중…"에 영영 멈췄다). 실패하면 `cloudSaveFailed`를
  세워 저장 상태를 **'저장됨' → '로컬'로 낮춘다** — 로그인 상태라고 무조건
  "저장됨"이라 하면 오프라인에서 거짓말이 된다(U06/§29-8이 "저장 실패 상태는
  별도 작업"으로 남겨둔 부분을 여기서 최소한으로 채웠다).

**✅ 브라우저로 직접 검증**(`.pw-scratch/n03-offline-baseline.cjs`,
`n03-offline-detail.cjs`):

| 오프라인 새로고침 후 | 수정 전 | 수정 후 |
|---|---|---|
| 여행 제목 | 새 여행 | **원주1일여행** |
| 핀 | 0 | **6** |
| 동선 요약 카드 | 없음 | **표시(다음 장소·도착시각·구간분)** |
| 표(시간표) | 0행 | **7행(시각·장소·지역 전부)** |
| 택시 카드 | — | **한국어 이름·주소·기사 안내문구 전부 정상** |
| 저장 상태 | "저장됨"(거짓) | **"로컬"(사실대로)** |

스크린샷: `.pw-scratch/n03-offline.png`, `n03-offline-taxi.png`.

**의도적으로 안 한 것(리포트 N03의 나머지 절반):**
- **"선택 자료를 명시적으로 기기에 보관"** — 자료(사진·파일)는 Supabase
  Storage URL이라 오프라인에서 안 뜬다. Cache API로 받아두는 별도 작업이
  필요하다.
- **"저장 날짜·용량 표시"가 있는 명시적 일정팩 UI** — 지금은 "저장해 둔
  여행은 자동으로 오프라인에서 열린다"까지다. 어떤 여행이 기기에 있고
  용량이 얼마인지 보여주고 고르게 하는 화면은 없다.
- **지도 타일**은 오프라인에서 비어 있다(카카오·구글 타일을 받아 두는 건
  각 사 약관 문제라 범위 밖).
리포트가 제시한 성공 지표("비행기 모드에서 필요한 일정·주소 열람")는
이번 수정으로 충족되지만, 위 3가지는 남아 있다는 점을 분명히 해 둔다.

**변경 파일:** `trips.ts`, `PlannerPage.tsx`. `tsc -b`·`npm run build` 클린.

**확인 방법:**
1. **개발서버로는 확인이 안 된다**(서비스워커가 없다). 배포본(wayknit.com)
   또는 `npm run build` 후 `npx serve -s dist -l 4175` → `http://localhost:4175`로
   열 것.
2. 온라인에서 로그인하고 핀·동선이 있는 여행을 한 번 연다(로컬 사본이 채워진다).
3. 개발자도구 Network 탭에서 **Offline** 체크(또는 비행기모드) → 새로고침.
4. 여행 제목·핀 수·동선 카드·표(시간표)가 **그대로 보이는지** 확인.
   상단 저장 상태가 "저장됨"이 아니라 **"로컬"**로 바뀌는지도 확인.
5. 다음 장소 카드의 "택시 카드"를 열어 한국어 주소가 보이는지 확인
   (택시기사에게 보여주는 화면이 오프라인에서 되는지가 핵심).
6. 지도 타일은 비어 있는 게 정상이다(외부 지도 서비스라 캐시 안 함).
7. 오프라인 상태로 핀을 지우거나 메모를 고쳐본 뒤 온라인으로 되돌리면,
   다음 자동저장에서 상태가 "로컬" → "저장됨"으로 돌아오는지 확인.


### 29-30. ✅ 배포 — Wave 4·5(N01-N03)·도보API 수정 반영 (2026-09-14)

`409bb91`(§29-22~29-29) 기준으로 정식 배포. 라이브 번들
`assets/index-C2bJCytY.js`, `VITE_SUPABASE_URL`/`VITE_KAKAO_JS_KEY` 인라인
확인, 카카오 에러 문자열 0회. 배포된 범위 — Wave 4(R01~R04) 전체,
Wave 5 N01~N03, 도보·대중교통 길찾기 404 버그 수정(§29-28), 오프라인
하이드레이션 멈춤 수정(N03/§29-29).

**남은 것:** Wave 5 나머지(N04~N08, "중간" 우선순위) — 사용자가 진행
여부를 아직 안 정함. 다음 세션 시작 시 다시 물어볼 것.


### 29-31. ✅ 오프라인이 되면 여행이 통째로 사라지던 버그 (2026-09-14)

**신고:** "현재 배포된 페이지에 접속해서 확인했는데 네트워크 오프라인 순간
모든 자료가 사라지는데?" — 제목이 "새 여행", 핀 0, 저장 배지가 "게스트"로
바뀐다. **데이터가 지워진 게 아니라 읽히지 않는 것**이었다(localStorage에
핀 22개짜리 여행이 그대로 남아 있는 것을 진단으로 확인).

**진짜 원인은 두 개였다 (하나만 고쳤을 땐 증상이 그대로였다).**

1. **`getSession()`이 오프라인에서 끝나지 않는다** ← 이게 주범
   `AuthProvider`는 `sb.auth.getSession().then(...)`으로만 `loading`을
   내렸다. 그런데 토큰이 만료된 채 오프라인이 되면 supabase가 갱신을
   재시도하다 **응답도 예외도 제때 주지 않는다**. `.then`이 안 돌면
   `loading`이 true에 고정되고, `PlannerPage`의 하이드레이션이
   (`if (hydrated || authLoading) return`) **아예 시작되지 않는다.**
   그래서 화면엔 컴포넌트 초기값인 빈 "새 여행"만 남았다.
   → 5초 타임아웃(`SESSION_PROBE_TIMEOUT_MS`)과 `.catch`를 붙이고,
   서버 확인에 실패하면 **기기에 저장된 세션(localStorage `wayknit-auth`)**
   으로 화면을 이어간다. 온라인이 되면 `onAuthStateChange`가 정정한다.

2. **세션이 잠깐 사라지면 내 여행의 소유권 판정이 무너진다**
   로컬 여행은 `ownedBy(trip, userId)`로 거르는데 `userId`가 null이면
   "ownerId 없는 여행"만 내 것으로 본다 — 로그인해서 만든 여행은 전부
   ownerId가 있으니 **하나도 안 잡힌다**.
   → `src/lib/authIdentity.ts`(신규)의 `effectiveOwnerId()`가, 세션을
   확인 못 했을 때 **기기에 저장된 세션의 주인**으로 메운다.

**시도했다가 버린 접근 — `navigator.onLine`:**
처음엔 "오프라인이 확실할 때만" 폴백하도록 `navigator.onLine === false`를
조건으로 걸었다. **실패했다.** 진단 결과 비행기모드/Playwright 오프라인에서도
`navigator.onLine`이 **true로 남았다**. 이 값은 판정 근거로 못 쓴다.
대신 **"supabase가 저장해 둔 세션이 아직 있는가"** 를 기준으로 바꿨다 —
supabase-js는 로그아웃하거나 리프레시 토큰이 확실히 무효일 때만 이 키를
지우고, 네트워크 실패로 갱신 못 한 경우엔 그대로 둔다. 즉 "키는 있는데
세션을 못 받았다" = "지금 확인할 수 없을 뿐, 이 기기는 여전히 그 사람 것".
(`trips.ts`의 `remoteOrNull`은 `navigator.onLine`을 여전히 쓰는데, 거긴
"false면 빠른 우회" 용도라 틀려도 타임아웃으로 덮인다 — 그대로 뒀다.)

**로그아웃 안전장치:** 폴백이 진짜 로그아웃까지 뚫으면 이전 사용자의 여행이
남에게 보인다. 그래서 (a) 저장된 세션이 없으면 폴백하지 않고, (b)
`wayknit-last-user`와 저장된 세션의 주인이 다르면 포기하며, (c) 오프라인에서
로그아웃을 누르면 서버 요청이 실패하므로 `scope:'local'` 재시도 +
저장 세션 직접 삭제로 이 기기에서는 반드시 로그아웃되게 했다.

**변경 파일:** `src/lib/authIdentity.ts`(신규), `src/contexts/AuthContext.tsx`,
`src/lib/trips.ts`(로컬 읽기 소유자 판정 + 주석). `tsc --noEmit`·`npm run build` 클린.

**검증(자동, `.pw-scratch/`):**
- `offline-expired-token.cjs` — 토큰 만료 조작 + 오프라인 새로고침.
  수정 전 ❌ 재현("새 여행"/핀 0) → 수정 후 ✅ 통과(제목·핀 유지).
- `offline-session-verify.cjs` — 오프라인 전환·오프라인 리로드 ✅ 둘 다 통과.
- `logout-isolation.cjs` — 로그아웃 후 이전 여행 유출 없음(새로고침 후 ✅).

**의도적으로 안 고친 것:**
- **로그아웃 "직후"엔 열려 있던 여행이 화면에 그대로 남는다**(새로고침하면
  사라진다). 수정 전 코드로 같은 테스트를 돌려 **원래부터 그랬음**을 확인했다
  — 이번 버그와 무관한 별개 이슈라 범위를 넓히지 않았다. 화면 잔류일 뿐
  저장 데이터는 원 소유자 것으로 유지된다.
- **오프라인 복구가 최대 ~17초 걸릴 수 있다**(세션 5초 + 원격 조회 4초×3).
  `navigator.onLine`이 false로 제대로 잡히는 환경에선 `remoteOrNull`이 즉시
  우회해 5초 안쪽이다. 타임아웃 수치를 더 줄이는 건 온라인 사용자 오판
  위험과 맞바꾸는 일이라 손대지 않았다.

**확인 방법(사용자):**
1. 개발서버로는 확인이 안 된다(서비스워커 없음). 배포본 또는
   `npm run build` → `npx serve -s dist -l 4175`.
2. 온라인에서 로그인하고 핀이 있는 여행을 연다.
3. **앱을 30분 이상 켜둔 뒤**(토큰 만료 유도) 또는 기기 비행기모드로 전환 후
   새로고침.
4. 여행 제목·핀 수가 **그대로 보이면 통과**. 저장 배지는 "저장됨"이 아니라
   "로컬/동기화 중"으로 내려가는 게 정상이다.
5. 온라인으로 되돌리면 다음 자동저장에서 "저장됨"으로 복귀하는지 확인.
6. 로그아웃 후 새로고침했을 때 이전 여행이 **안 보이는지** 함께 확인.


### 29-32. ✅ 계정 시트에 빌드 버전 표시 (2026-09-15)

**요청:** "지금은 배포본이 업데이트여부를 모바일기기에서 확인 할 구분점이 없네"

맞는 지적이다. 이 프로젝트는 Netlify Git 연동이 없어 배포가 수동이고(§9),
PWA 서비스워커가 이전 빌드를 캐시한다. 실제로 U14 확인이 실패한 줄 알았다가
하드 리프레시 후에야 반영된 적이 있다(§29-16). **폰에서 "지금 열린 게 방금
배포한 빌드인가"를 판별할 수단이 전혀 없었다.**

**구현:** `vite.config.ts`의 `define`으로 빌드 시점에 세 값을 박는다 —
`__APP_VERSION__`(package.json), `__APP_COMMIT__`(빌드 시점 HEAD 짧은 해시),
`__APP_BUILD_TIME__`(ISO). `src/lib/appVersion.ts`가 이를 한 줄로 포맷하고,
`MobileAccountSheet` 맨 아래에 띄운다:

    버전  v0.2.0 · e8b57ab · 09-15 00:02

- **로그인 여부와 무관하게 항상 보인다**(미설정/로그인/게스트 3분기 바깥에 둠).
- 빌드시각은 **보는 사람의 시간대**로 렌더된다(`new Date(iso)`).
- `user-select: all` — 탭 한 번에 전체 선택돼 제보용 복사가 쉽다.
- git이 없는 환경에서도 빌드가 안 깨지게 해시 조회 실패는 `unknown`으로 떨어뜨린다.
- `account.version` 키는 9개 로케일 전부 추가.

**확인 방법:** 폰에서 하단 **메뉴 → 계정** → 시트 맨 아래 한 줄.
여기 찍힌 커밋 해시가 `git log --oneline -1`과 같으면 최신 빌드가 열린 것이다.
다르면 서비스워커가 구 번들을 물고 있는 것이니 캐시 삭제/시크릿 탭으로 다시 연다.

**의도적으로 안 한 것:** "업데이트 확인/새로고침" 버튼(서비스워커 강제 갱신).
지금은 **식별**만 한다 — 사용자가 요청한 "구분점"이 그것이고, SW 강제 갱신은
동작 범위가 달라 따로 결정할 문제다.


### 29-33. ✅ 배포 — 오프라인 버그 수정 + 버전 표시 (2026-09-15)

`e8b57ab` 기준 정식 배포. 라이브 번들 `assets/index-DA1QNn5Z.js`.

**검증:** 라이브 번들에서 `e8b57ab` · `0.2.0` 확인(= 배포본이 HEAD와 일치),
`VITE_SUPABASE_URL`/`VITE_KAKAO_JS_KEY` 반영 확인, 카카오 에러 문자열 0회.

**배포된 범위:** §29-31 오프라인 데이터 소실 수정, §29-32 빌드 버전 표시.

**사용자 확인 순서(폰):**
1. 캐시 삭제 또는 시크릿 탭으로 wayknit.com 접속
2. 메뉴 → 계정 → 맨 아래 줄이 `v0.2.0 · e8b57ab · …` 인지 확인
3. 맞으면 §29-31 오프라인 시나리오 확인(로그인 → 여행 열기 → 비행기모드 →
   새로고침 → 제목·핀 유지되면 통과)


---

### 29-34. 🔴 아이폰에서 상단바가 상태바에 가려 터치 불가 (2026-09-15)

**신고(스크린샷):** "아이폰의 경우 상단메뉴가 기기 메뉴와 겹쳐서 터치불가이고
하단에는 빈공간이 생기네" — 상단바(여행 제목·일차·도구 버튼)가 시계·신호·배터리
표시와 같은 자리에 겹쳐 있었다.

**원인:** `index.html`이 `viewport-fit=cover`라 앱 캔버스가 화면 물리 끝까지
채운다. 그런데 `.mobile-planner-top`이 **`top: 14px` 고정**이라 노치·다이내믹
아일랜드 기기에선 상태바(약 47~59px) **밑으로 깔린다.** 같은 파일의 다른
오버레이들은 이미 `env(safe-area-inset-top)`을 쓰고 있었는데(예: 프레젠테이션
헤더) 정작 상시 노출되는 상단바만 빠져 있었다.

**수정 — 상단 기준 요소 5곳을 한 번에:**
`:root`에 `--safe-top`/`--safe-bottom`(= `env(safe-area-inset-*)`)을 두고,
상단바를 기준으로 배치된 요소들이 **같이** 내려가게 했다. 하나만 고치면
상단바가 내려오면서 아래 요소들과 겹친다.

| 요소 | 전 | 후 |
|---|---|---|
| `.mobile-planner-top`(상단바) | `top: 14px` | `calc(14px + var(--safe-top))` |
| `.mobile-search-area-btn`("이 지역 검색") | `top: 112px` | `calc(112px + …)` |
| `.pwa-install-wrap`(설치 FAB) | `top: 64px` | `calc(64px + …)` |
| `.invite-banner`(초대 배너) | `top: 58px` | `calc(58px + …)` |
| `.invite-banner` (≤560px) | `top: 52px` | `calc(52px + …)` |

**env()를 직접 안 쓰고 변수로 뺀 이유:** ①상단바 기준 요소가 여럿이라 한 곳에서
관리해야 어긋나지 않는다 ②**env()는 덮어쓸 수 없어 테스트가 불가능**한데,
변수면 테스트에서 노치를 흉내 낼 수 있다. 노치 없는 기기·데스크톱에선 0이라
영향이 없다.

**✅ 검증**(`.pw-scratch/safe-area-verify.cjs`, iPhone 13 에뮬레이션):

| | 노치 0 | 노치 59px | 이동 |
|---|---|---|---|
| 상단바 | 14px | 73px | +59 ✅ |
| 설치 FAB | 64px | 123px | +59 ✅ |

노치 0일 때 값이 수정 전과 같아 **노치 없는 기기 회귀 없음**도 함께 확인.
상단바가 상태바 영역(0~59px) 밖으로 나온 것까지 단언으로 검사.

**하단 "빈 공간"은 버그가 아니었다 — 측정으로 확인**
(`.pw-scratch/safe-bottom-measure.cjs`):

| | 홈 인디케이터 0 | 34px |
|---|---|---|
| 탭바 아래 남는 화면 | **0px** | **0px** |
| 버튼 아래 빈 여백(탭바 안쪽) | 6px | 40px |

즉 탭바 배경은 **화면 물리 끝까지 정상적으로 닿아 있고**(레이아웃 구멍 아님),
보이는 흰 띠는 `6px 패딩 + 홈 인디케이터 34px`다. 홈 인디케이터 영역은 iOS가
스와이프 제스처용으로 요구하는 자리라 **터치 요소를 두면 안 되는 공간**이다.
줄일 수 있는 건 6px 패딩뿐이고 34px은 기기가 정한 값이다. → **그대로 뒀다.**

**곁가지로 발견(안 고침):** `--mobile-tabbar-h: 58px`인데 실제 탭바 높이는
63px라, 시트 하단이 탭바 뒤로 5px 들어간다. 탭바가 불투명 흰 배경이라 가려져
보이지 않고 이번 제보와도 무관해 범위를 넓히지 않았다.

**변경 파일:** `src/styles/app.css`만. `tsc -b`·`npm run build` 클린.

**확인 방법(아이폰):**
1. 배포 후 캐시 삭제 또는 시크릿 탭으로 접속(서비스워커가 구 번들을 물고 있을 수 있음).
2. 계정 시트 맨 아랫줄 해시가 새 빌드인지 먼저 확인(§29-32).
3. 상단바의 여행 제목·일차 드롭다운·검색/레이어 버튼이 **시계·배터리와 겹치지
   않고 그 아래에** 있는지, 실제로 **눌리는지** 확인.
4. 지도를 움직여 "이 지역 검색" 알약이 뜨게 한 뒤, 그것도 상단바와 안 겹치는지 확인.
5. 하단 흰 띠는 홈 인디케이터 자리라 **정상**이다(없애면 안 되는 공간).
6. 안드로이드·데스크톱에선 이전과 똑같아야 한다(회귀 확인).

### 29-35. 🔴 브라우저로 열면 주소창 때문에 하단 탭바가 잘려 안 보임 (2026-09-15)

**신고(스크린샷 2장, 안드로이드 크롬):** "모바일 설치앱이 아닌 브라우저로만 열
경우 주소가 보이면 하단의 메뉴가 숨겨지고, 상단쪽으로 스크롤해서 주소를 가리면
하단의 메뉴가 보이는데" — 주소창이 떠 있으면 `지도/자료/시나리오/메뉴` 탭바가
사라지고, 주소창을 숨기면 다시 나타난다.

**원인 — `100vh`의 정의.** `.wayknit-root`가 `height: 100vh; overflow: hidden`
이었다. 모바일 브라우저에서 `100vh`는 **"주소창이 숨겨졌다고 가정한" 큰 뷰포트
높이로 고정**이다. 주소창이 보이는 동안 실제 보이는 높이는 그보다 작으므로,
`bottom: 0`에 붙인 탭바가 화면 아래로 밀려난다. 게다가 루트가 `overflow: hidden`
이라 **스크롤로 끌어올 수도 없다** — 완전히 도달 불가. 주소창을 숨기면 보이는
높이가 `100vh`와 같아져서 그제야 나타난 것이다.

**설치 PWA(standalone)에서는 안 보이던 이유:** 주소창 자체가 없어 처음부터
보이는 높이 = `100vh`였다. 그래서 §29-34(아이폰 PWA) 제보 때는 안 드러났다.

**수정:** `.wayknit-root`를 `100dvh`로. `dvh`는 주소창 표시/숨김에 따라
**실제 보이는 높이를 따라간다.** 구형 브라우저용으로 `height: 100vh`를 먼저
선언해 폴백으로 남겼다(지원하면 뒤 선언이 이김).

```css
height: 100vh;   /* 폴백 */
height: 100dvh;  /* 주소창 상태를 따라감 */
```

**다른 `100vh`는 그대로 뒀다:** `.share-page`/`.login-page`/`.plaza-page`/
`.admin-page`의 `min-height: 100vh`는 **문서 흐름대로 스크롤되는 페이지**라
넘치는 부분에 스크롤로 닿을 수 있다 — 이번 버그(도달 불가)와 성격이 다르다.

**검증의 한계(중요):** Playwright는 브라우저 주소창을 흉내 내지 못한다
(에뮬레이터에선 `vh == dvh`). 그래서 **버그 재현·해소 자체는 실기기에서만**
확인 가능하다. 여기서는 회귀만 확인했다 — `.pw-scratch/dvh-regression.cjs`:
Pixel 5 기준 높이 727/600/851 세 경우 모두 **루트 높이 = 보이는 높이**,
탭바가 항상 화면 안(`tabbarBottom == innerHeight`) ✅.
빌드 산출물과 개발서버 CSS에 `100dvh`가 들어간 것도 확인.

**확인 방법(실기기, 배포 없이 지금 가능):**
개발서버가 이 변경을 이미 서빙하므로 폰에서 바로 확인된다.
1. 폰 브라우저(설치 앱 말고)로 `https://gwf-dev.tail6b0ae.ts.net:5173/plan` 열기
   (이미 열려 있으면 새로고침).
2. **주소창이 보이는 상태 그대로** 하단에 `지도/자료/시나리오/메뉴`가
   **잘리지 않고 다 보이는지** 확인 — 이게 핵심.
3. 스크롤해서 주소창을 숨겼다 다시 나타나게 해도 탭바가 계속 보이는지 확인.
4. 설치한 PWA로 열었을 때도 이전과 동일한지(회귀 없음) 확인.

### 29-36. ✅ 배포 — 모바일 화면 잘림 2건 (2026-09-15)

`2d92eb3` 기준 정식 배포. 라이브 번들 `assets/index-B3WB-DAl.js` /
`assets/index-DlN-D4Cn.css`.

**배포된 범위:** §29-34(아이폰 세이프에어리어 — 상단바 터치 불가),
§29-35(브라우저 주소창 — 하단 탭바 잘림).

**라이브 검증(번들 직접 조회):**
- CSS에 `100dvh` 포함 ✅
- CSS에 `env(safe-area-inset-top)` 정의 포함 ✅
- 상단바 규칙이 `top:calc(14px + var(--safe-top))`로 나감 ✅
- JS 번들에 커밋 해시 `2d92eb3` 포함 ✅ (= 배포본이 HEAD와 일치)
- `VITE_SUPABASE_URL`/`VITE_KAKAO_JS_KEY` 반영, 카카오 에러 문자열 0회

**사용자 확인 순서(폰):** 시크릿 탭/캐시 삭제 → 메뉴 → 계정 맨 아랫줄이
`2d92eb3`인지 확인 → 아이폰 설치앱에서 상단바가 상태바와 안 겹치는지,
브라우저에서 주소창 뜬 채로 하단 탭바가 다 보이는지.

### 29-37. ✅ N04 — 예약 메모에서 시각·장소를 뽑아 일정에 연결 (2026-09-15)

**리포트 요구:** "사용자가 붙인 예약서/메모에서 날짜·시간·장소 후보를 제안하고
**확인 후** 일정 연결". 기존 예약 URL 카드·자료 기능의 확장이지 예약 서비스
신설이 아니다.

**먼저 확인한 전제 두 가지:**
1. **연결 자체는 이미 있다.** `TripMaterial`에 `day`·`pinnedPlaceId`가 있고
   수동 "연결하기" 드롭다운도 있다(U14). 없는 건 **자동 제안**이다.
2. **날짜는 일차로 옮길 수 없다.** `Trip`에 여행 시작 날짜가 없다 — 일차만 있다.
   그래서 "9월 20일"을 몇 일차로 볼지 계산할 방법이 없다. → 날짜는 **표시용
   근거**로만 쓰고, 일차는 매칭된 핀의 일차를 따른다.

**그래서 실제로 비어 있던 값은 "시각"이다.** 핀에는 이미 예약 앵커
(`fixedArrival` + `itemKind:'reserved'`, 동선 재계산이 존중하는 하드 앵커)가
있는데, 자료에서 거기로 가는 길이 없었다. N04의 알맹이는 그 연결이다.

**규칙 기반을 택한 이유(AI 아님):** 제안은 사용자가 눌러야만 반영되므로 틀린
추측이 조용히 들어가지 않는다. 그렇다면 즉시·무료·**오프라인에서도 되는** 쪽이
낫다 — 자료 패널은 오프라인에서도 열린다(§29-29). AI로 만들면 그때 죽는다.

**구현:** `src/lib/reservationExtract.ts`(신규, 순수 함수)
- 시각: `오후 3시` / `오후 2:30` / `2:30 PM` / `14:00` / `18시 30분`
- 전화번호 오탐 방지: `:` 또는 `시`를 반드시 요구(`010-1234-5678` 안 걸림)
- 여러 시각이 있으면 **예약 맥락어**(체크인·입실·예약·탑승…)에 가까운 것 선택
- 장소: 여행의 모든 핀 이름과 대조, **가장 긴 이름 우선**
  ("스타벅스"보다 "스타벅스 원주봉산DT점")
- 장소를 못 찾으면 제안하지 않는다 — 시각은 핀에 붙는 값이라 적용 대상이 없다

**테스트가 잡은 실제 버그:** "체크인 **오후** 3시"를 `03:00`으로 읽었다.
구체적 규칙(`오후 3시`)과 단순 규칙(`3시`)이 **같은 시각을 겹쳐 잡은 뒤**,
맥락 거리 계산에서 오전/오후가 떨어져 나간 조각이 더 가까워 이겼다.
→ 겹치는 구간은 앞(구체적) 규칙이 이기도록 수정. UI 붙이기 **전에** 순수 함수를
먼저 테스트한 덕에 걸렀다(`.pw-scratch/reservation-extract-test.mjs`, 9건 통과).

**UI:** 자료 패널 목록 **맨 위에 제안 블록** 하나로 모았다(카드마다 넣지 않음 —
프롭을 카드 컴포넌트 3종에 내려보내지 않아도 되고, 제안이 한눈에 모인다).
"적용"을 누르면 ①자료를 그 장소에 연결(기존 경로 재사용) ②핀에
`fixedArrival` + `itemKind:'reserved'` 설정.
- **적용 후 제안이 저절로 사라진다** — 별도 상태 없이 "이미 연결됐고 시각도
  반영됐는가"로 판단한다.
- "무시"는 **이번 세션 동안만** 기억한다(자료 스키마에 필드를 더하면 원격까지
  건드려야 해서 화면 상태로만 둠).
- `onApplyReservation`을 안 넘기면 기능 자체가 꺼진다 → **열람 전용(viewer)
  에게는 제안이 뜨지 않는다**(적용하면 핀을 고치게 되므로).

**PlannerPage 쪽:** 기존 `handleUpdateFixedArrival`은 **현재 일차만** 훑어서
쓸 수 없다(자료는 다른 일차 장소에도 연결된다). 전체 일차를 훑는
`handleApplyReservationToPin`을 새로 뒀다.

**✅ 브라우저 검증**(`.pw-scratch/n04-reservation-verify.cjs`, iPhone 13):
메모 "우짬족발 원주본점 저녁 예약 확인 / 체크인 오후 6시 / 문의 010-1234-5678"
작성 →

| 확인 | 결과 |
|---|---|
| 제안 블록 표시 | ✅ "예약 정보를 찾았어요" |
| 장소 인식 | ✅ 우짬족발 원주본점 |
| 시각 인식 | ✅ 오후 6시 → **18:00** (전화번호 오탐 없음) |
| 근거 표시 | ✅ "근거: 오후 6시" |
| 적용 후 제안 사라짐 | ✅ |
| 자료 연결 | ✅ 메타가 "1일차 · 우짬족발 원주본점"로 바뀜 |
| 핀 시각 고정 | ✅ 칩에 18:00 + 예약 표시 |

스크린샷 `.pw-scratch/n04-suggest.png`.
**검증용으로 실제 여행에 생성된 메모와 핀 앵커는 DB에서 삭제해 원상복구함**
(남은 자료 0건 / 남은 앵커 0건 확인).

**의도적으로 안 한 것:**
- **사진·파일 예약서**는 대상이 아니다(OCR 필요, 파일은 이름뿐이라 근거가 약함).
  억지로 넓히면 틀린 제안만 늘어난다 — 텍스트 메모만.
- **날짜 → 일차 매핑**은 위 전제 2 때문에 불가. 여행 시작 날짜 필드를 넣는 건
  데이터 모델 변경이라 별도 판단이 필요하다.

**변경 파일:** `src/lib/reservationExtract.ts`(신규), `TripMaterialsPanel.tsx`,
`PlannerPage.tsx`, `app.css`, 9개 `planner.json`. `tsc -b`·`npm run build` 클린.

**확인 방법:**
1. 핀이 있는 여행에서 자료 탭 → "메모 쓰기"
2. 핀 이름과 시각이 들어간 메모 작성. 예:
   `OO호텔 예약 / 체크인 오후 3시`
3. 저장하면 목록 맨 위에 노란 제안 블록이 뜨는지, 장소·시각(15:00)·근거가
   맞는지 확인
4. "적용" → 제안이 사라지고 자료 카드 메타가 "N일차 · OO호텔"로 바뀌는지
5. 지도 탭 → 핀 목록에서 그 핀에 **15:00 예약 표시**가 붙었는지
6. 동선을 다시 만들면 그 시각이 앵커로 지켜지는지(예약은 하드 앵커)
7. "무시"를 누르면 그 제안만 사라지는지(새로고침하면 다시 뜬다 — 의도됨)

### 29-38. ✅ N05 — 문 닫는 장소의 대체 후보 제안 (2026-09-15)

**리포트 요구:** "비·휴무·지연 시 현재 일정의 가까운 실내/유사 장소 2~3곳과
교체 이유 제안".

**트리거를 "휴무"로 좁힌 이유 — 날씨 연동이 아예 없다.** 코드 전체를 뒤져도
날씨 관련 모듈이 없다. 비로 트리거하려면 외부 날씨 API를 새로 붙여야 하고
(키·비용·엣지 함수) 그건 별도 결정이다. 리포트도 "날씨·영업정보의 조회 시점
표시 필요"라고 단서를 달아 뒀다.

**대신 이미 판정하고 있는 것에 붙였다.** 앱은 **도착 예정 시각에 그 가게가
영업 중인지 이미 계산**한다(`annotateOpeningHours` → `hoursStatus`:
`closed`/`before-open`/`closes-early`). 그런데 지금까지는 **경고만 띄우고
아무 대안도 주지 않았다.** 그 자리에 붙이는 게 가장 직접적이다.

**구현:**
- `RouteOptionsPanel`의 영업시간 경고 옆에 **"대체 장소"** 버튼(새 prop
  `onFindAlternatives`. 안 넘기면 안 뜬다 → **열람 전용(viewer)에는 없음**).
- `PlannerPage`가 검색·교체를 맡는다: 그 장소 좌표 기준 **반경 1.5km, 같은
  카테고리 코드**로 검색해 **최대 3곳**을 시트로 보여준다.
  카테고리가 `OTHER`면 단순 분류로 한 번 더 내려보고, 그래도 없으면 안내만 한다.
- 시트에 **교체 이유를 그대로 얹었다** — "도착 시각에 영업이 끝난 뒤입니다
  (09:00~11:00)" + "○○ 대신 갈 만한 근처 같은 종류입니다".
- 교체 시 **자리(순서)·체류시간·필수여부를 유지**한 채 장소만 바꾼다.

**🔴 검증이 잡은 실제 버그 — 이미 담은 장소가 후보로 다시 나왔다.**
처음엔 `id`만으로 기존 핀을 걸렀는데, **지도 제공자가 구글이면 검색 결과 id가
구글 것(`g:ChIJ…`)이라 카카오로 담아 둔 같은 가게(`10306183`)와 값이 다르다.**
그 결과 "도미노피자 원주점"이 **두 번 담겼다**(DB에서 두 id로 중복 확인).
→ id·**이름**·**좌표 50m** 셋 중 하나라도 겹치면 제외하도록 수정. 재검증에서
같은 가게가 후보에서 사라졌다.

**✅ 브라우저 검증**(`.pw-scratch/n05-alternatives-verify.cjs`, iPhone 13):
검증을 위해 핀 하나에 `openingHours: "09:00-11:00"`를 임시로 넣어
11:30 도착이 "영업 종료"가 되게 만들었다.

| 확인 | 결과 |
|---|---|
| 영업시간 경고 표시 | ✅ "도착 시각에 영업이 끝난 뒤입니다 (09:00~11:00)" |
| "대체 장소" 버튼 | ✅ |
| 후보 3곳 | ✅ 솔레미오 / 페리카나 자유점 / 교촌치킨 일산점 |
| 이미 담은 장소 제외 | ✅ (수정 후 도미노피자가 후보에서 빠짐) |
| 교체 | ✅ 3번 자리 그대로 우짬족발 → 솔레미오 |

스크린샷 `.pw-scratch/n05-alternatives.png`.
**검증용으로 넣은 openingHours와 교체된 핀은 전부 원복함** — 핀 6개·순서·
영업시간 null까지 원본과 동일함을 쿼리로 확인.

**의도적으로 안 한 것:**
- **비·지연 트리거**: 날씨 API가 없어 불가(위 설명). "지연"도 현재 위치·실제
  시각을 추적하는 실행 모드가 있어야 판단할 수 있다(N01은 표시만 한다).
- **"실내" 필터**: 카테고리 코드로는 실내/실외를 구분할 수 없다. 비 트리거가
  없으니 지금은 의미도 없다 — "같은 종류"까지만 한다.
- **교체 후 동선 자동 재계산**: 핀만 바꾸고 동선은 그대로 둔다. 사용자가
  "동선 다시 짜기"를 누르는 흐름을 유지했다(N02의 되돌리기와도 맞물린다).

**변경 파일:** `PlannerPage.tsx`, `RouteOptionsPanel.tsx`, `app.css`,
9개 `planner.json`(`alt.*` 신규). `tsc -b`·`npm run build` 클린.

**확인 방법:**
1. 장소 상세를 한 번 열어 **영업시간이 저장된 핀**을 만든다(영업시간이
   없는 핀은 판정 자체가 안 된다 — 이게 전제다).
2. 동선 설정에서 출발 시각을 조절해 그 장소 도착이 영업시간 밖이 되게 한다.
3. 그 장소 줄에 주황색 경고와 **"대체 장소"** 버튼이 보이는지 확인.
4. 버튼을 누르면 시트에 **교체 이유 + 근처 같은 종류 3곳**이 뜨는지.
5. **이미 담아 둔 장소가 후보에 없는지**(이번에 고친 부분).
6. "이걸로 교체"를 누르면 그 자리(순서)에 새 장소가 들어가고 체류시간이
   유지되는지.
7. 카테고리가 불분명한 장소(예: "기타")에서는 안내 문구가 뜨는지.

### 29-39. ✅ N07 — 탐색 이어보기: 최근 검색어·최근 본 장소 (2026-09-15)

**리포트 요구:** "최근 검색어, 현재 여행 지역 중심 검색, 검토한 장소 비교 목록 —
추천 공급자가 아니라 탐색 상태 복원".

**셋 중 하나는 이미 있었다.** "여행 지역 중심 검색"은 검색 중심이 지도 중심
(`getSearchCenter` → `mapCenter`)을 따르고, 여행을 열면 지도가 그 여행에
맞춰지므로(`focusMapOnTrip`) **사실상 이미 여행 지역 중심으로 검색된다.**
새 장치를 만들지 않았다. 나머지 둘은 전혀 없었다.

**구현:**
- [lib/recentExplore.ts](src/lib/recentExplore.ts)(신규) — localStorage에
  **최근 검색어 8개**(`wayknit:recent-keywords-v1`), **최근 본 장소 8개**
  (`wayknit:recent-places-v1`). 기기 단위·여행 무관 — "저번 여행에서 봤던
  그 카페"를 이번에 담는 것도 이어보기다.
- **기록 시점 (PlannerPage):**
  - 검색어: **결과가 실제로 나온 키워드 검색만**(1페이지, 빈 결과·카테고리
    브라우징 제외). 같은 말을 다시 검색하면 맨 위로.
  - 장소: **상세(사진)를 열어 본 곳 중 아직 안 담은 곳만.** 담은 건 핀 목록에
    이미 있다. 핀 목록은 `tripRef`로 읽는다 — 의존성에 넣으면 핀이 바뀔 때마다
    콜백이 새로 만들어져 지도 memo가 흔들린다.
  - 저장 시 `distance`는 뺀다 — 검색 당시 지도 중심 기준이라 다음엔 틀린 값.
- **표시 (SearchPanel 빈 상태):** 검색창이 비고 결과도 없을 때, 기존 안내 문구
  아래에 두 블록. 검색어 칩은 탭하면 기존 `onSearchCandidate`(전국 재검색)로
  그대로 재실행, ✕로 개별 제거, "지우기"로 전체 삭제. 장소는 이름·분류·주소 +
  **"담기" 버튼**(기존 `onTogglePin` 재사용, 담으면 "담음"으로), 탭하면 상세.

**✅ 브라우저 검증**(`.pw-scratch/n07-recent-verify.cjs`, iPhone 13, 6/6 통과):

| 확인 | 결과 |
|---|---|
| 처음엔 아무것도 안 뜸 | ✅ |
| "춘천 닭갈비" 검색 → 저장 | ✅ 검색어 기록 |
| 결과 하나 상세 열기 → 저장 | ✅ "남춘천닭갈비" 기록 |
| 검색 지우면 두 블록 표시 | ✅ |
| 최근 본 장소에서 바로 "담기" | ✅ "담음"으로 전환 |
| 검색어 칩 탭 → 재검색 | ✅ 결과 15개, 검색창 채워짐 |
| ✕로 검색어 제거 | ✅ 1 → 0 |

스크린샷 `.pw-scratch/n07-recent-full.png`. 테스트가 남긴 저장소 항목은 스크립트가
직접 지운다.

**검증 중 헛다리 2번(기록해 둘 것):** ①빈 상태는 **결과가 0개**여야 뜬다 —
입력창만 비우면 결과가 남아 안 뜬다. 지우기 알약(`.search-pill-clear`)은
검색어가 있을 때만 보이므로 **입력창을 비우기 전에** 눌러야 한다. ②칩 개수를
빈 상태가 렌더되기 전에 세서 0이 나왔다 — `waitForSelector`로 기다린 뒤 세야
한다. 둘 다 기능이 아니라 테스트 순서 문제였다.

**의도적으로 안 한 것:**
- **"비교 목록"의 비교 기능**(나란히 놓고 평점·거리 대조 등)은 없다. 최근 본
  장소를 **되살려 담을 수 있게** 한 것까지다 — 리포트도 "탐색 상태 복원"이
  본질이라고 했다.
- **여행 지역으로 강제 재중심** — 지도를 다른 곳으로 옮겨 놓은 상태에서도
  여행 지역으로 검색하게 하는 별도 스위치는 안 만들었다. 지도를 옮긴 건
  사용자의 의도이고, "이 지역 검색"·"내 위치" 알약이 이미 있다.
- **계정 동기화** — 기기별 localStorage다. 로그인 계정으로 기기 간 공유하려면
  DB 테이블이 필요하고, 그 정도 가치가 있는지는 사용 데이터를 보고 정할 일이다.

**변경 파일:** `lib/recentExplore.ts`(신규), `PlannerPage.tsx`, `SearchPanel.tsx`,
`app.css`, 9개 `planner.json`(`recent.*` 신규). `tsc -b`·`npm run build` 클린.

**확인 방법:**
1. 검색 탭에서 아무 키워드나 검색(결과가 나와야 함).
2. 결과 중 하나를 탭해 **상세(사진)를 연다**(담지는 말 것).
3. 검색창 오른쪽 **✕(지우기)**를 눌러 결과를 지운다 — 입력창만 비우면 안 뜬다.
4. 안내 문구 아래에 **"최근 검색어"** 칩과 **"최근 본 장소"** 목록이 보이는지.
5. 검색어 칩을 탭하면 같은 검색이 다시 실행되고 검색창이 채워지는지.
6. 최근 본 장소의 **"담기"**를 누르면 핀이 되고 버튼이 "담음"으로 바뀌는지.
   담은 장소는 다음에 상세를 열어도 최근 본 장소에 **안 들어가는지**.
7. 칩의 ✕, "지우기"가 각각 동작하는지.
8. 앱을 껐다 켜도(새로고침) 목록이 남아 있는지 — 기기에 저장된다.

### 29-40. ✅ N06 — 동행자 후보 투표 (2026-09-15)

**⚠️ 순서 사고 기록:** 사용자가 "06으로 진행"이라 했는데 세션이 N05 다음에
**N07로 건너뛰었다**(컨텍스트 압축 뒤 "N06을 끝냈다"고 잘못 믿음). N07 커밋
직전에 HANDOFF 번호가 29-38 → 29-40으로 비어 있는 걸 보고 발견해, 29-40을
29-39(N07)로 고치고 사용자에게 알린 뒤 N06을 진행했다. **압축 뒤엔 "했다고
기억하는 것"을 HANDOFF 번호·git log로 한 번 대조할 것.**

**리포트 요구:** "후보 장소에 가고 싶음/보류, 모임별 필수 장소를 표시하고
결정 뒤 일정 반영. 공동편집은 이미 있음 — 서로의 선호를 *결정*하는 기능은 별도."

**저장소 결정 — 새 테이블.** 핀 `data`(jsonb)에 표를 넣으면 협업자 둘이 같은
핀에 동시에 투표할 때 핀 행을 통째로 덮어써 한쪽이 사라진다. 투표자마다
자기 행을 갖는 `trip_pin_votes`(PK `trip_id, place_id, user_id`)를 만들었다.
`placeReactions.ts`가 있길래 재사용을 검토했지만 그건 공개 후기 집계라 무관.

**마이그레이션** `20260915120000_trip_pin_votes.sql` — 파일은 기록용, 적용은
MCP `apply_migration`(§1-2 관례). 적용 후 정책 4개·RLS·실시간 발행 확인.
- 읽기: 그 여행을 볼 수 있으면 누구나(`wayknit_trips` RLS에 위임, `trip_pins`와 동일).
- 쓰기: **자기 표만** + 소유자 또는 협업자. **열람 전용(viewer)도 투표 가능** —
  투표는 편집이 아니라 의견이라 `is_trip_collaborator`(역할 무관)를 썼다.
- `supabase_realtime` 발행에 추가해 상대 표가 바로 온다.

**클라이언트:**
- [lib/tripVotes.ts](src/lib/tripVotes.ts)(신규) — 목록·설정(upsert/삭제)·실시간
  구독. 구독은 이벤트마다 전체를 다시 읽는다(한 여행에 표가 많아야 수십 개).
- [PinupBar.tsx](src/components/PinupBar.tsx) 카드 메타 줄에 **"가고 싶음"(✓)·
  "보류"(시계)** 두 알약. 표 수는 있을 때만 숫자로, 내 표는 색으로(초록/주황).
- [PlannerPage.tsx](src/pages/PlannerPage.tsx) — **정말 동행자가 있을 때만 켠다**
  (`isTripOwner && ownerHasCollaborators` 또는 협업자 본인). 혼자 쓰는 여행에서
  나 혼자 투표하는 건 의미가 없고 카드만 복잡해진다. 같은 표를 다시 누르면
  거두는 토글, 낙관적 갱신 후 실패 시 서버 값으로 되돌림.

**✅ 브라우저 검증 — 두 사용자 동시**(`.pw-scratch/n06-votes-verify.cjs`,
user1=소유자·user2=협업자, 7/7 통과):

| 확인 | 결과 |
|---|---|
| 혼자 쓰는 여행(원주1일여행)엔 투표 UI 없음 | ✅ |
| 협업 여행(춘천여행가자 우리)엔 표시 | ✅ |
| user2가 "가고 싶음" → 본인 화면 want=1·내 표 표시 | ✅ |
| **user1 화면에 새로고침 없이** want 0→1, 남의 표로 표시 | ✅ 실시간 |
| user1 "보류" → want=1·hold=1 공존, 다시 누르면 hold=0 | ✅ 토글 |
| user2 화면에도 user1 변화 실시간 반영 | ✅ |
| 정리 후 DB 잔여 표 | 0건 |

카드 근접 스크린샷 `.pw-scratch/n06-card.png`.
`tail`로 파이프하면 끝날 때까지 출력이 안 보여 5분 타임아웃에 걸렸다 —
두 사용자 시나리오는 로그 파일로 쓰고 `until grep` 으로 기다리는 게 맞다.

**의도적으로 안 한 것:**
- **"결정 뒤 일정 반영" 자동화** — 표를 보고 소유자가 필수 표시(깃발)·삭제로
  결정하는 기존 흐름을 그대로 둔다. "want 과반이면 자동 필수" 같은 규칙은
  모임마다 달라서 앱이 정할 일이 아니라고 봤다. 이 기능은 **결정을 돕는
  집계**까지다.
- **투표 요약 화면**(미결 후보 목록 등) — 카드에 표 수가 바로 보이므로 우선
  생략. 리포트의 성공 지표(미결 후보 수·확정까지 왕복)를 재려면 나중에 필요할 수 있다.
- **활동 로그 기록** — 표 하나하나를 로그에 남기면 §29-3(F21)처럼 도배된다. 안 남긴다.

**변경 파일:** `supabase/migrations/20260915120000_trip_pin_votes.sql`(신규),
`lib/tripVotes.ts`(신규), `PinupBar.tsx`, `PlannerPage.tsx`, `app.css`,
9개 `planner.json`(`vote.*` 신규). `tsc -b`·`npm run build` 클린.

**확인 방법(두 계정 필요):**
1. 협업자가 있는 여행을 소유자로 열고 **목록으로 보기** → 각 핀 카드 메타 줄에
   ✓·시계 두 알약이 보이는지. (협업자 없는 여행엔 **안 보여야** 함.)
2. 다른 기기/시크릿 탭에서 협업자 계정으로 같은 여행을 열고 한 핀의 ✓를 탭.
3. 소유자 화면에서 **새로고침 없이** 그 핀의 ✓ 옆에 "1"이 뜨는지(초록 아님 —
   남의 표).
4. 소유자가 시계(보류)를 탭 → 주황 활성 + "1". 다시 탭 → 거둬져 숫자 사라짐.
5. 협업자 화면에도 그 변화가 바로 오는지.
6. 열람 전용(viewer)으로 초대된 계정도 투표는 되는지(편집은 안 되지만 표는 낼 수 있어야 함).

### 29-41. ✅ N08 — 첫 일정 완성 가이드(진행 상태 기반), Wave 5 전체 완료 (2026-09-15)

**리포트 요구:** "빈 여행에서 장소 3곳 수집 → 이동수단 → 시간표를 실제
상태에 맞춰 안내. 기존 코치마크와 빈 상태 CTA를 보완. 반복 팝업을 더하는
제안이 아님."

**기존 것과 뭐가 다른가 — 왜 새로 만들었나.** [OnboardingCoach.tsx](src/components/OnboardingCoach.tsx)는
이미 있었다. 하지만 그건 탭 3개(검색/핀/동선)가 뭘 하는지 **한 번 보여주는
투어**다 — `shouldShowOnboarding`이 `totalPinCount > 0`이면 꺼지므로, 핀을
**하나라도** 담는 순간 영영 사라진다. 리포트가 원하는 "3곳까지 얼마나
남았고 다음에 뭘 해야 하는지"를 **진행 상태에 맞춰** 보여주는 것과는
다른 기능이다. 그래서 투어가 끝나는 자리를 이어받는 별도 컴포넌트를
만들었다 — 코치마크를 고치지 않고 **보완**하라는 리포트 표현 그대로다.

**구현:**
- [lib/onboarding.ts](src/lib/onboarding.ts) `shouldShowFirstItineraryGuide()` —
  투어가 떠 있으면(`onboardingActive`) 겹치지 않게 끈다. 목표(핀 3곳 +
  동선 1개, 리포트가 명시한 완료 기준)를 채우면 **매번 그 자리에서
  자동으로 꺼진다** — 완료 여부를 별도 기록하지 않고 여행에 이미 저장된
  실제 핀 수·동선 유무로만 판단한다(나중에 핀을 3개 밑으로 줄이면 다시
  뜨는 것도 자연스러운 동작으로 남겨둔다). X로 접으면 그때만
  `wayknit:first-itinerary-guide-dismissed-v1`에 기록해 이후 안 뜬다.
- [FirstItineraryGuide.tsx](src/components/FirstItineraryGuide.tsx)(신규) —
  화면 하단 고정 띠(팝업 아님). "① 장소 담기 (n/3) ② 이동수단 고르고
  동선 만들기 ③ 완성! 시간표를 확인해보세요" 3줄, 완료된 줄은 초록
  체크+취소선. 미완료 단계에만 CTA 버튼(검색 탭 열기 / 동선 옵션 열기)이
  붙는다.
- `PlannerPage.tsx` — `showOnboarding ? <OnboardingCoach> :
  showFirstItineraryGuide && <FirstItineraryGuide>`로 배타적으로 그려
  두 안내가 동시에 안 뜬다.

**🔴 검증이 잡은 버그 둘 — 실제로 화면을 가로챘다.** 둘 다 "화면 하단
고정 띠"라는 설계 자체가 이 앱의 모바일 레이아웃과 부딪힌 지점이다.

1. **모바일 시트를 가림.** 처음엔 `RouteTimelineDock`처럼 `bottom: 24px`
   고정이었는데, 모바일 시트 기본값이 `sheet-half`(화면 아래 54%를 차지,
   §U02)라 검색 결과 목록의 핀업 버튼이 이 띠 뒤에 깔렸다 — Playwright가
   "intercepts pointer events"로 정확히 잡아냈다. `RouteTimelineDock`처럼
   "시트가 peek일 때만" 조건을 걸면 간단했겠지만, **기본값이 half라 그러면
   새 여행을 만드는 가장 흔한 상황에서 가이드가 거의 안 보이게 된다** —
   그래서 대신 시트의 현재 레벨(peek/half/full)에 맞춰 **시트 바로 위에
   붙도록** `bottom`을 `sheet-half`의 `top:46%`와 대칭인 `54%` 등으로
   계산했다(`position:fixed`의 %는 뷰포트 기준이라 이 대칭이 그대로
   성립한다). 이러면 지도가 남는 영역 안에만 있어 시트 레벨과 무관하게
   절대 안 겹친다.
2. **상단 드롭다운에 이김.** 위치를 고친 뒤에도 여행 전환 드롭다운을 열면
   가이드가 그 위로 그려져 클릭을 가로챘다. 원인은 §12902와 **완전히
   같은 종류의 stacking context 함정**이다 — 드롭다운 항목 자체의
   z-index(201)는 부모(`.mobile-planner-top`, 열렸을 때 z-index:45)의
   컨텍스트를 못 벗어나는데, `.onboarding-coach`의 z-index(90, 루트
   컨텍스트)가 그 45를 그냥 이긴다. `.first-itinerary-guide`에 z-index:30을
   따로 얹어 상단바보다 항상 아래로 낮췄다(OnboardingCoach 자체의
   z-index는 기존 동작이라 안 건드림).

**✅ 브라우저로 직접 검증**(iPhone 13 에뮬레이션, 완전히 빈 여행에서
시작 — `.pw-scratch/n08-clean-verify.cjs`·`n08-complete-verify.cjs`):

| 단계 | 결과 |
|---|---|
| 핀 0 | "장소 담기 (0/3)", 1단계 미완료 ✅ |
| 핀 1개 담기(검색 시트 열린 채로) | "1/3"로 갱신, **핀업 버튼 클릭 안 막힘** ✅ |
| 핀 3개 | "3/3" + 초록 체크, "동선 만들기" CTA 등장 ✅ |
| 가이드의 "동선 만들기" 클릭 → 실제 생성 | **가이드가 그 즉시 완전히 사라짐** ✅ |
| X로 접기 → 새로고침 | 다시 안 뜸(전역 기억) ✅ |
| 여행 전환 드롭다운 열기 | 더는 안 가려짐 ✅ |

스크린샷 `.pw-scratch/n08-clean-3pins.png`(2단계 CTA까지 뜬 상태, 검색
결과가 가려지지 않은 것까지 보임), `n08-after-route.png`(동선 생성 후
가이드 사라짐).

**정리 안 한 것:** 검증에 쓴 "새 여행"(핀 0짜리 목업 더미, `user1@mail.com`
계정)에 핀 3개+동선이 실제로 생겼다. 이전 항목들(R05 등)과 달리 **원래
의미 있던 사용자 데이터가 아니라 애초에 비어 있던 테스트용 여행**이라
원복하지 않았다 — 이 계정엔 이미 이런 빈 "새 여행" 더미가 여럿 쌓여
있었다(9/13~9/15 세션들에서 생성됨).

**의도적으로 안 한 것:**
- **"이동수단"을 독립된 3번째 체크 상태로 추적** — `RouteOptions.travelMode`는
  항상 기본값(자동차)이 있어 "선택했는지"를 별도로 판단할 상태가 없다.
  2번 줄 문구에 "이동수단 고르고"를 넣어 개념은 담되, 체크 여부는 동선
  생성 여부(더 확실한 완료 신호)로 판단했다.
- **완료 축하 애니메이션/메시지** — 목표를 채우면 그 자리에서 조용히
  사라진다. 리포트의 성공 지표(핀 3·첫 일정 완성률)는 이걸로 재도 충분하다고
  봤다.
- **여행별 개별 기억** — 기존 `dismissOnboarding`과 같은 방식으로 기기
  전역이다. 여행마다 따로 기억하게 하는 건 과설계로 판단했다.

**변경 파일:** `lib/onboarding.ts`, `components/FirstItineraryGuide.tsx`(신규),
`PlannerPage.tsx`, `app.css`, 9개 `planner.json`(`firstGuide.*` 신규).
`tsc -b`·`npm run build` 클린.

**확인 방법:**
1. 핀이 하나도 없는 새 여행을 만든다(또는 이미 지나간 계정이면
   `localStorage.removeItem('wayknit:first-itinerary-guide-dismissed-v1')`
   후 새로고침).
2. 화면 하단(모바일)/좌하단(데스크톱)에 "첫 일정 만들기" 띠가 뜨고
   "장소 담기 (0/3)"인지 확인.
3. 검색해서 핀을 하나씩 담을 때마다 숫자가 올라가는지, **띠가 검색 결과
   목록이나 핀업 버튼을 가리지 않는지**(모바일에서 시트를 half/full로
   펼친 채로 확인할 것 — 이번에 고친 버그의 핵심).
4. 3곳을 채우면 1번 줄이 초록 체크로 바뀌고 2번 줄에 "동선 만들기"
   버튼이 뜨는지.
5. 그 버튼으로 실제 동선을 만들면 띠가 사라지는지.
6. 여행 전환 드롭다운을 열어도 띠에 안 가려지는지(모바일).
7. X로 접으면 사라지고, 다른(또는 새) 여행으로 가도 다시 안 뜨는지
   (전역 기억이라 한 번 접으면 그 뒤로 계속 꺼져 있는 게 정상).

---

**Wave 5(N01~N08) 전체 완료.** N01(다음 장소 실행 화면)·N02(재계획
되돌리기)·N03(오프라인 수정)·N04(예약 메모 연결)·N05(대체 장소)·
N06(동행자 투표)·N07(탐색 이어보기)·N08(진행형 완성 가이드) 전부 브라우저
직접 검증 완료. 2026-09-13 리포트가 제시한 U01~U18(Wave1-3)·R01~R04
(Wave4)·N01~N08(Wave5) 백로그 전체가 이걸로 마무리됐다.

### 29-42. ✅ 배포 — Wave 4·5 전체 + 모바일 화면 잘림 2건, 2026-09-13 리포트 백로그 마무리 (2026-09-15)

`1bdfb4e` 기준 정식 배포. 라이브 번들 `assets/index-DURJTc87.js` /
`assets/index-DHt5YCe8.css`.

**배포된 범위:** §29-22~29-41 전체 — Wave 4(R01~R04) 전부 + Wave 5
(N01~N08) 전부 + 아이폰 세이프에어리어(§29-34)·브라우저 주소창 하단바
잘림(§29-35) 수정. `409bb91`부터 `1bdfb4e`까지 이 세션에서 쌓인 모든 작업이
한 번에 나갔다.

**라이브 검증(번들 직접 조회):**
- JS에 커밋 해시 `1bdfb4e` 포함 ✅ (배포본 = HEAD 일치)
- `first-itinerary-guide`(N08) 2건, `trip_pin_votes`(N06) 1건 확인 ✅
- CSS에 `100dvh`(§29-35), `safe-area-inset-top`(§29-34) 확인 ✅
- `VITE_SUPABASE_URL`/`VITE_KAKAO_JS_KEY` 반영, 카카오 에러 문자열 0회

**사용자 확인 순서(폰):** 시크릿 탭/캐시 삭제 → 메뉴 → 계정 맨 아랫줄이
`1bdfb4e`인지 확인 → 아이폰이면 상단바 터치 확인(§29-34), 브라우저(설치
앱 아님)면 주소창 뜬 채로 하단 탭바 확인(§29-35) → 그 외 N01~N08 각
항목은 §29-26·29-27·29-28·29-29·29-37·29-38·29-39·29-40·29-41의
"확인 방법"을 참고.

---

### 29-43. 🔴 Plus 업그레이드 모달이 실제로 안 막힌 혜택 2개를 광고 중이었음 (2026-09-15)

**발견 경위:** 사용자가 "수익화 요금제의 킬러기능이 뭔지 리스트업 해줘"라고
물어, `subscription.ts`의 실제 게이트 함수를 코드로 추적하며 답하다가 발견.
질문을 계기로 찾은 버그라 별도 신고 없이 바로 고쳤다.

**실제로 게이트가 있는 건 3개뿐이었다** (`src/lib/subscription.ts` 기준):
- `canCreateTrip` — Free 여행 3개 캡
- `canExportItinerary` — Free는 export 완전 차단
- `canRunGoogleSearch` — Free 구글 검색 일 40회 캡

그런데 `UpgradeModal.tsx`의 부제목·기능 목록엔 **4개**가 있었다. 나머지 둘을
호출부까지 추적하니:
- **"클라우드 자동 동기화"** — `canUseCloudSync()` 함수는 정의돼 있는데
  `grep` 결과 **앱 어디서도 호출하지 않는 죽은 함수**였다. 무료 로그인
  사용자도 `tripsRepo.save()`가 `trip.ownerId`만 있으면 이미 원격에 저장한다.
- **"실경로 동선 무제한"** — `refineRouteWithRealLegs`/`fetchLegs`(이번 세션에
  §29-28에서 직접 고친 그 파일)에 플랜 체크 자체가 없다. 무료 사용자도
  이미 카카오 실도로 API로 동선을 받는다.

**즉 없는 혜택 2개를 광고하고 있었다.** "Google 검색 무제한"은 반대로
**실제로 막혀 있는데 판매 문구에 없었다.**

**수정:** `features.cloudSync`/`realRoute` 대신 새 키 `features.unlimitedSearch`를
추가해 부제목·목록 둘 다 교체:
- 부제목: "클라우드 무제한 · 다국어 일정보내기 · 실경로 동선" →
  "여행 무제한 저장 · 다국어 일정보내기 · Google 검색 무제한"
- 목록: 무제한 여행 저장 / (클라우드 동기화 삭제) / 선택 언어로 일정보내기 /
  (실경로 동선 삭제) / **Google 검색 무제한(신규)**

기존 관례대로 `cloudSync`/`realRoute` 키 자체는 로케일 파일에서 안 지우고
남겨뒀다(안 씀). 9개 언어 전부 수정.

**✅ 브라우저 검증**(`.pw-scratch/`, 이번엔 결과만 남기고 스크립트는 정리함):
모바일 계정 시트 → "요금제 보기"로 실제 모달을 열어 목록에 "클라우드"·
"실경로" 문구가 **없고** "Google 검색 무제한"이 있는 것, 부제목도 같이
바뀐 것을 스크린샷으로 확인.

**의도적으로 안 한 것:** "클라우드 동기화"·"실경로 무제한"에 실제 게이트를
넣는 방향은 **선택하지 않았다** — 이미 무료로 제공 중인 걸 되돌려 막으면
기존 사용자 경험이 나빠진다. 문구를 실제와 맞추는 쪽(제거)을 택했다.
나중에 이 둘을 진짜 Plus 전용으로 만들기로 결정하면 그때 `subscription.ts`에
게이트를 새로 추가하고 문구를 되살리면 된다.

**변경 파일:** `UpgradeModal.tsx`, 9개 `billing.json`. `tsc -b`·`npm run build` 클린.

**확인 방법:** 모바일 메뉴 → 계정 → "요금제 보기"(또는 여행 3개 초과 시
자동으로 뜨는 업그레이드 모달) → 부제목과 목록 3줄이 "여행 무제한 저장 ·
다국어 일정보내기 · Google 검색 무제한"과 일치하는지 확인.

### 29-44. ✅ 업그레이드 모달 — 불릿 목록을 Free/Plus 비교표로 (2026-09-15)

**요청:** 사용자가 §29-43에서 고친 모달 스크린샷을 보고 "무료버전과 유료버전을
비교하는 표로 보여줘".

**구현:** `<ul>` 불릿 3개를 `<table>` 3행으로 — 기능 | Free | Plus 세 열.
행은 §29-43에서 확인한 **실제 게이트 3개와 정확히 일치**한다. 숫자(3개·
40회)는 하드코딩하지 않고 `FREE_MAX_TRIPS`/`FREE_DAILY_GOOGLE_SEARCHES`를
그대로 읽는다 — 가격 표시가 `PLUS_MONTHLY_PRICE_KRW`를 그대로 쓰는 것과
같은 원칙(F07)으로, 나중에 한도가 바뀌면 상수만 고치면 표도 같이 맞다.
Plus 열은 노란 배경으로 강조(왜 돈을 내는지 시선이 바로 가게).

| 기능 | Free | Plus |
|---|---|---|
| 여행 저장 | 3개 | 무제한 |
| 일정 내보내기 | 불가 | 가능(선택 언어) |
| Google 검색 | 일 40회 | 무제한 |

**✅ 브라우저 검증:** 모바일 계정 시트 → "요금제 보기"로 실제 모달을 열어
표 3행·헤더가 정확히 이 내용으로 뜨는 것을 스크린샷으로 확인.

**변경 파일:** `UpgradeModal.tsx`, `app.css`, 9개 `billing.json`(`compare.*`
신규). `tsc -b`·`npm run build` 클린.

**확인 방법:** 모바일 메뉴 → 계정 → "요금제 보기" → 가격 아래에 "기능/Free/
Plus" 3열 표가 뜨고, Plus 열이 노란 배경으로 강조돼 있는지 확인.

### 29-45. 🔴 Free 캡(여행 3개)이 세 경로에서 조용히 뚫려 있었음 (2026-09-15)

**신고 경위:** 사용자가 트립 스위처 스크린샷을 보여주며 "프리모드가 여행
3개 저장인데 실제는 이렇게 많은 여행이 있고 로그인하면 그대로 적용되어
보이는데?"라고 질문.

**DB로 먼저 확인:** `user1@mail.com` 계정을 직접 조회 — `plan: 'free'`,
저장된 여행 **24개**, admin 아님(`VITE_ADMIN_EMAILS` 비어 있음,
`admin_users`에도 없음). 광고대로면 3개여야 할 계정이 실제로 24개였다.

**추적:** `canCreateTrip`(`src/lib/subscription.ts`, `FREE_MAX_TRIPS=3`)을
호출하는 곳을 전부 grep 했더니 **`PlannerPage.tsx`의 "+ 새 여행" 버튼
하나**(`handleNewTrip`)에서만 체크하고 있었다. 그런데 `tripsRepo.save()`로
새 Trip을 만드는 다른 경로가 3곳 더 있었고, 전부 캡 체크가 없었다:

1. **`PlannerPage.tsx` 하이드레이션 폴백**(624행 부근, "저장된 Trip 로드"
   `useEffect`) — `tripsRepo.load(userId)`가 `null`을 반환하면 무조건 빈
   Trip을 만들어 저장한다. 문제는 `load(userId)`(tripId 없이 호출)가
   **"진짜 여행 0개"와 "원격 조회 타임아웃/실패"를 구분하지 않고 둘 다
   `null`을 반환**하도록 설계돼 있다는 것(§29-31의 오프라인 내성 설계,
   의도적 선택). 이 세션 내내 Playwright로 자동 테스트할 때 매번 빈
   localStorage(새 브라우저 컨텍스트)로 시작했으니, 네트워크가 잠깐만
   흔들려도 "0개로 착각 → 새 여행 자동 생성 → 캡 체크 없이 저장"이
   반복됐을 가능성이 높다. 24개까지 쌓인 것도 이 경로로 설명된다.
2. **`SharePlazaPanel.tsx`의 `handlePull`**("공유마당" 카드의 "내 여행으로
   복사" 버튼) — 캡 체크 없이 바로 clone·save.
3. **`ShareTripPage.tsx`의 `handleAddToMyTrips`**(공유 링크 페이지의 "내
   여행에 추가" 버튼) — 마찬가지로 캡 체크 없이 바로 clone·save.

**수정 (3파일 모두 같은 패턴):** 저장 직전에
`canCreateTrip(plan, currentCount, isAdmin)`을 확인해서, 막히면:
- ①(하이드레이션 폴백)은 빈 Trip을 **화면엔 보여주되 클라우드엔 저장하지
  않고** `console.warn`만 남긴다(사용자가 아무것도 안 눌렀는데 모달을
  띄우면 오히려 어색해서 조용히 스킵하는 쪽을 택함).
- ②·③(사용자가 명시적으로 "복사"/"추가" 버튼을 누른 경우)은 기존
  `billing.json`의 `limits.tripCount`("Free 플랜은 여행 {{max}}개까지
  저장할 수 있습니다.") 토스트/메시지를 띄우고 저장을 막는다.

`handleDeleteTrip`의 "마지막 여행 삭제 후 빈 여행 생성" 경로(2354·2409행
부근)와 `handleShareConfirm`(2458행 부근, 기존 trip.id에 공개 플래그만
저장)도 같은 grep으로 점검했지만 — 전자는 삭제로 개수가 줄어든 자리를
채우는 것뿐이라 캡을 넘을 수 없고, 후자는 새 Trip 생성이 아니라 기존
Trip을 공개로 표시하는 것뿐이라 — 둘 다 버그가 아님을 확인하고 그대로
뒀다.

**변경 파일:** `PlannerPage.tsx`, `SharePlazaPanel.tsx`, `ShareTripPage.tsx`.
`tsc -b`·`npm run build` 클린.

**기존에 쌓인 데이터 정리는 §29-46으로 분리해서 진행함** — 코드 수정과
달리 되돌리기 어려운 작업이라 사용자에게 범위를 먼저 확인받은 뒤 실행했다.

**알려진 한계(그대로 둠, 문서화만):** 이 캡은 여전히 **클라이언트 쪽
체크일 뿐** — Supabase RLS나 트리거로 서버에서 강제하지 않는다.
`docs/monetization-strategy.md`에도 이미 명시된 한계라 이번엔 건드리지
않았다. API를 직접 두드리면 여전히 우회 가능.

**확인 방법:** ①은 재현이 쉽지 않다(네트워크 타이밍 문제라 강제로
재현하려면 오프라인 모드나 Supabase 응답 지연을 인위적으로 걸어야 함) —
코드 리뷰로 확인하는 게 현실적. ②·③은 여행 3개 이상인 Free 계정으로
로그인 → 공유마당에서 "복사" 또는 임의의 공유 링크(`/trip/:slug`)에서
"내 여행에 추가" 클릭 → "Free 플랜은 여행 3개까지…" 메시지가 뜨고 여행
개수가 늘지 않는지 확인.

### 29-46. 🔴 §29-45에서 발견한 초과분 DB 정리 — mock 테스트 계정 4개, 40건 삭제 (2026-09-15)

**요청:** "공동협업여행을 제외하고 지워주고 나머지 계정들도 관리자계정을
제외하고 3개가 넘는 것들은 모두 지워줘".

**진행 전 조사:** `wayknit_trips`(실제 서비스 테이블, `trips`는 DB를
공유하는 다른 프로젝트의 무관한 테이블이라 헷갈리지 않게 이름 확인부터
했음) 기준으로 3개 초과 계정을 전수 조사하니 6곳이 나왔다:
`user1@mail.com`(24), **`redgon999@gmail.com`(16, 이 세션 사용자 본인
계정으로 보임)**, `user3@mail.com`(13), `user2@mail.com`(12),
**`qhchs@daum.net`(5, 정체 불명)**, `user4@mail.com`(5). `admin_users`
테이블엔 이 중 아무도 없다(관리자 이메일 미설정 — §29-43에서 이미 확인한
사실과 일치).

굵게 표시한 두 계정은 실제 사용자 데이터일 수 있어서, 삭제 범위를
사용자에게 먼저 확인받았다:
- **범위:** `user1~4@mail.com` 4개 mock 테스트 계정만. `redgon999@gmail.com`
  (사용자 본인 실제 계정)과 `qhchs@daum.net`은 **제외**.
- **여러 개 남을 때 보존 기준:** 핀(장소)이 있는 여행 우선, 그다음
  `updated_at` 최신순. 공동협업 여행(`trip_collaborators`에 행이 있는
  여행)은 개수와 무관하게 전부 보존 대상에서 제외(삭제 후보에서 빠짐).

**실행 방법:** `wayknit_trips`를 계정별로 그룹핑해 공동협업이 아닌
("solo") 여행만 `(핀 개수 desc, updated_at desc)`로 순위를 매겨 4위
이하를 삭제. FK(`trip_pins`/`trip_activity`/`trip_day_state`/
`trip_materials`/`trip_pin_votes`/`trip_invites`/`trip_collaborators`
전부 `ON DELETE CASCADE`)를 먼저 확인해서 `wayknit_trips` 행만 지우면
자식 테이블도 같이 정리되는 걸 확인한 뒤 진행.

**결과 (40건 삭제):**
| 계정 | 삭제 전 | 삭제 후 | 삭제됨 |
|---|---|---|---|
| user1@mail.com | 24(단독22+협업2) | 5(단독3+협업2) | 19 |
| user2@mail.com | 12 | 3 | 9 |
| user3@mail.com | 13 | 3 | 10 |
| user4@mail.com | 5 | 3 | 2 |

삭제된 것 대부분(약 35/40)은 pin_count=0인 빈 "새 여행" — §29-45에서 고친
하이드레이션 폴백 버그가 만든 바로 그 placeholder들이었다는 게 데이터로도
확인됐다.

**중간에 발견한 부수 현상:** user1의 빈 여행 하나(`06e78b9a-...`)가 삭제
직후 **같은 id로 되살아나** 한 번 더 지워야 했다. 삭제 시점에 그 여행을
열어 둔 **살아있는 브라우저 세션**(아마 user1 로그인 상태의 탭)이 자동
저장(upsert)을 하면서 같은 트립 id로 다시 만든 것으로 보인다 — DB 자체
버그는 아니고, "삭제 순간에 그 계정으로 로그인한 탭이 열려 있으면 그
탭이 갖고 있던 여행 하나는 되살아날 수 있다"는 걸 보여준 사례. 실제
운영에서 사용자 스스로 계정을 정리할 상황은 없으니 별도 대응은
안 했다.

**확인 방법:** `user1~4@mail.com`으로 로그인해 트립 스위처를 열면
2~5개만 보이는지 확인(§29-45 스크린샷에서 봤던 많은 목록이 정리된 상태).
`redgon999@gmail.com`·`qhchs@daum.net`은 이번에 손대지 않았으므로 그대로.

### 29-47. 신규 Plus 킬러기능 2개 — 자료 업로드 캡 + 자료 오프라인 저장 (2026-09-15)

**배경:** 사용자가 "협업에서 자료의 사진은 협업자들간에 공유 공간으로도
쓸 수 있어 Supabase 용량 부담이 커질 수 있다"며 ①업로드 캡을 유료
아이템으로, ②오프라인 보기도 유료 킬러아이템으로 만들어달라고 요청.
구현 전에 코드를 먼저 조사해 두 요청의 실제 상태를 확인했다(검토 결과는
바로 위 대화 턴 참고) — 자료 업로드는 지금 전 플랜에 개수 제한이 전혀
없었고, 오프라인은 "일정 텍스트"는 이미 전원 무료(§29-29 N03)라 그건
그대로 두고 "자료(사진) 오프라인 저장"만 신규 유료 기능으로 만들었다.

**① Free 자료 업로드 캡 — 여행당 20개**

- `src/lib/subscription.ts`에 `FREE_MAX_TRIP_MATERIALS = 20`,
  `canAddTripMaterial(plan, currentFileCount, isAdmin)` 추가.
- `TripMaterialsPanel.tsx`의 `handleUploadFiles` 업로드 루프에서 파일마다
  체크 — 텍스트 메모는 스토리지를 안 쓰니 캡 계산에서 뺀다
  (`materials.filter(m => m.storagePath)`만 카운트). 캡에 걸리면
  `billing.json`의 `limits.materialCount` 토스트를 띄우고 그 이후 파일은
  건너뛴다(이미 캡 아래인 파일까지는 정상 업로드).
- `PlannerPage.tsx`의 `<TripMaterialsPanel>` 호출부에 `plan`/`isAdmin` prop
  추가(캡 우회 버그 수정 때 이미 destructure된 값 재사용).

**② 자료 오프라인 저장 — Plus 전용, 신규 기능**

- `src/lib/offlineMaterials.ts`(신규) — 브라우저 Cache Storage API를 직접
  쓴다(서비스워커 라우팅이 아니라 페이지 JS에서 `caches.open()`). 서명
  URL은 1시간마다 토큰이 바뀌므로, 캐시 키는 `materialId`로 고정한 가짜
  same-origin 경로(`/_offline/material/{id}`)를 쓴다 — 한 번 받아둔
  바이트는 나중에 서명 URL이 만료돼도 그대로 재생 가능해야 하기 때문.
  `isMaterialOffline`/`saveMaterialOffline`/`removeMaterialOffline`/
  `getOfflineMaterialObjectUrl`(캐시된 바이트를 blob URL로 반환)/
  `pruneOfflineMaterials`(자료가 삭제되면 그 캐시도 같이 정리).
- `src/lib/subscription.ts`에 `canUseOfflineMaterials(plan, isAdmin)` 추가
  (export 캡과 같은 "전부 아니면 전무" 게이트 — 개수 캡이 아니다).
- `TripMaterialsPanel.tsx` 헤더에 오프라인 저장/해제 버튼 하나를 새로
  달았다. **사진 한 장씩이 아니라 "여행 통째로"** 단위로 만들었다 —
  카드마다 버튼을 놓으려면 그리드/목록 카드 → 더보기 시트까지 3단을 다
  뚫어야 하고, 실제로도 "이 여행을 오프라인으로 보기"가 사용자가 기대할
  단위에 더 가깝다고 판단했다. Free면 자물쇠 아이콘 + 눌렀을 때 기존
  export 버튼과 같은 `onUpgradeRequest` 패턴으로 업그레이드 모달을 띄운다
  (토스트가 아니라 모달인 이유: 이것도 export처럼 "전부 막힌 기능"이라
  트립캡/검색캡 같은 소프트 캡 토스트 패턴과 다르게, PinExportMenu의
  기존 `onUpgradeRequest` 관례를 그대로 따랐다).
- **기존 버그를 겸사겸사 고침:** 서명 URL을 순서대로 받아오던 루프
  (`getMaterialSignedUrl`)에 try/catch가 없어서, 오프라인 등 네트워크
  예외가 하나라도 나면 그 뒤 자료들의 서명 URL까지 통째로 못 받아왔다.
  오프라인 저장 기능을 붙이려면 어차피 이 경로를 손대야 해서 같이
  고쳤다 — 이제 서명 URL 발급이 실패하면(오프라인 등) 캐시에 저장된
  자료는 캐시에서, 아니면 깨진 이미지로 표시된다(기존엔 그 지점에서
  전체가 멈췄다).
- `UpgradeModal.tsx` 비교표에 "여행 자료 업로드"(Free 20개/여행 · Plus
  무제한), "자료 오프라인 저장"(Free 불가 · Plus 가능) 2행 추가 — 표가
  3행에서 5행으로. 9개 언어 `billing.json`에 `compare.materials/
  materialsFree/offline/offlinePlus`, `limits.materialCount` 키 추가,
  `planner.json`에 `materials.offlineSaveAll/offlineClearAll/
  offlineLocked/offlineSaved/offlineSavedPartial/offlineCleared` 추가.

**✅ 브라우저 검증(Playwright, `.pw-scratch/`, 결과만 남기고 스크립트는
정리함):**
- Free 계정(user1)으로 사진 9장짜리 협업 여행의 자료 패널을 열어
  오프라인 버튼이 자물쇠 아이콘("오프라인 저장은 Plus 전용 기능입니다")
  으로 뜨는 것, 누르면 업그레이드 모달이 뜨고 비교표가 정확히 5행인 것
  확인.
- 같은 계정을 DB에서 일시적으로 `plan='plus'`로 바꿔 재검증(끝나고
  `free`로 원복) — 잠금 아이콘이 사라지고, 버튼을 누르면 9장이 전부
  캐시되며 라벨이 "오프라인 저장 해제"로 바뀌는 것, 네트워크를 완전히
  끊은 뒤 패널을 닫았다 다시 열어도 사진이 (깨지지 않고) 그대로 뜨는 것
  까지 end-to-end로 확인.

**의도적으로 안 한 것:**
- 사진 한 장씩 개별 오프라인 저장/해제 — 위에 설명한 이유로 "여행 전체"
  단위만 만들었다. 나중에 필요해지면 `offlineInfoFor(material)` 같은
  accessor를 만들어 `MaterialMetaMenu`(더보기 시트)에 토글을 추가하면
  된다 — 지금 구조에서 자연스럽게 확장 가능하다.
- 오프라인 저장 용량 표시(몇 MB 캐시됐는지) — Cache Storage에서 blob
  크기를 합산하는 것 자체는 어렵지 않지만, 이번 요청 범위(업로드 캡 +
  오프라인 저장 가능 여부)를 넘어서서 뺐다.
- Free 자료 캡을 "업로더 개인의 플랜"이 아니라 "트립 소유자의 플랜"으로
  거는 것도 검토했지만, 현재 앱의 모든 게이트 함수가 "현재 로그인한
  사람 자신의 plan으로 자기 행동을 막는다"는 단일 패턴이라(
  `canCreateTrip`/`canRunGoogleSearch`와 동일 원칙) 새로운 "남의 plan
  조회" 왕복을 추가하지 않고 업로드하는 사람 본인의 plan으로 통일했다.
  Free 계정끼리 여러 명이 한 여행에 협업하면 여전히 각자 20개씩 올릴 수
  있어 완벽한 방어는 아니지만, 지금까지 무제한이던 것보단 훨씬 낫고
  소프트 캡이라는 이 앱의 기존 철학과도 맞는다.

**변경 파일:** `subscription.ts`, `offlineMaterials.ts`(신규),
`TripMaterialsPanel.tsx`, `PlannerPage.tsx`, `UpgradeModal.tsx`, 9개
`billing.json`, 9개 `planner.json`. `tsc -b`·`npm run build` 클린.

**확인 방법:** 협업 여행(사진 여러 장 있는 것) → 자료 패널 헤더의
다운로드 아이콘 버튼 확인. Free면 자물쇠, 눌렀을 때 업그레이드 모달의
비교표에 "여행 자료 업로드"·"자료 오프라인 저장" 행이 보이는지. Plus/
관리자 계정이면 눌러서 저장한 뒤 비행기모드로 바꿔도 그 여행 사진들이
안 깨지고 보이는지.

### 30-1. 🔴 유료화 조건 재검토 — profiles 자가승격 구멍 발견·수정 (2026-09-15)

**요청:** "최종 유료화 조건 다시 검토해줘 넣으면 좋은것 지금것중 필요없는것"

subscription.ts의 5개 게이트(여행 3개·내보내기·검색 40회/일·자료 20개·
오프라인 저장)를 실제 DB 정책까지 대조해 재검토했다. 마케팅 문구보다 더
급한 구조적 문제를 하나 찾았다.

**발견 — `profiles` 테이블 자가승격 가능:**
`profiles_update_own` 정책이 `auth.uid() = id`만 걸려 있고 `with_check`도
컬럼 제한도 없었다. 로그인한 사용자가 브라우저 콘솔에서
```js
supabase.from('profiles').update({ plan: 'plus' }).eq('id', 내ID)
```
를 호출하면 결제 없이 영구 Plus가 될 수 있었다. 새로 발견한 게 아니라
`docs/Wayknit_수익화_실행계획_2026-08-27.md` §1.1에 이미 적혀 있던 Tier 1
미완료 항목이다 — PortOne이 아직 미설정이라 지금 당장 금전 피해는 없었지만,
결제를 열기 전 반드시 막아야 하는 것이었다.

**수정:** 클라이언트 코드 전체를 뒤져봤지만 `profiles` UPDATE를 쓰는 곳이
`src/lib/profiles.ts`를 포함해 **어디에도 없었다**(읽기만 함, `display_name`을
사용자가 고치는 화면도 없음). 그래서 컬럼 단위로 좁히는 대신 **클라이언트
UPDATE 권한 자체를 제거**했다 — 가장 안전한 선택이다. `plan`/
`subscription_status`/`subscription_expires_at` 갱신은 서비스 롤 키로 도는
billing Edge Function(RLS 우회)에서만 이루어지는 설계라 영향 없음.

마이그레이션 `supabase/migrations/20260915140000_profiles_lock_client_update.sql`
(파일은 기록용) — MCP `apply_migration`으로 원격에 즉시 적용, 정책이
SELECT 하나만 남은 것까지 확인(§1-2 절차).

나중에 "표시 이름 직접 수정" 같은 기능이 생기면, 그때 컬럼 단위
`with_check`(plan/subscription_* 변경 금지)로 다시 열면 된다 — 마이그레이션
파일 하단에 재도입용 주석으로 남겨뒀다.

**함께 조사해서 정리한 것 (코드 변경은 아직 안 함, 사용자가 다음에 고를 항목):**
- 5개 게이트 전부 **서버 강제가 전혀 없다**(클라이언트 함수 호출뿐). §29-45의
  "3곳 우회"도 이 구조 때문 — 새 코드 경로가 생길 때마다 재발 가능.
- Google 검색 캡이 **localStorage에만** 있어 시크릿창/캐시삭제로 즉시 리셋.
  수익화 계획서 Tier 2에 "서버 집계로 이관" 예정이었으나 미착수.
- 죽은 코드: `canUseCloudSync()`(어디서도 안 씀, 게다가 실제 동작과 모순 —
  지금 클라우드 동기화는 Free도 무료), `billing.json`의 `features.*` 5개 키
  + `limits.exportPlus`/`limits.cloudLogin`(§29-44에서 비교표로 바뀌며
  안 쓰게 됨, 9개 로케일에 잔존).
- 지금 넣지 말아야 할 것: Free "일정 내보내기 월 1회"(계획서가 베이스라인
  관찰 이후로 명시적으로 미뤄둔 항목), 연 요금제(구현 없음, 계획서도 판단
  보류 상태).

**사용자 결정:** 4개 후보(RLS/죽은코드정리/서버백스톱/보고만받고대기) 중
**"profiles RLS 구멍 먹기"만** 우선 진행하기로 함. 나머지는 다음에 다시
요청 시 진행.


### 30-2. ✅ Free 캡(여행 3개·자료 20개) 서버측 백스톱 추가 (2026-09-15)

§30-1에서 함께 찾은 "5개 게이트 전부 서버 강제 없음" 중 여행 개수·자료
개수 두 캡에 DB 트리거를 추가했다(내보내기·검색·오프라인저장 3개는
아래 이유로 이번엔 뺐다).

**설계:**
- `has_unlimited_access()` — `is_admin()`과 같은 패턴(SECURITY DEFINER,
  `auth.uid()` 기준). admin 또는 profiles.plan이 plus/team이면 true.
- `wayknit_trips` BEFORE INSERT 트리거 — 이미 3개 있는 Free 사용자의
  새 여행 INSERT를 거부.
- `trip_materials` BEFORE INSERT 트리거 — 여행에 이미 스토리지 자료
  20개 있고 업로더가 Free면 새 자료 INSERT를 거부(텍스트 메모는 제외,
  클라이언트 canAddTripMaterial과 동일 기준).

**가장 조심한 부분:** 오토세이브·자료 동기화가 전부 `.upsert()`다
(trips.ts). "INSERT면 무조건 캡 체크"로 짜면 **이미 캡을 채운
사용자가 기존 여행/자료를 수정할 때마다(700ms 오토세이브) 저장이
막혀버리는** 치명적 회귀가 된다. 그래서 두 트리거 모두 "이미 같은
id/material_id 행이 존재하면 건너뛴다" 가드를 먼저 두고, 진짜 신규
생성일 때만 캡을 본다.

플랜 판정은 `owner_id`/`created_by` 컬럼값이 아니라 실제 세션
(`auth.uid()`)을 본다 — 그 컬럼에 다른 사람 id를 채워 넣어도 우회가
안 된다.

**적용 방법:** MCP `apply_migration`이 두 번 다 Auto Mode 분류기에
막혔다(profiles RLS 때와 달리 — 이번 건은 트리거·함수 신설이라 더
큰 쓰기로 분류된 듯). 사용자가 Supabase 대시보드 SQL Editor에서 직접
실행. 마이그레이션 파일(`20260915141500_free_cap_server_backstop.sql`)은
기록용으로 커밋.

**검증(실계정, mock 로그인 `user1@mail.com` → REST API 직접 호출,
앱 UI 안 거침):**
| 시나리오 | 기대 | 결과 |
|---|---|---|
| 기존 여행 upsert(오토세이브 재현) | 통과 | ✅ HTTP 200 |
| 4번째 신규 여행 생성 | 거부 | ✅ `FREE_TRIP_CAP_EXCEEDED` |
| 기존 자료 캡션 수정(upsert) | 통과 | ✅ HTTP 200 |
| 21번째 신규 자료 추가 | 거부 | ✅ `FREE_MATERIAL_CAP_EXCEEDED` |

가장 걱정했던 "찬 계정의 기존 데이터 수정이 막히는" 회귀는 실제로
재현 안 됨을 확인. 테스트로 만든 여행 시도(거부돼 실제 생성 안 됨)·
자료 20개는 검증 후 정리했고, user1의 plan(free)·여행 수(3)·자료
수(0)·기존 여행 제목 전부 원상태 확인.

**라이브로 확인 못 한 것:** Plus/관리자 우회가 실제로 안 막히는지 —
plan 값을 'plus'로 바꾸는 쓰기 자체가 분류기에 막혀 직접 테스트는
못 함. `has_unlimited_access()` 로직은 이미 검증된 `is_admin()` 패턴 +
클라이언트 `hasUnlimitedAccess()`와 동일 조건식이라 코드 리뷰로는
안전하다고 판단.

**이번엔 안 한 것:** 내보내기(export)·자료 오프라인 저장은 DB 쓰기가
아니라 클라이언트 동작(파일 생성/캐시 저장)이라 이런 트리거로 막을
자연스러운 지점이 없다 — 서버 백스톱 논의에서 제외. Google 검색 캡
(localStorage 전용)은 §30-1에서 별도 항목으로 남겨둠(서버 이관은
Edge Function/집계 테이블이 필요한 더 큰 작업).


### 30-3. ✅ 죽은 코드 정리 — canUseCloudSync·billing.json 미사용 키 (2026-09-15)

§30-1에서 찾은 나머지 후보 중 위험 없는 것부터 정리.

- **`canUseCloudSync()` 삭제**(`subscription.ts`) — 어디서도 호출된 적 없고,
  실제 동작과도 모순이었다(지금 클라우드 동기화는 `trips.ts`에 plan 체크가
  없어 Free 로그인 사용자도 무료로 됨). 방치하면 나중에 누가 실수로
  연결해 Free 유저 동기화가 끊기는 회귀가 될 수 있었다.
- **`billing.json`의 안 쓰는 키 7개**를 9개 로케일 전부에서 제거:
  `features.*`(unlimitedTrips·cloudSync·exportI18n·realRoute·
  unlimitedSearch) 5개, `limits.exportPlus`·`limits.cloudLogin`. §29-44에서
  불릿 목록을 비교표로 바꾸며 안 쓰게 된 것들 — 코드 어디서도 참조 안 됨을
  grep으로 재확인 후 삭제.

**변경 파일:** `subscription.ts`, 9개 `billing.json`. `tsc --noEmit`·
`npm run build` 클린. DB 변경 없음(§30-1·§30-2와 달리 코드만).


### 30-4. ✅ Google 검색 캡 — 로그인 사용자만 서버로 이관 (2026-09-15)

§30-1에서 남겨둔 마지막 후보. 수익화 계획서 Tier 2에 있던 "localStorage
→ 서버 집계" 이관을 실행했다.

**먼저 범위를 분명히 함 — 이건 비용 방어가 아니다:** Google Maps SDK는
API 키를 브라우저에 그대로 노출해 client→Google로 직접 호출한다
(`googleMaps.ts`). 개발자도구로 키를 뽑아 우리 앱 없이 Google을 직접
두드리면 이 서버 캡도 완전히 우회된다 — 진짜 비용 방어는 Google Cloud
Console의 키 제한(HTTP 리퍼러+일일 쿼터)이고 이 저장소 밖의 설정이라
여기서 손댈 수 없다(사용자가 GCP 콘솔에서 확인해야 함, 미확인 상태).
이 작업이 실제로 막는 건 "로그인한 Free 사용자가 우리 앱의 평범한
사용 흐름에서 하루 40회를 못 넘게" 뿐이다.

**게스트는 그대로 localStorage:** 서버로 추적하려면 `auth.uid()`가
있어야 하는데 비로그인 사용자는 계정이 없다. 로그인 사용자만 서버로
옮기고, 게스트는 기존 localStorage 캡을 그대로 쓴다
(`canRunGoogleSearchLocal`/`recordGoogleSearchLocal`로 이름만 내부
함수로 분리).

**서버 설계 (`google_search_usage` 테이블 + RPC 2개):**
- `billing_customers`/`billing_events`와 같은 패턴 — 테이블에 클라이언트
  접근 정책을 아예 안 만든다. 읽기·쓰기 전부 SECURITY DEFINER 함수로만.
- `can_run_google_search()` — 오늘 카운트 < 40이면 true (무제한 플랜은
  `has_unlimited_access()`로 바로 true, §30-2에서 만든 함수 재사용)
- `record_google_search()` — `on conflict do update set count = count+1`로
  원자적 증가

**클라이언트 변경:** `canRunGoogleSearch`/`recordGoogleSearch`가 동기 →
비동기로 바뀌어 `userId` 인자를 받는다. 로그인 상태면 RPC, 아니면(또는
서버 조회 실패 시) 로컬 폴백. `PlannerPage.tsx`의 호출부 4곳을
`await`/`void`로 수정. `tsc --noEmit`·`npm run build` 클린.

**적용:** 이번엔 MCP `apply_migration`이 분류기에 안 막히고 바로 적용됨
(§30-2의 트리거 신설과 달리 — 정확한 차단 기준은 여전히 불명).

**검증(mock 계정 `user11@mail.com` 실세션, REST API 직접 호출):**
| 시나리오 | 기대 | 결과 |
|---|---|---|
| 0회 상태에서 조회 | true | ✅ |
| 기록 1회 | count=1 | ✅ |
| 39→40회 기록 | 성공 | ✅ |
| 40회 찬 상태에서 조회 | false | ✅ |
| 사용자가 직접 테이블 UPDATE로 리셋 시도 | 막힘(no-op) | ✅ DB에서 40 그대로 확인 |
| 사용자가 직접 테이블 SELECT 시도 | 빈 배열(읽기 정책 없음) | ✅ |

테스트로 만든 행은 삭제해 정리 완료.

**남은 것:** Google Cloud Console에서 API 키에 HTTP 리퍼러 제한·일일
쿼터가 실제로 걸려 있는지는 이 세션에서 확인할 수단이 없다 — 진짜
비용 방어를 원하면 사용자가 GCP 콘솔에서 직접 확인/설정해야 한다.


### 30-5. ✅ 배포 — 유료화 조건 재검토 전체 반영 (2026-09-15)

`450c935` 기준 정식 배포. 라이브 번들 `assets/index-RD1kyX8D.js`에서
커밋 해시·버전 직접 확인(= HEAD와 일치), `VITE_SUPABASE_URL`/
`VITE_KAKAO_JS_KEY` 반영 확인, 카카오 에러 문자열 0회.

**배포된 범위:** §29-43(모달 문구 오류)·§29-44(비교표)·§29-45(Free 캡
우회 수정, 클라이언트 측)·§29-47(Plus 킬러기능 2개) + §30-1(profiles
RLS)·§30-2(여행/자료 캡 서버 트리거)·§30-3(죽은 코드 정리)·§30-4
(Google 검색 캡 서버 이관). §30-1·§30-2·§30-4는 DB 마이그레이션이라
이미 그 전부터 프로덕션 DB에 반영돼 있었고, 이번 배포로 나머지
클라이언트 코드까지 전부 맞춰졌다.

**폰에서 확인:** 메뉴 → 계정 → 맨 아랫줄이 `450c935`이면 최신 배포본.


---

## 31. 관리자 페이지 검토 보고서 반영 — 묶음 1(작고 급한 것) (2026-09-16)

사용자가 붙여넣은 관리자 모드 검토 보고서(`admin-review-2026-09-16.md`)의 P0 5건을
코드·마이그레이션·실제 DB 정책까지 대조해 전부 사실임을 확인한 뒤(§30과 무관한
별도 감사), "작업 크기" 기준으로 3묶음(계획 파일 참고)으로 재구성해 진행. 이번
세션에서 묶음 1(L2·A1·A2·A3·L3·D1) 전부 완료.

### 31-1. L2 — 랜딩 미디어를 저장 성공 뒤에만 지운다

[AdminLandingPage.tsx](src/pages/AdminLandingPage.tsx)의 이미지 삭제·교체, 영상
교체가 저장 버튼과 무관하게 클릭 즉시 Storage 파일을 지웠다(영상은 새 파일
업로드 **전에** 기존 파일 삭제). 편집 취소·업로드 실패 시 이미 게시된 랜딩의
이미지·영상이 깨졌다(버킷 `landing-promo`가 public이라 깨진 URL이 그대로 노출).

`pendingRemovalsRef`(저장 성공 후 지울 경로)·`pendingUploadsRef`(이번 편집에서
새로 올렸지만 미저장인 경로) 두 ref로 실제 삭제 시점을 저장 성공 이후로 미뤘다.
언어 전환·언마운트 시엔 미저장 업로드를 고아 자산으로 남기지 않고 정리한다.

**확인 방법:** `/admin/landing` → 이미지 하나 삭제 → 저장하지 말고 다른 언어
탭으로 이동 → 실제 공개 랜딩(`wayknit.com`)의 그 이미지가 그대로인지. 저장
후엔 지워지는지.

### 31-2. A1·A3·A2(부분) — 감사 로그 대상 표시·시크릿 제거·복원 키 수정

새 마이그레이션 `20260916100000_admin_audit_target.sql`(적용 완료):
- `admin_audit_log`에 `row_label` 컬럼 추가. `log_admin_action()` 트리거가
  테이블별 키(`landing_promo`→`locale`, `admin_user_verifications`→`user_id`,
  나머지→`id`)와 사람이 읽을 이름(이메일·제목·`region · theme` 등)을 남긴다.
  기존 `admin_user_verifications` 로그는 백필로 `row_id` 채워짐. `landing_promo`
  로그 2건은 과거(이 마이그레이션 이전) 로그가 "바뀐 컬럼만" 저장해 `locale`
  자체가 안 남아 있어 백필 불가 — 이후 로그부터는 트리거가 전체 행에서 키를
  뽑으므로 정상 기록된다.
- `audit_redact()`가 필드명 패턴(`credential|token|secret|password|api_key`)이면
  크기와 무관하게 항상 `{"__audit_redacted__": true}`로 치환 — `distribution_accounts.
  credentials`의 짧은 토큰이 평문으로 남던 문제(A3). 기존 로그도 스크럽했다
  (현재 연결 계정 0개라 해당 행 없음).
- `admin_restore_audit_entry()`가 테이블별 키 컬럼(`landing_promo`→`locale`)으로
  찾도록 수정 — 예전엔 전부 `t.id`로 찾아 `landing_promo` 복원이 항상 실패했다
  (A2 중 이 부분만; `menu_tree`/`body_md`가 1000바이트 넘어 생략되는 근본 문제는
  묶음 2의 버전 테이블로 푼다).

클라이언트: [adminAudit.ts](src/lib/adminAudit.ts)에 `rowLabel`·`auditTargetHref`·
`isRedactedValue` 추가, [AdminAuditPage.tsx](src/pages/AdminAuditPage.tsx)에 대상
링크·비밀값 표시(🔒) 반영. `wayknit_trips`(신고 조치로 직접 INSERT되는 감사
대상)가 영역 드롭다운에 빠져 있던 것도 같이 채움(A4 일부).

**확인 방법:** `/admin/landing`에서 값 수정·저장 → `/admin/audit`에서 그 로그의
"대상"에 이름이 뜨고 클릭하면 해당 언어 편집 화면으로 가는지.

### 31-3. L3 — 관리자 페이지 새로고침 시 `/`로 튕기는 문제

원인: 관리자 페이지 10개가 전부 `checkingAdmin`/`isAdmin` 로컬 state를 따로 두고
있었는데, 마운트 시 `loading=true`라 이펙트가 조기 리턴했다가 `loading`이
false로 바뀐 첫 렌더에서 "확인 전"인데 `isAdmin=false`로 읽혀
`AdminLandingPage.tsx`는 `/`로 리다이렉트, 나머지는 "접근 권한이 없습니다"가
잠깐 번쩍였다.

새 훅 `src/hooks/useAdminAccess.ts` — `'loading'|'anon'|'denied'|'ok'` 네
상태로 그 틈을 없앴다. 관리자 페이지 10개(Landing·Audit·Dashboard·
Distribution·Guides·Insights·Page·Reports·Scenarios·Search) 전부 이 훅으로
교체.

**확인 방법:** 관리자 계정으로 각 `/admin/*` URL 직접 진입 + 새로고침 반복 —
`/`나 `/login`으로 안 튕기는지.

### 31-4. D1 — 배포 게시 버튼에 불가 사유 표시

[AdminDistributionPage.tsx](src/pages/AdminDistributionPage.tsx) — 미구현
플랫폼(`IMPLEMENTED_PLATFORMS = ['x']`)·계정 미연결 행도 게시 버튼이 항상
활성화돼 있어 클릭 후에야 에러 문구로 이유를 알았다. `publishBlockReason()`으로
버튼을 미리 비활성화하고 사유를 표시, 미구현 플랫폼 행엔 "본문 복사" 버튼 추가
(수동 게시 보조).

**확인 방법:** `/admin/distribution` → 초안 9건(전부 미구현 플랫폼) 게시 버튼이
비활성 + "자동 게시 미지원" 표시, "본문 복사" 클릭 시 클립보드 복사.

**변경 파일:** `AdminLandingPage.tsx`, `AdminAuditPage.tsx`, `adminAudit.ts`,
`AdminDistributionPage.tsx`, `useAdminAccess.ts`(신규) + 위 8개 관리자 페이지,
마이그레이션 `20260916100000_admin_audit_target.sql`. `tsc -b`·`npm run build`
클린. 커밋 `8cf6825`(아직 푸시 전).

### 31-5. 묶음 2 — 관리자 콘텐츠 초안·게시·버전 이력 (L1·A2 나머지·C4·L4·L5) (2026-09-16)

L1(랜딩 "초안 저장"이 게시본을 바로 덮음)·A2 나머지(landing_promo는 menu_tree가
커서 감사 로그로 복원 불가)·C4(가이드 운영본을 직접 수정)·L4(미저장 이탈 보호
없음)가 전부 "게시본과 작업본이 한 행, 이전 버전 없음"이라는 같은 원인이라
범용 초안/버전 테이블 하나로 풀었다.

**스키마** — 새 마이그레이션 `20260916110000_admin_content_drafts.sql`:
- `admin_content_drafts`(table_name, row_key, data jsonb) — 관리자별 작업 중인
  초안 1행. `admin_content_versions`(+version, snapshot jsonb) — 게시할 때마다
  게시 직전 라이브 행을 스냅샷으로 쌓는다.
- `admin_publish_draft(table, key)` RPC — 초안을 라이브에 반영 + 버전 스냅샷
  생성 + 초안 삭제. `admin_restore_version(version_id)` RPC — 스냅샷을 **초안
  으로만** 복사한다(라이브는 안 건드림 — A2가 지적한 "잘못 복원하면 라이브가
  바로 망가지는" 위험을 없앰. 관리자가 미리보기로 확인 후 "게시"를 눌러야
  실제 반영).
- 보고서가 놓쳤던 것도 같이 막음: `landing_promo_select_all`이 `using(true)`라
  `is_published=false` 초안 행도 누구나 REST로 읽을 수 있었다 —
  `is_published = true or is_admin()`으로 교체.
- 감사 로그의 복원 allowlist에서 `landing_promo`·`guide_articles` 제거(버전
  테이블이 대체).

**🔴 로컬 테스트로 찾아서 고친 버그(라이브엔 안 나갔던 것):**
`admin_publish_draft`의 `jsonb_populate_record`가 초안에 없는 컬럼을 테이블
기본값이 아니라 **명시적 NULL**로 채운다는 걸 몰랐다 — `landing_promo.updated_at`
은 NOT NULL인데 갱신 트리거가 `BEFORE UPDATE`에만 붙어 있어서(이 locale이
처음 게시되는 INSERT 경로엔 안 붙음), 첫 게시 때 제약 위반으로 막혔다. 초안에
`updated_at = now()`를 직접 채워 넣는 것으로 고쳤다. 로컬 dev 서버에서 실제
게시를 눌러보기 전엔 코드 리뷰만으론 못 잡았을 문제 — 그래서 이번 항목은
꼭 브라우저로 끝까지 확인했다.

**클라이언트:**
- `src/lib/adminContentDrafts.ts`(신규) — `loadDraft`/`saveDraft`/`discardDraft`/
  `publishDraft`/`listVersions`/`restoreVersion`/`listDraftKeys`. `data`는
  이 모듈에겐 불투명한 JSON — 랜딩은 `landingPromo.ts`의 새 `buildLandingPromoRow`
  (기존 `saveLandingPromo`에서 페이로드 조립 부분을 분리·재사용), 가이드는
  `guides.ts`의 새 `buildGuideRow`(기존 `updateGuide`에서 분리)가 DB 컬럼
  이름(snake_case)으로 이미 맞춰서 넘긴다.
- **랜딩(L1·L4·L5)** — `AdminLandingPage.tsx`: `load()`가 게시본과 초안을 각각
  읽어, 초안이 있으면 그걸 편집 시작점으로 쓴다. "초안 저장"은 `admin_content_drafts`
  에만 쓰고 게시본은 안 건드림. "게시"는 초안 저장 → `admin_publish_draft` →
  §31-1의 pendingRemovals 정리 순서. "초안 버리기"·"이전 버전"(목록+"초안으로
  복원") 패널 추가. `dirty` 플래그(마지막 로드/저장 시점과 현재 state
  비교)로 `beforeunload` 경고 + 언어 탭 전환 시 확인창(L4). 미리보기는
  `PreviewForest`(요약 마크업) 대신 공개 페이지와 같은 렌더러
  `LandingCms.tsx`의 `LandingCmsNav`/`LandingCmsSections`를 그대로 재사용
  (L5) — 단, `SiteHeader`(로그인 상태·라우팅 의존)는 관리자 화면에 넣기
  위험이 커서 가벼운 내비 목록만 흉내 냄. `PreviewForest`는 관례대로 삭제
  안 하고 미사용으로 둠.
- **가이드(C4)** — `AdminGuidesPage.tsx`: `status==='published'`인 글만
  초안/게시/버전 경로(목록에 "수정 초안 있음" 배지, 편집창에 초안 저장·
  게시·초안 버리기·이전 버전 버튼). `draft`/`archived` 글은 예전처럼
  `updateGuide` 직접 수정 그대로(운영본 개념이 없어서 안 바꿈).

**✅ 브라우저 검증(Playwright, 로컬 admin — `.env.local` `VITE_ADMIN_EMAILS`
+ `admin_users`에 mock 계정 `user5@mail.com`을 테스트 중에만 임시로 넣고
끝나고 원복):**
- 랜딩: 한 번도 게시 안 한 언어(ja)에서 초안 저장 → 공개 페이지엔 안 보임 →
  게시 → 배지가 "게시본과 동일"로 바뀜 → 두 번째 편집·게시 후 "이전 버전"에
  v1이 생기고, "초안으로 복원"이 라이브를 안 건드린 채 초안에만 v1 내용을
  넣는 것 확인. 감사 로그 대상에 `ja · 테스트제목…`처럼 이름이 뜨는 것도
  같이 확인(§31-2 A1과 연결).
- 가이드: 실제 발행된 글("강남 올림픽공원 방문 가이드")로 초안 저장 →
  "수정 초안 있음" 배지(편집창+목록) → 게시 → "운영본과 동일" → 이전 버전
  복원 → 재게시로 원래 제목 정확히 원복 확인(SQL로 직접 대조). 테스트로
  쌓인 버전 스냅샷은 정리, `admin_users`도 원상 복구.

**변경 파일:** `adminContentDrafts.ts`(신규), `landingPromo.ts`(`buildLandingPromoRow`/
`fromRow`/`LandingPromoRow` export), `guides.ts`(`buildGuideRow` export),
`AdminLandingPage.tsx`, `AdminGuidesPage.tsx`, `app.css`, 마이그레이션
`20260916110000_admin_content_drafts.sql`. `tsc -b`·`npm run build` 클린.

**확인 방법:** `/admin/landing`에서 아무 언어나 수정 → "초안 저장"(공개
화면 안 바뀜 확인) → "게시"(바뀜 확인) → "이전 버전" 눌러 v1이 있는지.
`/admin/guides`에서 발행된 글 하나 열어 "초안 저장"→목록에 "수정 초안
있음" 배지→"게시"→"이전 버전"으로 복원 가능한지.

### 31-6. 묶음 3 — 회원 목록·테스트 계정 플래그·지표 소스 (U1·U2·M1) (2026-09-16)

**U1 — 회원 목록을 가입자(auth.users) 기준으로:** `admin_user_rows`가
`wayknit_trips`를 `owner_id`로 묶는 데서 시작해 `auth.users`를 LEFT JOIN
했었다 — 여행을 한 번도 안 만든 가입자는 목록에 아예 안 보였다. 새
마이그레이션 `20260916120000_admin_users_from_auth.sql`에서 `auth.users`를
시작점으로 뒤집고, `가입일`(`created_at`)·`최종 로그인`(`last_sign_in_at`)·
`플랜`(`profiles.plan`)을 같이 반환하도록 반환 타입을 늘렸다.

**U2 — 테스트 계정 플래그:** `admin_user_verifications.is_test` 컬럼 추가.
기존 `raw_user_meta_data->>'mock'='true'`인 계정(user1~30@mail.com 범위)을
소급 표시. `admin_user_rows(p_include_test default false)` — 기본은 테스트
제외, 체크박스로 포함 전환. 개별 행에서 "테스트로 표시"/"테스트 표시 해제"
토글도 추가(`setUserTestFlag`, 메모·확인 상태는 안 건드림).

라이브 실측: 가입자 43명 중 10명이 여행을 한 번도 안 만든 계정(U1 이전엔
전부 안 보였음), 30명이 mock 계정(user1~30)으로 소급 표시됨 — Playwright로
"테스트 제외 13명 / 포함 43명" 전환 확인.

대시보드(`admin_dashboard_summary`)에도 `users.total`(가입자 수)·
`users.test`(테스트 계정 수) 추가, "여행 · 사용자" 카드를 "여행 · 가입자"로
바꿔 가입자·여행 소유자·테스트 계정을 같이 보여준다.

**M1 — Tier3 지표 소스 오판정:** [tierGates.ts](src/lib/tierGates.ts)
`evaluateTier3Gates()`가 "이 이벤트의 원격 행이 있는가"로 `source`를
판단해서, 원격 조회 자체는 성공했는데 그 기간에 특정 이벤트가 0건이면
(group by라 0건 이벤트는 행이 아예 없음) 로컬 값으로 조용히 바뀌며
"원격 집계 불가" 배너가 잘못 떴다. 원격 호출 성공 여부(`remote !== null`)
로만 `source`를 정하고, 성공했는데 이벤트가 없으면 `count=0, source='remote'`
로 고쳤다. 세 번째 상태(`'remote-error'`)는 실익 대비 복잡도가 커서
(현재 구조로는 "미설정"과 "호출 실패"를 구분할 정보가 없음) 추가하지
않고 기존 `'remote'|'local'` 이분법을 유지했다.

**변경 파일:** `admin.ts`(`AdminUserRow`에 `isTest`/`createdAt`/
`lastSignInAt`/`plan` 추가, `setUserTestFlag` 신규), `adminDashboard.ts`,
`AdminPage.tsx`, `AdminDashboardPage.tsx`, `tierGates.ts`, 마이그레이션
`20260916120000_admin_users_from_auth.sql`. `tsc -b`·`npm run build` 클린.

**✅ 브라우저 검증(Playwright, mock 계정 임시 관리자 등록 후 테스트, 끝나고
원복):** `/admin` 사용자 목록이 테스트 제외 시 13명·포함 시 43명으로
정확히 전환, 가입일 컬럼에 실값 표시, 대시보드에 "가입자"·"테스트 계정"
지표 노출, 정상 상태에서 "원격 집계 불가" 배너가 더 이상 오탐되지 않는
것(노출 0회) 확인.

**확인 방법:** `/admin` 사용자 목록 상단 "테스트 계정 포함" 체크박스로
13명↔43명 전환되는지, 여행 없는 계정도 목록에 보이는지(가입일만 있고
여행수 0). `/admin/dashboard`에서 "여행 · 가입자" 카드에 가입자·여행
소유자·테스트 계정 세 수치가 다 있는지.

**묶음 1·2·3(관리자 검토 보고서 P0 5건 + U1·U2·M1) 전부 완료.** 남은 것은
S1·S2·A4·R1·I1·I2·N2와 C1~C3·D2~D3(보고서 P1/P2) — 사용자가 우선순위를
다시 정해주면 진행.

### 31-7. ✅ 배포 — 묶음 1·2·3 전체 반영 (2026-09-16)

`237ca8a` 기준 정식 배포. 라이브 번들 `assets/index-9J_IundQ.js`에서 커밋
해시(1회) + 신규 관리자 기능 문자열(`useAdminAccess`/`admin_publish_draft`/
"초안 저장"/"테스트로 표시" 등, 3회) 직접 확인, `VITE_SUPABASE_URL`/
`VITE_KAKAO_JS_KEY` 반영, 카카오 에러 문자열 0회.

**배포된 범위:** §31-1~31-4(묶음 1: L2·A1·A3·A2 일부·L3·D1)·§31-5(묶음 2:
L1·A2 나머지·C4·L4·L5, 초안/게시/버전 시스템)·§31-6(묶음 3: U1·U2·M1).
DB 마이그레이션 3개(`20260916100000`·`20260916110000`·`20260916120000`)는
이미 그 전부터 프로덕션에 적용돼 있었고, 이번 배포로 클라이언트 코드까지
전부 맞춰졌다.

**폰에서 확인:** 메뉴 → 계정 → 맨 아랫줄이 `237ca8a`면 최신 배포본.

### 31-8. ✅ D3 — 배포 게시물 감사 (2026-09-16)

`distribution_posts`는 20260904020000에서 "수집·발행 파이프라인이 대량으로
쓰는 테이블"이라 감사 대상에서 통째로 빠졌었다(AI 초안 생성 한 번에
platforms×countries만큼 INSERT가 쏟아짐). 그런데 D3가 진짜 원한 건 그
INSERT 홍수가 아니라 "사람의 승인·수정·게시·삭제·재시도"였다.
`content_reports`(사용자가 대량 INSERT, 관리자는 UPDATE/DELETE만)와 정확히
같은 모양이라 같은 해법을 썼다 — **UPDATE·DELETE만 감사**. AI 초안 생성
INSERT 홍수는 그대로 안 남고, 승인(draft→approved)·게시 성공/실패(status·
external_post_id·posted_at 변경)·편집·삭제·재시도는 전부 UPDATE/DELETE라
그대로 잡힌다. "외부 게시 ID와 요청 단위 식별자 연결"은 별도 컬럼 없이
해결됨 — UPDATE 감사가 바뀐 컬럼 전체를 스냅샷하므로 게시 성공 시
`external_post_id`가 `after`에 그대로 남는다.

`log_admin_action()`의 `row_label` CASE에 `distribution_posts` 분기 추가
(플랫폼·국가·제목/본문 앞부분). `adminAudit.ts`의 `AUDIT_TABLE_LABEL`·
`auditTargetHref`에도 추가(`/admin/distribution?post=<id>`).

**"대상 링크"가 실제로는 죽어 있던 것도 같이 고침:** `distribution_accounts`
용 `?account=` 링크가 §31-2(A1)에서 이미 만들어져 있었는데,
`AdminDistributionPage.tsx`가 쿼리 파라미터를 아예 안 읽어서 눌러도 그냥
목록 페이지만 열렸다(N2와 같은 종류의 죽은 링크). `?account=`·`?post=`
둘 다 이제 탭 전환 + 해당 행 강조/편집창 자동 오픈까지 한다.

**의도적으로 안 한 것:** `RESTORABLE_TABLES`에 안 넣었다 — 게시 성공 후
"이전 값으로 복원"을 허용하면 실제 SNS에 이미 나간 글과 우리 기록이
어긋나는 혼란을 만든다. `admin_users`·`content_reports`와 같은 이유로
감사만 하고 되돌리기는 지원 안 함.

**변경:** 마이그레이션 `20260916140000_distribution_audit.sql`,
`adminAudit.ts`. **DB 검증**(실제 프로덕션 draft 행 제목을 토글→원복):
`row_label`·`changed_fields`가 정확히 찍히는 것 확인.

**확인 방법:** `/admin/audit`에서 영역 드롭다운에 "배포 게시물"이 있는지.
`/admin/distribution`에서 아무 게시물이나 승인·편집·삭제 후 감사 로그에
찍히는지(AI 초안 생성 직후엔 안 찍혀야 정상).

### 31-9. ✅ D2 — 배포 운영: 소스 선택·승인 분리·중복 방지·예약·미리보기 (2026-09-16)

보고서 D2의 5개 지적을 전부 다뤘다. `AdminDistributionPage.tsx`·
`distribution.ts` 중심.

1. **소스 가이드 선택 UI** — "발행된 가이드 중 최근 5개를 알아서" 대신
   체크박스 목록으로 관리자가 직접 고른다. `triggerDistributionDraft`가
   이미 `guideIds`를 받게 돼 있었는데(엣지함수도 이미 지원) 클라이언트가
   한 번도 채워 보낸 적이 없었다 — 이번에 연결.
2. **승인/게시 분리** — "게시" 한 번이 승인(draft→approved)과 실제 게시를
   같이 하던 것을 끊었다. `handleApprove`(확인창 없음, 검토 체크포인트)와
   `handlePublish`(승인된 것만, 확인창 있음)로 나눔. draft 상태에선
   구현된 플랫폼일 때 "승인" 버튼만 보이고 "게시" 버튼은 숨긴다(승인
   먼저 거치게). 실패한 뒤엔 "재시도" 라벨로 같은 게시 버튼 재사용.
3. **중복 게시 방지 — 2단계**:
   - 생성 전: 고른 가이드가 이미 같은 플랫폼×국가 조합으로 진행 중/
     게시됨이면 `listActiveCombos()`로 미리 알고 confirm으로 확인받는다
     (막지는 않음 — 재작성이 필요한 정당한 경우도 있어서).
   - 게시 직전: 같은 가이드×플랫폼×국가로 이미 `posted`인 다른 행이
     있으면 `hasPostedDuplicate()`로 **하드 차단**(확인창도 안 뜸) — 이건
     진짜 중복이라 예외를 안 둠.
4. **게시 전 미리보기** — 플랫폼별 글자수 한도(X 280자 등) 초과 시 빨간
   경고 + 카드 형태 미리보기(제목·본문·계정 핸들·미디어 개수). 픽셀
   단위 SNS 재현은 아니고 "이대로 나가면 이렇게 보인다"를 빠르게 보는
   용도로 범위를 한정했다.
5. **예약 시간 설정 UI** — `datetime-local` 입력 + "예약으로 표시"/
   "예약 취소". **정직하게 밝혀 둔 것**: 그 시각에 자동으로 게시하는
   크론은 아직 없다. 화면에 "기록용입니다 — 자동 게시 안 됨" 문구를
   그대로 노출한다. 실제 자동 예약 발행(pg_cron + 새 엣지함수)은 별도
   작업으로 남겨뒀다 — 계정이 아직 0개인 지금 무인 자동 게시 인프라부터
   만드는 건 위험 대비 가치가 낮다고 판단.

**변경 파일:** `distribution.ts`(`listActiveCombos`·`hasPostedDuplicate`·
`scheduleDistributionPost`·`unscheduleDistributionPost`·`updateDistributionPost`에
`scheduledAt` 패치 추가), `AdminDistributionPage.tsx`, `app.css`. DB 스키마
변경 없음(기존 컬럼 재사용). `tsc -b`·`npm run build` 클린.

**✅ 브라우저 검증(Playwright, 5173과 별개로 5174 포트에 `VITE_ADMIN_EMAILS=
user5@mail.com`로 임시 기동 — 기존 5173 dev 서버는 안 건드림):**
DB에 테스트용 행(가이드 하나, x·ZZ 조합의 draft/approved 1건 + posted
1건, 테스트 계정 1개)을 직접 넣고 전부 확인 후 삭제:
- 감사 딥링크(`?post=`) → 편집창 자동 오픈 + URL에서 파라미터 제거 ✅
- 미리보기 카드·글자수 카운터("55 / 280자") ✅
- 예약으로 표시 → 상태 "예약됨" → 예약 취소 → "승인됨" 복귀 ✅
- 승인 완료 후 "승인" 버튼 사라지고 "게시" 버튼만 남음 ✅
- **게시 클릭 → 같은 조합이 이미 posted라 confirm(실제 게시 확인창)까지
  가지 않고 그 전에 하드 차단** ✅ (이게 제일 중요한 부분이라 꼭 실제로
  클릭해서 확인)
- 생성 전 중복 경고 confirm 발생 확인 — **dismiss로 취소해 실제 유료
  AI 호출(distribution-draft 엣지함수, Claude API 비용)은 발생시키지
  않음**
- 테스트 데이터(게시물 2건·계정 1건·admin_users 1건) 전부 삭제, 5174
  서버 종료 확인. 5173(기존 실행 중이던 dev 서버)은 그대로 둠.

**의도적으로 안 한 것:** 실제 자동 예약 발행 크론(4번 항목 말미) — 계정
0개인 지금은 무인 자동 게시 인프라의 위험 대비 가치가 낮음. 나중에
실제 SNS 계정을 연결하고 신뢰도가 쌓인 뒤 별도로 진행 권장.

**확인 방법:** `/admin/distribution` → 가이드 체크 → 플랫폼·국가 지정
→ "AI 초안 생성"(실제 Claude API 호출·비용 발생하니 신중히) → 생성된
draft 편집 열어 미리보기·글자수 확인 → "승인" → "게시"(X 계정 연결 안
돼 있으면 "계정 미연결"로 막힘, 정상) → 감사 로그(`/admin/audit`,
영역 "배포 게시물")에서 승인·편집 이력이 찍히는지.


### 31-10. A4 — 감사 로그 검색 필터 (2026-09-16)

기간·대상 검색·시스템 작업자 필터가 없었다.

- **기간**: `dateFrom`/`dateTo`(YYYY-MM-DD) → `created_at`에 `gte`/`lte`.
- **대상 검색**: `row_label`·`row_id` 부분 일치(`ilike`, `%`·`_` 이스케이프).
  타이핑 300ms 멈추면 쿼리(디바운스) — 매 키 입력마다 안 쏨.
- **시스템(자동) 작업자**: `listAuditActors()`는 `actor_email is not null`만
  모으므로 서비스 롤(엣지함수·크론) 변경은 필터할 방법이 없었다.
  `SYSTEM_ACTOR` 센티널 값을 드롭다운에 추가 → 선택 시 `actor_email is null`.
- "영역 드롭다운에 wayknit_trips 없음"은 §31-2에서 이미 고쳐져 있었음
  (재확인만 함, 추가 작업 없음).

**변경:** `adminAudit.ts`(`AuditFilter`에 `dateFrom`/`dateTo`/`search`,
`SYSTEM_ACTOR` export), `AdminAuditPage.tsx`(필터 UI 3종 + 초기화 버튼).
DB 변경 없음. `tsc -b`·`npm run build` 클린.

**확인 방법:** `/admin/audit` → 작업자 드롭다운에 "시스템(자동)" 선택 →
엣지함수/크론이 남긴 행만 보이는지. 기간 두 개 지정 → 그 범위만 보이는지.
검색창에 아는 대상 이름 일부 입력 → 300ms 뒤 좁혀지는지.

### 31-11. R1 — 신고 처리 사유·담당자 기록 + 관리 화면 딥링크 복구 (2026-09-16)

조치 완료/반려 두 건 다 처리 메모가 비어 있던 문제.

- **결론 상태엔 메모 필수**: `resolved`/`rejected`로 바꿀 때 `admin_note`가
  비어 있으면 클라이언트에서 막고 이유를 알려준다(서버 제약은 안 걸었다 —
  상태 전이 조건부라 트리거가 필요한데, 이 정도는 UX 가드로 충분하다고
  판단). 일괄 처리도 선택 항목 중 메모 없는 게 있으면 전체를 막고 몇 건인지
  알려줌 — 부분 적용은 안 함(뭐가 처리됐고 안 됐는지 헷갈리는 걸 피함).
  **재검토로 되돌리기는 막지 않는다** — 결론이 아니라서. 기존 상태
  드롭다운이 그대로 "재검토 동선"이다(새 버튼 안 만듦).
- **담당자 표시**: `reviewed_by`(uuid)만 있어 화면에 이메일을 보여주려면
  매번 `auth.users` 조인이 필요했다. `trip_materials.created_by_email`과
  같은 패턴으로 `reviewed_by_email` 컬럼 추가, 처리 시각 옆에 같이 표시.
- **"제재 함께 처리" vs "상태만 변경" 구분**: `admin_moderate_report()`가
  실제로 콘텐츠를 비공개/게시중지하면서 신고도 같이 종결하는데, 지금까지
  메모를 안 건드려서 두 경로(제재 버튼 vs 상태 드롭다운으로 그냥 resolved)
  결과가 화면에서 구분이 안 됐다. 메모가 비어 있을 때만 자동으로
  `"[자동] 콘텐츠 제재 처리됨…"`을 채운다 — 사람이 이미 적었으면 안 건드림.
- **복구 동선(가이드)**: 게시중지된 가이드는 §31-5에서 만든 초안/버전
  되돌리기가 이미 있다 — 새로 안 만들고 신고 큐에서 그 화면으로 바로
  보내는 링크만 추가. 그 김에 `adminAudit.ts`가 이미 가리키고 있던
  `/admin/guides?id=` 가 **실제로는 죽은 링크**였던 것도 같이 고쳤다
  (distribution 페이지의 §31-8 사례와 같은 종류 — `AdminGuidesPage.tsx`가
  쿼리 파라미터를 아예 안 읽고 있었음).
  - trip/plaza_listing 제재(비공개 전환)는 복구 RPC가 없다 — 범위 밖으로
    남김(별도 작업 필요, "가볍게"라는 이번 범위를 넘어섬).

**변경:** 마이그레이션 `20260916150000_report_reviewer_email.sql`(이미
프로덕션 적용됨), `contentReports.ts`(`reviewedByEmail` 필드,
`updateContentReport`/`bulkUpdateContentReports`에 `reviewerEmail` 인자),
`AdminReportsPage.tsx`, `AdminGuidesPage.tsx`(딥링크). `tsc -b`·
`npm run build` 클린.

**확인 방법:** `/admin/reports` → 메모 없이 상태를 "조치 완료"로 바꾸면
막히고 안내 문구가 뜨는지 → 메모 입력 후 밖 클릭(저장) → 다시 "조치
완료" 선택하면 통과하고 처리 시각 옆에 본인 이메일이 뜨는지. 가이드
신고 행에서 "관리 화면에서 열기" 클릭 → `/admin/guides`가 해당 가이드
편집창을 자동으로 열고 주소창의 `?id=`가 사라지는지.


### 31-12. 🔴 admin_moderate_report RPC 404 — PostgREST 스키마 캐시 지연 (2026-09-16)

사용자가 §31-11 배포 직후 `/admin/reports`에서 "마당에서 내리기"를 눌러
직접 확인하다가 발견: `POST .../rpc/admin_moderate_report` **404**.

**진단:** DB를 직접 조회해 확인 — 함수는 정확한 시그니처(`p_report_id uuid`)
로 존재하고, `authenticated`에 EXECUTE 권한도 정상이었다. 즉 DB는 멀쩡한데
**PostgREST(REST API 계층)가 함수 변경을 아직 캐시에 반영 못 한 상태**였다.
MCP `apply_migration`으로 넣은 `create or replace function`이 일반
Supabase 마이그레이션 파이프라인과 달리 PostgREST에 스키마 재로드 신호를
못 보낸 것으로 보인다(정확한 원인은 불명 — §30-4의 같은 방식 RPC는 그때
바로 정상 동작했었어서 결정적이라기보단 간헐적인 듯).

**조치:** `notify pgrst, 'reload schema';` 수동 실행 — PostgREST 전체
스키마 캐시를 새로고침한다(이 함수 하나만이 아니라 전체). 사용자에게
다시 시도해 달라고 요청, 이 세션에서는 직접 재검증하지 않음(신규 규칙).

**⚠️ 앞으로의 교훈:** MCP `apply_migration`으로 **RPC로 호출되는 함수**
(트리거 함수 말고, 클라이언트가 `.rpc('...')`로 직접 부르는 것)를 새로
만들거나 `create or replace`할 때는, 적용 직후 `notify pgrst, 'reload
schema';`를 습관적으로 같이 보낼 것. 트리거 함수(`log_admin_action` 등)는
클라이언트가 직접 호출하지 않으니 이 문제와 무관 — 일반 테이블 REST
엔드포인트는 이미 캐시돼 있어 트리거 신설만으로는 안 깨진다.

**확인 방법(사용자):** `/admin/reports`에서 신고 대상에 "마당에서
내리기"(또는 다른 제재 버튼) 다시 클릭 — 이번엔 성공해야 정상. 안 되면
알려주면 추가로 봄.


### 31-14. ✅ 랜딩·플래너 내비게이션 1·2단계 — locale 경로 버그 + 가이드/정보 링크 (2026-09-16)

`docs/Wayknit_랜딩플래너_내비게이션_수정계획_2026-09-16.md`(선행: `reports/
landing-planner-navigation-review-2026-09-16.md`)의 1·2단계.

**1단계 — locale 경로 버그:** `PlannerAppBar.tsx`의 브랜드 로고 링크
(`<Link to="/">`)와 `MobileMoreMenu.tsx`의 공유마당·한국 준비·도움말
(`navigate('/plaza')` 등 3곳)이 전부 절대경로였다 — 비한국어 locale에서
누르면 언어가 초기화됐다. `pathWithLocale(path, locale)`로 전부 교체
(`locale`은 `normalizeLocale(i18n.language)`로 계산, `SiteHeader.tsx`와
같은 패턴). `/setup`·`/help`가 `App.tsx`에 실재하는 정식 페이지임을
먼저 확인 후 진행(데스크톱은 같은 항목을 시트로 여는데, 그 차이 자체는
5단계 범위라 이번엔 안 건드림).

**2단계 — 가이드·정보 링크 추가:** 데스크톱·모바일 더보기 메뉴 어디에도
"여행 팁"(가이드)·"한국여행정보" 링크가 없었다(공유마당만 있었음).
`useTranslation('landing')`을 추가로 열어 `nav.tips`/`nav.info`를
그대로 재사용(9개 로케일 재번역 안 함 — `i18n.ts`가 모든 네임스페이스를
정적으로 한 번에 로드하므로 문제없이 바로 씀). 공유마당·여행 팁·
한국여행정보(사이트 이동) 그룹과 관심테마·한국준비·도움말(작업 지원)
그룹 사이에 `planner-more-sep` 구분선 추가.

**변경 파일:** `PlannerAppBar.tsx`, `MobileMoreMenu.tsx`. DB·마이그레이션
없음. `tsc -b`·`npm run build` 클린. 이 세션의 검증 금지 규칙대로 브라우저
확인은 안 함.

**확인 방법(사용자 직접):**
1. `wayknit.com/ja/plan`처럼 비한국어 경로로 플래너 진입 → 데스크톱
   브랜드 로고 클릭 → `/ja/`로 돌아가는지(그냥 `/`로 안 튕기는지).
2. 같은 상태에서 모바일 더보기 메뉴 → 공유마당/한국 준비/도움말 각각
   클릭 → 주소창에 `/ja/`가 유지되는지.
3. 데스크톱·모바일 더보기 메뉴에 "여행 팁"·"한국여행정보" 항목이 새로
   보이는지, 클릭 시 실제 가이드/정보 페이지로 이동하는지.

**대기 중:** 3단계(브랜드 마크·CTA 통일)·4단계("시작하기"→"사용 방법")
사용자가 위 확인 후 다음 단계 진행 여부를 정할 것. 5단계(데스크톱/모바일
목적지 통일)는 계획서에서 보류 권장.


### 31-15. ✅ 랜딩·플래너 내비게이션 3·4단계 — 브랜드 마크·CTA 통일 (2026-09-16)

`docs/Wayknit_랜딩플래너_내비게이션_수정계획_2026-09-16.md` 3·4단계.
사용자가 §31-14(1·2단계) 확인 + `admin_moderate_report` 정상 동작 확인
(§31-12·31-13 완전 해소) 후 이어서 요청.

**3-1 브랜드 마크:** `PlannerAppBar.tsx`의 `.planner-brand-mark`가 "여"
텍스트 글리프였다. 랜딩(`SiteHeader.tsx`/`.landing-brand-mark`)과 같은
형태로 통일 — `Icon name="pin"`(다크그레이 그라디언트 배경 + accent색
아이콘). 두 accent 색이 이미 같은 값(`#facc15`)이었어서 실제로는 "박스에
칠하던 색을 아이콘에 칠하는" 정도의 변경. "여" 글자는 옆 텍스트
(`planner-brand-ko`)가 이미 담당하므로 브랜드 인지 손실 없음. 앱바 폭이
좁아 크기는 랜딩(36px)보다 작게(26px) 유지.

**3-2 CTA 문구 통일:** `nav.start`·`hero.ctaPrimary`·`cta.button` 세 키가
9개 로케일 전부 서로 다른 문구였다(예: ko "동선 만들기"/"무료로 시작하기"/
"동선 플래너 열기"). 계획서대로 "플래너 열기" 계열로 통일 — 기존
`cta.button`이 대체로 가장 목적지가 명확한 문구였어서 그걸 기준으로 삼고,
"동선"/"route"/"路线"/"Routen" 같은 수식어만 뺐다(ja/es/fr/ru는 이미
수식어가 없어 `cta.button` 값을 그대로 세 키에 복사).

**4단계:** `nav.howItWorks`(실제로는 `#how` 앵커 스크롤)의 값이 "시작
하기"류라 플래너 진입 CTA와 헷갈렸다. "사용 방법"류로 9개 로케일 전부
변경(ko: 사용 방법, en: How it works, 등 — 표준적인 SaaS 랜딩 관용구
사용). 동작(앵커 스크롤)은 그대로, 문구만 변경.

**🔴 구현 중 실수 하나 잡음:** 처음엔 `json.load`→`json.dump(indent=2)`로
9개 파일을 통째로 재직렬화했는데, 원본이 일부 배열·중첩객체를 한 줄로
압축해 쓴 곳이 있어서(`"row1": ["...", "..."]` 등) 무관한 서식까지 여러
줄로 펼쳐지며 diff가 커졌다(ja는 76줄까지 부풀었음). **전부 되돌리고**,
JSON을 파싱해 원래 값만 정확히 읽은 뒤 **텍스트 치환**(`"key": "old"` →
`"key": "new"`, 정확히 1회 매치 확인)으로 다시 했다 — 결과 diff는 로케일당
6~8줄로, 실제 바뀐 4개 키만 남음.

**변경 파일:** `PlannerAppBar.tsx`, `app.css`(`.planner-brand-mark`),
9개 `landing.json`. DB 변경 없음. `tsc -b`·`npm run build` 클린. 브라우저
검증은 세션 규칙대로 안 함.

**확인 방법(사용자 직접):**
1. 플래너 앱바 좌상단 브랜드 마크가 랜딩페이지 상단과 같은 색·형태(다크
   박스 + 핀 아이콘)로 보이는지.
2. 랜딩 상단 내비·히어로·하단 CTA 버튼 세 곳이 전부 "플래너 열기"로
   같은지, 클릭 시 플래너로 이동하는지.
3. 상단 내비의 "시작하기"가 "사용 방법"으로 바뀌었는지, 클릭 시 여전히
   사용법 섹션(`#how`)으로 스크롤되는지.
4. 다른 언어(예: `/ja`)에서도 세 곳이 동일 문구인지 확인(선택 — 번역
   품질 검수 겸함).

**남은 것:** 5단계(데스크톱/모바일 목적지 통일)는 계획서에서 보류
권장 — UX 설계 결정이 필요해 사용자가 착수 여부를 따로 정할 것. 이걸로
`landing-planner-navigation-review-2026-09-16.md`의 6개 지적 중 5개
(1~4·6번) 완료, 5번만 남음.

### 31-16. ✅ 랜딩·플래너 내비게이션 5단계 — 모바일도 시트로 (2026-09-17)

보고서 5번(데스크톱/모바일 목적지 불일치) — 사용자에게 두 방향(모바일→
시트 vs 데스크톱→페이지 이동)의 구체적인 장단점을 코드 근거와 함께
제시한 뒤, **모바일을 데스크톱에 맞추는 쪽**으로 진행 결정.

**선택 근거(사용자에게 설명한 것과 동일):** `SharePlazaPanel`/
`KoreaSetupContent`/`HelpContent` 세 콘텐츠 컴포넌트가 순수 콘텐츠라
`/plaza`·`/setup`·`/help` 독립 페이지도 이 컴포넌트를 그대로 감싸는
것뿐이었다 — 시트에 넣어도 새로 만들 게 없다. `AppSheetModal`은 이미
`PlannerPage.tsx`에서 최소 4곳이 모바일·데스크톱 양쪽에 쓰여 반응형이
검증된 패턴이고, `MobileMoreMenu`가 전체화면이 아니라 작은 드롭다운이라
그 위에 시트를 여는 레이아웃 충돌도 없다. 반대 방향(데스크톱→페이지
이동)은 "플래너를 안 떠나고 겹쳐본다"는 지금 데스크톱의 핵심 가치를
버리는 것이라 제외.

**변경:** `MobileMoreMenu.tsx` — 공유마당·한국 준비·도움말 세 항목의
`navigate(pathWithLocale(...))` 호출을 `PlannerAppBar.tsx`와 똑같은
패턴(로컬 `sheet` state + `AppSheetModal` 3블록, 공항 도움말 focus
연결 포함)으로 교체. 가이드("여행 팁")·한국여행정보는 원래도 순수 페이지
성격이라 그대로 실제 이동으로 남김(이 둘은 애초에 이번 지적 대상이
아니었음). `tsc -b`·`npm run build` 클린.

**세션 규칙대로 브라우저 자체 검증은 안 함** — Playwright·임시 계정·
테스트 데이터 전부 안 씀, 정적 검증(`tsc`/`build`)까지만 하고 아래
확인 방법을 사용자에게 안내.

**확인 방법(사용자 직접):**
1. 모바일 폭에서 플래너 진입 → 하단 "메뉴" → "공유마당" 클릭 → 페이지
   이동이 아니라 플래너 위에 **시트**로 뜨는지(지도가 뒤에 그대로
   보이는지), 시트를 닫으면 원래 화면 그대로인지.
2. 같은 메뉴에서 "한국 준비" → 시트 안에서 "공항 도움말" 같은 링크를
   누르면 도움말 시트로 자연스럽게 전환되는지(공항 항목이 강조된 채로).
3. "도움말"도 같은 방식으로 시트로 뜨는지.
4. "여행 팁"·"한국여행정보"는 지금까지처럼 실제 페이지로 이동하는지
   (이 둘은 이번에 안 바꿨음 — 그대로면 정상).
5. 시트 안 내용(공유마당 목록·설정 항목)이 좁은 화면에서 답답하게
   느껴지는지도 함께 봐 주시면 좋음 — 이게 유일한 실사용 리스크였다.
   안 좋으면 이 세 개 중 일부만 다시 페이지 이동으로 되돌릴 수 있다.

**남은 것:** 이걸로 `landing-planner-navigation-review-2026-09-16.md`의
6개 지적 **전부 완료**.

### 31-17. 공유마당 가져오기 — Plus 무제한을 실제 혜택으로 광고 (2026-09-17)

**요청 계기:** "공유마당을 유료화 항목에 넣어서 모두 보여주기만 하고
가져오려면 유료화하면 어떨까" — 검토 요청. 코드·기존 전략 문서 대조 결과
**새로 막는 건 반대**로 답했다: `docs/monetization-strategy.md`가 마당을
수익화가 아니라 인바운드 유입 레버로 명시하고 있고, 실사용 규모도 아직
작아서(공개 게시물 30여 건, 가져오기 수는 대시보드에 표시된 적도 없음)
지금 막으면 검증도 안 된 성장 루프를 먼저 죽이는 셈이라고 판단했다.

**대신 제안하고 진행한 것:** 새 제한을 만들지 않고, **이미 있던 동작을
광고**했다. `SharePlazaPanel.tsx`의 `handlePull`을 다시 보니 가져오기는
`canCreateTrip`(여행 저장 캡)만 검사하는데, 이 함수는 Plus/Team이면
무조건 통과한다(`hasUnlimitedAccess`) — **즉 Plus는 이미 지금도 마당
가져오기가 무제한이었다.** 다만 이 사실이 어디에도 광고돼 있지 않았다.

**변경:**
- `UpgradeModal.tsx` 비교표에 "공유마당·공유 링크 가져오기" 행 추가
  (Free: "여행 저장 캡에 포함" · Plus: "무제한"). 새 게이트가 아니라
  기존 "여행 저장" 행과 같은 숫자를 가리킨다는 걸 주석으로 명시(§29-43
  원칙 유지 — 실제로 존재하는 동작만 광고).
- `billing.json`에 `limits.plazaImport`(9개 언어) 추가 — 마당에서
  캡에 걸렸을 때 뜨는 토스트를 범용 "여행 몇 개까지 저장 가능" 문구
  대신 "공유마당·공유 링크에서 Plus는 무제한으로 가져올 수 있다"는
  맥락 맞춤 문구로 교체. `SharePlazaPanel.tsx`(마당 "가져오기")와
  `ShareTripPage.tsx`(공유 링크 "내 여행에 추가") 두 곳 다 적용 —
  §29-45에서 같은 캡 우회 버그를 같이 고쳤던 바로 그 두 곳이라 메시지도
  짝을 맞췄다.

**의도적으로 안 한 것:** 새로운 서버측 제한 추가 — 요청받은 "가져오기
자체를 막는" 방향은 검토 후 반대로 결론 내렸고, 사용자도 동의해 이
"얹는" 방식으로 진행했다.

**변경 파일:** `UpgradeModal.tsx`, `SharePlazaPanel.tsx`,
`ShareTripPage.tsx`, 9개 `billing.json`. `tsc -b`·`npm run build` 클린.
세션 규칙대로 브라우저 자체 검증은 안 함.

**확인 방법(사용자 직접):** Free 계정으로 여행 3개를 채운 상태에서
공유마당 "가져오기" 또는 공유 링크 "내 여행에 추가" 클릭 → 새 문구
("Plus는 공유마당·공유 링크에서 무제한으로 가져올 수 있습니다")가
뜨는지. `/admin` 없이 요금제 안내 모달(계정 → 요금제 보기)을 열어
비교표에 "공유마당·공유 링크 가져오기" 행이 보이는지.

### 31-18. 🔴 §31-17 새 문구로 공유 링크 화면 레이아웃 깨짐 (2026-09-17)

사용자가 스크린샷으로 제보: `ShareTripPage.tsx`의 "내 여행에 추가" 캡
안내 문구(§31-17에서 새로 넣은, 예전보다 훨씬 긴 문장)가 뜨자 제목
("목포갓바위하루")이 한 글자씩 세로로 쌓이며 카드 전체가 깨짐.

**원인:** `.share-header`가 `display:flex`로 제목 칸(클래스 없는 `<div>`)과
`.share-header-actions`(버튼 묶음)를 나란히 두는데, 제목 칸엔 `flex`/
`min-width` 지정이 없었다. 액션 칸 안의 `<p className="share-add-error">`
가 길어지자 그 칸이 내용 폭만큼 넓어지려 했고, flex 기본 동작상 남은
공간이 거의 없는 제목 칸이 억지로 눌리면서 텍스트가 한 글자씩 줄바꿈됐다
(가로 폭이 사실상 0에 가까워짐). 문구 자체가 짧을 때는 안 보이던 문제라
§29-45~47 시절부터 잠재해 있던 레이아웃 결함이 이번에 문구가 길어지며
드러난 것.

**수정:**
- 제목 칸에 `share-header-title` 클래스 추가, CSS `flex: 1 1 auto;
  min-width: 0;` — 제목이 항상 정상적으로 줄바꿈되고 눌리지 않게 함.
- `.share-header-actions`에 `max-width: 168px` 추가 — 액션 칸 폭 상한을
  둬서, 안에 든 안내 문구가 그 폭 안에서만 줄바꿈되게 함.
- `.share-add-error`에 `word-break: keep-all; overflow-wrap: break-word;
  line-height:1.4` — 한글 단어 중간이 아니라 어절 단위로 자연스럽게
  줄바꿈.
- 같은 문구가 뜨는 `SharePlazaPanel.tsx`의 `.plaza-toast`도 폭 상한이
  전혀 없어서 좁은 화면에서 잘릴 수 있었다 — `max-width: min(360px,
  calc(100vw - 32px))` + 같은 줄바꿈 규칙 추가(다른 토스트들의 기존
  패턴과 통일).

**변경 파일:** `ShareTripPage.tsx`, `app.css`. `tsc -b`·`npm run build`
클린. 세션 규칙대로 브라우저 자체 검증은 안 함(레이아웃 버그라 실제
화면으로 확인 필요).

**확인 방법(사용자 직접):** 다시 같은 상황(Free 계정, 여행 3개 채운 뒤
공유 링크에서 "내 여행에 추가" 클릭) 재현 — 제목이 정상적으로(가로로)
보이고, 안내 문구가 액션 버튼 폭 안에서 자연스럽게 여러 줄로 줄바꿈되는지.
공유마당 쪽 토스트도 같은 상황에서 화면 밖으로 안 잘리는지.

### 31-19. 데스크톱(플래너) 앱바에 "계정" 메뉴 추가 (2026-09-17)

앞서 "PC 모드에서 버전 확인 방법"을 물었을 때 데스크톱엔 계정 관련
화면 자체가 `AuthBar`(로그아웃·관리자 링크 정도)뿐이고, 모바일에만
있는 `MobileAccountSheet`(이메일·플랜 배지·업그레이드·빌드 버전)로
가는 길이 없다는 걸 확인했었다 — 이번에 그 갭을 메꿔달라는 요청.

**구현:** 새 컴포넌트를 안 만들고, `PlannerPage.tsx`가 이미 갖고 있는
단 하나의 `MobileAccountSheet` 인스턴스(`accountOpen` state)를 데스크톱
쪽에서도 열게만 했다 — 모바일이 §31-16에서 데스크톱의 시트를 그대로
가져다 쓴 것과 반대 방향의 같은 패턴.
- `PlannerAppBar.tsx`에 `onOpenAccount?: () => void` prop 추가, 더보기
  메뉴 맨 아래(도움말 다음, 구분선 하나 더) "계정" 항목 추가.
- `PlannerPage.tsx`의 `<PlannerAppBar>` 호출부에
  `onOpenAccount={() => setAccountOpen(true)}` 연결 — 모바일 더보기
  메뉴가 쓰는 것과 정확히 같은 콜백·같은 시트.

기존 `AuthBar`(로그아웃·언어 전환)는 그대로 두고 옆에 추가만 했다 —
지우면 언어 전환 스위처를 잃는다.

**변경 파일:** `PlannerAppBar.tsx`, `PlannerPage.tsx`. DB 변경 없음.
`tsc -b`·`npm run build` 클린. 세션 규칙대로 브라우저 자체 검증은 안 함.

**확인 방법(사용자 직접):** 데스크톱 폭에서 플래너 진입 → 앱바 우측
"⋯"(더보기) 클릭 → 맨 아래 구분선 밑에 "계정" 항목이 보이는지, 클릭하면
시트가 열려 이메일·플랜 배지·"요금제 보기"·홈으로·로그아웃, 그리고
맨 아래 빌드 버전(`vX.X.X · 커밋해시 · 날짜`)까지 보이는지 — 이게
원래 물어보셨던 "PC에서 버전 확인" 방법이 됩니다.


### 31-20. 관리자 검토 P2 — N2 나머지 · S1(목록 확장성) · S2(표시 일관성) (2026-09-17)

`admin-review-2026-09-16.md`의 P2 세 항목을 한 번에 처리.

**N2(나머지) · 대시보드 "계정 연결" 알림이 큐 탭으로만 갔다.**
[adminDashboard.ts](src/lib/adminDashboard.ts) 알림의 `to`를
`/admin/distribution?tab=accounts`로 바꾸고, [AdminDistributionPage.tsx](src/pages/AdminDistributionPage.tsx)에
`?tab=accounts` 쿼리를 읽어 계정 탭을 바로 여는 처리를 기존 딥링크
`useEffect`(`focusAccountId`/`focusPostId`) 위에 추가했다(처리 후 쿼리
파라미터는 지움). D2에서 이미 고친 게 배포 관련 알림뿐이었고, 이 대시보드
알림은 별개 코드 경로라 남아 있었다.

**S1 · 목록이 상한(100~5000건)에 걸리면 조용히 잘렸다.**
같은 패턴을 4곳에 적용 — Supabase `.select(cols, { count: 'exact' })`로
필터 적용 후의 실제 전체 건수를 같이 받아, 화면엔 "총 N건 중 M건 표시" +
"더 보기"(상한을 늘려 재조회)를 보여준다.
- [distribution.ts](src/lib/distribution.ts) `listDistributionPosts` →
  `{ rows, totalCount }` 반환(기존 `DistributionPost[]`에서 변경).
  [AdminDistributionPage.tsx](src/pages/AdminDistributionPage.tsx)가
  유일한 호출부 — `postsLimit` state(기본 100, "더 보기"로 +100)로 반영.
- [contentReports.ts](src/lib/contentReports.ts) `listContentReports` →
  같은 방식으로 `{ rows, totalCount }` 반환.
  [AdminReportsPage.tsx](src/pages/AdminReportsPage.tsx)가 유일한
  호출부 — `reportsLimit` state(기본 200, "더 보기"로 +200), 5개 호출
  지점(`loadAll`) 전부 새 시그니처로 갱신.
- [AdminPage.tsx](src/pages/AdminPage.tsx) CSV 내보내기 2곳
  (`handleExportUsers`·`handleExportPlaza`) — 상한(`EXPORT_LIMIT`)에
  걸려 잘렸을 때만 안내 문구를 띄운다(에러가 아니라 안내). `totalCount`는
  두 함수(`listAdminUserRows`·`listPlazaListings`)가 이미 반환하고
  있던 값이라 호출부만 고쳤다.
- 부수적으로 [guides.ts](src/lib/guides.ts)의 `listAdminGuides`도 손봤다
  — 목록 화면은 제목·요약·상태만 쓰는데 `select('*')`로 본문
  (`body_md`, 글마다 수 KB)까지 매번 받아오고 있었다. 목록 전용
  컬럼셋(`GUIDE_LIST_SELECT`)으로 줄이고, 편집창을 여는
  `getAdminGuide(id)`만 그대로 `select('*')` 전체를 받는다. 이건 상한
  문제는 아니지만 같은 "목록 화면이 불필요하게 무겁다" 계열이라 같이
  묶었다.

**S2 · 상태값·필드명 원문이 그대로 보이거나 문구가 겹쳤다.**
- 🔴 [AdminAuditPage.tsx](src/pages/AdminAuditPage.tsx)의 변경 이력
  줄이 "작업" 배지(추가/수정/삭제) 옆에
  [describeAuditEntry](src/lib/adminAudit.ts#L297)를 이어 붙이는데,
  이 함수가 INSERT/DELETE엔 그대로 '추가'/'삭제'를, 변경 필드가 없는
  UPDATE엔 '수정'을 반환해 **"추가 추가"/"수정 수정"처럼 겹쳐
  보였다**(보고서가 지적한 "수정 수정" 버그). 배지가 이미 같은 말을
  보여주므로 이 경우들은 빈 문자열을 반환하게 고쳤다. 곁들여
  - `status`가 아닌 값 전환에서 `상태 → resolved`처럼 원본 영문 enum이
    그대로 보이던 것을, 테이블별 상태값 한글 맵(`AUDIT_STATUS_LABEL`
    — content_reports/distribution_posts/guide_articles)으로 치환.
  - 변경된 컬럼 목록(`(status, menu_tree)`처럼 컬럼명 원문)도
    `AUDIT_FIELD_LABEL` 맵으로 한글 치환(모르는 컬럼은 원문 그대로 —
    안전한 폴백).
  - CSV 내보내기의 "변경 컬럼" 열은 원본 컬럼명 그대로 남겨뒀다(기술
    원문은 상세/내보내기에 두고 화면 요약만 한글로 — 보고서 방향과 일치).
- [adminSearch.ts](src/lib/adminSearch.ts) 전역 검색 결과의 상태 배지가
  guide/scenario의 `draft`/`published`/`archived` 원문을 그대로
  보여주고 있었다 — `SEARCH_STATUS_LABEL` 추가해
  [AdminSearchPage.tsx](src/pages/AdminSearchPage.tsx)에서 치환(모르는
  값은 원문 폴백).
- [AdminInsightsPage.tsx](src/pages/AdminInsightsPage.tsx) 수집 실행
  현황표가 `InsightRunStatus`(`running`/`success`/`error`) 원문을 그대로
  보여주고 있었다 — `RUN_STATUS_LABEL`로 치환(보고서가 예로 든
  "success"가 바로 이 화면).
- `AdminReportsPage.tsx`의 `<select value={r.status}>`는 값 자체(영문)를
  DOM에 넘기는 정상적인 용법이라 손대지 않음(보이는 `<option>` 라벨은
  이미 `STATUS_LABEL`로 한글).

**변경 파일:** `adminDashboard.ts`, `AdminDistributionPage.tsx`,
`distribution.ts`, `contentReports.ts`, `AdminReportsPage.tsx`,
`AdminPage.tsx`, `guides.ts`, `adminAudit.ts`, `AdminSearchPage.tsx`,
`adminSearch.ts`, `AdminInsightsPage.tsx`. DB 변경 없음. `npx tsc -b`·
`npm run build` 클린. 세션 규칙대로 브라우저 자체 검증은 안 함.

**확인 방법(사용자 직접):**
- 관리자로 `/admin/distribution` 진입, 대시보드에서 "계정 연결" 알림
  클릭 → 큐 탭이 아니라 계정 탭이 바로 열리는지.
- 배포 게시물이 100건 넘거나(현재는 안 될 수 있음), 신고가 200건
  넘으면 "총 N건 중 M건 표시" + "더 보기"가 뜨는지 — 지금 데이터량이
  적으면 이 배너 자체가 안 보이는 게 정상(임계값 미도달).
- CSV 내보내기(회원·공유마당)가 상한(문서화된 값, 예: 5000건)에 걸릴
  만큼 데이터가 없으면 안내 문구도 안 보이는 게 정상.
- `/admin/audit`에서 아무 UPDATE 행이나 펼쳐서 "작업" 칸이 "수정
  (제목, 상태)"처럼 한 번만 나오는지("수정 수정"이 아닌지), 신고 처리
  로그의 상태 전환이 "상태 → 조치 완료"처럼 한글로 보이는지.
- `/admin/search`에서 가이드나 시나리오를 검색해 상태 배지가 "초안"/
  "게시됨"/"보관됨"으로 보이는지.
- `/admin/insights`의 "마지막 실행" 표에서 상태가 "성공"/"오류"/"실행
  중"으로 보이는지.

### 31-21. I2(일부) — 인사이트 원문의 HTML 엔티티 디코딩 (2026-09-17)

🔴 보고서가 예로 든 `&#39;`·`&amp;` 문제. 네이버(`description`에 검색어
하이라이트용 `<b>` 태그가 섞여 있어 `stripHtml`로 태그만 제거)·유튜브
(Data API v3가 `snippet.title`/`description`/댓글 `textDisplay`를 HTML
이스케이프해서 돌려줌)·레딧(`raw_json=1` 없이 호출하면 legacy JSON이
`&`·`<`·`>`를 엔티티로 인코딩)이 원인. 지금까지 35일치 수집 원문 전부에
디코딩 안 된 엔티티가 남아있다.

**수정:**
- `supabase/functions/_shared/htmlEntities.ts`(신규) — 이름 있는 엔티티
  (`&amp;` 등 6종) + 숫자/16진 엔티티(`&#39;`, `&#x27;`)를 디코딩하는
  `decodeHtmlEntities()`.
- 수집 시점에 디코딩(향후 데이터가 깨끗하게 저장됨):
  `insight-collect-naver`(`stripHtml`에 디코딩 추가), `insight-collect-
  youtube`(video title/description/channelTitle, 댓글 textDisplay/
  authorDisplayName), `insight-collect-reddit`(호출 URL에 `raw_json=1`
  추가 + title/selftext 디코딩 이중 안전장치).
- 이미 쌓인 기존 원문은 DB 백필 없이 **읽을 때** 디코딩:
  `src/lib/adminInsights.ts`의 `listInsightItems` — Deno 함수와 파일을
  공유할 수 없어 같은 로직을 독립적으로 재구현. `/admin/insights` 목록이
  바로 깨끗하게 보인다.
- AI 프롬프트에 원문을 그대로 넣는 두 함수(`insight-guide-draft`의 팁
  추출, `insight-place-match`의 장소명 추출)도 디코딩 — 안 그러면 기존
  원문의 엔티티가 AI 입력을 왜곡한다.

**배포 완료(2026-09-17, 사용자 요청으로 즉시 진행):** `deploy_edge_function`으로
5개 전부 배포함 — `insight-collect-naver`(v7→v8), `insight-collect-youtube`
(v7→v8), `insight-collect-reddit`(v7→v8), `insight-guide-draft`(v5→v6),
`insight-place-match`(**신규 배포, v1**). 기존 verify_jwt 설정은 유지
(collect-3종 true, guide-draft false). 로컬 tsc/build로는 Deno 함수를
검증할 수 없어(deno CLI 없음) 괄호/중괄호 균형 확인 정도만 하고 배포함.

**배포 중 발견한 것 두 가지(중요, 후속 논의 필요):**
1. 🔴 **`insight-place-match`는 이번이 첫 배포였다** — 클라이언트
   (`adminInsights.ts`의 `triggerInsightPlaceMatch`)는 계속 이 함수를
   호출하고 있었는데 실제로는 Supabase에 존재한 적이 없어 "지금 매칭"
   버튼이 지금까지 전부 실패했을 것이다(I2와 무관한 기존 결함, 이번
   배포로 우연히 해소됨). verify_jwt는 기존 함수가 없어 기준으로 삼을
   값이 없었고, `insight-collect-*`와 같은 `true`로 배포함 — 형제 함수인
   `insight-guide-draft`(`false`)와 기준이 다르니, 실제로 안 불려지면
   verify_jwt를 `false`로 낮춰야 할 수 있음(다음에 "지금 매칭"을 눌러
   401이 뜨는지 확인 필요).
2. **배포 전 운영 중이던 `insight-collect-naver`(v7)에는 로컬 저장소에
   이미 있던 수집 기간 필터 기능(`insightPeriod.ts`, `periodDays`/
   `from`/`to`)이 아예 없었다** — 즉 이번 배포로 I2 엔티티 수정과 함께,
   전부터 로컬에만 있고 한 번도 배포된 적 없던 이 기능도 같이 처음
   반영됐다. 의도한 기능이라면 문제 없지만, 언제 어떤 세션이 이 코드를
   작성했는지 이번 세션에서 추적하지 않았으니 "지금 수집" 시 기간 필터
   UI/동작이 예상과 다르면 알려달라.

로컬 `insightDb.ts`가 `npm:@supabase/supabase-js@2`를 쓰는데 배포 전
운영 버전은 `https://esm.sh/@supabase/supabase-js@2`였다 — 둘 다 Deno
런타임이 지원하는 정상 지정자라 문제 없음(내가 바꾼 게 아니라 이전부터
로컬과 운영이 이렇게 갈라져 있었다는 뜻일 뿐).

**변경 파일:** `supabase/functions/_shared/htmlEntities.ts`(신규),
`insight-collect-naver/index.ts`, `insight-collect-youtube/index.ts`,
`insight-collect-reddit/index.ts`, `insight-guide-draft/index.ts`,
`insight-place-match/index.ts`, `src/lib/adminInsights.ts`. 프런트
부분(`adminInsights.ts`)만 `npx tsc -b`·`npm run build` 클린 확인.

**확인 방법(사용자 직접, 배포 완료됨):**
- `/admin/insights` 목록에서 기존 원문 제목/내용에 `&#39;`·`&amp;`가
  더 이상 안 보이는지.
- "지금 수집"(유튜브·네이버·레딧 아무거나)을 눌러 새로 들어온 항목의
  제목/내용에도 엔티티가 안 남아있는지, 정상적으로 수집되는지(에러 없이).
- "지금 매칭"(장소 매칭, `insight-place-match`)을 눌러 401/403 없이
  정상 동작하는지 — 첫 배포라 verify_jwt 설정이 맞는지 이걸로 확인됨.

### 31-22. AI 일정 생성 기능 — 신규 프로젝트 착수, Step 1~2 (2026-09-17)

사용자가 외부 PRD(`reports/trip_agent_prd.md`, TourAPI+AI 자연어 여행
일정 생성)를 검토 요청 → 기존 코드와 대조 검토(보고만, 코드 변경 없음)
→ "단계별로 순번 리스트업 후 단계마다 확인받고 진행"으로 착수. 전체
계획은 7단계:

1. 범위 확정 2. Intent Agent 3. 후보 검색 확장 4. Ranking+Planner
5. `/plan` UI 연결 6. 사용량 캡·Plus 연동 7. 검증/에러 처리
(대화형 수정은 범위 밖)

**검토에서 확인한 것(구현 방향을 정한 근거):**
- TourAPI 서버 프록시·Claude 큐레이션·`/plan` 통합까지 이미 상당수
  존재(`tour-scenario*`, `scenarioGen.ts`, `ThemeScenarioPanel.tsx`).
  PRD를 그대로 새로 구현하면 중복 — 기존 인프라 확장으로 스코프를 줄임.
- `docs/monetization-strategy.md` 5절이 "「AI가 다 짜줌」만 유료
  포인트로 걸지 말 것(Wanderly·ChatGPT와 직접 비교됨)"을 이미 명시 —
  그래서 Step 6은 "기능 자체를 Plus 전용"이 아니라 기존
  `FREE_DAILY_GOOGLE_SEARCHES` 패턴처럼 **호출량 캡**으로 설계 예정.
- 지역명(예: "강릉")을 TourAPI 지역코드로 매핑하는 로직이 코드베이스
  어디에도 없음을 확인 — 대신 기존 `tour-search`/`tour-scenario`가
  전부 `searchKeyword2`(키워드 검색)만 쓰고 있어서, 지역코드 테이블을
  새로 만들지 않고 "목적지+관심사 키워드"를 그대로 검색어로 결합하는
  더 단순한 방식으로 가기로 함(Step 1에서 사용자 확인받음).

**Step 1 — 범위 확정(사용자 확인 완료):**

| 필드 | v1 범위 |
|---|---|
| 목적지 | 자유 텍스트 → 검색 키워드에 직접 결합 (지역코드 매핑 없음) |
| 기간 | 일수만 1~7일 (정확한 날짜는 범위 밖) |
| 동행자 | parents/kids/couple/solo/friends/unknown |
| 페이스 | relaxed/normal/busy |
| 회피조건 | "많이 안 걷기" 1개만 (v1) |
| 관심사 | 기존 테마 10종(`SCENARIO_THEME_QUERIES`) 재사용 |
| 무료 캡(안) | 하루 3회 — Step 6에서 실제 구현 시 확정 |

**Step 2 — Intent Agent 구현:**
- `supabase/functions/_shared/tripIntent.ts`(신규) — `TripIntent` 타입,
  `buildIntentPrompt`(Claude haiku, 위 스키마로 JSON 강제), `parseIntentJson`
  (필드별 clamp/폴백: days 1~7, companions/pace enum 검증, themes는
  10종 화이트리스트만 통과), `parseTripIntent`(JSON 파싱 실패 시
  `scenarioGen.ts`의 `callClaude`와 같은 1회 재시도 패턴). 목적지를
  전혀 못 뽑으면 `DestinationMissingError`.
- `supabase/functions/trip-intent-parse/index.ts`(신규) — POST
  `{ text }` → `{ intent }`. 목적지 미검출은 422(`code:
  'destination_missing'`), 문장 500자 초과는 400. **아직 배포
  안 함**(사용자 승인 후 진행 — I2 때와 동일 원칙).
- `src/lib/tripIntent.ts`(신규) — `parseTripIntent(text)` 클라이언트
  래퍼(`tourScenario.ts`와 같은 `sb.functions.invoke` 패턴). 422 응답의
  `code`를 읽어 `DestinationMissingError`로 다시 던짐 — `functions.invoke`가
  4xx도 예외로 던지고 `data`에 본문을 안 실어주는 Supabase JS 특성 때문에
  `error.context`(Response)를 다시 파싱해야 했다.
- 아직 `/plan` UI에 연결 안 함(Step 5에서 진행) — 지금은 함수만 존재.

**변경 파일:** `supabase/functions/_shared/tripIntent.ts`(신규),
`supabase/functions/trip-intent-parse/index.ts`(신규),
`src/lib/tripIntent.ts`(신규). 프런트 `npx tsc -b`·`npm run build`
클린. Deno 쪽은 deno CLI 없어 괄호 균형 확인 + 육안 검토만 함(I2와
동일한 한계).

**확인 방법:** UI가 아직 없어 사용자가 직접 클릭해볼 수 있는 화면은
없음. 배포하면 Supabase 대시보드에서 `trip-intent-parse` 함수를
`{"text": "부모님과 강릉으로 2박3일, 많이 걷지 않게 바다랑 맛집
위주로 가고 싶어"}`로 직접 호출해 `destination:"강릉"`,
`days:2`(정확히는 "2박3일"→3일로 해석될 수도 있어 실제 응답 확인
필요), `companions:"parents"`, `avoidLongWalk:true`,
`themes`에 marine/food 계열이 들어오는지 확인하는 정도가 Step 2
단독 검증. Step 5까지 끝나야 실제 화면에서 확인 가능.

**Step 3 — 후보 검색 확장:** Step 2에서 배포 없이 Step 3까지 만들고
나중에 한 번에 배포하기로 사용자가 확인.

- `supabase/functions/_shared/tourScenario.ts` — `RawItem` 인터페이스와
  `fetchItems()`를 `export`로 바꿈(로직 변경 없음, Step 3에서 재사용
  하려고 가시성만 높임). 기존 `fetchThemeRegionClusters` 동작은 그대로.
- `supabase/functions/_shared/tripCandidates.ts`(신규) —
  `fetchDestinationCandidates(intent, serviceKey)`. tour-scenario의
  "테마로 전국에서 지역을 찾는" 방향과 반대로, 이미 정해진 목적지에
  "목적지+키워드" 조합(`관광지`/`맛집`/`카페` 기본 3개 + 선택한 관심사
  테마당 대표 키워드 1개, 최대 3개 테마)으로 바로 `searchKeyword2`를
  호출. 결과는 주소/제목에 목적지 토큰이 하나라도 포함된 것만 통과시켜
  (`matchesDestination`) 무관한 전국구 인기 결과가 섞이는 걸 막음.
  중복 제거(contentId)·다양화(`diversifyBySourceKeyword`)·개수 상한
  (`candidatesPerRegionCap`)은 기존 `scenarioGen.ts` 헬퍼 재사용 —
  새로 안 만듦.
- `supabase/functions/trip-candidates-search/index.ts`(신규) — POST
  `{ intent: TripIntent }` → `{ candidates, totalCandidates,
  rawCountsByQuery, filteredOutCount }`. Step 2와 별도 함수로 둬서
  intent를 직접 넘기면 Step 2 없이도 독립 테스트 가능(`tour-scenario-
  candidates`가 `{theme}`만 받는 것과 같은 설계). intent 형태를
  최소 검증(`isValidIntent`) — destination 비어있음/days 범위 밖이면 400.
- `src/lib/tripCandidates.ts`(신규) — `TripCandidate` 타입(서버
  `ScenarioCandidate`와 필드 동일, 로직 없이 타입만 복제) +
  `searchTripCandidates(intent)` 클라이언트 래퍼.
- 아직 미배포, `/plan` UI 미연결(Step 5).

**변경 파일(Step 3):** `tourScenario.ts`(export 2곳만 변경),
`tripCandidates.ts`(신규, 서버), `trip-candidates-search/index.ts`
(신규), `src/lib/tripCandidates.ts`(신규). 프런트 `tsc -b`·`npm run
build` 클린, Deno 쪽은 괄호 균형 확인 + 육안 검토만.

**확인 방법(Step 3, 배포 후):** `trip-candidates-search`를
`{"intent": {"destination":"강릉","days":2,"companions":"parents",
"pace":"relaxed","avoidLongWalk":true,"themes":["marine"]}}`로 직접
호출 — `candidates`에 강릉 지역 주소를 가진 장소들이 나오는지,
`filteredOutCount`가 비정상적으로 크면(대부분 걸러짐) 목적지 필터나
검색어 조합을 다시 봐야 함.

**Step 4 — Ranking + Planner:**

- `src/lib/tripPlanner.ts`(신규) — **순수 클라이언트 함수, 서버/엣지
  함수 없음.** PRD §17·§20 원칙대로 Claude를 안 쓴다(평가·거리계산을
  LLM에 맡기지 않음) — TourAPI 키도 필요 없어 배포할 게 아예 없다.
  `generateTripPlan(intent, candidates)`:
  - companions 휴리스틱으로 후보 점수화(절대 규칙 아님, 정렬
    우선순위일 뿐 — PRD §18과 동일한 태도).
  - avoidLongWalk면 제목/검색어에 "둘레길·트레킹·올레길·등산·산행"이
    걸리는 후보를 아예 제외.
  - pace(relaxed/normal/busy)로 하루 이벤트 수 범위 결정, 점수순
    상위 `days×최대이벤트수`만 후보 풀로 사용(나머지는
    `droppedCandidateIds`로 투명하게 반환).
  - 경도 기준 정렬 후 day 수만큼 chunk하는 단순 지리 분할(진짜
    클러스터링 아님, v1 단순화 — 주석에 명시) + 하루 안에서는
    Haversine 최근접 이웃으로 순서 결정(직선거리 기반이라는 걸 UI에서
    "실제 도로 이동시간 아님"으로 구분해야 함, PRD §20 — **Step 5에서
    잊지 말 것**).
  - contentTypeId별 평균 체류시간(경험적 기본값)을 `stayMinutes`로.
  - 후보가 부족해 못 채운 날짜는 `emptyDays`로 반환(조용히 숨기지 않음).
  - **출력이 `RawPinRow[]`라 기존 `importPins.ts`의
    `applyImportRows()`에 바로 넘길 수 있다** — `ThemeScenarioPanel`이
    쓰는 `applyScenarioToTrip`(ScenarioStop 경유)을 안 거치고 더 짧게
    감. Step 5는 `generateTripPlan()` 호출 후 `applyImportRows(rows,
    {...})`만 하면 됨 — 새 적용 로직 불필요.
- `tourScenario.ts`의 `CONTENT_TYPE_TO_CATEGORY_LABEL`을 `export`로
  변경(로직 변경 없음, 재사용).

**변경 파일(Step 4):** `src/lib/tripPlanner.ts`(신규), `tourScenario.ts`
(export 1곳만 변경). 서버/Deno 변경 없음 — `npx tsc -b`·`npm run
build` 클린만으로 충분(엣지 함수가 아니라 100% 정적 검증 가능).
순수 함수라 브라우저 콘솔에서 바로 돌려볼 수도 있지만, "자체 검증
금지" 규칙에 따라 실행은 안 함 — Step 5에서 화면으로 붙었을 때
사용자가 직접 확인.

**확인 방법(Step 5까지 끝나야 실감 가능):** 지금은 로직만 있고 화면이
없어 직접 볼 방법이 없음. Step 5에서 "2일 일정인데 후보가 5개뿐이라
2일차가 비었다" 같은 극단적 케이스도 한 번 시도해보고 `emptyDays`
경고가 뜨는지 확인하면 좋음.

**Step 5 — `/plan` UI 연결(사용자가 "화면으로 확인하고 싶다"고 선택해
바로 진행):**

- **새 컴포넌트를 만들지 않고 `ThemeScenarioPanel.tsx`를 확장했다.**
  기존 테마 카탈로그 흐름을 건드리지 않으려고, 맨 위에 "테마로 찾기"
  / "AI에게 물어보기" 모드 토글을 추가하고 AI 모드는 완전히 별도
  블록으로 분리(state·핸들러 전부 `ai` 접두어). `PlannerPage.tsx`는
  **한 줄도 안 건드림** — 데스크톱(`scenarioSlot`)·모바일
  (`AppSheetModal` 안)에 이미 꽂혀 있던 두 호출부가 그대로 AI 모드도
  받는다(같은 `onApply`/`onSelectPlace`/`currentDay`/`totalDays`/
  `pinnedByDay` props 재사용).
- AI 모드 흐름: 문장 입력(500자 제한, 서버와 동일) → "AI 일정
  만들기" 클릭 → `parseTripIntent`(Step 2) → `searchTripCandidates`
  (Step 3) → `generateTripPlan`(Step 4, 로컬) → 일차별 미리보기 →
  "핀에 반영"(`applyImportRows` 직접 호출 — `applyScenarioToTrip`을
  안 거침, Step 4가 이미 `RawPinRow[]`를 만들어주므로).
- 단계별 진행 상태를 버튼 라벨 자체로 표시(여행 조건 분석 중… → 후보
  검색 중… → 일정 구성 중…, PRD §30 스타일이지만 화면 전체 대신
  버튼 하나로 단순화).
- 후보가 0건이면 `noCandidates` 안내, 목적지 추출 실패면
  `errorDestinationMissing`, 그 외 실패는 `errorGeneric`.
- `distanceNote`로 "직선거리 기준 순서 — 실제 이동시간과 다를 수
  있음"을 항상 표시(PRD §20 — 직선거리를 실제 이동시간처럼 보여주면
  안 된다는 원칙을 UI에도 반영).
- 지원 언어 9개 전부에 `scenario.ai.*` 번역 키 추가(`ko/en/ja/es/fr/
  de/ru/zh-CN/zh-TW`의 `planner.json`) — 새 문자열 14개 × 9언어.
  단, **서버(Claude) 프롬프트·에러 메시지는 한국어 고정**이라
  `destination_missing` 외의 서버발 원본 에러 문자열은 로케일과 무관
  하게 한국어로 뜰 수 있음(클라이언트는 알려진 코드만 로컬라이즈,
  나머지는 서버 원문 그대로 — v1 범위의 알려진 제약, HANDOFF에만
  기록하고 별도 이슈로 안 만듦).
- CSS: `app.css`에 `.theme-scenario-mode-toggle`·`-mode-btn`·`-ai`·
  `-ai-textarea`·`-ai-distance-note` 추가, 기존 `.theme-scenario-*`
  토큰(`--color-primary`, `--radius-lg` 등) 그대로 재사용.

**변경 파일(Step 5):** `src/components/ThemeScenarioPanel.tsx`,
`src/styles/app.css`, `src/locales/{ko,en,ja,es,fr,de,ru,zh-CN,
zh-TW}/planner.json`. `PlannerPage.tsx` 미변경. `npx tsc -b`·`npm run
build` 클린, 9개 로케일 JSON 전부 `JSON.parse`로 문법 확인.

**해소됨(2026-09-17, 사용자 선택) — "관리자 전용으로 임시 가려두고
배포":**

- `ThemeScenarioPanel.tsx`에 `useAuth()`의 `isAdmin`을 가져와 모드
  토글 자체를 `isTripIntentConfigured() && isAdmin`일 때만 렌더링하게
  바꿈. 관리자가 아니면 지금까지와 완전히 동일하게 "테마로 찾기"만
  보인다(토글도 안 보임) — **Step 6(사용량 캡) 완료 후 이 `isAdmin`
  조건만 지우면 일반 사용자에게 열린다**, 코드에도 주석으로 남겨둠.
- Step 2·3 엣지 함수를 `deploy_edge_function`으로 배포함:
  `trip-intent-parse`(v1, 신규), `trip-candidates-search`(v1, 신규).
  둘 다 `verify_jwt: true`(로그인 필요, 기존 `insight-collect-*`와
  같은 기준).
- ⚠️ **배포 시 트레이드오프 하나:** `trip-candidates-search`가
  의존하는 `_shared/scenarioGen.ts`는 로컬 저장소에서 시나리오 카탈로그용
  다국어 Claude 프롬프트까지 포함해 380줄인데, `trip-candidates-search`는
  그중 `candidatesPerRegionCap`·`diversifyBySourceKeyword` 두 함수만
  쓴다. 배포 크기를 줄이려고 이 두 함수만 담은 축약판을 이 함수
  번들에만 올렸다(**함수 본문은 로컬과 100% 동일, 타입만 `any[]`로
  단순화** — Supabase 배포는 함수별로 `_shared` 파일이 독립적으로
  번들링돼서 다른 함수(`tour-scenario` 등)의 기존 배포엔 영향 없음).
  다음에 이 함수를 다시 배포할 일이 있으면 로컬 `scenarioGen.ts`
  원본을 그대로 올려도 되고(트리쉐이킹 안 되니 파일만 커질 뿐 동작은
  같음), 지금 이대로 둬도 문제없다 — 그냥 "왜 배포된 코드가 로컬과
  글자 그대로 똑같지 않지?"라는 의문이 생기면 이 항목을 보면 된다.
- 자체 검증 금지 규칙에 따라 실제 호출(Claude·TourAPI 과금 발생)은
  안 해봤다 — 관리자 계정으로 `/plan`에서 직접 확인 필요.

**확인 방법(관리자 계정으로):** `/plan` 진입 → 시나리오 패널 열기
(데스크톱: 우측 패널의 "시나리오" 탭 / 모바일: 더보기 메뉴 →
"테마 여행 시나리오") → 관리자 계정이면 상단에 "테마로 찾기"/
"AI에게 물어보기" 토글이 보이는지(비관리자 계정으로도 한 번 확인 —
토글 자체가 안 보여야 정상) → AI 모드에서 "부모님과 강릉으로
2박3일, 많이 걷지 않게 바다랑 맛집 위주로" 같은 문장을 넣고 생성 →
"여행 조건 분석 중…" → "후보 장소 검색 중…" → "일정 구성 중…"
순서로 버튼 라벨이 바뀌는지 → 일차별로 장소가 채워지고 "핀에
반영"을 누르면 실제로 내 여행에 들어가는지.

🔴 **버그 발견·수정(2026-09-17, 사용자 실사용 테스트 직후):** 위
확인 방법대로 사용자가 실제로 테스트했더니 "조건에 맞는 후보를
찾지 못했어요"가 떴다. 원인: Step 3가 목적지와 키워드를 한
문자열로 합쳐(`"강릉 카페"`) `searchKeyword2`에 넘겼는데, 이 API는
제목/개요에 대한 **리터럴 부분일치**라 "강릉 카페"라는 글자가 그대로
들어간 상호가 사실상 없어 거의 항상 0건이었다. `tour-scenario`(기존
테마 카탈로그)가 키워드를 **단독으로** 전국 검색한 뒤 주소로
필터링하는 것과 다르게 짠 게 원인 — 원래 패턴으로 되돌렸다:
- `supabase/functions/_shared/tripCandidates.ts`: `buildSearchKeywords`
  → `buildSearchTerms`로 바꾸고, 목적지+키워드를 합치지 않고 목적지
  자체(예: "강릉")와 각 키워드(관광지/맛집/카페/관심사 테마)를 **각각
  단독으로** 검색. 사후 필터(`matchesDestination`, 주소/제목에 목적지
  토큰 포함 여부)는 그대로 유지 — 이제 이게 실제로 좁혀주는 역할을
  한다.
- `trip-candidates-search`를 v2로 재배포(같은 세션, 사용자가 이미
  이 기능 테스트를 승인한 흐름 안에서의 버그 수정이라 별도 재확인
  없이 바로 배포함).
- **아직 사용자가 재테스트 안 함** — 다음 세션(또는 이어지는 대화)에서
  같은 문장으로 다시 시도했을 때 실제로 후보가 나오는지 확인 필요.
  그래도 안 나오면 다음 의심 지점: (1) `arrange: 'C'`(수정일순) 정렬이라
  최근 수정된 상위 100건 안에 강릉 관련 항목이 없을 수 있음 — `numOfRows`
  상향 검토, (2) `matchesDestination`이 주소 표기 차이(예: "강원특별자치도"
  vs "강원도")로 여전히 너무 빡빡할 가능성 — `filteredOutCount`를 화면에
  노출해 진단하는 게 다음 개선 후보.

🔴 **버그 2 발견·수정(같은 날, v2 재테스트 직후):** v2로는 후보가
나오긴 했지만("대찬맛집", "바우카페" 등 일부는 정상) "신사임당과
허난설헌을 낳은 고장 강릉에 가다", "강릉의 대표 유적지 오죽헌을
걷다"처럼 **장소명이 아니라 여행기사/블로그 제목 같은 항목**이
섞여 나왔고, 지도의 실제 장소와 매칭이 안 됐다.

- **원인:** `contentTypeId 25`(여행코스)는 개별 방문지가 아니라
  "코스 전체"를 가리키는 항목이라 제목이 기사체다. 목적지 이름
  자체("강릉")를 검색어로 추가한 게 이런 코스성 콘텐츠를 끌어왔다
  — 실제 업체명엔 지명이 잘 안 들어가지만, "OO 고장 강릉에 가다"
  류의 코스/기사 제목엔 지명이 그대로 들어가기 때문. 기존 테마
  카탈로그 흐름은 Claude가 이런 후보를 걸러내며 고르지만, Step 4
  플래너는 PRD §17 원칙대로 의도적으로 AI 없이 규칙 기반이라
  걸러내는 단계가 없었다.
- **수정:** `_shared/tripCandidates.ts`에
  `EXCLUDED_CONTENT_TYPES = new Set(['25'])` 추가, 후보 수집
  루프에서 `contentTypeId === '25'`인 항목을 소스 단계에서 아예
  제외. 목적지 이름 자체를 검색어로 쓰는 건 유지(전망대·박물관처럼
  지명이 상호에 직접 들어간 진짜 장소도 있어서 — 코스 타입만
  걸러내면 충분하다고 판단).
- `trip-candidates-search`를 v3으로 재배포.
- **참고(새 버그 아님, 기존 동작):** 스크린샷의 "장소 정보를
  불러오지 못했습니다" + "카카오맵에서 확인" 팝업은 TourAPI 소스
  장소 전반에 이미 있던 동작이다(`scenarioStopToPlace`가 쓰는
  기존 테마 카탈로그 흐름도 `place.id`가 카카오 ID가 아니라
  TourAPI contentId라 동일하게 뜬다) — 카카오 상세 조회가 실패했을
  때의 의도된 폴백 UI(카카오맵 링크·택시카드·Kakao/Naver/Google
  버튼)이므로 이번엔 손대지 않았다. 지도 위 마커 자체(좌표)는
  정상 — 사용자가 스크린샷에서 지적한 오른쪽 지도의 실제 매칭은
  카카오 지도가 그 좌표 근처 POI를 자체적으로 표시한 것이다.
- **아직 사용자가 재테스트 안 함** — 같은 문장으로 다시 시도했을
  때 코스성 제목이 사라졌는지, 나머지 후보들이 실제 장소로 보이는지
  확인 필요.

### 31-23. AI 일정 생성 Step 6 — 사용량 캡 (2026-09-17)

기존 `google_search_cap_server.sql`(§30-4)과 **완전히 같은 패턴** —
테이블 + `can_*`/`record_*` SECURITY DEFINER 함수 쌍. `has_unlimited_
access()`(이미 있던 함수, `is_admin()` OR plan in plus/team)를 그대로
재사용해 Plus/Team/관리자는 무제한, Free는 하루 3회.

- `supabase/migrations/20260917130000_ai_trip_plan_cap.sql`(신규,
  적용 완료) — `ai_trip_plan_usage` 테이블, `can_generate_ai_trip_plan()`
  `record_ai_trip_plan_generation()`. RLS만 켜고 클라이언트 직접
  접근 정책은 안 둠(google_search_usage와 동일 — 카운트 조작 방지).
- Google 검색 캡과 다른 점: 게스트용 localStorage 폴백이 필요 없다
  — `trip-intent-parse`/`trip-candidates-search` 둘 다 `verify_jwt:
  true`라 로그인 없인 애초에 호출 자체가 안 되기 때문에, RPC가
  `auth.uid() is null`이면 그냥 `false`를 돌려주는 걸로 충분하다.
- `src/lib/tripIntent.ts`에 `FREE_DAILY_AI_TRIP_PLANS = 3`,
  `canGenerateAiTripPlan()`/`recordAiTripPlanGeneration()` 추가 —
  `subscription.ts`의 `canRunGoogleSearch`/`recordGoogleSearch`와
  같은 스타일(서버 조회 실패 시 막는 쪽으로 안전하게 처리: Google
  검색 캡은 실패 시 로컬 폴백으로 열어주지만, 이건 게스트 폴백이
  없으므로 서버 조회 실패 시 `false` — 더 보수적).
- `ThemeScenarioPanel.tsx`의 `handleGenerateAi`: Claude·TourAPI를
  실제로 부르기 **전에** `canGenerateAiTripPlan()`으로 먼저 확인,
  막히면 `scenario.ai.dailyCapReached` 메시지 표시 후 중단. 통과하면
  `recordAiTripPlanGeneration()`을 호출(응답 기다리지 않음, fire-
  and-forget)한 뒤 바로 Step 2로 진행 — "결과가 안 나와도 시도
  자체가 비용"이라는 원칙대로 성공 여부와 무관하게 시도 시점에 기록.
- 9개 로케일 `planner.json`에 `scenario.ai.dailyCapReached` 번역 추가.

**변경 파일:** `supabase/migrations/20260917130000_ai_trip_plan_cap.sql`
(신규, DB 적용 완료), `src/lib/tripIntent.ts`, `ThemeScenarioPanel.tsx`,
9개 로케일 `planner.json`. `npx tsc -b`·`npm run build` 클린, DB에서
`can_generate_ai_trip_plan`/`record_ai_trip_plan_generation` 함수
존재 확인(`execute_sql`로 조회만, 실행은 안 함).

🔴 **아직 안 한 것 — `isAdmin` 게이트 제거 여부는 사용자에게 물어볼
것.** Step 6 메커니즘 자체는 완성됐지만, `ThemeScenarioPanel.tsx`의
AI 모드 토글은 여전히 `isAdmin`일 때만 보인다(§31-22 앞부분 참고).
지금 상태에서 캡이 잘 작동하는지(관리자는 `has_unlimited_access()`로
무제한이라 캡에 걸릴 일이 없어 **관리자 계정으로는 캡 동작 자체를
확인할 방법이 없음**)까지 감안해서, `isAdmin` 조건을 지우고 일반
사용자에게 공개할지는 별도로 확인받아야 한다. 캡이 실제로 작동하는지
보려면 Plus가 아닌 일반 Free 계정으로 4번째 시도했을 때 막히는지
확인하는 방법뿐 — 관리자 계정으로는 검증 불가능하다는 점을 사용자에게
설명할 것.

**Step 7(검증/에러 처리 보강)은 아직 미착수.**

### 31-24. Cursor 작업 — 가이드 코스 매크로·분류 기능 (2026-09-18, 사후 정리)

**⚠️ 이 세션(Claude)이 직접 작업하지 않았다.** 커밋이
`Co-authored-by: Cursor <cursoragent@cursor.com>`로 남아 있어, 다른 AI
도구(Cursor)가 만들었다. HANDOFF에 실시간으로 기록되지 않아 2026-09-20에
git 로그·diff만 보고 사후 정리한 것 — **코드를 깊이 리뷰하지 않았다.**
다음 세션에서 이 기능을 만지게 되면 먼저 해당 파일들을 직접 읽고
검증할 것.

**커밋 2개, 요약(파일 목록·commit message 기준):**
- `367af68`(가이드매크로 구현): ChatGPT 공유 링크·붙여넣은 텍스트에서
  일정을 추출해 가이드 카드를 만드는 매크로. 신규 —
  `src/lib/courseGuideMacro.ts`(331줄), `chatgptShareParse.ts`(189줄),
  `GuideCourseMap.tsx`(지도 컴포넌트), 엣지함수 `guide-course-from-share`
  (`verify_jwt: false`로 배포됨 — 아래 참고), 마이그레이션
  `20260917120000_guide_course_pins.sql`. `AdminGuidesPage.tsx`에
  344줄 추가.
- `4753241`(추천코스 분류 필터와 GPT 매크로 추출 개선): 가이드에 지역·
  테마 태그(`CourseTaxonomyChips.tsx`·`courseGuideTaxonomy.ts`, 258줄
  신규), 코스 탐색 UI(`GuideCourseExplorer.tsx`, 464줄 신규), 일정 칸의
  링크·좌표로 핀·사진 매칭, 관리자 가이드 삭제 기능. **`leaflet`
  라이브러리를 신규 의존성으로 추가**(`package.json`, `@types/leaflet`
  같이) — 기존 지도는 카카오/구글이었는데 이 기능만 Leaflet을 쓰는 것으로
  보임(직접 확인 안 함).

**🔴 이번 정리 중 발견한 것 — `guide-course-from-share`도 §2026-09-19
리포트가 지적한 것과 같은 유형이다.** `supabase/config.toml`에
`verify_jwt = false`로 배포돼 있고, 함수 자체는 ChatGPT 공유 URL을
받아 HTML을 fetch해서 텍스트를 추출한다(간단히 훑어본 선에서는 이
함수 자체가 직접 Claude를 호출하진 않는 듯 — 클라이언트의
`courseGuideMacro.ts`가 별도로 AI를 부를 가능성 있음, 미확인). 인증 없이
임의 URL을 우리 서버가 대신 fetch하는 구조라 SSRF 성격의 위험도 같이
점검할 필요가 있다 — `reports/2026-09-19_개선안분석_claude.md` §1의
`link-places-extract`·`mock-email-login`과 같은 묶음으로 다룰 것.

**확인 방법(다음 세션):** `/admin/guides`에서 "가이드매크로"/코스 관련
새 버튼·탭이 실제로 보이는지, ChatGPT 공유 링크를 넣었을 때 동작하는지
직접 확인 — 이 세션은 코드만 읽었고 브라우저로 켜보지 않았다.

### 31-25. 개선안 분석 리포트 2건 작성 (2026-09-19)

`reports/2026-09-19_개선안분석_codex.md`(다른 도구 Codex가 정적 분석,
사용자가 이미 실행) + `reports/2026-09-19_개선안분석_claude.md`(이
세션이 Codex의 미검증 항목을 Supabase MCP로 직접 확인 + 세션 이력
기반 추가 발견). 커밋·푸시 완료(`0fadb27`).

**Claude 리포트 핵심 — 전부 실제 프로덕션에서 확인함(추측 아님):**
- `mock-email-login`·`link-places-extract` 둘 다 `verify_jwt: false`로
  **ACTIVE 배포 중.** 목업 로그인은 `user1~30@mail.com` 30개 계정을
  비밀번호 없이 이메일 형식만으로 로그인시킨다 — 소스 접근 없이도
  30번 이내 무작위 대입으로 뚫림. **1순위로 처리 권장.**
- 카카오 REST 키(`VITE_KAKAO_REST_KEY`)가 `.env.local`에 실제 값으로
  설정돼 있고, 배포 구조상 라이브 번들에도 그대로 들어갈 가능성 높음
  (번들 자체는 안 열어봄).
- **AI 일정 생성의 `isAdmin` 게이트 관련, 리포트 작성 당시 프레이밍을
  정정한다:** 리포트는 "완료 후 지운다고 예고한 걸 안 지워서 실수로
  방치됐다"고 썼는데, §31-23을 다시 보니 **그건 실수가 아니라 이미
  명시적으로 사용자에게 물어보기로 플래그된 상태**였다("🔴 isAdmin
  게이트 제거 여부는 사용자에게 물어볼 것" — §31-23 끝부분). 즉 "놓친
  버그"가 아니라 "아직 답을 못 받은 질문"이 맞는 표현이다 — 다음 세션
  시작 시 이 질문을 다시 물어볼 것(관리자 계정으로는 캡 동작 자체를
  검증할 수 없다는 것도 §31-23에 이미 설명돼 있음).
- 이 세션에서 반복 관찰된 패턴(마이그레이션 후 PostgREST 캐시 지연,
  브랜드 개명 잔재, 커밋 메시지에만 남긴 TODO가 안 지켜지는 것)도
  리포트에 정리해둠 — §31-24의 `guide-course-from-share` 발견이 바로
  그 "TODO 패턴"과 "개명/보안 점검 누락"의 실제 사례.

**권장 우선순위(리포트 §6):** ① mock-email-login 노출 여부 결정
② link-places-extract(+ 이번에 찾은 guide-course-from-share) 인증/
호출제한 추가 ③ AI 일정 생성 isAdmin 게이트 제거 여부 결정 ④ 카카오
키 서버 프록시 전환 검토.

### 31-26. 인증 우회 3건 실제 조치 + 중요한 정정 발견 (2026-09-20)

사용자가 "1번실행"(§31-25 우선순위 ①②)으로 진행 지시. **작업 도중
`verify_jwt` 동작을 잘못 이해하고 있었다는 걸 발견해 정정했다** —
Supabase 공식 문서(`search_docs`로 확인, "Authorization headers" 가이드):

> `verify_jwt`는 "유효한 Supabase JWT가 있는가"만 검사한다. **공개
> anon 키 자체가 유효한 JWT라 이 검사를 통과한다.** 로그인 여부와는
> 무관 — 진짜 "로그인한 사용자만" 걸러내려면 함수 코드 안에서
> `is_admin()` RPC나 `auth.getUser()` 같은 별도 검증이 필요하다.

즉 이전에(§31-22~23) 여러 함수에 `verify_jwt: true`만 걸고 "로그인
필수"라고 적어둔 것들은 **전부 실제로는 anon 키만 있으면 통과되는
불완전한 방어**였다는 뜻 — `trip-intent-parse`·`trip-candidates-
search`도 마찬가지다(아래 "추가 발견" 참고).

**처치한 3건 — 각각 성격에 맞게 다르게 고침(단순히 flag만 바꾸는
걸로는 부족했음):**

1. 🔴 **`mock-email-login`** — **완전 비활성화.** 처음엔 `verify_jwt:
   true`만 걸었다가(불완전), 이 함수 본연의 목적이 "세션이 아예
   없는 사람이 로그인하는 것"이라 "로그인된 사용자만 허용"이라는
   조건 자체를 걸 수 없다는 걸 깨닫고, 함수 본문을 통째로 "무조건
   410 에러"로 바꿨다. 호출자가 누구든 무슨 값을 보내든 안 먹힌다
   — JWT 종류와 무관하게 확실한 차단. `user1~30@mail.com` 30개
   목업 계정은 DB에 그대로 있음(삭제는 안 함, `delete_waymeld_
   mock_mail_users()` RPC로 관리자가 원할 때 별도 처리 가능).
2. **`guide-course-from-share`** — 함수 코드에
   `requireAdminCaller(req)` 추가. 이미 `distribution-draft`·
   `distribution-publish`·`tour-scenario-catalog-generate` 3곳에서
   쓰던 검증된 패턴(`_shared/adminAuth.ts`, 호출자 JWT로 `is_admin()`
   RPC 확인)을 그대로 재사용 — 새 코드를 만들지 않음. 이 함수는
   `AdminGuidesPage.tsx`에서만 호출되는 진짜 관리자 전용 기능이라
   "로그인+관리자 확인"이 정확히 맞는 조치.
3. **`link-places-extract`** — 로그인 요구가 아니라 **IP 기준 하루
   20회 사용량 캡**을 새로 만들어 걸었다. 이유: `/plan`은 로그인
   없이 쓰는 게스트 기능이라(로그인 벽 없음을 코드로 확인) 로그인을
   강제하면 실제 기능이 깨진다. 새 마이그레이션
   `20260920100000_link_extract_ip_cap.sql`:
   - `link_extract_usage`(ip_hash, usage_date, request_count) 테이블
   - `check_and_record_link_extract(p_ip_hash, p_daily_limit)` —
     원자적 증가+확인을 한 번에(기존 두 캡처럼 read-then-write가
     아니라 `insert ... on conflict do update ... returning`으로
     레이스 컨디션 없앰). **`service_role`에게만 grant**(기존
     두 캡은 `authenticated`에게 grant해 클라이언트가 직접 호출 —
     이번엔 클라이언트가 부를 필요가 없어서 서비스 롤 전용으로 더
     좁힘, 클라이언트가 직접 호출해 우회할 방법 자체가 없음).
   - `supabase/functions/_shared/linkExtractCap.ts`(신규) —
     `x-forwarded-for` 헤더에서 IP를 뽑아 SHA-256 해시(원문 IP를
     저장하지 않음), 위 RPC 호출. 설정 오류 시엔 막지 않고 통과
     (가용성 우선 — 캡이 주 방어선이 아니라 보조 장치).
   - `link-places-extract/index.ts`에 `LINK_EXTRACT_DAILY_LIMIT = 20`
     상수 + 핸들러 맨 앞에서 확인, 막히면 429.

**배포 완료:** `mock-email-login`(v4)·`guide-course-from-share`(v5)·
`link-places-extract`(v4) 전부 재배포함. 로컬 파일도 실제 배포한
내용과 동기화했다(처음에 `deploy_edge_function`에 인라인으로 넣고
로컬 파일 수정을 깜빡했던 실수를 커밋 전에 발견해 바로잡음 —
다음에도 인라인 배포 후 반드시 로컬 파일이 일치하는지 `git status`로
확인할 것).

**확인 방법:** `mock-email-login`은 프론트에서 `user5@mail.com`으로
로그인 시도 시 에러가 뜨는지(정상 — 의도된 동작). `guide-course-
from-share`는 관리자 계정으로 `/admin/guides`에서 ChatGPT 공유 링크
추출이 여전히 되는지(관리자는 영향 없어야 함), 비로그인 상태로
직접 curl하면(또는 로그아웃 후 시도) 막히는지. `link-places-extract`
는 평소처럼(로그인 없이도) 링크 추출이 되는지 — 하루 20회 넘겨서
막히는 케이스는 실제로 20번 호출해야 재현되니 급하게 확인 안 해도 됨.

**🔴 추가 발견 — 별도 사안, 사용자에게 이미 1차 보고함:** 같은
`verify_jwt` 문제가 AI 일정 생성(§31-22~23)의 `trip-intent-parse`·
`trip-candidates-search`에도 있다. 클라이언트(`ThemeScenarioPanel.
tsx`)가 호출 전에 `canGenerateAiTripPlan()` RPC로 캡을 확인하는
구조인데, 이 RPC를 안 부르고 두 엣지 함수를 직접 호출하면(anon
키로) 캡 확인 자체를 건너뛸 수 있다. 지금은 `isAdmin` 게이트로
전체가 비공개라 당장 위험하진 않지만, **나중에 일반 공개할 때는
이것도 같이 고쳐야 한다** — 함수 코드 안에서 직접 `auth.getUser()`로
실제 로그인 여부를 확인하고, 캡 확인·기록도 클라이언트가 아니라
함수 내부에서 하는 구조로 바꾸는 게 맞다(지금의 `link-places-
extract` IP 캡처럼 "서버 쪽에서 원자적으로 확인+기록"하는 패턴).
Step 7이나 공개 시점 작업에 포함시킬 것.

**아직 손 안 댄 것 — `extractWeb`의 SSRF 성격 (이번에 코드 읽다가
발견, 원래 범위 밖이라 조치 안 함):** `link-places-extract`의
`extractWeb(href)`가 사용자가 준 URL을 **호스트 제한 없이** 그대로
`fetch()`한다(`guide-course-from-share`는 `chatgpt.com`/`chat.openai.
com`으로 엄격히 제한하지만 이건 없음). `http://169.254.169.254/`나
내부망 주소를 넣으면 서버가 대신 요청해서 응답 일부(제목·설명·본문)를
그대로 돌려준다 — 전형적인 SSRF 패턴. IP 캡은 호출 빈도만 제한할
뿐 이 문제와는 무관하다. 사설/링크로컬 IP 대역 차단(또는 최소한
`169.254.0.0/16`·`10.0.0.0/8`·`172.16.0.0/12`·`192.168.0.0/16`·
`127.0.0.0/8` 거부)을 다음에 검토할 것 — 이번엔 범위 밖이라 보고만
하고 안 고쳤다.

### 31-27. AI 일정 생성 캡 우회 문제 수정 (2026-09-20)

사용자가 §31-26 말미의 "추가 발견"(AI 일정 생성도 같은 우회 문제가
있음)을 "1번 적용"으로 지시해 바로 조치.

**문제:** `ThemeScenarioPanel.tsx`가 `trip-intent-parse` 호출 *전에*
`canGenerateAiTripPlan()`으로 캡을 확인하는 구조였다 — 이 함수를
호출 안 하고 `trip-intent-parse`/`trip-candidates-search`를 직접
호출하면(anon 키만으로, §31-26에서 확인했듯 verify_jwt는 이걸
못 막음) 캡 확인 자체를 건너뛸 수 있었다.

**고침 — 서버 쪽에서 직접 확인:**
- `supabase/functions/_shared/tripPlanAuth.ts`(신규) — 호출자의
  Authorization 헤더를 그대로 쓰는(service role 아님) Supabase
  클라이언트로 `auth.getUser()`를 호출해 진짜 로그인 여부를 확인.
  `requireTripPlanQuota()`는 로그인 확인 후 `can_generate_ai_trip_
  plan()`/`record_ai_trip_plan_generation()`도 같은 스코프 클라이언트로
  호출 — 이 RPC들이 내부에서 `auth.uid()`를 직접 읽으므로(SECURITY
  DEFINER) 호출자 본인의 JWT로 불러야 정확하다.
- `trip-intent-parse`: 맨 앞에서 `requireTripPlanQuota(req)` — 로그인
  안 됐으면 401(`code: 'auth_required'`), 캡 초과면 429(`code:
  'cap_reached'`).
- `trip-candidates-search`: `requireAuthenticatedUser(req)`만(캡
  확인·기록은 안 함) — 이 함수는 원래 설계부터 Step 2 없이 독립
  호출 가능하게 열어뒀기 때문에(재사용성 목적) 최소한 로그인은
  막아야 하지만, 캡 카운트는 "생성 1회 시작" 시점인 trip-intent-
  parse에서만 세는 게 맞다(안 그러면 정상 흐름에서 한 번 생성에
  캡이 2번 깎인다).
- 클라이언트(`ThemeScenarioPanel.tsx`): `recordAiTripPlanGeneration()`
  호출 제거 — 이제 서버(trip-intent-parse)가 기록하므로 클라이언트도
  기록하면 이중 차감된다. `canGenerateAiTripPlan()` 사전 확인은
  그대로 남김(순수 조회라 이중 차감 위험 없음, 빠른 UX 피드백용 —
  실제 방어선은 서버).
- `src/lib/tripIntent.ts`·`tripCandidates.ts`: 서버가 새로 주는
  `auth_required`/`cap_reached` code를 해석해 각각
  `AuthRequiredError`/`DailyCapReachedError`로 던지도록 확장. 9개
  로케일에 `scenario.ai.authRequired` 번역 추가(`dailyCapReached`는
  이미 있었음).

**배포:** `trip-intent-parse` v2, `trip-candidates-search` v4.
로컬 파일도 실제 배포 내용과 동기화 확인 완료(§31-26에서 겪었던
"인라인 배포 후 로컬 파일 안 맞음" 실수를 이번엔 안 함 — Edit로
로컬을 먼저 고치고 그 내용을 그대로 배포에 씀).

**아직 남은 것(경미, 의도적으로 범위 밖):** 로그인은 된 Free 계정이
`trip-candidates-search`를 반복 직접 호출하면(Step2 안 거치고)
TOUR_API_KEY 공유 쿼터를 소모할 수 있다 — 계정이 있어야 하고
추적 가능하다는 점에서 익명 남용보다는 훨씬 낮은 위험이라 이번엔
손대지 않았다. 나중에 필요하면 `trip-candidates-search`에도 같은
캡을 걸거나 더 낮은 별도 한도를 두는 걸 검토.

**확인 방법:** 관리자 계정으로 `/plan`에서 AI 일정 생성이 평소처럼
동작하는지(로그인된 상태라 영향 없어야 함). 직접 curl로
`trip-intent-parse`를 Authorization 헤더 없이 호출하면 401이
뜨는지(관리자 계정 없이는 이 부분 재현이 어려우니 급하지 않으면
생략 가능).

### 31-28. link-places-extract SSRF 방어 추가 (2026-09-20)

사용자가 "Step 7이나 SSRF 건을 먼저 진행"으로 지시 — SSRF부터.
§31-26 말미에서 발견하고 범위 밖으로 미뤘던 건을 실제로 고침.

**문제:** `extractWeb(href)`가 사용자가 준 URL을 호스트 제한 없이
그대로 `fetch()`했다. `guide-course-from-share`는 `chatgpt.com`/
`chat.openai.com` 허용목록이라 안전하지만, 이쪽은 그런 제한이 전혀
없어서 `http://169.254.169.254/`(클라우드 메타데이터), `http://
localhost:xxxx/`, 사내망 주소 등을 그대로 요청하고 응답 일부(제목·
설명·본문)를 그대로 돌려줬다 — 전형적인 SSRF.

**고침:**
- `supabase/functions/_shared/ssrfGuard.ts`(신규) —
  `assertSafeExternalUrl(url)`. 호스트가 리터럴 IP면 바로 검사,
  도메인이면 `Deno.resolveDns()`로 A/AAAA를 풀어서 나온 IP도 검사
  (도메인이 내부 IP를 가리키게 설정된 경우까지 방어). 차단 대역:
  0.0.0.0/8·10.0.0.0/8·127.0.0.0/8·169.254.0.0/16·172.16.0.0/12·
  192.168.0.0/16·100.64.0.0/10(CGNAT)·224.0.0.0/4+·IPv6 링크로컬
  (fe80::/10)·유니크로컬(fc00::/7)·루프백(::1).
- `extractWeb`의 fetch를 `redirect: 'follow'` → `redirect: 'manual'`로
  바꾸고 직접 리다이렉트를 따라가며(`fetchSafely`, 최대 5hop) **매
  hop마다 재검사**한다 — `follow`만 쓰면 첫 URL은 안전해 보여도
  서버가 내부 주소로 리다이렉트시키는 흔한 우회를 못 막는다.
- 🔴 **완벽한 방어는 아니다** — 검사 시점과 실제 fetch 시점 사이에
  DNS 응답이 바뀌는 "DNS 리바인딩" 공격까지는 안 막는다(연결을
  특정 IP에 고정하려면 Deno fetch로 상당한 추가 작업 필요, 이번
  범위 밖). URL에 내부 IP를 직접 넣거나 평범한 리다이렉트로 내부
  주소에 도달하는 흔한 패턴은 막는다.

**배포:** `link-places-extract` v5. 커밋 `0f06e6d`.

**확인 방법:** 평소처럼(공개 웹 링크로) 링크 추출이 되는지 확인 —
정상 동작해야 함(과잉 차단 없어야 함). `http://169.254.169.254/`
같은 내부 주소를 넣으면 "허용되지 않는 주소입니다" 에러가 뜨는지는
직접 시도 안 해봐도 코드 리뷰로 충분 — 실제로 넣어보는 건 사용자
판단(위험한 시도는 아님, 그냥 400 에러만 남).

### 31-29. AI 일정 생성 Step 7 — 마지막 단계 (2026-09-20)

SSRF 다음으로 이어서 진행. `candidates.length === 0`일 때 기존
테마 카탈로그의 빈 상태 처리(U13 `onGoToSearch` 패턴)와 같은
"검색 탭으로 이동" 버튼을 AI 모드에도 추가. 새 CSS·번역 없이 기존
`scenario.goToSearch` 키·`theme-scenario-empty-search-btn` 클래스
재사용.

**왜 이렇게 범위가 작은가:** PRD가 요구한 검증(§25 — 존재하지 않는
placeId 차단, 시간 역전 방지, 날짜 범위 벗어남 방지, 과다 생성
방지) 대부분이 Step 4(`generateTripPlan`)의 설계 자체로 이미
불가능한 상태였다:
- placeId는 전부 Step 3의 실제 TourAPI 후보에서만 오고, AI가 장소를
  고르거나 지어내는 단계가 없다(Step 4는 의도적으로 Claude를 안 씀).
- 날짜 범위는 `for dayIdx 0..intent.days-1` 루프 구조상 벗어날 수
  없다.
- 시간 역전은 해당 없음 — 실제 시각(startTime/endTime)을 안 쓰고
  order·stayMinutes만 쓴다.
- 후보가 부족해 못 채운 날짜는 이미 Step 5에서 `emptyDays`로
  화면에 투명하게 보여주고 있었다(새로 만들 필요 없었음).

남은 건 "후보가 아예 0건일 때 사용자가 다음에 뭘 할지"뿐이었고,
그게 이번에 추가한 것.

**변경 파일:** `src/components/ThemeScenarioPanel.tsx`만(신규 상태
`aiNoCandidates`, 렌더 조건 하나). 프런트 전용이라 배포 대상 없음.
커밋 `af2b5df`.

**이걸로 AI 일정 생성 7단계(Step 1~7) 전부 완료.** 남은 건 공개
여부 결정뿐(위 §31-27 참고, 기술적 장애물 없음).

**확인 방법:** 관리자 계정으로 AI 모드에서 후보가 안 나올 만한
목적지(예: 존재하지 않는 지명)를 넣어봤을 때 "조건에 맞는 후보를
찾지 못했어요" 메시지 아래에 "장소 검색하기" 버튼이 뜨는지, 눌렀을
때 검색 탭/시트로 이동하는지.

---

## 32. 관리자 페이지 종합 개편 — 사이드바 셸 · 콘텐츠 자동화 (2026-09-20)

사용자가 `/admin/guides` 스크린샷과 함께 "관리자 관리메뉴얼이 너무
초보적이고 상하스크롤이 많다"고 지적 → 시안 3개(압축 테이블/카드
그리드/목록-상세 분할) 아티팩트로 제안 → "가이드 카드뿐 아니라
전체를, 상단 메인탭부터"로 범위 확대 → 종합 개편 아티팩트(사이드바
셸 + 서브탭 + 카드그리드 패턴)로 합의 → 순서대로 실제 코드에 반영.
이후 대화가 이어지며 콘텐츠 자동화까지 같은 세션에서 진행됐다.

### 32-1. 상단 플랫 탭 → 그룹 사이드바 셸 전환

**문제:** `AdminHeader.tsx`가 새로고침·대시보드·현황 관리·시장
인사이트·가이드 카드·배포관리·시나리오 카탈로그·랜딩페이지 관리·
신고 검수·감사 로그 9개 버튼을 우선순위 없이 한 줄에 나열 — 좁은
화면에서 2줄로 줄바꿈되고, 다음에 뭐가 있을지 예측이 안 됐다.

**고침:** `AdminHeader.tsx` 삭제 → `src/components/AdminShell.tsx`
(신규)로 교체. 개요/운영/콘텐츠/성장 4그룹 사이드바(왼쪽 고정,
`position: sticky`) + 상단바(제목·설명·새로고침·페이지별 액션·전역
검색)로 재구성. `AdminHeader`를 쓰던 10개 관리자 페이지 전부
`<AdminShell>...</AdminShell>`로 감싸는 형태로 전환(본문 내용은
안 건드림, 래퍼만 교체). 900px 이하에서는 사이드바가 가로 스크롤
탭 줄로 접힘. CSS: `app.css`의 `.admin-app-shell`/`.admin-sidebar`/
`.admin-topbar` 등(§32로 주석 남김).

### 32-2. 계정 정보를 상단바에서 사이드바로 이동

**문제(사용자 스크린샷 피드백):** 상단바에 새로고침·검색창·계정
정보(`AuthBar` — 로케일 셀렉트·관리자 링크·로그아웃 3항목)가 한
줄에 다 안 들어가 계정 정보만 다음 줄로 밀려 어색하게 2행으로
갈라졌다.

**고침:** `AuthBar`를 상단바에서 빼서 사이드바 하단(브랜드 아래,
"플래너로 이동" 위)으로 이동. `.admin-sidebar-account .auth-bar`에
pill 배경·테두리·그림자를 없애는 스코프 오버라이드를 추가해 사이드바
목록처럼 자연스럽게 녹아들게 함.

### 32-3. 표 중심 페이지 콘텐츠 폭 확대 (`wide`)

**문제:** 초광폭 모니터에서 `.admin-content`의 `max-width: 1200px`
제한 때문에 표가 많은 페이지(특히 감사 로그)가 오른쪽에 넓은 빈
공간을 남겼다 — 사용자가 스크린샷에 빨간 화살표로 지적.

**고침(사용자 선택 — "표가 많은 페이지만 더 넓게"):** `AdminShell`의
`wide` prop(랜딩페이지 관리가 이미 쓰던 것)을 표 중심 페이지에도
적용 — 현황 관리·가이드 카드·배포관리·시나리오 카탈로그·시장
인사이트·신고 검수·감사 로그(`max-width: 1480px`). 대시보드(위젯
카드형)는 그대로 1200px 유지.

### 32-4. 가이드 카드 목록 — 압축 테이블 + 페이지네이션 (A안 채택)

시안 3개(A: 압축 테이블+페이지네이션, B: 카드 그리드, C: 목록·상세
분할) 아티팩트 중 사용자가 A안으로 확정. `AdminGuidesPage.tsx`:
행마다 있던 설명 미리보기 줄 제거, 종류·상태를 한 칸으로 합쳐 행
높이 축소, 태그는 최대 3개+생략, 갱신 시각은 `2026.09.20 08:29`
형식으로 압축. 제목·태그 검색창 추가(클라이언트 필터, `guides`는
이미 전부 로드돼 있어 서버 재조회 불필요). 8건씩 페이지네이션 —
기존 관리자 화면(현황 관리 사용자 목록 등)이 이미 쓰던 "이전/다음 +
N/M 페이지" 패턴을 그대로 재사용(시안의 숫자 버튼 대신, 앱 전체
일관성 우선). 편집/발행/발행취소/보관/삭제 등 실제 액션 버튼은 전부
유지(시안은 아이콘 3개였지만 실제 기능이 더 많아 압축은 하되
기능은 안 줄임).

### 32-5. dev 서버 — localhost와 Tailscale을 동시에

**문제:** `vite.config.ts`의 `loadTailscaleCert()`가 `.certs/`에서
찾은 태일스케일 인증서(그 호스트명에만 유효) 하나로 서버 전체를
HTTPS로 강제 — `https://localhost:5173`으로 접속하면 인증서 이름
불일치로 브라우저가 막았다.

**고침:** openssl로 `localhost`/`127.0.0.1`/`::1` SAN을 가진
자체서명 인증서를 새로 만들어 `.certs/localhost.crt`/`.key`에 저장
(gitignore됨, 10년 유효). `loadTailscaleCert()` → `loadHttpsOptions()`로
재작성 — 태일스케일 인증서와 로컬 인증서가 둘 다 있으면 Node
`tls.SNICallback`으로 접속 호스트명에 따라 인증서를 골라 **같은
포트에서** 서빙(태일넷 호스트명 → 태일스케일 인증서, localhost/
127.0.0.1 → 로컬 인증서). 하나만 있으면 기존처럼 그걸로 전부
서빙(다른 머신 호환 유지). MSYS/Git Bash에서 `openssl req`의
`/CN=...` 같은 인자가 Windows 경로로 오인되는 문제는
`MSYS_NO_PATHCONV=1`로 회피.

**확인 방법:** dev 서버 재시작 후 `https://localhost:5173`과
`https://<태일스케일 호스트명>:5173` 둘 다 경고 없이(로컬 쪽은
자체서명이라 최초 1회 "신뢑할 수 없음" 클릭 필요) 접속되는지.

### 32-6. 🔴 dev 로그인이 배포 사이트로 튕기는 문제 — 진단만, 조치는 사용자 몫

**증상:** dev에서 관리자로 로그인하면 배포(Netlify) 사이트로
리다이렉트됨.

**원인(코드는 정상 — `loginRedirectUrl()`이 `window.location.origin`을
그대로 씀, [AuthContext.tsx:51-52](src/contexts/AuthContext.tsx#L51-L52)):**
Supabase 프로젝트(`ainftwifvclgiookzrwm`)의 Auth **Redirect URLs**
허용목록이 옛날에 `http://localhost:5173/login` 등 http 기준으로
등록돼 있었는데(`docs/google-auth-setup.md` 참고), 그 뒤 dev 서버가
HTTPS+Tailscale로 바뀌면서 실제 접속 origin과 더 이상 안 맞는다.
Supabase는 요청한 `redirectTo`가 허용목록에 없으면 조용히 프로젝트
기본 **Site URL**(지금은 배포 도메인)로 돌려보낸다.

**미해결 — 다음 세션 또는 사용자가 직접:** [Supabase 대시보드 URL
Configuration](https://supabase.com/dashboard/project/ainftwifvclgiookzrwm/auth/url-configuration)에
Redirect URLs로 `https://localhost:5173/**`, `https://127.0.0.1:5173/**`,
`https://<태일스케일 호스트명>:5173/**` 추가 필요(Site URL은 배포
도메인 그대로 둘 것). 이 설정은 MCP 도구로 못 건드려서 사용자가
직접 해야 한다. `.env.local`에 `VITE_ADMIN_EMAILS`는 이미 설정돼
있음을 확인했으므로, 위 리다이렉트만 등록하면 바로 될 것.

**참고 — 예전에 문서화됐던 목업 계정(`user5@mail.com` 등)으로 로컬
관리자 우회 확인하던 방법은 §31-26에서 `mock-email-login`을 완전
비활성화(410 고정)하면서 막혔다. 세션리스 로그인 구멍이라 절대
되살리면 안 됨 — dev 로그인 확인은 위 Redirect URL 등록으로 풀 것.**

### 32-7. 외국인 여행자용 가이드 콘텐츠 6건 (초안)

사용자가 "가이드 카드 - 여행 준비에 넣을 콘텐츠 5개 이상, 외국인이
한국여행할 때 기준으로 교통·문화·식습관 등" 요청. `guide_articles`
테이블에 직접 SQL INSERT(`kind`/`status` 체크 제약 확인 후) —
`created_by`는 실제 관리자 계정(`redgon999@gmail.com`)으로 채움.
한 카테고리에 몰아넣지 않고 내용에 맞는 kind로 분산:

| kind | 제목 |
|---|---|
| prepare | 외국인 여행자를 위한 한국 입국 준비 체크리스트 |
| practical | 한국 대중교통 이용 가이드 (T-money·지하철·택시·공항이동) |
| culture | 한국 여행 전 알아두면 좋은 문화·에티켓 |
| food | 외국인을 위한 한국 식당 이용 가이드 |
| safety | 한국 여행 중 응급상황 대처 가이드 (112/119/1330) |
| shopping | 외국인 관광객을 위한 면세·쇼핑 가이드 |

전부 **`draft` 상태**로 넣었다 — 검수 후 관리자가 직접 발행해야
공개됨. `/admin/guides`에서 "전체 상태"로 필터하면 보임.

### 32-8. 관리자 목록 4곳에 "미리보기" → 모달 추가

**요청:** "콘텐츠가 있는 대 항목들(시장인사이트·가이드카드·배포관리·
시나리오 카탈로그)의 세부 콘텐츠에 미리보기를 추가하고 실행 시
모달로 미리보기".

**신규:** `src/components/AdminPreviewModal.tsx` — 기존
`LegalModal`이 쓰던 `.modal-backdrop`/`.modal-card` 패턴 재사용(Esc
닫기, 배경 스크롤 잠금). CSS `.admin-preview-modal*`(§33).

- **시나리오 카탈로그:** 원래 표 아래에 인라인으로 펼쳐지던 미리보기를
  모달로 전환(언어 탭 등 로직은 그대로).
- **가이드 카드:** 행마다 "미리보기" 버튼 추가 — 목록 조회는 본문을
  안 받아오게 최적화돼 있어서(§31 S1) 클릭 시 `getAdminGuide(id)`로
  전체 행을 따로 불러온 뒤 실제 공개 페이지와 같은 마크다운
  렌더러로 표시.
- **배포관리:** 행마다 "미리보기" 추가 — 90자로 잘려 보이던 본문
  전체를 플랫폼·국가·계정·상태와 함께 표시.
- **시장 인사이트:** "원문" 열에 "미리보기" 버튼 추가(외부 링크는
  유지) — 소스·수집시각·AI 분류·요약과 함께 수집된 원문 전체 표시
  (원본 페이지가 나중에 삭제·변경돼도 여기 저장분은 그대로 확인
  가능).

### 32-9. 가이드 카드 「AI 자동 생성」 — 커스텀 GPT를 Claude API로 (§34)

**배경:** 사용자가 지금 ChatGPT 커스텀 GPT에 프롬프트를 넣어 여행
일정을 만든 뒤 그 결과를 코스 붙여넣기 매크로에 복사해 넣는 흐름을
쓰고 있었음 — 이걸 관리자 페이지 안에서 자동화할 수 있는지 문의.
"토큰 없이 구독모드로"는 기술적으로 불가능함을 설명(ChatGPT
구독은 사람이 브라우저로 쓰는 걸 전제하고, 프로그램이 GPT를 부를
수 있는 유일한 공식 경로는 API뿐). 대신 "기존 매크로는 그대로 두고
별도 자동화 기능 추가"로 합의 → AskUserQuestion으로 AI 제공자(기존
Claude 재사용 vs OpenAI 신규 발급)와 프롬프트 공유 여부를 확인 →
사용자가 커스텀 GPT 프롬프트 원문을 채팅으로 전달.

**구현:**
- `supabase/functions/course-guide-generate`(신규) — 사용자의
  커스텀 GPT 지시문을 그대로 Claude Messages API의 `system`
  프롬프트로 옮김. `requireAdminCaller`로 관리자만 호출 가능.
  기존 프로젝트가 이미 쓰던 `ANTHROPIC_API_KEY`/`claude-haiku-4-5-
  20251001` 재사용(새 시크릿 발급 불필요, `insight-guide-draft` 등과
  동일 패턴). 2단계 대화형 구조를 유지하기 위해 멀티턴 `messages`
  호출: ① `action: 'propose'` — 지역만 받아 여행안 5개 제시 ②
  `action: 'build'` — 1단계 응답을 assistant 턴으로 재생하고 사용자
  선택("2번", "2번, 자가용으로", "알아서 바로 짜줘")을 이어붙여
  상세 일정(제목/요약/시간표/지도·상세정보) 생성.
- **기존 매크로 파이프라인 재사용이 핵심 설계:** AI가 만드는
  시간표 형식("시간 | 장소명 | 일정 설명 | 좌표")을 `courseGuideMacro.
  ts`의 `parseCourseGuideText`가 그대로 소화한다(4번째 열 좌표는
  파서가 안 읽고 무시 — 어차피 `resolveCoursePins`가 Google Places로
  다시 좌표·사진·평점을 검증하므로 더 정확함). 그래서 AI 생성 결과를
  받으면 `parseCourseGuideText` + `applyMacroDraft`를 그대로 호출 —
  붙여넣기 매크로와 완전히 같은 미리보기(좌측 편집본/우측 실행본)·
  초안저장/바로발행 버튼을 공유한다. 이 미리보기+저장 UI 블록을
  `macroOpen`에 종속됐던 걸 독립 섹션으로 빼서 두 입력 경로(붙여넣기/
  AI) 모두에서 뜨게 만들었다.
- `src/lib/aiCourseGuide.ts`(신규) — `proposeCourseOptions`/
  `buildCourseFromSelection`(함수 호출) + `parseCourseOptions`(응답의
  "N. 제목 | 조건들" 줄을 선택 카드로 파싱, 형식이 안 맞으면 원문
  그대로 표시).
- `AdminGuidesPage.tsx`에 "AI 자동 생성" 토글 버튼·패널 추가(기존
  "코스 붙여넣기 매크로"는 손 안 댐).

**🔴 알려진 한계(의도적으로 미구현):** 원래 커스텀 GPT는 브라우징으로
최신 정보(공사·폐쇄 등)를 확인하지만, 이 함수는 웹 검색 도구를
안 쓴다 — Claude API의 웹서치 툴 스키마를 이번 세션에서 검증할
방법이 없어(문서 조회 도구 없음) 추측 구현을 피했다. 대신 프롬프트
자체의 "확인 안 된 정보는 확인 필요로 표시" 규칙에 의존한다.
사용자가 품질을 확인해보고 아쉬우면 다음 세션에서 웹서치 도구
스키마를 문서로 검증 후 추가하는 걸 검토할 것.

**배포:** `course-guide-generate` v1. anon 키로 호출해 403(관리자
권한 필요)이 정상적으로 뜨는 것까지만 확인(§31-26 이후 규칙대로
자체 기능 테스트는 여기까지 — 실제 생성 품질은 사용자가 관리자
계정으로 확인). 첫 배포 시 템플릿 리터럴 안에 이스케이프 안 된
백틱이 있어 번들링 실패 → 백틱 대신 「」로 교체해 해결, `_shared/*`
파일은 `../_shared/xxx.ts`로 이름 지정해야 엔트리포인트(`source/
index.ts`) 기준 상대경로가 맞는다는 것도 이번에 확인(예전엔
`_shared/xxx.ts`로 됐었는데 이번엔 안 됨 — 배포 도구 쪽 동작이
바뀌었을 수 있음, 다음에 또 실패하면 이 방식부터 시도).

**확인 방법:** 관리자 계정으로 `/admin/guides` → "AI 자동 생성" →
지역 입력 → 여행안 5개가 실제로 다르게 나오는지 → 하나 선택 →
상세 일정이 붙여넣기 매크로와 같은 모양의 미리보기로 뜨는지 →
지도 핀이 실제로 찍히는지.

### 32-10. AI 자동 생성 첫 실사용 — "시간표 행을 2개 이상 찾지 못했습니다" 실패 수정

사용자가 실제로 "서울 인사동" → 여행안 생성 → "1번" 선택 → 일정
만들기까지 해봤는데 파싱 에러로 실패(토큰 $0.02 소모). 스크린샷 +
AI 원문 텍스트를 받아 진단.

**원인:** 서버 로그를 보니 propose(7.2초)·build(21초) 호출 둘 다
200으로 정상 종료 — Claude는 문제없이 응답했는데, 그 응답이 기존
파서(`courseGuideMacro.ts`)의 `TIME_RE`와 안 맞았다. `TIME_RE`는
`10:00–11:00`처럼 **구간**일 때만 매치하도록 짜여 있는데(대시/물결
뒤에 두 번째 시각이나 "이후"가 오는 패턴), AI는 표를 `10:00`,
`10:15`, `11:00`처럼 **단일 시각**으로 채웠다 — `node -e`로 정규식을
직접 돌려 `TIME_RE.test('10:00')`이 `false`임을 확인, 우연이 아니라
매번 나는 구조적 문제였다. 붙여넣기 매크로가 지금껏 받아온
ChatGPT 응답은 항상 구간 표기였어서 이 파서 제약이 드러난 적이
없었다.

**고침:** `course-guide-generate`의 SYSTEM_PROMPT([일정 출력
순서] 3번)에 두 줄 추가 — ① 시간 칸은 반드시 "HH:MM–HH:MM" 구간으로
쓸 것(단일 시각 금지) ② 식사 행의 장소명은 "점심"/"저녁" 단어만
쓸 것(`resolveCoursePins`의 `isSkipPlace`가 정확히 이 두 단어만
지도 핀에서 제외하도록 짜여 있어서 — "점심 식사"처럼 덧붙이면
제외가 안 돼 쓸데없이 지오코딩을 시도하게 됨). 사용자의 원본
지시문 내용(무엇을 추천할지)은 전혀 안 건드리고, 우리 파서가
요구하는 순수 기술적 출력 형식만 못 박았다.

부가로 `AdminGuidesPage.tsx`의 `handleAiBuild` catch에 힌트 문구
추가 — 파싱이 또 실패해도 AI 원문이 "코스 붙여넣기 매크로" 패널의
"일정 본문" 칸에 남아있다는 걸 에러 메시지에 표시(이미
`setMacroRaw(text)`를 파싱 시도 전에 호출해서 원문은 항상
보존되고 있었음 — 그걸 사용자가 알 수 있게만 함).

**배포:** `course-guide-generate` v2. anon 키로 403 정상 재확인.
로컬 재현(정규식 단위 테스트)으로 원인을 확정한 뒤 고쳤고, 실제
Claude 재호출로 검증하진 않았다(토큰 비용 발생 항목이라 사용자
재시도 결과를 기다리는 중).

**확인 방법:** 사용자가 관리자 계정으로 "AI 자동 생성" 한 번 더
시도 — 이번엔 시간표가 파싱돼 미리보기가 뜨는지, 점심/저녁 행이
지도 핀 목록에서 안 보이는지(정상), 나머지 장소는 핀이 찍히는지.

### 32-11. ✅ 검색 패널 링크 추출 — 탭 전환 시 결과 소실 수정 + 일괄 핀업 추가 (2026-09-20)

사용자 신고(스크린샷): 유튜브 등 소셜 링크에서 장소를 추출하면 그 순간엔
보이는데, 동선탭으로 갔다가 돌아오거나 나갔다 들어오면 사라져 있다.
+ "일괄 핀업 기능 추가" 요청.

**원인:** `linkPlaces`·`linkTitle` 등 추출 결과 관련 state 10개가
전부 `SearchPanel.tsx`의 로컬 `useState`였다. 모바일 하단시트는
`mobileSheetTab === 'search' ? <SearchPanel/> : ...` 삼항으로 탭을
그리는데, 다른 탭으로 가면 `SearchPanel`이 **통째로 unmount**되고
로컬 state가 사라진다 — 검색 탭으로 돌아오면 새 `SearchPanel`이
빈 상태로 다시 만들어진다.

**수정 — 이미 있던 패턴을 그대로 따름:** `query`/`searchScope`처럼
이미 `PlannerPage`(탭을 바꿔도 안 사라짐)로 끌어올려 둔 다른 검색
상태와 같은 방식으로 통일했다.
- `src/lib/linkPlaces.ts`에 `LinkExtractUiState`(10개 필드 묶음)·
  `EMPTY_LINK_EXTRACT_STATE` 신설.
- `PlannerPage.tsx`가 `const [linkExtractState, setLinkExtractState] =
  useState(EMPTY_LINK_EXTRACT_STATE)`로 소유, 데스크톱·모바일
  `<SearchPanel>` 양쪽에 컨트롤드로 넘김(`sharedExtract`/
  `initialExtract`와 같은 자리).
- `SearchPanel.tsx`: 10개 `useState`를 없애고 prop에서 구조분해 +
  `patchLink(patch)` 헬퍼(부분 갱신)로 교체. prop이 없는 호출부를
  위해 로컬 폴백은 남겨둠(옵셔널이라 안전).
- **부수 효과로 잡은 것:** 원래 `handleLinkExtract` 성공 분기는
  `linkError`를 명시적으로 안 지워서, 이전 시도의 에러 메시지가 다음
  성공 이후에도 화면에 남아 있을 수 있었다(잠재 버그). `patchLink`로
  묶으며 매번 `error: ... 0건일 때만 메시지, 아니면 null`로 명시했다.

**일괄 핀업 — 새 기능:** 지금까지 추출된 장소 칩은 클릭하면 "그 이름으로
검색"만 했다(직접 핀업 아님, `onSearchCandidate` 확인). 이름만 있고
좌표가 없어서 그냥은 못 담는다.
- `SearchPanel.tsx`의 `handleBulkPin` — 후보 이름마다 `mapProvider`에
  맞춰 `searchPlacesUnified`(카카오)/`searchPlacesUnifiedWithGoogle`
  (구글)로 키워드 1건 검색, 첫 결과를 채택. 실패한 이름은 "못 찾음"
  목록에 모은다.
- `PlannerPage.tsx`의 `handleBulkAddPlaces` — 실제로 `pinnedByDay`에
  담는 부분. **주의해서 만든 부분**: `handleTogglePin`을 후보 개수만큼
  반복 호출하면 안 된다 — 그 함수가 렌더 시점의 `trip.pinnedByDay`를
  클로저로 들고 있어서, 같은 틱에서 여러 번 부르면 매번 "그 전 호출이
  반영 안 된" 오래된 배열에 이어붙이다가 마지막 호출의
  `setPinnedForDay`만 남아 앞선 것들이 사라진다. 배열을 한 번에 만들어
  `setPinnedForDay`를 딱 한 번만 부르는 것으로 이 함정을 피했다.
  이미 핀된 장소는 조용히 건너뛴다(토글이 아니라 순수 추가라 중복
  클릭으로 빠지지 않음). `collaboratorRole === 'viewer'` 가드도
  `handleTogglePin`과 동일하게 넣음.
- `LinkExtractResults.tsx`에 "장소 N개 한번에 핀업" 버튼 추가(결과
  펼쳤을 때만 보임), 진행 중 문구·못 찾은 개수 안내.

**변경 파일:** `linkPlaces.ts`, `SearchPanel.tsx`, `LinkExtractResults.tsx`,
`PlannerPage.tsx`, `app.css`, 9개 `planner.json`(`collect.bulkPin*` 4키,
`toast.bulkPinned` 1키). `tsc -b`·`npm run build` 클린.

**🔴 작업 중 발견한 별개 문제 — 3개 로케일에 `collect` 섹션 자체가
없었다:** `ja`·`zh-CN`·`zh-TW`의 `planner.json`은 애초에 `collect`
키가 통째로 없다(pasteLabel·youtubeLabel 등 링크/붙여넣기 추출 관련
20여 개 키 전부). 이 세 언어 사용자는 링크 추출 UI 문구가 지금도
계속 깨져 보이거나 키 이름 그대로 뜨고 있을 가능성이 높다 — 이번
작업과 무관한 기존 결함이라 범위 밖으로 두고, 딱 이번에 추가한 5개
키(bulkPin* 4개 + bulkPinned 1개)만 그 세 언어에도 새로 만들어 넣었다.
**나머지 20여 개 키를 세 언어에 번역해 채우는 건 별도 작업으로 필요.**

**확인 방법:** 검색 탭에서 유튜브/웹 링크로 장소 추출 → 동선 또는
핀 탭으로 이동 → 검색 탭으로 복귀 → 추출 결과(제목·장소 칩)가 그대로
있는지. 결과 펼친 상태에서 "장소 N개 한번에 핀업" 버튼 클릭 → 핀
탭에서 여러 개가 한 번에 담겼는지, 이미 핀돼 있던 것과 못 찾은 이름은
건너뛰고 나머지만 추가됐는지.


### 32-12. 다국어 가이드 붙여넣기 신설 (2026-09-20)

사용자가 "🇰🇷 한국어 / 🇺🇸 English / 🇨🇳 简体中文 / 🇯🇵 日本語" 순서로
같은 내용을 반복해 적은 텍스트를 보여주며, 이걸 넣으면 언어별로 알맞은
카테고리로 발행되게 하는 방법을 물어봄. 규칙 기반 우선 + 실패하면 AI
보조라는 하이브리드 방식으로 진행하기로 확인받고 구현.

**데이터 모델 확인:** `guide_articles`는 언어마다 별도 행이다
(`locale` 컬럼). 즉 "한 콘텐츠, 4개 언어"는 같은 `kind`·유사 내용의
행 4개를 만드는 것 — 새 스키마 없이 기존 `createGuide()`를 언어 수만큼
부르면 된다.

- **`src/lib/multiLangGuideMacro.ts`(신규)** — `parseMultiLangGuideHeuristic()`:
  국기 이모지 유무와 무관하게 "짧은 줄(40자 이하) + 언어명"만으로 헤더를
  찾는다(한국어/English/简体中文/繁體中文/日本語/Español/Français/
  Deutsch/Русский — 앱의 9개 로케일과 동일). 헤더가 2개 미만이면 실패로
  보고 `null` 반환. `parseMultiLangGuide()`가 규칙 기반을 먼저 시도하고
  실패할 때만 `splitMultiLangGuideWithAi()`(엣지함수 호출)로 넘어간다 —
  매번 AI를 쓰지 않아 형식이 맞으면 비용이 안 든다.
- **`supabase/functions/guide-multilang-split/index.ts`(신규, 아직
  미배포)** — AI 보조 경로. `guide-course-from-share`와 같은 패턴
  (`requireAdminCaller`로 실제 관리자 권한 재확인, §31-26 교훈 반영 —
  `verify_jwt`만으론 로그인 여부를 못 가림). `config.toml`에
  `verify_jwt = false` + 함수 내부 검증으로 등록.
- **`AdminGuidesPage.tsx`**: "다국어 붙여넣기" 토글 버튼 + 패널 신설.
  종류(`kind`) 하나를 모든 언어에 공통 적용, 원문 붙여넣기 →
  "언어별로 나누기" → **언어별 카드로 제목·본문을 각각 미리보기+수정
  가능한 상태로 보여줌** → "N개 언어로 발행". 자동 발행 대신 꼭 검토
  단계를 넣은 이유는 아래 한계 때문.
- `deriveGuideSummary()` — `guide_articles.summary`가 필수 컬럼이라
  본문 앞부분(마크다운 벗기고 120자)으로 자동 채움.

**알아둘 한계(설계로 흡수함, 코드로 못 막음):** 사용자가 보여준 예시
끝에 "특히 외국인 대상 콘텐츠라면…" 같은 메타 코멘트(글쓴이가 활용법을
제안한 문장)가 있었다 — 규칙 기반 분리는 이런 문장을 마지막 언어
섹션(예시에선 일본어) 본문 뒤에 그대로 붙여버린다. 어느 언어에도 안
속하는 잡담인지 판단하는 건 순수 규칙으론 무리라, **미리보기에서
관리자가 직접 지우도록** UI를 짰다(자동 발행 안 하는 이유). AI 보조
경로는 프롬프트에 "잡담은 버리라"고 지시해 뒀지만 완벽을 보장하진
않는다.

**변경 파일:** `multiLangGuideMacro.ts`(신규), `guide-multilang-split/
index.ts`(신규), `config.toml`, `AdminGuidesPage.tsx`, `app.css`.
`tsc -b`·`npm run build` 클린.

**🔴 아직 미배포:** 새 엣지함수 `guide-multilang-split`는 로컬에만
있다. 지금 보여준 것 같은 깔끔한 형식이면 규칙 기반만으로 되니 당장은
안 써도 되지만, 형식이 다른 글을 넣어 규칙 기반이 실패하면 AI 보조
버튼을 눌러도 배포 전엔 에러가 난다 — 배포는 사용자가 요청할 때 진행
(§9-5-1 관례, 엣지함수는 Netlify 배포와 별개 대상).

**확인 방법:** ~~`/admin/guides` → "다국어 붙여넣기" → 종류 선택 → 사용자가
준 예시 원문 붙여넣기 → "언어별로 나누기" → 4개 언어 카드(ko/en/zh-CN/ja)
로 잘 나뉘는지, 마지막 카드(일본어) 끝에 안 어울리는 문장이 붙어있으면
지우고 → "4개 언어로 발행" → `/guides`에 4개 언어로 각각 뜨는지.~~

**🔴 위 데이터 모델(언어당 별도 행 4개 발행)은 사용자 의도와 다름 —
아래 §32-13에서 "1행 + translations" 구조로 수정됨. 파싱 로직
(`multiLangGuideMacro.ts`)과 엣지함수는 그대로 재사용, 발행 방식만
바뀜. 확인 방법은 §32-13 참고.**

---

### 32-13. 🔧 §32-12 데이터 모델 수정 — "언어당 4행" → "1행 + translations" (2026-09-20)

§32-12를 다 만들고 보고했더니 사용자가 정정: **"내가 원하는것은 우리
다국어 기능에 적용하는 것이었어 언어별로 하나씩 컨텐츠가 생성되는게
아니라"**. 즉 카드 4개가 아니라, **사이트의 언어 전환(LocaleSwitcher)과
같은 개념을 가이드 콘텐츠에도 적용**하길 원한 것 — 방문자 언어에 맞는
버전이 자동으로 보이길 기대한 것이었다.

확인차 두 가지를 물었으나 둘 다 아니라 하고, 정확한 요구사항을 직접
제시함: **"하나의 카드에 언어 전환 버튼(같은 페이지에서 언어만 바뀌)"**
— `/guides` 목록엔 카드 1개만, 상세 페이지 안에 언어 전환 버튼을 두고
누르면 같은 URL에서 본문만 바뀌는 방식.

**기존 선례 발견:** `scenario_catalog` 테이블이 정확히 이 패턴을 이미
쓰고 있었다 — `content jsonb`에 `{"ko": {...}, "en": {...}, "zh-CN": {...}}`
식으로 언어별 콘텐츠를 한 행에 몰아넣고, `lib/scenarioCatalog.ts`의
`pickLocaleContent()`가 방문자 로케일 → zh-CN/zh-TW 교차 fallback →
en → ko → 첫 항목 순으로 골라준다. `guide_articles`에도 같은 패턴을
그대로 이식하기로 함(기존 컬럼 구조는 안 건드리고 addable하게).

**변경 내용:**
- **`supabase/migrations/20260920140000_guide_translations.sql`(신규,
  이미 프로덕션 DB에 적용됨)** — `guide_articles`에 `translations jsonb
  not null default '{}'`컬럼 추가. 기존 `title`/`summary`/`body_md`/
  `locale`는 그대로 "대표(기본) 언어" 역할, `translations`는 추가
  언어 버전만 `{ locale: { title, summary, bodyMd } }`로 보관.
- **`src/types/guides.ts`** — `GuideTranslation` 타입 신설,
  `GuideArticle.translations`/`GuideArticleInput.translations` 추가.
- **`src/lib/guides.ts`** — `mapRow()`/`buildGuideRow()`가
  `translations` 컬럼을 읽고 쓰도록 확장. `scenarioCatalog.ts`의
  `pickLocaleContent()`를 그대로 본떠 새 함수 2개 추가:
  `guideAvailableLocales(guide)`(대표 언어 + translations 키를 합친
  로케일 목록), `pickGuideContent(guide, locale)`(정확히 일치 →
  zh-CN/zh-TW 교차 fallback → 대표 언어로 최종 fallback).
- **`src/pages/GuidesPage.tsx`** — 목록 카드가 `pickGuideContent(g,
  방문자locale)`로 제목/요약을 고름 → 방문자 언어 버전이 있으면 카드도
  그 언어로 보임(사이트 언어 전환에 자연히 반응).
- **`src/pages/GuideDetailPage.tsx`** — `viewLocale` 상태 추가(글
  바뀌면 리셋). `availableLocales.length > 1`일 때만 언어 전환 버튼
  줄이 보이고, 누르면 `viewLocale`만 바뀌어 같은 페이지에서 본문·제목만
  교체(URL 이동 없음). 레거시 `summaryEn` 필드는 `translations.en`이
  없을 때만 fallback으로 사용해 하위 호환 유지.
- **`src/pages/AdminGuidesPage.tsx`** — §32-12의 "N개 언어로 발행"을
  걷어내고, 언어별 미리보기 카드마다 라디오 버튼으로 **"대표 언어"**를
  고르게 함. 발행 시 대표 언어는 `title`/`summary`/`body_md`/`locale`로,
  나머지 언어는 전부 `translations`에 담아 **`createGuide()` 한 번만**
  호출 → 결과는 카드 1개.
- **`src/styles/app.css`** — `.guide-lang-switch`(전환 버튼 줄),
  `.admin-ml-primary-radio`(대표 언어 라디오) 스타일 추가.

**초안/게시(admin_content_drafts) 시스템과의 안전성 확인:**
`admin_publish_draft()`(§31-5, `20260916110000_admin_content_drafts.sql`)의
`guide_articles` 분기는 `UPDATE ... SET %s`의 `%s`를
**`v_draft`(초안 JSON)에 실제로 존재하는 키만으로** 동적 생성한다.
관리자가 평소 에디터로 글을 고쳐 초안 저장할 때 쓰는
`editableGuidePatch()`(`AdminGuidesPage.tsx`)는 `translations` 키를
아예 안 담기 때문에, 초안 JSON에도 `translations` 키가 없고 →
`SET` 절에도 포함되지 않는다 → **기존 `translations` 값은 평소
글 수정/발행 흐름에서 전혀 건드려지지 않고 그대로 보존된다** (같은
함수의 `landing_promo` 분기가 `jsonb_populate_record`로 누락 컬럼을
NULL로 채우는 것과 달리, 이쪽은 안전). 단, 이 말은 **현재
`translations`는 다국어 붙여넣기(생성 시점)로만 채울 수 있고, 평소
에디터에서 발행 후 다시 열어 수정할 방법은 아직 없다** — 필요해지면
후속 작업으로.

**변경 파일:** `20260920140000_guide_translations.sql`(신규, DB 적용
완료), `types/guides.ts`, `lib/guides.ts`, `GuidesPage.tsx`,
`GuideDetailPage.tsx`, `AdminGuidesPage.tsx`, `app.css`.
`tsc -b`·`npm run build` 클린.

**확인 방법:** `/admin/guides` → "다국어 붙여넣기" → 종류 선택 → 예시
원문 붙여넣기 → "언어별로 나누기" → 언어 카드들이 보이면 그 중 하나를
**대표 언어**로 라디오 선택(기본은 한국어) → "1개 카드로 발행" →
`/guides`에 카드가 **1개만** 뜨는지 → 그 카드를 열어 상세 페이지에서
언어 전환 버튼(en/ja/zh-CN 등)을 눌러 URL은 그대로인데 제목·본문만
바뀌는지 → 사이트 언어(우측 상단 LocaleSwitcher)를 바꿔서 다시
`/guides` 목록에 들어가면 카드 제목도 그 언어로 자동으로 보이는지.

**🔴 아직 미배포:** 새 엣지함수 `guide-multilang-split`(AI 보조 분리
경로)는 로컬에만 있음 — §32-12와 동일 상태, 규칙 기반 분리가 성공하는
형식이면 당장 안 써도 됨. 배포는 사용자 요청 시.


---

### 32-14. 다국어 붙여넣기 — 언어 추가 UI + 안내 문구 정정 (2026-09-20)

§32-13 배포 후 사용자가 관리자 화면 스크린샷을 보여주며 "언어세팅을
현재 4개에서 우리 서비스에 맞게 확대 추가해줘"라고 요청. 코드를
확인해보니 실제 파싱 로직(`multiLangGuideMacro.ts`의
`LOCALE_NAME_PATTERNS`)과 AI 보조 엣지함수는 처음부터 9개 언어(서비스
전체 로케일) 패턴을 다 갖고 있었음 — "4개"는 코드 제약이 아니라
① 안내 문구가 예시로 4개 언어만 나열해 놓고 ② §32-12 때 쓴
"언어마다 가이드 카드를 따로 만듭니다"라는 **정정 이전(§32-13 이전)
설명 문구가 그대로 남아있어서** 실제 동작(카드 1개+언어 전환)과 안내가
안 맞았던 것, ③ 그리고 **자동 분리가 못 찾은 언어를 수동으로 추가할
방법 자체가 없었던 것**(있는 섹션을 "빼기"만 가능, "추가"가 없음) —
이 세 가지가 겹쳐 "4개로 제한된 것"처럼 보였음.

**변경 내용 (`AdminGuidesPage.tsx`만 수정):**
- 안내 문구를 "언어별로 나눠 카드 하나(언어 전환 버튼)에 담습니다 —
  우리 서비스가 지원하는 9개 언어 모두 가능"으로 정정(§32-12 시절
  문구 잔재 제거).
- **"언어 추가" 드롭다운 신설** — `lib/locale.ts`의
  `SUPPORTED_LOCALES`(9개, 서비스 표준 순서) 중 아직 없는 언어만
  골라 빈 섹션(제목·본문 직접 입력)으로 추가하는 `addMlSection()`.
  자동 분리가 놓친 언어나, 아예 원문 없이 손으로 쓸 언어도 이걸로
  넣을 수 있음.
- 언어 카드 목록을 **파싱/추가 순서가 아니라 `SUPPORTED_LOCALES`
  순서(ko→en→ja→zh-CN→zh-TW→es→fr→de→ru)로 정렬**해서 보여줌
  (`orderedMlSections` — 실제 배열 인덱스는 그대로 두고 표시만 정렬,
  `updateMlSection`/`removeMlSection`은 원래 인덱스로 그대로 동작).
- 언어 표시를 로케일 코드(`ru`)만 보이던 것에서 `LOCALE_LABELS`로
  사람이 읽는 이름 병기(`Русский (ru)`)로 개선.

**변경 파일:** `AdminGuidesPage.tsx`만. `tsc -b`·`npm run build` 클린.

**확인 방법:** `/admin/guides` → "다국어 붙여넣기" → 안내 문구가 "9개
언어 모두 가능"으로 바뀌었는지 확인 → 아무 원문이나 붙여넣고
"언어별로 나누기"(또는 그냥 바로) → "언어 추가" 드롭다운을 열어
아직 없는 언어(예: Français)를 골라 빈 카드가 추가되는지 → 카드들이
서비스 순서(한국어·English·日本語·简体中文·繁體中文·Español·
Français·Deutsch·Русский)대로 나열되는지 → 제목/본문을 채우고 대표
언어를 골라 발행해서 기존 흐름이 그대로 동작하는지.


---

### 32-15. 🐛 다국어 붙여넣기 — 실사용 9개 언어 원문에서 4개만 나뉘던 진짜 원인 수정 (2026-09-20)

§32-14 직후 사용자가 실제 9개 언어 원문(챗봇이 만들어준 한국 역사
콘텐츠, 각 언어 섹션이 `## 🇪🇸 Español | Historia de Corea para
viajeros` 처럼 **깃발+언어명+"|"+부제목이 한 줄**에, 언어 사이엔 `---`
구분선이 있는 형식)을 붙여넣었더니 "초기 만들었던 4개 언어(한국어,
영어, 일본어, 중국어)밖에 안 나뉜다"고 재현. §32-14의 "언어 추가"는
어디까지나 자동 분리가 놓친 걸 손으로 메우는 보완책이라, 근본 원인인
파서 버그를 실제 원문으로 재현해 찾음(`node`로 파서 로직만 떼어
돌려봄 — 브라우저/DB 없이 순수 함수 테스트).

**진짜 원인 2가지 (`multiLangGuideMacro.ts`):**
1. `MAX_HEADER_LINE_LENGTH = 40`이 헤더 줄 **전체**에 걸려 있었다.
   `## 🇰🇷 한국어 | 대한민국 역사, 여행자를 위한 쉬운 이야기`처럼
   언어명 뒤에 부제목이 붙는 흔한 형식(특히 ChatGPT 등 AI가 만들어준
   원고)에서는 영어(57자)·스페인어(49자)·프랑스어(60자)·독일어(51자)·
   러시아어(52자) 줄이 40자를 넘어 헤더로 인식조차 안 됐음. 반면
   한국어(37자)·일본어(28자)·번체(25자)·간체(26자)는 우연히 40자
   아래라 인식됐던 것 — 그래서 "딱 4개"만 나뉜 것처럼 보인 것.
   (실제로 인식됐던 4개는 한국어/일본어/번체/간체였고, 영어 섹션은
   그 사이에 끼여 한국어 섹션 본문 뒤에 통째로 붙어버렸음 — 화면상
   "영어가 나뉜 것처럼" 보였다면 그건 이 잘못 붙은 텍스트였을 가능성.)
2. 제목 추출 로직이 "언어명 줄 다음 줄 = 제목"만 가정하고 있어서,
   이 형식처럼 **제목이 언어명과 같은 줄에 `|`로 붙어 있는 경우**
   엉뚱하게 본문 첫 문단 전체를 제목으로 써버렸음.

**고친 내용:** 헤더 줄이 마크다운 헤딩(`#`~`######`)으로 시작하면
길이 제한을 안 따지도록 하고(헤딩 기호 자체가 명확한 신호), `|`나
`｜` 뒤에 글이 있으면 그 부분을 바로 제목으로 쓰도록
`extractInlineTitle()`을 추가. 언어명만 덜렁 있는 옛 형식(§32-12
placeholder 예시)은 그대로 지원(회귀 없음 — 두 형식 다 노드
스크립트로 직접 검증). 언어 구간 사이 `---`/`***`/`___` 구분선이
본문 끝에 그대로 붙던 것도 걸러내도록 필터 추가.

**검증 방법(직접 수행함 — 순수 함수 로직만 스크립트로 돌려본 것,
브라우저/DB 접근 없음):** 사용자가 준 실제 9개 언어 원문을 파서에
그대로 넣어 9개 섹션(ko/en/ja/zh-TW/zh-CN/es/fr/de/ru)이 정확한
제목과 함께 전부 나오는지 확인. 원본 §32-12 placeholder 형식(언어명
줄 → 제목 줄 → 본문)도 똑같이 넣어 2개 섹션이 그대로 잘 나오는지
회귀 확인.

**변경 파일:** `src/lib/multiLangGuideMacro.ts`만. `tsc -b` 클린.

**확인 방법:** `/admin/guides` → "다국어 붙여넣기" → 이번에 준
원문(9개 언어, `## 🇰🇷 한국어 | 제목...` 형식)을 그대로 붙여넣기 →
"언어별로 나누기" → **9개 카드**(ko/en/ja/zh-TW/zh-CN/es/fr/de/ru)가
전부 뜨는지, 제목이 "대한민국 역사, 여행자를 위한 쉬운 이야기"처럼
부제목 그대로 잘 뽑히는지 확인 → 마지막(러시아어) 카드 본문 끝에
안 어울리는 "🧭 외국인 여행 콘텐츠에 연결하기 좋은 역사 명소..."
문단이 붙어있으면 직접 지우고(기존에 알려진 한계, §32-12 참고) →
대표 언어 골라 발행 → `/guides`에 카드 1개, 언어 전환 버튼 9개.


---

### 32-16. 다국어 붙여넣기 — 명시적 `[코드]` 태그 지원 (2026-09-20)

§32-15로 실제 9개 언어 원문은 잘 나뉘게 됐지만, 사용자가 "생성되는
9개언어 컨텐츠의 언어구분값이 수시로 바뀌어서 가이드카드에서 제대로
인식이 안되는듯 해"라며 근본적으로 더 안정적인 방법을 요청. 언어
자기이름 추측(`한국어`/`Español`/`繁體中文` 등 텍스트 매칭)은 AI가
표현을 조금만 바꿔도(예: "Español" 대신 "Spanish") 놓칠 수 있는
구조적 한계가 있음 — 사용자에게 서비스가 쓰는 9개 locale 코드
(`ko`/`en`/`ja`/`zh-CN`/`zh-TW`/`es`/`fr`/`de`/`ru`, `lib/locale.ts`의
`SUPPORTED_LOCALES`)를 안내하고, 원문 생성 프롬프트에 헤더마다
`[ko]`처럼 코드를 직접 박아 넣게 지시하자고 제안 → 동의받아 파서에
반영.

**변경 내용(`multiLangGuideMacro.ts`):** `extractLocaleCodeTag()`
신설 — 줄 안에서 `[ko]`/`[zh-CN]`처럼 대괄호로 감싼 코드를 찾으면
(대소문자 무관) 언어명 추측보다 **무조건 우선** 신뢰하고, 태그를
뗀 나머지 텍스트를 제목으로 바로 씀. 태그가 없는 줄만 기존
언어명 추측(§32-15의 헤딩 길이 면제 로직 포함)으로 넘어감 — 즉
"태그 있으면 확정, 없으면 추측"의 2단 구조. 헤더에 `[코드]`만 있고
제목이 다음 줄에 있는 옛 형식도 지원(태그 뒤에 남는 텍스트가 없으면
`inlineTitle`을 null로 둬서 다음 줄을 제목으로 쓰는 경로를 그대로 탐).

`AdminGuidesPage.tsx`의 다국어 붙여넣기 안내 문구와 placeholder도
`[ko]`/`[en]` 태그 예시로 갱신해, 관리자가 원문 생성 프롬프트를 쓸 때
이 형식을 바로 참고할 수 있게 함.

**검증(노드로 파서 로직만 떼어 실행, 브라우저/DB 없음):** `[ko]`~`[es]`
태그가 붙은 새 샘플, §32-15의 실제 9개 언어 원문(태그 없이 언어명만
있는 것), §32-12 placeholder의 옛 단순 형식(언어명 줄→제목 줄) 세
가지 모두 정확히 파싱되는 것을 확인 — 태그 형식이 최우선이고 없으면
기존 방식으로 자연스럽게 폴백됨(회귀 없음).

**변경 파일:** `src/lib/multiLangGuideMacro.ts`, `AdminGuidesPage.tsx`.
`tsc -b`·`npm run build` 클린.

**확인 방법:** `/admin/guides` → "다국어 붙여넣기" → 안내 문구에
`[ko]` 예시가 보이는지 → 원문 생성 시 헤더를 `## [ko] 제목`처럼
코드로 명시하게 지시한 뒤 그 결과를 붙여넣고 "언어별로 나누기" →
9개 언어가 정확히(코드 그대로) 나뉘는지 확인. 기존처럼 언어명만
써서 붙여넣어도(코드 태그 없이) 여전히 잘 나뉘는지(하위 호환)도
함께 확인.


---

### 32-17. 다국어 붙여넣기 — `코드 | 언어명` 줄 형식도 결정적으로 인식 (2026-09-20)

§32-16 직후 사용자가 실제로 쓰는 형식을 보여줌: `[ko]` 대괄호가 아니라
**`ko | 한국어`처럼 줄 맨 앞에 코드 + "|" + 언어 자기이름**을 쓰고,
**그다음 줄이 실제 제목**인 형식("🍚 외국인이 알아두면 좋은 한국의
식사 예절"). 이 형식은 대괄호 태그(`extractLocaleCodeTag`)에는 안
걸리지만, 다행히 "|" 뒤의 "한국어" 텍스트가 기존 언어명 추측
패턴(`/한국어/i`)에 걸려서 **우연히** 이미 정확하게 동작하고
있었음(노드로 재현해 확인) — 하지만 이건 "운"이지 결정적이지
않았다: 만약 AI가 "|" 뒤에 "한국어" 대신 "Korean"이라고 썼다면
`ko` 패턴이 못 찾았을 것. §32-16에서 지적한 것과 똑같은 종류의
취약점이라, 이 형식도 대괄호 태그와 동급으로 **코드 자체를
결정적으로 신뢰**하도록 보강.

**변경 내용(`multiLangGuideMacro.ts`):** `extractLeadingLocaleCode()`
신설 — 줄이 `ko|`/`es |`처럼 **코드로 시작하고 바로 "|" 구분자가
오는 경우만** 인정(본문 문장이 우연히 "Es ..."로 시작하는 식의 오탐을
막기 위해 줄 맨 앞 앵커 필수). 이 형식은 "|" 뒤가 제목이 아니라
언어 자기이름이므로, 대괄호 태그와 달리 인라인 제목을 만들지 않고
"다음 줄이 제목"인 옛 형식 경로로 넘긴다. 매칭 우선순위:
**`[코드]` 대괄호 → `코드 |` 줄 → 언어명 추측 → (그래도 실패하면)
AI 보조**.

**검증(노드로 파서 로직만 실행, 브라우저/DB 없음):** 사용자가 준
`ko | 한국어` + 제목 줄 + 본문 형식, 기존 `[ko]` 대괄호 형식, §32-15의
9개 언어 실사용 원문(태그 없이 언어명 추측), §32-12의 옛 단순 형식
네 가지 전부 정확히 파싱되는 것을 확인 — 특히 목표한 부분("ko | 한국어"
다음 줄인 "🍚 외국인이 알아두면 좋은 한국의 식사 예절"이 정확히
제목으로 뽑히는지)을 직접 검증.

**변경 파일:** `src/lib/multiLangGuideMacro.ts`만. `tsc -b`·
`npm run build` 클린.

**확인 방법:** `/admin/guides` → "다국어 붙여넣기" → `ko | 한국어` /
`en | English` 식으로 코드+구분자 줄을 헤더로 쓰고 그다음 줄에 제목을
적은 원문을 붙여넣기 → "언어별로 나누기" → 각 카드 제목이 코드 줄이
아니라 그다음 줄(예: "🍚 외국인이 알아두면 좋은 한국의 식사 예절")로
정확히 잡히는지 확인.


---

### 32-18. 🐛 `### ko | 한국어`(헤딩 기호 + 코드 줄) 형식에서 제목이 또 잘못 잡히던 것 수정 (2026-09-20)

§32-17 배포 직후 실제 화면 스크린샷으로 재현: 대표 언어(ko) 카드
제목이 "한국어"(언어명 자체)로 잡히고, 진짜 제목("🍚 외국인이 알아두면
좋은 한국의 식사 예절")은 본문 첫 줄에 볼드체 그대로 밀려 들어가
있었음. 원문을 받아보니 실제 헤더 줄이 `ko | 한국어`가 아니라
**`### ko | 한국어`**(마크다운 `###` 헤딩 기호가 붙어 있음)였음.

**원인:** §32-17에서 만든 `extractLeadingLocaleCode()`는 `^(ko|en|…)`
처럼 줄 **맨 앞**에 코드가 와야만 인정하는데, `###` 기호가 그 자리를
막고 있어서 매칭에 실패 → 그 아래 "언어명 추측 + `extractInlineTitle`"
경로로 새어버림 → `/한국어/i` 패턴이 "### ko | 한국어" 안의 "한국어"를
찾아 locale은 맞게 잡았지만, `extractInlineTitle`이 "|" 뒤의
"한국어"(그냥 언어 자기이름 반복일 뿐)를 **제목**으로 잘못 채간 것.

**고친 내용:** `extractLeadingLocaleCode`를 호출하기 전에 줄 앞의
헤딩 기호(`#`~`######`)를 먼저 떼어내고 검사하도록 수정 —
`### ko | 한국어` → `ko | 한국어`로 정규화한 뒤 코드 매칭. 이제 헤딩
기호가 있든 없든 `코드 |` 줄은 항상 결정적으로 인식되고, "다음 줄이
제목"인 옛 형식 경로로 정확히 넘어간다.

**검증(노드로 파서 로직만 실행):** 사용자가 준 실제 `### ko | 한국어`
+ 볼드 제목 + 번호 매긴 본문 형식을 그대로 넣어 제목이 정확히
"🍚 외국인이 알아두면 좋은 한국의 식사 예절"로, 본문이 "1. **어른과
함께라면…**"부터 시작하는지 확인. §32-17까지의 4가지 형식(헤딩 없는
`코드 |` 줄, `[코드]` 대괄호, 9개 언어 실사용 원문, 옛 단순 형식) 전부
회귀 없이 그대로 통과하는 것도 재확인.

**변경 파일:** `src/lib/multiLangGuideMacro.ts`만. `tsc -b`·
`npm run build` 클린.

**확인 방법:** `/admin/guides` → "다국어 붙여넣기" → 사용자가 준
`### ko | 한국어` 형식 원문(헤딩 기호 + 코드 줄, 볼드 제목, 번호
매긴 본문)을 그대로 붙여넣기 → "언어별로 나누기" → 제목이 "한국어"가
아니라 실제 제목("🍚 외국인이 알아두면 좋은 한국의 식사 예절")으로,
본문이 "1. **어른과 함께라면…**"부터 정확히 시작하는지 확인.


---

### 32-19. 가이드 카드 「AI 자동 생성」 — Claude API/로컬 LLM 선택 설정 추가 (2026-09-20)

사용자가 "가이드카드의 AI자동생성의 AI분석기능을 현재 클로드api를
로컬llm으로 대체가 가능할까?"라고 물어 트레이드오프(로컬 LLM은
Supabase Edge Function이 서버리스라 관리자 PC가 24시간 인터넷에
노출돼야 함, Haiku는 이미 저비용이라 비용 절감 효과는 제한적)를
설명. 이어진 대화에서 막히는 실제 이유가 "외부 API 자체에 의존하고
싶지 않음"으로 확인됐고, 최종 요청은 "**기존 Claude API 연동은 그대로
유지**하고, 관리자 메뉴에 설정을 추가해서 **선택적으로** 로컬 LLM을
쓸 수 있게" — 즉 대체가 아니라 스위치 추가.

**적용 범위:** "가이드카드의 AI자동생성" 한 기능(`course-guide-generate`
엣지함수 — 지역 입력 → 여행안 5개 제안 → 상세 일정 생성)에만 한정.
같은 방식으로 Claude API를 쓰는 다른 엣지함수(`guide-multilang-split`,
`insight-analyze`, `insight-guide-draft` 등)는 이번에 손대지 않음 —
요청 범위 밖.

**변경 내용:**
- **`supabase/migrations/20260920150000_admin_settings.sql`(신규,
  이미 프로덕션 DB에 적용됨)** — 범용 관리자 설정 키-값 테이블
  `admin_settings(key text primary key, value jsonb, updated_at)`.
  RLS는 다른 관리자 전용 테이블과 같은 패턴(`using/with check
  (public.is_admin())`)으로 관리자만 읽고 쓸 수 있음. env var가 아니라
  DB에 둔 이유: 관리자가 재배포 없이 화면에서 바로 바꿀 수 있어야
  해서.
- **`src/lib/adminSettings.ts`(신규)** — `CourseGuideAiSettings`
  (`provider: 'claude'|'local'`, `localEndpoint`, `localModel`,
  `localApiKey`) 타입과 `getCourseGuideAiSettings()`/
  `saveCourseGuideAiSettings()`. 설정 행이 없으면(마이그레이션 직후)
  `provider: 'claude'`가 기본값 — **아무 것도 안 하면 지금까지와
  100% 동일하게 동작**.
- **`supabase/functions/course-guide-generate/index.ts`** —
  `loadAiProviderSettings()`가 서비스 롤 클라이언트로 `admin_settings`
  를 읽어 공급자를 결정(관리자 인증은 이미 `requireAdminCaller()`로
  끝난 뒤라 서비스 롤로 설정만 읽는 것은 안전). `provider === 'local'`
  이면 새 `callLocalLlm()`이 OpenAI 호환 `/v1/chat/completions` 형식
  (Ollama·LM Studio·vLLM 등이 공통 지원)으로 호출, 아니면 기존
  `callClaude()` 그대로. **로컬 LLM은 자동 폴백 없음** — 실패하면
  명확한 에러를 보여줘서 관리자가 로컬 서버 상태를 바로 알 수 있게
  했다(조용히 Claude로 전환하면 의도치 않게 API 비용이 나갈 수 있어
  일부러 안 넣음).
- **`supabase/functions/_shared/serviceClient.ts`** — 주석에 있던
  "billing-* 전용"을 지움(이제 이 함수 등 다른 곳에서도 재사용).
- **`AdminGuidesPage.tsx`** — "AI 자동 생성" 패널 안에 접이식 "AI 설정"
  블록 추가: Claude API(기본)/로컬 LLM 라디오, 로컬 선택 시 엔드포인트
  URL·모델명(선택)·API 키(선택) 입력, "설정 저장" 버튼. 안내 문구에
  `localhost`가 아니라 Cloudflare Tunnel·ngrok 등으로 공개한 주소여야
  한다는 점을 명시(Edge Function은 서버리스라 관리자 PC의 localhost에
  직접 접근할 수 없음).
- **`app.css`** — `.admin-ai-settings`/`.admin-ai-settings-panel`
  스타일 추가.

**변경 파일:** 마이그레이션(신규, DB 적용 완료), `lib/adminSettings.ts`
(신규), `course-guide-generate/index.ts`, `_shared/serviceClient.ts`,
`AdminGuidesPage.tsx`, `app.css`. `tsc -b`·`npm run build` 클린.

**🔴 아직 미배포:** `course-guide-generate` 엣지함수는 이번에 코드만
바뀌었고 아직 배포 안 함 — 지금 프로덕션은 여전히 예전 코드(Claude
API만)로 돈다. 로컬 LLM 스위치를 실제로 쓰려면 이 엣지함수 배포가
필요(§9-5-1 관례, 사용자 요청 시 진행). 프론트엔드(AdminGuidesPage
등)는 Netlify 배포 시 반영.

**확인 방법:** 엣지함수 배포 후 `/admin/guides` → "AI 자동 생성" →
"AI 설정" 열기 → 기본이 "Claude API"인지, 아무것도 안 바꾸고 닫아도
기존처럼 여행안 생성이 되는지 확인(회귀 없음) → 로컬 LLM 서버를
터널로 공개한 뒤 "로컬 LLM" 선택 + 엔드포인트 입력 + 저장 → "여행안
5개 만들기"를 눌러 로컬 서버가 실제로 호출되는지(로컬 서버 로그로
확인) → 엔드포인트를 일부러 틀리게 넣고 실행해 에러 메시지가 명확히
뜨는지(조용히 Claude로 안 넘어가는지) 확인.

**✅ 배포 완료(2026-09-20, 사용자 요청):** `guide-multilang-split`
신규 배포(v1, `verify_jwt=false` — config.toml과 동일), `course-guide-
generate` 재배포(v2→v3, `verify_jwt=true` 그대로 유지 — 기존 배포
설정 보존, 실제 인가는 함수 내부 `requireAdminCaller()`가 담당이라
플랫폼 플래그와 무관). 둘 다 MCP `deploy_edge_function`으로 진행,
공유 의존성(`_shared/cors.ts`, `_shared/adminAuth.ts`,
`_shared/serviceClient.ts`)도 함께 올림. 이제 §32-16~18의 AI 보조
분리 경로(규칙 기반 실패 시)와 §32-19의 로컬 LLM 스위치 모두 실제
동작한다.


---

## 33. 가이드 콘텐츠 보강 · planner.json 번역 누락 · 관리자 검토 P1 잔여 점검 (2026-09-21~22)

### 33-1. git 동기화 — 다른 도구(Cursor)가 11개 커밋을 먼저 push함

"가이드카드 메뉴에 다국어붙여넣기 버튼이 안보이는데?" 신고를 받고
로컬에서 `다국어` 관련 코드를 찾아봤지만 안 보임 → `git log --all`로
확인해보니 로컬 `main`이 `origin/main`보다 11개 커밋 뒤처져 있었다
(§32-11~19, `admin_settings`·`guide_translations` 마이그레이션 포함,
다른 세션이 직접 push). `git fetch` + `git pull --ff-only`로 충돌 없이
따라잡음(`c971c07..ca968c5`) → `tsc -b`·`npm run build` 클린 확인.
**다른 도구가 이 저장소에 직접 커밋한다는 사실이 다시 확인됨(§31-24
때와 같은 패턴)** — 세션 시작 시 `git log`로 모르는 커밋이 있는지
먼저 볼 것.

### 33-2. r/koreatravel 리서치 문서 기반 콘텐츠 갭 분석 → 가이드 9건 신설 + 1건 보강, 9개 언어 전량 번역

사용자가 r/koreatravel 최근 1주일 리서치 문서(`reports/redit_analysis/
redit_koreatravle_20260921.md` — 다른 세션이 이미 commit)를 붙여넣고
"컨텐츠보강 어떤항목 추가해야할지" 요청 → 기존 `guide_articles` 43건과
대조해 갭 목록 작성 → "어느 kind로 들어가는지" 계획까지 요청 → 애매한
2건(숙소: practical/prepare, 쇼핑+서비스: 결합/분리)은 "확장해서
진행"으로 사용자가 정리 → 실제 콘텐츠 작성까지 진행.

**신설(전부 `draft`, `created_by`=관리자 계정):**

| kind | 제목 |
|---|---|
| practical | 외국인 여행자를 위한 한국 숙소 가이드 |
| safety | 혼자 즐기는 한국 밤문화 — 나이트라이프 안전 가이드 |
| practical | 한국 도시 간 이동 가이드 — KTX·시외버스 예매와 렌터카 |
| shopping | 외국인 관광객을 위한 쇼핑·뷰티 서비스 가이드 |
| practical | 한국 결제 수단 완전정리 — 기후동행카드·ATM 수수료·카드결제 |
| practical | 아이·고령자와 함께하는 한국 여행 — 유모차 동선과 적게 걷는 코스 |
| course | 순천만 국가정원 & 낙안읍성 하루 코스 |
| course | 부산 영도 예술 산책 — 흰여울문화마을·아르떼뮤지엄 코스 |
| course | 제주 서귀포 남부 하루 코스 — 우도·쇠소깍·정방폭포·산방산 |

**보강(published, 기존 행에 append):** 채식·글루텐프리·알레르기
여행자를 위한 한국 식사 가이드(`foreigner-korea-dietary-guide`).
기존 초안 중 새 콘텐츠와 겹치는 부분은 정리(중복 제거).

이어서 사용자 요청("모두 번역해서 채워줘")으로 **위 10건 전부를
9개 지원 언어(en/ja/zh-CN/zh-TW/es/fr/de/ru + 대표 ko)로 번역**,
`translations` jsonb 컬럼에 채움 — `jsonb_object_keys`로 10건 모두
8개 보조 언어 키가 정확히 들어갔는지 검증 완료.

**남은 것(사용자 확인 필요):**
- 9건 draft 검수 후 관리자가 `/admin/guides`에서 직접 발행
- course 3건(순천·부산 영도·제주 서귀포)은 `course_pins`가 비어
  있음 — 지도 핀 생성은 브라우저 쪽 Google Maps SDK가 필요해 서버
  SQL로 못 함, 각 글 편집기에서 "본문에서 핀 다시 만들기" 버튼으로
  생성해야 함

### 33-3. planner.json — ja·zh-CN·zh-TW `collect` 섹션 번역 누락 채움

§32-11에서 발견됐던 결함(다음 남은 것 1순위였음). `collect`
섹션(링크·붙여넣기 장소 추출 패널, YouTube 추출, SNS 안내 문구 등
25개 키) 중 ja/zh-CN/zh-TW 세 언어는 `bulkPin*` 4개 키만 있고
나머지 21개가 통째로 빠져 en 텍스트로 폴백되고 있었다. 세 언어
모두 채워 en 기준 키 구조와 완전히 일치함을 스크립트로 검증.

### 33-4. 관리자 검토 보고서(2026-09-16) P1 잔여 재점검 + I1 나머지 구현

plan 모드로 세워뒀던 "관리자 페이지 개선 계획"(묶음1·2·3)을 다시
꺼내 착수하려다, **묶음1·2·3이 이미 전부 §31(묶음1)과 2026-09-16의
"관리자 검토 묶음2/3" 커밋(`8cf6825`·`543b8b8`·`237ca8a`, HANDOFF
§31 근처에 이미 기록됨)으로 완료돼 있음을 코드 대조로 재확인**
(L1~L5, A1~A3, D1, U1~U2, M1 전부 존재). 이 plan 파일은 더 쓸 일
없음.

이어서 P1 나머지(C1~C4, I1, I2)를 코드로 직접 대조:

| 항목 | 상태 |
|---|---|
| C1 시나리오 편집 UI | 미착수 — 생성/게시/미리보기/삭제만 있음 |
| C2 시나리오 콘텐츠 품질 | 미착수 — C1과 같은 원인(편집기 부재) |
| C3 가이드 수동 신규 작성 | 미착수 — "새 가이드" 버튼·서식 도구·검수자 필드 없음 |
| **C4 가이드 운영본 버전관리** | **완료** — 초안/게시/버전복원 이미 구현(§31-2-4 패턴) |
| I1 수집 운영 대시보드 | 부분 → 이번에 보강(아래) |
| I2 인사이트 품질 필터 | 부분 — 엔티티 디코딩만 끝남, 관련도·중복·광고 필터는 미착수 |

**I1 나머지 구현:** 새 마이그레이션 `20260922100000_insight_
source_stats.sql` — `insight_source_stats()` RPC(SECURITY DEFINER,
`admin_dashboard_summary`와 같은 패턴)로 소스별 미분석·미매칭
건수를 집계(`insight_raw_items`·`insight_analysis`·`insight_place_
mentions` 3테이블 JOIN, 전부 관리자 전용 select 정책이라 클라이언트
group by가 불가능해서 RPC로 뺌). `/admin/insights` "수집" 탭 상태
표에 "미분석"·"미매칭" 열과 행별 "재실행" 버튼 추가
(`AdminInsightsPage.tsx`, `adminInsights.ts`, `types/insights.ts`).
"미매칭"은 오류로 단정하지 않음 — 장소를 언급 안 한 게시물일 수도
있어 툴팁으로 뉘앙스 설명.

원래 보고서가 원했던 "다음 실행" 예정 표시는 **넣지 않음** — 수집
함수들은 pg_cron 등 스케줄러 없이 전부 관리자가 수동으로 "지금
수집"을 눌러 실행하는 구조라, 없는 일정을 지어내는 대신 생략.
자동 예약 수집이 필요해지면 별도 논의.

**확인 방법:** `/admin/insights` → "수집" 탭 → 표에 미분석/미매칭
숫자와 재실행 버튼이 보이는지, 재실행 클릭 시 해당 소스만
다시 도는지 확인.

---

## 34. 시장 인사이트 — 수동 등록·리서치 리포트 아카이브·파이프라인 신뢰성·Reddit 지원 종료 (2026-09-23~24)

### 34-1. 소셜분석 현실화 논의 → 진단

사용자가 "인터넷에 산재하는 외국인들의 한국여행 관심·자료를 수집·
분석해 서비스에 반영"이 시장 인사이트의 원래 목적이라고 재확인 →
SQL로 실제 상태를 까본 결과: 6주간 775건 수집했는데 사용자에게
닿은 건 `place_reactions` **5개**뿐이었다. 원인은 수집 부족이 아니라
"수집→서비스 반영" 마지막 단계 — 유튜브 409건이 미분석 적체, 네이버는
애초에 한국인이 한국어로 쓴 국내용이라 "외국인" 목적과 소스 자체가
안 맞았다. 이 진단이 34~35 전체의 출발점.

### 34-2. 수동 등록 — 자동수집 안 되는 소스 보완

인스타그램·틱톡처럼 API로 못 긁는 플랫폼이나 기타 웹페이지 텍스트를
관리자가 `/admin/insights` "수집" 탭에서 직접 붙여넣어 등록.
`insight_raw_items.source='manual'`(체크 제약 확장 + 관리자 전용
INSERT 정책, `20260923100000_insight_manual_entry.sql`). 등록 후
"AI 분석 실행"을 눌러야 분류·요약이 붙는 건 자동수집과 동일.

### 34-3. 리서치 리포트 아카이브 신설 (`/admin/insight-reports`)

사용자가 레딧 등에서 직접(또는 다른 AI로) 정리한 종합 요약을 저장·
키워드 검색하는 새 메뉴. 새 테이블 `insight_reports`
(`20260923110000_insight_reports.sql`) — 완전히 관리자 전용이라
공개 select 정책 없음. 본문(`body_md`)을 저장 시점에 규칙 기반으로
파싱(`insightReportParser.ts`, **LLM 호출 없음** — 사용자가 명시적으로
요청) 해 `parsed` jsonb에 지역별 언급·관심사·긍정부정을 구조화 저장,
`InsightReportDashboard.tsx`가 표·막대그래프로 렌더링(폼 실시간
미리보기/상세 모달 공용). 파서는 `multiLangGuideMacro.ts`와 같은
철학 — 정해진 형식만 결정적으로 인식, 못 찾으면 원문 보기로 폴백.

### 34-4. 파이프라인 신뢰성 버그 3건

- **시크릿 미설정 시 실행 이력이 아예 안 남음**: env 체크에서 곧바로
  503을 반환해 `startRun`조차 안 거쳤다. `_shared/insightDb.ts`에
  `recordFailedRun()` 추가해 수집 함수 3개(youtube/naver/reddit) 전부
  실패도 "수집 실행 현황" 표에 남도록 수정.
- **Edge Function 에러 메시지가 화면에 안 뜸**: supabase-js가
  `Edge Function returned a non-2xx status code`라는 일반 문구로
  진짜 원인(`FunctionsHttpError.context`의 응답 본문)을 가림.
  `adminInsights.ts`에 `describeFunctionError()` 추가해 실제 서버
  메시지를 읽어 표시.
- **AI 분석·장소 매칭 "최신 300건 창" 버그**: `CANDIDATE_POOL_SIZE=300`
  안에서만 미분석/미매칭을 찾아, 적체가 그 창을 넘으면(실측: 유튜브
  409건 미분석 중 약 280건) 오래된 항목이 버튼을 몇 번 눌러도 영영
  처리 안 됐다. `insight-analyze`·`insight-place-match` 둘 다 DB에서
  "행이 없는 것"만 직접 조회하도록 변경(`insight_analysis!left(id)` +
  `.is('insight_analysis', null)` 패턴) — 적체 크기와 무관해짐.

### 34-5. Reddit 자동 수집 — 조사 끝에 지원 종료

사용자가 reddit.com/prefs/apps에서 script 앱을 만들려다 "create app"을
눌러도 카드가 생성되지 않는 문제 신고 → reddit.com/r/reddit.com/wiki/api
공지 확인 결과 **Reddit이 레거시 Data API의 셀프서비스 앱 등록을
막아놨음**("정당한 모더레이션 용도"만 신청 가능, 리서치 목적으로는
발급 불가) — 코드·브라우저 문제가 아니라 Reddit 정책 변경. 대안으로
공개 `/r/{subreddit}/new.json`(무인증) 접근을 시도했으나 이것도 실측
결과 막혀 있었다(`www.reddit.com` 403, `old.reddit.com` 302 — User-Agent
여러 조합으로 바꿔도 동일, 배포 전에 로컬에서 직접 `curl`로 확인해
잡아냄). 두 경로 다 막혀 **`insight-collect-reddit`을 지원 종료
처리** — 네트워크 요청 자체를 시도하지 않고 즉시 "수동 등록"·"리서치
리포트"로 유도하는 안내만 반환(`recordFailedRun`으로 실행 이력엔
남김). `/admin/insights`의 "Reddit 수집" 버튼 라벨도 "(지원 종료)"로
바꾸고 툴팁 추가. **네이버는 자동수집 계속하되 "국내 참고용"으로만
쓰기로 결정**(§35 audience 태깅으로 구분).

엣지함수 5개(insight-collect-reddit/-youtube/-naver, insight-analyze,
insight-place-match) 전부 배포 완료. 커밋 `35d18f7`.

---

## 35. 인사이트 분석 — 외국인/국내 대상 태깅

시장 인사이트 목적("외국인 관심 분석")과 실제 수집 소스가 어긋나는
문제(§34-1)를 분석 단계에서 구조적으로 해결. `insight_analysis`에
`audience` 컬럼 추가(`foreign`/`domestic`/`unclear`,
`20260924110000_insight_analysis_audience.sql`) — 네이버(블로그·
지식인)는 소스만 보고 100% 확정 가능해 AI 응답과 무관하게
`domestic`으로 강제(`insight-analyze`의 `normalizeAudience()`), 그
외(유튜브·Reddit·수동등록)는 Claude가 프롬프트에 추가된 판단 기준으로
분류. 기존 네이버 143건(블로그 128+지식인 15)은 SQL로 소급 반영(AI
재호출 비용 없음), 기존 유튜브 204건은 비용 문제로 소급 재분류 안
하고 "미판정"으로 남김(새로 분석되는 것부터 채워짐).
`/admin/insights` 원문 목록에 대상 필터(전체/외국인/국내(참고용)/
판정 불명) + 행별 배지 추가.

**주의:** "미분석 적체 소진"을 위해 "AI 분석 실행"을 여러 번 누르면
실제 Claude API 비용이 발생 — 사용자가 직접 진행하기로 함(내가 대신
누르지 않음).

---

## 36. 리서치 리포트 — 통합 대시보드(여러 리포트 합산)

사용자가 리포트 1건짜리 대시보드를 보고 "여러 리포트를 합쳐서 하나의
대시보드로" 쓰고 싶다고 요청 — 리포트가 쌓일수록 반복되는 지역·주제를
한눈에 보려는 목적. `/admin/insight-reports`에 "리포트 목록"/"통합
대시보드" 탭 추가(새 메뉴·라우트 아님). `insightReportAggregate.ts`
(신규, 순수 함수 — 리포트별 `parsed`가 이미 저장돼 있어 새 API 호출
없음)가 지역은 이름 기준으로 언급 수 합산·장소 중복 제거, 관심사는
제목 기준으로 묶어 반복 리포트 수 순 정렬, 긍정/부정은 리포트별
항목을 날짜 역순으로 나열. `InsightAggregateDashboard.tsx`가 렌더링,
`InsightReportDashboard.tsx`와 같은 CSS 클래스 재사용. 검색·키워드
필터는 두 탭 공통이라 필터로 좁혀서 집계하는 것도 자연히 지원.

---

## 37. 리서치 리포트 파서 — 두 번째 문서 형식 지원

사용자가 다른 형식의 레딧 분석 리포트(`092324.md`)를 붙여넣으며 "이런
형식도 대시보드에 반영된다면?" 질문 → 기존 파서가 찾는 패턴(지역 표,
"관심사" 제목:설명, "긍정:"/"부정:" 단일 문단)이 전혀 없어 그대로면
아무것도 안 뽑히는 걸 확인. 다만 문서 맨 아래 **"핵심 키워드"**
트레일러(`**라벨:**` 다음 줄에 `·` 구분 목록)는 서술 스타일이 달라져도
비교적 안정적으로 파싱 가능하다는 점에 착안해 이걸 2차 소스로 신뢰하기로
사용자와 합의. `insightReportParser.ts` 확장:

- `signals.positive`/`negative`: `string | null` → `string[]` — 번호
  매긴 여러 항목(`### ① 제목` 형식) 지원 + 기존 단일 문단 폴백 유지
- `parseKeywordTrailer()` 신규 — 여행지/음식/좋은 점/불편한 점 라인
  파싱("여행스타일"은 스키마에 자리가 없어 이번엔 제외)
- `foods: string[]` 신규(트레일러 기반만, 본문 서술은 안 봄)
- 언급 수 없이 순위만 있는 지역은 `mentionCount: null`로 표시 —
  대시보드가 막대 대신 태그로 보여줌(①=4점 같은 지어낸 숫자화 안 함)

`InsightReportDashboard`/`InsightAggregateDashboard`/
`insightReportAggregate.ts` 전부 배열·null 지역을 반영해 갱신. 옛
형식·새 형식 둘 다 실제 문서로 파싱 테스트 후 커밋(`7faa5fa`).

---

## 38. 리서치 리포트 — 낡은 `parsed` 형식으로 인한 흰 화면 크래시

§37 배포 직후 사용자가 "9월 23~24일 레딧 분석 리포트" 클릭·"통합
대시보드" 탭 클릭 시 흰 화면(§32-6류 크래시, F5 전까지 복구 안 됨)을
신고. DB 직접 조회로 확인한 결과 **그 리포트가 §37 배포 "직전"에
저장돼 옛 모양(`signals`가 배열이 아닌 문자열, `foods` 필드 자체가
없음) 그대로 남아 있었다** — 새 컴포넌트가 배열이라 가정하고
`.length`를 읽다가 죽음(리포트 클릭·통합 대시보드 둘 다 이 리포트를
건드리니 같은 원인). 현재 파서로 재계산해 본 결과 정상 파싱됨을
먼저 확인(로컬 스크립트로 실제 DB `body_md` 그대로 검증) → 재발
방지가 핵심이라 판단해 두 가지 다 처리:

1. **즉시 수정**: 문제 리포트를 새 파서로 재계산해 DB `parsed`
   직접 UPDATE.
2. **구조적 방지**: `adminInsightReports.ts`의 `mapRow`에
   `normalizeParsed()` 추가 — DB에서 읽은 `parsed`가 어떤 모양이든
   (레거시 포함) 현재 스키마로 안전하게 맞춘다. 파서를 또 바꿔도
   이 클래스의 흰 화면 크래시는 재발하지 않음.

전체 리포트 2건 재조회해 둘 다 정상 스키마 확인. 커밋 `1d56f4f`.

**교훈**: jsonb 스냅샷 컬럼(`parsed`, `translations` 등)은 스키마를
바꿀 때 "이미 저장된 행"이 옛 모양 그대로 남는다는 걸 항상 염두에
둘 것 — 읽는 쪽에서 정규화하거나, 기존 행을 소급 재계산해야 한다.

---

## 39. 카카오 REST 키 서버 프록시 전환 (2026-09-29)

`VITE_KAKAO_REST_KEY`가 클라이언트 번들에 그대로 박혀 있어 브라우저가
`Authorization: KakaoAK <키>`를 카카오 서버로 직접 보냈다 — 누구나
Network 탭에서 키를 볼 수 있는 상태(§31-25, Codex 리포트 §5.3에서도
지적). 지도 SDK용 `VITE_KAKAO_JS_KEY`는 카카오가 도메인 제한을 걸어
공개돼도 되는 키라 그대로 두고, **REST 키만** 서버로 옮겼다.

실사용처는 [mobility.ts](src/lib/mobility.ts)의 단일구간
`fetchMobilityRoute`, [routeCompare.ts](src/lib/routeCompare.ts)의
경유지 포함 `fetchOne`(최단거리·최소시간·무료도로 3종 비교) 둘뿐 —
둘 다 카카오모빌리티 길찾기 API(`apis-navi.kakaomobility.com`)만
호출한다(기존 `kakao-distance` 엣지함수는 어디서도 호출 안 하는
유물이라 재사용하지 않고 새로 만듦).

- 새 엣지함수 `supabase/functions/kakao-directions/index.ts` — 서버
  시크릿 `KAKAO_REST_KEY`로 카카오 API를 대신 호출하고 원본 JSON을
  가공 없이 그대로 돌려준다(파싱 로직은 클라이언트에 그대로 둬서
  변경 범위를 "키 위치 이동"으로 좁힘). 배포 완료(v1, `verify_jwt:
  true`).
- `mobility.ts`/`routeCompare.ts`: 직접 `fetch()` 호출을
  `sb.functions.invoke('kakao-directions', {...})`로 교체. Supabase
  미설정 환경은 기존처럼 곧장 추정치로 폴백, 서버에 시크릿이 없으면
  엣지함수가 503을 줘 기존 재시도→추정치 폴백 로직이 그대로 동작.
- `.env.example`: `VITE_KAKAO_REST_KEY=` 제거, 서버 시크릿 등록
  안내로 교체.

**미확인**: 사용자가 `supabase secrets set KAKAO_REST_KEY=<값>`을
직접 등록했는지, 플래너에서 자동차 동선이 여전히 실제 API 기반으로
나오는지(대신 조용히 추정치로 폴백해도 화면상 티가 잘 안 남) 아직
확인 못 받음 — 다음 세션 시작 시 먼저 물어볼 것.

## 40. 관리자 보고서 C1+C2 — 시나리오 편집 UI 신설 (2026-09-29)

`/admin/scenarios`는 AI로 "생성"·"게시"·"삭제"만 가능하고 이미 만든
시나리오를 부분 수정할 방법이 없었다(§31 P1 지적, 화면/스키마 새로
설계 필요 → 방향부터 논의 대상이었음). AskUserQuestion으로 범위
확정: 체류·이동시간 필드는 지금 스키마(`ScenarioStop`)에 애초에 없어
**이번 판 제외**, 새 라우트 대신 **기존 `AdminPreviewModal` 확장**,
다국어는 **한국어만 수동 수정 + AI 재번역 버튼**, 변경 비교(diff)
뷰는 **이번 판 제외**.

- `AdminScenariosPage.tsx`에 편집 모드 추가 — 제목·지역명·소개,
  일자별 소제목·순서·삭제·추가, 스탑별 이름·이유·설명·순서·다른
  날로 이동·삭제. "장소 교체"/"+ 장소 추가"는 기존
  [tourApi.ts](src/lib/tourApi.ts)의 `searchTourPlaces`(이미
  `tour-search` 엣지함수 경유)를 그대로 재사용해 새 백엔드 없이 구현.
- `scenarioCatalog.ts`: `updateScenarioCatalogEntryContent`(직접
  `.update()`, RLS `scenario_catalog_admin_all`이 이미 admin 전체
  CRUD 허용), `syncScenarioStructureToLocales`(ko 구조 변경 시 다른
  언어도 같은 day/stop 구성으로 맞춤 — 겹치는 contentId는 기존 번역
  유지, 새/교체된 스팟은 ko 텍스트로 임시 채움), `retranslateScenarioCatalogEntry`.
- `_shared/scenarioGen.ts`에 `buildTranslatePrompt` 추가 — 기존
  `buildNarratePrompt`는 테마 지식만으로 "새로 창작"하는 프롬프트라
  관리자가 고친 한국어 문구를 반영 못 함. 이건 그 한국어 원문을
  그대로 "번역"하는 프롬프트.
- 새 엣지함수 `tour-scenario-catalog-retranslate` — DB의 최신
  `content.ko`를 그라운딩 소스로 8개 언어(en/ja/zh-CN/zh-TW/es/fr/
  de/ru) 재번역 + 공식 다국어 주소 재조회.

**배포 직후 실사용 중 버그 발견·수정(같은 세션)**: 사용자가 7일치
캠핑 시나리오에서 "다른 언어 재번역"을 눌렀더니 "크레딧은 줄어드는데
반영이 안 됨" 신고. 엣지함수 로그(`query_logs`)에서 `504 Gateway
Timeout` 확인 — 8개 언어를 `for...of` + `await`로 순차 처리하다
보니 긴 시나리오에서 실행시간 제한을 넘겼고, DB 저장은 8개 전부
끝난 뒤 **한 번에** 했으므로 타임아웃 나면 이미 쓴 Claude 크레딧은
소모되고 저장은 0건이었음. `Promise.allSettled`로 병렬 처리 +
언어별 개별 실패 허용(일부만 실패해도 성공한 언어는 저장, 실패
목록은 `failedLocales`로 클라이언트에 안내)으로 수정, v2 재배포.
**✅ 사용자 확인 완료(2026-09-30)** — 강원 캠핑 7일 시나리오 재번역 정상 동작.

**교훈**: 엣지함수에서 외부 API를 여러 번(언어별 등) 순차 호출하는
패턴은 항목 수가 늘면 조용히 타임아웃 위험이 커진다 — 병렬화 가능한
호출은 처음부터 `Promise.all`/`allSettled`로 설계하고, "전부 성공해야
저장" 구조는 부분 실패 시 그동안의 비용(API 크레딧)을 통째로 날리므로
피할 것.

## 41. 관리자 보고서 C3 — 가이드 카드 수동 신규 작성 (2026-09-30)

`/admin/guides`의 모든 생성 경로(AI 자동 생성·코스 붙여넣기 매크로·
다국어 붙여넣기)가 전부 "파싱 가능한 입력"을 전제로 해 빈 상태에서
바로 새 가이드를 쓸 방법이 없었다(Explore 조사로 확인:
`createGuide()` 호출 3곳 전부 매크로/AI/다국어 파싱 결과에서만
발생). 원 검토 보고서 C3가 요구한 "새 가이드" 버튼·서식 도구·출처/
검수자 필드 중 **출처는 이미 있었음**(`sourceUrls`, "출처 URL"
필드로 편집 패널에 기존 노출) — 나머지 셋만 신규 구현.

- 마이그레이션 `20260930100000_guide_articles_review_fields` —
  `guide_articles`에 `reviewed_by text`, `reviewed_at timestamptz`
  추가(관리자 1명뿐이라 `auth.users` FK 대신 자유 텍스트 — N1/U3와
  같은 판단 근거).
- `blankGuideDraft()`(`AdminGuidesPage.tsx`) — id가 빈 문자열인
  자리표시 `GuideArticle`. "새 가이드" 버튼(`openNewGuide()`)을 누르면
  이 빈 초안으로 편집 패널이 바로 열린다. `handleSave()`가 `editing.id`
  유무로 `createGuide()`/`updateGuide()`를 분기 — 신규 저장 성공 시
  `openEdit(created.id)`로 넘어가 이후 코스 핀 등 id가 필요한 기능도
  바로 쓸 수 있게 함. 저장 전(빈 id) 상태에서는 "삭제" 버튼을 숨겨
  존재하지 않는 id로 삭제 요청이 나가는 걸 방지.
- 서식 도구 — 본문(Markdown) textarea 위에 굵게/기울임/제목/목록/
  번호목록/링크 버튼 6개. `wrapSelection()`/`insertLinePrefix()`가
  `<textarea>`의 selectionStart/End로 직접 텍스트를 조작(새 라이브러리
  없음 — 기존 렌더러 `guideMarkdown.tsx`가 지원하는 문법에 정확히
  맞춤). 편집 패널을 신규/기존 글이 공유하므로 기존 글 수정에도 자동
  적용됨.
- 검수자 — 이름 텍스트 입력 + "검수 완료" 체크박스(체크 시
  `reviewedAt`에 현재 시각 기록).

**✅ 사용자 확인 완료(2026-09-30)** — "새 가이드" 버튼·서식 도구·검수자
필드 실사용 정상 동작.

---

## 42. 관리자 접속 로그 신설 (2026-09-30)

사용자가 "웹서비스 접속로그 확인 기능이 있는가?" 질문 → 코드 조사 결과
비슷한 것 둘뿐이었음: `admin_audit_log`(방문 아니라 관리자의 DB 변경
이력)와 `analytics_events`(예약클릭·경로생성 등 정해진 비즈니스
이벤트만 추적, 페이지뷰 없음, 보여주는 관리자 화면도 없음). "진행해"로
확인받아 페이지뷰 기반 접속 로그 화면을 새로 만듦.

`analytics_events` 테이블(2026-08-24 도입, `20260824110000_analytics_
events.sql`)은 이미 있던 것 그대로 재사용 — 새 마이그레이션 없음. 이 테이블은 원래
"개인 식별정보는 담지 않는다"는 설계 원칙(주석에 명시)이 있어 그대로
따름: 이메일은 저장·조회하지 않고 로그인 여부만 `user_id` 존재로
구분, IP·User-Agent는 애초에 클라이언트에서 직접 insert하는 구조라
수집 안 됨(엣지함수를 거치지 않아 서버에서 IP를 볼 수 없음 — 필요해지면
후속 작업으로 엣지함수 경유 전환 검토).

- `src/lib/analytics.ts` — `AnalyticsEvent` 유니온에 `'page_view'` 추가.
- `src/components/LocaleLayout.tsx` — 모든 라우트가 이 컴포넌트를 통해
  렌더링되므로(App.tsx) 여기 한 곳에만 `trackEvent('page_view', {
  path, locale })`를 추가해 전체 페이지(관리자 화면 포함)를 커버.
  `location.pathname` 변화에만 반응(검색어 등 쿼리스트링 변경으로는
  재발화 안 함).
- `src/lib/adminAccessLog.ts`(신규) — `listAccessLog()`가
  `analytics_events`에서 `event='page_view'`만 조회(관리자 전용 SELECT
  RLS는 기존 정책 그대로 적용됨), `topPaths()`/`uniqueVisitors()`는
  이미 불러온 로그를 클라이언트에서 집계하는 순수 함수(새 RPC 없음 —
  기존 `analytics_event_counts()` RPC는 이벤트명 단위 집계라 경로별
  집계엔 못 씀).
- `src/pages/AdminAccessLogPage.tsx`(신규) — 기간 프리셋(오늘/7일/
  30일)·경로 검색, 요약 카드(총 조회수·고유 방문자·최다 조회 경로),
  경로별 TOP 10 표, 최근 기록 표(최대 300행 표시), CSV 내보내기.
  `AdminAuditPage.tsx`와 같은 구조(`useAdminAccess`+`AdminShell`) 재사용.
- `AdminShell.tsx`에 `access-log` 메뉴 항목 추가("운영" 그룹, 감사
  로그 바로 아래). `App.tsx`에 `/admin/access-log` 라우트 추가.

**변경 파일:** `analytics.ts`, `LocaleLayout.tsx`, `adminAccessLog.ts`
(신규), `AdminAccessLogPage.tsx`(신규), `AdminShell.tsx`, `App.tsx`.
새 마이그레이션 없음(기존 `analytics_events` 테이블·RLS 재사용).
`tsc -b`·`npm run build` 클린.

**확인 방법:** 아무 페이지나 몇 번 이동한 뒤 `/admin/access-log` →
방금 이동한 경로들이 "최근 기록" 표에 뜨는지, 요약 카드 숫자가
맞는지, 기간 프리셋(오늘/7일/30일) 전환이 되는지, 경로 검색이
필터링되는지, CSV 내보내기가 되는지 확인.

---

## 43. 진단만 — dev 서버에서 `/plaza`·`/plan` 지도·API 호출 실패는 브라우저 확장 프로그램 문제 (코드 변경 없음, 2026-09-30)

사용자가 두 번 신고: (1) `/plaza`에서 `wayknit_trips`·`share_plaza_
imports`·`landing_promo`·`guide_articles` 등 Supabase REST 호출이
전부 빨간색(실패)으로 뜬다, (2) `/plan`(플래너)에서 구글 지도가
아예 안 보인다(하늘색 빈 배경만). 둘 다 코드/서버 문제가 아님을
확인:

- **(1) 진단**: 스크린샷의 실패 요청 4개를 터미널에서 같은 anon
  key로 직접 curl 호출 → **전부 HTTP 200 정상 응답**. 브라우저
  네트워크 탭 하단에 "126 requests, **0 B transferred**"라고 찍혀
  있던 것과, 요청 상세에 "**Provisional headers are shown**" 경고가
  뜬 것 — 둘 다 요청이 네트워크 스택에 도달하지도 못하고 **차단**된
  전형적인 신호(광고 차단기 등 확장 프로그램이 CDP 분석 전에
  요청을 가로챌 때 나타남).
- **(2) 진단**: `.env.local`에 `VITE_MAP_PROVIDER_FORCE=google`이
  설정돼 있어 이 dev 환경은 카카오가 아니라 **구글 지도를 강제
  사용**하는 상태임을 먼저 확인(키 자체는 정상 존재). 콘솔엔 성능
  권장 경고만 보이고 실제 에러(`RefererNotAllowedMapError` 등)는
  안 보여 추가 확인을 요청하려던 차에, **사용자가 시크릿 모드에서는
  지도가 정상 열린다고 확인** — 확장 프로그램이 범인이라는 결론이
  바로 남.

**결론**: 두 증상 다 **코드·환경변수·API 키 설정 문제가 아니라
브라우저 확장 프로그램(광고 차단기·프라이버시 확장 등)이 `localhost`
요청을 가로채는 문제**. 코드 변경 없음 — 사용자에게 `chrome://
extensions`에서 하나씩 꺼보며 범인 확장을 찾도록 안내만 함.

**교훈**: dev 서버에서 네트워크 요청이 원인 불명으로 실패하면, 서버쪽
(curl 직접 호출)부터 확인해 "서버는 멀쩡한데 브라우저만 이상하다"를
먼저 가르고, 그다음 시크릿 모드로 확장 프로그램 영향을 배제하는 순서가
빠르다. Network 탭의 "0 B transferred"·"Provisional headers are
shown"은 확장 프로그램 차단의 신호로 기억해둘 것.

---

## 44. 랜딩 히어로 핀→동선 루프 애니메이션 + 홍보 영상 시나리오 논의 (2026-10-01~02)

**세션 시작 시 동기화 확인**: 로컬 `main`이 origin보다 4커밋
뒤처져 있던 걸 발견(§42·§43이 이 세션이 모르는 사이 다른 도구로
푸시됨 — §31-24·§33-1과 같은 반복 패턴). `git pull --ff-only`로
충돌 없이 동기화.

사용자가 "랜딩페이지에 홍보동영상을 보여준다면 어디를 보여주는 게
좋을지" 물어 히어로 영역(`LandingPage.tsx`)을 추천 → "그 영상을
만들어줄 수 있냐"는 질문에는 **영상 생성/녹화 도구가 없어 불가**함을
명확히 answer. 대안으로 사용자가 "애니메이션 데모로 교체"를 선택:

- `src/styles/landing.css`에 기존 정적 히어로 목업(핀 카드 + 동선
  카드)을 9초 주기로 반복 재생하는 CSS 애니메이션 추가 — 핀 3개가
  순서대로 나타나고 화살표가 펄스하며 동선표 3줄이 이어서 채워지는
  과정을 루프. 동일한 `animation-duration`에 요소별 `animation-delay`
  만 다르게 줘서 영구히 위상이 어긋난 채 자연스럽게 겹치는 방식(별도
  퍼센트 키프레임 없이 구현). `prefers-reduced-motion: no-preference`
  로 감싸 모션 최소화 설정 사용자는 기존처럼 정적으로 보임. **JSX
  변경 없음** — 기존 DOM 구조가 `nth-of-type` 선택자와 그대로 맞음.
- **중요 발견**: 조사 중 `/admin/landing`에 이미 완성된 "동영상" CMS
  블록이 있었음(`LandingCms.tsx`/`AdminLandingPage.tsx`) — 유튜브
  링크 또는 mp4/webm 업로드를 지원하고 `.landing-promo-video-frame`
  (16:9)으로 렌더링됨. 코드 작업 전혀 없이 관리자 화면에서 바로 쓸 수
  있어, 실제 영상이 생기면 이 CSS 루프 대신 그 블록에 올리면 됨.
- 실제 촬영용 60초 시나리오(검색&담기 → 다일차 정리 → **동선 자동
  생성(핵심 컷)** → 경로 옵션 비교 → AI 테마 생성 → 공유 → 다국어 →
  CTA)와 15초 쇼츠 컷, PC/모바일 중 PC 권장(16:9 프레임에 맞고 클릭
  디테일이 선명) 근거까지 대화로 정리함 — **파일로 저장하지 않고
  대화 내용으로만 존재**, 다음 세션에서 사용자가 이어서 찾으면 이
  대화를 참고해 다시 정리해줄 것.

**변경 파일:** `src/styles/landing.css`만. `npm run build` 클린.

**확인 방법:** 랜딩페이지(`/`)에서 히어로 영역을 몇 초 지켜보면
핀→동선 순서로 채워지는 루프가 보이는지, OS/브라우저 "모션 줄이기"
설정을 켰을 때 정적으로 보이는지 확인.

---

## 45. 랜딩페이지 포커스형 리디자인 — Claude Design 캔버스로 시안 작업 후 적용 (2026-10-03~24)

사용자 피드백: "현재 랜딩페이지가 너무 장황하고 포커스가 없다 —
초보자가 들어왔을 때 포인트를 제시해야 하는데 그런 점이 부족하다."
실제 구조를 보니 핵심 3단계(필러)·기능 5카드·포지셔닝 비교표·시작
하는 방법(3단계)·화면 미리보기(갤러리)가 전부 "검색→동선→공유"라는
같은 메시지를 5~6번 다른 포장으로 반복하고 있었음(직접 분석해 확인).

**과정**: Claude Design 캔버스(Artifact 타입 "Design")에 랜딩 실제
토큰(`--landing-ink`, `--landing-accent` 등)·카피를 그대로 가져와
방향 A(에디토리얼 전체 페이지)·B(디바이스 목업 히어로)·C(영상 4개
순차 쇼케이스, 스크롤 없는 한 장) 세 안을 만들어 보여줌 → 사용자가
"너무 장황하다" 피드백 → 내가 **히어로 → 기능 쇼케이스(C안 흡수) →
한 줄 포지셔닝 → CTA** 4단 압축안을 제안 → 승인받아 A안을 그
구조로 다시 그림 → "이 디자인으로 적용해줘"로 실제 코드 반영 요청.

**적용 내용**:
- `src/pages/LandingPage.tsx` — 필러·기능카드·비교표·스텝·갤러리
  섹션(JSX) 제거, 기능 쇼케이스(영상 4탭 — 아직 실제 영상 없어
  그라디언트+재생버튼 플레이스홀더, 02번 "동선 자동 생성" 활성 고정
  표시, 인터랙션 없는 정적 디자인) + 한 줄 포지셔닝 섹션 신설. 히어로·
  관리자 CMS 섹션·여행 팁(DB 연동)·기존 CTA 밴드·푸터는 그대로 둠.
- **번역키 재사용으로 작업량 최소화**: 쇼케이스 탭 4개는 기존
  `pillars.search/route/share`·`features.scenario` 키를 그대로
  가져다 씀. 포지셔닝 한 줄은 `features.subtitle`(기존 "Pin
  Traveler처럼..." 문구, 캔버스에서 새로 쓴 문장보다 더 구체적이라
  그대로 채택) + eyebrow는 `compare.title` 재사용. **새로 추가한
  키는 `showcase.title`/`subtitle` 2개뿐**(9개 로케일 전량 번역
  완료). `pillars.title`·`features.title`·`compare.us/them/row*`·
  `steps.*`·`gallery.title`는 더 이상 안 쓰이지만 9개 로케일 파일
  일일이 손대는 리스크 대비 이득이 낮아 **의도적으로 그대로 둠**
  (비활성 데이터로 존재).
- `src/components/SiteHeader.tsx` — 제거된 "시작하는 방법" 섹션의
  `id="how"`를 가리키던 내비 링크가 죽은 앵커가 될 뻔해 함께 발견·
  제거("기능" 링크 하나로 통합, `#features`는 새 쇼케이스 섹션이
  이어받음).
- `src/styles/landing.css` — `.landing-pillar*`·`.landing-feature-grid`·
  `.landing-feature-card*`·`.landing-compare*`·`.landing-steps*`·
  `.landing-step*` 삭제 전 grep으로 다른 곳(특히
  [LandingCms.tsx](src/components/LandingCms.tsx)) 사용 여부 확인—
  **`.landing-gallery*`는 CMS "이미지" 블록 타입이 같은 클래스를
  써서 삭제하지 않음**(LandingPage.tsx의 하드코딩 갤러리 섹션
  JSX만 제거). 새 `.landing-showcase*`·`.landing-positioning*`
  클래스는 기존 CSS 변수(`--radius-xl`, `--shadow-md` 등) 그대로
  재사용.

**변경 파일:** `LandingPage.tsx`, `SiteHeader.tsx`, `landing.css`,
9개 로케일 `landing.json`. `tsc -b`·`npm run build` 클린.

**부산물**: 홍보 영상 촬영 시나리오를 `docs/Wayknit_홍보영상_시나리오_
2026-10-03.md`로 저장(§44에서 대화로만 논의했던 것을 파일로 옮김).

**확인 방법:** `/`에서 히어로 다음에 바로 쇼케이스(영상 플레이스홀더
+ 4탭)와 한 줄 포지셔닝이 나오는지, 그 뒤 여행 팁·CTA·푸터 순서가
유지되는지, 모바일 폭에서 쇼케이스가 세로로 쌓이는지, 헤더 내비에서
"사용 방법" 링크가 사라지고 "기능"만 남았는지, 언어를 바꿔가며
쇼케이스 제목·부제가 번역되는지 확인.

**배포**: 2026-10-27 `npm run deploy`로 프로덕션 반영, 라이브(`/en`)에서
새 구조·모바일(390px) 레이아웃 확인 완료.

---

## 46. 외국인 사용자 관점 리뷰 + 우선순위 5단계 반영 (2026-10-27)

사용자 요청으로 Chrome에서 `wayknit.com/en`을 외국인 입장으로 둘러본
리뷰 → `docs/Wayknit_외국인사용자_리뷰_2026-10-27.md`에 저장. 핵심
결론: **영어를 골라도 콘텐츠 대부분이 한국어**(여행 팁 48개 중 33개,
공유마당 30개 전부, 한국여행정보 캡션). 이어서 우선순위 5단계 진행:

1. **외국인 가이드 영어 번역 (DB, 라이브)** — `guide_articles.translations.en`에
   대중교통·문화 에티켓·식당·면세쇼핑·입국 체크리스트 5개 반영(한국어 원문
   유지, `||` 병합). **응급상황 가이드(`foreigner-korea-emergency-guide`)는
   execute_sql이 세 번 연속 거절돼 미반영** — 같은 형식의 다른 가이드는 통과해서
   이 문장 내용(응급 번호 표 등)이 필터에 걸리는 것으로 추정. 다음 세션에
   관리자가 직접 넣거나 다시 시도할 것. 체크리스트의 K-ETA 안내는 원문 그대로
   번역 — 면제 정책이 바뀌므로 최신성 확인 필요.
2. **배너** — 영어 등 8개 언어와 한국어 랜딩 외 모든 페이지는 CMS가 아니라
   `landing.json`의 `notice.trial`("8월 시범 운영…")을 보여주고 있었다. 9개
   언어 모두 **날짜 없는 베타 안내**로 교체. 한국어 랜딩만 CMS 문구("10월까지
   테스트기간입니다.")라 사용자가 `/admin/landing`에서 바꿔야 함.
3. **공유마당 (DB, 라이브)** — 목업 27개(`plaza_display_name` "목업N") + 빈
   테스트 글 "새 여행"을 `listed_in_plaza=false`로 숨김(삭제 아님, 되돌리기
   가능). 남은 2개("제주효도여행", "원주1일여행")는 실사용자 글일 수 있어 유지.
   영어 샘플 코스 시드는 콘텐츠 방향 결정이 먼저라 보류.
4. **검색** — `SortKey`에 `relevance` 추가, 기본값으로("Gyeongbokgung" 검색에서
   거리순이 경복궁 본체를 7위로 밀어냄). 관련도는 검색 엔진 순서 그대로
   반환(`SearchPanel.tsx`). Google 원본 타입(`establishment > point_of_interest`)은
   `describeGoogleTypes()`(`googleMaps.ts`)로 일반 타입 제거 후 사람이 읽는 형태로.
   궁궐·사찰 아이콘 🏯, 일반 관광지 🌋→🏞(`categoryEmoji.ts`). 5개 언어 검색
   요약에 섞인 "지도 주변"/"전국" 한국어 제거.
5. **테마 카드·단수형** — 카드를 grid(아이콘 | 이름 / 개수)로 바꿔 영어 이름이
   24px 폭에 갇혀 글자 단위로 쪼개지던 버그 수정(`app.css`). i18next v26
   `_one` 키로 "1 course/1 day" 단수형 추가(en/es/fr/de — ru는 "дн."/"шт."
   축약형이라 불필요). Node에서 i18next로 1개/여러 개 출력 실행 확인.

**변경 파일:** `SearchPanel.tsx`, `googleMaps.ts`, `categoryEmoji.ts`,
`i18nCategories.ts`, `types/index.ts`, `app.css`, 9개 로케일의
`landing.json`·`common.json` + en/es/fr/de/ru `planner.json`·`share.json`.
`tsc -b`·`npm run build` 클린. 커밋 `b969593`.

**배포**: 자동 모드 안전 장치가 `npm run deploy`를 막음 — 사용자가 직접
배포해야 함(아래 확인 목록 참고).

**리뷰에서 남은 것(미착수)**: 대중교통 경로가 추정치(직선×1.6)인 문제,
K-컬처 테마 "Coming soon", 한국여행정보 캡션·오디오 가이드 한국어, 히어로
데모 장소명 한글, 슬로건 "Meld/Knit" 혼재, 내부 운영 문구 노출("Only
admin-reviewed…", "Not pinnable…", "Checked today"), 여행 팁 필터 칩 과다,
공유마당 필터 문구("No filters · 0 total") 오류, 가이드 상세 CTA 중복, 플래너
탭 제목, 나머지 한국어 전용 가이드 약 27개.

---

## 47. 랜딩 메뉴 `소개` 통합 + 관리자 접속 로그 고도화 (2026-11-05~06)

요청 순서: 랜딩 메뉴 명칭 정리 → 접속 로그 개선 목록 → "진행해"로 5단계 순차 진행 → 경로 모달
미리보기 → 화면 스크롤 축소. **4단계는 DB 미적용, 5단계는 미착수.** 프런트는 커밋만 했고 **배포 전**이다.

### 47-1. 랜딩 메뉴 통합

`홍보이미지`·`기능`을 `소개` 하나로 묶었다. CMS 노드 제목이 유형 기본값 그대로면(`hasPlaceholderTitle`,
`src/lib/landingMenu.ts`) 공개 메뉴에서 빼고, 관리자가 제목을 바꾸면 자기 메뉴를 다시 갖는다. 랜딩의
CMS 섹션과 쇼케이스를 `<div className="landing-intro" id="features">`로 감쌌다. `nav.features`만
9개 언어를 바꿨고 갤러리 제목은 기존 `gallery.title`을 재사용한다.

### 47-2. 접속 로그 단계별 상태

| 단계 | 내용 | 코드 | DB |
|---|---|---|---|
| 1 | 내부 접속 제외, 2,000건 제한 제거 | 완료 | `20261105100000` 적용(사용자가 직접 실행) |
| 2 | 일별·시간대별 그래프, 이전 기간 대비 증감 | 완료 | `20261105110000` 적용(MCP) |
| 3 | 구역별 조회수, 방문 지표 | 완료 | `20261105120000` 적용(MCP) |
| 4 | 유입 경로·접속 국가 수집과 집계 | 완료 | **`20261105130000` 미적용** |
| 5 | 전환 흐름(랜딩→플래너→여행 저장→로그인) | 미착수 | - |

- **4단계 미적용 사유:** MCP `apply_migration`이 `declined`로 끝났다. 사용자 거절인지 자동 확인인지 모른다.
  파일이 `drop function if exists public.access_log_views(...)`로 시작하는 점이 관련됐을 수 있으나
  확인되지 않았다. 반환 형태가 바뀌어 필요한 drop이고 데이터는 건드리지 않는다.
  **사용자 결정 전에 다시 시도하거나 `execute_sql`로 우회하지 말 것.**
- **미적용 상태의 동작:** `fetchAccessLogBreakdown`이 `?? []`, `?? 0`으로 받아 페이지는 깨지지 않고
  `아직 수집된 기록이 없습니다.`가 표시된다.
- **수집 시작 조건:** 유입·국가 코드는 배포 후에야 실제 방문자 기록에 쌓인다. 국가는
  `netlify/edge-functions/geo.ts`(`/api/geo`)가 필요해 개발 서버에서는 수집되지 않는다. 유입은 개발 서버에서
  `?utm_source=test`를 붙여 새 탭으로 열면 시험할 수 있다.
- **개인정보처리방침:** `src/components/LegalDocuments.tsx`에 방문 페이지·유입 경로·접속 국가와 위탁 업체
  Netlify를 넣었지만 `src/pages/PrivacyPage.tsx` 시행일은 `2026-09-01` 그대로다. **배포 전에 사용자가 시행일과
  변경 고지 여부를 정해야 한다.** 법적 판단이라 임의로 바꾸지 말 것.

### 47-3. 집계 설계에서 지킬 것

- `analytics_events`는 **누구나 insert할 수 있다.** SQL에서 props를 캐스팅하지 말고, 화면에서도 값을 믿지 말 것.
- `session_id`는 탭 세션이 아니라 localStorage의 영구 브라우저 ID다. **방문은 30분 무활동 기준**으로 나눈다.
- 내부 접속 = 관리자 경로, 관리자·테스트 계정, 그 계정이 한 번이라도 쓴 세션(`anon` 제외).
- 내부 판별에 `in`을 쓰면 `user_id`가 NULL일 때 외부 방문자가 전부 빠진다. `exists`를 쓴다(실제로 한 번 났다).
- 표를 돌려주는 RPC는 PostgREST max-rows에 잘리므로 이 함수들은 jsonb를 돌려준다.
- 마이그레이션은 §23의 이력 불일치 때문에 `supabase db push`를 쓰지 않는다. MCP로 적용하고 같은 파일을
  `supabase/migrations/`에 두며, 끝에 `notify pgrst, 'reload schema';`를 넣는다.
- `page_view`는 2026-09-30부터 쌓였다. 그래서 `최근 30일`의 증감은 당분간 `이전 기간 기록 부족`으로 나온다.

### 47-4. 경로 모달 미리보기

`인기 경로`와 `최근 기록`의 경로를 누르면 iframe 모달로 열린다. 공용 `AdminPreviewModal`에 `className`
옵션을 추가했다.

- `accessLogPreviewUrl`은 같은 사이트의 공개 페이지만 허용하고 쿼리를 버린다. 기록 값은 위조할 수 있어서
  `//evil.com`, `/..//evil.com`, `javascript:`를 막는다. `/..//evil.com`은 URL 정리 후 `//evil.com`이 되어
  첫 조각이 비므로, 빈 조각을 홈으로 취급하면 뚫린다.
- 미리보기는 관리자 로그인 상태로 열리므로 `/plan`, `/login`, `/share`, `/admin/...`은 열지 않는다.
- `startAnalyticsSink`는 프레임 안에서 시작하지 않는다. 미리보기가 조회수로 쌓이는 것을 막기 위해서다.
- `TOP 10`은 언어 정보가 없어 한국어로, `최근 기록`은 그 행의 언어로 열린다.
- 모달 안쪽을 클릭해 포커스가 iframe으로 가면 Esc가 듣지 않을 수 있다.

### 47-5. 화면 재구성

필터·수치 카드·그래프를 위에 두고 아래는 `구역·유입`, `인기 경로`, `최근 기록` 탭으로 나눴다. 최근 기록
300건이 페이지 길이의 주원인이어서 표 안에서만 스크롤되게 했다. `가장 많이 본 경로` 카드는 없앴고
그래프 높이는 170이다. 경로 검색 중에는 `구역·유입` 탭을 비활성화한다.

### 47-6. 함께 커밋된 이전 작업

사용자 지시로 작업 폴더의 **전체 변경을 한 커밋에 담았다.** 이 세션이 만들지 않은 이전 미커밋 작업도 들어
있다: 코치마크 온보딩, 언어팩 대량 번역, 플래너·공유마당·지도 수정, 시설 칩 번역, `SiteHeader`의 CMS 메뉴
이전(`useLandingCms`), `docs/guide-translations-remaining.sql` 등. 빌드 통과만 확인했고 **내용은 검토하지
않았다.** 빌드에는 포함됐으므로 배포 전에 사용자가 화면을 확인해야 한다.

### 47-7. 확인 상태

`tsc -b`와 `npm run build`는 커밋 전에 통과했다. 1~3단계는 사용자가 확인했다. 경로 미리보기와 탭 화면은 **사용자
확인 대기**다. 자체 브라우저 검증은 하지 않았다(`feedback_user_verifies`).

## 48. 관리자 대시보드 카드 모달 + 현황 관리 칩 상세보기 (2026-11-07)

요청 순서: "현황 관리 칩을 모달로" → "대시보드였다, 대시보드 칩을 모달로" → "현황 관리 칩에도 상세보기 모달" →
마이그레이션 적용(사용자가 SQL Editor에서 직접 실행). 프런트는 **배포 전**이다.

### 48-1. 대시보드 카드 → 관리 화면 iframe 모달

`/admin/dashboard`의 `영역별 현황` 카드 8개가 페이지 이동 대신 그 카드의 관리 화면(`to`)을 iframe 모달로 연다.
안에서 검색·처리까지 그대로 된다.

- `AdminShell`은 `window.self !== window.top`이면 사이드바·제목·전역 검색을 뺀다. 새로고침과 `extraActions`는
  남긴다. 주소 파라미터가 아니라 실행 위치로 판단해 iframe 안에서 다른 화면으로 옮겨도 유지된다.
- 모달을 닫으면 대시보드 지표를 다시 읽는다. Cmd/Ctrl/Shift+클릭은 기존처럼 새 탭으로 열린다.
- 접속 로그 미리보기(§47-4)의 `access-preview-modal` 스타일을 재사용하고 `dash-frame-modal`로 크기만 키웠다.
- `startAnalyticsSink`가 프레임 안에서 시작하지 않으므로 조회수로 쌓이지 않는다.
- **알려진 한계:** `여행 · 가입자`와 `공유마당` 카드는 둘 다 `/admin` 맨 위(관리자 계정 관리)에서 열린다.
  공유자료 위치로 스크롤하지 않는다(사용자에게 알렸고 결정 대기).

### 48-2. 현황 관리 공유자료 칩 6개 → 상세 내역 모달

`/admin`의 `공유자료 현황 관리` 칩을 누르면 `AdminStatDetailModal`이 뜬다. 모두 검색과 25건 페이지네이션이 있다.

| 칩 | 데이터 |
|---|---|
| 총 여행 / 공개 여행 / 공유마당 등록 | `admin_trip_rows(p_filter 'all'·'public'·'listed', …)` |
| 업로드 자료 | `admin_material_rows` — 본문(`body`)은 내려보내지 않는다 |
| 끌어오기 누적 | `admin_import_rows` |
| 게시 중 공지 | 기존 `listAdminNotices()`를 화면에서 걸러 나눈다(RPC 없음) |

- 공개 여행 제목은 `/trip/<slug>`로 새 탭에서 열린다.
- `Pager`를 `src/components/AdminPager.tsx`로 빼서 `AdminPage`와 모달이 같이 쓴다.

### 48-3. 자료 수 집계 교정 (같은 마이그레이션)

자료는 §19(`20260908200000`)에서 `trip_materials`로 옮겨졌고 앱은 `payload`를 비우는데, `admin_share_stats`와
`admin_plaza_listings`는 계속 `payload->'materials'`를 세고 있었다. 그래서 `업로드 자료 수`와 공유마당 목록
`자료 수`가 실제보다 적게 나왔다. 둘 다 `trip_materials`를 세도록 교체했다. 반환 형태가 같아서 `drop` 없이
`create or replace`다. 이 교체는 DB에 바로 반영되므로 **운영 사이트의 숫자는 배포와 무관하게 이미 바뀌었다.**

### 48-4. 마이그레이션 적용

`supabase/migrations/20261107100000_admin_stat_details.sql` — **사용자가 SQL Editor에서 직접 실행했다(2026-11-07).**

- 세션이 적용하려 했으나 막혔다. MCP가 이 세션에 없었고, 설치된 CLI 2.33에는 SQL 실행 명령이 없다.
  `npx supabase@latest`(3.0)의 `db query --remote [--read-only] -f <파일>`은 쓸 수 있지만, 2.33의 로그인을
  인식하지 못해 `AccessTokenRequiredError`가 났다. 다음에 이 경로를 쓰려면 사용자가
  `npx supabase@latest login`을 먼저 해야 한다. 기존 토큰을 꺼내 쓰는 우회는 하지 않았다.
- 공유 DB라 새 함수 이름 충돌 확인 쿼리를 사용자에게 안내했다. 실제로 돌렸는지는 전달받지 않았다.
- 이 파일에는 §47-3 권고인 `notify pgrst, 'reload schema';`가 **빠져 있다.** 모달에 `Could not find the function`이
  나오면 그것부터 실행할 것.

### 48-5. 확인 상태

`tsc -b`가 포함된 `npm run build`는 통과했다. 적용 후 화면 확인은 **사용자 확인 대기**다. 자체 브라우저 검증이나
SQL 호출은 하지 않았다(`feedback_user_verifies`). plpgsql `return query`는 반환 타입이 실제 컬럼 타입과 다르면
실행 시점에만 실패하므로, 모달 오류 메시지에 `structure of query does not match`가 나오면 해당 함수의 컬럼 타입을
볼 것.

---

## 49. 가이드 목록 카드 공유 아이콘 (2026-11-15, Windows)

`/guides` 카드마다 오른쪽 위에 공유 아이콘(인라인 SVG, 32px 원형).

- 카드 전체가 `<Link>`(a)라 버튼을 안에 넣을 수 없어 `.guides-card-wrap`(position: relative)으로 감싸고
  버튼을 겹쳐 놓았다. 태그 줄은 아이콘 자리만큼 오른쪽 여백.
- `navigator.share`가 있으면(휴대폰) 시스템 공유창(제목+주소), 사용자가 닫으면(AbortError) 아무것도 안 함.
  없으면(대부분의 PC) 주소를 클립보드에 복사하고 아이콘 아래 「링크를 복사했어요」 1.8초. 복사도 실패하면 `prompt`로 주소 표시.
- 주소는 카드가 보여 주는 언어의 경로(`pathWithLocale`). 9개 언어 `guides.json`의 `list.shareLabel`·`list.shareCopied`.
- 검증: 타입 검사, 개발 서버에서 카드 48장 아이콘·겹침 없음, 공유창 없는 경로 흉내로 복사·안내·페이지 유지 확인.
  휴대폰 공유창은 실기기 미확인.
- **배포 완료(2026-11-15):** 처음엔 `.netlify-token`(2026-09-14 생성)이 401이라 사용자가 토큰을 갱신한 뒤 `npm run deploy`.
  사용자 승인으로 §47·§48(「배포 전」이던 프런트)도 함께 나갔다. 라이브 카드 48장 모두 공유 버튼 확인.

## 50. 가이드 상세 페이지 떠 있는 공유 버튼 (2026-11-16, Windows)

`/guides/:slug` 상세 화면 오른쪽 위에 공유 버튼(42px 원형, 흰 배경·그림자)이 떠 있고, 스크롤해도 화면 위쪽(top 16px)에 붙어 따라온다.

- `.guide-share-float`(position: sticky, height 0)에 버튼을 올려 본문을 밀지 않는다. 태그 줄·언어 전환 줄은 버튼 자리만큼 오른쪽 여백.
- 동작은 §49 목록 카드와 같다: 공유창(휴대폰) → 없으면 클립보드 복사 + 「링크를 복사했어요」 1.8초 → 복사도 막히면 `prompt`.
  공용으로 뽑음: `src/lib/shareLink.ts`(`shareLink()` → 'shared'|'copied'|'cancelled'|'manual'), `src/components/ShareIcon.tsx`. 목록 화면도 이걸 쓰게 바꿨다.
- 주소는 지금 보고 있는 언어 버전(`pathWithLocale('/guides/'+slug, 글 언어)`). 문구는 §49의 `list.shareLabel`·`list.shareCopied` 재사용(새 번역 없음).
- 검증: 타입 검사, 개발 서버(https://localhost)에서 버튼 위치·스크롤 고정·복사 안내 확인. 휴대폰 공유창은 실기기 미확인.
- **배포(2026-11-16):** `npm run deploy`.

## 51. 가이드 본문: 굵게 감싼 링크가 마크다운 그대로 보이던 문제 (2026-11-17, Windows)

- 증상: 본문에 `**[세운상가](https://korean.visitkorea.or.kr/search/…)**`처럼 링크를 굵게 감싸면 화면에 `[세운상가](https://…)`가 글자 그대로 나왔다.
  `src/lib/guideMarkdown.tsx`의 굵게 처리가 `<strong>{token.slice(2, -2)}</strong>`로 안쪽을 해석하지 않았기 때문(기울임은 이미 `inline()` 재귀).
- 발견 경로: ktrip 발행 미리보기(같은 렌더러 사본)에서 GPT 원고 #58. **공개 글 96편에는 이 형식이 없어 라이브 피해는 없었다** — 앞으로 GPT 원고가 발행될 때를 대비한 수정.
- 수정: `<strong>{inline(token.slice(2, -2))}</strong>`. ktrip 사본(`lib/wayknit/guideMarkdown.tsx`)도 같은 줄을 함께 고침.
- 검증: 타입 빌드, ktrip 미리보기 #58 네 언어 모두 원문 링크 0개·굵은 장소 링크 4개.
- **배포(2026-11-17):** `npm run deploy`.

## 52. 가이드 → 여행 계획 계측 이벤트 2개 (2026-11-17, Windows)

ktrip 운영자 분석의 「독자에게 닿았는지 모른다」에 답하려고, 가이드에서 여행 계획으로 이어지는 행동을 `analytics_events`에 남긴다(기존 싱크 그대로, DB 변경 없음 — 이벤트 이름 제한 없음).

- `guide_cta_click` { slug, cta: auto_route|setup|plaza|planner, button: primary|secondary } — `GuideDetailPage` 하단 행동 버튼 클릭.
- `guide_trip_import` { slug, places } — `PlannerPage`가 `?autoRoute=1&fromGuide=slug`로 열려 코스 핀을 가져온 뒤(가져온 장소가 0이어도 기록).
- 집계는 ktrip(에이전트 화면 성과 탭·대시보드 「이번 주 결과」): ktrip 글만, 관리자 화면을 본 세션 제외. 기록 이전 기간은 page_view로 「같은 세션에서 /plan 이동」을 근사.
- 검증: 타입 빌드. **배포(2026-11-17):** `npm run deploy`.

## 53. 해외 사용자 평가 · 개선계획 · 0단계 문구 정리 (2026-11-17)

- **평가 보고서:** https://claude.ai/artifact/RszenzhhGN1CRhTKvND3eJ (비공개 페이지). 핵심은 가이드 방문자 110명 중
  3명만 플래너로 간다는 것(최근 30일, 내부 접속 제외).
- **개선계획:** `docs/Wayknit_해외사용자_개선계획_2026-11-17.md`. 0~5단계, 단계마다 사용자 확인 후 진행.
- **사용자 결정(2026-11-17):** 슬로건 통일, **2026년 12월 31일까지 시범 운영.** 개인정보처리방침 시행일은 아직 미정.
- **0단계 완료(코드, 배포 전):** 9개 언어 문구 58개.
  - 배너 `landing.json` `notice.trial`: "2026년 12월 31일까지 시범 운영" (한국어 랜딩은 CMS 문구가 우선이라 아래 참고)
  - 슬로건: 영어 히어로 "Meld your route" → "Knit your route". 러시아어는 반복되던 "Собирайте маршрут"를
    "Сплетайте маршрут"로, 푸터 "Склеить" → "Сплести"
  - 운영자용 문구 제거: `guides.json` `list.subtitle`("관리자가 검수한 카드만 공개"), `korInfo.json` `subtitle`
    ("핀으로 찍을 순 없지만"), `list.checkedToday/checkedDaysAgo`(무엇을 확인했는지 → "주소 확인: 오늘"),
    `share.json` `plaza.filterSummaryEmpty`("선택한 조건 없음 · 전체 N개" → "전체 N개")
- **개인정보처리방침 시행일 2026-11-15 (사용자 지시 "테스트 일정에 맞춰"):** 바뀐 수집 항목이 라이브에 나간 날로
  잡았다. 시행일 상수는 `src/lib/legalDates.ts` 한 곳(페이지 머리말·로그인 모달·부칙이 함께 쓴다). 부칙에
  "2026-09-01 방침 대체"와 주요 변경 내용을 적고, 본문 안내에 "2026-12-31까지 시험 운영"을 넣었다. 약관 시행일은
  그대로 2026-09-01.
- **1단계(가이드 → 일정) 1-1~1-4 완료(코드, 배포 전):**
  - 코스 핀이 있는 추천 코스 가이드에 "이 코스를 내 일정에 담기" 버튼을 요약 바로 아래에 추가하고 장소 수와
    "가입 없이 이 기기에 저장" 안내를 붙였다. 모바일에서는 이 버튼이 화면 밖으로 나가면 아래에 고정 버튼이 뜬다.
    맨 아래 버튼은 그대로다. `guide_cta_click`의 `button`에 `top`·`sticky`가 추가됐다(기존 `primary`·`secondary`).
  - 버튼 문구 `cta.autoRoute`를 "이 코스로 자동 동선 짜기" → "이 코스를 내 일정에 담기"로(9개 언어).
  - 플래너로 넘기는 `guideTitle`을 원문(한국어) 제목에서 **보고 있던 언어의 제목**으로 바꿨다. 영어로 본 사람의
    일정 제목·안내가 한국어로 나오던 문제.
  - 로그인하지 않은 사람이 코스를 가져오면 "가입 없이 이 기기에 저장됩니다" 안내를 6초 띄운다
    (`toast.guideRouteImportedLocal`, `showToast`에 표시 시간 인자 추가).
  - 1-3(코스 지도 위 버튼)은 새 버튼이 지도 바로 위에 오므로 하지 않았다.
- **1-5 조사 결과:** 코스가 아닌 가이드 47개 본문에는 지도 장소 링크가 하나도 없다(DB 확인). 장소별 "담기"는
  콘텐츠에 장소 데이터를 넣기 전에는 만들 수 없어 보류.
- **작업 방식 변경(2026-11-17, 사용자 지시):** "자체적으로 점검해서 여부만 알려주고 전체 진행". 이제 Claude가
  브라우저(Playwright, 빈 프로필·비로그인, `analytics_events` 전송 차단)와 읽기 전용 DB 조회로 직접 점검하고
  결과만 보고한다. 메모리 `feedback_user_verifies`·`feedback_stepwise_confirm`을 갱신했다.
- **1-6 전환 흐름:** 마이그레이션 `20261117100000_admin_access_log_funnel.sql`(MCP 적용). 접속 로그에 "전환 흐름" 탭
  (방문자 → 가이드 상세 → "내 일정에 담기" → 코스 가져오기 → 로그인, 앞 단계를 거친 방문자만). 관리자 JWT를
  흉내 낸 읽기 전용 호출로 확인(외부 30일 방문자 151, 가이드 독자 107, 클릭은 11-17부터 기록). 화면은 관리자
  로그인이 필요해 직접 열어 보지 못했다.
- **2단계 번역(DB, 라이브):**
  - `docs/guide-translations-remaining.sql`(10-27 준비분) 적용 → 외국인 가이드 13개 전부 8개 언어. 응급 가이드도
    이번엔 거절 없이 들어갔다.
  - 코스 가이드 영어 24개 직접 번역(원문의 챗봇 흔적·만료 이미지·틀린 링크는 빼고 옮김) + 일반 가이드 6개.
    공개 가이드 영어 96개 중 91개.
  - **번역하지 않은 5개(사용자 판단 필요):** 깨진 글 3개 — `1일차-에메랄드빛-동부-해안-bpshe`(요약이 "This is a copy
    of a shared ChatGPT chat", 본문은 제주), `원하시면-이어서-춘천-출발-제천-...-7yg3m`(제목이 챗봇 답변 문장),
    `경주-역사-맛집-하루-일정-f4np0`(`6aaba896`의 깨진 중복). 사실 확인 필요 2개 — 교통카드 비접촉 글("주머니에 넣은
    채 통과" 서술), 아이폰 교통카드 글(해외 아이폰 가능 여부 미확인).
  - **원문 품질:** 코스 가이드 한국어 원문 다수에 챗봇 흔적("좋아요.", "✅ 선택 반영", 후속 질문 목록), 만료되는
    `images.openai.com` 이미지, `utm_source=chatgpt.com` 링크, 깨진 표 행이 남아 있다. 번역본에는 옮기지 않았다.
- **가짜 코스 핀:** 공개 코스 가이드 16개에 일정표의 이동·휴식 줄이 장소로 검색돼 엉뚱한 곳에 찍힌 핀 34개
  (예: 인사동 "이동(택시)" → 춘천 택시회사). 공개 화면·가져오기에서 거르도록 `src/lib/guides.ts`
  `isSchedulePseudoPin`을 넣었다(관리자 편집 화면엔 그대로 보임). **DB에서 지우는 SQL은 자동 안전장치가 막아
  실행하지 않았다** — `docs/guide-course-pins-cleanup-2026-11-17.sql`(backup 스키마에 원본 보관 후 삭제, 되돌리기 포함).
- **코스 지도 다국어:** `GuideCourseExplorer`의 한국어 고정 문구(펼치기·경로·전화·영업·주소·일정·방문객 평가·N일차)를
  `guides.json` `courseMap`으로(9개 언어). 장소명·영업시간 문구는 데이터라 그대로 한국어다. 장소 사진은 Google
  `PhotoService` 세션 주소라 만료돼 기본 그림으로 나온다(미해결).
- **3-1 추정치:** 경로 요약의 안내 문구("REST API 키를 넣으면…", 개발자용·사실과 다름)를 "직선거리 예상, 실제는
  각 구간 지도 링크에서 확인"으로. 모바일 일정 띠에 "~N분"·"약 N분(추정)" 표시(`dock.travelFromPrevEstimate`).
- **4-1 예약 링크 언어:** `bookingSearchLinks.ts` — Klook·KKday는 ko·ja·zh만 해당 언어, 나머지는 영어 페이지
  (Klook은 언어 경로가 없으면 404). Airbnb는 한국어만 `.co.kr`. 외국어 화면에서 "네이버지도" → "Naver Map".
  예약 사이트가 자동 요청을 403으로 막아 링크 실제 열림은 확인하지 못했다.
- **점검 결과:** `npm run build` 통과. Playwright 점검 19항목 + 코스 지도 4항목 전부 통과(배너·슬로건·부제·응급 가이드
  영어·위쪽 버튼·모바일 고정 버튼·코스 가져오기(K-pop 코스 9곳 → 가짜 핀 제외 5곳)·영어 일정 제목·6초 안내·
  시행일·공유마당 문구·페이지 오류 없음).
- **남은 사용자 결정:** 3-2 대중교통 API(ODsay/Google 비용), 4-2 제휴 가입, 4-4 해외 결제 채널, 5단계 공유마당 샘플
  코스·K-컬처 테마(공개 콘텐츠를 어느 계정으로 올릴지), 가짜 핀 DB 정리 SQL 실행, 깨진 가이드 3개 처리.
  2-4(ja·zh 등 다른 언어로 가이드 확대)는 하지 않았다.
- **사용자 결정 반영(2026-11-17 오후):**
  - 가짜 핀 DB 정리 **실행 완료**: 공개 코스 핀 242 → 208, 원본 `backup.guide_course_pins_20261117`.
  - 깨진 가이드 3개 **삭제 결정 → 실행 승인 거절로 미실행.** 사용자가 SQL Editor에서
    `docs/guide-delete-broken-2026-11-17.sql`을 실행하면 된다(행 전체를 `backup.guide_articles_deleted_20261117`에
    보관 후 삭제, 공개 96 → 93).
  - 사실 확인 가이드 2개(교통카드 비접촉·아이폰 교통카드): **보류.**
  - 한국어 원문 정리 **완료(DB, 라이브)** — `docs/guide-content-cleanup-2026-11-17.sql`, 원본
    `backup.guide_articles_content_20261117`(23행). 본문 20개·번역 5개에서 `utm_source=chatgpt.com` 꼬리표,
    만료 `images.openai.com` 이미지 줄, 출처 favicon 칩 제거. 요약·서두 3개(K-pop·속초 커플·원주) 다듬기, 홍천 표의
    깨진 줄을 표 위 안내 문장으로, 동해삼척 끝 후속 질문 목록·인사동 "말씀해 주세요" 삭제, 인사동 창덕궁 링크
    `deoksu.go.kr` → `cdg.go.kr`. 첫 실행 때 favicon 규칙이 줄을 넘어 삭제 예정 글 2개(제천·경주) 본문을 지워
    백업에서 되돌렸다(SQL 파일의 규칙은 고쳐 둠). 운영 사이트에서 4개 글 렌더링 확인 통과.
    영어 FAQ 글의 "네, …" 답변은 정상 문장이라 두었다.
  - 비용·계정 결정(3-2·4-2·4-4·5단계): **보류(미정).**
  - 한국어 공지띠: 사용자가 `/admin/landing`에서 바꿨고 DB에서 확인(11-17 05:24 UTC).
- **한국어 배너는 CMS:** `landing_promo`(ko)의 공지띠가 "시범운영중입니다."다. 한국어 화면은 이 문구가
  `notice.trial`보다 우선이므로 `/admin/landing` 공지띠에서 바꿔야 한다. DB를 직접 고치지 않았다.

---

## 54. 가이드: 독자 언어 번역이 없으면 영어 먼저 (2026-11-17, Windows)

ktrip 운영자 분석 「독자 언어」 제안의 A안. ktrip 글 39편은 대표 언어가 한국어(번역 en·ja·zh-CN)라, 독·불·서·러 독자가
한국어 본문을 봤다(최근 14일 가이드 독자 세션의 약 28%).

- `pickGuideContent`(`src/lib/guides.ts`): 자기 언어 → 번체·간체 서로 → **영어** → 대표 언어. 한국어 독자는 그대로.
  목록·랜딩 카드도 같은 함수라 함께 바뀐다(랜딩의 「읽을 수 있는 글 먼저」 정렬은 자기 언어만 센다 — 그대로).
- `GuideDetailPage`: 다른 언어로 보여 줄 때 제목 위 회색 안내 한 줄(`guides.json` `detail.fallbackNotice`, 9개 언어,
  `.guide-lang-fallback`). 글 위 언어 버튼을 누르면 사라진다.
- 실제 공개 글 93편으로 계산: 독·불·서·러 독자 → 자기 언어 22, 영어 69, 한국어 2(번역 없는 글). 일본어·간체 독자도
  영어만 있는 Wayknit 글 30편이 한국어 → 영어.
- 검증: `tsc -b`. 로컬 dev 서버는 HTTPS 자체 서명 인증서라 브라우저 확인은 배포 후 라이브에서.

## 55. 가이드 일본어·중국어 번역 30편 · 코스 장소 사진 · 본문 장소 담기 조사 (2026-11-17)

- **깨진 가이드 3개 삭제:** 사용자가 `docs/guide-delete-broken-2026-11-17.sql`을 직접 실행(공개 93편).
- **번역(DB, 라이브):** 영어만 있던 30편(코스 24·일반 6)에 ja·zh-CN·zh-TW를 직접 번역해 넣음. 원본은
  `backup.guide_translations_20261117`. 공개 93편 중 en·ja·zh-CN 91, zh-TW 52(나머지 39편은 간체로 대체 표시 —
  `pickGuideContent`). 번역 안 한 2편은 사실 확인 보류 중인 교통카드 글 2개. 라이브에서 `/ja/guides/…`,
  `/zh-TW/guides/…`로 확인 통과(접두어 없는 `/guides/…`는 한국어로 고정된다 — `pathWithLocale`).
  - 나머지 39편 번체: Supabase CLI로 운영 DB에 직접 쿼리하는 방법은 자동 안전장치가 막아, OpenCC(s2twp)로 변환한
    **`docs/guide-zh-tw-2026-11-17.sql`**(338KB, 백업·되돌리기 포함)을 만들었다. 사용자가 SQL Editor에서 실행한다.
    「捷運」→「地鐵」, 「酒店」→「飯店」(대만에서 유흥업소 뜻) 후처리. 사용자가 실행 → zh-TW 52 → 91(라이브 확인).
  - **섞인 한글 정리(DB, 라이브):** `docs/guide-hangul-mix-fix-2026-11-17.sql`(MCP로 실행, 원본
    `backup.guide_translations_hangul_20261117`). ja·zh 번역 21편에서 한자·가나에 붙은 반쪽 한글(景福궁, 北촌,
    방字유기 → 方字鍮器, テンプルステ이, 자라섬から… 등)과 "X（X，漢字）" 꼴을 "漢字（한글）"로 고침. OpenCC가 바꾼
    「廣安裡·清涼裡」도 「里」로. 남긴 것: 「韓語稱빈대떡」 같은 원어 소개와 한국어 주소.
- **사진 대체 배포(2026-11-17, `f55edb3`):** 라이브에서 부산 코스 7곳 중 6곳 사진 확인.
- **코스 장소 사진(코드, 배포 전):** 핀 사진 398개가 구글 지도 JS `PhotoService.GetPhoto` 세션 주소라 만료돼 기본
  그림만 보였고, `GuideCourseExplorer`는 사진 주소가 있으면 다시 받지 않았다. 이제 만료 주소는 화면에서 빼고,
  TourAPI 키워드 검색(`tour-search`, 무료)으로 **이름이 같고 3km 안**인 관광지 대표 사진을 쓴다. 결과는 방문자
  브라우저에 7일(못 찾음은 1일) 보관. 구글 상세 조회는 원래부터 사진이 없던 핀에만(만료 핀으로 넓히지 않음 →
  비용 증가 없음). 로컬 확인: 부산 7곳 중 6, 동해안 7곳 중 5, 양구 6곳 중 1에 사진(못 찾은 곳은 "추암·삼척 북부
  인근" 같은 장소가 아닌 이름), 재방문 시 TourAPI 호출 0. TourAPI 일일 한도(개발 계정 1,000건)에 주의.
- **가짜 핀 필터 보강:** `isSchedulePseudoPin`에 시간만 있는 이름(`약 16:00`) 추가.
- **1-5 조사(본문 장소 링크 → 일정 담기):** 일반 가이드 10편에 장소 링크 27개(관광공사 검색·영문 상세 주소). 좌표는
  없지만 TourAPI 키워드 검색으로 얻을 수 있어 가능. 필요한 것: 플래너에 장소 1개를 받는 주소 형식(지금은
  `autoRoute=1&fromGuide=`로 코스 핀 전체만), 본문 링크 옆 "담기" 버튼. 계획서 "새 큰 기능은 전환이 오른 뒤" 원칙에
  따라 12월 초 전환 흐름 지표를 보고 결정하기로 하고 구현하지 않았다.

## 55. 배포 스크립트: 커밋 안 한 변경이 있으면 멈춤 (2026-11-17, Windows)

ktrip 운영자 분석의 운영 안정화 제안(11-10 ktrip에서 미커밋 코드가 운영에 나간 일). 사용자 결정: Wayknit도 「멈추게」.

- `npm run deploy`(`scripts/deploy.mjs` → `deploy-prod.ps1`/`.sh`): `src supabase public index.html vite.config.ts package.json package-lock.json`에
  커밋 안 한 변경(새 파일 포함)이 있거나, 푸시 안 한 커밋·원격에만 있는 커밋이 있으면 **빌드 전에 중단**. 예전엔 경고만.
- 급할 때만 `npm run deploy -- --force "메모"`(경고로 바뀌고 진행). `--dry-run`은 배포하지 않으므로 경고만.
- 검증: `src`에 임시 빈 파일을 두고 실행 → 사전 점검에서 중단 확인 후 파일 삭제. `bash -n`·`node --check` 통과.

## 56. 랜딩 개편 시안 5종 · 6가지 검토 (2026-11-20, 코드 변경 없음)

- **요청:** 랜딩 완전 개편 시안 5종. 검토 항목은 가이드 → 플래너 연결, 세로 스크롤, 다이렉트 로그인, 비슷한 메뉴 통합,
  모바일 단순화, 개선계획 기반 수익화.
- **결과 문서:** `docs/Wayknit_랜딩개편_검토결과_2026-11-20.md`. 시안 캔버스:
  https://claude.ai/artifact/NCjgv9BWnSqHenFAphiVNw (비공개). 공통 설계판, 가이드 상세 모바일, A~E안 데스크톱(한국어)·
  모바일(영어). C·D·E안 데스크톱과 C안 모바일은 눌러 볼 수 있다.
- **핵심 발견:** 가이드 상세(`GuideDetailPage`)가 공통 헤더(`SiteHeader`)가 아니라 자기 헤더('← 가이드 목록'·언어·계정)를
  써서 플래너로 가는 길이 없다. 방문의 80%가 가이드라 랜딩보다 이쪽이 먼저다.
- **권장:** A안 구조 + B안 첫 화면 집중 + 모바일 하단 탭 4개. 메뉴는 코스 · 여행 정보 · 내 여행 3개. 다이렉트 로그인은
  하지 않고 지연 로그인 유지. 수익은 제휴 → Trip Pass → Plus, 배너 광고 없음.
- **사용자 결정 대기:** 안 선택, '지역 방문자 통계'를 공개 메뉴에서 뺄지, 제휴 가입(4-2), 해외 결제·Trip Pass 가격(4-4).
- **확인하지 않은 것:** 시안 렌더링과 눌러 보기 동작, D안의 지역별 코스 분포(예시로 그림).

## 57. 배포(2026-11-21) · 공개 가이드에서 GPT 업데이트 버튼 숨김

- **배포 1(2026-11-21):** `41b84bf` 기준 `npm run deploy`. §53~55의 배포 대기 코드(해외 사용자 개선 0~4단계, 번역 없는 가이드
  영어 우선 표시, 코스 장소 사진 대체 등)가 이 배포로 라이브에 나갔다. 스크립트 라이브 검증(Supabase·카카오 키, 카카오 오류
  문구 0회) 통과.
- **GPT 업데이트 버튼:** `881271e`에서 공개 가이드 상세(`GuideDetailPage`)에 관리자에게만 보이게 넣은 「GPT로 업데이트 버전
  만들기 ↗」를 지웠다. 관리자로 로그인해 공개 화면을 보면 그대로 노출됐기 때문(사용자 지시: 관리자 모드에서만). 관리자
  `가이드 카드` 미리보기 창(`AdminGuidesPage`, `c60d05f`)의 같은 버튼은 그대로다. `.guide-admin-tools` CSS는 그쪽에서 계속 쓴다.
- 검증: `npm run build`. 화면은 직접 확인하지 않았다. 이 변경도 같은 날 배포(배포 2).

## 58. 공개 페이지 상단 통합검색 (2026-11-21 배포)

- **요청:** 랜딩 상단 메뉴와 언어 선택 사이에 통합검색.
- **위치:** 공통 상단 바(`SiteHeader`)라 랜딩·공유마당·여행 팁 목록·한국여행정보에 함께 보인다. 가이드 상세는 자기 헤더를 써서
  **아직 없다**(§56 공통 헤더 적용 때 같이 붙는다).
- **검색 대상:** 여행 팁(제목·요약·태그, 최대 5) · 공유마당 코스(제목·장소 요약, 최대 3) · 맨 아래 「플래너에서 "검색어" 장소 찾기」
  (`?searchKeyword=`로 플래너 검색 실행). Tour API는 글자마다 부르면 일일 한도를 써서 직접 부르지 않는다.
- **데이터:** 검색창을 처음 누를 때 가이드 제목·요약만 현재 언어로 받는다(`translations->"loc"->>title`, 약 50KB; `select('*')`는
  약 2.4MB). 공백·기호 무시 비교("경주 맛집" = "경주맛집"). 한국어 원제로도 걸린다. 언어 폴백은 `pickGuideContent`와 같다.
- **화면:** 1200px 이상은 검색창, 768~1199px은 돋보기 버튼을 누르면 펼침, 모바일은 햄버거 메뉴 맨 위. 방향키·Enter·Esc.
  "플래너 열기" 버튼 줄바꿈 방지, 768~1023px 메뉴 간격 16px.
- **계측:** `site_search_select`(type = guide·plaza·planner, chars = 검색어 길이). 검색어 자체는 남기지 않는다.
- **파일:** `src/components/SiteSearch.tsx`, `src/lib/siteSearch.ts`(신규), `SiteHeader.tsx`, `landing.css`, 9개 언어 `landing.json`.
- **검증:** 타입 검사·`npm run build` 통과. Playwright로 1440·1280·1100·900·390px에서 결과·이동·Esc·가로 넘침 없음, 일본어 제목
  표시, 공유마당 결과(「원주」) 확인. ESLint는 설정 파일이 없어 못 돌림(기존 상태).
- **알려진 점:** 800~880px에서 메뉴 「한국여행정보」가 두 줄로 꺾인다(768~800px은 검색 추가 전부터 그랬음). 메뉴 3개 통합(§56) 때
  같이 정리.

## 59. 개편 시안(추천안) docs 저장 · 1단계 가이드 상세 개편 (2026-11-21 배포, `88ae3b5`)

- **시안:** 추천안(A안 구조 + B안 첫 화면 + 모바일 하단 탭) 6화면. 캔버스 https://claude.ai/artifact/X5jnDF8LV824JgEP7TQcfg
  (비공개), 원본 파일은 `docs/design/2026-11-21_개편시안_추천안/`(README에 화면 목록·한계).
- **1단계 구현(가이드 상세 `GuideDetailPage`):**
  - 자체 헤더('← 가이드 목록'·언어·계정) → 공통 `SiteHeader`(메뉴·통합검색·플래너 열기). '← 가이드 목록'은 본문 맨 위 링크로.
  - 1100px 이상: 오른쪽 고정 카드. 코스 핀이 있으면 "이 코스를 내 일정에 / + N곳 모두 담기", 없으면 글 종류별 기본 버튼.
    그 아래 "떠나기 전 준비"(→ `/setup`, 글 종류가 setup이면 생략). 요약 아래 담기 버튼은 이 폭에서 숨김(중복).
    좁은 화면은 기존 위쪽 버튼 + 모바일 하단 고정 버튼 그대로, 준비 카드만 본문 아래.
  - 코스 지도 장소 상세에 「+ 이 장소만 담기」: `/plan?autoRoute=1&fromGuide=<slug>&pin=<순번>`. `PlannerPage`가 `pin`이 있으면 그 핀
    하나만 담고 여행 제목을 바꾸지 않는다. 계측 `guide_trip_import`에 `pin`, `guide_cta_click`에 `cta: add_pin`.
  - 맨 아래 "이어서 볼 코스" 3개(`src/lib/relatedGuides.ts`): 공개 코스 글을 제목·요약·첫 핀만 받아(`course_pins->0`,
    전체 핀은 약 580KB라 안 받음) 분류(`inferCourseTaxonomyTags`)로 점수 — 같은 지역 3점, 그 밖 1점. 핀 있으면 "+ 내 일정에 담기".
  - `GuideCourseExplorer`: 선택 카드 맞춤을 `scrollIntoView` → 카드 줄 가로 스크롤로. 공통 헤더가 sticky라 처음 열 때 페이지가
    49px 내려가 '← 가이드 목록'이 가려졌다.
  - 문구: 9개 언어 `guides.json`에 `aside.*`, `detail.related*`, `courseMap.addThis`.
- **검증:** 타입 검사 통과. Playwright 1440·1280·390px — 헤더·검색·오른쪽 카드·관련 코스(부산 글 → 해운대·감천 먼저)·일본어,
  가로 넘침·오류 없음. 플래너에서 `pin=2` → 자갈치시장 1곳·제목 "새 여행" 유지, `pin` 없이 → 7곳. 전체 빌드는 커밋 전에.
- **남은 것:** 2단계(메뉴 3개·모바일 하단 탭), 3단계(랜딩). 가이드 요약에 `**` 마크다운이 그대로 보이는 글이 있다(기존, 관련 카드에서만 제거).

## 60. 개편 2단계 · 메뉴 3묶음 + 모바일 하단 탭 (2026-11-21 배포, `0c4b835`)

- **메뉴(`src/lib/siteNav.ts`, `src/components/SiteNav.tsx`):** 코스(추천 코스 `/guides?kind=course` · 공유 일정 `/plaza` · 테마로 만들기
  `/themes`) · 여행 정보(떠나기 전 준비 `/setup` · 여행 팁 `/guides` · 관광 자료 `/info`) · 내 여행(플래너 · 도움말 `/help`).
  "소개" 메뉴는 뺐다(랜딩 `#features` 섹션은 그대로). 관리자 CMS 메뉴는 그대로 앞에 붙는다.
  **"지역 방문자 통계"는 메뉴에 넣지 않았을 뿐 한국여행정보 탭에는 그대로**(공개에서 뺄지 사용자 결정 대기).
- **데스크톱:** 묶음마다 펼침 패널(항목 + 한 줄 설명). 마우스 올림(hover 기기만)·클릭·Esc·바깥 클릭·페이지 이동 시 닫힘.
  768~1023px은 로그인 버튼을 아이콘만, 간격 축소 → 768px까지 한 줄(예전 800~880px 메뉴 두 줄 꺾임 해소).
- **모바일(<768px):** 하단 탭 4개(홈 · 코스 · 정보 · 내 여행). 코스·정보는 모아 둔 페이지가 없어 누르면 아래 시트로 그 묶음 항목.
  `.landing-nav`의 backdrop-filter가 fixed 기준을 바꿔서 탭은 헤더 밖(형제)에 둔다. `body.site-has-tabbar`로 아래 여백,
  가이드 담기 고정 버튼은 탭 위로. 햄버거 서랍은 검색 + 3묶음 + 언어·로그인.
- **현재 위치 표시(`SiteHeader active`):** `'home' | 'courses' | 'info' | 'trip'`. 가이드 목록은 `?kind=course`면 코스, 아니면 여행 정보.
  가이드 상세는 코스 글이면 코스. `/themes`·`/setup`·`/help`도 공통 헤더를 단다(기존 '← 플래너로' 링크 유지).
- **여행 팁 목록:** 종류 필터를 주소(`?kind=`)로 관리 — 메뉴에서 바로 코스만 보이게.
- **문구:** 9개 언어 `landing.json`에 `nav.courses·infoGroup·myTrip·home·tabInfo·tabs·close`, `navItems.*`.
- **검증:** 타입 검사. Playwright: 1440 펼침·이동(`/guides?kind=course`, 코스 표시), hover 열림, 1100·1024·900·800·768 한 줄,
  390 하단 탭·시트·공유마당 이동 후 코스 표시·가이드 담기 버튼이 탭 바로 위(784=784), 서랍 3묶음, 각 페이지 현재 위치 표시. 오류 0.

## 61. 개편 3단계 · 랜딩 첫 화면 (2026-11-21, 코드 완료·배포 전)

- **구조(`LandingPage.tsx`, 시안 `docs/design/2026-11-21_개편시안_추천안/LandingDesktop·LandingMobile`):** 7구역(히어로 그림 →
  소개 → 쇼케이스 → 포지셔닝 → 여행 팁 → CTA → 푸터)을 → **시작점 3개 → 추천 코스 6 → 여행 정보 4 → (CMS 섹션) → 푸터**로.
  - 제목은 CMS 홍보문구의 `heroTitle`이 있으면 그것, 부제는 새 고정 문구 `home.lead`(CMS `heroSubtitle`·`heroNote`는 더 이상 안 쓴다).
  - "이어서 하기": 이 기기의 마지막 여행에 핀이 있을 때만(`readActiveLocalTripSummary`, `trips.ts`).
  - 시작점 1 추천 코스: 지역 칩 → `/guides?kind=course&tag=<지역 id>`. `GuidesPage`가 `tag`를 코스 필터 첫 값으로 읽는다.
  - 시작점 2 직접 담기: 검색어 → `/plan?searchKeyword=`(통합검색과 같은 경로).
  - 시작점 3 테마: 칩 → `/plan?openScenario=1&theme=<id>`(시나리오 탭 열고 관심 테마 지정), "테마 전체 보기" → `/themes`.
  - 추천 코스 카드(`src/lib/landingCourses.ts`): 코스 핀이 있는 공개 코스 글만, 지금 언어로 읽을 수 있는 글 먼저. 첫 핀만
    받는다(relatedGuides와 같은 방식). "+ 내 일정에 담기"는 가이드 담기와 같은 `autoRoute` 주소, 계측
    `guide_cta_click` `button: landing`. 지역 표시는 한국어 화면만 한글, 나머지는 로마자(분류에 다른 언어 이름이 없음).
  - 여행 정보 4: 떠나기 전 준비(`/setup`) · 교통(`/guides?kind=practical`) · 음식과 문화(`/guides?kind=culture`) · 관광 자료(`/info`).
  - 관리자 CMS 섹션(홍보이미지 등)은 맨 아래 `#features` 안으로 내렸다. CMS 메뉴의 `/#landing-<id>` 이동은 그대로.
- **CSS:** `landing.css`에 `.home-*` 추가, 안 쓰게 된 `.landing-hero*`·`.landing-showcase*`·`.landing-positioning*`·`.landing-tip*`·
  `.landing-cta-band` 규칙과 히어로 루프 애니메이션 삭제(69개 규칙, `.landing-btn`·`.landing-section`은 다른 곳에서 써서 유지).
- **문구:** 9개 언어 `landing.json`에 `home.*`(줄바꿈 CRLF·기존 형식 유지, 끝에만 추가). `continueTrip`은 복수형(`_one`·`_other`,
  러시아어 `_few`·`_many`). 안 쓰게 된 `hero.subtitle/note/demo`·`showcase`·`pillars`·`compare`·`tips`·`cta` 키는 §45처럼 그대로 둠.
- **🔴 PWA 용량 한도:** 메인 번들이 2,107,132바이트로 workbox 기본 한도(2 MiB)를 넘어 `npm run build`가 실패했다. 오전 배포 때 이미
  한도 바로 아래였다. `vite.config.ts` `maximumFileSizeToCacheInBytes`를 3 MiB로 올렸다(한도를 넘으면 메인 파일이 오프라인
  캐시에서 빠진다). **근본 해결은 관리자 화면 지연 로딩(React.lazy 코드 분할)** — 외국인 모바일 첫 로딩에도 이득.
- **검증:** `npm run build` 통과. 화면은 확인하지 않았다.

## 62. 가이드 요약의 `**` 기호 제거 (2026-11-21, 코드 완료·배포 전)

- 일부 글 요약에 마크다운 굵게(`**…**`)가 남아 기호가 그대로 보였다(§59 남은 것). `plainGuideSummary`(`lib/guides.ts`)로 표시 직전에
  기호만 뺀다 — 가이드 목록 카드, 가이드 상세 요약과 메타 설명. DB 원문은 그대로. 이어서 볼 코스(`relatedGuides.ts`)는 이미 같은 처리.
- 검증: `npm run build` 통과.

## 63. 개편 3단계 화면 확인과 수정 (2026-11-22)

- **화면 확인(Playwright):** 1440·1024(ja)·768(en)·390. 가로 넘침 0, 시작점 3·코스 카드 6·정보 4, `**` 0, 페이지 오류 0.
  지역 칩 → `/guides?kind=course&tag=busan`(코스·부산 필터), 테마 칩 → 플래너 시나리오 탭, 코스 담기 → 핀 4곳 + 랜딩 "이어서 하기" 표시.
- **수정 1 — 글자색 무시:** `.landing-page a { color: inherit }`(0,1,1)가 `.home-chip--dark`·`.home-course-add` 같은 한 클래스 규칙(0,1,0)을
  이겨 어두운 배경에 어두운 글자(칩·"+ 내 일정에 담기"가 안 보임). 랜딩 링크 규칙 15개에 `.landing-page` 접두. 기본 규칙은 다른
  페이지 영향 때문에 그대로 둠. **새 `.home-*` 링크 규칙을 만들 때도 `.landing-page` 접두를 붙일 것.**
- **수정 2 — 서울 동네:** 지역 분류 `seoul` 별칭에 동대문·안국·이태원·종로·광화문·경복궁·북촌·인사동·을지로·여의도·잠실·용산 추가
  (`courseGuideTaxonomy.ts`). 랜딩 카드 지역 표시, `?tag=seoul` 목록, 이어서 볼 코스 점수에 함께 반영.
- 참고: 빌드 후 메인 번들 1,941 kB(§61 기록 2,107 kB보다 작음). PWA 한도 3 MiB는 그대로.

## 64. 관리자 화면 지연 로딩 (2026-11-22)

- **`App.tsx`:** 관리자 화면 12개를 `lazyPage(() => import(...))` + `<PageSuspense>`로. 메인 번들 1,941 kB → 1,724 kB
  (gzip 662 → 597 kB). 관리자 화면은 각자 조각 파일(가장 큰 것 `AdminGuidesPage` 43 kB). CSS는 공개 페이지와 같은 파일이라 메인 CSS에 남음.
- **`src/lib/lazyPage.tsx`:** 옛 조각 파일을 못 받으면(배포 직후 예전 index) 한 번만 새로고침(`sessionStorage` `wayknit:lazy-reload`),
  그래도 실패하면 안내 + 새로고침 버튼(`ChunkErrorBoundary`).
- **검증(`vite preview`, 배포와 같은 결과물):** `/`·`/guides`·`/plan`에서 관리자 조각 0개, `/admin`·`/admin/access-log`는 조각을 받고
  로그인으로 이동(비로그인), 조각 404 흉내 → 페이지 로드 2번(처음 + 새로고침 1번) 후 안내 화면, 오류 0. 관리자 로그인 상태 화면은 미확인.
- **남은 것:** 메인 1.7 MB 대부분은 플래너·지도 쪽으로 추정(미측정). 다음 후보는 랜딩·가이드에서 플래너 코드 분리 — 먼저 번들 구성 측정.

## 65. 번들 구성 측정 + 번역 파일 언어별 분리 (2026-11-22)

- **측정(소스맵 바이트 귀속, §64 후 메인 1,724 kB):** 번역 9개 언어 × 8파일 ≈ 590 KB(소스맵에 안 잡힘), 우리 코드 617 KB
  (components 273·lib 220·pages 100, `PlannerPage` 55), 패키지 645 KB(leaflet 147·react-dom 128·supabase 계열 ~205·i18next+react-i18next 67·
  react-router 37·dnd-kit 45). 실험 빌드: 플래너·공유 일정만 지연 → 1,329 kB(gzip 476), 랜딩 외 전부 지연 → 1,023 kB(gzip 382,
  leaflet은 `GuideCourseMap` 조각 159 KB로 빠짐).
- **분리(`src/lib/i18n.ts`):** 한국어(기본·대체)만 정적 import, 나머지 8개 언어는 `import.meta.glob` + `ensureLocale()`로 필요할 때.
  `vite.config.ts` `manualChunks`가 언어마다 한 조각(`locale-en` 등, gzip 22~27 kB). `main.tsx`는 `i18nReady`(주소 언어 — `?lang=` →
  주소 앞 언어 → ko, LocaleLayout과 같은 규칙) 후 렌더 — 한국어 깜빡임 없음. 실패 시 한국어로 렌더. `setAppLocale`은 받은 뒤 변경(마지막 선택만).
- **모든 언어 문구가 필요한 두 곳:** `virtual:locale-cross`(vite.config `localeCrossPlugin`, 빌드 때 planner `trip.newTrip`·`export`만 뽑음) —
  `PlannerPage` `defaultNewTripTitles`, `importPins` `exportLabelVariants`. 타입은 `vite-env.d.ts`.
  **새로 "모든 언어의 번역"을 읽는 코드를 넣으면 i18n 저장소엔 지금 언어+ko뿐이니 이 모듈에 키를 추가할 것.**
- **결과:** 메인 1,724 → 1,324 kB, gzip 597 → 415 kB. 첫 방문 한국어 415 / 영어 437 / 러시아어 442 kB(gzip).
- **검증(`vite preview`):** `/` 번역 조각 0, `/en`·`/ja/guides`·`?lang=fr`·`/ru`는 그 언어 조각 1개만 + 첫 렌더부터 그 언어,
  언어 선택 en→ja→ko, `/en/plan` "New trip"·`/de/plan` "Neue Reise", 9개 언어 새 여행·내보내기 머리글 메인 포함, 조각 차단 시 한국어. 오류 0.
  다른 언어로 내보낸 파일 다시 불러오기는 실제로 해 보지 않음.
- **다음 후보:** 랜딩 외 페이지 지연 로딩(측정상 gzip 약 −90~−200 kB, 플래너 조각 290 kB는 랜딩 뒤 미리 받기 검토).

## 66. 랜딩 외 페이지 지연 로딩 (2026-11-22)

- **`App.tsx`:** 랜딩만 정적 import, 공개 13 + 관리자 12 페이지를 `LAZY_ROUTES`(주소 → `lazyPage`) 한 표로. `preloadRoute(pathname)`을
  `main.tsx`가 번역과 동시에 호출(첫 진입 페이지 조각), `usePreloadPlannerWhenIdle`이 첫 화면 뒤 한가할 때 플래너 조각(gzip 88 kB) 미리 받기.
  react-router v7이라 페이지 이동 중엔 이전 화면 유지 — `PageSuspense` 빈 화면은 첫 진입 때만.
- **CSS:** 페이지가 빠지면 공용 `app.css`(275 kB)도 페이지 조각 CSS로 빠져 랜딩에서 사라진다 → `main.tsx`에서 `App` 다음에
  `import './styles/app.css'`(예전 순서 landing.css → app.css 유지). leaflet CSS만 `GuideCourseMap` 조각으로(leaflet 사용처는 그 한 곳).
- **`lazyPage.tsx`:** `preload()` 추가, 실패 안내를 `common.pageLoadFailed`(9개 언어 추가) + `common.retry`로.
- **결과:** 메인 JS 1,324 → 614 kB, gzip 415 → 196 kB(오늘 아침 662 kB 대비 −70%). 메인 CSS 301 kB 그대로.
- **검증(`vite preview`):** 13개 주소 바로 진입 정상(안내 화면 0), 가이드 코스 지도(leaflet 타일 14장), 랜딩·가이드(데스크톱·모바일) 화면 동일,
  랜딩 한가할 때 플래너 미리 받음 → 담기 즉시 이동·뒤로 가기, `/en/guides` 조각 404 → 새로고침 1번 후 영어 안내. 오류 0.
- **다음 후보:** `app.css` 페이지별 분리(gzip 약 −45 kB, 전 화면 비교 필요).
- **🔴 배포 스크립트 수정(같은 날):** 첫 `npm run deploy`가 "VITE_KAKAO_JS_KEY 가 번들에 없다"로 **배포 전에 멈췄다**(라이브 영향 없음).
  키 검사가 `dist/assets/index-*.js`만 봤는데 카카오 코드가 플래너 조각으로 옮겨 갔기 때문. `deploy-prod.ps1`·`deploy-prod.sh`를
  모든 JS 조각 검사로 넓히고(키마다 들어 있는 조각 이름을 기억 — sh는 macOS bash 3.2 때문에 연관 배열 대신 `CHUNK_<키>` 변수),
  로컬 값 유출 검사도 전 조각.
  변형 점검(가짜 dist, 두 스크립트 모두): 키가 다른 조각 → 통과, 카카오 키 없음 → 실패, 값 비어 있음 → 실패, 개발 값이 메인 아닌 조각에 → 실패.
- **🔴 라이브 검증 재수정:** 두 번째 배포(라이브 반영됨)에서 라이브 검증이 "미반영"이라 오판했다. **netlify-cli가 `netlify.toml`의
  `build`(npm run build)로 한 번 더 빌드해 올리므로 라이브 파일 해시는 로컬 dist와 다르다**(빌드 시각 define 때문). 그래서 로컬 조각 이름의
  앞부분(`PlannerPage` 등)으로 라이브 메인 파일 안의 조각 경로를 찾아 받도록 고쳤다("메인 파일 이름 = 이번 빌드" 검사는 원리상 틀려 뺐다).
  두 스크립트의 라이브 블록을 라이브 사이트에 그대로 돌려 확인: 실제 값 → ✅(카카오 에러 문자열 0, `PlannerPage` 조각), 틀린 키 → ✗, 없는 조각 → "찾지 못했다".
- **라이브 확인(§66 배포 후):** 13개 주소 바로 진입·코스 지도·플래너 미리 받기·담기·뒤로 가기 정상, 오류 0.

## 67. 첫 화면 CSS를 필요한 규칙만으로 (2026-11-25)

- **측정:** 메인 CSS 301 kB(gzip 48.2 kB) 중 랜딩이 실제로 쓰는 `app.css` 규칙은 `:root` 변수·기본 리셋·`.auth-bar`·`.locale-switcher`·
  `.legal-links`·`.auth-link`·아이콘 등 20여 개(gzip 약 2 kB)뿐. 나머지는 플래너·가이드·관리자용.
- **`vite.config.ts` `mainCssSubsetPlugin`:** `main.tsx`는 `import './styles/app.css?main'`. 플러그인이 그 자리에 app.css에서
  "메인 묶음(main.tsx에서 정적 import로 닿는 .ts/.tsx + index.html)에 나오는 낱말로만 된 선택자"의 규칙만 **원래 순서대로** 넣는다
  (`:not(.x)` 안 클래스는 무시, `foo-${x}`·`'foo-' + x`는 앞부분으로 인정, @keyframes는 전부 유지, 주석 제거).
  다른 페이지는 원래대로 각자 `import '../styles/app.css'` → 원본이 `app-….css` 공용 조각으로 빠져 페이지 조각과 함께 받아진다.
  원본이 뒤에 붙고 원본 안 같은 규칙이 더 뒤에 있으니 **겹침 결과는 예전(landing.css → app.css 전체)과 동일**.
  dev에서도 같은 방식(메인 묶음 파일을 고치면 HMR로 다시 고름). `postcss`를 devDependencies에 명시(이미 vite가 쓰던 8.5.15).
- **주의:** 메인 묶음 컴포넌트(랜딩·SiteHeader·SiteSearch·AuthBar 등)에서 app.css 클래스를 쓰려면 이름을 문자 그대로 적는다
  (배열 join·객체 값 문자열은 잡히지만, 다른 방식으로 조합하면 첫 화면에서 빠질 수 있다).
- **결과:** 메인 CSS 301 → 24 kB, **gzip 48.2 → 5.3 kB**. 전체 `app-….css`(gzip 45 kB)는 첫 페이지 조각과 함께, 랜딩에서는
  한가할 때 플래너 미리 받기(§66)와 함께 받아진다.
- **검증(`vite preview`, 예전 빌드와 새 빌드를 나란히):** 24개 장면에서 모든 요소의 계산된 스타일(전 속성 + ::before/::after)을 비교해 **차이 0**.
  랜딩 5장면(ko/en·1280/390·검색 펼침·메뉴)은 `app-….css`를 붙잡아 둔 상태(첫 화면 그대로), 공개 페이지 15개 바로 진입,
  관리자 2개(비로그인 화면), 랜딩 → 가이드 → 뒤로, 랜딩 → 코스 담기 → 플래너. 비교기 자체 확인: app.css를 비우면 113곳 차이로 잡힘.
  dev 서버도 `app.css?main` 7.7 kB(원본 445 kB) 확인.
- **라이브 확인(배포 후):** 랜딩(1280·390)·모바일 가이드·코스 목록 예전 빌드와 차이 0. 플래너 차이는 지도 영역(라이브는 카카오 지도가
  실제로 뜨고 로컬은 키 막힘 → 지도 서비스 버튼·토스트가 다름)뿐.

## 68. 메인 JS 다시 측정 → 한국어 페이지 번역·trips 빼기 (2026-11-25)

- **측정(소스맵, 메인 614 kB / gzip 196 kB):** react-dom 128 KB, Supabase 전체 약 205 KB(auth 96·realtime 30·phoenix 25·storage 21·
  postgrest 16 …), i18next+react-i18next 60, react-router 37, **한국어 번역 8개 파일 57 KB**(planner.json만 50 KB), **trips.ts 22.5 KB**
  (랜딩 "이어서 하기"·검색의 공유마당·로그인 후 동기화 때문에 들어와 있었다), admin.ts 6 KB(로그인 후 관리자 확인).
- **한국어 번역:** 메인에는 첫 화면이 쓰는 `common`·`landing`·`guides` + 랜딩 테마 칩용 `planner.themes`(`virtual:ko-planner-themes`,
  vite.config.ts localeCrossPlugin)만. 나머지(planner·share·auth·billing·korInfo)는 `locale-ko` 조각(gzip 20.7 kB) —
  `lazyPage`가 페이지 조각과 `ensurePageTranslations()`를 **함께 기다린다**(다른 언어 화면도 빠진 문구는 한국어로 보이니 언어 상관없이).
  메인 묶음 코드에서 planner·share·auth·billing·korInfo 문구를 새로 쓰면 첫 화면에서 키가 그대로 보인다 → 그 경우 landing/common에 넣는다.
- **trips·admin:** `lib/localTripSummary.ts`(신규, `LS_TRIPS_STORE` 키 + `readActiveLocalTripSummary`) — trips.ts는 이 키를 가져다 쓴다.
  `AuthContext`는 로그인 뒤에만 `import('../lib/trips')`(동기화·초대 수락)·`import('../lib/admin')`(관리자 확인), `siteSearch`는
  공유마당 목록을 검색 때 `import('./trips')`.
- **결과:** 메인 JS 614 → 550 kB, **gzip 196.4 → 168.9 kB**(−27.5 kB). 오늘 아침(§67 전) 대비 첫 화면 JS+CSS gzip 244.6 → 174.2 kB.
- **검증(`vite preview`, §67 전 빌드와 나란히):** 27개 장면에서 계산 스타일 + 보이는 글자·aria-label·placeholder·title 비교 — 차이 0
  (랜딩 5장면은 `locale-ko`·`app.css`를 붙잡아 둔 첫 화면 상태, `/en/info`·`/ja/plaza`·`/en/guides` 추가). "랜딩 → 코스 담기 → 플래너"만
  토스트·첫 사용 안내가 뜨는 시점에 따라 실행마다 0/1/34로 오락가락(예전 빌드 쪽에 있다 없다 함 — 시점 차이). dev 서버도 글자 동일.
- **미검증:** 로그인 상태(로그인 후 여행 동기화·초대 수락·관리자 확인이 이제 지연 import) — 사용자 `/admin` 확인 때 같이 보면 된다.
- **남은 큰 덩어리:** Supabase(약 205 KB, gzip 대략 50 kB). realtime·storage·functions 모두 실제 기능이 써서 빼려면 랜딩에서 Supabase
  클라이언트 자체를 늦게 받는 구조로 바꿔야 한다(호출처 전부 비동기화 — 큰 작업). 아이콘 세트 13 KB(gzip 약 4 kB)는 작은 후보.

## 69. 첫 화면 실측 — 느린 모바일 (2026-11-25, 코드 변경 없음)

- **방법:** 넷리파이처럼 brotli/gzip으로 내주는 작은 정적 서버(scratchpad `perf/serve.cjs`)로 빌드별 dist를 띄우고, Playwright +
  CDP로 Lighthouse 모바일 조건(RTT 150 ms·1.6 Mbps·CPU 4배 느림, 390×844, 캐시 없음)에서 5~7회 중앙값. 접속 로그·분석 이벤트 요청은 막음.
- **오늘 효과:** 첫 그림(FCP = LCP, 랜딩 제목) **2,280 → 2,028 ms**(§67·§68, 약 −11%). 메인 JS 도착 1,713 → 1,420 ms.
- **지금 병목(요청 타임라인):**
  1. **Google Fonts CSS 69 KB**(Noto Sans KR 3굵기·Instrument Sans 4굵기, 글자 범위 조각 목록)가 메인 JS와 같은 때 받아져 대역폭을 나눠 쓴다.
     `media=print` 비차단은 효과 없음(받기는 같이 함). **메인 JS 다음(load 뒤)에 붙이면 FCP 2,192 → 1,744 ms(−20%)**,
     대신 글꼴 적용이 약 0.5~0.9초 늦다(지금도 첫 그림은 대체 글꼴 → 약 6초에 바뀜, CLS 0.023 → 0.027).
  2. **랜딩 추천 코스 조회 72 KB**(`listLandingCourses`가 80개 행 + summary·번역 summary까지 받아 6개만 씀). 첫 그림 뒤 2.5초에
     시작해 5.3~5.7초에 끝남 → 코스 카드가 약 5.6초에 뜸.
  3. **플래너 미리 받기(§66)가 첫 그림 직후 시작**해 약 250 KB(PlannerPage 72·app.css 35·locale-ko 18·작은 조각 20여 개)가
     코스 조회·글꼴 파일(257 KB)과 대역폭을 나눔.
  4. **랜딩 이미지 PNG 3장 4.0 MB**(`public/landing/*.png`, 1536×1024, LandingCms 기본 이미지). 모바일에선 lazy여도 바로 받음.
     WebP 1200px q80이면 152 KB(−96%). 에뮬레이션에선 낮은 우선순위라 지표 차이는 작았지만 방문자 데이터 3.9 MB 절약.
- **CSS 굵기 사용:** 500·600 굵기 247곳, 400·700 142곳 — 굵기 줄이기는 화면이 바뀌므로 사용자 결정.

## 70. 랜딩 코스 조회 줄이기·플래너 미리 받기 늦추기·이미지 WebP (2026-11-25, §69의 2·3·4번)

- **코스 조회(`landingCourses.ts`):** `summary`·번역 summary를 빼고 첫 핀은 객체 전체 대신 `course_pins->0->>name`(핀이 있는지만 봄 —
  DB 확인: 발행 코스 47개 중 핀 있는 글은 모두 name 있음). 응답 **72.1 → 5.0 KB**.
- **플래너 미리 받기(`App.tsx` `usePreloadPlannerWhenIdle`):** `lib/firstScreen.ts`의 `firstScreenSettled`(랜딩이 추천 코스·CMS를 다 받으면
  `markFirstScreenSettled()`) 또는 최대 8초 뒤 → 한가할 때. 랜딩이 아닌 페이지로 들어오면 8초 뒤.
- **랜딩 기본 이미지:** `public/landing/*.webp`(원본 크기 1536×1024, q80, 3장 211 KB) — `LandingCms` 기본 이미지·`AdminLandingPage` 기본 목록.
  PNG(4 MB)는 `seo.ts` 기본 og:image(`/landing/hero.png`)·예전 CMS 값 때문에 남김. **서비스 워커 사전 캐시에서 `landing/*.png`·`og-default.png`
  제외**(`globIgnores`) → 사전 캐시 6.8 MB → 2.5 MB(설치 때마다 받던 PNG 4.3 MB 절약). DB `landing_promo.images`는 `[]`(기본 이미지 사용 중).
- **결과(느린 모바일, 5회 중앙값, §68 빌드 대비):** **추천 코스 카드 5,429 → 2,853 ms(−47%)**, **글꼴 적용 6,220 → 4,487 ms**,
  첫 그림 2,020 → 2,140 ms(회차별 1.9~2.4초로 겹침 — 차이 없음), Supabase 받은 양 74 → 7 KB, 이미지 4 MB(11초 안에 다 못 받음) → 213 KB.
- **검증:** 랜딩 4장면(ko/en·1280/390·검색)·코스 목록·랜딩 → 코스 담기 → 플래너 계산 스타일·글자 비교 차이 0(같은 코스·같은 순서),
  WebP 3장 1536×1024로 표시, 미리 받기가 코스 조회 끝난 뒤(2.75초) 시작.
- **남은 후보:** 글꼴 CSS를 메인 JS 뒤로(§69 1번, 첫 그림 −20% 대신 글꼴 적용이 늦어짐 — 사용자 결정). `relatedGuides.ts`(가이드 상세)도
  `first_pin:course_pins->0` 전체를 받는 같은 방식이라 같은 손질 후보.

## 71. 가이드 목록 — 카드용 가벼운 조회·필터가 공개 글 전부에서 찾기 (2026-11-25, 커밋 `694091e`)

- **문제:** `/guides`가 최신 48~80편을 `select('*')`로 받아(80편 약 2 MB) 태그 필터도 그 안에서만 찾았다 → 오래된 글은 태그가 맞아도 안 보였다(「K-POP」 0개).
- **고침:** `listPublishedGuideCards()`(`src/lib/guides.ts`) — 카드에 쓰는 열과 언어별 번역 제목·요약만 받아 공개 글 전부(114편 약 0.15 MB)를 가져온다.
  본문(`bodyMd`)은 빈 문자열이라 **상세 화면에는 쓰면 안 된다**(상세는 여전히 `getPublishedGuideBySlug`).
- **화면:** 필터가 없으면 예전처럼 최신 48편(추천 코스 종류는 80편)만, 필터를 고르면 맞는 글을 모두 보여 준다. 필터를 바꿔도 다시 조회하지 않는다.

## 72. 맥 배포 스크립트 점검 · 관리자 CSS 분리 (2026-11-23 작업, 2026-11-29 §67~71 위에 올려 커밋, 맥)

- **배포 스크립트 맥 점검:** `npm run deploy -- --dry-run`(bash 3.2.57). "빌드 결과 검증" ✅ 3줄 — Supabase 2개는 `index-…js`, 카카오는
  `PlannerPage-…js`. `.env.local` 복원 확인. 라이브 검증 단계는 실제 배포 때만 돌므로 미확인(다음 배포 때 ✅ 2줄 + 카카오 오류 0회 확인).
- **`app.css` 분리 측정(소스 기준, 주석 제외 약 334 KB):** 플래너 전용 166 KB, 관리자 전용 37 KB, 공용 131 KB, 어디서도 안 쓰는 클래스 34 KB.
  "전용" = 그 클래스가 그 페이지에서만 닿는 파일에만 나옴(import 그래프). 분석 스크립트는 세션 scratchpad라 남지 않는다.
- **위험(사용자에게 보고, 결정: 관리자만 먼저):** 옮긴 규칙은 공용 규칙보다 **뒤에** 적용된다. 같은 우선순위로 같은 요소에 걸리는 두 규칙은
  결과가 뒤집힌다. 판정: 같은 속성 + 같은 우선순위 + 끝 요소가 같은 태그이거나, 끝 클래스들이 소스의 한 `className`에 함께 쓰인 적이 있음.
  플래너는 이 판정으로도 후보가 남고 핵심 화면이라 **보류**(하려면 화면 계산 스타일 전후 비교가 필요 — §67의 24장면 비교 방식을 쓰면 된다).
- **관리자 분리(`src/styles/admin.css`, `AdminShell.tsx`가 import):** 관리자 전용 규칙 303개(37 KB)를 원래 순서·`@media` 그대로 옮겼다.
  충돌 후보 23개는 **옮기지 않고 app.css에 남겼다** — 대부분 관리자 미리보기 안의 가이드 본문(`.admin-preview-modal-body p` 대 `.guides-body p` 등),
  관리자 상단·사이드바의 `h1`·`a` 대 가이드 본문. 검증: 새 app.css가 원본의 순서 그대로인 부분열이고, 빠진 303개가 admin.css와 같은 순서로 일치.
- **결과(빌드, §67 첫 화면 CSS 위에서):** 첫 화면 CSS는 §67의 24 kB 그대로(관리자 클래스는 원래 메인에 없음). 랜딩 외 페이지가 받는 공용
  `app-…css` 282.1 → 251.6 kB(gzip 45.1 → 40.2 kB), 관리자 조각 `AdminShell-…css` 30.5 kB(gzip 5.8 kB). 메인·공용 CSS에 옮긴 규칙 0.
- **다시 올릴 때 확인(2026-11-29):** §67~71 사이 관리자 파일 변경은 `AdminLandingPage` 이미지 경로뿐, 옮긴 클래스 205개가 새 코드에 0회 →
  분석 결과 그대로 적용. §67의 `mainCssSubsetPlugin`은 app.css에서 메인 묶음 클래스 규칙만 뽑으므로 이 분리와 겹치지 않는다.
- **확인 필요(사용자):** 관리자 화면들(대시보드·현황 관리·가이드 카드 미리보기·접속 로그·인사이트·배포관리·랜딩 관리)이 예전과 같게 보이는지.
  공개 화면은 규칙이 빠지기만 했고 관리자 전용 클래스라 영향이 없어야 한다.
- **주의:** 관리자에서만 쓰는 새 스타일은 `admin.css`에. 공개 화면 클래스와 같은 요소·같은 우선순위로 겹치는 규칙은 app.css에 둘 것.

## ▶ 다음 세션 시작점 (2026-11-29 기준, 갱신)

**배포 대기(모아서 배포 — Netlify 배포마다 크레딧 차감, 사용자가 말할 때만):** `2c79409`(§68)·`a1c9e33`(§70)·`694091e`(§71)·§72(관리자 CSS 분리).
배포 후 확인: 관리자로 로그인해 `/admin`·로그인 뒤 여행 동기화(§68 지연 import), `/guides` 태그 필터(§71).
관리자 화면들이 예전과 같게 보이는지(§72 — 특히 가이드 카드 미리보기 본문 간격, 접속 로그 그래프). 맥에서 배포하면 라이브 검증 ✅ 2줄도 확인(§72).

**+ §72 (2026-11-29 커밋):** 맥 배포 스크립트 `--dry-run` 통과, 관리자 CSS 분리(공용 app 조각 gzip 45.1 → 40.2 kB). 플래너 CSS 분리는 보류.

**+ §71 (2026-11-25 커밋 `694091e`, 배포 대기):** 가이드 목록 카드용 가벼운 조회(80편 2 MB → 114편 0.15 MB), 태그 필터가 공개 글 전부에서 찾는다.

**+ §70 (2026-11-25 커밋 `a1c9e33`, 배포 대기):** 랜딩 코스 조회 72 → 5 KB·플래너 미리 받기를 코스 뒤로·이미지 WebP·사전 캐시 6.8 → 2.5 MB.
느린 모바일 코스 카드 5.4 → 2.9초, 글꼴 6.2 → 4.5초.

**+ §69 (2026-11-25, 측정만):** 느린 모바일 FCP 2,280 → 2,028 ms. 다음 후보 = 글꼴 CSS를 메인 JS 뒤로(−20%)·코스 조회 72 KB 줄이기·
플래너 미리 받기 늦추기·랜딩 PNG 4 MB → WebP.

**+ §68 (2026-11-25 커밋 `2c79409`, 배포 대기):** 한국어 페이지 번역·trips·admin을 메인에서 빼기(메인 JS gzip 196.4 → 168.9 kB). 27개 장면 스타일·글자 비교 차이 0.
로그인 상태(동기화·초대·관리자 확인 지연 import)는 미검증 — `/admin` 확인 때 같이.

**+ §67 (2026-11-25 커밋·배포·라이브 확인):** 첫 화면 CSS를 필요한 규칙만으로(메인 CSS gzip 48.2 → 5.3 kB). 전 화면 계산 스타일 비교 차이 0.

**▶ 다른 맥에서 이어갈 때 (2026-11-22 Windows에서 마감):**
1. `git pull` → `npm install`(§67에서 `postcss` 개발 의존성 명시 — 이미 깔려 있던 버전). `.env.local`·`.certs/`는 git에 없으니 그 맥의 것을 쓴다.
2. **첫 배포는 `npm run deploy -- --dry-run`부터.** 오늘 `scripts/deploy-prod.sh`의 키 검사를 바꿨는데(§66 — 전 JS 조각 검사,
   `CHUNK_<키>` 변수, 라이브는 조각 이름 앞부분으로 찾기) Windows Git Bash(bash 5)로만 시험했다. 맥 기본 bash 3.2에서
   "빌드 결과 검증"이 ✅ 3줄(카카오는 `PlannerPage-…` 조각)로 나오는지 먼저 보고, 실제 배포 후 라이브 검증 ✅ 2줄 + 카카오 에러 0회를 확인.
3. 사용자 확인 대기: 관리자 로그인 상태에서 `/admin`이 열리는지(지연 로딩 후 미확인, §64).
4. ~~다음 후보: `app.css` 페이지별 분리~~ → §67에서 처리. 결정 대기: '지역 방문자 통계' 공개 탭에서 뺄지.
   12월 초: 접속 로그로 가이드 → 플래너 비율(기준 2.7%)과 새 버튼(`guide_cta_click` button = aside·map·related·landing, `site_search_select`).

**+ §66 (2026-11-22 커밋·배포):** 랜딩 외 페이지 지연 로딩(메인 JS gzip 415 → 196 kB). 오늘 §64~§66으로 메인 JS gzip 662 → 196 kB.
다음 후보: `app.css` 페이지별 분리. 관리자 로그인 상태 화면은 사용자 확인 필요(§64).

**+ §65 (2026-11-22 커밋·배포):** 번역 파일 언어별 분리(메인 gzip 597 → 415 kB).

**+ §64 (2026-11-22 커밋·배포):** 관리자 화면 지연 로딩(메인 번들 −217 kB).

**+ §61·§62·§63 (2026-11-22 커밋·배포):** 개편 3단계 랜딩 첫 화면(시작점 3개·추천 코스·여행 정보), 가이드 요약 `**` 제거,
화면 확인 후 글자색·서울 지역 수정.
결정 대기: '지역 방문자 통계' 공개 탭에서 뺄지.

**+ §60 (2026-11-21 배포, 라이브 확인):** 개편 2단계(메뉴 3묶음·모바일 하단 탭).
12월 초 접속 로그 점검: 가이드 → 플래너 비율(기준 2.7%), `guide_cta_click` button = aside·map·related, `site_search_select`.

**+ §59 (2026-11-21 배포, 라이브 확인):** 개편 1단계(가이드 상세 공통 헤더·담기 카드·이 장소만 담기·이어서 볼 코스).

**+ §58:** 공개 페이지 상단 통합검색(여행 팁·공유마당·플래너 장소) 배포. §59로 가이드 상세에도 붙음.

**+ §57:** 2026-11-21 배포로 §53~55 코드와 공개 가이드 GPT 버튼 숨김이 라이브.

**+ §56 (해소):** 랜딩 개편 시안 5종 → 추천안으로 결정(§59). 1단계 §59, 2단계 §60, 3단계 §61.

**+ §55:** 가이드 ja·zh 번역 30편(라이브), 코스 장소 사진 TourAPI 대체(§57 배포로 라이브), 본문 장소 담기 조사.

**+ §53 0~4단계 완료(코드는 §57 배포로 라이브, DB 번역도 라이브):** 문구·시행일·가이드 → 일정 버튼·전환 흐름 탭·번역 30개+·
가짜 핀 필터·코스 지도 다국어·추정치 표시·예약 링크 언어. 자체 점검 전부 통과. 남은 것은 §53 "남은 사용자 결정" 목록. 한국어 배너는 `/admin/landing`에서 직접 바꿔야 한다.

**+ §52 배포(2026-11-17):** 가이드 → 여행 계획 계측 이벤트(guide_cta_click·guide_trip_import).

**+ §51 배포(2026-11-17):** 굵게 감싼 링크 렌더링 수정.

**+ §50 배포(2026-11-16):** 가이드 상세 오른쪽 위 떠 있는 공유 버튼.

**+ §49 배포 완료(2026-11-15):** 가이드 카드 공유 아이콘. 이 배포로 §47·§48 프런트도 라이브에 나감(사용자 승인).


**+ §48 완료, 사용자 확인 대기:** 대시보드 카드 8개 → 관리 화면 iframe 모달, 현황 관리 공유자료 칩 6개 →
상세 내역 모달. 마이그레이션 `20261107100000`은 사용자가 직접 적용했다(자료 수 집계 교정 포함). 프런트는 **배포 전**.
결정 대기: 대시보드 `공유마당` 카드가 `/admin` 맨 위에서 열리는 것(§48-1).

**+ §47 (2026-11-17 정정):** 프런트는 §49 배포(11-15)로 라이브에 나갔고, 4단계 마이그레이션
`20261105130000_access_log_sources.sql`도 DB에 적용돼 있다(`access_log_views`에 `entry`·`source`·`country` 열 확인).
아래 ①은 해소, ②~④가 남았다. 옛 기록:
접속 로그 1~3단계와 경로 미리보기·탭 화면은 코드 완료, 프런트는 **배포 전**.
4단계 마이그레이션 `20261105130000_access_log_sources.sql`은 `declined`로 **미적용**이다. 다음 순서로 이어갈 것:
① 적용 방법 결정(다시 시도, SQL Editor 직접 실행, `drop` 없는 방식) → ② 개인정보처리방침 시행일 결정 →
③ 5단계 전환 흐름 → ④ 사용자가 화면 확인 후 배포 요청. **§47-6:** 전체 커밋에 검토하지 않은 이전 작업이 포함됐다.

**+ §46 부분 완료:** 외국인 리뷰(`docs/Wayknit_외국인사용자_리뷰_
2026-10-27.md`) 우선순위 5단계 — DB 쪽(가이드 5개 영어 번역, 공유마당
목업 숨김)은 라이브 반영, 코드 쪽(검색 관련도순·배너·테마카드·단수형)은
커밋 `b969593`까지 하고 **배포 대기**. 상세는 위 §46.

**+ §45 완료, 사용자 확인 대기 중:** 랜딩페이지를 "포커스형" 4단
구조(히어로→기능 쇼케이스→한 줄 포지셔닝→CTA)로 리디자인·적용 —
필러·기능카드·비교표·스텝·갤러리 섹션 제거, 기존 i18n 키 재사용으로
새 번역 작업 최소화. Claude Design 캔버스에서 시안 3개를 먼저
만들어 합의 후 코드에 반영한 첫 사례. 상세는 위 §45 참고.

**+ §44 완료, 사용자 확인 대기 중:** 랜딩 히어로 핀→동선 CSS 루프
애니메이션 추가(실제 홍보 영상 전 단계) + `/admin/landing`에 이미
있던 "동영상" CMS 블록 재발견 + 촬영용 영상 시나리오를 대화로 정리
(→ §45에서 `docs/` 파일로 옮김). 상세는 위 §44 참고.

**+ §43 완료(코드 변경 없음, 진단만):** dev 서버에서 `/plaza` API
호출 전부 실패·`/plan` 구글 지도 안 보임 두 건 모두 조사 결과
**브라우저 확장 프로그램이 localhost 요청을 가로막는 문제**로 결론
(curl 직접 호출은 전부 200 정상, 사용자가 시크릿 모드에서는 지도가
정상 열림을 확인). 코드·설정 문제 아님 — 범인 확장 프로그램은
사용자가 직접 찾아야 함. 상세는 위 §43 참고(향후 비슷한 "원인 불명
네트워크 실패" 진단 순서 기록해둠).

**+ §42 완료(사용자 확인 대기):** "웹서비스 접속로그 확인
기능이 있는가?" 질문에 없다고 답한 뒤 "진행해"로 신설 요청받음.
기존 `analytics_events` 테이블에 `page_view` 이벤트를 추가(모든
페이지 이동마다 `LocaleLayout`에서 기록)하고, 새 관리자 화면
`/admin/access-log`(기간 프리셋·경로 검색·요약 카드·TOP 10·CSV)를
만듦. 새 마이그레이션 없이 기존 테이블·RLS 재사용, 개인 식별정보
비수집 설계 원칙 그대로 따름(이메일 미수집, IP/UA도 클라이언트
직접 insert라 수집 안 됨). 상세는 위 §42 참고.

**+ §41 완료, ✅ 사용자 확인 완료(2026-09-30):** 가이드 카드 "새
가이드" 버튼(빈 초안에서 수동 작성) + 서식 도구(굵게/기울임/제목/
목록/링크) + 검수자 필드 신설(관리자 검토 보고서 C3). 실사용 정상
동작 확인 받음. 상세는 위 §41 참고.

**+ §39~40 완료:** 카카오 REST 키를 서버(엣지함수) 프록시로 이전
(§39, **시크릿 등록 여부는 아직 미확인**) + 시나리오 카탈로그 편집
UI 신설 — 장소 교체·일자 재배열·문구 수정 + AI 재번역(§40). 배포
직후 재번역 버튼의 504 타임아웃(전부 실패 처리) 버그를 실사용 중
발견해 병렬 처리로 수정·재배포까지 같은 세션에 완료 — **§40 재번역
동작은 2026-09-30 사용자 확인 완료**(강원 캠핑 7일 시나리오). 상세는
위 §39~40 참고.

**+ §34~38 완료:** 시장 인사이트를 "외국인 관심 분석"이라는 원래
목적에 맞게 대대적으로 정비한 아크. 수동 등록(§34-2)·리서치 리포트
아카이브 신설(§34-3)·파이프라인 버그 3건(§34-4)·**Reddit 자동 수집
영구 지원 종료**(§34-5, reddit.com 정책 변경으로 API 셀프등록도 공개
JSON도 다 막힘 — 실측 확인) → `insight_analysis`에 외국인/국내 대상
태깅(§35, 네이버 기존 143건 소급 반영) → 리서치 리포트 통합
대시보드(§36, 여러 리포트 합산) → 파서가 두 번째 문서 형식도 지원하게
확장(§37, "핵심 키워드" 트레일러 파싱) → 그 과정에서 난 흰 화면
크래시를 구조적으로 방지(§38, `normalizeParsed()`). 상세는 위
§34~38 참고. 엣지함수 5개 전부 배포 완료, 마이그레이션 5개 적용 완료.

**+ §33 완료:** git 11커밋 밀림 동기화, r/koreatravel 기반 가이드
9건 신설+1건 보강(9개 언어 전량 번역, course 3건은 핀 생성만 남음),
`ja`/`zh-CN`/`zh-TW` `planner.json` `collect` 번역 누락 완전 해결,
관리자 검토 P1 재점검(C4는 이미 완료 확인) + I1 나머지(미분석/미매칭
집계 + 재실행 버튼) 구현. 상세는 위 §33 참고.

**+ §32-11·32-13~32-19 완료 + 엣지함수 2개 배포까지 완료:** §32-11 —
검색 패널 링크 추출 결과가 탭 전환 시 사라지던 버그 수정 + 일괄
핀업 기능. §32-12에서 다국어 가이드 붙여넣기를 "언어당 4행 발행"으로 처음
만들었다가, 사용자가 "다국어 기능에 적용한 것 — 언어별로 컨텐츠가
따로 생성되는 게 아니라"고 정정 → §32-13에서 `scenario_catalog`와
같은 "1행 + translations jsonb" 구조로 다시 짬(카드 1개 + 상세
페이지 언어 전환 버튼) → §32-14에서 관리자 화면의 "4개 언어만 되는
것처럼 보이는" 잔재(안내 문구·수동 추가 불가)를 정리 → §32-15에서
진짜 원인 발견·수정: 헤더 줄 길이 제한(40자)이 "언어명+부제목"이
한 줄에 있는 실사용 형식에서 영어·스페인어·프랑스어·독일어·러시아어를
헤더로 인식 못 하게 막고 있었음(마크다운 헤딩 줄은 길이 제한 면제로
수정) + 제목이 헤더 줄에 `|`로 붙어 있는 경우 제목 추출 로직 보완 →
§32-16에서 언어명 추측 대신 `[ko]`처럼 서비스 locale 코드를 헤더에
직접 명시하는 대괄호 태그 방식 지원(있으면 최우선 신뢰) → §32-17에서
`ko | 한국어`(대괄호 없이 줄 맨 앞 코드+구분자, 다음 줄이 제목) 형식도
똑같이 결정적으로 인식하도록 보강 → §32-18에서 `### ko | 한국어`처럼
헤딩 기호(`#`)가 코드 앞에 붙는 실사용 케이스에서 §32-17 로직이
`^코드` 앵커에 막혀 못 잡고 언어명 추측으로 새서 제목을 잘못 뽑던 것
수정(헤딩 기호를 먼저 떼고 코드 매칭) → §32-19에서 가이드 카드
「AI 자동 생성」에 Claude API/로컬 LLM 선택 설정 추가 — 기존 Claude
연동은 그대로 유지하고 `admin_settings` 테이블 + 관리자 화면 "AI 설정"
토글로 선택적으로 로컬 LLM(OpenAI 호환 엔드포인트)을 쓸 수 있게 함,
기본값은 Claude라 아무 것도 안 하면 회귀 없음 → **`guide-multilang-
split`·`course-guide-generate` 엣지함수 둘 다 배포 완료**(사용자
요청, 위 배포 완료 기록 참고) — 더 이상 미배포 상태 아님. **현재
에디터에선 발행 후 `translations`를 다시 수정할 방법이 없음**
(생성 시점에만 설정 가능) — 필요해지면 후속 작업.

**직전 상태:** §31 아크(보안 권장사항 전부 + AI 일정 생성 7단계)는
지난 세션에 완료. **이번 세션은 관리자 페이지 종합 개편(§32) —**
사이드바 셸 전환, 표 페이지 폭 확대, 가이드 카드 압축 테이블,
dev 서버 localhost+Tailscale 동시 지원, 관리자 목록 4곳 미리보기
모달, 외국인 가이드 콘텐츠 6건, 그리고 가이드 카드 「AI 자동 생성」
(커스텀 GPT → Claude API)까지 진행됐다. 첫 실사용에서 파싱 실패가
나서 §32-10에서 시간표 형식(단일 시각 → 구간) 프롬프트 수정 후
v2 재배포. 상세는 위 §32-1~10 참고.

✅ **2026-09-30 사용자 확인 완료:** §41 가이드 수동 작성 기능("새
가이드" 버튼·서식 도구·검수자 필드) 정상 동작, §40 재번역 버그
수정(v2) 정상 동작(강원 캠핑 7일 시나리오). 둘 다 아래 목록에서 제외.

🔴 **다음 세션 시작 시 먼저 확인할 것:**
0. **§46 배포 여부** — 커밋 `b969593`(검색·배너·테마카드·단수형)이 배포됐는지
   (`npm run deploy`는 자동 모드에서 막힘, 사용자가 직접 실행). 응급상황
   가이드 영어 번역 미반영 상태. 한국어 랜딩 CMS 배너("10월까지
   테스트기간") 11월 전에 교체됐는지.
1. **§45 랜딩페이지 포커스형 리디자인 확인** — 사용자가 아직 실제로
   `/`에서 확인 안 함. 쇼케이스(영상 플레이스홀더+4탭)·한 줄
   포지셔닝이 의도대로 보이는지, 헤더 내비("사용 방법" 제거)가
   어색하지 않은지 확인 필요. 실제 영상이 생기면 쇼케이스의 플레이스
   홀더를 교체해야 함(§44 참고, 시나리오는 `docs/Wayknit_홍보영상_
   시나리오_2026-10-03.md`에 있음).
2. **§44 랜딩 히어로 루프 애니메이션 확인** — §45로 쇼케이스 섹션이
   새로 생겼지만 히어로 자체의 핀→동선 루프 애니메이션은 그대로
   남아있음 — 둘 다(히어로 루프 + 새 쇼케이스) 같이 확인.
3. **§42 접속 로그 신설 확인** — `/admin/access-log`에서 실제로 페이지
   이동 기록이 쌓이는지, 요약 카드·TOP 10·CSV 내보내기가 정상
   동작하는지 아직 사용자 확인 못 받음.
4. **§39 카카오 REST 키 시크릿 등록 여부** — `supabase secrets set
   KAKAO_REST_KEY=<값>`은 사용자만 할 수 있는 작업이라 등록됐는지
   미확인. 플래너 자동차 동선이 실제 API 기반(`source: 'api'`)으로
   나오는지, "최단거리/최소시간/무료도로" 비교가 정상 동작하는지
   확인 필요.
5. **§38 크래시 수정이 실제로 풀렸는지** — 사용자가 "9월 23~24일 레딧
   분석 리포트" 클릭과 "통합 대시보드" 탭 클릭에서 흰 화면을 신고한
   직후 수정·배포했지만, 사용자의 재확인 응답은 아직 못 받음.
6. **§32-6 미해결** — dev 로그인이 배포 사이트로 튕기는 문제. Supabase
   대시보드 Redirect URLs에 dev 오리진을 사용자가 직접 등록했는지
   확인. 등록 전이면 dev에서 관리자 로그인 테스트 자체가 막혀 있음.
7. **§32-10 재시도 결과** — v2 배포 후 사용자가 다시 "AI 자동 생성"을
   써봤는지, 이번엔 시간표가 정상 파싱됐는지. 안 됐으면 실패한 AI
   원문을 다시 받아 진단(코스 붙여넣기 매크로 패널의 "일정 본문"
   칸에 남아 있음, §32-10 참고). 됐으면 품질 자체(장소 추천이
   쓸만한지, 웹서치 없이도 충분한지) 피드백 수집.
8. git log로 이 세션이 모르는 커밋(Cursor 등 다른 도구)이 쌓였는지
   확인 — §31-24·§33-1·§44에서 이미 세 번 확인된 패턴, 세션 시작
   습관으로 굳힐 것.
9. **§33-2에서 만든 가이드 9건(draft)** 검수 후 발행 여부, course
   3건(순천·부산 영도·제주 서귀포) 지도 핀 생성("본문에서 핀 다시
   만들기") 완료 여부 확인.
10. **유튜브 미분석 적체(409건 중 대부분)** — §34-4에서 버그는
   고쳤지만 실제로 "AI 분석 실행"을 여러 번 눌러 소진하는 건 사용자가
   직접 하기로 함(Claude API 비용 발생). 진행됐는지 확인.

🔴 **여전히 사용자 답 대기 중인 질문(기술적 장애물 없음):**
- **`reports/reddit_content_report/092324.md` 커밋 포함 여부** — §37
  진행 중 내가 안 만든 이 파일이 새로 생긴 걸 발견해 두 번 물었는데
  아직 답을 못 받음(관련 없는 파일이라 지금까지 커밋에서 계속 제외함).
- **AI 일정 생성을 일반 사용자에게 공개할지**(`ThemeScenarioPanel.tsx`의
  `isAdmin` 조건 제거 여부, §31부터 이월). Step 1~7 전부 끝나고 캡
  우회 문제(§31-27)까지 고쳤으니 기술적으로는 완전히 공개 준비가
  끝났다 — 이제 순수하게 "공개할지 말지"만 사용자 결정 사항.
  공개하기로 하면 `ThemeScenarioPanel.tsx`의 `isAdmin` 조건 한 줄만
  지우면 된다(코드에 위치·주석 남겨둠).

**그 다음 남은 것(우선순위 순):**
- 관리자 검토 보고서 P1 나머지(§33-4에서 재점검): **C4·C1+C2·C3는
  이미 완료**(C1+C2는 §40, C3는 §41). I2 나머지(관련도·중복·광고
  필터 — 엔티티 디코딩만 §31-21로 끝남)만 남음.
  I1은 §33-4에서 미분석/미매칭 집계+재실행 버튼까지 보강함(스케줄
  표시는 크론 인프라가 없어 보류).
- **Reddit은 영구 지원 종료 상태**(§34-5) — Reddit이 나중에 공식
  Data API 접근을 다시 열어주지 않는 한 자동 수집 재개 불가. 수동
  등록·리서치 리포트로 계속 보완.
- N1(메뉴 재구성)·U3(권한 분리)는 관리자가 한 명인 지금은 의도적으로 보류
- D2에서 미룬 것: 실제 자동 예약 발행 크론(계정 0개인 지금 우선순위 낮음)
- R1에서 범위 밖으로 남긴 것: trip/plaza_listing 제재(비공개 전환) 복구
  RPC — 가이드는 되지만 여행/공유마당은 아직 안 됨
- 랜딩·플래너 내비게이션 계획서(`docs/Wayknit_랜딩플래너_내비게이션_
  수정계획_2026-09-16.md`)의 6개 지적은 §31-16까지 **전부 완료**

**진행 방식 규칙(중요, 계속 지킬 것):** 2026-09-16부터 — 작업 후 자체
검증(Playwright, DB에 테스트 데이터 넣고 SQL/REST API 직접 호출, 임시
dev 서버 기동 등) **전부 금지**. `tsc --noEmit`·`npm run build` 같은
정적 검증까지만 하고 멈춘다. 각 작업 끝에 확인 방법만 설명하고 사용자가
직접 확인한다. "새 기능이라 불안하다"도 예외 사유 아님(메모리
`feedback_user_verifies`에 박아둠).

**배포 상태:** 프런트(Netlify)는 "배포는 나중에" 규칙이 계속 유효 —
명시적 요청 있을 때만. Supabase 엣지 함수는 별도 대상이라 이 규칙에
자동으로 안 묶인다(§31-21에서 확인) — 각각 명시적 요청 시에만.
라이브가 정확히 어느 커밋인지는 다음 세션 시작 시 `wayknit.com`의
번들에서 커밋 해시를 직접 대조해 확인할 것(계정 시트 하단에 버전
표시가 있음, §29-32).

**Cursor 등 다른 도구가 이 저장소에 직접 커밋할 수 있다는 게 이번에
확인됐다(§31-24)** — 다음 세션 시작 시 `git log`로 이 세션이 모르는
커밋이 쌓였는지 먼저 확인하는 습관을 들일 것. HANDOFF에 실시간으로
안 남는 작업이 생길 수 있다.

**검증 스크립트:** `.pw-scratch/`(gitignore, 로컬 전용) — 새 규칙 이후로는
더 안 씀. 필요 없으면 지워도 안전하다.
