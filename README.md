# مكتبة أكواد Ahmed — Civil 3D / Dynamo / Python

مكتبة لأكواد الأتمتة الخاصة بمشاريع البنية التحتية.
كل كود محفوظ كملف `.txt` علشان يتنسخ بسهولة ويتلصق في الـ Python Script node جوه Dynamo.

## تقسيم المكتبة

```
civil3d/                      ← كل ما يخص Civil 3D
└── dynamo/                   ← أكواد Dynamo (CPython3)
    ├── pipe-networks/        ← شبكات المواسير والـ Structures
    │   ├── corners-cogo/
    │   │   ├── README.md          ← الشرح والمدخلات والمخرجات
    │   │   └── corners-cogo.txt   ← الكود
    │   ├── swap-structures/
    │   │   ├── README.md
    │   │   └── swap-structures.txt
    │   └── clean-gravity/
    │       ├── README.md
    │       └── clean-gravity.txt
    ├── pressure-networks/    ← شبكات الضغط والـ Fittings
    │   ├── fitting-corners/
    │   │   ├── README.md
    │   │   └── fitting-corners.txt
    │   └── clean-pressure/
    │       ├── README.md
    │       └── clean-pressure.txt
    └── labels/               ← ترتيب الـ Labels للوحات
        ├── labels-plan/
        │   ├── README.md
        │   └── labels-plan.txt
        └── labels-profile/
            ├── README.md
            └── labels-profile.txt
templates/                    ← قوالب جاهزة تبدأ منها أي كود جديد
```

## فهرس المشاريع

كل مشروع ليه **اسم مختصر**، وهو نفس اسم الفولدر ونفس اسم ملف الكود.
لما تحب تعدّل في مشروع، قول لـ Claude اسمه المختصر بس، مثلاً: «عدّل في `corners-cogo`».

| الاسم المختصر | البرنامج | القسم | الوصف |
|---|---|---|---|
| [`corners-cogo`](civil3d/dynamo/pipe-networks/corners-cogo/) | Civil 3D + Dynamo (CPython3) | Pipe Networks | يقرا الـ Structures ويطلّع داتا الأربع أركان (الاسم، الركن، X، Y، Z) للـ nodes اللي بعده، من غير ما يعمل نقط في الرسمة |
| [`swap-structures`](civil3d/dynamo/pipe-networks/swap-structures/) | Civil 3D + Dynamo Player (CPython3) | Pipe Networks | من Dynamo Player: تحدد كذا Structure، وتختار Parts List وبعده Family وبعده Size، فيتغيّروا كلهم مرة واحدة |
| [`fitting-corners`](civil3d/dynamo/pressure-networks/fitting-corners/) | Civil 3D + Dynamo (CPython3) | Pressure Networks | يطلّع داتا الأربع أركان للـ Catches (أو أي موديل) المتعرّفة كـ Fitting في Pressure Network، من غير ما يعمل نقط في الرسمة |
| [`clean-gravity`](civil3d/dynamo/pipe-networks/clean-gravity/) | Civil 3D + Dynamo Player (CPython3) | Pipe Networks | يعمل scan ويمسح كل شبكات الـ Gravity الفاضية (مفيهاش Pipes ولا Structures) مرة واحدة |
| [`clean-pressure`](civil3d/dynamo/pressure-networks/clean-pressure/) | Civil 3D + Dynamo Player (CPython3) | Pressure Networks | يعمل scan ويمسح كل شبكات الضغط الفاضية (مفيهاش Pipes ولا Fittings ولا Appurtenances) مرة واحدة |
| [`labels-plan`](civil3d/dynamo/labels/labels-plan/) | Civil 3D + Dynamo Player (CPython3) | Labels | ينظّم الـ Labels المتداخلة في الـ Plan (مواسير، Structures، COGO Points) من غير ما يلمس اللي مش متداخل |
| [`labels-profile`](civil3d/dynamo/labels/labels-profile/) | Civil 3D + Dynamo Player (CPython3) | Labels | ينظّم الـ Labels المتداخلة في كل الـ Profile Views (أو واحد بالاسم)، وبيفضّل الحركة لفوق وتحت |

## قواعد إضافة مشروع جديد

1. اختار القسم المناسب، مثلاً `civil3d/dynamo/alignments/` أو `civil3d/dynamo/corridors/` أو `civil3d/dynamo/surfaces/`. ولو القسم مش موجود اعمله.
2. اختار للمشروع **اسم مختصر**: كلمتين إنجليزي صغيرين بينهم شَرطة، مثلاً `pipe-labels`. اتأكد إنه مش مكرر في الفهرس.
   الفولدر بيتسمى بالاسم ده، وملف الكود كمان (`pipe-labels.txt`).
3. جوه الفولدر حط:
   - `README.md` فيه الشرح والمدخلات والمخرجات.
   - ملف الكود بامتداد `.txt`، فيه الكود بس من غير شرح.
4. ابدأ الكود من القالب [`templates/dynamo_civil3d_cpython3_template.txt`](templates/dynamo_civil3d_cpython3_template.txt).
5. ضيف سطر للمشروع في جدول **فهرس المشاريع** اللي فوق.

## نسخ الكود بسرعة من GitHub
افتح ملف الـ `.txt` ودوس زرار **Copy raw file** (أيقونة النسخ فوق الملف على اليمين)، وبعدها الصقه في الـ Python node.
