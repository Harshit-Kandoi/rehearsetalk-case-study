# RehearseTalk: case study

*Formerly ClearCue AI.*

RehearseTalk is an English speaking practice coach. You pick a topic, prepare for 30 seconds, speak for one to two minutes and get a report built from your own words. I build it alone. The source is private.

**Live site:** https://rehearsetalk.harshitkandoi.in

![Home page](images/home-desktop.png)

![Practice room on the home page](images/practice-room-desktop.png)

![Sample report shown on the site](images/report-desktop.png)

<img src="images/home-mobile.png" width="390" alt="Home page on a narrow screen">

## Stack

React and TypeScript (Vite) on the web, Kotlin on Android, Supabase (Postgres, Auth, Storage, Edge Functions) for the backend, and Vercel Functions for web payments and account deletion.

```mermaid
flowchart LR
  Web[Web app] --> Edge[Edge Functions]
  Android[Android app] --> Edge
  Web -->|history reads under RLS| DB[(Postgres)]
  Edge --> DB
  Edge -->|audio fallback| Store[(Storage)]
  Edge --> LLM[LLM providers]
  Edge --> Rules[Rule-based coach]
  Web --> Pay[Vercel payment functions]
  Razorpay -->|signed webhook| Pay
  Pay --> DB
  Android --> Play[Google Play Billing]
  Edge -->|verify purchase| Play
```

## Engineering decisions

### 1. An AI failure should not lose the practice

**Problem:** a model call can fail after the user has already spoken.

**Choice:** try providers in order, then fall back to a rule-based coach that needs no model. Which providers are in the chain depends on the plan.

```ts
let lastError: unknown;
for (const next of [cfg, ...(cfg.backups ?? [])]) {
  const one: LlmConfig = { ...next, usage: cfg.usage, answeredBy: undefined };
  try {
    const answer = await providerComplete(one, system, user, schema);
    cfg.answeredBy = one.answeredBy ?? one.model;
    cfg.answeredProvider = one.provider;
    return answer;
  } catch (e) {
    lastError = e;
  }
}
throw lastError;
```

**Tradeoff:** the request is synchronous, so slow providers add up before the fallback appears. Rule-based reports are also less nuanced. I keep that coach in both TypeScript and Kotlin, with a parity test to stop them drifting.

### 2. The model may not invent what you said

**Problem:** a confident quote the user never said destroys trust.

**Choice:** ask for JSON against a strict schema, validate it, and retry once when that can help. Every quote the model offers as evidence is then checked against the transcript. A quote that is not there is not shown.

```ts
export function isVerbatim(q: string | undefined | null, transcript: string): boolean {
  if (!q) return false;
  const nq = normaliseForMatch(q);
  if (nq.split(' ').length < 3) return false;
  return normaliseForMatch(transcript).includes(nq);
}
```

**Tradeoff:** a slightly paraphrased but fair quote is dropped too. The check covers quotes, not whether the advice around them is good.

### 3. Usage limits that parallel requests cannot beat

**Problem:** "count, then insert" lets simultaneous requests all see room left. Counting history rows also let deleting history reset the limit.

**Choice:** decide inside Postgres, under a per-user advisory lock, against a ledger that clients cannot touch. A failed run gives the practice back.

```sql
perform pg_advisory_xact_lock(hashtext('free_practice:' || p_user::text));
if exists (select 1 from public.usage_ledger where kind = 'free_practice' and attempt_id = p_attempt) then
  return true; -- the same attempt is never counted twice
end if;
select count(*) into used from public.usage_ledger
  where user_id = p_user and kind = 'free_practice' and created_at >= p_since;
if used >= p_limit then
  return false;
end if;
insert into public.usage_ledger (user_id, kind, attempt_id) values (p_user, 'free_practice', p_attempt);
```

**Tradeoff:** business logic now lives in SQL, with its own migrations and tests.

### 4. Never trust the browser about payment

**Problem:** a browser can claim anything, and can close before it reports a successful charge.

**Choice:** the server verifies the Checkout signature and re-fetches the payment from Razorpay. A webhook covers the same charge and renewals, with an HMAC checked over the raw body in constant time. Each payment ID is recorded once. Google Play purchases are verified server-side as well.

**Tradeoff:** two paths reach the same grant, so both must be safe to repeat.

## Data handling

- Row-level security is enabled on every table the migrations create in the public schema.
- The website sends my server the transcript and timing, never a recording. The browser's own speech recogniser may send audio to the browser maker.
- Android normally does the same with the phone's speech service. A phone without a speech recogniser uploads audio instead. It is deleted when the report is closed, with an hourly job enforcing a 24-hour deadline as backup.

## Testing and CI

GitHub Actions runs on pull requests and `main`:

- **Coaching eval set:** fixed speaking samples run through the rule-based coach and compared with expected results. This includes a prompt-injection sample.
- **Regression suite:** unit, integration, fuzz, performance and static security checks. Database tests run the real migrations on PGlite, a Postgres build in WebAssembly.
- **Build checks:** type-check, production build, pre-rendered pages and bundle checks.
- **Security:** dependency audit and secret scanning.
- **Android:** unit tests, lint and a debug build when Android or shared files change.

Evaluating live models is a script I run by hand. It is **not** part of CI.

## Status and limits

- The website is live.
- **Payments are not switched on.** Nothing can be bought yet, although the site shows Premium pricing.
- **Android is not publicly released.** It is in internal testing on Google Play.
- English only.
- PGlite has a single connection, so tests check the limit logic but not truly concurrent database sessions.
