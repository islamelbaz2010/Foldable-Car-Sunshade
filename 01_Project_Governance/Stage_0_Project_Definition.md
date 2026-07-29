# Stage 0 — Project Definition

**Project State:** Discovery
**Gate:** Stage 0
**Decision Authority:** Product Development Committee

> وفقًا للـ Stage-Gate Process لن أنتقل إلى Stage 1 قبل إغلاق Stage 0 بالكامل.

---

# Executive Summary

## Initial Assessment

الفكرة ليست جديدة.

يوجد عشرات المنتجات المشابهة في السوق.

إذن المشروع **ليس اختراع منتج جديد**.

المشروع الحقيقي هو:

> **تصميم نسخة أفضل وأرخص وأسهل تصنيعًا وأكثر اعتمادية من الموجود بالسوق.**

وهذا يغير طريقة التفكير بالكامل.

---

# FACT

من الصور المرفقة يمكن استنتاج أن المنتج الحالي يعتمد على:

* Folding umbrella mechanism
* Aluminum tube frame
* Oxford fabric
* Vehicle straps
* Side tension
* Large deployable canopy

وهذا التصميم موجود بالفعل في السوق منذ عدة سنوات.

---

# EVIDENCE

الصور تظهر:

* هيكل يشبه المظلة
* ستة Panels
* هيكل قابل للطي
* أحزمة تثبيت
* قماش Oxford
* حقيبة تخزين

---

# ASSUMPTION

أن المنتج الحالي ليس الأفضل من ناحية:

* تكلفة الإنتاج
* سهولة التجميع
* الوزن
* الاعتمادية
* سرعة الطي

وهذا يحتاج إثبات في Stage 1.

---

# Product Vision

تصميم أفضل مظلة سيارات يدوية قابلة للطي للأسواق الحارة يمكن تصنيعها محليًا بأقل تكلفة ممكنة مع الحفاظ على تجربة استخدام ممتازة.

---

# Business Goal

ليس مجرد بيع مظلة.

بل تصنيع منتج:

* High Margin
* Easy Manufacturing
* Universal
* قابل للتصدير
* لا يحتاج إلكترونيات
* مناسب للتجارة الإلكترونية

---

# Customer Problem

العميل يريد:

* حماية السيارة من الشمس
* تقليل حرارة المقصورة
* حماية الطلاء
* تركيب سريع
* إزالة سريعة
* حجم صغير
* سعر منخفض

ولا يريد:

* تركيب معقد
* وزن كبير
* أجزاء كثيرة
* أعطال
* منتجات رخيصة تنكسر

---

# Target Users

### Primary

* أصحاب السيارات الخاصة

---

### Secondary

* شركات تأجير السيارات

---

### Fleet

* شركات النقل

---

### Commercial

* معارض السيارات

---

### Export Markets

* GCC

* Egypt

* North Africa

* Australia

* Texas

---

# Primary Use Cases

✓ Parking at work

✓ Home parking

✓ Airport parking

✓ Long outdoor parking

✓ Beaches

✓ Desert

✓ Camping

---

# Functional Requirements

## FR-01

Deploy <10 sec

---

## FR-02

Fold <10 sec

---

## FR-03

Single person operation

---

## FR-04

Universal fit

---

## FR-05

No drilling

---

## FR-06

No permanent installation

---

## FR-07

Compact storage

---

## FR-08

Reusable

---

## FR-09

Stable under moderate wind

---

## FR-10

Easy replacement of damaged fabric

---

# Non Functional Requirements

Weight

<3 kg (Target)

---

Lifetime

> 3000 deployment cycles

---

Water resistance

High

---

UV Resistance

Excellent

---

Temperature

-10°C

to

70°C

---

Storage volume

Minimum possible

---

Noise

Very low

---

No rust

---

Washable

---

# Engineering Constraints

No electronics.

No motors.

No batteries.

No custom electronics.

Standard profiles.

Standard fasteners.

Minimal machining.

Minimal welding.

---

# Manufacturing Constraints

Must be manufacturable using:

Tube cutting

Tube bending

Sewing

Injection molding

Simple assembly

---

Avoid:

CNC-heavy production

Complex molds

Cast aluminum

Expensive tooling

---

# Business Constraints

Target retail should remain competitive with existing market offerings.

Target gross margin:

> 50%

Target assembly time:

<10 minutes

---

# Success Metrics

Deployment success

> 99%

---

Customer satisfaction

> 4.5/5

---

Failure rate

<2%

---

Warranty claims

<1%

---

Assembly defects

<1%

---

# Acceptance Criteria

Product can:

✅ Fit most sedans

✅ Fit most SUVs

✅ Fold repeatedly

✅ Survive heat

✅ Resist rain

✅ Be assembled without special tools

---

# KPIs

Manufacturing Cost

Weight

Deployment Time

Fold Time

Part Count

Assembly Time

Warranty Rate

Customer Rating

Gross Margin

Supplier Count

---

# Initial Risk Register

| Risk                    | Level  | Notes                   |
| ----------------------- | ------ | ----------------------- |
| Existing patents        | High   | Must investigate        |
| Wind instability        | High   | Major technical risk    |
| Fabric tearing          | Medium | Material selection      |
| Frame fatigue           | Medium | Joint design            |
| Universal compatibility | High   | Different vehicle sizes |
| Shipping cost           | Medium | Long folded tubes       |
| Injection mold cost     | Medium | Plastic joints          |
| Low-cost competitors    | High   | Strong market pressure  |

---

# Assumption Register

| Assumption                     | Confidence |
| ------------------------------ | ---------- |
| Market exists                  | High       |
| Manufacturing possible         | High       |
| Local suppliers available      | Medium     |
| Better design achievable       | Medium     |
| Cost can be reduced            | Medium     |
| Users accept manual deployment | High       |

---

# Decision Log

### Decision 001

No electronics.

Approved.

---

Decision 002

Manual deployment.

Approved.

---

Decision 003

Universal product.

Approved.

---

Decision 004

Mass production focus.

Approved.

---

Decision 005

Middle East optimized.

Approved.

---

# Unknowns

هذه أهم نقطة قبل أي تصميم.

حالياً لا نعرف:

* تكلفة المنتجات المنافسة الفعلية (BOM).
* تكلفة التصنيع المحلية مقارنة بالاستيراد.
* عدد وبراءات الاختراع السارية التي قد تمنع نسخ بعض آليات الفتح والطي.
* أكثر أسباب الشكاوى من العملاء (كسر المفاصل، ضعف مقاومة الرياح، صعوبة الطي، إلخ).
* أفضل خامات القماش والإطار من ناحية التكلفة مقابل الأداء.
* حجم السوق المستهدف ومعدلات الطلب في الأسواق الرئيسية.

---

# أهم الملاحظات الهندسية

بصفتي لجنة التطوير، أرى أن أكبر افتراض يجب تحديه هو أن **آلية المظلة (Umbrella Mechanism)** هي الحل الأمثل.

قد تكون هي:

* الأرخص.
* أو قد تكون السبب الرئيسي في:

  * كثرة القطع.
  * صعوبة التجميع.
  * الأعطال.
  * ارتفاع التكلفة.

في Stage 1 سأعتبر هذا **فرضية وليست حقيقة**، وسأبحث أيضًا عن حلول مستوحاة من:

* هياكل الخيام.
* المظلات العسكرية.
* آليات الـ Origami.
* أنظمة النشر القابلة للطي في التصوير والطيران والفضاء.
* هياكل الأثاث القابل للطي.

إذا وُجد حل يقلل عدد القطع والتكلفة مع الحفاظ على الأداء، فسأوصي به حتى لو كان مختلفًا تمامًا عن المنتجات الحالية.

---

# Stage 0 Exit Criteria

## مكتمل ✅

* Product Vision
* Business Goal
* Customer Problem
* Target Users
* Use Cases
* Functional Requirements
* Non-functional Requirements
* Engineering Constraints
* Manufacturing Constraints
* Business Constraints
* Success Metrics
* Acceptance Criteria
* KPIs
* Initial Risk Register
* Assumption Register
* Decision Log

---

# PMO Decision

**Stage 0 Status:** ✅ **PASSED**

**Confidence Level:** **90% (High)**

الـ10% المتبقية مرتبطة بغياب بيانات السوق وبراءات الاختراع وتكاليف التصنيع الفعلية، وهي من اختصاص Stage 1.

## Recommendation

**🟢 GO to Stage 1 – Discovery & Feasibility**

سيشمل ذلك:

1. بحث عالمي للسوق والمنافسين.
2. مراجعة براءات الاختراع (Patent Landscape).
3. تحليل هندسي عكسي للمنتجات الحالية.
4. البحث عن بدائل ميكانيكية أبسط من آلية المظلة التقليدية.
5. تقييم التصنيع المحلي وسلسلة التوريد.
6. إصدار تقرير **Go / Go with Conditions / Park / No-Go** قبل الانتقال إلى التصميم الهندسي.

---

## Gate Approval Record

| Field | Value |
|---|---|
| **Approval Date** | 2026-07-30 |
| **Approved By** | PMO Director |
| **Repository Version** | 1.0 |
| **Gate Status** | ✅ PASSED — GO to Stage 1 (Confidence: 90%) |
