# `clean-pressure` — يمسح شبكات الـ Pressure الفاضية مرة واحدة

| | |
|---|---|
| **الاسم المختصر** | `clean-pressure` |
| **البرنامج** | Civil 3D + Dynamo Player |
| **المحرك** | CPython3 |
| **الكود (جاهز للنسخ)** | [`clean-pressure.txt`](clean-pressure.txt) |

ملف الكود فيه الكود بس، من غير أي تعليقات أو شرح، علشان تنسخه كله مرة واحدة.
الشرح والتعليمات كلها في الملف ده.

---

## الكود بيعمل إيه
1. بيعمل scan لكل شبكات الضغط (الـ **Pressure Networks**) اللي في الرسمة.
2. بيطلعلك شاشة فيها أسماء الشبكات الفاضية.
3. بتدوس **Yes**، فبيمسحهم كلهم مرة واحدة، وبيطلعلك رسالة بالنتيجة.

**فاضية يعني إيه؟** يعني فيها **صفر Pipes وصفر Fittings وصفر Appurtenances**. أي شبكة فيها ولو عنصر واحد مش بتتلمس.

> **استثناء:** لو الشبكة مفيهاش عناصر بس لسه فيها **Pipe Run**، الكود بيسيبها ويقولك عليها. السبب تحت في الملاحظات.

### شكل الشاشة
```
┌ Clean Pressure Networks ────────────┐
│ ⚠  Pressure networks scanned: 8     │
│    Empty: 3                         │
│                                     │
│    Will be deleted:                 │
│      -  Network - (1)               │
│      -  Network - (2)               │
│      -  Water-old                   │
│                                     │
│    Delete now?                      │
│                   [ Yes ]  [ No ]   │
└─────────────────────────────────────┘
```
- **Yes** بيمسح، و**No** بيلغي ومفيش حاجة بتتغيّر.
- زرار **No** هو المتختار من الأول، فلو دوست **Enter** بالغلط مفيش حاجة هتتمسح.
- لو مفيش شبكات فاضية، مش هيسألك. هتطلعلك رسالة `Nothing to delete.` بس.

> شبكات الـ Gravity ليها كود لوحدها: [`clean-gravity`](../../pipe-networks/clean-gravity/).

---

## الـ Nodes اللي هتحتاجها
| الـ Node | مطلوبة؟ | وظيفتها |
|---|---|---|
| **Python Script** (CPython3) | أيوه، وهي الوحيدة المطلوبة | فيها الكود. **سيب المدخل بتاعها فاضي، من غير ما توصّل فيه حاجة** |
| **Watch** | اختياري | توصّلها على مخرج الـ Python، وتشوف فيها تقرير بكل الشبكات |

> مش محتاج Boolean ولا Select ولا أي Package. زرار **Yes** في الشاشة هو التأكيد.

---

## تجهيز الجراف (مرة واحدة بس)
1. افتح Dynamo من Civil 3D، وخلي وضع التشغيل **Manual** (تحت على الشمال). من غيره الشاشة هتطلعلك كل ما تفتح الجراف أو تعدّل فيه.
2. ضيف **Python Script**، واختار المحرك **CPython3**، والصق الكود من [`clean-pressure.txt`](clean-pressure.txt).
3. لو عاوز التقرير يظهر في الـ Player: ضيف **Watch** على المخرج، واعمل كليك يمين عليها واختار **Is Output**.
4. احفظ الجراف في فولدر الجرافات بتاعك، مثلاً باسم `Clean Pressure Networks.dyn`.

## الاستخدام من Dynamo Player
1. في Civil 3D: تبويب **Manage** ← **Dynamo Player**.
2. دوس زرار التشغيل **Play** اللي على اسم الجراف. مفيش أي مداخل تملاها.
3. راجع الأسماء اللي في الشاشة، ودوس **Yes**.
4. هتطلعلك رسالة فيها اللي اتمسح، واللي ما اتمسحش وسببه.

> **من الـ Player:** كل ضغطة بتعمل scan من جديد.
> **من شاشة Dynamo نفسها:** لو دوست Run تاني من غير ما تغيّر حاجة، الـ node مش هتتنفّذ تاني، وده نظام Dynamo العادي. لو محتاج تكرر من هناك، وصّل **Boolean** على `IN[0]` وغيّر قيمته قبل كل Run. الكود مش بيقرا القيمة دي، وظيفتها بس إن الـ node تتنفّذ من جديد.

---

## المخرجات (`OUT`)
ليستة من حاجتين: `[الملخص، التقرير]`. والتقرير فيه سطر لكل شبكة في الرسمة: `[اسم الشبكة، عدد العناصر، الحالة]`.

### الحالات في التقرير
| الحالة | معناها |
|---|---|
| `Has parts` | فيها عناصر، ومحصلش فيها حاجة |
| `Deleted` | اتمسحت، والكود راجع بعد المسح واتأكد إنها اتشالت |
| `Empty` | فاضية، بس انت دوست **No** فمتمسحتش |
| `Not deleted: data shortcut reference` | جاية من Data Shortcut، فالكود بيسيبها (السبب تحت في الملاحظات) |
| `Not deleted: no parts, but still has a pipe run` | مفيهاش عناصر بس لسه فيها Pipe Run، فالكود بيسيبها (السبب تحت في الملاحظات) |
| `Not deleted: eOnLockedLayer` | الـ Layer بتاعها مقفول. افتحه وشغّل الكود تاني |
| `Not deleted: could not be read, ...` | الكود معرفش يقراها، فسابها زي ما هي |
| `Not deleted: still in the drawing` | الكود طلب المسح و Civil 3D ما نفّذوش، ومن غير ما يقول السبب |
| `Not deleted: <أي رسالة تانية>` | Civil 3D رفض يمسحها، ودي رسالته |

### رسايل ممكن تطلعلك
| الرسالة | معناها |
|---|---|
| `Deleted 3 of 3 empty networks.` | لقى ٣ شبكات فاضية ومسحهم كلهم |
| `Nothing to delete.` | مفيش شبكات فاضية ينفع تتمسح |
| `Cancelled. Nothing was deleted.` | دوست No. دي بتظهر في الـ Watch بس |
| `Error: ...` | حصل خطأ عام، وتفاصيله تحته. صوّر الشاشة وابعتها لـ Claude |

---

## ملاحظات
- **أول مرة جرّبه على نسخة من الرسمة.**
- **لو عاوز ترجّع اللي اتمسح:** اكتب `U` في الـ Command Line بعد التشغيل على طول.
- **لو عاوز تشوف الفاضي من غير ما تمسح:** شغّله ودوس **No**. التقرير الكامل هيطلع في الـ Watch.
- **الشبكات الجاية من Data Shortcut مش بتتمسح**، حتى لو باينة فاضية. ممكن تكون فاضية عندك بس لأن الرابط مقطوع أو محتاج Synchronize. ولو عاوز تشيلها، امسحها بإيدك من **Prospector**.
- **الشبكة اللي مفيهاش عناصر بس لسه فيها Pipe Run مش بتتمسح.** الـ Pipe Run ماشي على Alignment، وملقيناش في مراجع Autodesk إيه اللي بيحصل للـ Alignment ده لو الشبكة اتمسحت. فالكود بيسيبلك القرار: لو مش محتاجها، امسحها بإيدك من **Prospector**.
- الشاشة بتعرض أول ١٥ اسم بس، وبتكتب عدد الباقي، علشان ماتبقاش أطول من شاشة الكمبيوتر. لكن المسح بيتم للكل، والتقرير في الـ `OUT` فيه كل الأسماء.

---

## شرح الكود حتة حتة

### 1) تحميل المكتبات
```python
import clr

clr.AddReference('AcMgd')
clr.AddReference('AcCoreMgd')
clr.AddReference('AcDbMgd')
clr.AddReference('AecBaseMgd')
clr.AddReference('AeccDbMgd')
clr.AddReference('AeccPressurePipesMgd')
clr.AddReference('System.Windows.Forms')
```
- أول ٥ سطور هي مكتبات AutoCAD و Civil 3D، زي باقي الأكواد.
- **`AeccPressurePipesMgd`**: مكتبة شبكات الضغط. دي مكتبة لوحدها، ومن غيرها الكود مش هيشوف الـ Pressure Networks.
- **`System.Windows.Forms`**: مكتبة Windows اللي بنطلّع بيها الشاشات.

```python
from Autodesk.AutoCAD.ApplicationServices import Application
from Autodesk.AutoCAD.DatabaseServices import OpenMode
from Autodesk.Civil.ApplicationServices import CivilApplication, CivilDocumentPressurePipesExtension
from System.Windows.Forms import (Form, MessageBox, DialogResult, MessageBoxButtons,
                                  MessageBoxDefaultButton, MessageBoxIcon)
```
- `Application`: منها بنوصل للرسمة المفتوحة.
- `OpenMode`: بيحدد هنفتح العنصر للقراية ولا للتعديل.
- `CivilApplication`: منها بنوصل لملف Civil 3D المفتوح.
- `CivilDocumentPressurePipesExtension`: منها بنجيب شبكات الضغط اللي في الملف ده.
- `MessageBox`: الشاشة اللي بتسألك وبتعرض النتيجة. والباقي إعدادات شكلها وزرايرها.

### 2) الإعدادات
```python
TITLE = "Clean Pressure Networks"
MAX_ROWS = 15
```
- `TITLE`: عنوان الشاشات.
- `MAX_ROWS`: أقصى عدد أسماء يظهر في الشاشة. لو عاوز أكتر غيّر الرقم ده.

### 3) `Scope`: قفل الحاجة بعد ما نخلص منها
```python
class Scope(object):
    def __init__(self, target):
        self.target = target

    def __enter__(self):
        return self.target

    def __exit__(self, exc_type, exc_value, exc_tb):
        self.target.Dispose()
        return False
```
الـ Document Lock والـ Transaction لازم يتقفلوا بعد ما نخلص، حتى لو حصل خطأ في النص. الكلاس الصغير ده بيعمل كده: أول ما نخرج من الـ `with` بينادي `Dispose()` لوحده.

### 4) الشاشة
```python
def show(text, buttons, icon, default_button):
    with Scope(Form()) as owner:
        owner.TopMost = True
        return MessageBox.Show(owner, text, TITLE, buttons, icon, default_button)
```
بتعرض رسالة وبترجّع الزرار اللي دوست عليه. `owner` ده Form مخفي، و`TopMost` بتخلي الرسالة تظهر فوق Civil 3D وماتستخباش وراه.

### 5) دوال صغيرة للنصوص
```python
def short(ex):
    return str(ex).split("\n")[0].strip()
```
بتاخد أول سطر بس من رسالة الخطأ، علشان الرسايل دي بتيجي طويلة ومش محتاجين منها غير السبب.

```python
def listing(title, lines):
    if not lines:
        return ""
    text = "\n\n" + title
    for line in lines[:MAX_ROWS]:
        text += "\n  -  " + line
    if len(lines) > MAX_ROWS:
        text += "\n  ...  and {} more".format(len(lines) - MAX_ROWS)
    return text
```
بترتّب الأسماء تحت بعض في الشاشة. لو الليستة فاضية مش بتكتب حاجة، ولو أطول من `MAX_ROWS` بتكتب `... and N more`.

### 6) فين الشبكات، ويعني إيه فاضية
```python
def get_network_ids(civdoc):
    return CivilDocumentPressurePipesExtension.GetPressurePipeNetworkIds(civdoc)


def count_parts(net):
    return (net.GetPipeIds().Count + net.GetFittingIds().Count
            + net.GetAppurtenanceIds().Count)
```
- `GetPressurePipeNetworkIds()`: بترجّع كل شبكات الضغط اللي في الرسمة.
- `count_parts`: بتجمع عدد الـ Pipes والـ Fittings والـ Appurtenances في الشبكة.

```python
def get_status(net, parts):
    if parts > 0 or not net.IsEmpty:
        return "Has parts"
    if net.IsReferenceObject:
        return "Not deleted: data shortcut reference"
    if net.HasPipeRun:
        return "Not deleted: no parts, but still has a pipe run"
    return "Empty"
```
دي اللي بتقرر حالة كل شبكة، بالترتيب:
1. فيها أي عنصر ← `Has parts`، ومش هتتلمس. و`IsEmpty` دي تأكيد تاني من Civil 3D نفسه: لو قال إن الشبكة مش فاضية، الكود بيصدّقه.
2. جاية من Data Shortcut ← الكود بيسيبها.
3. لسه فيها Pipe Run ← الكود بيسيبها ويقولك.
4. غير كده ← `Empty`، ودي اللي هتتمسح.

### 7) الـ Scan
```python
def scan(db, network_ids):
    report = []
    empty = []
    with Scope(db.TransactionManager.StartTransaction()) as t:
        for net_id in network_ids:
            row = [str(net_id), None, None]
            try:
                net = t.GetObject(net_id, OpenMode.ForRead)
                row[0] = net.Name
                row[1] = count_parts(net)
                row[2] = get_status(net, row[1])
            except Exception as ex:
                row[2] = "Not deleted: could not be read, " + short(ex)
            report.append(row)
            if row[2] == "Empty":
                empty.append((net_id, row))
        t.Commit()
    return report, empty
```
- بتلف على كل الشبكات وتفتحها **للقراية بس** (`ForRead`)، فمفيش حاجة بتتغيّر في الخطوة دي.
- كل شبكة بيتعملها سطر `row` فيه: الاسم، وعدد العناصر، والحالة.
- لو شبكة معرفش يقراها، بيكتب السبب ويكمّل على الباقي. **واللي معرفش يقراها عمره ما بيمسحها.**
- بترجّع حاجتين: `report` فيه كل الشبكات، و`empty` فيها الفاضيين بس.

### 8) المسح
```python
def delete(db, empty):
    with Scope(db.TransactionManager.StartTransaction()) as t:
        for net_id, row in empty:
            try:
                t.GetObject(net_id, OpenMode.ForWrite).Erase()
            except Exception as ex:
                row[2] = "Not deleted: " + short(ex)
        t.Commit()
    for net_id, row in empty:
        if net_id.IsErased:
            row[2] = "Deleted"
        elif row[2] == "Empty":
            row[2] = "Not deleted: still in the drawing"
```
- بتفتح كل شبكة فاضية **للتعديل** (`ForWrite`)، و**`Erase()`** هو أمر المسح.
- الـ `try` معناها إن لو شبكة واحدة فشلت، بيكتب السبب ويكمّل على الباقي.
- `Commit()` بيحفظ المسح كله في الرسمة مرة واحدة.
- بعد الحفظ بيراجع كل شبكة بـ `IsErased`. يعني كلمة `Deleted` مش بتتكتب غير لما الشبكة تكون اتشالت فعلاً.

### 9) رسالة النتيجة
```python
def finish(headline, report):
    deleted = [row[0] for row in report if row[2] == "Deleted"]
    kept = ["{}  ({})".format(row[0], row[2][len("Not deleted: "):])
            for row in report if row[2].startswith("Not deleted: ")]
    text = headline + listing("Deleted:", deleted) + listing("Not deleted:", kept)
    show(text, MessageBoxButtons.OK, MessageBoxIcon.Information, MessageBoxDefaultButton.Button1)
    return [headline, report]
```
بتجمع اللي اتمسح، واللي ما اتمسحش وسببه، وتعرضهم في رسالة. وبترجّع الملخص والتقرير لـ `OUT`. الشبكات اللي فيها عناصر مش بتظهر في الرسالة، علشان ماتطولش.

### 10) التنفيذ الأساسي
```python
def main():
    adoc = Application.DocumentManager.MdiActiveDocument
    db = adoc.Database
    civdoc = CivilApplication.ActiveDocument

    with Scope(adoc.LockDocument()):
        report, empty = scan(db, get_network_ids(civdoc))

    scanned = "Pressure networks scanned: {}".format(len(report))
    if not empty:
        return finish("Nothing to delete.\n" + scanned, report)
```
بيجهّز الرسمة المفتوحة، ويعمل الـ Scan. ولو مفيش حاجة فاضية بيقولك وبيقف.

```python
    question = "{}\nEmpty: {}".format(scanned, len(empty))
    question += listing("Will be deleted:", [row[0] for net_id, row in empty])
    question += "\n\nDelete now?"
    answer = show(question, MessageBoxButtons.YesNo, MessageBoxIcon.Warning,
                  MessageBoxDefaultButton.Button2)
    if answer != DialogResult.Yes:
        return ["Cancelled. Nothing was deleted.", report]
```
بيعرض الأسماء ويسألك. `Button2` معناها إن زرار **No** هو المتختار من الأول. ولو دوست أي حاجة غير **Yes**، بيقف من غير ما يمسح.

السؤال بيظهر **بعد** ما الـ Scan يخلص ويقفل الـ Transaction بتاعته، علشان الرسمة ماتفضلش مقفولة وانت بتقرا الأسماء.

```python
    with Scope(adoc.LockDocument()):
        delete(db, empty)

    count = len([row for net_id, row in empty if row[2] == "Deleted"])
    return finish("Deleted {} of {} empty networks.\n{}".format(count, len(empty), scanned), report)
```
بيمسح، ويعدّ اللي اتشال فعلاً، ويعرض النتيجة.

### 11) مسك الأخطاء
```python
try:
    OUT = main()
except Exception as ex:
    import traceback
    OUT = "Error: {}\n\n{}".format(short(ex), traceback.format_exc())
    show(OUT, MessageBoxButtons.OK, MessageBoxIcon.Error, MessageBoxDefaultButton.Button1)
```
لو حصل خطأ عام، بيظهر في رسالة وفي الـ `OUT` بكل تفاصيله، علشان تعرف السبب حتى وانت شغال من الـ Player.
