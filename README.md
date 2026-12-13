<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Hoàng Dung Travel - Thuê Xe Tự Lái, Có Tài & Du Lịch Đà Nẵng | hoangdungtravel.com</title>
  <meta name="description" content="Hoàng Dung Travel (hoangdungtravel.com) - Chuyên cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast, thuê xe có tài 4-29 chỗ, Limousine và đưa đón sân bay tại Đà Nẵng. Hotline: 0905.312.325." />

  <!-- Meta Thumbnail chia sẻ link trang web sử dụng Logo Hoàng Dung Travel -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Hoàng Dung Travel" />
  <meta property="og:url" content="https://hoangdungtravel.com/" />
  <meta property="og:title" content="Hoàng Dung Travel - Cho Thuê Xe Tự Lái & Du Lịch Uy Tín Đà Nẵng" />
  <meta property="og:description" content="Thuê xe 4-5-7 chỗ tự lái, xe điện VinFast, xe có tài 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng. Địa chỉ: 45/1 Trần Đức, Hòa Khánh, Đà Nẵng. Hotline: 0905.312.325." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc&sz=w1200" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Hoàng Dung Travel - hoangdungtravel.com" />
  <meta name="twitter:description" content="Dịch vụ cho thuê xe tự lái, xe có tài xế & tuyến du lịch Đà Nẵng - Hội An - Huế. Hotline: 0905.312.325" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc&sz=w1200" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc&sz=w256" />

  <!-- Font chữ Inter chuẩn hiện đại & dễ đọc -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              navy: '#0B3D6B',     // Màu chủ đạo đồng bộ logo du lịch - vận tải
              dark: '#07294A',
              light: '#EBF3FA',
              gold: '#D98A16',     // Điểm nhấn vàng đồng sang trọng theo nhận diện logo
              goldHover: '#BD750D',
              sale: '#D9534F',     // Màu badge giảm giá % chuẩn Flatsome
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chuẩn đảm bảo không lệch phải, không tràn viền trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #F7F8FA;
      color: #222222;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .hd-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 768px) {
      .hd-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Flatsome Section Title chuẩn UX Builder */
    .flatsome-title-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 8px;
    }
    .flatsome-title {
      position: relative;
      font-weight: 700;
      text-transform: uppercase;
      color: #0B3D6B;
      letter-spacing: 0.02em;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid #D98A16;
      display: inline-block;
    }

    /* Dropdown Menu Flatsome trên máy tính */
    .nav-dropdown-parent {
      position: relative;
    }
    .nav-dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 3px solid #D98A16;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 10px 25px rgba(11, 61, 107, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }
    .nav-dropdown-parent:hover .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Kích thước chuẩn của 2 Banner tự trượt:
       - Điện thoại: 300 x 250 px (tỷ lệ 6:5, căn giữa gọn, chữ cách xa viền)
       - Máy tính: tỷ lệ 1920 x 1000 px (đều bằng nhau tuyệt đối) */
    .banner-viewport {
      position: relative;
      width: 300px;
      height: 250px;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      overflow: hidden;
      border-radius: 10px;
      box-shadow: 0 8px 24px rgba(11, 61, 107, 0.14);
    }
    @media (min-width: 640px) {
      .banner-viewport {
        width: 100%;
        height: auto;
        aspect-ratio: 1920 / 1000;
        border-radius: 12px;
      }
    }
    .banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .banner-slide {
      min-width: 100%;
      width: 100%;
      height: 100%;
      position: relative;
      flex-shrink: 0;
      overflow: hidden;
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-card {
      background: #FFFFFF;
      border: 1px solid #EAECEF;
      border-radius: 8px;
      overflow: hidden;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }
    .flatsome-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 22px rgba(11, 61, 107, 0.1);
      border-color: #CBD5E1;
    }
    .flatsome-card img {
      transition: transform 0.35s ease;
    }
    .flatsome-card:hover img {
      transform: scale(1.04);
    }

    /* Badge giảm giá % ở góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #D98A16;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.18);
      letter-spacing: -0.02em;
    }

    /* Hiệu ứng rung nhẹ cho nút liên hệ nổi bật */
    @keyframes softPulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.06); }
    }
    .float-pulse {
      animation: softPulse 2.4s infinite ease-in-out;
    }

    /* Thanh cuộn ngang ẩn cho danh mục nhanh mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-[#F7F8FA] text-[#222222] antialiased">

  <!-- ==================== HEADER FLATSOME 2 HÀNG (KHÔNG CÓ NÚT GỌI NGAY & KHÔNG CÓ THANH UXBUILDER) ==================== -->
  <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- HÀNG 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng -->
    <div class="border-b border-gray-100 bg-white">
      <div class="hd-container py-2 md:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
          class="md:hidden p-2 rounded-lg text-brand-navy hover:bg-brand-light focus:outline-none flex-shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo Hoàng Dung Travel (Chỉnh gọn nhỏ lại) -->
        <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')" class="flex items-center gap-2 flex-shrink-0 group">
          <img
            src="https://drive.google.com/thumbnail?id=1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc&sz=w400"
            data-fallback="https://lh3.googleusercontent.com/d/1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc=w400"
            alt="Logo Hoàng Dung Travel"
            onerror="handleImgError(this, 'HOANG DUNG TRAVEL')"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[120px] sm:max-w-[140px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-[15px] font-extrabold text-brand-navy tracking-tight uppercase">Hoàng Dung Travel</span>
            <span class="text-[11px] font-medium text-brand-gold">hoangdungtravel.com</span>
          </div>
        </a>

        <!-- Ô Tìm Kiếm Ở Giữa (Hàng Trên) -->
        <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
          <div class="relative flex items-center w-full">
            <input
              id="search-input"
              type="text"
              placeholder="Tìm tên xe (Vios, Carnival, VF5, 16 chỗ...)"
              class="w-full pl-3.5 pr-10 py-2 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-navy focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm xe"
              class="absolute right-1 top-1/2 -translate-y-1/2 bg-brand-navy hover:bg-brand-gold text-white w-7 h-7 sm:w-8 sm:h-8 rounded-full flex items-center justify-center transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
              </svg>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ Hàng (Hàng Trên - Không để nút Gọi ngay trên Header) -->
        <button id="open-cart-btn" type="button" onclick="toggleCartDrawer(true)"
          class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 py-2 rounded-full border border-brand-navy/20 bg-brand-light/60 hover:bg-brand-navy hover:text-white text-brand-navy transition flex-shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-1.5 6h12M9 21a1 1 0 100-2 1 1 0 000 2zm8 0a1 1 0 100-2 1 1 0 000 2z" />
          </svg>
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ đặt xe</span>
          <span id="cart-count-badge" class="bg-brand-gold text-white text-[11px] font-bold min-w-[20px] h-5 px-1 rounded-full flex items-center justify-center">0</span>
        </button>
      </div>
    </div>

    <!-- HÀNG 2: Danh mục trang web (Trên máy tính viết liền trên 1 hàng chữ nhỏ gọn, không xuống dòng tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden md:block bg-brand-navy text-white w-full">
      <div class="hd-container">
        <ul class="flex flex-wrap items-center justify-center lg:justify-between gap-x-1 xl:gap-x-3 py-0.5 text-[12px] lg:text-[12.5px] font-semibold uppercase tracking-tight">
          <li>
            <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')"
              class="inline-flex items-center whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" onclick="resetFilterAndScroll('gioi-thieu')"
              class="inline-flex items-center whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown Thuê xe tự lái -->
          <li class="nav-dropdown-parent">
            <a href="#sec-4cho" onclick="resetFilterAndScroll('sec-4cho')"
              class="inline-flex items-center gap-1 whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              <span>Thuê xe tự lái</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown-menu text-gray-800 normal-case font-medium text-[13px]">
              <a href="#sec-4cho" onclick="scrollToCategory('sec-4cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe 4 chỗ tự lái</a>
              <a href="#sec-5cho" onclick="scrollToCategory('sec-5cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe 5 chỗ tự lái</a>
              <a href="#sec-7cho" onclick="scrollToCategory('sec-7cho')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe 7 chỗ tự lái</a>
              <a href="#sec-xedien" onclick="scrollToCategory('sec-xedien')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
              <a href="#sec-4cho" onclick="filterByTransmission('AT')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>

          <!-- Dropdown Thuê xe có tài xế -->
          <li class="nav-dropdown-parent">
            <a href="#sec-cotai" onclick="resetFilterAndScroll('sec-cotai')"
              class="inline-flex items-center gap-1 whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              <span>Thuê xe có tài xế</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown-menu text-gray-800 normal-case font-medium text-[13px]">
              <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe 4 chỗ có tài</a>
              <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe 7 chỗ có tài</a>
              <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe 16 chỗ</a>
              <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe 29 chỗ</a>
              <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe Limousine cao cấp</a>
            </div>
          </li>

          <!-- Dropdown Dịch vụ & Tuyến điểm -->
          <li class="nav-dropdown-parent">
            <a href="#sec-dichvu" onclick="resetFilterAndScroll('sec-dichvu')"
              class="inline-flex items-center gap-1 whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              <span>Dịch vụ & Tuyến điểm</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown-menu text-gray-800 normal-case font-medium text-[13px]">
              <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Đưa đón sân bay Đà Nẵng</a>
              <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-navy transition whitespace-nowrap">Thuê xe theo tháng</a>
            </div>
          </li>

          <li>
            <a href="#bang-gia" onclick="resetFilterAndScroll('bang-gia')"
              class="inline-flex items-center whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" onclick="resetFilterAndScroll('tin-tuc')"
              class="inline-flex items-center whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" onclick="resetFilterAndScroll('lien-he')"
              class="inline-flex items-center whitespace-nowrap px-2.5 py-2.5 hover:text-brand-gold transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn gọn trên điện thoại -->
    <div class="md:hidden bg-brand-navy text-white border-t border-white/10">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-2 gap-2 text-[11.5px] font-semibold">
        <a href="#sec-4cho" onclick="scrollToCategory('sec-4cho')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Xe 4 chỗ</a>
        <a href="#sec-5cho" onclick="scrollToCategory('sec-5cho')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Xe 5 chỗ</a>
        <a href="#sec-7cho" onclick="scrollToCategory('sec-7cho')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Xe 7 chỗ</a>
        <a href="#sec-xedien" onclick="scrollToCategory('sec-xedien')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Xe điện VinFast</a>
        <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Xe có tài xế</a>
        <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Dịch vụ & Tuyến</a>
        <a href="#bang-gia" onclick="scrollToCategory('bang-gia')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Bảng giá</a>
        <a href="#tin-tuc" onclick="scrollToCategory('tin-tuc')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Tin tức</a>
        <a href="#lien-he" onclick="scrollToCategory('lien-he')" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-gold transition">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MENU TRƯỢT TRÊN ĐIỆN THOẠI (MOBILE DRAWER) ==================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleMobileDrawer(false)"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[290px] max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
    <div class="p-4 bg-brand-navy text-white flex items-center justify-between">
      <div class="flex items-center gap-2">
        <img
          src="https://drive.google.com/thumbnail?id=1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc&sz=w200"
          data-fallback="https://lh3.googleusercontent.com/d/1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc=w200"
          onerror="handleImgError(this, 'HD')"
          alt="Logo"
          class="h-8 w-auto object-contain bg-white rounded p-0.5"
        />
        <span class="font-bold text-sm uppercase">Hoàng Dung Travel</span>
      </div>
      <button type="button" onclick="toggleMobileDrawer(false)" class="p-1.5 rounded-lg hover:bg-white/15" aria-label="Đóng menu">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div class="overflow-y-auto flex-1 divide-y divide-gray-100 text-sm">
      <a href="#trang-chu" onclick="mobileNavClick('trang-chu')" class="block px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">Trang chủ</a>
      <a href="#gioi-thieu" onclick="mobileNavClick('gioi-thieu')" class="block px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">Giới thiệu</a>

      <!-- Accordion Thuê xe tự lái -->
      <div>
        <button type="button" onclick="toggleSubmenu('mob-sub-1')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">
          <span>Thuê xe tự lái</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
        </button>
        <div id="mob-sub-1" class="bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-[13px] text-gray-700">
          <a href="#sec-4cho" onclick="mobileNavClick('sec-4cho')" class="block py-2 hover:text-brand-navy">• Thuê xe 4 chỗ tự lái</a>
          <a href="#sec-5cho" onclick="mobileNavClick('sec-5cho')" class="block py-2 hover:text-brand-navy">• Thuê xe 5 chỗ tự lái</a>
          <a href="#sec-7cho" onclick="mobileNavClick('sec-7cho')" class="block py-2 hover:text-brand-navy">• Thuê xe 7 chỗ tự lái</a>
          <a href="#sec-xedien" onclick="mobileNavClick('sec-xedien')" class="block py-2 hover:text-brand-navy">• Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
          <a href="#sec-4cho" onclick="mobileNavClick('sec-4cho')" class="block py-2 hover:text-brand-navy">• Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion Thuê xe có tài xế -->
      <div>
        <button type="button" onclick="toggleSubmenu('mob-sub-2')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">
          <span>Thuê xe có tài xế</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
        </button>
        <div id="mob-sub-2" class="bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-[13px] text-gray-700 hidden">
          <a href="#sec-cotai" onclick="mobileNavClick('sec-cotai')" class="block py-2 hover:text-brand-navy">• Thuê xe 4 chỗ có tài</a>
          <a href="#sec-cotai" onclick="mobileNavClick('sec-cotai')" class="block py-2 hover:text-brand-navy">• Thuê xe 7 chỗ có tài</a>
          <a href="#sec-cotai" onclick="mobileNavClick('sec-cotai')" class="block py-2 hover:text-brand-navy">• Thuê xe 16 chỗ</a>
          <a href="#sec-cotai" onclick="mobileNavClick('sec-cotai')" class="block py-2 hover:text-brand-navy">• Thuê xe 29 chỗ</a>
          <a href="#sec-cotai" onclick="mobileNavClick('sec-cotai')" class="block py-2 hover:text-brand-navy">• Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion Dịch vụ & Tuyến điểm -->
      <div>
        <button type="button" onclick="toggleSubmenu('mob-sub-3')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">
          <span>Dịch vụ & Tuyến điểm</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" /></svg>
        </button>
        <div id="mob-sub-3" class="bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-[13px] text-gray-700 hidden">
          <a href="#sec-dichvu" onclick="mobileNavClick('sec-dichvu')" class="block py-2 hover:text-brand-navy">• Đưa đón sân bay Đà Nẵng</a>
          <a href="#sec-dichvu" onclick="mobileNavClick('sec-dichvu')" class="block py-2 hover:text-brand-navy">• Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#sec-dichvu" onclick="mobileNavClick('sec-dichvu')" class="block py-2 hover:text-brand-navy">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#sec-dichvu" onclick="mobileNavClick('sec-dichvu')" class="block py-2 hover:text-brand-navy">• Thuê xe đi Huế – Lăng Cô</a>
          <a href="#sec-dichvu" onclick="mobileNavClick('sec-dichvu')" class="block py-2 hover:text-brand-navy">• Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#sec-dichvu" onclick="mobileNavClick('sec-dichvu')" class="block py-2 hover:text-brand-navy">• Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="mobileNavClick('bang-gia')" class="block px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">Bảng giá</a>
      <a href="#tin-tuc" onclick="mobileNavClick('tin-tuc')" class="block px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">Tin tức</a>
      <a href="#lien-he" onclick="mobileNavClick('lien-he')" class="block px-4 py-3 font-semibold text-brand-navy hover:bg-brand-light">Liên hệ</a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-semibold text-brand-navy">Hotline / Zalo: 0905.312.325</p>
      <p>45/1 Trần Đức, Hòa Khánh, Đà Nẵng</p>
    </div>
  </aside>

  <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 MÁY TÍNH | 300x250 ĐIỆN THOẠI | CHỮ CÁCH XA VIỀN) -->
    <section class="pt-3 pb-4 md:pt-4 md:pb-6">
      <div class="hd-container">
        <div class="banner-viewport bg-brand-navy" id="hero-slider">
          <div class="banner-track" id="banner-track">

            <!-- BANNER 1: Thuê Xe Tự Lái & Xe Điện VinFast Đời Mới -->
            <div class="banner-slide flex items-center bg-gradient-to-br from-[#062442] via-[#0B3D6B] to-[#13568F]">
              <!-- Ảnh nền xe mờ nhẹ bên phải (chỉ trang trí sâu trong banner) -->
              <img
                src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
                data-fallback="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1600"
                onerror="handleImgError(this, 'Hoang Dung Travel')"
                alt="Banner Hoàng Dung Travel Thuê Xe Tự Lái Đà Nẵng"
                class="absolute inset-0 w-full h-full object-cover opacity-30 mix-blend-luminosity"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#062442]/95 via-[#0B3D6B]/85 to-[#062442]/65"></div>

              <!-- Vùng an toàn chứa nội dung & ảnh nổi bật cách xa hoàn toàn 4 viền banner -->
              <div class="relative z-10 w-full h-full flex flex-col sm:flex-row items-center justify-center sm:justify-between px-7 py-6 sm:px-12 md:px-20 lg:px-28 sm:py-10 md:py-14 gap-3 sm:gap-8">
                <div class="w-full sm:w-[58%] text-center sm:text-left text-white space-y-1.5 sm:space-y-3 md:space-y-4">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                    HOÀNG DUNG TRAVEL • ĐÀ NẴNG
                  </p>
                  <h1 class="text-[15px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl font-extrabold tracking-tight text-white">
                    Thuê Xe Tự Lái & Xe Điện Đời Mới
                  </h1>
                  <p class="text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg text-blue-100">
                    4 – 5 – 7 chỗ & VinFast VF5, VF6, VF7. Giao xe tận sân bay Đà Nẵng, thủ tục nhanh gọn.
                  </p>
                  <div class="pt-1.5 sm:pt-2 flex items-center justify-center sm:justify-start gap-2 sm:gap-3">
                    <a href="#sec-4cho" onclick="scrollToCategory('sec-4cho')"
                      class="inline-block bg-brand-gold hover:bg-brand-goldHover text-white font-bold text-[11px] sm:text-sm md:text-base px-4 py-1.5 sm:px-6 sm:py-2.5 md:px-8 md:py-3 rounded-full shadow-lg transition">
                      Xem Xe Ngay
                    </a>
                    <a href="#bao-gia" onclick="scrollToCategory('bao-gia')"
                      class="inline-block bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-sm md:text-base px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-full transition">
                      Nhận Báo Giá
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh xe nổi bật trên màn hình vừa & lớn -->
                <div class="hidden sm:flex sm:w-[40%] items-center justify-center">
                  <div class="w-full max-w-[480px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-brand-gold/60 shadow-2xl bg-white/10">
                    <img
                      src="https://drive.google.com/thumbnail?id=1cK8uMNucSxTTQaeBliWThdlksb9C5o05&sz=w1000"
                      data-fallback="https://lh3.googleusercontent.com/d/1cK8uMNucSxTTQaeBliWThdlksb9C5o05=w1000"
                      onerror="handleImgError(this, 'Xe Tự Lái Đời Mới')"
                      alt="Xe tự lái đời mới Hoàng Dung Travel"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2: Thuê Xe Có Tài Xế, Limousine & Tuyến Du Lịch Miền Trung -->
            <div class="banner-slide flex items-center bg-gradient-to-br from-[#0A2E52] via-[#104A7A] to-[#07233E]">
              <img
                src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1600"
                data-fallback="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG=w1600"
                onerror="handleImgError(this, 'Xe Du Lich Da Nang')"
                alt="Banner Hoàng Dung Travel Thuê Xe Có Tài & Tuyến Du Lịch"
                class="absolute inset-0 w-full h-full object-cover opacity-30 mix-blend-luminosity"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#07233E]/95 via-[#0B3D6B]/85 to-[#07233E]/65"></div>

              <!-- Vùng an toàn chứa nội dung & ảnh cách xa 4 viền banner -->
              <div class="relative z-10 w-full h-full flex flex-col sm:flex-row items-center justify-center sm:justify-between px-7 py-6 sm:px-12 md:px-20 lg:px-28 sm:py-10 md:py-14 gap-3 sm:gap-8">
                <div class="w-full sm:w-[58%] text-center sm:text-left text-white space-y-1.5 sm:space-y-3 md:space-y-4">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                    XE DU LỊCH 4 – 29 CHỖ & LIMOUSINE
                  </p>
                  <h2 class="text-[15px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl font-extrabold tracking-tight text-white">
                    Đưa Đón Sân Bay & Tour Miền Trung
                  </h2>
                  <p class="text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg text-blue-100">
                    Đà Nẵng – Hội An – Bà Nà Hills – Huế. Tài xế chuyên nghiệp, đón đúng giờ, giá trọn gói.
                  </p>
                  <div class="pt-1.5 sm:pt-2 flex items-center justify-center sm:justify-start gap-2 sm:gap-3">
                    <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')"
                      class="inline-block bg-brand-gold hover:bg-brand-goldHover text-white font-bold text-[11px] sm:text-sm md:text-base px-4 py-1.5 sm:px-6 sm:py-2.5 md:px-8 md:py-3 rounded-full shadow-lg transition">
                      Xe Có Tài Xế
                    </a>
                    <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')"
                      class="inline-block bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-sm md:text-base px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-full transition">
                      Xem Tuyến Điểm
                    </a>
                  </div>
                </div>

                <!-- Khung ảnh xe nổi bật trên màn hình vừa & lớn -->
                <div class="hidden sm:flex sm:w-[40%] items-center justify-center">
                  <div class="w-full max-w-[480px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-brand-gold/60 shadow-2xl bg-white/10">
                    <img
                      src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w1000"
                      data-fallback="https://lh3.googleusercontent.com/d/1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs=w1000"
                      onerror="handleImgError(this, 'Đưa Đón Sân Bay')"
                      alt="Đưa đón sân bay Đà Nẵng Hoàng Dung Travel"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút điều hướng Banner (nằm gọn sát mép không đè chữ) -->
          <button type="button" onclick="changeSlide(-1)" aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-gold text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
          <button type="button" onclick="changeSlide(1)" aria-label="Banner tiếp theo"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-gold text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>

          <!-- Chấm chỉ báo Slide -->
          <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1" class="w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-brand-gold transition-all"></button>
            <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2" class="w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- KHU VỰC HIỂN THỊ KẾT QUẢ TÌM KIẾM (ẨN KHI KHÔNG TÌM) -->
    <section id="search-results-section" class="hidden py-4">
      <div class="hd-container">
        <div class="bg-white rounded-xl border border-brand-navy/20 p-4 shadow-sm">
          <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-4 border-b border-gray-200">
            <h2 id="search-results-title" class="text-sm md:text-base font-bold text-brand-navy uppercase">Kết quả tìm kiếm</h2>
            <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-white bg-brand-navy hover:bg-brand-gold px-3 py-1.5 rounded-full transition">
              Hiển thị tất cả
            </button>
          </div>
          <div id="search-results-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </div>
    </section>

    <!-- THANH CAM KẾT NGẮN GỌN CHUẨN UX BUILDER -->
    <section class="py-2 md:py-3">
      <div class="hd-container">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
          <div class="bg-white rounded-lg border border-gray-200 p-3 flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-full bg-brand-light text-brand-navy flex items-center justify-center flex-shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs sm:text-[13px] font-bold text-brand-navy leading-tight">Xe đời mới 100%</p>
              <p class="text-[11px] text-gray-500 leading-tight mt-0.5">Bảo dưỡng sạch sẽ</p>
            </div>
          </div>
          <div class="bg-white rounded-lg border border-gray-200 p-3 flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-full bg-brand-light text-brand-navy flex items-center justify-center flex-shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs sm:text-[13px] font-bold text-brand-navy leading-tight">Giao xe tận nơi</p>
              <p class="text-[11px] text-gray-500 leading-tight mt-0.5">Sân bay & nội thành ĐN</p>
            </div>
          </div>
          <div class="bg-white rounded-lg border border-gray-200 p-3 flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-full bg-brand-light text-brand-navy flex items-center justify-center flex-shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs sm:text-[13px] font-bold text-brand-navy leading-tight">Giá minh bạch</p>
              <p class="text-[11px] text-gray-500 leading-tight mt-0.5">Không phí ẩn phát sinh</p>
            </div>
          </div>
          <div class="bg-white rounded-lg border border-gray-200 p-3 flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-full bg-brand-light text-brand-navy flex items-center justify-center flex-shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs sm:text-[13px] font-bold text-brand-navy leading-tight">Hỗ trợ 24/7</p>
              <p class="text-[11px] text-gray-500 leading-tight mt-0.5">Đồng hành mọi cung đường</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE / 4 CỘT MÁY TÍNH) ==================== -->
    <div id="catalog-sections" class="space-y-7 md:space-y-10 py-4 md:py-6">

      <!-- 1. THUÊ XE 4 CHỖ TỰ LÁI -->
      <section id="sec-4cho" class="scroll-mt-28">
        <div class="hd-container">
          <div class="flatsome-title-wrap">
            <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Thuê xe 4 chỗ tự lái</h2>
            <a href="#bao-gia" onclick="scrollToCategory('bao-gia')" class="text-[12px] font-semibold text-brand-navy hover:text-brand-gold whitespace-nowrap">Đặt xe nhanh →</a>
          </div>
          <div id="grid-4cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 2. THUÊ XE 5 CHỖ TỰ LÁI -->
      <section id="sec-5cho" class="scroll-mt-28">
        <div class="hd-container">
          <div class="flatsome-title-wrap">
            <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Thuê xe 5 chỗ tự lái</h2>
            <a href="#bao-gia" onclick="scrollToCategory('bao-gia')" class="text-[12px] font-semibold text-brand-navy hover:text-brand-gold whitespace-nowrap">Đặt xe nhanh →</a>
          </div>
          <div id="grid-5cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 3. THUÊ XE 7 CHỖ TỰ LÁI -->
      <section id="sec-7cho" class="scroll-mt-28">
        <div class="hd-container">
          <div class="flatsome-title-wrap">
            <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Thuê xe 7 chỗ tự lái</h2>
            <a href="#bao-gia" onclick="scrollToCategory('bao-gia')" class="text-[12px] font-semibold text-brand-navy hover:text-brand-gold whitespace-nowrap">Đặt xe nhanh →</a>
          </div>
          <div id="grid-7cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 4. THUÊ XE ĐIỆN VINFAST -->
      <section id="sec-xedien" class="scroll-mt-28">
        <div class="hd-container">
          <div class="flatsome-title-wrap">
            <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
            <a href="#bao-gia" onclick="scrollToCategory('bao-gia')" class="text-[12px] font-semibold text-brand-navy hover:text-brand-gold whitespace-nowrap">Đặt xe nhanh →</a>
          </div>
          <div id="grid-xedien" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 5. THUÊ XE CÓ TÀI XẾ -->
      <section id="sec-cotai" class="scroll-mt-28">
        <div class="hd-container">
          <div class="flatsome-title-wrap">
            <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Thuê xe có tài xế</h2>
            <a href="#bao-gia" onclick="scrollToCategory('bao-gia')" class="text-[12px] font-semibold text-brand-navy hover:text-brand-gold whitespace-nowrap">Báo giá lộ trình →</a>
          </div>
          <div id="grid-cotai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 6. DỊCH VỤ & TUYẾN ĐIỂM -->
      <section id="sec-dichvu" class="scroll-mt-28">
        <div class="hd-container">
          <div class="flatsome-title-wrap">
            <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Dịch vụ & Tuyến điểm</h2>
            <a href="#bao-gia" onclick="scrollToCategory('bao-gia')" class="text-[12px] font-semibold text-brand-navy hover:text-brand-gold whitespace-nowrap">Tư vấn tuyến →</a>
          </div>
          <div id="grid-dichvu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

    </div>

    <!-- ==================== GIỚI THIỆU HOÀNG DUNG TRAVEL ==================== -->
    <section id="gioi-thieu" class="py-6 md:py-10 bg-white border-y border-gray-200 scroll-mt-24">
      <div class="hd-container">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Giới thiệu Hoàng Dung Travel</h2>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
          <div class="md:col-span-5">
            <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm aspect-[16/10] bg-gray-100">
              <img
                src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1000"
                data-fallback="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1000"
                onerror="handleImgError(this, 'Hoàng Dung Travel Đà Nẵng')"
                alt="Đội xe du lịch Hoàng Dung Travel Đà Nẵng"
                class="w-full h-full object-cover"
              />
            </div>
          </div>
          <div class="md:col-span-7 space-y-3 text-sm text-gray-700 leading-relaxed">
            <h3 class="text-lg md:text-xl font-bold text-brand-navy">Hoàng Dung Travel – Đồng Hành Mọi Nẻo Đường Miền Trung</h3>
            <p>
              Tọa lạc tại <strong>45/1 Trần Đức, Hòa Khánh, Đà Nẵng</strong>, <strong>Hoàng Dung Travel (hoangdungtravel.com)</strong> chuyên cung cấp dịch vụ cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast đời mới, thuê xe số sàn / số tự động và thuê xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine cao cấp.
            </p>
            <p>
              Tất cả đầu xe tại Hoàng Dung Travel đều được vệ sinh sạch sẽ, kiểm tra kỹ thuật định kỳ trước khi giao nhận. Chúng tôi hỗ trợ giao nhận xe tận nơi tại sân bay Quốc tế Đà Nẵng, ga tàu và các khách sạn trong trung tâm thành phố với thủ tục nhanh gọn, minh bạch.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2">
              <div class="p-3 rounded-lg bg-brand-light/70 border border-brand-navy/10">
                <p class="text-lg font-extrabold text-brand-navy">50+</p>
                <p class="text-xs text-gray-600">Đầu xe đời mới</p>
              </div>
              <div class="p-3 rounded-lg bg-brand-light/70 border border-brand-navy/10">
                <p class="text-lg font-extrabold text-brand-navy">24/7</p>
                <p class="text-xs text-gray-600">Giao xe linh hoạt</p>
              </div>
              <div class="p-3 rounded-lg bg-brand-light/70 border border-brand-navy/10 col-span-2 sm:col-span-1">
                <p class="text-lg font-extrabold text-brand-gold">0905.312.325</p>
                <p class="text-xs text-gray-600">Tư vấn & đặt xe nhanh</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME ==================== -->
    <section id="bang-gia" class="py-6 md:py-10 scroll-mt-24">
      <div class="hd-container">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Bảng giá tham khảo</h2>
          <span class="text-xs text-gray-500">Cập nhật tại Đà Nẵng</span>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-brand-navy text-white">
                  <th class="py-3 px-3 sm:px-4 font-semibold">Nhóm dịch vụ / Dòng xe</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Loại xe tiêu biểu</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Đơn giá ưu đãi</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold hidden sm:table-cell">Ghi chú</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-gray-100">
                <tr class="hover:bg-brand-light/40">
                  <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Thuê xe 4 chỗ tự lái</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-700">Vios 2021 AT, Cerato 2020, Mazda 3, Elantra</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-gold whitespace-nowrap">650.000đ – 750.000đ/ngày</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-500 hidden sm:table-cell">Số tự động & Số sàn</td>
                </tr>
                <tr class="hover:bg-brand-light/40">
                  <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Thuê xe 5 chỗ tự lái</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-700">Kia Sonet 2023, Mazda CX-3, CX-5, Peugeot 3008</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-gold whitespace-nowrap">800.000đ – 1.100.000đ/ngày</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-500 hidden sm:table-cell">Gầm cao rộng rãi</td>
                </tr>
                <tr class="hover:bg-brand-light/40">
                  <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Thuê xe 7 chỗ tự lái</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-700">Xpander 2022, Sorento 2021, Sedona, Carnival</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-gold whitespace-nowrap">850.000đ – 1.850.000đ/ngày</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-500 hidden sm:table-cell">Phù hợp gia đình, đoàn</td>
                </tr>
                <tr class="hover:bg-brand-light/40">
                  <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Thuê xe điện VinFast</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-700">VinFast VF5, VF6, VF7, VF8</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-gold whitespace-nowrap">650.000đ – 1.350.000đ/ngày</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-500 hidden sm:table-cell">Êm ái, tiết kiệm nhiên liệu</td>
                </tr>
                <tr class="hover:bg-brand-light/40">
                  <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Thuê xe có tài xế</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-700">4 chỗ, 7 chỗ, 16 chỗ, 29 chỗ, Limousine</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-gold whitespace-nowrap">Từ 900.000đ/chuyến</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-500 hidden sm:table-cell">Trọn gói tài xế & xăng dầu</td>
                </tr>
                <tr class="hover:bg-brand-light/40">
                  <td class="py-3 px-3 sm:px-4 font-semibold text-brand-navy">Đưa đón sân bay & Tuyến điểm</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-700">Sân bay ĐN, Hội An, Bà Nà Hills, Huế, Cưới hỏi</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-gold whitespace-nowrap">Từ 250.000đ/lượt</td>
                  <td class="py-3 px-3 sm:px-4 text-gray-500 hidden sm:table-cell">Giảm giá khi đặt khứ hồi</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC / CẨM NANG) ==================== -->
    <section id="tin-tuc" class="py-6 md:py-10 bg-white border-y border-gray-200 scroll-mt-24">
      <div class="hd-container">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Tin tức & Cẩm nang thuê xe</h2>
        </div>
        <div id="blog-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia" class="py-6 md:py-10 scroll-mt-24">
      <div class="hd-container">
        <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden">
          <div class="grid grid-cols-1 lg:grid-cols-12">
            <!-- Cột thông tin nhanh -->
            <div class="lg:col-span-5 bg-brand-navy text-white p-6 md:p-8 flex flex-col justify-between space-y-5">
              <div class="space-y-3">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-gold">Hỗ trợ nhanh 24/7</p>
                <h2 class="text-xl md:text-2xl font-extrabold leading-snug">Gửi Yêu Cầu & Nhận Báo Giá Xe Trong 5 Phút</h2>
                <p class="text-sm text-blue-100 leading-relaxed">
                  Điền thông tin lịch trình của bạn, đội ngũ <strong>Hoàng Dung Travel</strong> sẽ kiểm tra xe trống và gửi báo giá tốt nhất ngay qua điện thoại hoặc Zalo.
                </p>
              </div>
              <div class="space-y-3 text-sm pt-2 border-t border-white/15">
                <div class="flex items-start gap-2.5">
                  <span class="text-brand-gold font-bold">Địa chỉ:</span>
                  <span>45/1 Trần Đức, Hòa Khánh, Đà Nẵng</span>
                </div>
                <div class="flex items-start gap-2.5">
                  <span class="text-brand-gold font-bold">Hotline / Zalo:</span>
                  <a href="tel:0905312325" class="font-bold hover:text-brand-gold">0905.312.325</a>
                </div>
                <div class="flex items-start gap-2.5">
                  <span class="text-brand-gold font-bold">Website:</span>
                  <span>hoangdungtravel.com</span>
                </div>
              </div>
            </div>

            <!-- Cột Form điền thông tin -->
            <div class="lg:col-span-7 p-5 md:p-8">
              <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                      class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-navy" />
                  </div>
                  <div>
                    <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                    <input id="q-phone" type="tel" required placeholder="Ví dụ: 0905.xxx.xxx"
                      class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-navy" />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Dịch vụ / Dòng xe quan tâm</label>
                    <select id="q-service" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-navy">
                      <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</option>
                      <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái (Peugeot 3008, CX5, CX-3, Sonet)</option>
                      <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái (Sedona, Xpander, Carnival, Sorento)</option>
                      <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7, VF8)</option>
                      <option value="Thuê xe có tài xế">Thuê xe có tài xế (4 - 7 - 16 - 29 chỗ, Limousine)</option>
                      <option value="Đưa đón sân bay / Tuyến du lịch">Đưa đón sân bay / Đi Hội An, Bà Nà, Huế</option>
                      <option value="Thuê xe cưới hỏi / Thuê tháng">Thuê xe cưới hỏi / Sự kiện / Thuê xe theo tháng</option>
                    </select>
                  </div>
                  <div>
                    <label for="q-date" class="block text-xs font-semibold text-gray-700 mb-1">Ngày dự kiến nhận xe</label>
                    <input id="q-date" type="date"
                      class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-navy" />
                  </div>
                </div>

                <div>
                  <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Ghi chú lịch trình / Điểm giao nhận xe</label>
                  <textarea id="q-note" rows="3" placeholder="Ví dụ: Nhận xe tại sân bay Đà Nẵng lúc 9h sáng, đi Hội An - Bà Nà trong 3 ngày..."
                    class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-navy"></textarea>
                </div>

                <div class="flex flex-wrap items-center gap-3">
                  <button type="submit"
                    class="bg-brand-gold hover:bg-brand-goldHover text-white font-bold text-sm px-6 py-3 rounded-lg shadow transition">
                    Gửi Yêu Cầu Báo Giá
                  </button>
                  <a href="https://zalo.me/0905312325" target="_blank" rel="noopener noreferrer"
                    class="bg-brand-light hover:bg-brand-navy hover:text-white text-brand-navy font-semibold text-sm px-5 py-3 rounded-lg transition">
                    Chat Zalo Ngay
                  </a>
                </div>

                <!-- Hộp thông báo sau khi gửi form -->
                <div id="quote-success-box" class="hidden p-3.5 rounded-lg bg-green-50 border border-green-300 text-green-800 text-sm"></div>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== GOOGLE MAP & FANPAGE FACEBOOK NGAY TẠI TRANG CHỦ ==================== -->
    <section id="lien-he" class="py-6 md:py-10 bg-white border-t border-gray-200 scroll-mt-24">
      <div class="hd-container">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title text-[13px] sm:text-[15px] md:text-[17px]">Bản đồ chỉ đường & Fanpage chính thức</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Cột Trái: Google Map 45/1 Trần Đức, Hòa Khánh, Đà Nẵng -->
          <div class="lg:col-span-7 flex flex-col">
            <div class="bg-gray-50 rounded-xl border border-gray-200 overflow-hidden shadow-sm flex-1 flex flex-col">
              <div class="p-3.5 bg-brand-light/70 border-b border-gray-200 flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-brand-navy">
                  <svg class="w-4 h-4 text-brand-gold flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
                  </svg>
                  <span>45/1 Trần Đức, Hòa Khánh, Đà Nẵng</span>
                </div>
                <a href="https://www.google.com/maps/search/?api=1&query=45%2F1+Tr%E1%BA%A7n+%C4%90%E1%BB%A9c,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer"
                  class="text-xs font-semibold text-brand-navy hover:text-brand-gold underline">
                  Mở trên Google Maps
                </a>
              </div>
              <div class="w-full h-[320px] sm:h-[360px] bg-gray-100">
                <iframe
                  title="Bản đồ Hoàng Dung Travel - 45/1 Trần Đức, Hòa Khánh, Đà Nẵng"
                  src="https://maps.google.com/maps?q=45%2F1%20Tr%E1%BA%A7n%20%C4%90%E1%BB%A9c,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade">
                </iframe>
              </div>
            </div>
          </div>

          <!-- Cột Phải: Fanpage Facebook Hoàng Dung Travel hiển thị trực tiếp ngoài trang chủ -->
          <div class="lg:col-span-5 flex flex-col">
            <div class="bg-gray-50 rounded-xl border border-gray-200 overflow-hidden shadow-sm flex-1 flex flex-col">
              <div class="p-3.5 bg-[#1877F2] text-white flex items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                  </svg>
                  <span class="text-xs sm:text-sm font-bold">Fanpage Hoàng Dung Travel</span>
                </div>
                <a href="https://www.facebook.com/profile.php?id=100083841060527" target="_blank" rel="noopener noreferrer"
                  class="text-xs bg-white text-[#1877F2] font-bold px-2.5 py-1 rounded-full hover:bg-blue-50 transition">
                  Theo dõi trang
                </a>
              </div>

              <!-- Khung hiển thị Fanpage trực quan + Plugin Facebook -->
              <div class="p-4 flex-1 flex flex-col justify-between bg-white space-y-4">
                <div class="flex items-center gap-3">
                  <img
                    src="https://drive.google.com/thumbnail?id=1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc&sz=w200"
                    data-fallback="https://lh3.googleusercontent.com/d/1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc=w200"
                    onerror="handleImgError(this, 'HD')"
                    alt="Avatar Fanpage Hoàng Dung Travel"
                    class="w-14 h-14 rounded-full object-contain border-2 border-brand-gold p-1 bg-white flex-shrink-0"
                  />
                  <div class="min-w-0">
                    <a href="https://www.facebook.com/profile.php?id=100083841060527" target="_blank" rel="noopener noreferrer"
                      class="text-sm font-extrabold text-brand-navy hover:underline block truncate">
                      Hoàng Dung Travel - Đà Nẵng
                    </a>
                    <p class="text-xs text-gray-500">Cho thuê xe tự lái • Xe có tài • Tour du lịch</p>
                    <p class="text-xs text-brand-gold font-semibold mt-0.5">Hotline: 0905.312.325</p>
                  </div>
                </div>

                <!-- Nhúng Facebook Page Plugin (Tự thích ứng độ rộng) -->
                <div class="w-full overflow-hidden rounded-lg border border-gray-200 bg-gray-50">
                  <iframe
                    title="Facebook Page Hoàng Dung Travel"
                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100083841060527&tabs=timeline&width=500&height=190&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                    class="w-full h-[190px] border-0 overflow-hidden"
                    scrolling="no"
                    frameborder="0"
                    allowfullscreen="true"
                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                  </iframe>
                </div>

                <div class="flex items-center gap-2">
                  <a href="https://www.facebook.com/profile.php?id=100083841060527" target="_blank" rel="noopener noreferrer"
                    class="flex-1 text-center bg-[#1877F2] hover:bg-[#1465CC] text-white text-xs sm:text-sm font-bold py-2.5 px-4 rounded-lg transition">
                    Truy cập Fanpage Facebook
                  </a>
                  <a href="https://zalo.me/0905312325" target="_blank" rel="noopener noreferrer"
                    class="text-center bg-brand-navy hover:bg-brand-gold text-white text-xs sm:text-sm font-bold py-2.5 px-4 rounded-lg transition">
                    Nhắn Zalo
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-[#072644] text-gray-200 pt-10 pb-20 md:pb-10 mt-0">
    <div class="hd-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
        <!-- Cột 1: Logo & Thông tin liên hệ -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc&sz=w300"
              data-fallback="https://lh3.googleusercontent.com/d/1zoqiJJOjFXM0pd9d6yhDLlDK0YZ8ngOc=w300"
              onerror="handleImgError(this, 'HD')"
              alt="Logo Hoàng Dung Travel"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
            />
            <div>
              <p class="font-extrabold text-white text-sm uppercase">Hoàng Dung Travel</p>
              <p class="text-xs text-brand-gold">hoangdungtravel.com</p>
            </div>
          </div>
          <p class="text-xs text-gray-300 leading-relaxed">
            Đơn vị cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ, Limousine và đưa đón sân bay uy tín hàng đầu tại Đà Nẵng.
          </p>
          <ul class="text-xs space-y-1.5 text-gray-300">
            <li><strong class="text-white">Địa chỉ:</strong> 45/1 Trần Đức, Hòa Khánh, Đà Nẵng</li>
            <li><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0905312325" class="text-brand-gold font-bold hover:underline">0905.312.325</a></li>
            <li><strong class="text-white">Website:</strong> hoangdungtravel.com</li>
          </ul>
        </div>

        <!-- Cột 2: Thuê xe tự lái -->
        <div>
          <h3 class="text-xs font-bold uppercase tracking-wider text-brand-gold mb-3">Thuê xe tự lái</h3>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#sec-4cho" onclick="scrollToCategory('sec-4cho')" class="hover:text-white transition">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#sec-5cho" onclick="scrollToCategory('sec-5cho')" class="hover:text-white transition">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#sec-7cho" onclick="scrollToCategory('sec-7cho')" class="hover:text-white transition">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#sec-xedien" onclick="scrollToCategory('sec-xedien')" class="hover:text-white transition">Thuê xe điện VinFast VF5, VF6, VF7, VF8</a></li>
            <li><a href="#sec-4cho" onclick="scrollToCategory('sec-4cho')" class="hover:text-white transition">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </div>

        <!-- Cột 3: Xe có tài & Tuyến điểm -->
        <div>
          <h3 class="text-xs font-bold uppercase tracking-wider text-brand-gold mb-3">Xe có tài & Tuyến điểm</h3>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="hover:text-white transition">Thuê xe 4 chỗ – 7 chỗ có tài</a></li>
            <li><a href="#sec-cotai" onclick="scrollToCategory('sec-cotai')" class="hover:text-white transition">Thuê xe 16 chỗ – 29 chỗ – Limousine</a></li>
            <li><a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="hover:text-white transition">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="hover:text-white transition">Đi Hội An – Cù Lao Chàm – Bà Nà Hills</a></li>
            <li><a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu')" class="hover:text-white transition">Đi Huế – Lăng Cô • Cưới hỏi • Thuê tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div>
          <h3 class="text-xs font-bold uppercase tracking-wider text-brand-gold mb-3">Chính sách & Hỗ trợ</h3>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#bang-gia" onclick="scrollToCategory('bang-gia')" class="hover:text-white transition">Bảng giá thuê xe Đà Nẵng</a></li>
            <li><a href="#bao-gia" onclick="scrollToCategory('bao-gia')" class="hover:text-white transition">Yêu cầu báo giá trực tuyến</a></li>
            <li><a href="#tin-tuc" onclick="scrollToCategory('tin-tuc')" class="hover:text-white transition">Cẩm nang & thủ tục thuê xe</a></li>
            <li><a href="https://www.facebook.com/profile.php?id=100083841060527" target="_blank" rel="noopener noreferrer" class="hover:text-white transition">Fanpage Hoàng Dung Travel</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 text-center text-xs text-gray-400">
        © 2026 <strong class="text-white">Hoàng Dung Travel</strong> (hoangdungtravel.com) — 45/1 Trần Đức, Hòa Khánh, Đà Nẵng. Hotline: 0905.312.325.
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <div class="fixed right-3 bottom-4 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/profile.php?id=100083841060527" target="_blank" rel="noopener noreferrer"
      aria-label="Fanpage Facebook Hoàng Dung Travel"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465CC] text-white rounded-full shadow-lg p-2.5 md:px-3.5 md:py-2.5 transition">
      <svg class="w-5 h-5 flex-shrink-0" fill="currentColor" viewBox="0 0 24 24">
        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
      </svg>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a href="https://zalo.me/0905312325" target="_blank" rel="noopener noreferrer"
      aria-label="Chat Zalo 0905.312.325"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-2.5 md:px-3.5 md:py-2.5 transition">
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center flex-shrink-0">Zalo</span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Hotline -->
    <a href="tel:0905312325"
      aria-label="Gọi Hotline 0905.312.325"
      class="float-pulse flex items-center gap-2 bg-brand-gold hover:bg-brand-goldHover text-white rounded-full shadow-xl p-3 md:px-4 md:py-2.5 transition border-2 border-white">
      <svg class="w-5 h-5 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
        <path d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z" />
      </svg>
      <span class="hidden md:inline text-xs font-extrabold whitespace-nowrap">0905.312.325</span>
    </a>
  </div>

  <!-- ==================== GIỎ HÀNG TRƯỢT CHUẨN FLATSOME ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[340px] max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
    <div class="p-4 bg-brand-navy text-white flex items-center justify-between">
      <h3 class="font-bold text-sm uppercase">Giỏ đặt xe / Dịch vụ</h3>
      <button type="button" onclick="toggleCartDrawer(false)" class="p-1.5 rounded-lg hover:bg-white/15" aria-label="Đóng giỏ hàng">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span class="text-gray-700">Tạm tính:</span>
        <span id="cart-total-price" class="text-brand-navy text-base">0đ</span>
      </div>
      <button type="button" onclick="proceedToQuoteFromCart()"
        class="w-full bg-brand-gold hover:bg-brand-goldHover text-white font-bold text-sm py-2.5 rounded-lg shadow transition">
        Gửi Yêu Cầu Giữ Xe
      </button>
      <a href="tel:0905312325"
        class="block w-full text-center bg-brand-navy hover:bg-brand-dark text-white font-semibold text-xs py-2.5 rounded-lg transition">
        Gọi xác nhận nhanh: 0905.312.325
      </a>
    </div>
  </aside>

  <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT ==================== -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-4" onclick="closeModalOnBackdrop(event)">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeDetailModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-navy hover:text-white flex items-center justify-center transition">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
      <div id="detail-modal-body" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- THÔNG BÁO NHANH (TOAST MESSAGE) -->
  <div id="toast-msg" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-brand-navy text-white text-xs sm:text-sm font-semibold px-5 py-2.5 rounded-full shadow-xl border border-brand-gold/60"></div>

  <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU, BANNER & TƯƠNG TÁC ==================== -->
  <script>
    /**
     * Hàm chuyển đổi Google Drive File ID sang URL ảnh hiển thị ổn định kèm cơ chế dự phòng
     */
    function driveImgUrl(id) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
    }
    function driveFallbackUrl(id) {
      return `https://lh3.googleusercontent.com/d/${id}=w1000`;
    }

    /**
     * Xử lý fallback ảnh nếu nguồn thứ nhất bị giới hạn tải
     */
    function handleImgError(imgEl, label) {
      if (!imgEl.dataset.triedFallback && imgEl.dataset.fallback) {
        imgEl.dataset.triedFallback = '1';
        imgEl.src = imgEl.dataset.fallback;
      } else {
        imgEl.onerror = null;
        const safeText = encodeURIComponent(label || 'Hoang Dung Travel');
        imgEl.src = `https://placehold.co/600x400/0B3D6B/FFFFFF?text=${safeText}`;
      }
    }

    /**
     * Định dạng tiền tệ VNĐ
     */
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    /**
     * Cơ sở dữ liệu đầy đủ sản phẩm & dịch vụ với ảnh thực tế từ Google Drive
     */
    const PRODUCTS = [
      // --- THUÊ XE 4 CHỖ TỰ LÁI ---
      {
        id: 'vios-2021',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE VIOS 2021 AT',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        oldPrice: 750000,
        price: 650000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động • Tiết kiệm xăng • Giao xe tận nơi Đà Nẵng'
      },
      {
        id: 'cerato-2020',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE KIA CERATO 2020 AT',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        oldPrice: 850000,
        price: 750000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động • Nội thất thể thao rộng rãi • Camera lùi'
      },
      {
        id: 'mazda3-2019',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE MAZDA 3 2019',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        oldPrice: 880000,
        price: 750000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động • Thiết kế trẻ trung sang trọng • Vận hành êm ái'
      },
      {
        id: 'elantra-2020',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE ELANTRA 2020 AT',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        oldPrice: 850000,
        price: 750000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '4 chỗ • Số tự động • Khoang lái rộng • Điều hòa mát sâu'
      },

      // --- THUÊ XE 5 CHỖ TỰ LÁI ---
      {
        id: 'peugeot-3008',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE PEUGEOT 3008 2020',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        oldPrice: 1300000,
        price: 1100000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ gầm cao • Số tự động • Phong cách châu Âu đẳng cấp'
      },
      {
        id: 'cx5-2021',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE CX5 2021',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        oldPrice: 1200000,
        price: 1050000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ SUV • Số tự động • An toàn cao, phù hợp đi đèo Hải Vân & Bà Nà'
      },
      {
        id: 'cx3-2023',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE MAZDA CX-3 2023',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        oldPrice: 950000,
        price: 850000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ CUV đời mới • Số tự động • Linh hoạt phố biển Đà Nẵng'
      },
      {
        id: 'sonet-2023',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE KIA SONET 2023',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        oldPrice: 900000,
        price: 800000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '5 chỗ gầm cao • Số tự động • Xe đời mới cực tiết kiệm nhiên liệu'
      },

      // --- THUÊ XE 7 CHỖ TỰ LÁI ---
      {
        id: 'sedona-2019',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE SEDONA 2019',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        oldPrice: 1450000,
        price: 1250000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ MPV cỡ lớn • Cửa lùa điện • Cốp hành lý cực rộng'
      },
      {
        id: 'xpander-2022',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE XPANDER 2022 AT',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        oldPrice: 980000,
        price: 850000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ gia đình • Số tự động • Tiết kiệm xăng, vận hành bền bỉ'
      },
      {
        id: 'carnival-2022',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE CARNIVAL 2022',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        oldPrice: 2150000,
        price: 1850000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ hạng thương gia • Nội thất VIP cực êm cho chuyến đi dài'
      },
      {
        id: 'sorento-2021',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE KIA SORENTO 2021',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        oldPrice: 1400000,
        price: 1200000,
        unit: '/ngày',
        transmission: 'AT',
        specs: '7 chỗ SUV hiện đại • Số tự động • Đầy đủ công nghệ an toàn'
      },

      // --- THUÊ XE ĐIỆN VINFAST ---
      {
        id: 'vinfast-vf5',
        category: 'xedien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF5',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        oldPrice: 750000,
        price: 650000,
        unit: '/ngày',
        transmission: 'AT',
        specs: 'Xe điện 5 chỗ nhỏ gọn • Vận hành không tiếng ồn • Dễ lái trong phố'
      },
      {
        id: 'vinfast-vf6',
        category: 'xedien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF6',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        oldPrice: 1000000,
        price: 880000,
        unit: '/ngày',
        transmission: 'AT',
        specs: 'SUV điện hạng B • Nội thất hiện đại • Quãng đường di chuyển dài'
      },
      {
        id: 'vinfast-vf7',
        category: 'xedien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF7',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        oldPrice: 1350000,
        price: 1150000,
        unit: '/ngày',
        transmission: 'AT',
        specs: 'SUV điện hạng C thể thao • Công suất mạnh mẽ • Trải nghiệm cao cấp'
      },

      // --- THUÊ XE CÓ TÀI XẾ ---
      {
        id: 'cotai-4cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 4 chỗ có tài',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        oldPrice: 1050000,
        price: 900000,
        unit: '/chuyến',
        transmission: 'Tài xế',
        specs: 'Bao gồm tài xế kinh nghiệm, đón trả tận nơi tại Đà Nẵng & đi tỉnh'
      },
      {
        id: 'cotai-7cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 7 chỗ có tài',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        oldPrice: 1350000,
        price: 1150000,
        unit: '/chuyến',
        transmission: 'Tài xế',
        specs: 'Xe 7 chỗ đời mới, tài xế nhiệt tình rành đường du lịch Miền Trung'
      },
      {
        id: 'cotai-16cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 16 chỗ',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        oldPrice: 1850000,
        price: 1600000,
        unit: '/chuyến',
        transmission: 'Tài xế',
        specs: 'Ford Transit / Solati đời mới • Phù hợp đoàn gia đình, công ty'
      },
      {
        id: 'cotai-29cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 29 chỗ',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        oldPrice: 2900000,
        price: 2500000,
        unit: '/chuyến',
        transmission: 'Tài xế',
        specs: 'Xe 29 chỗ Thaco / Samco rộng rãi • Máy lạnh mát sâu, ghế ngả êm'
      },
      {
        id: 'cotai-limousine',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe Limousine cao cấp',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        oldPrice: 3200000,
        price: 2800000,
        unit: '/chuyến',
        transmission: 'Tài xế',
        specs: 'Ghế massage thương gia, Wifi, màn hình giải trí chuẩn VIP'
      },

      // --- DỊCH VỤ & TUYẾN ĐIỂM ---
      {
        id: 'dv-sanbay',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Đưa đón sân bay Đà Nẵng',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        oldPrice: 300000,
        price: 250000,
        unit: '/lượt',
        transmission: 'Trọn gói',
        specs: 'Đón tận sảnh ga đến sân bay Đà Nẵng về khách sạn trung tâm đúng giờ'
      },
      {
        id: 'dv-hoian',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        oldPrice: 550000,
        price: 450000,
        unit: '/chuyến',
        transmission: 'Trọn gói',
        specs: 'Xe riêng đời mới đưa đón phố cổ Hội An, bến Cửa Đại đi Cù Lao Chàm'
      },
      {
        id: 'dv-bana',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        oldPrice: 650000,
        price: 550000,
        unit: '/chuyến',
        transmission: 'Trọn gói',
        specs: 'Đưa đón khứ hồi Bà Nà Hills, Công viên suối khoáng nóng Núi Thần Tài'
      },
      {
        id: 'dv-hue',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Huế – Lăng Cô',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        oldPrice: 1400000,
        price: 1200000,
        unit: '/chuyến',
        transmission: 'Trọn gói',
        specs: 'Khám phá Đèo Hải Vân, Vịnh Lăng Cô, Đại Nội Huế – Chùa Thiên Mụ'
      },
      {
        id: 'dv-cuoihoi',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        oldPrice: 1800000,
        price: 1500000,
        unit: '/gói',
        transmission: 'Trọn gói',
        specs: 'Xe hoa sang trọng, xe đưa đón họ hàng 4-29 chỗ lịch sự, đúng giờ'
      },
      {
        id: 'dv-theothang',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe theo tháng',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        oldPrice: 15500000,
        price: 13500000,
        unit: '/tháng',
        transmission: 'Hợp đồng',
        specs: 'Hợp đồng thuê xe dài hạn cho cá nhân & doanh nghiệp, bảo dưỡng định kỳ'
      }
    ];

    /**
     * Dữ liệu bài viết tin tức trang chủ
     */
    const ARTICLES = [
      {
        id: 'art-1',
        title: 'Thủ tục thuê xe tự lái Đà Nẵng nhanh gọn chỉ trong 5 phút',
        date: '10/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Cần chuẩn bị giấy tờ gì khi nhận xe tự lái tại sân bay Đà Nẵng? Xem ngay hướng dẫn chi tiết từ Hoàng Dung Travel.',
        content: 'Để thuê xe tự lái tại Hoàng Dung Travel, quý khách chỉ cần CCCD gắn chip còn hiệu lực và Giấy phép lái xe hạng B1/B2 trở lên. Chúng tôi hỗ trợ kiểm tra hồ sơ online trước khi máy bay hạ cánh và bàn giao xe trực tiếp tại sảnh sân bay Đà Nẵng hoặc tại 45/1 Trần Đức, Hòa Khánh.'
      },
      {
        id: 'art-2',
        title: 'Kinh nghiệm chọn xe điện VinFast VF5, VF6, VF7 khi du lịch Đà Nẵng',
        date: '06/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Xe điện VinFast ngày càng được du khách ưa chuộng nhờ vận hành êm ái, không mùi xăng và trạm sạc phủ khắp thành phố.',
        content: 'Hệ thống trạm sạc VinFast tại Đà Nẵng và Hội An rất dày đặc, từ trung tâm thành phố đến các khu resort ven biển. Tùy số lượng thành viên, bạn có thể chọn VF5 nhỏ gọn cho 2–4 người, hoặc VF6/VF7 rộng rãi mạnh mẽ cho gia đình muốn chinh phục bán đảo Sơn Trà và đèo Hải Vân.'
      },
      {
        id: 'art-3',
        title: 'Lịch trình thuê xe Đà Nẵng – Bà Nà Hills – Hội An tiết kiệm nhất',
        date: '02/12/2026',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Gợi ý cách kết hợp tuyến Bà Nà Hills ban ngày và phố cổ Hội An buổi tối giúp tối ưu chi phí thuê xe có tài xế.',
        content: 'Với khoảng cách thuận tiện, bạn nên khởi hành đi Bà Nà Hills lúc 7h30 sáng để tận hưởng khí hậu mát mẻ tại Cầu Vàng, sau đó chiều di chuyển về khách sạn nghỉ ngơi và xuất phát đi Hội An lúc 16h30. Đặt trọn gói xe có tài tại Hoàng Dung Travel giúp bạn chủ động giờ giấc và tiết kiệm đến 20% chi phí.'
      },
      {
        id: 'art-4',
        title: 'Bảng giá thuê xe 16 chỗ, 29 chỗ và Limousine đi Huế – Lăng Cô',
        date: '28/11/2026',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        excerpt: 'Tham khảo dòng xe phù hợp cho đoàn công ty, gia đình đông người khi tham quan cố đô Huế trong ngày từ Đà Nẵng.',
        content: 'Tuyến Đà Nẵng – Lăng Cô – Huế dài khoảng 100km đi qua hầm Hải Vân hoặc đường đèo ngắm cảnh tuyệt đẹp. Hoàng Dung Travel cung cấp đầy đủ xe 7 chỗ, 16 chỗ Ford Transit, 29 chỗ và Limousine VIP với tài xế chuyên tuyến, cam kết không phát sinh chi phí ngoài hợp đồng.'
      }
    ];

    /**
     * Trạng thái giỏ hàng
     */
    let cart = [];

    /**
     * Render thẻ sản phẩm chuẩn Flatsome:
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không mất chữ
     * - Badge % giảm giá ở góc trái bên trên
     * - Giá gốc gạch ngang + giá ưu đãi chuẩn Flatsome
     * - Không thêm nhãn dán dư thừa
     */
    function createProductCardHTML(item) {
      const discountPercent = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
      return `
        <article class="flatsome-card group">
          <div class="relative aspect-[4/3] bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductModal('${item.id}')">
            <span class="flatsome-sale-badge">-${discountPercent}%</span>
            <img
              src="${driveImgUrl(item.driveId)}"
              data-fallback="${driveFallbackUrl(item.driveId)}"
              onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
              alt="${item.name}"
              loading="lazy"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between text-center">
            <div>
              <p class="text-[10.5px] text-gray-400 uppercase tracking-wide mb-0.5 truncate">${item.categoryLabel}</p>
              <h3
                onclick="openProductModal('${item.id}')"
                class="text-[12.5px] sm:text-[13.5px] font-medium text-[#333333] hover:text-brand-navy leading-snug cursor-pointer break-words min-h-[34px] flex items-center justify-center">
                ${item.name}
              </h3>
            </div>
            <div class="mt-2 pt-2 border-t border-gray-100">
              <div class="flex flex-wrap items-baseline justify-center gap-x-1.5 gap-y-0.5">
                <span class="text-[11px] sm:text-[12px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                <span class="text-[13px] sm:text-[14.5px] font-bold text-brand-navy">${formatVND(item.price)}<span class="text-[10.5px] font-normal text-gray-500">${item.unit}</span></span>
              </div>
              <div class="mt-2.5 flex items-center gap-1.5">
                <button type="button" onclick="addToCart('${item.id}')"
                  class="flex-1 bg-brand-navy hover:bg-brand-gold text-white text-[11px] sm:text-xs font-semibold py-1.5 px-2 rounded transition">
                  Đặt xe
                </button>
                <button type="button" onclick="openProductModal('${item.id}')"
                  class="bg-gray-100 hover:bg-brand-light text-brand-navy text-[11px] sm:text-xs font-semibold py-1.5 px-2.5 rounded transition">
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /**
     * Render toàn bộ các nhóm sản phẩm & bài viết vào trang chủ
     */
    function renderAllSections() {
      const mapping = [
        { cat: '4cho', elId: 'grid-4cho' },
        { cat: '5cho', elId: 'grid-5cho' },
        { cat: '7cho', elId: 'grid-7cho' },
        { cat: 'xedien', elId: 'grid-xedien' },
        { cat: 'cotai', elId: 'grid-cotai' },
        { cat: 'dichvu', elId: 'grid-dichvu' },
      ];

      mapping.forEach(({ cat, elId }) => {
        const container = document.getElementById(elId);
        if (!container) return;
        const list = PRODUCTS.filter(p => p.category === cat);
        container.innerHTML = list.map(createProductCardHTML).join('');
      });

      // Render bài viết trang chủ
      const blogGrid = document.getElementById('blog-grid');
      if (blogGrid) {
        blogGrid.innerHTML = ARTICLES.map(art => `
          <article class="flatsome-card cursor-pointer" onclick="openArticleModal('${art.id}')">
            <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
              <img
                src="${driveImgUrl(art.driveId)}"
                data-fallback="${driveFallbackUrl(art.driveId)}"
                onerror="handleImgError(this, 'Tin Tuc')"
                alt="${art.title}"
                loading="lazy"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-3.5 flex flex-col flex-1 justify-between">
              <div>
                <p class="text-[11px] text-brand-gold font-semibold mb-1">${art.date}</p>
                <h3 class="text-[13.5px] font-bold text-brand-navy leading-snug mb-1.5 hover:text-brand-gold transition">${art.title}</h3>
                <p class="text-xs text-gray-600 leading-relaxed">${art.excerpt}</p>
              </div>
              <span class="inline-block mt-3 text-xs font-bold text-brand-navy hover:text-brand-gold">Đọc tiếp →</span>
            </div>
          </article>
        `).join('');
      }
    }

    /**
     * ==================== BANNER TỰ TRƯỢT 3 GIÂY ====================
     */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideTimer = null;

    function updateSlideUI() {
      const track = document.getElementById('banner-track');
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById(`dot-${i}`);
        if (!dot) continue;
        if (i === currentSlide) {
          dot.className = 'w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-brand-gold transition-all';
        } else {
          dot.className = 'w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 hover:bg-white transition-all';
        }
      }
    }

    function changeSlide(step) {
      currentSlide = (currentSlide + step + totalSlides) % totalSlides;
      updateSlideUI();
      restartSlideAutoplay();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlideUI();
      restartSlideAutoplay();
    }

    function restartSlideAutoplay() {
      if (slideTimer) clearInterval(slideTimer);
      // Tự trượt chuẩn 3 giây (3000ms)
      slideTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSlideUI();
      }, 3000);
    }

    // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
    function initBannerTouch() {
      const slider = document.getElementById('hero-slider');
      if (!slider) return;
      let startX = 0;
      slider.addEventListener('touchstart', (e) => {
        startX = e.touches[0].clientX;
      }, { passive: true });
      slider.addEventListener('touchend', (e) => {
        const diff = startX - e.changedTouches[0].clientX;
        if (Math.abs(diff) > 35) {
          changeSlide(diff > 0 ? 1 : -1);
        }
      }, { passive: true });
    }

    /**
     * ==================== TÌM KIẾM & LỌC DANH MỤC ====================
     */
    function handleSearchSubmit(e) {
      e.preventDefault();
      const q = (document.getElementById('search-input').value || '').trim().toLowerCase();
      if (!q) {
        clearSearch();
        return;
      }
      const matched = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.specs.toLowerCase().includes(q)
      );
      showFilteredResults(`Kết quả tìm kiếm cho "${q}" (${matched.length})`, matched);
    }

    function filterByTransmission(type) {
      const matched = PRODUCTS.filter(p => ['4cho', '5cho', '7cho', 'xedien'].includes(p.category));
      showFilteredResults('Thuê xe tự lái số tự động / số sàn', matched);
    }

    function showFilteredResults(title, list) {
      const sec = document.getElementById('search-results-section');
      const titleEl = document.getElementById('search-results-title');
      const grid = document.getElementById('search-results-grid');
      if (!sec || !grid) return;

      titleEl.textContent = title;
      if (list.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-center py-8 text-sm text-gray-500">Không tìm thấy dòng xe phù hợp. Vui lòng gọi Hotline <strong class="text-brand-navy">0905.312.325</strong> để được hỗ trợ ngay!</div>`;
      } else {
        grid.innerHTML = list.map(createProductCardHTML).join('');
      }
      sec.classList.remove('hidden');
      sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function clearSearch() {
      const input = document.getElementById('search-input');
      if (input) input.value = '';
      const sec = document.getElementById('search-results-section');
      if (sec) sec.classList.add('hidden');
    }

    function scrollToCategory(sectionId) {
      clearSearch();
      const target = document.getElementById(sectionId);
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function resetFilterAndScroll(sectionId) {
      scrollToCategory(sectionId);
    }

    /**
     * ==================== ĐIỀU KHIỂN MENU MOBILE ====================
     */
    function toggleMobileDrawer(open) {
      const drawer = document.getElementById('mobile-drawer');
      const overlay = document.getElementById('mobile-drawer-overlay');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function toggleSubmenu(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    function mobileNavClick(sectionId) {
      toggleMobileDrawer(false);
      scrollToCategory(sectionId);
    }

    document.getElementById('mobile-menu-btn').addEventListener('click', () => toggleMobileDrawer(true));

    /**
     * ==================== GIỎ HÀNG ĐẶT XE FLATSOME ====================
     */
    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cart-drawer');
      const overlay = document.getElementById('cart-overlay');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function addToCart(productId) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ đặt xe`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(c => c.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(c => c.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cart-count-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      badge.textContent = totalCount;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-gray-500 text-sm space-y-2">
            <p>Giỏ đặt xe của bạn đang trống.</p>
            <p class="text-xs">Hãy chọn dòng xe hoặc tuyến điểm muốn thuê để ước tính chi phí nhanh.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 p-2.5 bg-gray-50 rounded-lg border border-gray-200">
          <img
            src="${driveImgUrl(item.driveId)}"
            data-fallback="${driveFallbackUrl(item.driveId)}"
            onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
            alt="${item.name}"
            class="w-16 h-12 object-cover rounded flex-shrink-0"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-bold text-brand-navy truncate">${item.name}</p>
            <p class="text-xs text-brand-gold font-semibold">${formatVND(item.price)}${item.unit}</p>
            <div class="flex items-center gap-2 mt-1">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-5 h-5 rounded bg-gray-200 hover:bg-gray-300 text-xs font-bold">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-5 h-5 rounded bg-gray-200 hover:bg-gray-300 text-xs font-bold">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function proceedToQuoteFromCart() {
      toggleCartDrawer(false);
      if (cart.length > 0) {
        const noteEl = document.getElementById('q-note');
        const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
        if (noteEl) {
          noteEl.value = `Tôi muốn nhận báo giá giữ xe: ${summary}.`;
        }
      }
      scrollToCategory('bao-gia');
    }

    /**
     * ==================== MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT ====================
     */
    function openProductModal(productId) {
      const p = PRODUCTS.find(x => x.id === productId);
      if (!p) return;
      const discountPercent = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
      const body = document.getElementById('detail-modal-body');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-lg overflow-hidden border border-gray-200 aspect-[4/3] bg-gray-100">
            <span class="flatsome-sale-badge">-${discountPercent}%</span>
            <img
              src="${driveImgUrl(p.driveId)}"
              data-fallback="${driveFallbackUrl(p.driveId)}"
              onerror="handleImgError(this, '${p.name.replace(/'/g, '')}')"
              alt="${p.name}"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="space-y-3">
            <p class="text-xs font-semibold uppercase text-brand-gold">${p.categoryLabel}</p>
            <h3 class="text-lg font-extrabold text-brand-navy leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
              <span class="text-xl font-extrabold text-brand-navy">${formatVND(p.price)}<span class="text-xs font-normal text-gray-500">${p.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.specs}</p>
            <ul class="text-xs text-gray-600 space-y-1 bg-brand-light/50 p-3 rounded-lg">
              <li>• Giao nhận xe tận nơi sân bay & trung tâm Đà Nẵng</li>
              <li>• Xe sạch sẽ, bảo hiểm đầy đủ, hỗ trợ 24/7</li>
              <li>• Địa chỉ nhận xe: 45/1 Trần Đức, Hòa Khánh, Đà Nẵng</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();"
                class="flex-1 bg-brand-gold hover:bg-brand-goldHover text-white font-bold text-xs sm:text-sm py-2.5 px-4 rounded-lg transition">
                Thêm vào giỏ đặt xe
              </button>
              <a href="tel:0905312325"
                class="bg-brand-navy hover:bg-brand-dark text-white font-bold text-xs sm:text-sm py-2.5 px-4 rounded-lg transition">
                Gọi 0905.312.325
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openArticleModal(articleId) {
      const a = ARTICLES.find(x => x.id === articleId);
      if (!a) return;
      const body = document.getElementById('detail-modal-body');
      body.innerHTML = `
        <div class="space-y-4">
          <p class="text-xs font-semibold text-brand-gold">Tin tức Hoàng Dung Travel • ${a.date}</p>
          <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy leading-snug">${a.title}</h3>
          <div class="rounded-lg overflow-hidden aspect-[16/9] bg-gray-100">
            <img
              src="${driveImgUrl(a.driveId)}"
              data-fallback="${driveFallbackUrl(a.driveId)}"
              onerror="handleImgError(this, 'Tin Tuc')"
              alt="${a.title}"
              class="w-full h-full object-cover"
            />
          </div>
          <p class="text-sm text-gray-700 leading-relaxed">${a.content}</p>
          <div class="p-3.5 rounded-lg bg-brand-light text-xs text-brand-navy flex flex-wrap items-center justify-between gap-2">
            <span>Cần tư vấn đặt xe nhanh? Liên hệ <strong>0905.312.325</strong></span>
            <button type="button" onclick="closeDetailModal(); scrollToCategory('bao-gia');" class="bg-brand-gold text-white font-bold px-3.5 py-1.5 rounded-full">Nhận báo giá</button>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function closeModalOnBackdrop(e) {
      if (e.target.id === 'detail-modal') {
        closeDetailModal();
      }
    }

    /**
     * ==================== XỬ LÝ FORM YÊU CẦU & BÁO GIÁ ====================
     */
    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const service = document.getElementById('q-service').value;
      const dateVal = document.getElementById('q-date').value || 'Chưa chọn ngày';

      const box = document.getElementById('quote-success-box');
      box.innerHTML = `Cảm ơn <strong>${name}</strong>! Yêu cầu báo giá <strong>${service}</strong> (Ngày: ${dateVal}) đã được ghi nhận. Hoàng Dung Travel sẽ gọi/nhắn Zalo vào số <strong>${phone}</strong> trong ít phút tới.`;
      box.classList.remove('hidden');

      showToast('Đã gửi yêu cầu báo giá thành công!');
      document.getElementById('quote-form').reset();
    }

    /**
     * Thông báo Toast thay thế hoàn toàn alert()
     */
    let toastTimer = null;
    function showToast(message) {
      const toast = document.getElementById('toast-msg');
      if (!toast) return;
      toast.textContent = message;
      toast.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2800);
    }

    /**
     * Khởi tạo toàn bộ trang khi tải xong
     */
    window.addEventListener('DOMContentLoaded', () => {
      try {
        renderAllSections();
        renderCart();
        updateSlideUI();
        restartSlideAutoplay();
        initBannerTouch();
      } catch (err) {
        console.error('Lỗi khởi tạo giao diện:', err);
      }
    });
  </script>
</body>
</html>
