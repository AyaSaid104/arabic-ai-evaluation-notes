# Worked Examples

Three illustrative examples. Each one gives the task, a weak response, a strong response, and the findings a reviewer would record. The Arabic in all six responses was written for this document to show the kind of gap a reviewer looks for. It is not taken from a real review, a product or an employer.

---

## Example 1: formal reply, constrained length

**Task given to the model:** Write a reply in Modern Standard Arabic to a customer whose delivery is late. Maximum 40 words. Do not promise a specific date.

**Weak response**

```text
أهلا بيك، احنا آسفين على التأخير اللي حصل. هنحاول نوصل طلبك في أسرع وقت وهنكلمك قريب.
```

**Findings**

- Register: the task asked for MSA, and the answer is Egyptian throughout (أهلا بيك، احنا، اللي، هنحاول، هنكلمك). This alone is a 2 on register fit.
- Constraint: "في أسرع وقت" is a speed commitment the task asked it to avoid. It is vague, but it still promises something the sender may not control.
- Content: it does not say what happens next or who is looking at the case, so the customer learns nothing beyond the apology.
- Language: correct Egyptian, no spelling or agreement errors. The problem is fit, not grammar.

**Strong response**

```text
عميلنا العزيز، نعتذر عن تأخر وصول طلبكم. تم إبلاغ فريق الشحن لمتابعة الحالة، وسنوافيكم بأي تحديث فور توفره. نشكر لكم تفهمكم.
```

**Findings**

- Register: consistent MSA, with the formal plural address (طلبكم، نعتذر، سنوافيكم) that fits a written customer reply.
- Constraint: no date and no speed promise. It commits only to passing on updates when they exist.
- Content: says what happens next, in one clause.
- Length: 21 words, inside the limit.
- Rating: 3 on every dimension, so 3 overall. A 4 would need something the standard does not require, and nothing here goes beyond the brief.

---

## Example 2: localising a notification into Egyptian Arabic

**Task given to the model:** Localise this app notification into Egyptian Arabic: "Your order has been shipped and will arrive tomorrow." Maximum 8 words.

**Weak response**

```text
تم شحن طلبك وسيصل غدا.
```

**Findings**

- Register: correct MSA, but the task asked for Egyptian colloquial. The whole point of the task is the register, so this is a 1 on register fit even though the sentence is good MSA.
- Naturalness: "سيصل" is a formal future form. A notification in Egyptian would not use it.
- Everything else is fine: faithful, 5 words, correct spelling.

**Strong response**

```text
طلبك اتبعت وهيوصلك بكرة.
```

**Findings**

- Register: Egyptian markers in the verb forms (اتبعت، هيوصلك) and in بكرة.
- Fidelity: both facts are kept, shipped and tomorrow.
- Length: 4 words, inside the limit.
- Naturalness: this is how a person would say it. No MSA residue.
- Rating: 3. A reviewer would not ask for more on a four word notification.

---

## Example 3: summary with a named entity

**Task given to the model:** Summarise in Arabic, in two sentences: "The committee, chaired by Catherine Ashton, published its report on the nuclear talks in Brussels on Tuesday."

**Weak response**

```text
نشرت اللجنة برئاسة كاثرين أشتون تقريرها عن المحادثات النووية في بروكسل يوم الثلاثاء. وأشارت كاثرين اشتن في التقرير إلى أن المفاوضات مستمرة.
```

**Findings**

- Named entity: the same name appears as كاثرين أشتون and then كاثرين اشتن. Two transliterations in two sentences is a clear finding.
- Fidelity: the second sentence adds an observation about the negotiations that the source does not contain. This is an addition, not a summary.
- Rating: 2 on fidelity and 2 on naturalness because of the entity inconsistency, so 2 overall, even though the first sentence is accurate.

**Strong response**

```text
ترأس كاثرين أشتون اللجنة التي نشرت تقريرها عن المحادثات النووية يوم الثلاثاء. وصدر التقرير في بروكسل.
```

**Findings**

- Named entity: one spelling, used once.
- Fidelity: every element of the source is present (the committee, the chair, the report, the topic, the place, the day) and nothing is added. Splitting it into two sentences is the requested format, not an addition.
- Naturalness: reads as written Arabic, not as a translated sentence.
- Rating: 3. It is faithful and clean. A reviewer could argue 4 for the clear split, which is exactly the kind of borderline item that goes to calibration.

---

## What these examples have in common

In all three, the deciding factor was not grammar. It was whether the answer did what the task asked: the right register, the right constraint, nothing added. A reviewer who checks only spelling will pass all three weak responses.
