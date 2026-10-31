# 📖 جلسه اول: مقدمه و نمای کلی

## ۱.۱ — داستان از کجا شروع شد؟

بذارید با یک سؤال بنیادی شروع کنم:

> «اطلاعات فیزیکی است.» — رولف لانداوئر

این جمله قلب تمام این کتابه. یعنی چی؟ یعنی محاسبات و اطلاعات، مفاهیمی انتزاعی نیستند؛ روی سیستم‌های فیزیکی پیاده می‌شن و از قوانین فیزیک پیروی می‌کنن.

### چهار ریشه تاریخی:

۱. **مکانیک کوانتمی (۱۹۰۰–۱۹۳۰)**

پلانک، اینشتین، بور، هایزنبرگ، شرودینگر

- مشکل: فیزیک کلاسیک «فاجعه فرابنفش» و سقوط الکترون به هسته رو پیش‌بینی می‌کرد
- نتیجه: چارچوب ریاضی جدیدی برای توصیف طبیعت

۲. **علوم کامپیوتر (۱۹۳۶)**

- آلن تورینگ: مدل «ماشین تورینگ» $\to$ تعریف دقیق الگوریتم
- فون نویمان: معماری کامپیوترهای مدرن
- قانون مور: قدرت محاسباتی هر $\sim 2$ سال دو برابر می‌شه

۳. **نظریه اطلاعات (۱۹۴۸)**

- کلود شانون: تعریف ریاضی «اطلاعات»
- دو قضیه بنیادی: فشرده‌سازی و ارسال قابل‌اطمینان

۴. **رمزنگاری (۱۹۷۰)**

- دیفی-هلمن، رمزنگاری کلید عمومی
- RSA: امنیت مبتنی بر سختی تجزیه اعداد بزرگ

**نقطه تلاقی (۱۹۸۰–۱۹۹۴):**

---

## ۱.۲ — کیوبیت: واحد بنیادی

### بیت کلاسیک در مقابل کیوبیت:

- **بیت کلاسیک:** مثل یک سکه روی زمین — یا «شیر» ($1$) یا «خط» ($0$)
- **کیوبیت:** مثل سکه‌ای که در هوا می‌چرخه — می‌تونه همزمان ترکیبی از هر دو حالت باشه!

### ریاضیاتش:

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$$

که $\alpha$ و $\beta$ اعداد مختلط هستن و:

$$|\alpha|^2 + |\beta|^2 = 1$$

---

## ۱.۳ — چهار پدیده کوانتمی کلیدی

### ① برهم‌نهی (Superposition)

کیوبیت می‌تونه در ترکیب خطی $|0\rangle$ و $|1\rangle$ باشه. این به ما «موازی‌سازی کوانتمی» می‌ده.

### ② درهم‌تنیدگی (Entanglement)

حالت بل:

$$|\beta_{00}\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$$

دو کیوبیت چنان به هم وابسته‌ان که اندازه‌گیری یکی، **آناً** وضعیت اون یکی رو مشخص می‌کنه — حتی اگه سال‌های نوری از هم فاصله داشته باشن!

### ③ تداخل (Interference)

مثل امواج نور: مسیرهای محاسباتی می‌تونن همدیگه رو **تقویت** یا **حذف** کنن. این اصل طراحی الگوریتم‌های کوانتمیه.

### ④ عدم‌قطعیت در اندازه‌گیری

- نمی‌شه حالت کوانتمی رو بدون تغییر مشاهده کرد
- نمی‌شه از یک کیوبیت ناشناخته کپی گرفت (**قضیه عدم‌کلون‌سازی**)

---

## ۱.۵ — تلپورت کوانتمی (یک مثال شگفت‌انگیز)

آلیس می‌خواد حالت $|\psi\rangle$ رو به باب بفرسته، بدون اینکه خودش حالت رو بدونه!

**مراحل:**

1. آلیس و باب از قبل یک جفت درهم‌تنیده (EPR) دارن
2. آلیس روی کیوبیت خودش + نصف جفت EPR اندازه‌گیری می‌کنه
3. نتیجه (۲ بیت کلاسیک) رو به باب می‌فرسته
4. باب بر اساس اون ۲ بیت، عملیات مناسب رو انجام می‌ده
5. ✅ حالت $|\psi\rangle$ بازسازی می‌شه!

**نکته مهم:** این انتقال سریع‌تر از نور **نیست**، چون به ارتباط کلاسیک نیاز داره.

---

## ۲.۱.۱ — فضاهای برداری و نمادگذاری دیراک

### بردار چیست؟

در مکانیک کوانتمی، **حالت یک سیستم** با یک **بردار** در یک فضای برداری مختلط نمایش داده می‌شه.

فضای برداری اصلی ما: $\mathbb{C}^n$ — مجموعه تمام $n$-تایی‌های اعداد مختلط.

### نمادگذاری دیراک (Bra-Ket)

فیزیکدان‌ها به جای نوشتن بردارها به صورت ستونی، از نمادگذاری خاصی استفاده می‌کنن:

| نماد | نام | معنا |
|---|---|---|
| $\vert\psi\rangle$ | **کِت** (Ket) | بردار ستونی |
| $\langle\psi\vert$ | **برا** (Bra) | بردار سطری (مزدوج مختلط) |
| $\langle\phi\vert\psi\rangle$ | ضرب داخلی | عدد مختلط |
| $\vert\phi\rangle\langle\psi\vert$ | ضرب خارجی | عملگر (ماتریس) |

### مثال: کیوبیت

حالت یک کیوبیت:

$$|\psi\rangle = a|0\rangle + b|1\rangle$$

که در نمایش برداری:

$$|0\rangle = \begin{bmatrix}1\\0\end{bmatrix}, \quad |1\rangle = \begin{bmatrix}0\\1\end{bmatrix}$$

پس:

$$|\psi\rangle = \begin{bmatrix}a\\b\end{bmatrix}$$

و برا (بردار سطری متناظر):

$$\langle\psi| = \begin{bmatrix}a^* & b^*\end{bmatrix}$$

### پایه و استقلال خطی

- **پایه** (Basis): مجموعه‌ای از بردارها که هر بردار فضا رو می‌شه به صورت ترکیب خطی اون‌ها نوشت.
- **استقلال خطی**: هیچ برداری در مجموعه رو نمی‌شه به صورت ترکیب خطی بقیه نوشت.
- **بُعد** فضا: تعداد بردارهای پایه.

> 📌 برای کیوبیت: $\{|0\rangle, |1\rangle\}$ یک پایه متعامد یکا هست.

---

## ۲.۱.۲ — عملگرهای خطی و ماتریس‌ها

### تعریف عملگر خطی

عملگر خطی $A: V \to W$ تابعی هست که:

$$A\left(\sum_i a_i |v_i\rangle\right) = \sum_i a_i A|v_i\rangle$$

یعنی **خطی** باشه: جمع و ضرب اسکالر رو حفظ کنه.

### نمایش ماتریسی

هر عملگر خطی رو می‌شه با یک ماتریس نمایش داد. اگه $A|0\rangle$ و $A|1\rangle$ رو بدونیم، عمل $A$ روی هر برداری مشخصه.

**مثال:** گیت $X$ (معادل کوانتمی گیت NOT):

$$X|0\rangle = |1\rangle, \quad X|1\rangle = |0\rangle$$

نمایش ماتریسی:

$$X = \begin{bmatrix}0 & 1\\1 & 0\end{bmatrix}$$

---

## ۲.۱.۳ — ماتریس‌های پائولی ⭐

این چهار ماتریس **مهم‌ترین** ماتریس‌های کل کتاب هستن. حتماً حفظشون کنید:

$$\sigma_0 \equiv I = \begin{bmatrix}1 & 0\\0 & 1\end{bmatrix}$$

$$\sigma_1 \equiv X = \begin{bmatrix}0 & 1\\1 & 0\end{bmatrix}$$

$$\sigma_2 \equiv Y = \begin{bmatrix}0 & -i\\i & 0\end{bmatrix}$$

$$\sigma_3 \equiv Z = \begin{bmatrix}1 & 0\\0 & -1\end{bmatrix}$$

### تفسیر فیزیکی:

| ماتریس | نام | عمل روی کیوبیت |
|---|---|---|
| $X$ | بیت‌فلیپ | $\vert0\rangle \leftrightarrow \vert1\rangle$ |
| $Z$ | فازفلیپ | $\vert1\rangle \to -\vert1\rangle$ |
| $Y$ | بیت‌فلیپ + فازفلیپ | $Y = iXZ$ |
| $I$ | همانی | هیچ کاری نمی‌کنه |

### خواص مهم:

- هر چهار ماتریس **هرمیتی** هستن: $A^\dagger = A$
- هر چهار ماتریس **یکانی** هستن: $U^\dagger U = I$
- $X^2 = Y^2 = Z^2 = I$

---

## ۲.۱.۴ — ضرب داخلی

### تعریف

ضرب داخلی تابعی هست که دو بردار می‌گیره و یک عدد مختلط تولید می‌کنه:

$$\langle v|w\rangle = \sum_i v_i^* w_i$$

### خواص:

1. **خطی در آرگومان دوم**:

$$\langle v|(\lambda_1|w_1\rangle + \lambda_2|w_2\rangle) = \lambda_1\langle v|w_1\rangle + \lambda_2\langle v|w_2\rangle$$

2. **مزدوج-متقارن**: $\langle v|w\rangle = \langle w|v\rangle^*$

3. **مثبت معین**: $\langle v|v\rangle \ge 0$ و تساوی فقط وقتی $|v\rangle = 0$

### نرم و یکابودن

- **نرم**: $\|\,|v\rangle\,\| \equiv \sqrt{\langle v|v\rangle}$
- **بردار یکا**: $\|\,|v\rangle\,\| = 1$
- **متعامد**: $\langle v|w\rangle = 0$

> 📌 شرط نرمالیزاسیون حالت کوانتمی: $\langle\psi|\psi\rangle = 1$

### رابطه کاملیت (Completeness)

اگه $\{|i\rangle\}$ یک پایه متعامد یکا باشه:

$$\sum_i |i\rangle\langle i| = I$$

این رابطه **فوق‌العاده** پرکاربرده!

---

## ۲.۱.۵ — بردارهای ویژه و مقادیر ویژه

### تعریف

$|v\rangle$ **بردار ویژه** عملگر $A$ با **مقدار ویژه** $\lambda$ هست اگر:

$$A|v\rangle = \lambda|v\rangle$$

### مثال: بردارهای ویژه ماتریس‌های پائولی

**برای $X$:**

$$X|+\rangle = |+\rangle, \quad |+\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}$$

$$X|-\rangle = -|-\rangle, \quad |-\rangle = \frac{|0\rangle - |1\rangle}{\sqrt{2}}$$

**برای $Z$:**

$$Z|0\rangle = |0\rangle, \quad Z|1\rangle = -|1\rangle$$

---

## ۲.۱.۶ — الحاقی و عملگرهای هرمیتی

### الحاقی (Adjoint)

برای هر عملگر $A$، عملگر $A^\dagger$ وجود داره که:

$$(|v\rangle, A|w\rangle) = (A^\dagger|v\rangle, |w\rangle)$$

در نمایش ماتریسی: **ترانهاده + مزدوج مختلط**

$$\begin{bmatrix}1+3i & 2i\\1+i & 1-4i\end{bmatrix}^\dagger = \begin{bmatrix}1-3i & 1-i\\-2i & 1+4i\end{bmatrix}$$

### عملگر هرمیتی (خودالحاقی)

$$A^\dagger = A$$

**خواص مهم:**

- مقادیر ویژه **حقیقی** هستن
- بردارهای ویژه با مقادیر ویژه متفاوت، **متعامد** هستن
- همیشه **قطری‌پذیر** هستن (تجزیه طیفی)

### تجزیه طیفی (Spectral Decomposition)

هر عملگر نرمال $M$ رو می‌شه نوشت:

$$M = \sum_i \lambda_i |i\rangle\langle i|$$

که $\lambda_i$ مقادیر ویژه و $|i\rangle$ بردارهای ویژه متعامد هستن.

### عملگر یکانی (Unitary)

$$U^\dagger U = UU^\dagger = I$$

**خواص:**

- ضرب داخلی رو حفظ می‌کنه: $\langle Uv|Uw\rangle = \langle v|w\rangle$
- مقادیر ویژه روی دایره واحد هستن: $|\lambda| = 1$
- معکوس‌پذیره: $U^{-1} = U^\dagger$

> 🎯 **نکته کلیدی:** تحول زمانی سیستم‌های بسته کوانتمی **یکانی** هست!

---

## ۲.۱.۷ — ضرب تنسوری ⭐

### تعریف

ضرب تنسوری راهی برای **ساختن فضاهای بزرگ‌تر** از فضاهای کوچک‌تره:

$$|v\rangle \otimes |w\rangle \equiv |v\rangle|w\rangle \equiv |vw\rangle$$

اگه $V$ بُعد $m$ و $W$ بُعد $n$ داشته باشه، $V \otimes W$ بُعد $mn$ داره.

### مثال: دو کیوبیت

$$|01\rangle = |0\rangle \otimes |1\rangle = \begin{bmatrix}1\\0\end{bmatrix} \otimes \begin{bmatrix}0\\1\end{bmatrix} = \begin{bmatrix}0\\1\\0\\0\end{bmatrix}$$

### ضرب تنسوری عملگرها

$$(A \otimes B)(|v\rangle \otimes |w\rangle) = A|v\rangle \otimes B|w\rangle$$

### ضرب کرونکر (نمایش ماتریسی)

$$A \otimes B = \begin{bmatrix}A_{11}B & A_{12}B & \cdots\\A_{21}B & A_{22}B & \cdots\\\vdots & \vdots & \ddots\end{bmatrix}$$

**مثال:**

$$X \otimes Z = \begin{bmatrix}0\cdot Z & 1\cdot Z\\1\cdot Z & 0\cdot Z\end{bmatrix} = \begin{bmatrix}0&0&1&0\\0&0&0&-1\\1&0&0&0\\0&-1&0&0\end{bmatrix}$$

> ⚠️ ضرب تنسوری **جابجایی‌پذیر نیست**: $A \otimes B \ne B \otimes A$ (به طور کلی)

---

## ۲.۱.۹ — جابجایی‌گر و پادجابجایی‌گر

### جابجایی‌گر (Commutator)

$$[A,B] \equiv AB - BA$$

اگه $[A,B] = 0$، می‌گیم $A$ و $B$ **جابجایی‌پذیر** هستن.

### روابط جابجایی پائولی:

$$[X,Y] = 2iZ, \quad [Y,Z] = 2iX, \quad [Z,X] = 2iY$$

### پادجابجایی‌گر (Anti-commutator)

$$\{A,B\} \equiv AB + BA$$

### روابط پادجابجایی پائولی:

$$\{\sigma_i,\sigma_j\} = 0 \quad (i \ne j), \quad \sigma_i^2 = I$$

### قضیه مهم: قطری‌سازی همزمان

> دو عملگر هرمیتی $A$ و $B$ **همزمان قطری‌پذیر** هستن اگر و فقط اگر $[A,B] = 0$.

---

## ۲.۲ — اصول موضوعه مکانیک کوانتمی 🏛️

حالا می‌رسیم به **قلب** مکانیک کوانتمی: چهار اصل موضوعه.

---

### اصل ۱: فضای حالت

> **به هر سیستم فیزیکی منزوی، یک فضای هیلبرت (فضای برداری مختلط با ضرب داخلی) نسبت داده می‌شه که فضای حالت نامیده می‌شه. سیستم به طور کامل با بردار حالت خود توصیف می‌شه که یک بردار یکا در این فضاست.**

برای کیوبیت: فضای هیلبرت دو بُعدی $\mathbb{C}^2$ با پایه $\{|0\rangle, |1\rangle\}$.

حالت کلی:

$$|\psi\rangle = a|0\rangle + b|1\rangle, \quad |a|^2 + |b|^2 = 1$$

---

### اصل ۲: تحول زمانی

> **تحول یک سیستم کوانتمی بسته با یک تبدیل یکانی توصیف می‌شه.**

$$|\psi'\rangle = U|\psi\rangle$$

نسخه پیوسته (معادله شرودینگر):

$$i\hbar\frac{d|\psi\rangle}{dt} = H|\psi\rangle$$

که $H$ **هامیلتونی** سیستم هست (عملگر هرمیتی).

حل معادله شرودینگر:

$$|\psi(t_2)\rangle = \exp\left[-\frac{iH(t_2-t_1)}{\hbar}\right]|\psi(t_1)\rangle$$

> 📌 **نکته مهم:** یکانی بودن $U$ تضمین می‌کنه که احتمال کل همیشه ۱ بمونه!

---

### اصل ۳: اندازه‌گیری 📏

> **اندازه‌گیری کوانتمی با مجموعه‌ای از عملگرهای اندازه‌گیری $\{M_m\}$ توصیف می‌شه.**

اگه حالت سیستم قبل از اندازه‌گیری $|\psi\rangle$ باشه:

**احتمال نتیجه $m$:**

$$p(m) = \langle\psi|M_m^\dagger M_m|\psi\rangle$$

**حالت پس از اندازه‌گیری:**

$$\frac{M_m|\psi\rangle}{\sqrt{\langle\psi|M_m^\dagger M_m|\psi\rangle}}$$

**شرط کاملیت:**

$$\sum_m M_m^\dagger M_m = I$$

### مثال: اندازه‌گیری در پایه محاسباتی

$$M_0 = |0\rangle\langle0|, \quad M_1 = |1\rangle\langle1|$$

برای $|\psi\rangle = a|0\rangle + b|1\rangle$:

- احتمال نتیجه ۰: $|a|^2$ $\to$ حالت پس از اندازه‌گیری: $|0\rangle$
- احتمال نتیجه ۱: $|b|^2$ $\to$ حالت پس از اندازه‌گیری: $|1\rangle$

---

### اندازه‌گیری تصویری (Projective Measurement)

حالت خاص مهم: اندازه‌گیری یک **مشاهده‌پذیر** (observable) $M$:

$$M = \sum_m mP_m$$

- $m$: مقادیر ویژه (نتایج ممکن)
- $P_m$: تصویرگر روی فضای ویژه متناظر

**احتمال نتیجه $m$:**

$$p(m) = \langle\psi|P_m|\psi\rangle$$

**حالت پس از اندازه‌گیری:**

$$\frac{P_m|\psi\rangle}{\sqrt{p(m)}}$$

**میانگین اندازه‌گیری:**

$$E(M) = \langle\psi|M|\psi\rangle$$

**انحراف معیار:**

$$[\Delta(M)]^2 = \langle M^2\rangle - \langle M\rangle^2$$

---

### اصل ۴: سیستم‌های ترکیبی

> **فضای حالت یک سیستم فیزیکی ترکیبی، ضرب تنسوری فضاهای حالت اجزاست.**

اگه سیستم ۱ در حالت $|\psi_1\rangle$ و سیستم ۲ در حالت $|\psi_2\rangle$ باشه:

$$|\psi_{\text{total}}\rangle = |\psi_1\rangle \otimes |\psi_2\rangle$$

### درهم‌تنیدگی (Entanglement)

حالت بل:

$$|\beta_{00}\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$$

این حالت رو **نمی‌شه** به صورت $|a\rangle|b\rangle$ نوشت! (در جلسه اول ثابت کردیم)

> 🎯 حالت‌هایی که قابل نوشتن به صورت ضرب تنسوری نیستن، **درهم‌تنیده** نامیده می‌شن.

---

### تفکیک حالت‌های کوانتمی

**قضیه مهم:** حالت‌های **متعامد** قابل تفکیک مطمئن هستن، ولی حالت‌های **غیرمتعامد** نیستن!

مثلاً $|0\rangle$ و $\frac{|0\rangle + |1\rangle}{\sqrt{2}}$ رو نمی‌شه با قطعیت از هم تشخیص داد.

---

### فاز: سراسری و نسبی

**فاز سراسری:** $e^{i\theta}|\psi\rangle$ — هیچ اثر مشاهده‌پذیری نداره، پس نادیده گرفته می‌شه.

**فاز نسبی:** تفاوت فاز بین دامنه‌های مختلف — **مشاهده‌پذیره!**

مثال:

$$\frac{|0\rangle + |1\rangle}{\sqrt{2}} \ne \frac{|0\rangle - |1\rangle}{\sqrt{2}}$$

این دو حالت در پایه $\{|+\rangle, |-\rangle\}$ متفاوت هستن!


## 🎓 بخش اول: تدریس مفاهیم (طبق کتاب نیلسن)

### 📌 اصل اول: فضای حالت (State Space)

> **Postulate 1:** به هر سیستم فیزیکی مجزا (Isolated)، یک فضای هیلبرت (فضای برداری مختلط با ضرب داخلی) نسبت داده می‌شود که به آن «فضای حالت» می‌گویند. حالت کامل سیستم توسط یک بردار واحد (Unit Vector) در این فضا توصیف می‌شود.

**توضیح استاد:** یعنی چه؟ یعنی هر چیزی در کوانتوم (یک الکترون، یک فوتون، یا یک کیوبیت) در یک فضای هیلبرت زندگی می‌کند. برای ساده‌ترین سیستم کوانتومی، یعنی یک **کیوبیت (Qubit)**، فضای هیلبرت ما دو بعدی است ($\mathbb{C}^2$). ما یک پایه یکامتعامد (Orthonormal Basis) برای آن انتخاب می‌کنیم و نام آن‌ها را $|0\rangle$ و $|1\rangle$ می‌گذاریم. هر حالت کوانتومی $|\psi\rangle$ ترکیبی خطی (برهم‌نهی یا Superposition) از این دو پایه است:

$$
|\psi\rangle=\alpha|0\rangle+\beta|1\rangle
$$

چون طبق اصل اول، بردار حالت باید **نرمال** (واحد) باشد، پس باید شرط زیر را برآورده کند:

$$
\langle\psi|\psi\rangle=|\alpha|^2+|\beta|^2=1
$$

این یعنی احتمال کل پیدا کردن سیستم در هر حالتی برابر با ۱ است.

### 📌 اصل دوم: تحول (Evolution)

> **Postulate 2:** تحول یک سیستم کوانتومی بسته در طول زمان، توسط یک تبدیل یکانی (Unitary Transformation) توصیف می‌شود. اگر حالت سیستم در زمان $t_1$ برابر با $|\psi\rangle$ باشد، حالت آن در زمان $t_2$ برابر خواهد بود با:
>
> $$
> |\psi'\rangle=U|\psi\rangle
> $$
>
> که در آن $U$ یک عملگر یکانی است ($U^\dagger U=I$).

**توضیح استاد:** چرا تحول باید یکانی باشد؟ چون در فیزیک، «احتمالات» نباید در طول زمان از بین بروند یا خلق شوند. عملگر یکانی $U$ دقیقاً همان کاری را می‌کند که زاویه و طول بردارها را حفظ می‌کند. در محاسبات کوانتومی، ما به این عملگرهای یکانی می‌گوییم **گیت (Gate)**. کتاب نیلسن در این بخش چند گیت معروف را معرفی می‌کند:

1. **گیت پائولی-X (یا همان NOT کلاسیک):**

$$
X=\begin{pmatrix}0&1\\1&0\end{pmatrix}
$$

(جای $|0\rangle$ و $|1\rangle$ را عوض می‌کند).

2. **گیت پائولی-Z:**

$$
Z=\begin{pmatrix}1&0\\0&-1\end{pmatrix}
$$

(فقط فاز $|1\rangle$ را قرینه می‌کند).

3. **گیت هادامارد (Hadamard - H):** این گیت شاهکار است! چون حالت پایه $|0\rangle$ را به برهم‌نهی مساوی تبدیل می‌کند:

$$
H=\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}
$$

---

## 📝 بخش دوم: حل تمرینات کتاب نیلسن (فصل ۲)

حالا که مفاهیم را یاد گرفتیم، نوبت به حل تمرینات این بخش از کتاب نیلسن می‌رسد تا مطمئن شویم مطلب را کامل یاد گرفته‌اید. (من این تمرینات را روی تخته کلاس برایتان حل می‌کنم).

### ✏️ تمرین ۲.۵۱ (نیلسن)

**سوال:** ثابت کنید گیت هادامارد $H$ یکانی است.

**حل:** برای اینکه ثابت کنیم $H$ یکانی است، باید نشان دهیم $H^\dagger H=I$. چون درایه‌های ماتریس $H$ همگی حقیقی هستند، پس $H^\dagger=H^T=H$ (ماتریس متقارن است). پس باید $H^2$ را محاسبه کنیم:

$$
H^\dagger H=H^2
=\left(\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}\right)
\left(\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}\right)
$$

$$
=\frac{1}{2}\begin{pmatrix}
(1)(1)+(1)(1) & (1)(1)+(1)(-1)\\
(1)(1)+(-1)(1) & (1)(1)+(-1)(-1)
\end{pmatrix}
=\frac{1}{2}\begin{pmatrix}2&0\\0&2\end{pmatrix}
=\begin{pmatrix}1&0\\0&1\end{pmatrix}=I
$$

✅ **اثبات شد که $H$ یکانی است.**

---

### ✏️ تمرین ۲.۵۲ (نیلسن)

**سوال:** ثابت کنید $H^2=I$.

**حل:** این دقیقاً همان محاسبه‌ای بود که در تمرین ۲.۵۱ انجام دادیم!

**مفهوم فیزیکی:** این تمرین یک نکته بسیار مهم را به ما می‌گوید: اگر شما یک کیوبیت را دو بار پشت سر هم از گیت هادامارد عبور دهید، به حالت اول خودش برمی‌گردد. هادامارد مثل یک آینه است؛ یک بار عبور دادن، حالت را در فضای برهم‌نهی می‌اندازد، و عبور دوم، آن را به حالت پایه برمی‌گرداند.

---

### ✏️ تمرین ۲.۵۳ (نیلسن)

**سوال:** مقادیر ویژه (Eigenvalues) و بردارهای ویژه (Eigenvectors) گیت هادامارد $H$ را بیابید.

**حل:** برای یافتن مقادیر ویژه، باید معادله مشخصه $\det(H-\lambda I)=0$ را حل کنیم:

$$
\det\begin{pmatrix}
\frac{1}{\sqrt{2}}-\lambda & \frac{1}{\sqrt{2}}\\[4pt]
\frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}}-\lambda
\end{pmatrix}=0
$$

$$
\left(\frac{1}{\sqrt{2}}-\lambda\right)
\left(-\frac{1}{\sqrt{2}}-\lambda\right)
-\left(\frac{1}{\sqrt{2}}\right)\left(\frac{1}{\sqrt{2}}\right)=0
$$

$$
\lambda^2-\frac{1}{2}-\frac{1}{2}=0
\;\Longrightarrow\;
\lambda^2-1=0
\;\Longrightarrow\;
\lambda=\pm 1
$$

پس مقادیر ویژه **$+1$** و **$-1$** هستند.

حالا بردارهای ویژه را پیدا می‌کنیم:

**برای $\lambda=+1$:**

$$
H|v\rangle=|v\rangle
\;\Longrightarrow\;
\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}
\begin{pmatrix}x\\y\end{pmatrix}
=\begin{pmatrix}x\\y\end{pmatrix}
$$

$$
x+y=\sqrt{2}x
\;\Longrightarrow\;
y=(\sqrt{2}-1)x
$$

_(صبر کنید، بیایید از نمادگذاری دیراک استفاده کنیم که نیلسن دوست دارد!)_

می‌دانیم:

$$
H|0\rangle=\frac{|0\rangle+|1\rangle}{\sqrt{2}}=|+\rangle
$$

و

$$
H|1\rangle=\frac{|0\rangle-|1\rangle}{\sqrt{2}}=|-\rangle
$$

اگر حالت $|+\rangle$ را در $H$ قرار دهیم:

$$
H|+\rangle
=H\left(\frac{|0\rangle+|1\rangle}{\sqrt{2}}\right)
=\frac{H|0\rangle+H|1\rangle}{\sqrt{2}}
=\frac{|+\rangle+|-\rangle}{\sqrt{2}}
=|0\rangle
$$

پس بردار ویژه متناظر با $\lambda=+1$ همان حالت **$|+\rangle=\frac{1}{\sqrt{2}}(|0\rangle+|1\rangle)$** است.

**برای $\lambda=-1$:** به همین ترتیب، بردار ویژه متناظر حالت **$|-\rangle=\frac{1}{\sqrt{2}}(|0\rangle-|1\rangle)$** است.

✅ **پاسخ نهایی:** مقادیر ویژه $+1$ و $-1$ هستند و بردارهای ویژه به ترتیب $|+\rangle$ و $|-\rangle$ می‌باشند.

---

### ✏️ تمرین ۲.۵۴ (نیلسن)

**سوال:** فرض کنید $A$ و $B$ عملگرهای هرمیتی جابجاپذیر باشند (یعنی $[A,B]=AB-BA=0$). ثابت کنید که $e^Ae^B=e^{A+B}$.

**حل:** این یک تمرین بسیار مهم در ریاضیات کوانتومی است. چون $A$ و $B$ جابجا می‌شوند ($AB=BA$)، ما می‌توانیم دقیقاً مثل اعداد معمولی از **بسط تیلور (نمایی)** و **دو جمله‌ای نیوتن** استفاده کنیم.

بسط تیلور برای $e^A$ و $e^B$:

$$
e^A=I+A+\frac{A^2}{2!}+\frac{A^3}{3!}+\dots
$$

$$
e^B=I+B+\frac{B^2}{2!}+\frac{B^3}{3!}+\dots
$$

حالا این دو را در هم ضرب می‌کنیم. جمله درجه دوم (توان ۲) در حاصل‌ضرب این دو سری برابر است با:

$$
\frac{A^2}{2}+AB+\frac{B^2}{2}
$$

چون $AB=BA$، می‌توانیم بنویسیم $AB=\frac{1}{2}(AB+BA)$. پس جمله درجه دوم می‌شود:

$$
\frac{1}{2}(A^2+2AB+B^2)=\frac{(A+B)^2}{2!}
$$

همین استدلال برای تمام جملات درجه $n$ برقرار است (چون هر بار که $A$ و $B$ جابجا می‌شوند، فرم دو جمله‌ای نیوتن برای $(A+B)^n$ شکل می‌گیرد). بنابراین:

$$
e^Ae^B=\sum_{n=0}^{\infty}\frac{(A+B)^n}{n!}=e^{A+B}
$$

✅ **اثبات کامل شد.**

_(نکته استاد: اگر $A$ و $B$ جابجا نمی‌شدند، این فرمول برقرار نبود و باید از فرمول پیچیده‌تر Baker-Campbell-Hausdorff استفاده می‌کردیم!)_

---

## 🎯 جمع‌بندی کلاس امروز

امروز ما پل ارتباطی بین ریاضیات (جلسات قبل) و فیزیک کوانتوم (کتاب نیلسن) را زدیم. یاد گرفتیم که حالت‌های کوانتومی بردارهایی در فضای هیلبرت هستند (اصل ۱) و تحول آن‌ها توسط ماتریس‌های یکانی انجام می‌شود (اصل ۲). ما همچنین قدرت گیت هادامارد را در ایجاد برهم‌نهی و یافتن مقادیر ویژه آن را تمرین کردیم.

**تکلیف جلسه بعد:** آیا آماده‌اید که وارد **اصل سوم (اندازه‌گیری / Measurement)** شویم؟ جایی که قرار است بفهمیم چرا در کوانتوم وقتی چیزی را اندازه می‌گیریم، حالت سیستم «فرو می‌ریزد» (Collapse) و همه چیز احتمالاتی می‌شود!

اگر سوالی در مورد حل تمرینات یا مفاهیم تدریس شده دارید بپرسید، در غیر این صورت بگویید تا **اصل سوم و چهارم** را استارت بزنیم. 🚀

---

> **درخواست کاربر:** بریم سراغ اصل سوم و چهارم.

---

# 🎓 ادامه کلاس: اصل سوم و چهارم مکانیک کوانتومی

سلام مجدد! خیلی خوشحالم که آماده‌اید. ما الان در بخش **۲.۲.۳ تا ۲.۲.۸ کتاب نیلسن** هستیم. تخته را پاک می‌کنیم و می‌نویسیم:

---

## 📌 اصل سوم: اندازه‌گیری کوانتومی (Postulate 3)

> **Postulate 3:** اندازه‌گیری‌های کوانتومی با مجموعه‌ای از **عملگرهای اندازه‌گیری** $\{M_m\}$ توصیف می‌شوند که روی فضای حالت سیستم اندازه‌گیری‌شونده عمل می‌کنند. اندیس $m$ به نتایج ممکن اندازه‌گیری اشاره دارد. اگر حالت سیستم درست قبل از اندازه‌گیری $|\psi\rangle$ باشد، احتمال وقوع نتیجه $m$ برابر است با:
>
> $$
> p(m)=\langle\psi|M_m^\dagger M_m|\psi\rangle
> $$
>
> و حالت سیستم پس از اندازه‌گیری:
>
> $$
> \frac{M_m|\psi\rangle}{\sqrt{\langle\psi|M_m^\dagger M_m|\psi\rangle}}
> $$
>
> عملگرهای اندازه‌گیری در رابطه **کاملیت** صدق می‌کنند:
>
> $$
> \sum_m M_m^\dagger M_m=I
> $$

### 🧑‍🏫 توضیح استاد

این اصل قلب تپنده کوانتوم است! چرا؟ چون تنها راه ارتباط ما با دنیای کوانتومی، **اندازه‌گیری** است. سه نکته کلیدی:

**۱. اندازه‌گیری تصادفی است:** برخلاف فیزیک کلاسیک، نتیجه از پیش مشخص نیست؛ فقط احتمالات را می‌دانیم.

**۲. اندازه‌گیری حالت را تغییر می‌دهد (فروپاشی):** این همان چیزی است که به آن **فروپاشی تابع موج** می‌گویند.

**۳. رابطه کاملیت = پایستگی احتمال:** چون $\sum_m p(m)=1$ باید برقرار باشد.

### 🔍 مثال مهم: اندازه‌گیری یک کیوبیت در پایه محاسباتی

فرض کنید $|\psi\rangle=a|0\rangle+b|1\rangle$. دو عملگر اندازه‌گیری داریم:

$$
M_0=|0\rangle\langle0|,\qquad M_1=|1\rangle\langle1|
$$

**بررسی کاملیت:**

$$
M_0^\dagger M_0+M_1^\dagger M_1=|0\rangle\langle0|+|1\rangle\langle1|=I \quad \checkmark
$$

**احتمال نتیجه ۰:**

$$
p(0)=\langle\psi|M_0^\dagger M_0|\psi\rangle
=\langle\psi|M_0|\psi\rangle
=|a|^2
$$

چون $M_0^2=M_0$ (پروژکتور است). به همین ترتیب $p(1)=|b|^2$.

**حالت پس از اندازه‌گیری:**

$$
\frac{M_0|\psi\rangle}{\sqrt{p(0)}}=\frac{a|0\rangle}{|a|}\approx |0\rangle
$$

یعنی حالت به $|0\rangle$ **فرو می‌پاشد**! 🎯

---

## 📌 اصل چهارم: سیستم‌های ترکیبی (Postulate 4)

> **Postulate 4:** فضای حالت یک سیستم فیزیکی ترکیبی، **حاصل‌ضرب تانسوری** فضاهای حالت اجزای تشکیل‌دهنده است. اگر سیستم‌های ۱ تا $n$ به ترتیب در حالت‌های $|\psi_1\rangle,\dots,|\psi_n\rangle$ باشند، حالت کل سیستم:
>
> $$
> |\psi_1\rangle\otimes|\psi_2\rangle\otimes\cdots\otimes|\psi_n\rangle
> $$

### 🧑‍🏫 توضیح استاد

این اصل دو پیامد شگفت‌انگیز دارد:

1. **رشد نمایی فضای حالت:** $n$ کیوبیت $\to$ فضای $2^n$ بعدی.

2. **درهم‌تنیدگی:** حالت‌هایی که **نمی‌توان** آن‌ها را به صورت ضرب نوشت!

---

## ✏️ حل تمرینات کتاب نیلسن

### 📝 تمرین ۲.۵۷: اندازه‌گیری‌های آبشاری معادل یک اندازه‌گیری هستند

**سوال:** نشان دهید اندازه‌گیری با عملگرهای $\{L_l\}$ و سپس $\{M_m\}$ معادل یک اندازه‌گیری با عملگرهای $N_{lm}=M_mL_l$ است.

**حل:**

فرض کنید حالت اولیه $|\psi\rangle$ است. در اندازه‌گیری اول، نتیجه $l$ با احتمال $\langle\psi|L_l^\dagger L_l|\psi\rangle$ به دست می‌آید و حالت می‌شود:

$$
|\psi_l\rangle=\frac{L_l|\psi\rangle}{\sqrt{\langle\psi|L_l^\dagger L_l|\psi\rangle}}
$$

در اندازه‌گیری دوم، نتیجه $m$ با احتمال شرطی:

$$
p(m|l)=\frac{\langle\psi|L_l^\dagger M_m^\dagger M_mL_l|\psi\rangle}
{\langle\psi|L_l^\dagger L_l|\psi\rangle}
$$

احتمال توأم:

$$
p(l,m)=p(m|l)\cdot p(l)
=\langle\psi|L_l^\dagger M_m^\dagger M_mL_l|\psi\rangle
=\langle\psi|N_{lm}^\dagger N_{lm}|\psi\rangle
\quad \checkmark
$$

**بررسی کاملیت:**

$$
\sum_{l,m}N_{lm}^\dagger N_{lm}
=\sum_l L_l^\dagger\left(\sum_m M_m^\dagger M_m\right)L_l
=\sum_l L_l^\dagger L_l=I
\quad \checkmark
$$

**حالت پس از اندازه‌گیری:**

$$
\frac{M_mL_l|\psi\rangle}{\sqrt{p(l,m)}}
=\frac{N_{lm}|\psi\rangle}{\sqrt{\langle\psi|N_{lm}^\dagger N_{lm}|\psi\rangle}}
\quad \checkmark
$$

✅ اثبات کامل شد.

---

### 📝 تمرین ۲.۵۸: اندازه‌گیری در حالت ویژه

**سوال:** اگر سیستم در حالت ویژه $|\psi\rangle$ از مشاهده‌پذیر $M$ با مقدار ویژه $m$ باشد، مقدار میانگین و انحراف معیار چیست؟

**حل:**

چون $M|\psi\rangle=m|\psi\rangle$:

**مقدار میانگین:**

$$
\langle M\rangle=\langle\psi|M|\psi\rangle=m\langle\psi|\psi\rangle=m
$$

**انحراف معیار:**

$$
[\Delta(M)]^2=\langle M^2\rangle-\langle M\rangle^2
$$

$$
\langle M^2\rangle=\langle\psi|M^2|\psi\rangle=m^2
$$

$$
[\Delta(M)]^2=m^2-m^2=0
\;\Longrightarrow\;
\Delta(M)=0
$$

✅ نتیجه: در حالت ویژه، اندازه‌گیری **قطعاً** مقدار $m$ را می‌دهد، با پراکندگی صفر. این همان چیزی است که به آن «حالت معین» می‌گوییم.

---

### 📝 تمرین ۲.۵۹: میانگین و انحراف معیار $X$ در حالت $|0\rangle$

**حل:**

$$
\langle X\rangle=\langle0|X|0\rangle=\langle0|1\rangle=0
$$

$$
\langle X^2\rangle=\langle0|X^2|0\rangle=\langle0|I|0\rangle=1
$$

$$
\Delta(X)=\sqrt{\langle X^2\rangle-\langle X\rangle^2}=\sqrt{1-0}=1
$$

✅ تفسیر فیزیکی: در حالت $|0\rangle$، اندازه‌گیری $X$ با احتمال مساوی $+1$ یا $-1$ می‌دهد، پس میانگین صفر و پراکندگی بیشینه است. این با اصل عدم قطعیت هایزنبرگ سازگار است (چون $|0\rangle$ حالت ویژه $Z$ است، $X$ کاملاً نامعین است).

---

### 📝 تمرین ۲.۶۰: مقادیر ویژه و پروژکتورهای $\vec v\cdot\vec\sigma$

**سوال:** نشان دهید $\vec v\cdot\vec\sigma$ مقادیر ویژه $\pm1$ دارد و پروژکتورها $P_\pm=\frac{I\pm\vec v\cdot\vec\sigma}{2}$ هستند.

**حل:**

**گام ۱:** چون $\vec v$ بردار واحد است و $(\vec v\cdot\vec\sigma)^2=I$ (از تمرین ۴.۵):

اگر $(\vec v\cdot\vec\sigma)|\psi\rangle=\lambda|\psi\rangle$، آنگاه:

$$
(\vec v\cdot\vec\sigma)^2|\psi\rangle=\lambda^2|\psi\rangle=|\psi\rangle
\;\Longrightarrow\;
\lambda=\pm1
$$

**گام ۲:** بررسی پروژکتورها:

$$
P_++P_-=\frac{I+\vec v\cdot\vec\sigma}{2}+\frac{I-\vec v\cdot\vec\sigma}{2}=I
\quad \checkmark
$$

$$
P_+^2=\frac{(I+\vec v\cdot\vec\sigma)^2}{4}
=\frac{I+2\vec v\cdot\vec\sigma+I}{4}
=\frac{I+\vec v\cdot\vec\sigma}{2}=P_+
\quad \checkmark
$$

$$
P_+P_-=\frac{(I+\vec v\cdot\vec\sigma)(I-\vec v\cdot\vec\sigma)}{4}
=\frac{I-(\vec v\cdot\vec\sigma)^2}{4}=0
\quad \checkmark
$$

**گام ۳:** بررسی عمل پروژکتور:

$$
(\vec v\cdot\vec\sigma)P_+
=(\vec v\cdot\vec\sigma)\frac{I+\vec v\cdot\vec\sigma}{2}
=\frac{\vec v\cdot\vec\sigma+I}{2}=P_+
\quad \checkmark
$$

✅ پس $P_+$ پروژکتور روی فضای ویژه با مقدار $+1$ و $P_-$ برای $-1$ است.

---

### 📝 تمرین ۲.۶۱: احتمال $+1$ برای اندازه‌گیری $\vec v\cdot\vec\sigma$ روی $|0\rangle$

**حل:**

$$
p(+)=\langle0|P_+|0\rangle
=\langle0|\frac{I+\vec v\cdot\vec\sigma}{2}|0\rangle
=\frac{1+\langle0|\vec v\cdot\vec\sigma|0\rangle}{2}
$$

حالا:

$$
\langle0|\vec v\cdot\vec\sigma|0\rangle
=v_x\langle0|X|0\rangle+v_y\langle0|Y|0\rangle+v_z\langle0|Z|0\rangle
=v_z
$$

چون $\langle0|X|0\rangle=\langle0|Y|0\rangle=0$ و $\langle0|Z|0\rangle=1$.

$$
p(+)=\frac{1+v_z}{2}=\cos^2(\theta/2)
$$

**حالت پس از اندازه‌گیری (اگر نتیجه $+1$ باشد):**

$$
\frac{P_+|0\rangle}{\sqrt{p(+)}}
$$

✅ تفسیر هندسی: اگر $\vec v$ زاویه $\theta$ با محور $z$ بسازد، احتمال برابر $\cos^2(\theta/2)$ است — این همان نتیجه آزمایش **اشترن-گرلاخ** است!

---

### 📝 تمرین ۲.۶۲: اندازه‌گیری با $E_m=M_m$ پروژکتیو است

**سوال:** نشان دهید اگر عملگرهای اندازه‌گیری و عناصر POVM یکسان باشند، اندازه‌گیری پروژکتیو است.

**حل:**

اگر $E_m=M_m$، آنگاه $M_m^\dagger M_m=M_m$. یعنی:

$$
M_m^2=M_m
$$

(با فرض هرمیتی بودن $M_m=M_m^\dagger$)

پس هر $M_m$ **ایدِمپوتنت** (توان‌دوم خودش) و **هرمیتی** است، یعنی **پروژکتور متعامد**. ✅

---

### 📝 تمرین ۲.۶۸: حالت بل حاصل‌ضرب نیست ⭐

**سوال:** ثابت کنید $|\psi\rangle=\frac{|00\rangle+|11\rangle}{\sqrt{2}}$ را نمی‌توان به صورت $|a\rangle|b\rangle$ نوشت.

**حل به روش تناقض:**

فرض کنید چنین $|a\rangle,|b\rangle$ وجود داشته باشند:

$$
|a\rangle=\alpha|0\rangle+\beta|1\rangle,\qquad
|b\rangle=\gamma|0\rangle+\delta|1\rangle
$$

آنگاه:

$$
|a\rangle|b\rangle
=\alpha\gamma|00\rangle+\alpha\delta|01\rangle+\beta\gamma|10\rangle+\beta\delta|11\rangle
$$

برای برابری با $|\psi\rangle$ باید:

$$
\alpha\gamma=\frac{1}{\sqrt{2}},\quad
\alpha\delta=0,\quad
\beta\gamma=0,\quad
\beta\delta=\frac{1}{\sqrt{2}}
$$

از $\alpha\delta=0$: یا $\alpha=0$ یا $\delta=0$.

- اگر $\alpha=0$، آنگاه $\alpha\gamma=0\neq\frac{1}{\sqrt{2}}$ **تناقض!** ❌
- اگر $\delta=0$، آنگاه $\beta\delta=0\neq\frac{1}{\sqrt{2}}$ **تناقض!** ❌

✅ پس چنین تجزیه‌ای ممکن نیست. این حالت **درهم‌تنیده** (Entangled) است!

---

### 📝 تمرین ۲.۶۹: پایه بل یکامتعامد است

**حل:** چهار حالت بل:

$$
|\beta_{00}\rangle=\frac{|00\rangle+|11\rangle}{\sqrt{2}},\qquad
|\beta_{01}\rangle=\frac{|01\rangle+|10\rangle}{\sqrt{2}}
$$

$$
|\beta_{10}\rangle=\frac{|00\rangle-|11\rangle}{\sqrt{2}},\qquad
|\beta_{11}\rangle=\frac{|01\rangle-|10\rangle}{\sqrt{2}}
$$

**نرمال بودن:**

$$
\langle\beta_{00}|\beta_{00}\rangle=\frac{1+1}{2}=1
\quad \checkmark
$$

**تعامد:**

$$
\langle\beta_{00}|\beta_{10}\rangle=\frac{1-1}{2}=0
\quad \checkmark
$$

$$
\langle\beta_{00}|\beta_{01}\rangle
=\frac{\langle00|01\rangle+\langle00|10\rangle+\langle11|01\rangle+\langle11|10\rangle}{2}=0
\quad \checkmark
$$

به همین ترتیب برای بقیه. ✅ چون ۴ حالت یکامتعامد در فضای ۴ بعدی داریم، **پایه** تشکیل می‌دهند.

---

### 📝 تمرین ۲.۷۰: عملگر مثبت روی حالات بل

**سوال:** نشان دهید $\langle\psi|E\otimes I|\psi\rangle$ برای هر چهار حالت بل یکسان است اگر $E$ مثبت باشد.

**حل:** نکته ظریف اینجاست که این تمرین نیازمند این است که $E$ روی کیوبیت اول عمل کند و حالات بل، **حالت‌های بیشینه درهم‌تنیده** هستند.

در واقع برای حالت بل $|\beta_{00}\rangle=\frac{|00\rangle+|11\rangle}{\sqrt{2}}$:

$$
\langle\beta_{00}|E\otimes I|\beta_{00}\rangle
=\frac{1}{2}\left(\langle0|E|0\rangle+\langle1|E|1\rangle\right)
=\frac{\operatorname{tr}(E)}{2}
$$

برای $|\beta_{10}\rangle=\frac{|00\rangle-|11\rangle}{\sqrt{2}}$:

$$
\langle\beta_{10}|E\otimes I|\beta_{10}\rangle
=\frac{1}{2}\left(\langle0|E|0\rangle+\langle1|E|1\rangle\right)
=\frac{\operatorname{tr}(E)}{2}
$$

و به همین ترتیب برای $|\beta_{01}\rangle$ و $|\beta_{11}\rangle$ (جملات $\langle0|E|1\rangle$ و $\langle1|E|0\rangle$ با هم جمع یا تفریق می‌شوند اما چون در هر دو حالت بل مربوطه هر دو جمله حضور دارند، نتیجه یکسان است).

✅ **نکته عمیق:** این ویژگی نشان می‌دهد که حالات بل **متقارن** هستند و هیچ‌کدام بر دیگری برتری ندارد — این اساس **کدگذاری فوق‌چگال** و **تله‌پورتیشن** است!

---

## 🎯 جمع‌بندی جلسه امروز

| اصل | مفهوم | ابزار ریاضی |
|---|---|---|
| **اصل ۱** | فضای حالت | فضای هیلبرت، بردار واحد |
| **اصل ۲** | تحول | عملگر یکانی $U$ |
| **اصل ۳** | اندازه‌گیری | عملگرهای $\{M_m\}$، فروپاشی حالت |
| **اصل ۴** | ترکیب | ضرب تانسوری، درهم‌تنیدگی |

### 💡 نکات کلیدی برای به خاطر سپردن

1. **اندازه‌گیری = تنها پل بین کوانتوم و کلاسیک**

2. **حالات غیرمتعامد قابل تمایز قطعی نیستند** (این قلب رمزنگاری کوانتومی است!)

3. **درهم‌تنیدگی یک منبع فیزیکی جدید است** — نه صرفاً یک پدیده عجیب

4. **اندازه‌گیری پروژکتیو تکرارپذیر است**، اما اندازه‌گیری عمومی ممکن است نباشد.




---

  

[

کتاب کوانتوم

](https://chat.deepseek.com/a/chat/s/aed7912a-3c99-483c-8a19-f7dd1f2541a7)

[

Markdown conversion

](https://chat.deepseek.com/a/chat/s/f3e02f98-75be-49bd-8ceb-51c374af83f9)

[

خرید کتونی اورجینال در تهران

](https://chat.deepseek.com/a/chat/s/92108c4d-dec5-4c66-bd63-60f5d4470d77)

[

تبدیل متن به مارک‌داون با معادلات

](https://chat.deepseek.com/a/chat/s/3b032c13-9e33-4b39-a97e-c68813c8b005)[

تبدیل متن به مارک‌داون با فرمول‌ها

](https://chat.deepseek.com/a/chat/s/70b9def5-387a-4252-b96e-fdcee2446264)[

Markdown conversion

](https://chat.deepseek.com/a/chat/s/9b84d3ce-5025-4f03-9071-eb3857541639)[

تبدیل متن به مارکدون

](https://chat.deepseek.com/a/chat/s/1f381276-acf8-4390-9529-2321874eebc6)[

خرید ویزاکارت معتبر

](https://chat.deepseek.com/a/chat/s/434db4a5-a597-4c10-b2d0-1e4c5147e846)[

دریافت کارت بانکی برای استفاده از آفر

](https://chat.deepseek.com/a/chat/s/0769ec31-ae93-426f-8341-2bb384a7ab3d)[

تبدیل متن به مارک‌داون

](https://chat.deepseek.com/a/chat/s/568bdb38-b095-4b41-8424-0ac962999c54)

[

نصب متلب و CVX

](https://chat.deepseek.com/a/chat/s/b2902dc7-836a-4d43-adb7-f479798c401a)[

نصب CVX

](https://chat.deepseek.com/a/chat/s/14d8a5b4-f7ef-40c1-88e9-e1378479e60b)[

LWE NISQ hybrid algorithm

](https://chat.deepseek.com/a/chat/s/41c1f364-2b23-4e02-9ae9-28b562becc1f)[

علت هوس لواشک

](https://chat.deepseek.com/a/chat/s/35d16170-43d4-4fd8-af17-1b1a5d2ca876)[

نصب متلب

](https://chat.deepseek.com/a/chat/s/f3ba5131-c3ca-4a66-873c-e9f00703dcf7)[

Markdown conversion

](https://chat.deepseek.com/a/chat/s/16521874-d349-43f3-ab2f-309dd04a1898)[

مقاله کوانتوم و یادگیری ماشین

](https://chat.deepseek.com/a/chat/s/8ad4a0f4-b753-406d-af16-305639018f01)[

بهینه سازی محدب

](https://chat.deepseek.com/a/chat/s/ac8dfaa3-1f35-4aa2-a492-5cc80ed61b54)[

Install SnapSafe on Linux

](https://chat.deepseek.com/a/chat/s/d93e4c11-0afa-405d-9a0f-4e7a8f142125)[

شرودینگر

](https://chat.deepseek.com/a/chat/s/ef502a27-16e1-4901-a27d-19c9883c367c)[

نصب Obsidian و باز کردن md

](https://chat.deepseek.com/a/chat/s/6c33e093-f6cf-47ea-9e5a-4d2222f90686)[

بهترین مولتی ویتامین

](https://chat.deepseek.com/a/chat/s/d1728970-cc97-454c-8363-3d88e1692ee8)[

Grover 3 Qubits Guide

](https://chat.deepseek.com/a/chat/s/db2547a8-254a-48fe-a17e-ae98a25ad335)[

Fix Debian 13 audio video Intel Arc

](https://chat.deepseek.com/a/chat/s/55829dff-67e1-4d5f-9265-1e84c110240d)[

Install mpv codecs Debian 13

](https://chat.deepseek.com/a/chat/s/a381e3bf-cd55-4039-8b31-2bd6e79ff74d)[

راهنمای Xournal++

](https://chat.deepseek.com/a/chat/s/64c2d490-45b7-4813-be74-e42279c43535)[

ضدعفونی دست دتول

](https://chat.deepseek.com/a/chat/s/053441d7-f1f0-4916-8228-e6b20d8cae53)[

راهنمای انتقال نوار به پایین

](https://chat.deepseek.com/a/chat/s/3ddeaaa9-b124-4461-84ab-a9f983a58360)[

تغییر شورتکات لینوکس

](https://chat.deepseek.com/a/chat/s/a58a4bc1-74b6-4f22-a582-0a578d5d9697)[

برندگان نوبل بوزون هیگز

](https://chat.deepseek.com/a/chat/s/19d96616-ff65-42df-be0b-3f2b007eb620)[

نوترون از کوارک

](https://chat.deepseek.com/a/chat/s/4b06444e-8519-4e4a-b60d-ed793f15d8ef)[

Debian 13 Arc and battery setup

](https://chat.deepseek.com/a/chat/s/4ae762b0-0fac-40d8-a6c9-5e1f6bf342aa)[

Free OneNote alternatives for Ubuntu

](https://chat.deepseek.com/a/chat/s/ea0e778e-7bfc-42df-b25e-e88534f03ae7)[

جستجوی رستوران جدید

](https://chat.deepseek.com/a/chat/s/e6a2af14-a523-4f61-b401-1f5b0b73c8da)

[

توضیح ساده حل معادله

](https://chat.deepseek.com/a/chat/s/07e49269-0549-4692-ac8d-c6d9d4ac428a)[

توضیح ساده معادله

](https://chat.deepseek.com/a/chat/s/62b59077-4dbf-4eac-bde1-1a93df73c9d3)[

Cross-modal reasoning explained

](https://chat.deepseek.com/a/chat/s/dcc5fb30-f217-4173-922e-ff2521b0ced4)[

ساخت نالج گراف هایپرگراف مولتی مودال

](https://chat.deepseek.com/a/chat/s/f87a1085-803b-45de-962f-82f74789c16f)

[

نظرات میلکرز

](https://chat.deepseek.com/a/chat/s/893b1368-911b-4349-aa7d-b4a0957a1d2b)

[

RAG چیست

](https://chat.deepseek.com/a/chat/s/5bcb34e5-6fcb-4fdf-981a-bc6b6ece0f5c)[

رفع بهم ریختگی متن فارسی

](https://chat.deepseek.com/a/chat/s/f40b8433-5fb9-4b50-b806-793da53591a0)[

Edge AI چیست

](https://chat.deepseek.com/a/chat/s/6f9879c9-3097-4418-a6f6-0c7ebe5509e3)[

فصل ۸ کتاب الگوریتم تصادفی

](https://chat.deepseek.com/a/chat/s/f577ec50-87f5-4a43-9078-0d39accd66a6)[

خلاصه مقاله پهپاد و آتش

](https://chat.deepseek.com/a/chat/s/96de2c2a-c23f-48dc-aaa6-72df326106f8)[

رفع مشکل اتصال به تلویزیون

](https://chat.deepseek.com/a/chat/s/18b212b6-84b9-4a9a-817f-e2fdfb4a9563)[

این کتاب مهم ترین چیزی که میخوام

](https://chat.deepseek.com/a/chat/s/56dc2e2d-53f2-4812-aef8-684a5a88690f)[

حل گام به گام معادلات

](https://chat.deepseek.com/a/chat/s/8888eb16-8875-40b2-833c-770191bc2a42)[

نصب درایور NVIDIA لپ تاپ TUF

](https://chat.deepseek.com/a/chat/s/c2b2e30c-5a0a-496b-bc00-a94f9206facb)[

توضیح فصل هفتم کتاب Probability and Computing

](https://chat.deepseek.com/a/chat/s/b893dfef-94c4-46e6-9c59-5f6adb7393df)[

OpenVPN Client Installation on Debian 13

](https://chat.deepseek.com/a/chat/s/05f1c343-2b69-4528-b5c8-7774ecaefa12)[

بازنویسی و حل سوال مارتینگل

](https://chat.deepseek.com/a/chat/s/9a9dd536-2fe7-4fcc-9a9a-fb7d5c7388fe)[

آموزش و حل تمرین فصل چهارم کتاب Probability and Computing

](https://chat.deepseek.com/a/chat/s/df548dd1-3c7c-4734-a647-2fb397f707b6)[

تفاوت نمودار زوجی و استقلال

](https://chat.deepseek.com/a/chat/s/d0296daf-aca9-48a6-af9a-0ef3aeff1484)

[

انواع طرحواره‌ها

](https://chat.deepseek.com/a/chat/s/f0cebe36-e8c6-410a-95fd-ed3fd79bc878)[

معرفی مقاله معتبر پارانویا

](https://chat.deepseek.com/a/chat/s/5c06fd48-75f6-40e7-b3b5-3bf871acc1ea)[

توضیح اینفوگرافی

](https://chat.deepseek.com/a/chat/s/15d0dd93-bd14-437f-bace-582a1b6fcc76)[

IELTS English Exercise Help Request

](https://chat.deepseek.com/a/chat/s/5e78b11d-0c57-4207-8d31-ff286682ec5a)[

راهنمای نوشتن پروپوزال پهپاد اطفای حریق

](https://chat.deepseek.com/a/chat/s/cb573606-08a4-4c9e-b68a-6292817fe0cf)[

Resume format examples and tips

](https://chat.deepseek.com/a/chat/s/60c0cbd7-4dd3-48ea-8f4b-fee07b34dcac)[

Translation of wildfire UAV abstract

](https://chat.deepseek.com/a/chat/s/67edab0e-673d-4aa5-ae3d-487a78b1d0b6)[

گزارش تحلیل کدهای توزیع‌های پیوسته

](https://chat.deepseek.com/a/chat/s/1e0adb2b-5e64-4ae8-ba3e-647633d0ad8a)[

خلاصه و تحلیل فایل نهایی کدها

](https://chat.deepseek.com/a/chat/s/338c8188-1374-43f4-840a-37ffd9091248)[

طبق این کد هایی که برات فرستادم

](https://chat.deepseek.com/a/chat/s/a13ad0de-e8c5-477a-944d-b9de46b14646)[

ساخت بردار تصادفی در پایتون

](https://chat.deepseek.com/a/chat/s/c440e241-0b57-4838-91cc-50f7756baaed)[

توضیح نمودار e^x

](https://chat.deepseek.com/a/chat/s/e928e99c-50cf-41cc-8b99-14b63a2bf14b)[

تعریف ریاضی مومنت جنریتیو

](https://chat.deepseek.com/a/chat/s/47623ab9-451c-4575-aae0-5b1de974890c)[

GRL Survey Abstract Translation

](https://chat.deepseek.com/a/chat/s/8637949d-9fb9-4144-b382-a028e13fd452)[

آموزش نوشتن ابسترکت مقاله

](https://chat.deepseek.com/a/chat/s/fffa7ed6-812c-47bf-abfd-cf532215de9f)[

ورزش و دفع گاز طبیعی است

](https://chat.deepseek.com/a/chat/s/f1f5b3a0-2334-4e52-934b-7775e8b8fa80)[

حل مثال Max-SAT با امید شرطی

](https://chat.deepseek.com/a/chat/s/9b84615f-95fd-4e44-8af1-804d573a111d)

Markdown conversion

این متن رو برام به فرمت مارکدون بده $inline equation$, $$equation box$$

We need answer user: asks convert provided Persian text to Markdown format with inline equations ...... and display ....... Need produce cleaned Markdown of entire content? Need likely reformat the text into Markdown, preserving content, fixing equations, headings, tables, lists, exercises. Need not solve. Need output in Persian Markdown. Need be careful with equations. Long content. Need include all. We can produce comprehensive markdown. Need use inlineinline and displaydisplay. Need preserve text mostly. Need organize headings. Need convert messy OCR to clean markdown. Need include file names? Maybe not. Need maintain content. Need correct equations. Need ensure Markdown tables. Need avoid too much extra. Desired oververbosity 5 but content long. Need deliver full markdown. Need maybe say "این نسخه Markdown است" then content. Need include all sections: commutation, anti, simultaneous measurement, Pauli, relation, summary, exercises and answers, polar decomposition, positive operators, SVD. Need include corrections? The text already has corrections. Need represent. Need use [A,B]=AB−BA[A,B]=AB−BA etc. For anti use {A,B}=AB+BA{A,B}=AB+BA but in Markdown braces may need escaping? In math okay. Need beware `\{`? In LaTeX {A,B}{A,B} displays braces. Good.

Need format tables. Need use headings # ## ###. Need use bullet lists. Need convert all math. Need decide if display equations in $$ blocks. Need include matrices using pmatrix? Use `\begin{bmatrix}` inside display math. Inline matrix maybe avoid. Use display for matrix examples. Need preserve examples.

Need note "Loading older messages…" maybe omit? Include? Probably omit. User wants text to markdown. Could include as blockquote? Maybe omit artifact. Need include "بریم سراغ commutation" as heading? We can start with title.

Need produce final only. Long. Need be careful not exceed? No explicit. Need answer with markdown.

Need reconstruct entire content elegantly. Could condense? User asks "این متن رو برام به فرمت مارکدون بده" likely wants whole text converted. Need include all sections. Long but manageable. Need not include every repeated OCR duplication. Need clean.

Need include equations with inlineinline and equationboxequationbox. Use display for important equations. For inline variables use AA, BB, [A,B][A,B], {A,B}{A,B}. Need be consistent.

Need include tables:  
| ویژگی | رابطه |  
| Commuting | AB=BAAB=BA |  
| Anti-commuting | AB=−BAAB=−BA |  
and summary table.

Need include positive operator features. Need include SVD algorithm and example matrices. Need include final exercise. Need include questions with options as lists and maybe answers? Text includes answers? For first exercises, answers not explicitly listed but explanations. Could include answers? It includes answer discussion. For positive test no answer. We can preserve. For final SVD exercise no answer. But we can leave. Need maybe include "تمرین" and options.

Need use Markdown for matrices:

A=[1002],B=[0110]A=[10​02​],B=[01​10​]

Need be careful `\\` in final. In Markdown math okay.

Need include `\operatorname{Tr}`. Need use `\dagger`. Need use `\succeq 0`. Need use `\lambda_i`. Need use `\sigma_i`. Need use `\tilde U`. Need use `\Vert` or `\|`. Need use `\operatorname{diag}`. Need use `\rho`. Need use `\mathbb`? Not needed.

Need include "QC14051-Session 8- Linear Algebra-part6.pdf" maybe as footnote? Not needed. Maybe mention source file in a blockquote? But not necessary.

Need be careful with Persian RTL and Markdown. Use headings with Persian. Inline math in RTL might be okay.

Need include "جلسه هشتم — بخش سوم: Commutation و Anti-commutation" as H2. Then sections.

Need include full text but can clean duplicates. Need include "Loading older messages…" omitted.

Need include answer to user's earlier question about Q3? The text includes it. We should include as section "توضیح مهم درباره سؤال ۳". Yes.

Need include "اوکیه بریم بخش بعد" not needed? It's conversational. But if converting text, can include as transitions? Better omit conversational fillers and make clean document. But include all substantive content. The user wants format, not verbatim. We can clean.

Need ensure all content present. Need final in Persian. Could have "نسخهٔ Markdown:" then content. Need not use code fence? If code fence, Markdown not rendered. Better output rendered Markdown directly. But equations in final will render. Good.

Need include "بخش سوم: Commutation و Anti-commutation" etc.

Need long final. Need maybe not include "file content begin/end". Good.

Need include all sections from commutation to SVD exercise. Let's draft.

Potential issue: Markdown table with math containing `|`? Avoid. Use `<br>`? No.

Need include "اگر [A,B]=0[A,B]=0 آنگاه AB=BAAB=BA" etc.

Need include Pauli matrices display:

X=[0110],Y=[0−ii0],Z=[100−1]X=[01​10​],Y=[0i​−i0​],Z=[10​0−1​]

Need show XY and YX:

XY=[i00−i]=iZ,YX=[−i00i]=−iZXY=[i0​0−i​]=iZ,YX=[−i0​0i​]=−iZ

Then commutator.

Need include anti commutator.

Need include "رابطه آخر" display.

Need include summary table:  
| مفهوم | تعریف | شرط ویژه |  
Use math.

Need include exercises:

1. ...  
    Options list. Then maybe "پاسخ/توضیح" as after? The text includes discussion. Could include "بررسی سؤال ۳" after. But the original exercise section has questions then answer discussion. We can include "پاسخ سؤال ۳ و نکته منطقی" section.
    

Need include Polar Decomposition section. Include definitions, positive operator, example. Include matrices. Need include example calculations.

Need include positive operators features. There are 6 features. Need format as subsections. Include examples.

Need include SVD. Include definition, relation, algorithm, example. Need include matrices.

Need include final exercise.

Need maybe include "تمرین کوتاه" from polar. Include options.

Need maybe include "آزمون مفهومی" positive. Options.

Need include "تمرین SVD". Options.

Need ensure no raw `\[` etc. Use `$$` display.

Need mention "در فضای حقیقی V†=VTV†=VT". Good.

Need keep all Persian sentences.

Need maybe not include "Loading older messages…" and "Adjust the rank slider..." from embedded app? The text includes weird UI snippet: "Adjust the rank slider..." and matrices A, A2, error. Should we include? It seems from SVD interactive, not lesson. Could omit as artifact. But if converting entire text, maybe include? It's not meaningful. I can omit that UI snippet to keep clean. But maybe user expects all. Hmm. It's a pasted text with an app UI snippet. I can include as blockquote "نکته: بخش تعاملی..."? Better omit artifact; mention not included? No. Need preserve main content. Could include "بخش تعاملی SVD (خارج از متن درس) حذف شده است." But user asked format, not content edit. However final can be clean.

Need maybe include "QC14051-Session 8- Linear Algebra-part6.pdf" as source note? Not needed.

Need be concise in final? Long.

Need handle RTL Markdown headings. Good.

Let's compose final in Persian with Markdown. Need include display math blocks. Long. Need ensure no code fences around whole. Good.

Need include equations in display boxes. For inline use ....... Need escape `{` in `\{A,B\}`. Good.

Need use `\quad` etc. Good.

Let's craft final. Need not mention "I". Start "نسخهٔ Markdown:" then content.

Need include all. Let's ensure final answer not too enormous? It will be long. Desired oververbosity 5 but content requires. Fine.

Need watch for Markdown parsing of `$` in tables. Good.

Potential issue: Inline math with `\{A,B\}` inside Markdown table may be fine. But braces no table separator. Good.

Need use `\operatorname{Tr}`. Good.

Need include `\rho\succeq0,\ \operatorname{Tr}(\rho)=1`.

Need include `\tilde{U}`.

Need include `\sigma_i=\sqrt{\lambda_i(A^\dagger A)}`.

Need include algorithm.

Need include example SVD with matrices:  
A = [[3,0],[4,0]]? Wait text has A=[3 0;4 0]? It displays A=[3 0;4 0]? Let's verify: text: A = [3 0;4 0]? It says:  
A =  
[  
3  
0  
4  
0  
]  
A=[  
3  
4  
​

0  
0  
​  
]? Wait OCR: "A=[ 3 4 ​ 0 0 ​ ]" likely matrix [[3,0],[4,0]]? Let's inspect: Original SVD example: A = [[3,0],[4,0]]? The text shows:  
A  
=  
[  
3  
0  
4  
0  
]  
A=[  
3  
4  
​

0  
0  
​  
]  
It's messy. Later A† = [3 4;0 0] and A†A=[25 0;0 0]. If A = [[3,0],[4,0]], then A† = [[3,4],[0,0]], A†A = [[9+16,0],[0,0]]=[[25,0],[0,0]]. Yes A = [[3,0],[4,0]]. In text matrix rendered as [3 0;4 0]? It shows [3 0;4 0]? It wrote A=[ 3 4 ​ 0 0 ​ ] maybe columns? Actually A = [[3,0],[4,0]]. We'll use that. Good. Then u1 = 1/5 A v1 = 1/5 [[3,0],[4,0]][1,0]^T = [3/5,4/5]^T. Good. U = [[3/5,-4/5],[4/5,3/5]]. Good.

Need include polar example A = [[0,-2],[0,0]]? Text says A=[0 -2;0 0]? It shows A=[0 0; -2 0]? Let's parse: "A = [ 0 −2 0 0 ]" and then A† = [0 0; -2 0]? They compute A†A = [[0,0],[0,4]]? If A = [[0,-2],[0,0]], then A† = [[0,0],[-2,0]], A†A = [[0,0],[0,4]] yes. J = [[0,0],[0,2]]. U = [[0,-1],[1,0]]. UJ = [[0,-2],[0,0]]? Compute UJ = [[0,-1],[1,0]][[0,0],[0,2]] = [[0,-2],[0,0]] yes. Good. Use that.

Need include positive operator examples. Good.

Need include "مثبت معین" distinction.

Need final. Need include "—" etc.

Need maybe include "پاسخ تمرینها" not present. Fine.

Need ensure no accidental Markdown list item with display math? Fine.

Need final answer only.

نسخهٔ Markdown:

# جلسه هشتم — بخش سوم: Commutation و Anti-commutation

در این بخش از جبر خطی وارد یکی از مفاهیم بسیار مهم محاسبات کوانتومی می‌شویم: جابه‌جاپذیری عملگرها.

این مفهوم فقط یک موضوع جبری نیست؛ به ما می‌گوید آیا دو مشاهده‌پذیر کوانتومی را می‌توان به‌طور هم‌زمان اندازه‌گیری کرد یا نه.

طبق اسلایدهای ۹ و ۱۰، این بخش چهار قسمت دارد:

1. تعریف Commutator
    
2. تعریف Anti-commutator
    
3. ارتباط جابه‌جاپذیری با اندازه‌گیری هم‌زمان
    
4. محاسبه روابط جابه‌جاپذیری ماتریس‌های پائولی X,Y,ZX,Y,Z
    

ابتدا تعریف‌ها را دقیق یاد می‌گیریم و بعد با محاسبات ماتریسی و تفسیر فیزیکی آن‌ها را بررسی می‌کنیم.

---

## ۱. Commutator چیست؟

فرض کن دو عملگر خطی AA و BB داریم. به‌طور کلی، ترتیب اعمال این دو عملگر اهمیت دارد. یعنی ممکن است:

AB≠BAAB=BA

برای اندازه‌گیری تفاوت این دو ترتیب، کمیتی به نام Commutator تعریف می‌کنیم:

[A,B]=AB−BA[A,B]=AB−BA

به این عبارت می‌گوییم جابه‌جاکننده یا کموتاتور دو عملگر.

اگر:

[A,B]=0[A,B]=0

آن‌گاه:

AB−BA=0AB−BA=0

و در نتیجه:

AB=BAAB=BA

در این حالت می‌گوییم دو عملگر با یکدیگر جابه‌جاپذیرند (Commute).

**شهود اصلی:** اگر ابتدا BB را اعمال کنیم و بعد AA را، همان نتیجه‌ای به دست می‌آید که از اعمال ابتدا AA و سپس BB به دست می‌آید.

البته دقت کن که در نمادگذاری ماتریسی، ABAB یعنی ابتدا BB و سپس AA روی بردار اثر می‌گذارند.

---

## ۲. یک مثال ساده برای فهم Commutator

دو ماتریس زیر را در نظر بگیر:

A=[1002],B=[0110]A=[10​02​],B=[01​10​]

ابتدا ABAB را حساب می‌کنیم:

AB=[1002][0110]=[0120]AB=[10​02​][01​10​]=[02​10​]

حالا BABA:

BA=[0110][1002]=[0210]BA=[01​10​][10​02​]=[01​20​]

پس:

[A,B]=AB−BA=[0120]−[0210]=[0−110][A,B]=AB−BA=[02​10​]−[01​20​]=[01​−10​]

چون:

[A,B]≠0[A,B]=0

این دو ماتریس جابه‌جاپذیر نیستند.

**نکته:** صفر بودن Commutator یعنی دو ماتریس در ضرب ماتریسی با هم جابه‌جا می‌شوند؛ صفر نبودنش یعنی ترتیب ضرب اهمیت دارد.

---

## ۳. Anti-commutator چیست؟

تعریف دیگری نیز داریم:

{A,B}=AB+BA{A,B}=AB+BA

به این عبارت Anti-commutator یا پادجابه‌جاکننده می‌گوییم.

اگر:

{A,B}=0{A,B}=0

آن‌گاه:

AB+BA=0AB+BA=0

بنابراین:

AB=−BAAB=−BA

یعنی با جابه‌جا کردن ترتیب دو عملگر، علامت حاصل‌ضرب عوض می‌شود.

این ویژگی با جابه‌جاپذیری تفاوت دارد:

|ویژگی|رابطه|
|---|---|
|Commuting|AB=BAAB=BA|
|Anti-commuting|AB=−BAAB=−BA|

**یک نکته مهم:** این دو مفهوم متضاد کامل یکدیگر نیستند. ممکن است دو عملگر نه جابه‌جاپذیر باشند و نه پادجابه‌جاپذیر.

---

## ۴. ارتباط با اندازه‌گیری هم‌زمان در مکانیک کوانتومی

این قسمت از نظر فیزیکی مهم‌ترین بخش است.

فرض کن AA و BB دو مشاهده‌پذیر کوانتومی (Observable) باشند. در مکانیک کوانتومی، مشاهده‌پذیرها با عملگرهای هرمیتی نمایش داده می‌شوند:

A=A†,B=B†A=A†,B=B†

اگر دو عملگر هرمیتی جابه‌جاپذیر باشند:

[A,B]=0[A,B]=0

آن‌گاه می‌توان آن‌ها را به‌طور هم‌زمان قطری‌سازی کرد (Simultaneously Diagonalizable).

یعنی یک پایه متعامد-یکه وجود دارد که بردارهای آن هم‌زمان بردار ویژه هر دو عملگر هستند.

### چرا این موضوع برای اندازه‌گیری اهمیت دارد؟

فرض کن حالت سیستم ∣ψ⟩∣ψ⟩ باشد و بخواهیم مشاهده‌پذیر AA را اندازه بگیریم.

اگر حالت ویژه AA با مقدار ویژه aa را به دست بیاوریم، حالت سیستم به زیرفضای ویژه متناظر با aa محدود می‌شود.

حالا اگر بخواهیم BB را اندازه بگیریم، دو حالت داریم:

- اگر AA و BB جابه‌جاپذیر باشند، می‌توانیم پایه‌ای مشترک از حالت‌های ویژه داشته باشیم؛ بنابراین اندازه‌گیری‌ها با یکدیگر سازگارند.
    
- اگر جابه‌جاپذیر نباشند، عموماً نمی‌توانیم یک پایه مشترک از حالت‌های ویژه داشته باشیم؛ اندازه‌گیری یکی می‌تواند اطلاعات مربوط به دیگری را مختل کند.
    

این موضوع با اصل عدم قطعیت کوانتومی ارتباط دارد؛ البته صفر نبودن Commutator به‌تنهایی مقدار عدم قطعیت را برای هر حالت مشخص نمی‌کند.

---

## ۵. مثال بسیار مهم: ماتریس‌های Pauli

سه رابطه زیر را داریم:

[X,Y]=2iZ[X,Y]=2iZ[Y,Z]=2iX[Y,Z]=2iX[Z,X]=2iY[Z,X]=2iY

ماتریس‌های پائولی عبارت‌اند از:

X=[0110],Y=[0−ii0],Z=[100−1]X=[01​10​],Y=[0i​−i0​],Z=[10​0−1​]

### اثبات رابطه اول: [X,Y]=2iZ[X,Y]=2iZ

ابتدا XYXY:

XY=[0110][0−ii0]=[i00−i]=iZXY=[01​10​][0i​−i0​]=[i0​0−i​]=iZ

حالا YXYX:

YX=[0−ii0][0110]=[−i00i]=−iZYX=[0i​−i0​][01​10​]=[−i0​0i​]=−iZ

بنابراین:

[X,Y]=XY−YX=iZ−(−iZ)[X,Y]=XY−YX=iZ−(−iZ)

پس:

[X,Y]=2iZ[X,Y]=2iZ

به همین روش می‌توان دو رابطه دیگر را نیز به دست آورد:

[Y,Z]=2iX[Y,Z]=2iX[Z,X]=2iY[Z,X]=2iY

### یک نتیجه مهم

چون مثلاً:

[X,Y]=2iZ≠0[X,Y]=2iZ=0

پس XX و YY جابه‌جاپذیر نیستند و نمی‌توان آن‌ها را هم‌زمان قطری‌سازی کرد.

به همین ترتیب، هیچ‌کدام از دو مشاهده‌پذیر متفاوت X,Y,ZX,Y,Z با یکدیگر جابه‌جاپذیر نیستند.

### Anti-commutator ماتریس‌های پائولی

برای دو ماتریس پائولی متفاوت، داریم:

{X,Y}=XY+YX=iZ−iZ=0{X,Y}=XY+YX=iZ−iZ=0

پس:

{X,Y}=0{X,Y}=0

به همین ترتیب:

{Y,Z}=0,{Z,X}=0{Y,Z}=0,{Z,X}=0

بنابراین ماتریس‌های پائولی متفاوت، هم‌زمان:

- با هم جابه‌جاپذیر نیستند.
    
- با هم پادجابه‌جاپذیرند.
    

این ویژگی در محاسبات کوانتومی بسیار کاربرد دارد.

---

## ۶. رابطه آخر: ارتباط Commutator و Anti-commutator

داریم:

AB=12([A,B]+{A,B})AB=21​([A,B]+{A,B})

از تعریف‌ها می‌دانیم:

[A,B]=AB−BA[A,B]=AB−BA

و:

{A,B}=AB+BA{A,B}=AB+BA

این دو رابطه را با هم جمع می‌کنیم:

[A,B]+{A,B}=(AB−BA)+(AB+BA)[A,B]+{A,B}=(AB−BA)+(AB+BA)

جملات BABA یکدیگر را حذف می‌کنند:

=2AB=2AB

پس:

AB=12([A,B]+{A,B})AB=21​([A,B]+{A,B})

این رابطه نشان می‌دهد هر حاصل‌ضرب ABAB را می‌توان به دو بخش تجزیه کرد:

- بخش نامتقارن نسبت به جابه‌جایی: Commutator
    
- بخش متقارن نسبت به جابه‌جایی: Anti-commutator
    

---

## ۷. جمع‌بندی مفهومی

|مفهوم|تعریف|شرط ویژه|
|---|---|---|
|Commutator|[A,B]=AB−BA[A,B]=AB−BA|اگر صفر باشد، AB=BAAB=BA|
|Anti-commutator|{A,B}=AB+BA{A,B}=AB+BA|اگر صفر باشد، AB=−BAAB=−BA|
|Simultaneous diagonalization|قطری‌سازی هم‌زمان|برای دو عملگر هرمیتی جابه‌جاپذیر ممکن است|

---

## ۸. تمرین برای اطمینان از یادگیری

### سؤال ۱

اگر AA و BB جابه‌جاپذیر باشند، کدام رابطه درست است؟

- AB=−BAAB=−BA
    
- AB=BAAB=BA
    
- AB+BA=0AB+BA=0
    
- A=BA=B
    

### سؤال ۲

اگر {A,B}=0{A,B}=0 باشد، چه نتیجه‌ای می‌گیریم؟

- AB=BAAB=BA
    
- AB=0AB=0
    
- AB=−BAAB=−BA
    
- AA و BB حتماً هرمیتی‌اند
    

### سؤال ۳

با توجه به [X,Y]=2iZ[X,Y]=2iZ و Z≠0Z=0، کدام گزینه درست است؟

- XX و YY جابه‌جاپذیرند
    
- XX و YY پادجابه‌جاپذیرند
    
- XX و YY هم جابه‌جاپذیرند و هم پادجابه‌جاپذیرند
    
- هیچ‌کدام
    

---

## توضیح مهم درباره سؤال ۳

صرفاً از اینکه

AB≠BAAB=BA

نمی‌توان نتیجه گرفت که

AB=−BAAB=−BA

این دو شرط کاملاً متفاوت‌اند.

### مرحله اول: از Commutator چه می‌دانیم؟

در سؤال داشتیم:

[X,Y]=2iZ[X,Y]=2iZ

از تعریف Commutator:

[X,Y]=XY−YX[X,Y]=XY−YX

پس:

XY−YX=2iZXY−YX=2iZ

چون ZZ ماتریس صفر نیست، نتیجه می‌گیریم:

XY−YX≠0XY−YX=0

بنابراین:

XY≠YXXY=YX

تا اینجا فقط فهمیدیم XX و YY جابه‌جاپذیر نیستند.

### مرحله دوم: از Anti-commutator چه می‌دانیم؟

برای اینکه بفهمیم آیا این دو ماتریس پادجابه‌جاپذیرند، باید جداگانه Anti-commutator را محاسبه کنیم:

{X,Y}=XY+YX{X,Y}=XY+YX

از محاسبات ماتریسی قبلی داشتیم:

XY=iZXY=iZ

و:

YX=−iZYX=−iZ

بنابراین:

{X,Y}=iZ+(−iZ)=0{X,Y}=iZ+(−iZ)=0

پس:

XY+YX=0XY+YX=0

در نتیجه:

XY=−YXXY=−YX

دقت کن: این نتیجه از صفر بودن Anti-commutator به دست آمد، نه از غیرصفر بودن Commutator.

### مرحله سوم: تفاوت منطقی این دو شرط

|چیزی که می‌دانیم|نتیجه|
|---|---|
|[A,B]=0[A,B]=0|AB=BAAB=BA|
|[A,B]≠0[A,B]=0|فقط می‌دانیم AB≠BAAB=BA|
|{A,B}=0{A,B}=0|AB=−BAAB=−BA|
|{A,B}≠0{A,B}=0|فقط می‌دانیم AB≠−BAAB=−BA|

برای اینکه تفاوت کاملاً جا بیفتد، همان مثال عددی قبلی را به خاطر بیاور:

AB=[0120],BA=[0210]AB=[02​10​],BA=[01​20​]

اینجا AB≠BAAB=BA، اما:

AB≠−BAAB=−BA

پس این دو ماتریس نه جابه‌جاپذیرند و نه پادجابه‌جاپذیر.

**اصلاح درباره سؤال ۳:** گزینه درست آن سؤال بر اساس دو رابطه مستقل است:

[X,Y]=2iZ≠0[X,Y]=2iZ=0

و

{X,Y}=0{X,Y}=0

بنابراین XX و YY هم جابه‌جاپذیر نیستند و هم پادجابه‌جاپذیرند.

---

# بخش بعدی جلسه هشتم: تجزیه قطبی (Polar Decomposition)

ایده‌ی اصلی این بخش این است که یک ماتریس یا عملگر خطی را به دو بخش ساده‌تر تجزیه کنیم:

- بخشی که اندازه‌ی بردارها را تغییر می‌دهد (کشیدگی یا فشردگی).
    
- بخشی که جهت یا فاز بردارها را تغییر می‌دهد.
    

این تجزیه در محاسبات کوانتومی مهم است، چون عملگرهای پیچیده را به اجزایی با تفسیر هندسی روشن‌تر تبدیل می‌کند.

---

## ۱. ایده‌ی اصلی: تشبیه با نمایش قطبی اعداد مختلط

یک عدد مختلط را می‌توان به شکل قطبی نوشت:

z=reiθz=reiθ

در این رابطه:

- rr اندازه یا قدرمطلق عدد مختلط است.
    
- eiθeiθ یک عامل با اندازه‌ی یک است که نقش چرخش در صفحه‌ی مختلط را دارد.
    

مثلاً:

z=5eiπ/4z=5eiπ/4

یعنی ابتدا اندازه‌ی عدد را ۵ در نظر می‌گیریم و سپس آن را به اندازه‌ی زاویه‌ی π/4π/4 می‌چرخانیم.

تجزیه‌ی قطبی عملگرها نیز ایده‌ای مشابه دارد؛ با این تفاوت که به‌جای یک عدد مختلط، با یک ماتریس یا عملگر سروکار داریم.

---

## ۲. قضیه‌ی تجزیه‌ی قطبی

عملگر AA را می‌توان به دو شکل نوشت:

A=UJ=KUA=UJ=KU

که در آن:

- UU یک عملگر یکانی (Unitary) است.
    
- JJ و KK عملگرهای مثبت (Positive Operators) هستند.
    

تفسیر هندسی:

- JJ یا KK: تغییر اندازه و کشیدگی بردارها.
    
- UU: چرخش یا تغییر فاز، بدون تغییر طول بردارها.
    

### نکته درباره‌ی فرمول استاندارد

فرمول استاندارد چنین است:

J=A†A,K=AA†J=A†A​,K=AA†​

یعنی JJ و KK ریشه‌ی دوم مثبت این ماتریس‌ها هستند، نه خود آن‌ها.

---

## ۳. عملگر مثبت (Positive Operator) یعنی چه؟

یک ماتریس JJ هرمیتی است اگر:

J†=JJ†=J

و مثبت است اگر علاوه بر هرمیتی بودن، برای هر بردار ∣ψ⟩∣ψ⟩ داشته باشیم:

⟨ψ∣J∣ψ⟩≥0⟨ψ∣J∣ψ⟩≥0

یعنی مقدار این عبارت برای هیچ برداری منفی نمی‌شود.

برای یک ماتریس هرمیتی، این شرط معادل آن است که تمام مقادیر ویژه‌ی آن نامنفی باشند:

λi≥0λi​≥0

مثلاً ماتریس زیر مثبت است:

J=[2000]J=[20​00​]

چون مقادیر ویژه‌اش ۲ و صفر هستند.

اما ماتریس زیر مثبت نیست:

B=[200−1]B=[20​0−1​]

چون یک مقدار ویژه‌ی منفی دارد.

### چرا A†AA†A همیشه مثبت است؟

برای هر بردار ∣ψ⟩∣ψ⟩:

⟨ψ∣A†A∣ψ⟩=(A∣ψ⟩)†(A∣ψ⟩)=∥A∣ψ⟩∥2≥0⟨ψ∣A†A∣ψ⟩=(A∣ψ⟩)†(A∣ψ⟩)=∥A∣ψ⟩∥2≥0

پس A†AA†A همیشه مثبت است. به همین دلیل می‌توان ریشه‌ی دوم مثبت آن را تعریف کرد:

J=A†AJ=A†A​

این ریشه‌ی دوم از طریق تجزیه‌ی طیفی ساخته می‌شود. اگر

A†A=V[λ100λ2]V†A†A=V[λ1​0​0λ2​​]V†

باشد، آن‌گاه:

J=V[λ100λ2]V†J=V[λ1​​0​0λ2​​​]V†

بنابراین JJ نیز مثبت است.

---

## ۴. مثال تجزیه‌ی قطبی یک ماتریس

ماتریس زیر را در نظر بگیر:

A=[0−200]A=[00​−20​]

می‌خواهیم آن را به شکل زیر تجزیه کنیم:

A=UJA=UJ

### گام اول: محاسبه‌ی A†AA†A

چون عناصر ماتریس حقیقی هستند، ترانهاده‌ی مزدوج آن همان ترانهاده است:

A†=[00−20]A†=[0−2​00​]

پس:

A†A=[00−20][0−200]=[0004]A†A=[0−2​00​][00​−20​]=[00​04​]

### گام دوم: محاسبه‌ی JJ

طبق تعریف استاندارد:

J=A†AJ=A†A​

از آنجا که ماتریس A†AA†A قطری است، ریشه‌ی دوم را از ریشه‌ی دوم درایه‌های قطری به دست می‌آوریم:

J=[0002]J=[00​02​]

### گام سوم: پیدا کردن UU

باید ماتریسی پیدا کنیم که:

A=UJA=UJ

یعنی:

[0−200]=U[0002][00​−20​]=U[00​02​]

ماتریس یکانی پیشنهادی چنین است:

U=[0−110]U=[01​−10​]

بررسی:

UJ=[0−110][0002]=[0−200]=AUJ=[01​−10​][00​02​]=[00​−20​]=A

پس تجزیه درست است.

### گام چهارم: بررسی یکانی بودن UU

برای یکانی بودن باید داشته باشیم:

U†U=IU†U=I

در این مثال:

U†=[01−10]U†=[0−1​10​]

بنابراین:

U†U=[01−10][0−110]=[1001]=IU†U=[0−1​10​][01​−10​]=[10​01​]=I

پس UU واقعاً یکانی است.

---

## ۵. تفسیر هندسی مثال

داریم:

J=[0002]J=[00​02​]

اگر بردار دلخواهی داشته باشیم:

∣v⟩=[xy]∣v⟩=[xy​]

اعمال JJ روی آن می‌شود:

J∣v⟩=[02y]J∣v⟩=[02y​]

یعنی مؤلفه‌ی اول حذف می‌شود و مؤلفه‌ی دوم دو برابر می‌شود. پس JJ یک عملگر کشیدگی و فشردگی است؛ البته در این مثال، یک جهت را کاملاً حذف می‌کند.

از طرف دیگر:

U=[0−110]U=[01​−10​]

روی بردار عمل می‌کند:

U[xy]=[−yx]U[xy​]=[−yx​]

این همان چرخش ۹۰ درجه پادساعت‌گرد در صفحه است.

بنابراین:

A=UJA=UJ

یعنی ابتدا JJ بردار را تغییر اندازه می‌دهد و سپس UU آن را می‌چرخاند.

ترتیب اعمال عملگرها از راست به چپ است: ابتدا JJ و سپس UU.

---

## ۶. تجزیه‌ی قطبی سمت راست

رابطه‌ی دیگری هم داریم:

A=KUA=KU

که در آن:

K=AA†K=AA†​

برای مثال خودمان:

AA†=[4000]AA†=[40​00​]

پس:

K=[2000]K=[20​00​]

و بررسی می‌کنیم:

KU=[2000][0−110]=[0−200]=AKU=[20​00​][01​−10​]=[00​−20​]=A

پس هر دو نمایش برقرارند:

A=UJ=KUA=UJ=KU

در نام‌گذاری:

- UJUJ: تجزیه‌ی قطبی چپ (Left Polar Decomposition).
    
- KUKU: تجزیه‌ی قطبی راست (Right Polar Decomposition).
    

**نکته:** در حالت کلی، اگر AA تکین باشد، UU لزوماً به‌طور یکتا تعیین نمی‌شود؛ اما JJ و KK یکتا هستند. در مثال ما هم ماتریس AA تکین است، چون دترمینانش صفر است.

---

## ۷. جمع‌بندی و ارتباط با SVD

|نماد|تعریف|نقش|
|---|---|---|
|JJ|A†AA†A​|بخش مثبت در تجزیه‌ی چپ|
|KK|AA†AA†​|بخش مثبت در تجزیه‌ی راست|
|UU|عملگر یکانی|چرخش یا تغییر فاز|
|AA|UJ=KUUJ=KU|عملگر اولیه|

این بخش مقدمه‌ای برای موضوع بعدی، یعنی Singular Value Decomposition (SVD) است.

---

## تمرین کوتاه برای تثبیت مطلب

اگر داشته باشیم:

A†A=[9004]A†A=[90​04​]

ماتریس JJ در تجزیه‌ی قطبی استاندارد کدام است؟

- [9004][90​04​]
    
- [3002][30​02​]
    
- [810016][810​016​]
    
- [0000][00​00​]
    

---

# عملگرهای مثبت چه ویژگی‌هایی دارند؟

عملگرهای مثبت (Positive Operators) یکی از مفاهیم بسیار مهم جبر خطی و محاسبات کوانتومی هستند؛ چون در تجزیه‌ی قطبی، ماتریس چگالی (Density Matrix)، اندازه‌گیری کوانتومی و بسیاری از الگوریتم‌های کوانتومی با آن‌ها سروکار داریم.

---

## ۱. تعریف عملگر مثبت

یک عملگر AA روی فضای هیلبرت، مثبت است اگر:

⟨ψ∣A∣ψ⟩≥0⟨ψ∣A∣ψ⟩≥0

برای تمام بردارهای ∣ψ⟩∣ψ⟩ برقرار باشد.

اما این تعریف دو نکته‌ی مهم دارد:

- مقدار ⟨ψ∣A∣ψ⟩⟨ψ∣A∣ψ⟩ باید همیشه حقیقی باشد.
    
- این مقدار نباید منفی شود.
    

در نمادگذاری ریاضی معمولاً می‌نویسیم:

A⪰0A⪰0

این نماد یعنی AA یک عملگر مثبت است.

---

## ۲. ویژگی‌های مهم عملگرهای مثبت

### ویژگی اول: هر عملگر مثبت هرمیتی است

اگر:

A⪰0A⪰0

آن‌گاه:

A†=AA†=A

یعنی هر عملگر مثبت، هرمیتی است.

**توجه:** عکس این گزاره درست نیست؛ یعنی هر ماتریس هرمیتی الزاماً مثبت نیست.

مثلاً:

A=[200−1]A=[20​0−1​]

این ماتریس هرمیتی است، چون:

A†=AA†=A

اما مثبت نیست، چون یک مقدار ویژه‌ی منفی دارد.

---

### ویژگی دوم: تمام مقادیر ویژه‌ی آن نامنفی‌اند

اگر AA مثبت باشد، برای تمام مقادیر ویژه‌ی آن داریم:

λi≥0λi​≥0

**اثبات:**

فرض کن ∣vi⟩∣vi​⟩ بردار ویژه‌ی AA با مقدار ویژه‌ی λiλi​ باشد:

A∣vi⟩=λi∣vi⟩A∣vi​⟩=λi​∣vi​⟩

از تعریف مثبت بودن:

⟨vi∣A∣vi⟩≥0⟨vi​∣A∣vi​⟩≥0

با جای‌گذاری رابطه‌ی بردار ویژه:

λi⟨vi∣vi⟩≥0λi​⟨vi​∣vi​⟩≥0

چون نرم بردار ناصفر مثبت است:

⟨vi∣vi⟩>0⟨vi​∣vi​⟩>0

بنابراین:

λi≥0λi​≥0

در واقع، برای ماتریس‌های هرمیتی، این شرط یک معادل هم هست:

A⪰0  ⟺  A=A† و λi≥0A⪰0⟺A=A† و λi​≥0

---

### ویژگی سوم: ریشه‌ی دوم مثبت دارد

اگر AA مثبت باشد، می‌توانیم عملگر مثبت دیگری به نام AA​ تعریف کنیم، به‌طوری‌که:

AA=AA​A​=A

برای درک آن، از قضیه‌ی طیفی استفاده می‌کنیم.

چون AA هرمیتی است، می‌توانیم بنویسیم:

A=UΛU†A=UΛU†

که در آن:

Λ=[λ100λ2]Λ=[λ1​0​0λ2​​]

و چون AA مثبت است، مقادیر ویژه نامنفی‌اند.

پس تعریف می‌کنیم:

A=U[λ100λ2]U†A​=U[λ1​​0​0λ2​​​]U†

این همان ریشه‌ی دوم مثبت و یکتای AA است.

مثال:

A=[9004]A=[90​04​]

پس:

A=[3002]A​=[30​02​]

و واقعاً:

(A)2=[9004]=A(A​)2=[90​04​]=A

---

### ویژگی چهارم: حاصل‌ضرب B†BB†B همیشه مثبت است

این ویژگی برای تجزیه‌ی قطبی بسیار مهم است.

برای هر ماتریس دلخواه BB، حتی اگر هرمیتی یا یکانی نباشد:

B†B⪰0B†B⪰0

**اثبات:**

برای هر بردار ∣ψ⟩∣ψ⟩:

⟨ψ∣B†B∣ψ⟩=(B∣ψ⟩)†(B∣ψ⟩)=∥B∣ψ⟩∥2≥0⟨ψ∣B†B∣ψ⟩=(B∣ψ⟩)†(B∣ψ⟩)=∥B∣ψ⟩∥2≥0

بنابراین B†BB†B مثبت است.

به همین دلیل در تجزیه‌ی قطبی تعریف می‌کنیم:

J=A†AJ=A†A​

و مطمئن هستیم که JJ مثبت خواهد بود.

---

### ویژگی پنجم: اثر (Trace) عملگر مثبت نامنفی است

اگر AA مثبت باشد:

Tr⁡(A)≥0Tr(A)≥0

چرا؟

چون اثر برابر مجموع مقادیر ویژه است:

Tr⁡(A)=∑iλiTr(A)=i∑​λi​

و تمام مقادیر ویژه نامنفی‌اند.

پس مجموع آن‌ها نیز نامنفی است.

---

### ویژگی ششم: اگر AA مثبت باشد، UAU†UAU† نیز مثبت است

فرض کن UU یکانی باشد:

U†U=IU†U=I

تعریف کنیم:

B=UAU†B=UAU†

برای هر بردار ∣ψ⟩∣ψ⟩:

⟨ψ∣B∣ψ⟩=⟨ψ∣UAU†∣ψ⟩=⟨ϕ∣A∣ϕ⟩⟨ψ∣B∣ψ⟩=⟨ψ∣UAU†∣ψ⟩=⟨ϕ∣A∣ϕ⟩

که در آن:

∣ϕ⟩=U†∣ψ⟩∣ϕ⟩=U†∣ψ⟩

چون AA مثبت است:

⟨ϕ∣A∣ϕ⟩≥0⟨ϕ∣A∣ϕ⟩≥0

بنابراین:

UAU†⪰0UAU†⪰0

---

## ۳. یک مثال برای تشخیص مثبت بودن

فرض کن دو ماتریس داریم:

A=[3005],B=[200−3]A=[30​05​],B=[20​0−3​]

|ویژگی|ماتریس AA|ماتریس BB|
|---|---|---|
|هرمیتی|بله|بله|
|مقادیر ویژه|۳ و ۵|۲ و ۳-|
|مثبت|بله|خیر|
|ریشه‌ی دوم مثبت|دارد|ندارد|

---

## ۴. چرا این ویژگی‌ها در محاسبات کوانتومی مهم‌اند؟

سه کاربرد مهم را به خاطر بسپار:

1. **تجزیه‌ی قطبی:** برای ساختن J=A†AJ=A†A​ به مثبت بودن نیاز داریم.
    
2. **ماتریس چگالی:** ماتریس چگالی ρρ باید مثبت و دارای اثر یک باشد:
    

ρ⪰0,Tr⁡(ρ)=1ρ⪰0,Tr(ρ)=1

3. **اندازه‌گیری کوانتومی:** عملگرهای اندازه‌گیری و اثرهای اندازه‌گیری (POVM effects) مثبت‌اند تا احتمال‌های حاصل منفی نشوند.
    

---

## ۵. آزمون مفهومی

اگر ماتریس AA هرمیتی باشد و تمام مقادیر ویژه‌اش نامنفی باشند، کدام گزاره درست است؟

- حتماً یکانی است.
    
- حتماً معکوس‌پذیر است.
    
- حتماً مثبت است.
    
- حتماً همه‌ی مقادیر ویژه‌اش مثبتِ اکید هستند.
    

**تمایز مهم:** در ریاضیات و کتاب Nielsen & Chuang معمولاً بین positive و positive definite تفاوت می‌گذاریم:

- مثبت (Positive semidefinite): λi≥0λi​≥0
    
- مثبت معین (Positive definite): λi>0λi​>0
    

این تفاوت در ادامه‌ی SVD و بحث ماتریس‌های تکین بسیار مهم خواهد شد.

---

# جلسه هشتم ـ بخش آخر: تجزیه مقادیر تکین (SVD)

حالا به یکی از مهم‌ترین مباحث جبر خطی در محاسبات کوانتومی می‌رسیم: Singular Value Decomposition یا به‌اختصار SVD.

این مبحث ادامه‌ی طبیعی تجزیه‌ی قطبی است. ابتدا تفسیر هندسی SVD را معرفی می‌کنیم، سپس ارتباط آن را با قضیه‌ی طیفی و تجزیه‌ی قطبی توضیح می‌دهیم و در نهایت روش محاسبه‌ی آن را با یک مثال نشان می‌دهیم.

---

## ۱. ایده‌ی اصلی SVD چیست؟

فرض کن یک ماتریس AA داریم که روی یک بردار عمل می‌کند. ممکن است این ماتریس هم‌زمان چند کار انجام دهد:

- جهت بردار را تغییر دهد؛
    
- طول بردار را افزایش یا کاهش دهد؛
    
- بعضی جهت‌ها را کاملاً حذف کند؛
    
- بردارها را از یک فضای با بُعد مشخص به فضای دیگری ببرد.
    

SVD به ما می‌گوید می‌توانیم هر ماتریس را به سه تبدیل ساده‌تر تجزیه کنیم:

1. یک تبدیل یکانی در فضای ورودی؛
    
2. یک تبدیل قطری برای کشیدگی یا فشردگی؛
    
3. یک تبدیل یکانی در فضای خروجی.
    

A=UΣV†A=UΣV†

در این نمایش:

- V†V† جهت‌های ورودی را به جهت‌های ویژه‌ای تبدیل می‌کند.
    
- ΣΣ طول بردار را در هر یک از آن جهت‌ها تغییر می‌دهد.
    
- UU نتیجه را در فضای خروجی به جهت نهایی منتقل می‌کند.
    

این دقیقاً همان تفسیر هندسی‌ای است که اسلایدهای ۱۴ و ۱۵ ارائه می‌کنند.

---

## ۲. تعریف ریاضی SVD

برای یک ماتریس AA با ابعاد m×nm×n، تجزیه‌ی SVD به شکل زیر است:

A=UΣV†A=UΣV†

در این رابطه:

|ماتریس|ابعاد در SVD کامل|ویژگی|
|---|---|---|
|AA|m×nm×n|ماتریس اصلی|
|UU|m×mm×m|یکانی|
|ΣΣ|m×nm×n|قطری مستطیلی با درایه‌های نامنفی|
|VV|n×nn×n|یکانی|

در فضای حقیقی، V†V† همان VTVT است. اما در فضای مختلط باید از ترانهاده‌ی مزدوج استفاده کنیم.

درایه‌های قطری غیرصفر و نامنفی ΣΣ را مقادیر تکین (Singular Values) می‌نامیم:

σ1≥σ2≥⋯≥0σ1​≥σ2​≥⋯≥0

مقادیر تکین نشان می‌دهند ماتریس AA در هر جهت خاص، چه میزان کشیدگی یا فشردگی ایجاد می‌کند.

---

## ۳. ارتباط SVD با قضیه‌ی طیفی و تجزیه‌ی قطبی

این قسمت از نظر ریاضی بسیار مهم است؛ چون نشان می‌دهد SVD از کجا می‌آید و چرا برای هر ماتریسی وجود دارد.

در تجزیه‌ی قطبی داشتیم:

A=UJA=UJ

که در آن:

J=A†AJ=A†A​

از طرف دیگر، طبق قضیه‌ی طیفی، هر ماتریس هرمیتی را می‌توان به‌صورت یکانی قطری کرد.

از آنجا که JJ مثبت و هرمیتی است، می‌توانیم بنویسیم:

J=VΣV†J=VΣV†

در این رابطه:

- VV یکانی است.
    
- ΣΣ قطری است.
    
- مقادیر قطری ΣΣ نامنفی‌اند؛ چون JJ مثبت است.
    

حالا این رابطه را در تجزیه‌ی قطبی جای‌گذاری می‌کنیم:

A=UJA=UJ

پس:

A=U(VΣV†)A=U(VΣV†)

با توجه به خاصیت شرکت‌پذیری ضرب ماتریسی:

A=(UV)ΣV†A=(UV)ΣV†

اگر تعریف کنیم:

U~=UVU~=UV

در نهایت خواهیم داشت:

A=U~ΣV†A=U~ΣV†

و این همان فرم SVD است.

**زنجیره‌ی استدلال:**

1. تجزیه‌ی قطبی: A=UJA=UJ
    
2. قضیه‌ی طیفی روی JJ: J=VΣV†J=VΣV†
    
3. جای‌گذاری و ترکیب دو ماتریس یکانی
    
4. SVD: A=U~ΣV†A=U~ΣV†
    

---

## ۴. چرا مقادیر تکین از A†AA†A به دست می‌آیند؟

از رابطه‌ی SVD شروع می‌کنیم:

A=UΣV†A=UΣV†

دو طرف را در مزدوج ترانهاده‌ی آن ضرب می‌کنیم:

A†A=(UΣV†)†(UΣV†)A†A=(UΣV†)†(UΣV†)

با استفاده از خاصیت مزدوج ترانهاده‌ی ضرب:

(XYZ)†=Z†Y†X†(XYZ)†=Z†Y†X†

داریم:

A†A=VΣ†U†UΣV†A†A=VΣ†U†UΣV†

چون UU یکانی است:

U†U=IU†U=I

پس:

A†A=VΣ†ΣV†A†A=VΣ†ΣV†

حالا:

Σ†Σ=[σ120⋯0σ22⋯⋮⋮⋱]Σ†Σ=​σ12​0⋮​0σ22​⋮​⋯⋯⋱​​

بنابراین:

λi(A†A)=σi2λi​(A†A)=σi2​

و در نتیجه:

σi=λi(A†A)σi​=λi​(A†A)​

این رابطه بسیار مهم است:

1. مقادیر ویژه‌ی A†AA†A را محاسبه می‌کنیم.
    
2. از آن‌ها ریشه‌ی دوم می‌گیریم.
    
3. مقادیر تکین ماتریس AA به دست می‌آیند.
    

همچنین ستون‌های VV، بردارهای ویژه‌ی A†AA†A هستند.

---

## ۵. الگوریتم محاسبه‌ی SVD

1. محاسبه‌ی A†AA†A
    
2. محاسبه‌ی مقادیر ویژه‌ی A†AA†A
    
3. محاسبه‌ی مقادیر تکین:
    

σi=λiσi​=λi​​

4. محاسبه‌ی V†V†: بردارهای ویژه‌ی نرمال‌شده‌ی A†AA†A را به‌عنوان ستون‌های VV قرار می‌دهیم.
    
5. محاسبه‌ی UU: برای هر مقدار تکین غیرصفر:
    

∣ui⟩=A∣vi⟩σi∣ui​⟩=σi​A∣vi​⟩​

سپس در صورت نیاز، پایه‌ی متعامد را کامل می‌کنیم.

**نکته‌ی ظریف:** اگر σi=0σi​=0 باشد، نمی‌توانیم از رابطه‌ی بالا تقسیم انجام دهیم. در این حالت باید بردارهای باقی‌مانده‌ی UU را با کامل کردن یک پایه‌ی متعامد به دست آوریم.

---

## ۶. چرا SVD کاربردی است؟

سه کاربرد اصلی:

1. **فشرده‌سازی داده‌ها:** مقادیر تکین کوچک را حذف می‌کنیم تا نمایش کم‌حجم‌تری از ماتریس داشته باشیم.
    
2. **کاهش نویز:** در بعضی داده‌ها، مؤلفه‌های مربوط به نویز در جهت‌هایی با مقادیر تکین کوچک ظاهر می‌شوند؛ با حذف آن‌ها می‌توان نویز را کاهش داد.
    
3. **حل دستگاه معادلات:** SVD پایه‌ی محاسبه‌ی شبه‌معکوس ماتریس و حل پایدار بسیاری از مسائل کمترین مربعات است.
    

**نکته‌ی علمی:** کوچک بودن مقدار تکین به‌تنهایی اثبات نمی‌کند که آن مؤلفه نویز است. در کاربرد کاهش نویز باید فرض کنیم سیگنال ساختار کم‌رتبه یا مؤلفه‌های غالب دارد و نویز عمدتاً در مؤلفه‌های ضعیف‌تر ظاهر می‌شود.

---

## ۷. حل کامل مثال SVD

ماتریس مسئله:

A=[3040]A=[34​00​]

هدف پیدا کردن UU، ΣΣ و V†V† است، به‌طوری‌که:

A=UΣV†A=UΣV†

### گام اول: محاسبه‌ی A†AA†A

چون عناصر حقیقی‌اند، فقط ترانهاده می‌گیریم:

A†=[3400]A†=[30​40​]

حالا:

A†A=[3400][3040]=[25000]A†A=[30​40​][34​00​]=[250​00​]

### گام دوم: پیدا کردن مقادیر ویژه

معادله‌ی مشخصه:

det⁡(A†A−λI)=0det(A†A−λI)=0

بنابراین:

∣25−λ00−λ∣=0​25−λ0​0−λ​​=0(25−λ)(−λ)=0(25−λ)(−λ)=0

پس:

λ1=25,λ2=0λ1​=25,λ2​=0

### گام سوم: محاسبه‌ی مقادیر تکین

σi=λiσi​=λi​​

بنابراین:

σ1=25=5,σ2=0=0σ1​=25​=5,σ2​=0​=0

پس:

Σ=[5000]Σ=[50​00​]

در این مثال فقط یک مقدار تکین غیرصفر داریم. این یعنی رتبه‌ی ماتریس برابر یک است.

### گام چهارم: پیدا کردن V†V†

برای λ1=25λ1​=25:

(A†A−25I)v1=0(A†A−25I)v1​=0

یعنی:

[000−25][xy]=0[00​0−25​][xy​]=0

از معادله نتیجه می‌گیریم:

y=0y=0

با انتخاب x=1x=1:

v1=[10]v1​=[10​]

برای λ2=0λ2​=0:

(A†A)v2=0(A†A)v2​=0

بنابراین:

[25000][xy]=0[250​00​][xy​]=0

پس:

x=0x=0

با انتخاب y=1y=1:

v2=[01]v2​=[01​]

حالا این بردارهای ویژه را به‌عنوان ستون‌های VV قرار می‌دهیم:

V=[1001]=IV=[10​01​]=I

در نتیجه:

V†=IV†=I

### گام پنجم: پیدا کردن UU

از رابطه‌ی

ui=Aviσiui​=σi​Avi​​

برای اولین بردار:

u1=Av1σ1=15[3040][10]=[3545]u1​=σ1​Av1​​=51​[34​00​][10​]=[53​54​​]

اما ماتریس UU باید یکانی باشد. برای ساختن یک ماتریس 2×22×2، به دو ستون متعامد و نرمال‌شده نیاز داریم.

یک انتخاب مناسب:

u2=[−4535]u2​=[−54​53​​]

بررسی تعامد:

u1†u2=[3545][−4535]=−1225+1225=0u1†​u2​=[53​​54​​][−54​53​​]=−2512​+2512​=0

و طول هر دو بردار یک است:

∥u1∥2=925+1625=1∥u1​∥2=259​+2516​=1∥u2∥2=1625+925=1∥u2​∥2=2516​+259​=1

بنابراین:

U=[35−454535]U=[53​54​​−54​53​​]

### گام ششم: نوشتن تجزیه‌ی نهایی و بررسی آن

U=[35−454535],Σ=[5000],V†=[1001]U=[53​54​​−54​53​​],Σ=[50​00​],V†=[10​01​]

پس:

A=UΣV†A=UΣV†

بررسی:

UΣ=[35−454535][5000]=[3040]UΣ=[53​54​​−54​53​​][50​00​]=[34​00​]

و چون V†=IV†=I:

UΣV†=[3040]=AUΣV†=[34​00​]=A

پس تجزیه کاملاً درست است.

---

## ۸. یک نکته‌ی عمیق: چرا SVD برای کاهش نویز مهم است؟

به این مثال دقت کن:

A=[3040]A=[34​00​]

می‌توانیم آن را به شکل حاصل‌ضرب یک بردار ستونی و یک بردار سطری بنویسیم:

A=[34][10]A=[34​][1​0​]

این یعنی ماتریس فقط یک جهت مستقل دارد و رتبه‌ی آن یک است.

در SVD نیز همین موضوع را می‌بینیم:

Σ=[5000]Σ=[50​00​]

مقدار تکین دوم صفر است؛ یعنی ماتریس در آن جهت هیچ اطلاعاتی منتقل نمی‌کند.

در کاربردهای کاهش نویز، اگر یک ماتریس داده را با SVD تجزیه کنیم، می‌توانیم مقادیر تکین کوچک را حذف کنیم و یک تقریب کم‌رتبه بسازیم:

Ak=UkΣkVk†Ak​=Uk​Σk​Vk†​

که در آن فقط kk مقدار تکین بزرگ‌تر را نگه می‌داریم.

این روش یکی از پایه‌های کاهش بُعد و فشرده‌سازی داده است. البته اینکه کدام مقادیر تکین مربوط به نویز هستند، به ساختار مسئله و مدل نویز بستگی دارد.

---

## ۹. تمرین

فرض کن:

B=[0003]B=[00​03​]

**سؤال:** مقادیر تکین ماتریس BB کدام‌اند؟

- ۳ و ۳
    
- ۳ و صفر
    
- ۹ و صفر
    
- ۱ و ۳
    

بعد از این تمرین، پیشنهاد می‌شود یک مثال دیگر را از ابتدا حل کنیم؛ این بار ماتریسی که هر دو مقدار تکین آن غیرصفر باشند، تا حالت عمومی SVD هم یاد گرفته شود.

---

# 📝 جلسه تمرین: حل تمرین‌های جبر خطی کوانتومی


---

## 🔹 بخش اول: اعداد مختلط و نمادگذاری دیراک

### ✏️ تمرین ۱: فرم قطبی اعداد مختلط

**سوال:** عدد مختلط $z=1+i$ را به فرم قطبی بنویسید.

**حل:**

فرم قطبی: $z=re^{i\theta}$ که در آن $r=|z|$ و $\theta=\arg(z)$.

$$
r=|z|=\sqrt{1^2+1^2}=\sqrt{2}
$$

$$
\theta=\arctan\left(\frac{1}{1}\right)=\frac{\pi}{4}
$$

پس:

$$
z=\sqrt{2}\,e^{i\pi/4}
$$

💡 **نکته آموزشی:** فرم قطبی در کوانتوم خیلی مهمه، چون فاز $e^{i\theta}$ دقیقاً همون چیزیه که در گیت‌های کوانتومی مثل $Z$ و $S$ و $T$ باهاش کار می‌کنیم.

---

### ✏️ تمرین ۲: تبدیل کت به برا

**سوال:** اگر

$$
|\psi\rangle=
\begin{pmatrix}
1+i\\
2-i\\
3
\end{pmatrix}
$$

آنگاه $\langle\psi|$ را بنویسید.

**حل:**

برا، مزدوج مختلط و ترانهاده کت است:

$$
|\psi\rangle^\dagger=\langle\psi|
$$

$$
\langle\psi|=
\begin{pmatrix}
1-i & 2+i & 3
\end{pmatrix}
$$

💡 **قانون کلی:** $(a|\psi\rangle)^\dagger=a^*\langle\psi|$ — یعنی اسکالرها هم مزدوج می‌شوند!

---

## 🔹 بخش دوم: ضرب داخلی، تعامد و نرمالیزاسیون

### ✏️ تمرین ۳: ضرب داخلی و تعامد

**سوال:** نشان دهید دو بردار

$$
|v\rangle=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix}
$$

و

$$
|w\rangle=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\-1\end{pmatrix}
$$

یکامتعامد هستند.

**حل:**

**گام ۱: بررسی نرمال بودن**

$$
\langle v|v\rangle=\frac{1}{2}(1\cdot1+1\cdot1)=\frac{2}{2}=1
\quad \checkmark
$$

$$
\langle w|w\rangle=\frac{1}{2}(1\cdot1+(-1)(-1))=1
\quad \checkmark
$$

**گام ۲: بررسی تعامد**

$$
\langle v|w\rangle=\frac{1}{2}(1\cdot1+1\cdot(-1))=\frac{1-1}{2}=0
\quad \checkmark
$$

✅ پس این دو بردار **یکامتعامد** هستند.

💡 **نکته:** این دو بردار دقیقاً حالت‌های $|+\rangle$ و $|-\rangle$ هستند که در گیت هادامارد با آن‌ها آشنا می‌شویم!

---

### ✏️ تمرین ۴: نرمالیزاسیون

**سوال:** بردار

$$
|\phi\rangle=\begin{pmatrix}3\\4i\end{pmatrix}
$$

را نرمال کنید.

**حل:**

$$
\||\phi\rangle\|=\sqrt{\langle\phi|\phi\rangle}
=\sqrt{3^2+|4i|^2}
=\sqrt{9+16}
=\sqrt{25}=5
$$

پس بردار نرمال‌شده:

$$
|\hat\phi\rangle=\frac{1}{5}\begin{pmatrix}3\\4i\end{pmatrix}
$$

**بررسی:** $\frac{9}{25}+\frac{16}{25}=1$ ✓

---

## 🔹 بخش سوم: ضرب خارجی و پروژکتورها

### ✏️ تمرین ۵: ضرب خارجی

**سوال:** اگر

$$
|0\rangle=\begin{pmatrix}1\\0\end{pmatrix},\qquad
|1\rangle=\begin{pmatrix}0\\1\end{pmatrix}
$$

عملگر $|0\rangle\langle1|$ را به صورت ماتریسی بنویسید و اثر آن را بر $|\psi\rangle=a|0\rangle+b|1\rangle$ محاسبه کنید.

**حل:**

**گام ۱: ساخت ماتریس**

$$
|0\rangle\langle1|
=\begin{pmatrix}1\\0\end{pmatrix}
\begin{pmatrix}0&1\end{pmatrix}
=\begin{pmatrix}0&1\\0&0\end{pmatrix}
$$

**گام ۲: اثر بر $|\psi\rangle$**

$$
(|0\rangle\langle1|)|\psi\rangle
=|0\rangle\underbrace{\langle1|\psi\rangle}_{=b}
=b|0\rangle
$$

💡 **تفسیر:** این عملگر، مؤلفه $|1\rangle$ را از $|\psi\rangle$ استخراج کرده و در جهت $|0\rangle$ بازسازی می‌کند.

---

### ✏️ تمرین ۶ (تمرین ۷ اسلاید): $P^2=P$ برای پروژکتورها

**سوال:** نشان دهید هر پروژکتور

$$
P=\sum_{i=1}^{k}|i\rangle\langle i|
$$

(که $\{|i\rangle\}$ یک پایه یکامتعامد برای زیرفضا $W$ است) در رابطه $P^2=P$ صدق می‌کند.

**حل:**

$$
P^2=
\left(\sum_{i=1}^{k}|i\rangle\langle i|\right)
\left(\sum_{j=1}^{k}|j\rangle\langle j|\right)
$$

$$
=\sum_{i,j=1}^{k}|i\rangle
\underbrace{\langle i|j\rangle}_{=\delta_{ij}}
\langle j|
=\sum_{i=1}^{k}|i\rangle\langle i|=P
\quad \checkmark
$$

✅ **اثبات شد.** این خاصیت «توان‌دومی» (Idempotency) نام دارد و به این معنی است که اگر یک بار تصویر کنیم، تصویر مجدد همان نتیجه را می‌دهد.

---

## 🔹 بخش چهارم: ماتریس‌های پائولی

### ✏️ تمرین ۷ (تمرین ۶ اسلاید): پائولی‌ها هرمیتی و یکانی هستند

**سوال:** نشان دهید ماتریس‌های پائولی هم **هرمیتی** و هم **یکانی** هستند.

**حل:**

یادآوری ماتریس‌ها:

$$
X=\begin{pmatrix}0&1\\1&0\end{pmatrix},\qquad
Y=\begin{pmatrix}0&-i\\i&0\end{pmatrix},\qquad
Z=\begin{pmatrix}1&0\\0&-1\end{pmatrix}
$$

**بخش الف: هرمیتی بودن ($A^\dagger=A$)**

برای $X$:

$$
X^\dagger=
\begin{pmatrix}0&1\\1&0\end{pmatrix}^{*T}
=\begin{pmatrix}0&1\\1&0\end{pmatrix}=X
\quad \checkmark
$$

برای $Y$:

$$
Y^\dagger=
\begin{pmatrix}0&-i\\i&0\end{pmatrix}^{*T}
=
\begin{pmatrix}0&i\\-i&0\end{pmatrix}^{T}
=
\begin{pmatrix}0&-i\\i&0\end{pmatrix}=Y
\quad \checkmark
$$

برای $Z$: واضح است چون قطری و حقیقی است. ✓

**بخش ب: یکانی بودن ($U^\dagger U=I$)**

$$
X^\dagger X=X^2=
\begin{pmatrix}0&1\\1&0\end{pmatrix}
\begin{pmatrix}0&1\\1&0\end{pmatrix}
=
\begin{pmatrix}1&0\\0&1\end{pmatrix}=I
\quad \checkmark
$$

$$
Y^\dagger Y=Y^2=
\begin{pmatrix}0&-i\\i&0\end{pmatrix}
\begin{pmatrix}0&-i\\i&0\end{pmatrix}
=
\begin{pmatrix}1&0\\0&1\end{pmatrix}=I
\quad \checkmark
$$

$$
Z^\dagger Z=Z^2=I
\quad \checkmark
$$

✅ **نتیجه مهم:** پائولی‌ها همزمان هم هرمیتی و هم یکانی هستند. این یعنی هم **مشاهده‌پذیر** (قابل اندازه‌گیری) هستند و هم **گیت کوانتومی** (تحول یکانی).

---

### ✏️ تمرین ۸ (تمرین ۲ اسلاید): ویژه‌مقادیر و ویژه‌بردارهای پائولی

**سوال:** ویژه‌مقادیر و ویژه‌بردارهای نرمال‌شده عملگر $X$ را بیابید.

**حل:**

**گام ۱: معادله مشخصه**

$$
\det(X-\lambda I)=
\det\begin{pmatrix}
-\lambda&1\\
1&-\lambda
\end{pmatrix}
=\lambda^2-1=0
$$

$$
\Longrightarrow \lambda=\pm1
$$

**گام ۲: ویژه‌بردار برای $\lambda=+1$**

$$
X|v\rangle=|v\rangle
\;\Longrightarrow\;
\begin{pmatrix}0&1\\1&0\end{pmatrix}
\begin{pmatrix}a\\b\end{pmatrix}
=
\begin{pmatrix}a\\b\end{pmatrix}
$$

$$
\Longrightarrow b=a
\;\Longrightarrow\;
|v_+\rangle=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix}=|+\rangle
$$

**گام ۳: ویژه‌بردار برای $\lambda=-1$**

$$
b=-a
\;\Longrightarrow\;
|v_-\rangle=\frac{1}{\sqrt{2}}\begin{pmatrix}1\\-1\end{pmatrix}=|-\rangle
$$

✅ **نتیجه:**

| عملگر | ویژه‌مقادیر | ویژه‌بردارها |
|---|---|---|
| $X$ | $\pm1$ | $(\lvert+\rangle,\lvert-\rangle)$ |
| $Z$ | $\pm1$ | $(\lvert0\rangle,\lvert1\rangle)$ |
| $Y$ | $\pm1$ | $\left(\frac{1}{\sqrt{2}}(\lvert0\rangle\pm i\lvert1\rangle)\right)$ |

---

### ✏️ تمرین ۹ (تمرین ۳ اسلاید): نمایش دیراک پائولی‌ها

**سوال:** عملگرهای $X$ و $Z$ را با نمادگذاری دیراک (ضرب خارجی) بنویسید.

**حل:**

با استفاده از تجزیه طیفی $A=\sum_i\lambda_i|i\rangle\langle i|$:

$$
Z=|0\rangle\langle0|-|1\rangle\langle1|
$$

$$
X=|+\rangle\langle+|-|-\rangle\langle-|
=|0\rangle\langle1|+|1\rangle\langle0|
$$

**بررسی برای $X$:**

$$
X|0\rangle
=(|0\rangle\langle1|+|1\rangle\langle0|)|0\rangle
=|1\rangle
\quad \checkmark
$$

---

## 🔹 بخش پنجم: عملگرهای یکانی و تجزیه طیفی

### ✏️ تمرین ۱۰: یکانی بودن هادامارد

**سوال:** نشان دهید گیت هادامارد

$$
H=\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}
$$

یکانی است.

**حل:**

$$
H^\dagger H
=\frac{1}{2}
\begin{pmatrix}1&1\\1&-1\end{pmatrix}
\begin{pmatrix}1&1\\1&-1\end{pmatrix}
=\frac{1}{2}
\begin{pmatrix}2&0\\0&2\end{pmatrix}
=I
\quad \checkmark
$$

✅ پس $H$ یکانی است. همچنین $H^2=I$، یعنی هادامارد **خود-معکوس** است.

---

### ✏️ تمرین ۱۱ (تمرین ۴ اسلاید): ماتریس یکانی پارامتریزه

**سوال:** نشان دهید ماتریس

$$
U(\theta,\phi)=
\begin{pmatrix}
\cos\frac{\theta}{2} & -e^{-i\phi}\sin\frac{\theta}{2}\\[4pt]
e^{i\phi}\sin\frac{\theta}{2} & \cos\frac{\theta}{2}
\end{pmatrix}
$$

یکانی است.

**حل:**

باید نشان دهیم $U^\dagger U=I$.

$$
U^\dagger=
\begin{pmatrix}
\cos\frac{\theta}{2} & e^{-i\phi}\sin\frac{\theta}{2}\\[4pt]
-e^{i\phi}\sin\frac{\theta}{2} & \cos\frac{\theta}{2}
\end{pmatrix}
$$

**درایه (1,1) حاصل‌ضرب:**

$$
\cos^2\frac{\theta}{2}+\sin^2\frac{\theta}{2}=1
\quad \checkmark
$$

**درایه (1,2) حاصل‌ضرب:**

$$
-\cos\frac{\theta}{2}\,e^{-i\phi}\sin\frac{\theta}{2}
+e^{-i\phi}\sin\frac{\theta}{2}\cos\frac{\theta}{2}=0
\quad \checkmark
$$

به همین ترتیب بقیه درایه‌ها. ✅

💡 **نکته:** این ماتریس، فرم کلی یک گیت تک‌کیوبیتی است و شامل $R_y(\theta)$ به همراه فاز $\phi$ می‌شود.

---

## 🔹 بخش ششم: عملگرهای هرمیتی و مثبت

### ✏️ تمرین ۱۲: ویژه‌مقادیر حقیقی عملگر هرمیتی

**سوال:** نشان دهید تمام ویژه‌مقادیر یک عملگر هرمیتی حقیقی هستند.

**حل:**

فرض کنید $A=A^\dagger$ و $A|v\rangle=\lambda|v\rangle$. آنگاه:

$$
\langle v|A|v\rangle=\lambda\langle v|v\rangle \tag{1}
$$

از طرف دیگر، با گرفتن مزدوج:

$$
\langle v|A|v\rangle^*
=\langle v|A^\dagger|v\rangle
=\langle v|A|v\rangle
=\lambda^*\langle v|v\rangle \tag{2}
$$

اما چون $A$ هرمیتی است، $\langle v|A|v\rangle$ حقیقی است، پس (1) و (2) برابرند:

$$
\lambda\langle v|v\rangle=\lambda^*\langle v|v\rangle
\;\Longrightarrow\;
\lambda=\lambda^*
\;\Longrightarrow\;
\lambda\in\mathbb{R}
\quad \checkmark
$$

---

### ✏️ تمرین ۱۳: عملگر مثبت

**سوال:** نشان دهید برای هر عملگر $A$، عملگر $A^\dagger A$ مثبت است.

**حل:**

باید نشان دهیم برای هر بردار $|v\rangle$:

$$
\langle v|A^\dagger A|v\rangle\ge0
$$

$$
\langle v|A^\dagger A|v\rangle
=(A|v\rangle)^\dagger(A|v\rangle)
=\|A|v\rangle\|^2\ge0
\quad \checkmark
$$

✅ چون نرم مربع همیشه نامنفی است.

💡 **کاربرد:** این دقیقاً همان ساختاری است که در **اصل سوم مکانیک کوانتومی** (اندازه‌گیری) با $M_m^\dagger M_m$ ظاهر می‌شود!

---

## 🔹 بخش هفتم: توابع عملگرها

### ✏️ تمرین ۱۴: نمایی ماتریس پائولی

**سوال:** نشان دهید

$$
e^{i\theta X}=\cos\theta\,I+i\sin\theta\,X
$$

**حل:**

از بسط تیلور استفاده می‌کنیم:

$$
e^{i\theta X}=\sum_{n=0}^{\infty}\frac{(i\theta X)^n}{n!}
$$

چون $X^2=I$، جملات زوج و فرد جدا می‌شوند:

- جملات زوج: $X^{2k}=I$
- جملات فرد: $X^{2k+1}=X$

$$
e^{i\theta X}
=\sum_{k=0}^{\infty}\frac{(i\theta)^{2k}}{(2k)!}I
+\sum_{k=0}^{\infty}\frac{(i\theta)^{2k+1}}{(2k+1)!}X
$$

$$
=\sum_{k=0}^{\infty}\frac{(-1)^k\theta^{2k}}{(2k)!}I
+i\sum_{k=0}^{\infty}\frac{(-1)^k\theta^{2k+1}}{(2k+1)!}X
$$

$$
=\cos\theta\,I+i\sin\theta\,X
$$

💡 **این فرمول فوق‌العاده مهم است!** در فصل ۴ کتاب نیلسن می‌بینیم که گیت‌های چرخشی $R_x(\theta)=e^{-i\theta X/2}$ دقیقاً از همین رابطه ساخته می‌شوند.

---

### ✏️ تمرین ۱۵: اثر (Trace) ماتریس

**سوال:** نشان دهید $\operatorname{tr}(AB)=\operatorname{tr}(BA)$.

**حل:**

$$
\operatorname{tr}(AB)
=\sum_i(AB)_{ii}
=\sum_i\sum_j A_{ij}B_{ji}
$$

$$
=\sum_j\sum_i B_{ji}A_{ij}
=\sum_j(BA)_{jj}
=\operatorname{tr}(BA)
\quad \checkmark
$$

💡 این خاصیت **چرخه‌ای** (cyclic) اثر است و در محاسبه احتمالات اندازه‌گیری با ماتریس چگالی خیلی استفاده می‌شود: $p=\operatorname{tr}(\rho M)$.


