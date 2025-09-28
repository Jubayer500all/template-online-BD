# template-online-BD<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Template Online BD — সেরা ওয়েবসাইট ও ডক টেমপ্লেট</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <div class="mark">T</div>
        <div>
          <div class="brand">Template Online BD</div>
          <div class="tagline">বর্তমান ও ভবিষ্যতের জন্য সেরা টেমপ্লেট</div>
        </div>
      </div>
      <nav>
        <a href="index.html">হোম</a>
        <a href="shop.html">শপ</a>
        <a href="about.html">আমাদের সম্পর্কে</a>
        <a class="cta" href="#contact">অর্ডার করুন</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div class="left">
          <h1>কম খরচে, দ্রুত চালু করুন — প্রফেশনাল ওয়েব/ডক টেমপ্লেট</h1>
          <p class="lead">CV, বিজনেস, ই-কমার্স, পোর্টফলিও, ব্লগ ও প্রেজেন্টেশন টেমপ্লেট — সব একসাথে। অর্ডার করলে আমি সেটআপ করে দেবো এবং কাস্টমাইজ করব।</p>
          <a class="whatsapp" href="https://wa.me/8801719225427">WhatsApp-এ যোগাযোগ করুন</a>
        </div>
        <aside class="card">
          <h3>সার্ভিস প্যাকেজ</h3>
          <ul>
            <li>বেসিক টেমপ্লেট — ৫০০ টাকা</li>
            <li>স্ট্যান্ডার্ড (কাস্টমাইজড) — ১০০০ টাকা</li>
            <li>প্রো (ফুল সেটআপ + হোস্টিং) — আলোচনা সাপেক্ষে</li>
          </ul>
          <p><a class="cta" href="shop.html">সব টেমপ্লেট দেখুন</a></p>
        </aside>
      </section>

      <section id="contact">
        <h2>যোগাযোগ / অর্ডার</h2>
        <div class="card form-grid">
          <form onsubmit="event.preventDefault(); orderViaWhatsAppFromForm()">
            <input id="custName" placeholder="আপনার নাম" required>
            <input id="custPhone" placeholder="মোবাইল নম্বর" required>
            <textarea id="custMsg" placeholder="বার্তা (যেমন কোন টেমপ্লেট)" rows="4"></textarea>
            <button class="cta">WhatsApp-এ পাঠান</button>
          </form>
          <div>
            <h3>প্রশ্ন?</h3>
            <p>WhatsApp: +8801719225427</p>
            <p>হোস্টিং: GitHub Pages / Netlify ফ্রি, পরে ডোমেইন নিতে পারবেন।</p>
          </div>
        </div>
      </section>
    </main>

    <footer>
      <div>© Template Online BD — ২০২৫</div>
      <div>প্রাইভেসি · টার্মস</div>
    </footer>
  </div>

  <script>
    function orderViaWhatsAppFromForm(){
      const name = encodeURIComponent(document.getElementById('custName').value.trim());
      const phone = encodeURIComponent(document.getElementById('custPhone').value.trim());
      const msg = encodeURIComponent(document.getElementById('custMsg').value.trim());
      if(!name || !phone){ alert('নাম ও ফোন দিন'); return }
      const text = `হ্যালো Template Online BD. আমি অর্ডার করতে চাই। নাম: ${name} ফোন: ${phone} বার্তা: ${msg}`;
      const url = 'https://wa.me/8801719225427?text=' + encodeURIComponent(text);
      window.open(url,'_blank');
    }
  </script>
</body>
</html>
<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Shop — Template Online BD</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <div class="mark">T</div>
        <div class="brand">Template Online BD</div>
      </div>
      <nav>
        <a href="index.html">হোম</a>
        <a href="shop.html">শপ</a>
        <a href="about.html">আমাদের সম্পর্কে</a>
      </nav>
    </header>

    <main>
      <h1>সব টেমপ্লেট</h1>
      <div class="products">
        <div class="card">
          <h3>CV টেমপ্লেট</h3>
          <p>৫০০ টাকা</p>
          <a class="whatsapp" href="https://wa.me/8801719225427?text=CV অর্ডার">অর্ডার করুন</a>
        </div>
        <div class="card">
          <h3>বিজনেস টেমপ্লেট</h3>
          <p>১০০০ টাকা</p>
          <a class="whatsapp" href="https://wa.me/8801719225427?text=Business অর্ডার">অর্ডার করুন</a>
        </div>
        <div class="card">
          <h3>ই-কমার্স টেমপ্লেট</h3>
          <p>১৫০০ টাকা</p>
          <a class="whatsapp" href="https://wa.me/8801719225427?text=E-commerce অর্ডার">অর্ডার করুন</a>
        </div>
        <div class="card">
          <h3>পোর্টফলিও টেমপ্লেট</h3>
          <p>৭০০ টাকা</p>
          <a class="whatsapp" href="https://wa.me/8801719225427?text=Portfolio অর্ডার">অর্ডার করুন</a>
        </div>
      </div>
    </main>

    <footer>
      <div>© Template Online BD — ২০২৫</div>
    </footer>
  </div>
</body>
</html>
<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>About — Template Online BD</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <div class="mark">T</div>
        <div class="brand">Template Online BD</div>
      </div>
      <nav>
        <a href="index.html">হোম</a>
        <a href="shop.html">শপ</a>
        <a href="about.html">আমাদের সম্পর্কে</a>
      </nav>
    </header>

    <main>
      <h1>আমাদের সম্পর্কে</h1>
      <div class="about-box">
        <img src="assets/owner.png" alt="Owner" class="owner-pic">
        <div>
          <h2>Template Online BD</h2>
          <p>আমি ওয়েবসাইট ও ডকুমেন্ট টেমপ্লেট তৈরি করি। CV, বিজনেস, ই-কমার্স, পোর্টফলিও — সবকিছু এক জায়গায় পাবেন।</p>
          <p>যোগাযোগ: <a class="whatsapp" href="https://wa.me/8801719225427">WhatsApp</a></p>
        </div>
      </div>
    </main>

    <footer>
      <div>© Template Online BD — ২০২৫</div>
    </footer>
  </div>
</body>
</html>
<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>About — Template Online BD</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <div class="mark">T</div>
        <div class="brand">Template Online BD</div>
      </div>
      <nav>
        <a href="index.html">হোম</a>
        <a href="shop.html">শপ</a>
        <a href="about.html">আমাদের সম্পর্কে</a>
      </nav>
    </header>

    <main>
      <h1>আমাদের সম্পর্কে</h1>
      <div class="about-box">
        <img src="assets/owner.png" alt="Owner" class="owner-pic">
        <div>
          <h2>Template Online BD</h2>
          <p>আমি ওয়েবসাইট ও ডকুমেন্ট টেমপ্লেট তৈরি করি। CV, বিজনেস, ই-কমার্স, পোর্টফলিও — সবকিছু এক জায়গায় পাবেন।</p>
          <p>যোগাযোগ: <a class="whatsapp" href="https://wa.me/8801719225427">WhatsApp</a></p>
        </div>
      </div>
    </main>

    <footer>
      <div>© Template Online BD — ২০২৫</div>
    </footer>
  </div>
</body>
</html>
