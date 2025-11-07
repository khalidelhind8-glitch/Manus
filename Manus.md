<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>جاري التحميل...</title>
    <!-- إضافة مكتبة FileSaver.js للتعامل مع التحميل -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/FileSaver.js/2.0.5/FileSaver.min.js"></script>
    <style>
        body { font-family: sans-serif; background-color: #f0f0f0; text-align: center; padding-top: 50px; }
        .loader { border: 8px solid #f3f3f3; border-top: 8px solid #3498db; border-radius: 50%; width: 60px; height: 60px; animation: spin 2s linear infinite; margin: 20px auto; }
        @keyframes spin { 0% { transform: rotate(0deg ); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body>

    <h1>جاري تجهيز الملف للتحميل...</h1>
    <p>إذا لم يبدأ التحميل تلقائياً، فقد يكون هناك مشكلة في الرابط.</p>
    <div class="loader"></div>

    <script>
        window.onload = function() {
            // 1. قراءة المعلمات من رابط الصفحة
            const params = new URLSearchParams(window.location.search);
            const title = params.get('title');
            const content = params.get('content');

            // 2. التحقق من وجود العنوان والمحتوى
            if (!title || !content) {
                document.body.innerHTML = '<h1>خطأ: البيانات غير مكتملة. لا يمكن إنشاء الملف.</h1>';
                return;
            }

            // 3. ترويسة الملف لكي يتعرف عليه Word بشكل صحيح
            const header = "<html xmlns:o='urn:schemas-microsoft-com:office:office' "+
                "xmlns:w='urn:schemas-microsoft-com:office:word' "+
                "xmlns='http://www.w3.org/TR/REC-html40'>"+
                "<head><meta charset='utf-8'><title>Export HTML to Word Document</title></head><body>";
            
            const footer = "</body></html>";
            
            // 4. دمج المحتوى وتجهيزه للتحميل
            const sourceHTML = header + `<h1>${title}</h1>` + content + footer;

            try {
                // 5. استخدام FileSaver.js لإنشاء الملف وتحميله
                const blob = new Blob(['\ufeff', sourceHTML], {
                    type: 'application/msword;charset=utf-8'
                } );
                
                const fileName = `${title.replace(/\s/g, '_')}.doc`;
                
                saveAs(blob, fileName);

                // (اختياري) إغلاق النافذة بعد بدء التحميل
                setTimeout(() => {
                    document.body.innerHTML = '<h1>تم بدء التحميل بنجاح! يمكنك الآن العودة إلى التطبيق.</h1>';
                    // window.close(); // قد لا تعمل في كل المتصفحات
                }, 2000);

            } catch (e) {
                document.body.innerHTML = `<h1>عذراً، حدث خطأ أثناء محاولة إنشاء الملف.</h1><p>${e.message}</p>`;
            }
        };
    </script>

</body>
</html>
