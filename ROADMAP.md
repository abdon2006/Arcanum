# Software Engineering & System Design — Roadmap v2

> النسخة المعتمدة (v2 + تصحيحات ما بعد التقييم).
> **البداية:** 1 فبراير 2027 · **الريبو:** softwareEngineer-Roadmap · **Trello:** softwareEngineer Roadmap

## القواعد العامة (تنطبق على كل Checkpoint)

1. **الـ DoD الموحد لإقفال أي Checkpoint:**
   - جاوبت على كل أسئلة الـ Checkpoint من غير الرجوع للمصدر.
   - المشروع/الكود شغال فعليًا (run بنجاح، مش مجرد كتابة).
   - كتبت README فيه الـ trade-offs اللي اخترتها وليه اخترتها (مش وصف بس).
   - قدرت تشرحه لحد (أو تسجل نفسك) في 5 دقايق من غير تلعثم.
2. **قاعدة التثبيت (spaced repetition):** قبل ما تقفل أي Checkpoint، جاوب كتابةً على **3 أسئلة من أقدم Checkpoints** اللي خلصتها (مش اللي قبلها مباشرة).
3. **من Checkpoint 4 لحد Checkpoint 9: مشروع واحد بيكبر** — مش مشاريع منفصلة. اسمه `battle-backend`، بيبدأ toy وبيتحول production-grade مع كل Checkpoint.
4. **مراجعة دورية:** كل أسبوعين، ارجع شوف آخر 2 Checkpoint خلصتهم وقيّم نفسك: لسه فاهمهم ولا محتاجين مراجعة؟
5. **إجمالي الوقت التقديري:** ~190–230 ساعة صافي + ~20% هامش أمان ≈ **230–275 ساعة** إجمالي (إجمالي تراكمي، مش التزام أسبوعي ثابت).

---

## Checkpoint 0: خط الأساس — Git + Linux/CLI + مبادئ Debugging

**ليه:** كل اللي جاي هيفترض إنك مرتاح في الـ terminal وعارف Git بجدية، وعندك منهجية debugging.

**Depth: 60% | تقدير: 10–15 ساعة**

**الموضوعات:** Shell (navigation, pipes, grep, permissions) · Git (branching, rebase vs merge, conflicts, commit messages) · منهجية Debugging (reproduce → hypothesis → bisect → logs/profiler → fix → regression test)

**المشروع:** bug حقيقي من المحاضرة + ملف يوثّق تطبيق المنهجية خطوة بخطوة + regression test.

**المصادر:** Missing Semester (MIT) — Shell & Git · Pro Git (الفصول الأولى)

**أسئلة الـ Checkpoint:**
1. إيه الفرق بين rebase و merge، وإمتى تستخدم كل واحد؟
2. اشرح منهجية الـ debugging اللي طبقتها بالترتيب.
3. إيه هو bisect، وإزاي بيساعدك تعزل مشكلة في كود كبير؟

---

## Checkpoint 1: أساسيات الحاسب + نظام التشغيل

**Depth: 70% | تقدير: 15–20 ساعة**

**الموضوعات:** CPU/RAM/الكاش · Process مقابل Thread · Concurrency (race condition, deadlock, lock/mutex) · Memory (stack vs heap, garbage collection)

**المشروع (مُصحَّح):** بـ **Python مش Dart** (Dart single-threaded والـ isolates مش بتشارك memory). 2–3 threads بيزودوا counter مشترك من غير lock مع iterations كبيرة (مليون+) → النتيجة غلط، وبعدين `threading.Lock()` وقارن. (`counter += 1` نفسها مش atomic.)

**المصادر:** CS50 (memory/architecture) · Operating Systems: Three Easy Pieces (فصول Concurrency بس)

**أسئلة الـ Checkpoint:**
1. إيه الفرق بين process و thread؟
2. إيه الـ race condition، وليه حصل في التمرين حتى مع `+= 1`؟
3. ليه الـ stack أسرع من الـ heap؟
4. إيه اللي بيحصل في memory leak وإزاي بتلاحظه؟

---

## Checkpoint 2: الشبكات (Networking)

**Depth: 75% | تقدير: 15 ساعة**

**الموضوعات:** HTTP request lifecycle (headers, status codes, caching) · DNS · TLS handshake · CORS · REST vs gRPC · WebSockets (handshake + framing) · SSE/long-polling

**المشروع:** WebSocket echo server + client بـ Dart (`dart:io`) + `curl -v` لتتبع الـ TLS handshake والـ headers الفعلية.

**المصادر:** High Performance Browser Networking (HTTP & TLS فصول) · MDN (CORS, DNS)

**أسئلة الـ Checkpoint:**
1. اشرح TCP 3-way handshake.
2. إزاي الدومين بيتحول لـ IP من لحظة كتابته في المتصفح؟
3. ليه المتصفح بيرفض request بسبب CORS، وإزاي بتحله من السيرفر؟
4. إمتى تختار SSE على WebSocket كامل؟

---

## Checkpoint 3: قواعد البيانات بعمق

**Depth: 80% | تقدير: 20 ساعة**

**الموضوعات:** Relational model + normalization · B-tree index · ACID + isolation levels · CAP (و PACELC — "اختار 2 من 3" فهم شائع وغلط جزئيًا) · N+1 query problem · connection pooling · composite indexes وترتيب الأعمدة · قراءة query plan

**المشروع:** query بطيء من Hotel DB/المحاضرة → `EXPLAIN ANALYZE` → لاقي الـ N+1 لو موجود → ضيف index مناسب (فردي/composite) → قارن الأداء.

**المصادر:** Use The Index, Luke · CMU Database Systems (Andy Pavlo) — محاضرات مختارة

**أسئلة الـ Checkpoint:**
1. ليه B-tree index بيخلي البحث O(log n)؟
2. إيه هو N+1 problem، وإزاي تكتشفه؟
3. اشرح الفرق بين CAP و PACELC بجملتين.
4. إمتى ترتيب الأعمدة في composite index بيفرق؟

---

## Checkpoint 4: Backend من الصفر (بداية `battle-backend`)

**Depth: 85% | تقدير: 30–40 ساعة**

**الموضوعات:**
- REST API (routing, controllers, middleware)
- Auth حقيقي: JWT، password hashing، refresh token rotation
- نسخة مصغّرة من RLS بإيدك
- **Security hygiene من هنا:** parameterized queries، input validation، ممنوع secrets في الكود
- **API design:** idempotency keys، pagination (offset vs cursor)، versioning، error format موحد، rate limiting أساسي، OpenAPI contract
- **Transactions في الكود** (تطبيق فعلي)
- **test واحد لكل endpoint** (عشان CI في CP7 يكون عنده حاجة يشغّلها)

**المشروع:** auth + leaderboard + endpoint ضربة بسيط (idempotent) بـ Node.js/Express أو FastAPI مع Postgres مباشرة — أول commit في فولدر `battle-backend` جوه repo `softwareEngineer-Roadmap`.

**المصادر:** Full Stack Open (جزء الباك إند) · FastAPI official tutorial · OpenAPI spec

**أسئلة الـ Checkpoint:**
1. اشرح JWT auth كاملة من login لحد قبول الـ request.
2. إيه هو idempotency key، وليه محتاجه في endpoint زي "إرسال ضربة في الباتل"؟
3. إزاي عملت نسخة مصغرة من RLS بإيدك؟
4. إيه الفرق بين pagination بالـ offset وبالـ cursor؟

---

## Checkpoint 5: Architecture & Design Patterns (عام)

**Depth: 75% | تقدير: 15–20 ساعة**

**الموضوعات:** SOLID بأمثلة عامة · Factory, Observer, Strategy · coupling/cohesion · Dependency Injection · hexagonal/ports-adapters · event-driven basics · monolith vs microservices · إمتى ترفض abstraction (YAGNI)

**المشروع:** Refactor لكود قديم (Quill) بـ 2–3 patterns + **سؤال إلزامي:** إيه اللي سبته من غير pattern عمدًا، وليه؟

**المصادر:** refactoring.guru · Head First Design Patterns

**أسئلة الـ Checkpoint:**
1. اشرح كل حرف من SOLID بمثال عام.
2. إيه الفرق بين coupling و cohesion؟
3. إمتى ترفض تعمل abstraction حتى لو ممكن؟

---

## Checkpoint 6: System Design + Reliability & Observability (القمة)

**Depth:** مش % — الهدف تصميم نظام متوسط وشرح trade-offs بثقة + mock review مسجّل. **| تقدير: 40–50 ساعة**

**الموضوعات:**
- Scalability (vertical/horizontal) · load balancing · caching (CDN, Redis, invalidation) · DB scaling (replication/sharding) · message queues (Kafka/RabbitMQ)
- **Capacity estimation / back-of-envelope:** QPS، latency، storage — وحدد بالظبط إيه المقصود بـ "100 ألف" (concurrent connections؟ active users؟ matches/دقيقة؟)
- **Reliability & Observability:** idempotency على مستوى السيستم · retries + exponential backoff · timeouts · circuit breaker · graceful degradation · ترتيب الأحداث (event ordering) · at-least-once vs exactly-once · logging/metrics/tracing

**المشروع:** design doc لتوسيع Real-time Battle بحسابات فعلية (مثال: 10,000 concurrent match): QPS المتوقع، الـ storage، وحل idempotency للـ reconnect + **تسجيل شرح صوتي كـ mock review**.

**المصادر:** System Design Interview (Alex Xu) · ByteByteGo · Designing Data-Intensive Applications

**أسئلة الـ Checkpoint:**
1. اشرح CAP/PACELC بمثال trade-off حقيقي من المحاضرة.
2. إزاي تضمن إن ضربة في الباتل متتحسبش مرتين لو حصل reconnect؟
3. احسب back-of-envelope: 10,000 match متزامن → كام request/ثانية؟
4. إمتى تحتاج circuit breaker، وإيه اللي بيحصل لو مش موجود؟

---

## Checkpoint 7: DevOps & Infra أساسيات

**Depth: 60% | تقدير: 15 ساعة**

**الموضوعات:** Docker (container vs VM, Dockerfile) · CI/CD (GitHub Actions) · نشر فعلي

**المشروع:** `battle-backend` في Docker + GitHub Actions workflow (يشغّل الاختبارات اللي بدأت في CP4؛ ولو لسه مفيش tests يكفي lint/build/smoke) + deploy فعلي على Fly.io أو Render (رابط شغال).

**المصادر:** Docker Get Started · GitHub Actions docs

**أسئلة الـ Checkpoint:**
1. إيه الفرق بين container و VM؟
2. إيه اللي الـ Dockerfile بيعمله بالظبط؟

---

## Checkpoint 8: Security أساسيات

**Depth: 65% | تقدير: 15 ساعة**

**الموضوعات:** Authentication vs Authorization · password hashing · **IDOR/Broken Access Control** (رقم 1 في OWASP — أقرب ثغرة ليك، نفس نوع باج RLS) · SQL injection/XSS/CSRF · rate limiting ضد brute force · secrets management · HTTPS/TLS

**المشروع:** في `battle-backend`: endpoint فيه IDOR مقصود → جرّبها → صلّحها بالتحقق من الـ ownership.

**المصادر:** OWASP Top 10 · PortSwigger Web Security Academy

**أسئلة الـ Checkpoint:**
1. إيه IDOR، وإزاي يحصل في نظام زي المحاضرة لو الـ access control غلط؟
2. إيه الفرق بين Authentication و Authorization؟
3. إزاي تمنع brute force على endpoint الـ login؟

---

## Checkpoint 9: Testing & Debugging (مدموجة)

**Depth: 70% | تقدير: 15–20 ساعة**

**الموضوعات:** test pyramid (unit/integration/e2e) · mock vs stub · TDD أساسيات · Debugging & Profiling متقدم (على مشكلة أعقد في `battle-backend`)

**المشروع:** test suite معنوي لـ `battle-backend` (مش 100% coverage) + أدخل bug متعمد → طبّق منهجية الـ debugging → أصلحه + regression test.

**المصادر:** Martin Fowler عن test pyramid · Flutter/Dart testing docs

**أسئلة الـ Checkpoint:**
1. ليه test pyramid شكله هرم؟
2. إيه الفرق بين mock و stub؟
3. اشرح خطوات الـ debugging اللي طبقتها على الـ bug المتعمد.

---

## إضافات اختيارية (مش شرط للقفل — للوصول لـ 10/10)

- مراجع خارجي مرة على الأقل في CP4 و CP6 (انشر الـ design doc واطلب critique).
- كتابة PRD / acceptance criteria قبل التنفيذ + قراءة كود كبير مش بتاعك + PR review.
- caching عملي (invalidation / stampede).
- migrations بدون downtime.

## تصحيحات اتطبقت على v2

1. إجمالي الساعات = 190–230 صافي + ~20% هامش ≈ 230–275.
2. CP4: test واحد لكل endpoint (عشان CI في CP7).
3. CP4: endpoint ضربة idempotent ضمن المشروع (عشان يطابق سؤال idempotency).
4. CP7: deploy فعلي على Fly.io أو Render.
5. قاعدة التثبيت: من أقدم الـ Checkpoints (مش اللي قبلها مباشرة).
