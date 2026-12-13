# دليل المناقشة بالعربي - Smart Academic Advisor

## 1. أشرح فكرة المشروع

مشروعنا اسمه Smart Academic Advisor، وهو نظام إرشاد أكاديمي ذكي. الهدف منه إنه يساعد في تحديد الطلاب المؤهلين لتسجيل مادة معينة بناءً على المواد اللي خلصوها والمتطلبات السابقة للمادة.

في النسخة الحالية ركزنا على مثال واضح: مادة Programming II ليها متطلب سابق واحد، وهو Programming I.

## 2. أشرح الـ Classes

- Person: بيمثل أي شخص.
- Student: بيمثل الطالب، وهو Subclass من Person.
- Course: بيمثل أي مادة دراسية.
- ComputingCourse: المواد التابعة لمجال الحاسبات.
- ProgrammingCourse: مواد البرمجة.
- IntroductoryProgrammingCourse: مواد البرمجة التمهيدية.
- ProgrammingI و ProgrammingII: المادتان المستخدمتان في المثال.
- MathematicsCourse: مادة رياضيات أضفناها كبيانات تجريبية لطالب غير مستوفٍ للمتطلب الموجود في المثال.
- EligibleForProgrammingII: Class معرفة منطقيًا، والـ Reasoner هو اللي بيحدد الأفراد اللي ينتموا ليها.

## 3. أشرح الـ Object Properties

- hasCompletedCourse: بتربط الطالب بالمادة اللي اجتازها.
- hasPrerequisite: بتربط المادة بالمتطلب السابق الخاص بيها.

مثال: Programming_II مرتبطة بـ Programming_I عن طريق hasPrerequisite.

## 4. أشرح الـ Data Properties

- studentID: الرقم التعريفي للطالب.
- fullName: اسم الطالب.
- courseCode: كود المادة.
- courseTitle: اسم المادة.

## 5. أشرح قاعدة الاستنتاج

عرفنا Class اسمها EligibleForProgrammingII بالتعريف المنطقي التالي:

EligibleForProgrammingII ≡ Student AND (hasCompletedCourse SOME ProgrammingI)

معنى الكلام: أي فرد هو Student وعنده علاقة hasCompletedCourse بمادة من نوع ProgrammingI، الـ Reasoner يقدر يستنتج إنه مؤهل لـ Programming II.

## 6. أشرح النتيجة

عندنا 3 طلاب تجريبيين:

- Alice اجتازت Programming I.
- Sara اجتازت Programming I.
- Omar اجتاز Mathematics I فقط.

بعد تشغيل HermiT، المفروض Alice وSara يظهروا كأفراد داخل EligibleForProgrammingII. دي نتيجة استنتاج، مش مجرد إننا كتبنا أسماءهم يدويًا داخل الـ Class.

## 7. خطوات الـ Demo قدام الدكتور

1. افتح Smart_Academic_Advisor.owl في Protégé.
2. اعرض Classes ووضح Student وCourse والتقسيمات الفرعية.
3. اعرض Object Properties ووضح العلاقات.
4. افتح Individuals واعرض الطلاب والمواد والبيانات.
5. افتح EligibleForProgrammingII واعرض الـ Equivalent Class definition.
6. من قائمة Reasoner اختار HermiT ثم Start reasoner.
7. اعرض الأفراد المستنتجين داخل EligibleForProgrammingII.
8. افتح DL Query ونفذ `EligibleForProgrammingII`.
9. احذف علاقة `Student_Sara hasCompletedCourse Programming_I` من بيانات Sara.
10. شغل Reasoner مرة ثانية ونفذ الاستعلام؛ المفروض Sara تختفي من النتائج المستنتجة، بينما Alice تظل موجودة.
11. وضح إن اختفاء Sara من النتائج معناه إن البيانات الحالية لم تعد كافية لاستنتاج أهليتها، وليس إثباتًا إنها رسبت في Programming I.

## 8. أسئلة متوقعة وإجابات قصيرة

**ما هو الـ Ontology؟**
هو تمثيل منظم للمعرفة في مجال معين، بيحدد الكيانات والعلاقات والخصائص بينها.

**ما الفرق بين Class و Individual؟**
الـ Class بيمثل نوع أو مجموعة، والـ Individual بيمثل عنصر محدد داخل المجموعة.

**ما الفرق بين Object Property و Data Property؟**
Object Property بتربط كيان بكيان، أما Data Property فبتربط الكيان بقيمة بيانات زي الاسم أو الرقم.

**ما وظيفة الـ Reasoner؟**
بيطبق القواعد والتعريفات المنطقية الموجودة في الـ Ontology عشان يتحقق من الاتساق ويستنتج معلومات جديدة.

**ليه استخدمنا HermiT؟**
لأنه Reasoner متوافق مع OWL 2 DL ويقدر يعالج التعريفات المنطقية اللي استخدمناها.

**هل استخدمنا SWRL؟**
لا، لأن قاعدة الأهلية قدرنا نمثلها باستخدام OWL Equivalent Class وقيْد someValuesFrom، وده كافي للمثال.

**ما هو DL Query؟**
أداة في Protégé بتسمح بكتابة استعلامات منطقية للبحث عن الأفراد أو الفئات اللي تحقق وصفًا معينًا.

**ليه Omar مش ظاهر ضمن المؤهلين؟**
لأن البيانات المسجلة له بتقول إنه اجتاز Mathematics I فقط، ومفيش علاقة تثبت اجتيازه Programming I.

**هل معنى اختفاء Sara إنها رسبت؟**
لا. في OWL بنستخدم Open World Assumption؛ غياب المعلومة مش دليل على عكسها. معنى النتيجة إن النظام لم يعد عنده معلومة كافية ليستنتج أهليتها.

## 9. ملاحظة قبل التسليم

بيانات الطلاب في المشروع افتراضية. أثناء المناقشة سجّل النتائج الفعلية اللي ظهرت عندك في Protégé داخل Test_Cases.md، وما تكتبش إن اختبارًا نجح إلا بعد ما تنفذه بنفسك.
