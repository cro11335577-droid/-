```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>طلبك بلس | TALABUK plus - منيو المطعم الفاخر</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Amiri (Luxury Headings) & Cairo (Clean Arabic Body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,700;1,700&family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet">

  <!-- Tailwind Custom Configuration -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            obsidian: '#0b0b0c',
            charcoal: '#141416',
            surface: '#1a1a1e',
            gold: {
              DEFAULT: '#d4af37',
              light: '#f3e5ab',
              dark: '#aa8620',
            }
          },
          fontFamily: {
            cairo: ['Cairo', 'sans-serif'],
            amiri: ['Amiri', 'serif'],
          }
        }
      }
    }
  </script>

  <style>
    /* Base styling & smooth scroll */
    html {
      scroll-behavior: smooth;
    }
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #0b0b0c;
      color: #f5f2ea;
      overflow-x: hidden;
    }

    /* Custom Gold Gradient Text */
    .text-gold-gradient {
      background: linear-gradient(135deg, #f3e5ab 0%, #d4af37 50%, #aa8620 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    /* Custom Gold Gradient Button */
    .btn-gold {
      background: linear-gradient(135deg, #e5c35c 0%, #d4af37 50%, #b38f24 100%);
      color: #0b0b0c;
      transition: all 0.3s ease;
    }
    .btn-gold:hover {
      background: linear-gradient(135deg, #f3e5ab 0%, #e5c35c 50%, #d4af37 100%);
      transform: translateY(-2px);
      box-shadow: 0 8px 24px rgba(212, 175, 55, 0.25);
    }

    /* Subtle Hero Glow */
    .hero-glow {
      background: radial-gradient(circle at 50% 35%, rgba(212, 175, 55, 0.14) 0%, rgba(11, 11, 12, 0) 65%);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0b0b0c;
    }
    ::-webkit-scrollbar-thumb {
      background: #333338;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #d4af37;
    }
  </style>
</head>
<body class="antialiased selection:bg-gold selection:text-obsidian">

  <!-- Sticky Top Navigation Bar -->
  <header class="sticky top-0 z-40 w-full bg-obsidian/90 backdrop-blur-md border-b border-gold/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Brand Logo -->
        <a href="#home" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-full border border-gold/60 flex items-center justify-center bg-charcoal group-hover:border-gold transition">
            <svg class="w-5 h-5 text-gold" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
              <path d="M9 3h6v3H9zM10 6h4v2h-4zM6 12a4 4 0 014-4h4a4 4 0 014 4v7a2 2 0 01-2 2H8a2 2 0 01-2-2v-7z"/>
            </svg>
          </div>
          <div class="flex flex-col leading-tight">
            <span class="font-amiri text-xl sm:text-2xl font-bold text-gold-gradient">طلبك بلس</span>
            <span class="text-[10px] sm:text-xs tracking-widest text-gold-light/80 uppercase font-light">TALABUK plus</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-neutral-300">
          <a href="#home" class="hover:text-gold transition">الرئيسية</a>
          <a href="#catalog" class="hover:text-gold transition">المنيو</a>
          <a href="#catalog" onclick="filterByCategory('grills')" class="hover:text-gold transition">المشاوي والأطباق</a>
          <a href="#about" class="hover:text-gold transition">عن المطعم</a>
          <a href="#contact" class="hover:text-gold transition">تواصل معنا</a>
        </nav>

        <!-- Cart Button & Mobile Menu Toggle -->
        <div class="flex items-center gap-3">
          <button id="cart-toggle-btn" onclick="openCart()" aria-label="فتح سلة التسوق" class="relative p-2.5 sm:px-4 sm:py-2 rounded-full border border-gold/40 bg-charcoal hover:border-gold hover:bg-surface transition flex items-center gap-2 text-gold-light">
            <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="1.8">
              <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"/>
            </svg>
            <span class="hidden sm:inline text-sm font-semibold">السلة</span>
            <span id="cart-count-badge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-xs font-bold text-obsidian bg-gold rounded-full">0</span>
          </button>

          <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="md:hidden p-2.5 rounded-lg border border-white/10 text-neutral-300 hover:text-gold transition" aria-label="القائمة">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div id="mobile-menu" class="hidden md:hidden pb-4 pt-2 border-t border-white/10">
        <div class="flex flex-col gap-3 text-sm font-medium text-neutral-200">
          <a href="#home" onclick="toggleMobileMenu()" class="py-2 px-3 rounded-lg hover:bg-surface hover:text-gold transition">الرئيسية</a>
          <a href="#catalog" onclick="toggleMobileMenu()" class="py-2 px-3 rounded-lg hover:bg-surface hover:text-gold transition">المنيو</a>
          <a href="#catalog" onclick="filterByCategory('grills'); toggleMobileMenu()" class="py-2 px-3 rounded-lg hover:bg-surface hover:text-gold transition">المشاوي والأطباق</a>
          <a href="#about" onclick="toggleMobileMenu()" class="py-2 px-3 rounded-lg hover:bg-surface hover:text-gold transition">عن المطعم</a>
          <a href="#contact" onclick="toggleMobileMenu()" class="py-2 px-3 rounded-lg hover:bg-surface hover:text-gold transition">تواصل معنا</a>
        </div>
      </div>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="home" class="relative overflow-hidden py-20 sm:py-28 lg:py-32 border-b border-gold/15">
    <div class="hero-glow absolute inset-0 pointer-events-none"></div>
    <!-- Decorative subtle border accent -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full border border-gold/40 bg-charcoal/80 text-gold-light text-xs sm:text-sm mb-6">
        <span class="w-2 h-2 rounded-full bg-gold animate-pulse"></span>
        <span>أشهى المأكولات الشرقية والغربية • TALABUK plus</span>
      </div>

      <h1 class="font-amiri text-4xl sm:text-5xl lg:text-6xl font-bold text-gold-gradient leading-tight mb-6">
        اكتشف قائمة طعامنا الفاخرة
      </h1>

      <p class="max-w-2xl mx-auto text-base sm:text-lg text-neutral-300 leading-relaxed mb-10">
        اختر وجبتك المفضلة من منيو <span class="text-gold-light font-semibold">طلبك بلس</span> المحضرة يومياً بمكونات طازجة ونكهات أصيلة تصلك ساخنة أينما كنت.
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
        <a href="#catalog" class="btn-gold w-full sm:w-auto px-8 py-3.5 rounded-full font-bold text-sm sm:text-base shadow-lg">
          تصفح المنيو
        </a>
        <a id="hero-whatsapp-btn" href="https://wa.me/9647707853881?text=%D9%85%D8%B1%D8%AD%D8%A8%D8%A7%D9%8B%D8%8C%20%D8%A3%D8%B1%D8%BA%D8%A8%20%D8%A8%D8%B7%D9%84%D8%A8%20%D9%88%D8%AC%D8%A8%D8%A9%20%D9%85%D9%86%20%D9%85%D8%B7%D8%B9%D9%85%20%D8%B7%D9%84%D8%A8%D9%83%20%D8%A8%D9%84%D8%B3" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto px-8 py-3.5 rounded-full font-semibold text-sm sm:text-base border border-gold/50 text-gold-light hover:bg-gold/10 transition flex items-center justify-center gap-2">
          <svg class="w-5 h-5 text-gold" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/>
          </svg>
          اطلب عبر واتساب
        </a>
      </div>

      <!-- Highlights strip -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 mt-14 pt-8 border-t border-white/10 max-w-4xl mx-auto text-center">
        <div>
          <p class="text-gold font-bold text-lg">مكونات طازجة</p>
          <p class="text-xs text-neutral-400">تحضير يومي عند الطلب</p>
        </div>
        <div>
          <p class="text-gold font-bold text-lg">تغليف حراري</p>
          <p class="text-xs text-neutral-400">يصلك الطعام ساخناً</p>
        </div>
        <div>
          <p class="text-gold font-bold text-lg">توصيل سريع</p>
          <p class="text-xs text-neutral-400">لكافة المناطق</p>
        </div>
        <div>
          <p class="text-gold font-bold text-lg">طعم أصيل</p>
          <p class="text-xs text-neutral-400">بأيدي أمهر الطهاة</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Catalog Section -->
  <section id="catalog" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-10">
      <h2 class="font-amiri text-3xl sm:text-4xl font-bold text-gold-gradient mb-3">قائمة الطعام</h2>
      <p class="text-neutral-400 text-sm sm:text-base max-w-xl mx-auto">
        تصفح الأصناف حسب القسم واختر الحجم المناسب لك، ثم أضفها للسلة أو اطلبها مباشرة عبر واتساب.
      </p>
    </div>

    <!-- Interactive Category Filter Bar -->
    <div id="filter-bar" class="flex flex-wrap items-center justify-center gap-2.5 sm:gap-3 mb-12">
      <button onclick="filterByCategory('all')" data-category="all" class="filter-btn active px-5 py-2.5 rounded-full text-sm font-semibold border transition cursor-pointer">
        الكل
      </button>
      <button onclick="filterByCategory('grills')" data-category="grills" class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold border transition cursor-pointer">
        المشاوي والأطباق الرئيسية
      </button>
      <button onclick="filterByCategory('fastfood')" data-category="fastfood" class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold border transition cursor-pointer">
        البرغر والوجبات السريعة
      </button>
      <button onclick="filterByCategory('appetizers')" data-category="appetizers" class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold border transition cursor-pointer">
        المقبلات والمشروبات
      </button>
    </div>

    <!-- Product Catalog Grid -->
    <div id="products-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
      <!-- Products rendered dynamically by JavaScript -->
    </div>
  </section>

  <!-- About Section -->
  <section id="about" class="py-16 bg-charcoal border-y border-gold/15">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
      <span class="text-gold text-xs uppercase tracking-widest font-semibold">قصتنا</span>
      <h2 class="font-amiri text-3xl sm:text-4xl font-bold text-gold-gradient mt-2 mb-6">عن مطعم طلبك بلس</h2>
      <p class="text-neutral-300 leading-relaxed text-sm sm:text-base max-w-3xl mx-auto">
        في <strong class="text-gold-light">طلبك بلس (TALABUK plus)</strong> نؤمن بأن كل وجبة يجب أن تكون تجربة لا تُنسى. لذلك نختار أجود اللحوم والخضروات الطازجة يومياً، لنقدم لك أشهى المشاوي والوجبات السريعة والمقبلات مع خدمة طلب وتوصيل سريعة عبر الواتساب.
      </p>
    </div>
  </section>

  <!-- Footer -->
  <footer id="contact" class="bg-obsidian pt-14 pb-8 border-t border-gold/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-10 pb-10 border-b border-white/10">
        <!-- Brand Info -->
        <div>
          <h3 class="font-amiri text-2xl font-bold text-gold-gradient">طلبك بلس | TALABUK plus</h3>
          <p class="text-neutral-400 text-sm mt-3 leading-relaxed">
            وجهتك الأولى لأشهى المشاوي والأطباق الشرقية والغربية والوجبات السريعة.
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h4 class="text-gold-light font-bold mb-4 text-sm">روابط سريعة</h4>
          <ul class="space-y-2.5 text-sm text-neutral-400">
            <li><a href="#home" class="hover:text-gold transition">الرئيسية</a></li>
            <li><a href="#catalog" class="hover:text-gold transition">قائمة الطعام</a></li>
            <li><a href="#catalog" onclick="filterByCategory('grills')" class="hover:text-gold transition">المشاوي والأطباق</a></li>
            <li><a href="#about" class="hover:text-gold transition">عن المطعم</a></li>
          </ul>
        </div>

        <!-- Contact & Delivery -->
        <div>
          <h4 class="text-gold-light font-bold mb-4 text-sm">التواصل والتوصيل</h4>
          <p class="text-neutral-400 text-sm mb-4">
            خدمة التوصيل متوفرة إلى جميع محافظات العراق خلال 24 - 48 ساعة.
          </p>
          <div class="flex flex-wrap gap-3">
            <a href="https://wa.me/9647707853881" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-lg border border-gold/40 bg-charcoal text-xs text-gold-light hover:border-gold transition">
              واتساب: +964 770 785 3881
            </a>
            <a href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-lg border border-white/15 bg-charcoal text-xs text-neutral-300 hover:border-gold hover:text-gold transition">
              إنستغرام: @talabuk.plus
            </a>
          </div>
        </div>
      </div>

      <div class="pt-6 text-center text-xs text-neutral-500">
        © <span id="current-year"></span> طلبك بلس (TALABUK plus). جميع الحقوق محفوظة.
      </div>
    </div>
  </footer>

  <!-- Slide-over Shopping Cart Drawer -->
  <div id="cart-backdrop" onclick="closeCart()" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden transition-opacity"></div>

  <aside id="cart-drawer" class="fixed top-0 left-0 h-full w-full max-w-md bg-charcoal border-r border-gold/30 z-50 transform -translate-x-full transition-transform duration-300 ease-in-out flex flex-col shadow-2xl">
    <!-- Drawer Header -->
    <div class="flex items-center justify-between px-6 py-5 border-b border-white/10">
      <div class="flex items-center gap-2">
        <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"/>
        </svg>
        <h3 class="font-bold text-lg text-gold-light">سلة الطلبات</h3>
      </div>
      <button onclick="closeCart()" aria-label="إغلاق السلة" class="p-2 rounded-full hover:bg-surface text-neutral-400 hover:text-white transition">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <!-- Drawer Items List -->
    <div id="cart-items-container" class="flex-1 overflow-y-auto px-6 py-5 space-y-4">
      <!-- Items rendered dynamically -->
    </div>

    <!-- Drawer Footer -->
    <div class="border-t border-white/10 px-6 py-5 bg-obsidian/70">
      <div class="flex items-center justify-between mb-4">
        <span class="text-neutral-300 font-medium">الإجمالي:</span>
        <span id="cart-total-price" class="text-xl font-bold text-gold-gradient">0 د.ع</span>
      </div>
      <button id="checkout-whatsapp-btn" onclick="checkoutViaWhatsApp()" class="btn-gold w-full py-3.5 rounded-xl font-bold text-sm flex items-center justify-center gap-2 disabled:opacity-40 disabled:cursor-not-allowed">
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
          <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/>
        </svg>
        إتمام الطلب عبر واتساب
      </button>
    </div>
  </aside>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-6 right-6 z-50 hidden bg-charcoal border border-gold/60 text-gold-light px-5 py-3 rounded-xl shadow-2xl text-sm font-semibold flex items-center gap-2">
    <svg class="w-5 h-5 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
    </svg>
    <span id="toast-message">تمت الإضافة إلى السلة</span>
  </div>

  <!-- Application Logic -->
  <script>
    // Replace with your real WhatsApp number (international format without +)
    const WHATSAPP_NUMBER = '9647707853881';
    const CURRENCY = 'د.ع';

    // Menu Items Data
    const products = [
      {
        id: 'mixed-grill',
        name: 'مشاوي مشكلة ملكية',
        subtitle: 'كباب عراقي، تكة لحم، شيش طاووق مع خبز وتتبيلة خاصة',
        category: 'grills',
        categoryLabel: 'مشاوي وأطباق رئيسية',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Mixed+Grill',
        sizes: [
          { label: 'نصف كيلو', price: 22000 },
          { label: 'كيلو كامل', price: 42000 }
        ]
      },
      {
        id: 'iraqi-kebab',
        name: 'كباب عراقي فاخر',
        subtitle: 'لحم غنم طازج مشوي على الفحم مع طماطم وبصل مشوي',
        category: 'grills',
        categoryLabel: 'مشاوي وأطباق رئيسية',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Iraqi+Kebab',
        sizes: [
          { label: 'نفر (3 أسياخ)', price: 12000 },
          { label: 'نفرين (6 أسياخ)', price: 23000 }
        ]
      },
      {
        id: 'talabuk-burger',
        name: 'برغر طلبك بلس الخاص',
        subtitle: 'شريحتا لحم أنغوس مشوي مع جبن شيدر وصوص خاص وبطاطا',
        category: 'fastfood',
        categoryLabel: 'برغر ووجبات سريعة',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Special+Burger',
        sizes: [
          { label: 'سندويتش', price: 7500 },
          { label: 'وجبة مع بطاطا ومشروب', price: 10000 }
        ]
      },
      {
        id: 'medium-burger',
        name: 'بركر وسط',
        subtitle: 'شريحة لحم مشوي طازج مع جبن وخضار وصوص خاص',
        category: 'fastfood',
        categoryLabel: 'برغر ووجبات سريعة',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Medium+Burger',
        sizes: [
          { label: 'وسط', price: 6000 }
        ]
      },
      {
        id: 'smoke-burger',
        name: 'بركر سموك',
        subtitle: 'بركر لحم بصوص الباربيكيو المدخن والجبن الذائب',
        category: 'fastfood',
        categoryLabel: 'برغر ووجبات سريعة',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Smoke+Burger',
        sizes: [
          { label: 'عادي', price: 5000 }
        ]
      },
      {
        id: 'crispy-chicken',
        name: 'ريزو / كرسبي دجاج',
        subtitle: 'قطع دجاج مقرمشة متبلة مع أرز وصوص باربيكيو أو شيدر',
        category: 'fastfood',
        categoryLabel: 'برغر ووجبات سريعة',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Crispy+Chicken',
        sizes: [
          { label: 'عادي', price: 6500 },
          { label: 'عائلي', price: 16000 }
        ]
      },
      {
        id: 'hummus-moutabal',
        name: 'صحن مقبلات مشكل',
        subtitle: 'حمص بالطحينة، متبل، بابا غنوج، تبولة وفتوش طازج',
        category: 'appetizers',
        categoryLabel: 'مقبلات ومشروبات',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Appetizers',
        sizes: [
          { label: 'وسط', price: 5000 },
          { label: 'كبير', price: 8500 }
        ]
      },
      {
        id: 'fresh-juice',
        name: 'عصائر طبيعية طازجة',
        subtitle: 'برتقال، رمان، ليمون بالنعناع أو كوكتيل فواكه موسمية',
        category: 'appetizers',
        categoryLabel: 'مقبلات ومشروبات',
        image: 'https://placehold.co/600x420/141416/d4af37?text=Fresh+Juice',
        sizes: [
          { label: 'كوب وسط', price: 3000 },
          { label: 'كوب كبير', price: 4500 }
        ]
      }
    ];

    let currentCategory = 'all';
    const selectedSizeIndex = {};
    let cart = [];

    function initApp() {
      document.getElementById('current-year').textContent = new Date().getFullYear();
      products.forEach(p => selectedSizeIndex[p.id] = 0);
      renderFilterButtons();
      renderProducts();
      updateCartUI();
    }

    function toggleMobileMenu() {
      document.getElementById('mobile-menu').classList.toggle('hidden');
    }

    function filterByCategory(category) {
      currentCategory = category;
      renderFilterButtons();
      renderProducts();
    }

    function renderFilterButtons() {
      document.querySelectorAll('.filter-btn').forEach(btn => {
        const isActive = btn.dataset.category === currentCategory;
        if (isActive) {
          btn.className = 'filter-btn active px-5 py-2.5 rounded-full text-sm font-bold border border-gold bg-gold text-obsidian transition cursor-pointer';
        } else {
          btn.className = 'filter-btn px-5 py-2.5 rounded-full text-sm font-semibold border border-white/15 bg-charcoal text-neutral-300 hover:border-gold hover:text-gold transition cursor-pointer';
        }
      });
    }

    function selectSize(productId, index) {
      selectedSizeIndex[productId] = index;
      renderProducts();
    }

    function formatPrice(num) {
      return num.toLocaleString('en-US') + ' ' + CURRENCY;
    }

    function renderProducts() {
      const grid = document.getElementById('products-grid');
      const filtered = currentCategory === 'all'
        ? products
        : products.filter(p => p.category === currentCategory);

      grid.innerHTML = filtered.map(product => {
        const activeIdx = selectedSizeIndex[product.id] || 0;
        const activeSize = product.sizes[activeIdx];
        const sizeButtons = product.sizes.map((s, idx) => `
          <button onclick="selectSize('${product.id}', ${idx})"
            class="px-3 py-1.5 rounded-lg text-xs font-semibold border transition cursor-pointer ${idx === activeIdx ? 'border-gold bg-gold/20 text-gold-light' : 'border-white/15 text-neutral-400 hover:border-gold/60'}">
            ${s.label}
          </button>
        `).join('');

        return `
          <div class="bg-charcoal border border-white/10 hover:border-gold/50 rounded-2xl overflow-hidden flex flex-col transition duration-300 group shadow-lg">
            <div class="relative overflow-hidden h-52 bg-surface">
              <img src="${product.image}" alt="${product.name}"
                onerror="this.src='https://placehold.co/600x420/141416/d4af37?text=TALABUK+plus'"
                class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
              <span class="absolute top-3 right-3 px-3 py-1 rounded-full bg-obsidian/85 border border-gold/40 text-gold-light text-[11px] font-semibold">
                ${product.categoryLabel}
              </span>
            </div>
            <div class="p-5 flex-1 flex flex-col">
              <h3 class="font-amiri text-2xl font-bold text-gold-gradient mb-1">${product.name}</h3>
              <p class="text-xs text-neutral-400 leading-relaxed mb-4 flex-1">${product.subtitle}</p>
              <div class="flex flex-wrap gap-2 mb-4">${sizeButtons}</div>
              <div class="flex items-center justify-between pt-4 border-t border-white/10">
                <span class="text-lg font-bold text-gold-light">${formatPrice(activeSize.price)}</span>
                <button onclick="addToCart('${product.id}')" class="btn-gold px-4 py-2 rounded-xl text-xs font-bold cursor-pointer">
                  أضف للسلة
                </button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function addToCart(productId) {
      const product = products.find(p => p.id === productId);
      const sizeIdx = selectedSizeIndex[productId] || 0;
      const size = product.sizes[sizeIdx];
      const key = `${product.id}-${size.label}`;

      const existing = cart.find(item => item.key === key);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ key, name: product.name, size: size.label, price: size.price, qty: 1 });
      }
      updateCartUI();
      showToast(`تمت إضافة "${product.name}" للسلة`);
    }

    function changeQty(key, delta) {
      const item = cart.find(i => i.key === key);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.key !== key);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + (i.price * i.qty), 0);

      document.getElementById('cart-count-badge').textContent = totalCount;
      document.getElementById('cart-total-price').textContent = formatPrice(totalPrice);
      document.getElementById('checkout-whatsapp-btn').disabled = cart.length === 0;

      const container = document.getElementById('cart-items-container');
      if (cart.length === 0) {
        container.innerHTML = `<div class="text-center text-neutral-500 py-12 text-sm">السلة فارغة حالياً</div>`;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="bg-surface border border-white/10 rounded-xl p-4 flex items-center justify-between gap-3">
          <div>
            <h4 class="text-sm font-bold text-gold-light">${item.name}</h4>
            <p class="text-xs text-neutral-400">${item.size} • ${formatPrice(item.price)}</p>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="changeQty('${item.key}', -1)" class="w-7 h-7 rounded-lg bg-charcoal border border-white/15 text-neutral-200 hover:border-gold">-</button>
            <span class="text-sm font-bold w-5 text-center">${item.qty}</span>
            <button onclick="changeQty('${item.key}', 1)" class="w-7 h-7 rounded-lg bg-charcoal border border-white/15 text-neutral-200 hover:border-gold">+</button>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cart-backdrop').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('-translate-x-full');
    }

    function closeCart() {
      document.getElementById('cart-backdrop').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('-translate-x-full');
    }

    function showToast(msg) {
      const toast = document.getElementById('toast');
      document.getElementById('toast-message').textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => toast.classList.add('hidden'), 2400);
    }

    function checkoutViaWhatsApp() {
      if (cart.length === 0) return;
      const lines = ['مرحباً مطعم طلبك بلس، أرغب بطلب الوجبات التالية:', ''];
      let total = 0;
      cart.forEach((item, idx) => {
        const sub = item.price * item.qty;
        total += sub;
        lines.push(`${idx + 1}. ${item.name} (${item.size}) × ${item.qty} = ${formatPrice(sub)}`);
      });
      lines.push('', `الإجمالي: ${formatPrice(total)}`);
      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(lines.join('\n'))}`;
      window.open(url, '_blank', 'noopener,noreferrer');
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
```
