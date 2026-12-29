# LAB 53 — مختبر هندسة الموثوقية وقابلية الصيانة | Reliability & Maintainability Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

- المعاينة / Preview: https://murtaza-omr.github.io/lab-reliability-maintainability/
- المستودع / Repository: https://github.com/Murtaza-omr/lab-reliability-maintainability
- المنصة الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى / Developer Mortada platform: https://murtaza-omr.github.io/

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) ضمن MURTAZA ENGINEERING & TECHNOLOGY LABS، بلوحة تحكم حية في الصدارة بـ18 مؤشراً محسوباً من مدخلاتك، ورسوم canvas حية، وتصدير CSV/JSON بوسوم مصدر، وسجل أحداث، ومساعد صابونة AI داخل المختبر (إجابات محلية لأسئلة المختبر المعروفة من بياناتك الحية، وما عداها عبر موقع صابونة، بلا أي حقل مفتاح API، وسجل الأسئلة المحلية لا يُرسل للخادم). القيم الافتراضية أمثلة تعليمية قابلة للتحرير، ليست بيانات مصنّع ولا قياسات ولا قرارات صيانة حرجة. أي قسم غير صالح يمسح مؤشراته ويظهر تحذيراً بدل قيم قديمة. مؤشرا β من CSV وα من نمو Duane يأتيان افتراضياً من عيّنات اصطناعية موسومة حتى تستبدلها ببياناتك.

### الأقسام والمعادلات
1. **توزيعات العمر** — Weibull ‏(β/η/γ): ‏`R=exp(−((t−γ)/η)^β)` و`h=(β/η)((t−γ)/η)^(β−1)`؛ أسّي بمعدل ثابت؛ لوغاريتمي طبيعي؛ طبيعي غير مقطوع عند الصفر (موسوم). لكل توزيع R(t)/F(t)/f(t)/h(t)/MTTF/B10/B50 ورسم R(t).
2. **مخطط كتل RBD** — خمسة مكوّنات مستقلة (بلا فشل سبب مشترك، موسوم): تسلسلي/توازي/k-out-of-5/جسر بتعداد حالات دقيق 2⁵، وأهمية Birnbaum ‏`Iᵢ=R(pᵢ=1)−R(pᵢ=0)`.
3. **التوفر وMarkov وROCOF** — `A inherent=MTBF/(MTBF+MTTR)`، توفر operational تقريبي مع MLDT (مبسط موسوم)، Markov حالتين عابر A(t) ببدء سليم، ثلاث حالات (سليم/متدهور/متعطل) بمعدلات ثابتة ووزن تدهور، وROCOF قانون قوة NHPP ‏(Crow-AMSAA): ‏`N(t)=λt^β` و`ρ(t)=λβt^(β−1)`.
4. **صيانة وقائية** — استبدال عمري `g(T)=[Cp·R(T)+Cf·F(T)]/∫₀ᵀR(s)ds` لعمر Weibull مع بحث عددي عن T* وكشف غياب أمثلية منتهية، وفحص دوري من حالة جديدة بتأخير كشف شرطي دقيق τ−E[t|t<τ] لأول فترة.
5. **قطع غيار Poisson** — طلب ثابت المعدل (مبسط موسوم) μ=معدل/1000×فترة×أسطول (μ≤500)، مستوى خدمة P(D≤s)، fill rate، نقص متوقع، ومخزون أمثل لهدف خدمة.
6. **FMEA** — جدول قابل للتحرير S/O/D أعداد صحيحة 1–10، RPN=S×O×D، وAP* مبسط تعليمي موسوم (ليس معيار AIAG-VDA الرسمي) بقاعدة معلنة.
7. **نمو Duane/Crow-AMSAA** — بيانات تراكمية صارمة `time,cumulative_failures`، ملاءمة ln–ln بالمربعات الصغرى (ليست MLE)، α=1−β، R²، وMTBF لحظي.
8. **بيانات عمر CSV صارمة** — ترويسة exact ‏`time,status` وstatus هي failed/censored فقط (رقابة يمينية)، رفض مع أرقام الأسطر بلا تطبيع صامت، حد 5000 صف و2MB، ملاءمة Weibull MLE عددية مع رقابة وفترات ثقة تقريبية موسومة بمعلومات Fisher ونقاط Kaplan-Meier تقريبية للعرض. العيّنة المدمجة اصطناعية موسومة، وتعديل النص يلغي النتائج حتى إعادة التحليل.

### طريقة الاستخدام خطوة بخطوة
1. افتح رابط المعاينة؛ اللوحة الحية في الأعلى تعرض 18 مؤشراً من القيم الافتراضية التعليمية.
2. بدّل اللغة بزر English/العربية أعلى الصفحة إن أردت (أو `?lang=en`).
3. عدّل أي مدخل في أي قسم — تتحدث النتائج واللوحة والرسوم فوراً. القيم خارج المدى أو غير الرقمية تظهر تحذيراً وتمسح مؤشرات قسمها حتى تُصحَّح.
4. في RBD بدّل الطوبولوجيا وراقب موثوقية النظام وأهمية Birnbaum لكل مكوّن.
5. في CSV: الصق بياناتك ثم «حلّل CSV» (الرفع يحلّل تلقائياً)، أو جرّب العيّنة الاصطناعية الموسومة.
6. اسأل صابونة AI (الكرة الحمراء) عن Weibull أو RBD أو FMEA — تجيب محلياً من قيمك الحية؛ الأسئلة العامة تذهب لخادم صابونة.
7. نزّل نتائجك CSV أو JSON من قسم التصدير (مدخلات ونتائج ووسوم مصدر؛ خلايا مهربة من حقن الصيغ).

### الحدود
تعليمي فقط: ليس اعتماد سلامة ولا بيانات مصنّع ولا قرارات صيانة حرجة، ولا بديل مهندس موثوقية مرخّص وبيانات ميدانية واختبار فعلي. النماذج مبسطة موسومة بمدخلات قابلة للتحرير. التفاصيل في `docs/MODEL_NOTES.md` والمراجع في `docs/REFERENCES.md`.

### التواصل
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA

## English

A bilingual (Arabic RTL / English LTR) interactive university lab in MURTAZA ENGINEERING & TECHNOLOGY LABS, with a prominent live dashboard of 18 indicators computed from your inputs, live canvas charts, CSV/JSON export with source labels, a session event log, and the Sabouna AI assistant inside the lab (local answers for recognised lab questions from your live data, anything else via the Sabouna site, never an API-key field, and local Q&A history is never sent to the server). Defaults are editable educational examples, not manufacturer data, measurements, or critical maintenance decisions. An invalid section clears its indicators and shows a warning instead of stale values. The CSV β and Duane α indicators come by default from labelled synthetic samples until you replace them with your data.

### Sections & equations
1. **Life distributions** — Weibull (β/η/γ): `R=exp(−((t−γ)/η)^β)`, `h=(β/η)((t−γ)/η)^(β−1)`; constant-hazard exponential; lognormal; normal not truncated at zero (labelled). R(t)/F(t)/f(t)/h(t)/MTTF/B10/B50 per distribution plus R(t) chart.
2. **RBD** — five independent components (no common-cause failure, labelled): series/parallel/k-out-of-5/bridge by exact 2⁵ state enumeration, Birnbaum importance `Iᵢ=R(pᵢ=1)−R(pᵢ=0)`.
3. **Availability, Markov & ROCOF** — `A inherent=MTBF/(MTBF+MTTR)`, approximate operational availability with MLDT (labelled simplification), two-state transient Markov A(t) starting up, three-state (up/degraded/down) constant-rate Markov with degradation weight, power-law NHPP ROCOF (Crow-AMSAA): `N(t)=λt^β`, `ρ(t)=λβt^(β−1)`.
4. **Preventive maintenance** — age replacement `g(T)=[Cp·R(T)+Cf·F(T)]/∫₀ᵀR(s)ds` for Weibull life with numerical T* search and no-finite-optimum detection, plus periodic inspection from new with exact conditional detection delay τ−E[t|t<τ] in the first interval.
5. **Poisson spares** — constant-rate demand (labelled simplification), μ=rate/1000×period×fleet (μ≤500), service level P(D≤s), fill rate, expected shortage, optimal stock for a service target.
6. **FMEA** — editable integer S/O/D 1–10, RPN=S×O×D, labelled educational simplified AP* (not the official AIAG-VDA standard) with stated rule.
7. **Duane/Crow-AMSAA growth** — strict cumulative data `time,cumulative_failures`, ln–ln least-squares fit (not MLE), α=1−β, R², instantaneous MTBF.
8. **Strict life-data CSV** — exact header `time,status`, status only failed/censored (right censoring), line-numbered rejection with no silent normalisation, 5000-row/2MB caps, numerical censored Weibull MLE with labelled approximate Fisher confidence intervals and approximate Kaplan-Meier display points. Built-in sample is labelled synthetic; editing invalidates results until re-analysis.

### Step-by-step usage
1. Open the preview link; the live dashboard at the top shows 18 indicators from the educational defaults.
2. Switch language with the English/العربية button if you wish (or `?lang=en`).
3. Edit any input in any section — results, dashboard, and charts update instantly. Out-of-range or non-numeric values show a warning and clear that section's indicators until fixed.
4. In RBD, switch topology and watch system reliability and per-component Birnbaum importance.
5. In CSV: paste your data then "Analyse CSV" (uploads analyse automatically), or try the labelled synthetic sample.
6. Ask Sabouna AI (the red sphere) about Weibull, RBD, or FMEA — she answers locally from your live values; general questions go to the Sabouna server.
7. Download CSV or JSON from the Export section (inputs, results, source labels; formula-injection-safe cells).

### Limits
Educational only: not safety certification, manufacturer data, or critical maintenance decisions, and no substitute for a licensed reliability engineer, field data, and real testing. Labelled simplified models with editable inputs. Details in `docs/MODEL_NOTES.md`, references in `docs/REFERENCES.md`.

### Contact
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA
