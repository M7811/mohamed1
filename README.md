<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام إدارة الصفحات الموحد</title>
    <link rel="stylesheet" href="indx.css">
</head>
<body>

    <!-- الهيكل الثابت: شريط التنقل العلوي -->
    <header>
        <div class="logo">موقعي الإلكتروني</div>
        <nav>
            <ul>
                <li><a href="#" class="nav-link active" onclick="switchPage('home', this)">الرئيسية</a></li>
                <li><a href="#" class="nav-link" onclick="switchPage('about', this)">من نحن</a></li>
                <li><a href="#" class="nav-link" onclick="switchPage('services', this)">الخدمات</a></li>
                <li><a href="#" class="nav-link" onclick="switchPage('portfolio', this)">معرض الأعمال</a></li>
                <li><a href="#" class="nav-link" onclick="switchPage('contact', this)">اتصل بنا</a></li>
            </ul>
        </nav>
    </header>

    <!-- منطقة المحتوى المتغيرة ديناميكياً -->
    <main id="content-area">
        <!-- سيتم تحميل الصفحات هنا عبر الجافاسكريبت بالأسفل -->
    </main>

    <!-- الهيكل الثابت: الفوتر السفلي -->
    <footer>
        <p>جميع الحقوق محفوظة © 2026</p>
    </footer>

    <!-- محرك ربط الشاشات وتبديل المحتوى -->
    <script>
        // تعريف محتوى الشاشات الخمس داخل الهيكل الموحد
        const pages = {
            home: 
                <section class="hero">
                    <h1>مرحباً بك في موقعنا المتميز</h1>
                    <p>نحن هنا لنقدم لك أفضل الحلول والخدمات الرقمية التي تناسب تطلعاتك.</p>
                    <button class="btn" onclick="document.querySelector('[onclick*=\\'services\\']').click()">اكتشف خدماتنا</button>
                </section>
            ,
            about: 
                <section class="content-section">
                    <h2>من نحن؟</h2>
                    <p>نحن فريق عمل شغوف يسعى لتقديم حلول مبتكرة وذكية تساعد عملائنا على تحقيق أهدافهم بكفاءة عالية ودقة متناهية.</p>
                    <h3>رؤيتنا</h3>
                    <p>الريادة والتميز في تقديم أفضل الخدمات والتقنيات الحديثة في السوق.</p>
                </section>
            ,
            services: 
                <section class="content-section">
                    <h2>خدماتنا المتميزة</h2>
                    <div class="services-container">
                        <div class="card">
                            <h3>الخدمة الأولى</h3>
                            <p>وصف مختصر للخدمة الأولى وكيف يمكن أن تفيد العميل في أعماله.</p>
                        </div>
                        <div class="card">
                            <h3>الخدمة الثانية</h3>
                            <p>وصف مختصر للخدمة الثانية وما تتميز به من جودة وسرعة تنفيذ.</p>
                        </div>
                        <div class="card">
                            <h3>الخدمة الثالثة</h3>
                            <p>وصف مختصر للخدمة الثالثة المتاحة لدعم وتطوير المشاريع.</p>
                        </div>
                    </div>
                </section>
            ,
            portfolio: 
                <section class="content-section">
                    <h2>آخر مشاريعنا وأعمالنا</h2>
                    <div class="portfolio-grid">
                        <div class="portfolio-item">💼 مشروع نظام إدارة أتمتة البيانات</div>
                        <div class="portfolio-item">📊 مشروع تصميم الأنظمة الذكية</div>
                        <div class="portfolio-item">📱 تطبيق الهواتف الذكية الحديث</div>
                    </div>
                </section>
            ,
            contact: `
                <section class="content-section">
                    <h2>تواصل معنا</h2>
                    <p>يسعدنا الرد على استفساراتك، يمكنك مراسلتنا عبر النموذج التالي:</p>
                    <form class="contact-form" onsubmit="event.preventDefault(); alert('تم إرسال رسالتك بنجاح!');">
                        <input type="text" placeholder="الاسم الكامل" required>
                        <input type="email" placeholder="البريد الإلكتروني" required>
                        <textarea placeholder="رسالتك هنا..." rows="5" required></textarea>
                        <button type="submit" class="btn">إرسال الرسالة</button>
                    </form>
                </section>
            `
        };

        // دالة التبديل بين الشاشات
        function switchPage(pageKey, element) {
            // تغيير المحتوى المعروض
            document.getElementById('content-area').innerHTML = pages[pageKey];
            
            // تحديث زر القائمة النشط (Active Link)
            document.querySelectorAll('.nav-link').forEach(link => link.classList.remove('active'));
            if(element) element.classList.add('active');
        }

        // تشغيل الصفحة الرئيسية تلقائياً عند فتح الموقع لأول مرة
        window.onload = function() {
            switchPage('home');
        };
    </script>
</body>
</html>
