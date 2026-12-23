# `labels-profile` — يرتّب الـ Labels في الـ Profile Views مرة واحدة

| | |
|---|---|
| **الاسم المختصر** | `labels-profile` |
| **البرنامج** | Civil 3D + Dynamo Player |
| **المحرك** | CPython3 |
| **الكود (جاهز للنسخ)** | [`labels-profile.txt`](labels-profile.txt) |

ملف الكود فيه الكود بس، من غير أي تعليقات أو شرح، علشان تنسخه كله مرة واحدة.
الشرح والتعليمات كلها في الملف ده.

> **الكود اتجرّب على محاكاة مش على Civil 3D نفسه.** أول مرة شغّله على **نسخة** من الرسمة.

---

## الكود بيعمل إيه
1. بيقرا كل الـ Labels اللي في الـ Profile Views، ويقيس مساحة النص الحقيقية لكل واحد.
2. بيلاقي المتداخل مع Label تاني أو مع نص AutoCAD.
3. بيحرّك المتداخل بس لأقرب مكان فاضي. **اللي مش متداخل مش بيتلمس.** بيفضّل يحرّك لفوق وتحت عن اليمين والشمال، علشان الـ Label يفضل قدام عنصره على نفس المحطة، وبيفضّل يفضل جوه حدود الـ Profile View.
4. لو مالقاش مكان، بيرجّع الـ Label مكانه ويكتبه في التقرير.

بيحرّك Labels المواسير والـ Structures والـ Fittings (Gravity و Pressure) وأي Label منفرد تاني جوه الـ Profile View.
مجموعات الـ Labels (زي أرقام المحطات) والـ Note Labels مش بيحرّكها، بس بيتفاداها.

النسخة التانية: [`labels-plan`](../labels-plan/).

---

## قبل ما تشغّل
1. **ظبّط الـ Annotation Scale على نفس مقياس الـ Viewport بتاع اللوحة** (مثلاً 1:500). حجم النص بيتغيّر مع المقياس، فلو رتّبت على 1:1000 وطبعت على 1:500 الترتيب مش هيبقى مظبوط.
2. الـ Label بعد ما يتحرك بياخد شكل **Dragged State** من الـ Label Style (برواز، Leader، حجم النص). لو شكله مش عاجبك عدّله من الـ Style مرة واحدة.
3. الـ Label اللي عاوزه يفضل مكانه: حدده، كليك يمين، **Pin Label** أو ثبّته من الـ Properties. Civil 3D بيسمح بالتثبيت لـ Label متحرك (Dragged) بس.

## طريقة الاستخدام
1. افتح Dynamo، وضيف **Python Script** node، واختار المحرك **CPython3**.
2. افتح [`labels-profile.txt`](labels-profile.txt)، ودوس **Copy raw file**، والصق الكود جوه الـ node.
3. خلي الـ node فيها **مدخلين** (بزرار `+`)، ووصّل الاتنين زي الجدول اللي تحت.
4. وصّل **Watch** على المخرج.
5. كليك يمين على كل مدخل ← **Is Input**، وعلى الـ Watch ← **Is Output**، واحفظ الجراف كـ `.dyn`.
6. شغّله من **Manage ← Dynamo Player**.

> من الـ Player الكود بيشتغل كل مرة تدوس Run. من شاشة Dynamo العادية ممكن مايشتغلش تاني لو مفيش مدخل اتغيّر.

## المدخلات
| المدخل | الـ Node | القيمة |
|---|---|---|
| `IN[0]` | **String** أو **Select Objects** | يشتغل على إيه (تحت) |
| `IN[1]` | **Boolean** | `False` = رتّب (الاستخدام العادي) · `True` = رجّع الـ Labels المتحركة لمكانها الافتراضي |

| توصّل في `IN[0]` | الكود ياخد |
|---|---|
| **String** فاضي | كل الـ Profile Views اللي في الرسمة |
| **String** فيه اسم Profile View | الـ Labels اللي في الـ Profile View ده بس |
| **Select Objects** | الـ Labels اللي تحددها، أو Profile Views كاملة لو حددتها هي |

> **خد بالك:** `True` في `IN[1]` بيرجّع **كل** Label متحرك في النطاق اللي اخترته، حتى اللي انت كنت محرّكه بإيدك قبل كده. المتثبّت (Pinned) بس هو اللي مش بيتأثر.

## المخرجات
1. **العنوان**: `DONE - 38 labels moved. Overlaps: 87 before, 0 after.`
2. **الملخص**: عدد الـ Labels اللي اتفحصت، والأخطاء، و`Not measured` اللي الكود معرفش يقيسه ومش بيلمسه.
3. **الجدول**: `[الحالة، اسم العنصر، نوع الـ Label، X، Y]`، واللي محتاج مراجعة بيطلع الأول.

| الحالة | معناها |
|---|---|
| `Moved` | اتحرك ومبقاش متداخل |
| `Still overlapping` | لسه متداخل ومفيش مكان فاضي قريب. روحله بالإحداثيات وظبطه بإيدك |
| `Error: ...` | Civil 3D رفض، غالباً الـ Layer مقفول (Locked) |

### رسايل تانية
| الرسالة | معناها |
|---|---|
| `No movable profile labels found ...` | مفيش Labels في النطاق اللي اخترته، أو كلها متثبّتة أو على Layers مقفولة |
| `Not measured: 12 x PipeLabel -> ...` | الكود معرفش يقيس النوع ده. **ابعتلي السطر ده زي ما هو** |
| `Error: ...` | خطأ عام. ابعتلي النص كله |

## ملاحظات
- **بيتفادى** النصوص والـ Labels. **مش بيشوف** خط الـ Profile نفسه ولا رسمة المواسير ولا الشبكة (Grid)، فممكن Label يقف فوق خط.
- الترتيب لمقياس رسم واحد. لو نفس المنطقة ظاهرة في لوحتين بمقياسين مختلفين، رتّب على المقياس الأهم.
- الـ Layer المقفول في Viewport بس (VP Freeze) الكود شايفه مفتوح.
- لو الزحمة شديدة جداً ممكن ياخد وقت أطول، ومش كل الـ Labels هتلاقي مكان.

---

## شرح الكود حتة حتة

### 1) تحميل المكتبات
```python
import clr
import math

clr.AddReference('AcMgd')
clr.AddReference('AcCoreMgd')
clr.AddReference('AcDbMgd')
clr.AddReference('AecBaseMgd')
clr.AddReference('AeccDbMgd')
clr.AddReference('AeccPressurePipesMgd')

from Autodesk.AutoCAD.ApplicationServices import Application
from Autodesk.AutoCAD.DatabaseServices import (OpenMode, ObjectId, DBObjectCollection, DBText, MText,
                                               BlockReference, SymbolUtilityServices)
from Autodesk.AutoCAD.Geometry import Matrix3d, Point3d, Vector3d
from Autodesk.Civil.DatabaseServices import Label, LabelBase, CogoPoint
```
- `Label` هو الأصل بتاع أي Label منفرد (Pipe، Structure، Fitting...)، و`LabelBase` بيشمل معاه مجموعات الـ Labels زي أرقام المحطات.
- `DBText` و `MText`: النص اللي بيطلع لما نفكّك الـ Label علشان نقيسه.

### 2) المدخلات والثوابت
```python
source_in = IN[0] if len(IN) > 0 else ""
reset_only = bool(IN[1]) if len(IN) > 1 else False

SPACE = "profile"
SIDE_WEIGHT = 2.0
GAP = 0.3
TOUCH = -0.05
RING_STEP = 1.5
RINGS = 18
DIRECTIONS = 16
TRIES = 8
PASSES = 5
```
كل المسافات محسوبة **بارتفاع النص**، فبتشتغل مع أي مقياس رسم وأي وحدات:
- `SPACE`: السكربت ده بيشتغل على الـ Profile Views بس.
- `SIDE_WEIGHT`: `2.0` يعني الحركة لفوق وتحت مفضّلة عن اليمين والشمال، علشان الـ Label يفضل قدام عنصره على نفس المحطة.
- `GAP`: أقل فراغ حوالين الـ Label في مكانه الجديد (٠٫٣ من ارتفاع النص). كبّره لو عاوز مسافات أوسع.
- `TOUCH`: تماس بسيط جداً مش بيتحسب تداخل.
- `RING_STEP` و `RINGS` و `DIRECTIONS`: بيدوّر على دواير حوالين المكان الأصلي، ١٨ دايرة × ١٦ اتجاه، يعني أقصى بُعد ٢٧ مرة ارتفاع النص.
- `TRIES`: أقصى عدد محاولات لكل Label. و`PASSES`: أقصى عدد لفات على الرسمة كلها.

### 3) `Scope` وقراية الـ Select Objects
```python
class Scope(object):
    def __init__(self, target):
        self.target = target

    def __enter__(self):
        return self.target

    def __exit__(self, exc_type, exc_value, exc_tb):
        self.target.Dispose()
        return False


def flatten(items):
    if items is None:
        return []
    if not isinstance(items, (list, tuple)):
        return [items]
    flat = []
    for item in items:
        flat.extend(flatten(item))
    return flat


def key_of(oid):
    return str(oid.Handle)


def selected_keys(items):
    keys = set()
    for item in flatten(items):
        oid = item if isinstance(item, ObjectId) else getattr(item, "InternalObjectId", None)
        if oid is not None and not oid.IsNull and not oid.IsErased:
            keys.add(key_of(oid))
    return keys
```
نفس الأدوات اللي في السكربتات التانية: `Scope` بتقفل أي حاجة بنفتحها من AutoCAD، والباقي بيحوّل اللي حددته لأرقام عناصر (Handles).

### 4) المستطيل واختبار التداخل
```python
def make_box(cx, cy, angle, half_len, half_height):
    return (cx, cy, math.cos(angle), math.sin(angle), half_len, half_height)


def line_box(x1, y1, x2, y2):
    return make_box((x1 + x2) / 2.0, (y1 + y2) / 2.0, math.atan2(y2 - y1, x2 - x1),
                    math.hypot(x2 - x1, y2 - y1) / 2.0, 0.0)


def shift(boxes, dx, dy):
    return [(b[0] + dx, b[1] + dy) + b[2:] for b in boxes]


def overlap(a, b, gap):
    dx, dy = b[0] - a[0], b[1] - a[1]
    al, ah = max(a[4] + gap, 0.0), max(a[5] + gap, 0.0)
    for x, y in ((a[2], a[3]), (-a[3], a[2]), (b[2], b[3]), (-b[3], b[2])):
        reach_a = al * abs(a[2] * x + a[3] * y) + ah * abs(a[2] * y - a[3] * x)
        reach_b = b[4] * abs(b[2] * x + b[3] * y) + b[5] * abs(b[2] * y - b[3] * x)
        if abs(dx * x + dy * y) >= reach_a + reach_b:
            return False
    return True
```
- كل نص بيتمثّل بمستطيل **مايل بنفس ميل النص**، علشان الـ Label المايل مع الماسورة ما ياخدش مساحة أكبر من حقه.
- `overlap`: لو فيه اتجاه واحد بس بيفصل بين المستطيلين، يبقى مفيش تداخل.
- `line_box`: الخط هو مستطيل ارتفاعه صفر، فنفس الاختبار بيشتغل على الخطوط.

### 5) قياس النص الحقيقي
```python
def text_box(ent):
    if isinstance(ent, MText):
        angle, height = math.atan2(ent.Direction.Y, ent.Direction.X), ent.TextHeight
    else:
        angle, height = ent.Rotation, ent.Height
    if abs(math.sin(angle)) < 1e-6:
        ext, angle = ent.GeometricExtents, 0.0
        lo, hi = ext.MinPoint, ext.MaxPoint
    else:
        turn = Matrix3d.Rotation(-angle, Vector3d.ZAxis, Point3d.Origin)
        with Scope(ent.GetTransformedCopy(turn)) as flat:
            ext = flat.GeometricExtents
            lo, hi = ext.MinPoint, ext.MaxPoint
    x, y = (lo.X + hi.X) / 2.0, (lo.Y + hi.Y) / 2.0
    c, s = math.cos(angle), math.sin(angle)
    box = make_box(x * c - y * s, x * s + y * c, angle, (hi.X - lo.X) / 2.0, (hi.Y - lo.Y) / 2.0)
    return box, height


def collect_text(ent, depth, found, seen):
    if isinstance(ent, (DBText, MText)):
        try:
            found.append(text_box(ent))
        except Exception:
            seen.add("text without extents")
        return
    if depth == 0:
        return
    parts = DBObjectCollection()
    try:
        ent.Explode(parts)
    except Exception:
        seen.add("cannot be exploded")
        return
    for part in parts:
        try:
            seen.add(type(part).__name__)
            if isinstance(part, (DBText, MText, BlockReference)):
                collect_text(part, depth - 1, found, seen)
        finally:
            part.Dispose()


def measure(ent, seen=None):
    found = []
    collect_text(ent, 5, found, set() if seen is None else seen)
    boxes = [box for box, height in found if box[4] > 0.0 and box[5] > 0.0]
    height = max([h for box, h in found] or [0.0])
    return (boxes, height) if boxes and height > 0.0 else ([], 0.0)
```
- الـ API مش بيدّي مساحة النص مباشرة، فالكود بيعمل `Explode` **في الذاكرة بس** ويقيس النص اللي طلع. الرسمة نفسها مش بيتفكّك فيها حاجة.
- `text_box`: لو النص مايل، بيعدل نسخة منه، يقيسها، وبعدين يرجّع المستطيل لميله.
- `collect_text`: لو طلع Block جوه الـ Label بيفكّه هو كمان لحد ما يوصل للنص.

### 6) الـ Label ده تبع الـ Plan ولا الـ Profile؟
```python
VIEWS = {}
LAYERS = {}


def view_of(t, label):
    try:
        view_id = label.ViewId
        if view_id.IsNull:
            return None
        key = key_of(view_id)
        if key not in VIEWS:
            view = t.GetObject(view_id, OpenMode.ForRead)
            kind, name, frame = type(view).__name__, "", None
            if kind in ("ProfileView", "SectionView"):
                name = view.Name
                ext = view.GeometricExtents
                frame = (ext.MinPoint.X, ext.MinPoint.Y, ext.MaxPoint.X, ext.MaxPoint.Y)
            VIEWS[key] = {"key": key, "kind": kind, "name": name, "frame": frame}
        return VIEWS[key]
    except Exception:
        return None


def space_of(label, view):
    kind = view["kind"] if view else ""
    if kind not in ("ProfileView", "SectionView"):
        kind = type(label).__name__
    if "Section" in kind:
        return "section"
    return "profile" if "Profile" in kind else "plan"


def is_visible(t, ent):
    key = key_of(ent.LayerId)
    if key not in LAYERS:
        layer = t.GetObject(ent.LayerId, OpenMode.ForRead)
        LAYERS[key] = not (layer.IsOff or layer.IsFrozen)
    return LAYERS[key] and ent.Visible
```
- `ViewId` بيقول الـ Label موجود في أنهي Profile View أو Section View. لو مفيش، بنعرف من نوع الـ Label نفسه.
- أي حاجة على Layer مقفول (Off أو Frozen) بيتجاهلها.

### 7) `Item`: كل حاجة عن Label واحد
```python
class Item(object):
    def __init__(self, oid, ent, view, boxes, height):
        self.id, self.key = oid, key_of(oid)
        self.kind = type(ent).__name__
        self.is_point = isinstance(ent, CogoPoint)
        self.frame = view["frame"] if view else None
        self.boxes, self.height = boxes, height
        self.dragged = self.leader = bool(ent.IsLabelDragged if self.is_point else ent.Dragged)
        self.home = ent.LabelLocation
        self.at = (self.home.X, self.home.Y)
        self.anchor = self.find_anchor(ent)

    def find_anchor(self, ent):
        try:
            point = ent.Location if self.is_point else ent.AnchorInfo.Location
            if math.hypot(point.X - self.home.X, point.Y - self.home.Y) < 100.0 * self.height:
                return (point.X, point.Y)
        except Exception:
            pass
        return self.at

    def move(self, ent, x, y):
        ent.LabelLocation = Point3d(x, y, self.home.Z)
        self.at, self.leader = (x, y), True

    def restore(self, ent):
        if self.dragged:
            ent.LabelLocation = self.home
        else:
            reset_label(ent)
        self.at, self.leader = (self.home.X, self.home.Y), self.dragged


def reset_label(ent):
    if isinstance(ent, CogoPoint):
        ent.ResetLabelLocation()
    else:
        ent.ResetLocation()


def can_move(ent):
    try:
        if isinstance(ent, CogoPoint):
            return not ent.IsLabelPinned
        return type(ent).__name__ != "NoteLabel" and ent.AllowsDragging and not ent.Pinned
    except Exception:
        return False
```
- `home` المكان الأصلي، و`anchor` النقطة اللي الـ Label بيشاور عليها.
- `restore`: لو مالقاش مكان مناسب، بيرجّع الـ Label زي ما كان بالظبط.
- `can_move`: الـ Label المتثبّت (**Pinned**) والـ Note Label مش بيتحركوا، بس الباقي بيتفاداهم.

### 8) فهرس سريع للأماكن المشغولة
```python
class Index(object):
    def __init__(self, cell):
        self.cell, self.cells, self.owners = cell, {}, {}

    def cells_of(self, box, gap):
        rx = box[4] * abs(box[2]) + box[5] * abs(box[3]) + max(gap, 0.0)
        ry = box[4] * abs(box[3]) + box[5] * abs(box[2]) + max(gap, 0.0)
        for i in range(int((box[0] - rx) // self.cell), int((box[0] + rx) // self.cell) + 1):
            for j in range(int((box[1] - ry) // self.cell), int((box[1] + ry) // self.cell) + 1):
                yield (i, j)

    def put(self, owner, boxes):
        self.drop(owner)
        self.owners[owner] = boxes
        for box in boxes:
            for cell in self.cells_of(box, 0.0):
                self.cells.setdefault(cell, []).append((owner, box))

    def drop(self, owner):
        for box in self.owners.pop(owner, []):
            for cell in self.cells_of(box, 0.0):
                self.cells[cell] = [e for e in self.cells.get(cell, []) if e[0] != owner]

    def hits(self, boxes, gap, skip):
        found = set()
        for box in boxes:
            for cell in self.cells_of(box, gap):
                for owner, other in self.cells.get(cell, ()):
                    if owner != skip and owner not in found and overlap(box, other, gap):
                        found.add(owner)
        return found
```
بيقسم الرسمة لمربعات، وكل Label بيتقارن باللي جنبه بس بدل ما يتقارن بكل الرسمة. ده اللي بيخليه سريع مع مئات الـ Labels.

### 9) قراية الرسمة
```python
def add_line(lines, key, start, end, cell):
    length = math.hypot(end.X - start.X, end.Y - start.Y)
    count = max(1, int(length // cell) + 1)
    pieces = []
    for i in range(count):
        a, b = float(i) / count, float(i + 1) / count
        pieces.append(line_box(start.X + (end.X - start.X) * a, start.Y + (end.Y - start.Y) * a,
                               start.X + (end.X - start.X) * b, start.Y + (end.Y - start.Y) * b))
    lines.put(key, pieces)


def scan(t, db):
    chosen = None if isinstance(source_in, str) else selected_keys(source_in)
    wanted = source_in.strip() if isinstance(source_in, str) else ""
    items, fixed, pipes, unread = [], [], [], {}
    space = t.GetObject(SymbolUtilityServices.GetBlockModelSpaceId(db), OpenMode.ForRead)
    for oid in space:
        dxf = str(oid.ObjectClass.DxfName or "").upper()
        civil = dxf.startswith("AECC")
        if not civil and dxf not in ("TEXT", "MTEXT", "MULTILEADER", "DIMENSION"):
            continue
        ent = t.GetObject(oid, OpenMode.ForRead)
        if not is_visible(t, ent):
            continue
        if not civil:
            fixed.append((key_of(oid), measure(ent)))
            continue
        if type(ent).__name__ in ("Pipe", "PressurePipe") and SPACE == "plan":
            pipes.append((key_of(oid), ent.StartPoint, ent.EndPoint))
            continue
        is_point = isinstance(ent, CogoPoint)
        if not is_point and not isinstance(ent, LabelBase):
            continue
        view = None if is_point else view_of(t, ent)
        if (("plan" if is_point else space_of(ent, view)) != SPACE):
            continue
        key, seen = key_of(oid), set()
        boxes, height = measure(ent, seen)
        if not boxes:
            if not is_point:
                note = "{} -> {}".format(type(ent).__name__, ", ".join(sorted(seen)) or "empty")
                unread[note] = unread.get(note, 0) + 1
            continue
        if chosen is not None:
            inside = key in chosen or (view is not None and view["key"] in chosen)
        else:
            inside = not wanted or SPACE == "plan" or (view is not None and view["name"] == wanted)
        if inside and (is_point or isinstance(ent, Label)) and can_move(ent):
            try:
                items.append(Item(oid, ent, view, boxes, height))
                continue
            except Exception:
                note = "{} -> no location".format(type(ent).__name__)
                unread[note] = unread.get(note, 0) + 1
        fixed.append((key, (boxes, height)))
    return items, fixed, pipes, unread
```
بيلف على الـ Model Space مرة واحدة ويقسم اللي فيه:
- `items`: الـ Labels اللي مسموح تتحرك.
- `fixed`: حاجات ثابتة لازم نتفاداها: نصوص AutoCAD والـ Leaders والأبعاد، ومجموعات الـ Labels، والـ Labels المتثبّتة أو اللي بره اختيارك.
- `pipes`: خطوط المواسير، علشان نفضّل الأماكن اللي مش فوقيها (في الـ Plan بس).
- `unread`: Labels مقدرش يقيسها. **مش بيحرّكها**، وبتظهر في التقرير.

### 10) لوحة الأماكن واختيار أحسن مكان
```python
def spots():
    found = []
    for ring in range(1, RINGS + 1):
        for i in range(DIRECTIONS):
            angle = 2.0 * math.pi * i / DIRECTIONS
            dx, dy = ring * RING_STEP * math.cos(angle), ring * RING_STEP * math.sin(angle)
            found.append((math.hypot(dx * SIDE_WEIGHT, dy), dx, dy))
    return sorted(found)


SPOTS = spots()


def leader_box(anchor, box):
    dx, dy = anchor[0] - box[0], anchor[1] - box[1]
    u = max(-box[4], min(box[4], dx * box[2] + dy * box[3]))
    v = max(-box[5], min(box[5], dy * box[2] - dx * box[3]))
    return line_box(anchor[0], anchor[1],
                    box[0] + u * box[2] - v * box[3], box[1] + u * box[3] + v * box[2])


class Board(object):
    def __init__(self, items, fixed, pipes):
        heights = sorted([i.height for i in items])
        cell = 12.0 * heights[len(heights) // 2]
        self.texts, self.leaders, self.lines = Index(cell), Index(cell), Index(cell)
        for key, (boxes, height) in fixed:
            self.texts.put(key, boxes)
        for key, start, end in pipes:
            add_line(self.lines, key, start, end, cell)
        for item in items:
            self.place(item)

    def place(self, item):
        self.texts.put(item.key, item.boxes)
        self.leaders.drop(item.key)
        if item.leader:
            self.leaders.put(item.key, [leader_box(item.anchor, item.boxes[0])])

    def conflicts(self, item):
        return self.texts.hits(item.boxes, TOUCH * item.height, item.key)

    def penalty(self, item, boxes):
        leader = [leader_box(item.anchor, boxes[0])]
        count = len(self.lines.hits(boxes, 0.0, None))
        count += len(self.leaders.hits(boxes, 0.0, item.key))
        count += len(self.leaders.hits(leader, 0.0, item.key))
        count += len(self.texts.hits(leader, 0.0, item.key))
        if item.frame:
            x1, y1, x2, y2 = item.frame
            if not (x1 <= boxes[0][0] <= x2 and y1 <= boxes[0][1] <= y2):
                count += 2
        return 6.0 * count

    def best_spot(self, item, shape, tried):
        best, best_cost = None, None
        for cost, dx, dy in SPOTS:
            if best is not None and cost >= best_cost:
                break
            if (dx, dy) in tried:
                continue
            x, y = item.home.X + dx * item.height, item.home.Y + dy * item.height
            boxes = shift(shape, x, y)
            if self.texts.hits(boxes, GAP * item.height, item.key):
                continue
            total = cost + self.penalty(item, boxes)
            if best is None or total < best_cost:
                best, best_cost = (dx, dy, x, y, boxes), total
        return best
```
- `best_spot` بيجرب الأماكن من الأقرب للأبعد. أي مكان عليه نص تاني **مرفوض**.
- `penalty`: من الأماكن الفاضية، بيفضّل اللي مش فوق ماسورة، والـ Leader بتاعه مش بيقطع نص أو Leader تاني، وجوه حدود الـ Profile View.
- كل "عيب" من دول بيساوي مسافة ٦ مرات ارتفاع النص، يعني بيقبل يبعد شوية علشان يطلع أنضف.

### 11) تحريك Label واحد
```python
def same_place(a, b, tolerance):
    return (len(a) == len(b) and
            all(math.hypot(p[0] - q[0], p[1] - q[1]) < tolerance for p, q in zip(a, b)))


def change(db, item, action):
    with Scope(db.TransactionManager.StartTransaction()) as t:
        action(t.GetObject(item.id, OpenMode.ForWrite))
        t.Commit()
    with Scope(db.TransactionManager.StartTransaction()) as t:
        boxes = measure(t.GetObject(item.id, OpenMode.ForRead))[0]
        t.Commit()
    return boxes


def relocate(db, board, item):
    before, old_at = item.boxes, item.at
    shape = shift(before, -old_at[0], -old_at[1])
    tried = set()
    for attempt in range(TRIES):
        spot = board.best_spot(item, shape, tried)
        if spot is None:
            break
        dx, dy, x, y, expected = spot
        tried.add((dx, dy))
        moved = math.hypot(x - old_at[0], y - old_at[1]) > 0.01 * item.height
        real = change(db, item, lambda ent: item.move(ent, x, y))
        if not real or (moved and same_place(real, before, 0.001 * item.height)):
            real = expected
        if not board.texts.hits(real, 0.0, item.key):
            item.boxes = real
            board.place(item)
            return True
        shape = shift(real, -x, -y)
    item.boxes = change(db, item, item.restore) or before
    board.place(item)
    return False
```
دي أهم حتة:
1. بياخد أحسن مكان، ويحرّك الـ Label فعلاً ويحفظ الحركة (`change`).
2. **بيقيسه تاني بعد الحفظ**، لأن Civil 3D بيغيّر شكل الـ Label لما يتسحب (حسب إعدادات Dragged State في الـ Style).
3. لو لسه متداخل، بيجرب المكان اللي بعده بالشكل الجديد.
4. لو كل المحاولات فشلت، بيرجّعه مكانه الأصلي.

### 12) الترتيب على كذا لفة
```python
def count_overlaps(board, items):
    pairs = set()
    for item in items:
        for other in board.conflicts(item):
            pairs.add(tuple(sorted((item.key, other))))
    return len(pairs)


def arrange(db, board, items):
    touched, errors = {}, {}
    for number in range(PASSES):
        crowded = [(len(board.conflicts(i)), i.key, i) for i in items if i.key not in errors]
        crowded = sorted([c for c in crowded if c[0]], key=lambda c: (-c[0], c[1]))
        moved = 0
        for count, key, item in crowded:
            if not board.conflicts(item):
                continue
            try:
                if relocate(db, board, item):
                    touched[key] = item
                    moved += 1
                else:
                    touched.pop(key, None)
            except Exception as ex:
                errors[key] = str(ex).split("\n")[0]
                board.place(item)
        if not moved:
            break
    return touched, errors
```
- بيبدأ بالـ Label اللي عليه أكبر تداخل. لما ده يتحرك، غالباً اللي حواليه بيبقوا تمام ومش محتاجين حركة.
- **الـ Label اللي مش متداخل مش بيتلمس.**
- اللي مالقاش مكان في اللفة الأولى بياخد فرصة تانية بعد ما الباقي اتحرك (لحد ٥ لفات).

### 13) الرجوع للمكان الافتراضي والتقرير
```python
def reset_all(db, items):
    count = 0
    with Scope(db.TransactionManager.StartTransaction()) as t:
        for item in items:
            if item.dragged:
                reset_label(t.GetObject(item.id, OpenMode.ForWrite))
                count += 1
        t.Commit()
    return ["DONE - {} dragged labels went back to their default place.".format(count)]


def name_of(t, item):
    try:
        ent = t.GetObject(item.id, OpenMode.ForRead)
        if item.is_point:
            return "Point {}".format(ent.PointNumber)
        return t.GetObject(ent.FeatureId, OpenMode.ForRead).Name
    except Exception:
        return "-"


def report(db, board, items, touched, errors):
    rows = []
    with Scope(db.TransactionManager.StartTransaction()) as t:
        for item in items:
            if item.key in errors:
                status = "Error: " + errors[item.key]
            elif board.conflicts(item):
                status = "Still overlapping"
            elif item.key in touched:
                status = "Moved"
            else:
                continue
            rows.append([status, name_of(t, item), item.kind,
                         round(item.at[0], 2), round(item.at[1], 2)])
        t.Commit()
    return sorted(rows, key=lambda r: (r[0] == "Moved", str(r[1])))
```
- `reset_all`: بتشتغل لما `IN[1]` يبقى `True` بس.
- في التقرير، اللي محتاج تبص عليه بإيدك بيطلع الأول، ومعاه إحداثياته.

### 14) التنفيذ
```python
def main():
    adoc = Application.DocumentManager.MdiActiveDocument
    db = adoc.Database
    with Scope(adoc.LockDocument()):
        with Scope(db.TransactionManager.StartTransaction()) as t:
            items, fixed, pipes, unread = scan(t, db)
            t.Commit()
        skipped = "; ".join("{} x {}".format(v, k) for k, v in sorted(unread.items())) or "none"
        if not items:
            views = sorted(v["name"] for v in VIEWS.values() if v["kind"] == "ProfileView")
            return ["No movable profile labels found (check IN[0], layers and pinned labels).",
                    "Profile views: {} | Not measured: {}".format(", ".join(views) or "none", skipped)]
        if reset_only:
            return reset_all(db, items)
        board = Board(items, fixed, pipes)
        before = count_overlaps(board, items)
        touched, errors = arrange(db, board, items)
        after = count_overlaps(board, items)
        rows = report(db, board, items, touched, errors)
    headline = "DONE - {} labels moved. Overlaps: {} before, {} after.".format(
        len(touched), before, after)
    summary = "Labels checked: {} | Errors: {} | Not measured: {}".format(
        len(items), len(errors), skipped)
    return [headline, summary, rows]


try:
    OUT = main()
except Exception as ex:
    import traceback
    OUT = "Error: {}\n{}".format(ex, traceback.format_exc())
```
بيقرا الرسمة، يعدّ التداخلات، يرتّب، ويعدّها تاني، ويطلّع التقرير. لو حصل خطأ عام، نصه بيظهر كامل في الـ Watch.
