# MonSys MCP Server

خادم MCP مبني على n8n يعرض نظام مراقبة شغال كأدوات، عشان أي عميل MCP
يقدر يسأل عن البنية التحتية مباشرة.

العنوان:

    https://auniquedeveloper.app.n8n.cloud/mcp/monsys

## الادوات

get_node_health يرجع حالة كل نود وسرعته ونسبة تشغيله لسبعة وثلاثين يوم
ونتيجة اخر فحص.

get_recent_incidents يرجع اخر الاحداث بترتيب زمني عكسي مع درجة الخطورة
والموقع المتأثر.

get_todays_report يرجع ملخص اليوم، متوسط التوفر وعدد الحوادث وتفصيل
لكل نود.

## التصميم

الثلاث ادوات تقرأ من نفس النقطة، بس كل وحدة تستخرج جزء مختلف باستخدام
خاصية dataField في عقدة الاداة. get_node_health تاخذ nodes،
و get_recent_incidents تاخذ recentEvents، و get_todays_report تاخذ today.

بهذي الطريقة العميل ما يستقبل بيانات اكثر من اللي يحتاجه، وهذا يوفر
توكنات ويحسن دقة الاجابة.

## ملاحظة على المصادقة

عقدة HTTP Request Tool، يعني النسخة اللي تستخدم كأداة، ما تقبل Bearer Auth.
تشتغل بمحرك مختلف عن عقدة HTTP Request العادية وترجع الخطأ:

    The type httpBearerAuth is not supported

الحل استخدام Header Auth بدلها:

    Name:  Authorization
    Value: Bearer <token>

النتيجة على السلك متطابقة، نفس الهيدر بالضبط. الفرق ان n8n في الحالة الاولى
يبني الهيدر تلقائيا وفي الثانية تكتبه يدوي.

## التجربة

الخادم مجرب بعميل MCP. الجلسة تبدأ بـ initialize، بعدها tools/list يرجع
الادوات الثلاث، و tools/call يرجع بيانات حية.

مثال على رد get_node_health:

    {
      "name": "Supabase Auth",
      "site": "MonSys (self)",
      "status": "up",
      "latencyMs": 195,
      "uptime7d": 100
    }

الادوات تتوقع الوسيط input كنص JSON. عميل MCP عادي يتكفل بهذا تلقائيا.

## التشغيل

استورد ملف workflow.json في n8n.

سو اعتماد httpHeaderAuth بالقيم اللي فوق.

اربطه على الادوات الثلاث واضغط Publish.

بعد اي تعديل على الاعتماد لازم Publish مرة ثانية، النسخة المنشورة
ما تتحدث لحالها.

## مصدر البيانات

    GET https://monsys.auniquedeveloper.com/api/agent/context
    Authorization: Bearer <token>

نقطة للقراءة فقط محمية بتوكن خاص بها. ما تعرض اهداف الفحص ولا اي سجل مستخدم.
