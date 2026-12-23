<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH TM - DV &amp; QUẢNG CÁO THANH THÀNH THỊNH | Bảng Hiệu Đà Nẵng</title>
  <meta name="description" content="CÔNG TY TNHH TM - DV & QUẢNG CÁO THANH THÀNH THỊNH - Chuyên thiết kế, thi công bảng hiệu quảng cáo, chữ nổi Mica, Inox, hộp đèn LED, mặt dựng Alu tại 150 Mẹ Suốt, Phường Hòa Khánh, TP Đà Nẵng. Hotline: 0906.558.169." />

  <!-- Meta Open Graph & Twitter Thumbnail sử dụng chính Logo công ty khi chia sẻ link -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://thanhthanhthinh.com/" />
  <meta property="og:site_name" content="Thanh Thành Thịnh - Quảng Cáo Đà Nẵng" />
  <meta property="og:title" content="CÔNG TY TNHH TM - DV & QUẢNG CÁO THANH THÀNH THỊNH" />
  <meta property="og:description" content="Thiết kế & thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu chuyên nghiệp tại Đà Nẵng. Hotline: 0906.558.169." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp=w1000" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp=w1000" />
  <meta property="og:image:alt" content="Logo Công ty TNHH TM - DV & Quảng Cáo Thanh Thành Thịnh" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp=w1000" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp=w256" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS -->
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
              primary: '#0B3B8C',     /* Xanh Navy đậm theo nhận diện thương hiệu quảng cáo */
              dark: '#072761',        /* Xanh đậm nhấn mạnh */
              accent: '#D91E2A',      /* Đỏ nổi bật chuẩn bảng hiệu & Flatsome sale badge */
              gold: '#F59E0B',        /* Vàng ánh kim nổi bật */
              light: '#F4F7FB',       /* Nền sáng tinh gọn */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Thiết lập chuẩn chống tràn ngang và lệch khung trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #222222;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình, căn giữa tuyệt đối */
    .ttt-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 1024px) {
      .ttt-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Banner chuẩn tỷ lệ 1920x1000 trên máy tính và 300x250 trên điện thoại */
    .hero-slider-box {
      position: relative;
      width: 100%;
      overflow: hidden;
      background: #072761;
      aspect-ratio: 300 / 250;
    }
    @media (min-width: 768px) {
      .hero-slider-box {
        aspect-ratio: 1920 / 1000;
        max-height: 780px;
      }
    }

    /* Vùng an toàn cho chữ trong banner luôn cách xa 4 viền, không bị thiếu chữ */
    .banner-safe-area {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 22px 26px;
    }
    @media (min-width: 640px) {
      .banner-safe-area {
        padding: 36px 56px;
      }
    }
    @media (min-width: 1024px) {
      .banner-safe-area {
        padding: 56px 96px;
      }
    }

    /* Tiêu đề mục phong cách Flatsome Section Title */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e5e7eb;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 10px;
    }
    .flatsome-section-title h2 {
      position: relative;
      font-weight: 700;
      text-transform: uppercase;
      color: #0B3B8C;
      margin: 0;
      padding-bottom: 0;
      letter-spacing: 0.01em;
    }
    .flatsome-section-title h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #D91E2A;
    }

    /* Dropdown Menu Flatsome mượt mà trên Desktop */
    .nav-dropdown {
      position: relative;
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      pointer-events: none;
    }
    .nav-dropdown:hover .nav-dropdown-menu,
    .nav-dropdown:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      pointer-events: auto;
    }

    /* Thẻ sản phẩm Flatsome tinh gọn */
    .flatsome-product-card {
      background: #ffffff;
      border: 1px solid #eceef2;
      border-radius: 10px;
      overflow: hidden;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }
    .flatsome-product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(11, 59, 140, 0.1);
      border-color: #cbd5e1;
    }
    .flatsome-product-img {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      background: #f8fafc;
      overflow: hidden;
    }
    .flatsome-product-img img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
    }
    .flatsome-product-card:hover .flatsome-product-img img {
      transform: scale(1.05);
    }

    /* Nút giảm giá tròn góc trái trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: #D91E2A;
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(217, 30, 42, 0.35);
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.7; }
      100% { transform: scale(1.45); opacity: 0; }
    }
    .hotline-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background: #D91E2A;
      z-index: -1;
      animation: pulseRing 1.8s infinite;
    }

    /* Tùy chỉnh thanh cuộn danh mục ngang trên tablet nhỏ */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-gray-800 antialiased">

  <!-- ==================== HEADER FLATSOME (2 HÀNG: LOGO-TÌM KIẾM-GIỎ HÀNG Ở TRÊN, DANH MỤC Ở DƯỚI) ==================== -->
  <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
    <div class="ttt-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobile-menu-open"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-primary hover:bg-brand-light shrink-0"
        >
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo công ty chỉnh gọn nhỏ -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 max-w-[55%] sm:max-w-none">
          <img
            src="https://lh3.googleusercontent.com/d/1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp=w400"
            alt="Logo Thanh Thành Thịnh"
            class="h-9 sm:h-11 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded"
            onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp&sz=w400';}else{this.src='https://placehold.co/160x60/0B3B8C/ffffff?text=TTT+ADS';}"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight uppercase">THANH THÀNH THỊNH</span>
            <span class="text-[10px] md:text-[11px] font-medium text-gray-500">TM - DV &amp; Quảng Cáo Đà Nẵng</span>
          </div>
        </a>

        <!-- Ô tìm kiếm ở hàng trên -->
        <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-4" onsubmit="handleSearchSubmit(event)">
          <div class="relative flex items-center">
            <input
              id="header-search-input"
              type="text"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
              class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-dark transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng chuẩn Flatsome -->
        <button
          type="button"
          onclick="toggleCartDrawer(true)"
          class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 py-2 rounded-full border border-gray-200 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary transition shrink-0"
          aria-label="Giỏ hàng báo giá"
        >
          <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
          <i class="fa-solid fa-cart-shopping text-sm"></i>
          <span
            id="cart-count-badge"
            class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold bg-brand-accent text-white rounded-full"
          >0</span>
        </button>
      </div>
    </div>

    <!-- Hàng dưới: Danh mục chính 1 hàng liền mạch trên máy tính, chữ nhỏ gọn không xuống dòng -->
    <nav class="hidden lg:block bg-brand-primary text-white border-t border-brand-dark/20">
      <div class="ttt-container">
        <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 transition">
              TRANG CHỦ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
          <li class="nav-dropdown shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full w-[760px] bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-200 p-4 grid grid-cols-3 gap-4 z-50">
              <div>
                <a href="#cat-chu-noi" class="block text-xs font-bold text-brand-primary uppercase border-b border-gray-100 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu chữ nổi</a>
                <ul class="space-y-1.5 text-xs text-gray-600">
                  <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                  <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Inox (vàng gương, trắng xước, đồng)</a></li>
                  <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                  <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Alu</a></li>
                </ul>
              </div>
              <div>
                <a href="#cat-hop-den" class="block text-xs font-bold text-brand-primary uppercase border-b border-gray-100 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu hộp đèn</a>
                <ul class="space-y-1.5 text-xs text-gray-600">
                  <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                  <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn Mica hút nổi</a></li>
                  <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                  <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn LED vẫy</a></li>
                </ul>
                <a href="#cat-den-led" class="block text-xs font-bold text-brand-primary uppercase border-b border-gray-100 pb-1.5 mt-3 mb-2 hover:text-brand-accent">Đèn LED &amp; Điện tử</a>
                <ul class="space-y-1.5 text-xs text-gray-600">
                  <li><a href="#cat-den-led" class="hover:text-brand-primary block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                  <li><a href="#cat-den-led" class="hover:text-brand-primary block">Đèn LED Neon Sign nghệ thuật</a></li>
                  <li><a href="#cat-den-led" class="hover:text-brand-primary block">Màn hình LED quảng cáo</a></li>
                </ul>
              </div>
              <div>
                <a href="#cat-mat-dung" class="block text-xs font-bold text-brand-primary uppercase border-b border-gray-100 pb-1.5 mb-2 hover:text-brand-accent">Mặt dựng &amp; Nội ngoại thất</a>
                <ul class="space-y-1.5 text-xs text-gray-600">
                  <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Ốp mặt dựng Alu (Aluminium)</a></li>
                  <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                  <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Tranh dán tường, decal kính</a></li>
                </ul>
                <a href="#cat-nganh-nghe" class="block text-xs font-bold text-brand-primary uppercase border-b border-gray-100 pb-1.5 mt-3 mb-2 hover:text-brand-accent">Dịch vụ theo ngành nghề</a>
                <ul class="space-y-1.5 text-xs text-gray-600">
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Spa / Thẩm mỹ viện</a></li>
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Quán Cafe / Trà sữa / Nhà hàng</a></li>
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Shop thời trang / Showroom</a></li>
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Công ty / Văn phòng / Nhà xưởng</a></li>
                </ul>
              </div>
            </div>
          </li>

          <!-- Dropdown Dự án đã làm -->
          <li class="nav-dropdown shrink-0">
            <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 transition">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-200 py-2 z-50">
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 transition">
              BẢNG GIÁ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 transition">
              TIN TỨC
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-white/10 transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh truy cập nhanh danh mục nhỏ gọn trên điện thoại -->
    <div class="lg:hidden bg-brand-primary text-white border-t border-brand-dark/20">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1.5">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full bg-white/15">Trang chủ</a>
        <a href="#cat-chu-noi" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Chữ nổi</a>
        <a href="#cat-hop-den" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Hộp đèn</a>
        <a href="#cat-den-led" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Đèn LED</a>
        <a href="#cat-mat-dung" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Mặt dựng Alu</a>
        <a href="#cat-nganh-nghe" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Ngành nghề</a>
        <a href="#du-an" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Dự án</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-full hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MENU TRƯỢT TRÊN ĐIỆN THOẠI ==================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleMobileMenu(false)"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[285px] max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
      <span class="text-xs font-bold uppercase tracking-wide">Danh Mục Sản Phẩm</span>
      <button type="button" onclick="toggleMobileMenu(false)" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/15" aria-label="Đóng menu">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
      <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary">TRANG CHỦ</a>
      <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary">GIỚI THIỆU</a>

      <div class="border-t border-gray-100 pt-2 mt-1">
        <p class="px-3 py-1 text-[11px] font-bold uppercase text-brand-accent">Dịch Vụ / Loại Bảng Hiệu</p>
        <a href="#cat-chu-noi" onclick="toggleMobileMenu(false)" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light rounded-lg">• Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a>
        <a href="#cat-hop-den" onclick="toggleMobileMenu(false)" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light rounded-lg">• Bảng hiệu hộp đèn (Hiflex, Hút nổi, LED vẫy)</a>
        <a href="#cat-den-led" onclick="toggleMobileMenu(false)" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light rounded-lg">• Bảng hiệu đèn LED &amp; Điện tử</a>
        <a href="#cat-mat-dung" onclick="toggleMobileMenu(false)" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light rounded-lg">• Mặt dựng Alu &amp; Trang trí nội ngoại thất</a>
        <a href="#cat-nganh-nghe" onclick="toggleMobileMenu(false)" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light rounded-lg">• Dịch vụ theo ngành nghề</a>
      </div>

      <div class="border-t border-gray-100 pt-2 mt-1">
        <a href="#du-an" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary">DỰ ÁN ĐÃ LÀM</a>
        <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary">BẢNG GIÁ</a>
        <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary">TIN TỨC</a>
        <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-brand-light hover:text-brand-primary">LIÊN HỆ</a>
      </div>
    </div>
    <div class="p-3 bg-brand-light border-t border-gray-200 text-xs text-gray-600">
      <p class="font-bold text-brand-primary">THANH THÀNH THỊNH</p>
      <p class="mt-0.5">150 Mẹ Suốt, P. Hòa Khánh, TP Đà Nẵng</p>
      <p class="mt-0.5 font-semibold text-brand-accent">Hotline: 0906.558.169</p>
    </div>
  </aside>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- ==================== 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 DESKTOP / 300x250 MOBILE) ==================== -->
    <section class="w-full pt-2 sm:pt-3 pb-4">
      <div class="ttt-container">
        <div id="hero-slider" class="hero-slider-box rounded-xl shadow-md">
          <!-- Slide Track -->
          <div id="hero-slides-track" class="flex w-full h-full transition-transform duration-700 ease-out">

            <!-- BANNER 1: Thiết kế chuyên nghiệp, chữ nổi bật và cách xa 4 viền -->
            <div class="w-full h-full shrink-0 relative overflow-hidden bg-gradient-to-br from-[#061C47] via-[#0B3B8C] to-[#124CB0]">
              <!-- Ảnh nền mờ nghệ thuật trong khung banner -->
              <img
                src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1400"
                alt="Thi công bảng hiệu chữ nổi Thanh Thành Thịnh"
                class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-luminosity"
                onerror="this.style.display='none'"
              />
              <!-- Lớp phủ ánh sáng tăng độ tương phản chữ -->
              <div class="absolute inset-0 bg-gradient-to-r from-[#051638]/95 via-[#082B6B]/85 to-[#0B3B8C]/75"></div>

              <!-- Vùng nội dung an toàn cách xa viền banner trên cả điện thoại và máy tính -->
              <div class="banner-safe-area">
                <div class="w-full max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                  <div class="md:col-span-7 text-center md:text-left">
                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3">
                      QUẢNG CÁO THANH THÀNH THỊNH • ĐÀ NẴNG
                    </p>
                    <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow">
                      THI CÔNG BẢNG HIỆU <span class="text-brand-gold">CHỮ NỔI &amp; MẶT DỰNG ALU</span> CHUYÊN NGHIỆP
                    </h1>
                    <p class="text-[11px] sm:text-sm md:text-base text-blue-100 mt-2 sm:mt-4 leading-relaxed max-w-xl mx-auto md:mx-0">
                      Trực tiếp gia công chữ nổi Mica, Inox 304, Tôn sơn tĩnh điện, ốp Alu thẩm mỹ cao – Giá tận xưởng, bảo hành chu đáo.
                    </p>
                    <div class="mt-3 sm:mt-6 flex items-center justify-center md:justify-start gap-2.5 sm:gap-3 flex-wrap">
                      <a href="#bao-gia-form" class="px-4 sm:px-6 py-2 sm:py-3 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-[11px] sm:text-sm font-bold uppercase tracking-wide shadow-lg transition">
                        Nhận Báo Giá Ngay
                      </a>
                      <a href="#dich-vu" class="px-4 sm:px-6 py-2 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm font-semibold uppercase tracking-wide transition">
                        Xem Sản Phẩm
                      </a>
                    </div>
                  </div>
                  <!-- Ảnh minh họa khung gọn nằm hoàn toàn bên trong banner (chỉ hiện trên màn hình vừa & máy tính để mobile đủ không gian cho chữ) -->
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-sm rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 p-1.5">
                      <img
                        src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w800"
                        alt="Chữ nổi Inox vàng đồng 304"
                        class="w-full aspect-[4/3] object-cover rounded-lg"
                        onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w800';}else{this.src='https://placehold.co/600x450/0B3B8C/ffffff?text=Bang+Hieu+Chu+Noi';}"
                      />
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2: Giải pháp Hộp đèn, LED Ma trận & Neon Sign -->
            <div class="w-full h-full shrink-0 relative overflow-hidden bg-gradient-to-br from-[#2A0810] via-[#7A1220] to-[#0B3B8C]">
              <img
                src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w1400"
                alt="Thi công đèn Neon Sign LED và Hộp đèn"
                class="absolute inset-0 w-full h-full object-cover opacity-25"
                onerror="this.style.display='none'"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#1A0812]/92 via-[#540D1B]/85 to-[#0B3B8C]/80"></div>

              <div class="banner-safe-area">
                <div class="w-full max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                  <div class="md:col-span-7 text-center md:text-left">
                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-3">
                      SÁNG ĐẸP THU HÚT NGÀY ĐÊM • HOTLINE 0906.558.169
                    </p>
                    <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow">
                      HỘP ĐÈN MICA HÚT NỔI, <span class="text-brand-gold">LED MA TRẬN &amp; NEON SIGN</span>
                    </h2>
                    <p class="text-[11px] sm:text-sm md:text-base text-gray-100 mt-2 sm:mt-4 leading-relaxed max-w-xl mx-auto md:mx-0">
                      Giải pháp quảng cáo nổi bật cho Spa, Quán Cafe, Shop Thời Trang &amp; Văn Phòng – Khảo sát, tư vấn thiết kế miễn phí tại Đà Nẵng.
                    </p>
                    <div class="mt-3 sm:mt-6 flex items-center justify-center md:justify-start gap-2.5 sm:gap-3 flex-wrap">
                      <a href="#du-an" class="px-4 sm:px-6 py-2 sm:py-3 rounded-lg bg-brand-gold hover:bg-amber-600 text-gray-950 text-[11px] sm:text-sm font-bold uppercase tracking-wide shadow-lg transition">
                        Xem Dự Án Thực Tế
                      </a>
                      <a href="#bang-gia" class="px-4 sm:px-6 py-2 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm font-semibold uppercase tracking-wide transition">
                        Xem Bảng Giá
                      </a>
                    </div>
                  </div>
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-sm rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 p-1.5">
                      <img
                        src="https://lh3.googleusercontent.com/d/1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk=w800"
                        alt="Hộp đèn hút nổi mica chữ nhật"
                        class="w-full aspect-[4/3] object-cover rounded-lg"
                        onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk&sz=w800';}else{this.src='https://placehold.co/600x450/7A1220/ffffff?text=Hop+Den+Quang+Cao';}"
                      />
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển trái / phải gọn gàng sát viền ngoài vùng chữ -->
          <button
            type="button"
            onclick="prevSlide()"
            aria-label="Banner trước"
            class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition z-10"
          >
            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
          </button>
          <button
            type="button"
            onclick="nextSlide()"
            aria-label="Banner kế tiếp"
            class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition z-10"
          >
            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
          </button>

          <!-- Chấm chỉ báo Slide -->
          <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
            <button type="button" onclick="goToSlide(0)" id="slider-dot-0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-brand-gold transition-all"></button>
            <button type="button" onclick="goToSlide(1)" id="slider-dot-1" aria-label="Slide 2" class="w-2.5 h-2 rounded-full bg-white/60 transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- Thanh kết quả tìm kiếm (chỉ hiển thị khi người dùng tìm kiếm) -->
    <section id="search-results-section" class="hidden py-4 bg-brand-light border-y border-gray-200">
      <div class="ttt-container">
        <div class="flex items-center justify-between mb-3">
          <h2 id="search-results-heading" class="text-sm sm:text-base font-bold text-brand-primary uppercase">Kết quả tìm kiếm</h2>
          <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-accent hover:underline">
            <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
          </button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== GIỚI THIỆU NGẮN CHUẨN FLATSOME ==================== -->
    <section id="gioi-thieu" class="py-6 sm:py-8 bg-white">
      <div class="ttt-container">
        <div class="bg-brand-light border border-gray-200 rounded-xl p-4 sm:p-6 lg:p-8 grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
          <div class="lg:col-span-8">
            <p class="text-[11px] font-bold uppercase tracking-wider text-brand-accent mb-1">Về chúng tôi</p>
            <h2 class="text-base sm:text-xl font-extrabold text-brand-primary uppercase leading-snug">
              CÔNG TY TNHH TM - DV &amp; QUẢNG CÁO THANH THÀNH THỊNH
            </h2>
            <p class="text-xs sm:text-sm text-gray-600 mt-2.5 leading-relaxed">
              Hoạt động lâu năm trong lĩnh vực thiết kế, gia công và thi công quảng cáo tại Đà Nẵng (MST: 0401513552), <strong>Thanh Thành Thịnh</strong> trực tiếp sản xuất bảng hiệu chữ nổi Mica, Inox 304, Tôn sơn tĩnh điện, hộp đèn hút nổi, LED ma trận, Neon Sign và ốp mặt dựng Alu. Cam kết đúng tiến độ, vật tư chính hãng, giá cạnh tranh trực tiếp tại xưởng.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 mt-4">
              <div class="bg-white rounded-lg p-2.5 border border-gray-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-primary">14+</p>
                <p class="text-[11px] text-gray-600">Năm kinh nghiệm</p>
              </div>
              <div class="bg-white rounded-lg p-2.5 border border-gray-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-primary">1.500+</p>
                <p class="text-[11px] text-gray-600">Công trình bàn giao</p>
              </div>
              <div class="bg-white rounded-lg p-2.5 border border-gray-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-accent">100%</p>
                <p class="text-[11px] text-gray-600">Sản xuất tại xưởng</p>
              </div>
              <div class="bg-white rounded-lg p-2.5 border border-gray-200 text-center">
                <p class="text-base sm:text-lg font-extrabold text-brand-primary">24 Tháng</p>
                <p class="text-[11px] text-gray-600">Bảo hành tận nơi</p>
              </div>
            </div>
          </div>
          <div class="lg:col-span-4 flex flex-col gap-2.5 bg-white p-4 rounded-xl border border-gray-200">
            <div class="flex items-start gap-2.5 text-xs sm:text-sm">
              <i class="fa-solid fa-location-dot text-brand-accent mt-0.5"></i>
              <div>
                <span class="font-bold text-gray-800 block">Địa chỉ xưởng &amp; văn phòng:</span>
                <span class="text-gray-600">150 Mẹ Suốt, Phường Hòa Khánh, TP Đà Nẵng</span>
              </div>
            </div>
            <div class="flex items-start gap-2.5 text-xs sm:text-sm">
              <i class="fa-solid fa-phone-volume text-brand-primary mt-0.5"></i>
              <div>
                <span class="font-bold text-gray-800 block">Hotline / Zalo tư vấn:</span>
                <a href="tel:0906558169" class="text-brand-accent font-bold">0906.558.169</a>
              </div>
            </div>
            <div class="flex items-start gap-2.5 text-xs sm:text-sm">
              <i class="fa-solid fa-globe text-brand-primary mt-0.5"></i>
              <div>
                <span class="font-bold text-gray-800 block">Website chính thức:</span>
                <span class="text-gray-600">thanhthanhthinh.com</span>
              </div>
            </div>
            <a href="#bao-gia-form" class="mt-1 w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase text-center transition">
              Đăng Ký Khảo Sát Miễn Phí
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC DỊCH VỤ / LOẠI BẢNG HIỆU (CHIA TỪNG NHÓM CHUẨN FLATSOME) ==================== -->
    <div id="dich-vu">
      <!-- 1. Bảng hiệu chữ nổi -->
      <section id="cat-chu-noi" class="py-5 sm:py-7 bg-white">
        <div class="ttt-container">
          <div class="flatsome-section-title">
            <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu chữ nổi</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-brand-primary whitespace-nowrap">
              Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 2. Bảng hiệu hộp đèn -->
      <section id="cat-hop-den" class="py-5 sm:py-7 bg-brand-light">
        <div class="ttt-container">
          <div class="flatsome-section-title">
            <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu hộp đèn</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-brand-primary whitespace-nowrap">
              Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 3. Bảng hiệu đèn LED & Điện tử -->
      <section id="cat-den-led" class="py-5 sm:py-7 bg-white">
        <div class="ttt-container">
          <div class="flatsome-section-title">
            <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu đèn LED &amp; Điện tử</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-brand-primary whitespace-nowrap">
              Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-den-led" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 4. Mặt dựng & Trang trí nội ngoại thất -->
      <section id="cat-mat-dung" class="py-5 sm:py-7 bg-brand-light">
        <div class="ttt-container">
          <div class="flatsome-section-title">
            <h2 class="text-xs sm:text-sm md:text-base">Mặt dựng &amp; Trang trí nội ngoại thất</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-brand-primary whitespace-nowrap">
              Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- 5. Dịch vụ theo ngành nghề -->
      <section id="cat-nganh-nghe" class="py-5 sm:py-7 bg-white">
        <div class="ttt-container">
          <div class="flatsome-section-title">
            <h2 class="text-xs sm:text-sm md:text-base">Dịch vụ theo ngành nghề</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-brand-primary whitespace-nowrap">
              Tư vấn báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>
    </div>

    <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
    <section id="du-an" class="py-6 sm:py-8 bg-brand-light border-t border-gray-200">
      <div class="ttt-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base">Dự án đã làm</h2>
          <span class="text-[11px] sm:text-xs text-gray-500 font-medium">Công trình tiêu biểu</span>
        </div>
        <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
    <section id="bang-gia" class="py-6 sm:py-8 bg-white">
      <div class="ttt-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base">Bảng giá thi công tham khảo</h2>
          <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline">Nhận báo giá chi tiết</a>
        </div>
        <div class="overflow-x-auto rounded-xl border border-gray-200 shadow-sm">
          <table class="w-full text-left border-collapse min-w-[560px]">
            <thead>
              <tr class="bg-brand-primary text-white text-xs uppercase">
                <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                <th class="py-3 px-4 font-semibold">Quy cách / Vật liệu tiêu chuẩn</th>
                <th class="py-3 px-4 font-semibold text-right">Đơn giá ưu đãi</th>
                <th class="py-3 px-4 font-semibold text-center">Bảo hành</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200 text-xs sm:text-sm">
              <tr class="hover:bg-brand-light/70">
                <td class="py-3 px-4 font-semibold text-gray-800">Chữ nổi Mica Đài Loan (có LED)</td>
                <td class="py-3 px-4 text-gray-600">Mica 2-3mm, uốn chân nổi, LED module Hàn Quốc</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent">1.150.000₫ / m²</td>
                <td class="py-3 px-4 text-center text-gray-600">24 tháng</td>
              </tr>
              <tr class="hover:bg-brand-light/70">
                <td class="py-3 px-4 font-semibold text-gray-800">Chữ nổi Inox 304 vàng gương / đồng</td>
                <td class="py-3 px-4 text-gray-600">Inox 304 không gỉ, cắt laser chuẩn nét, sáng chân LED</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent">2.650.000₫ / m²</td>
                <td class="py-3 px-4 text-center text-gray-600">36 tháng</td>
              </tr>
              <tr class="hover:bg-brand-light/70">
                <td class="py-3 px-4 font-semibold text-gray-800">Ốp mặt dựng Alu ngoài trời</td>
                <td class="py-3 px-4 text-gray-600">Alu Alcorest / Triều Chen 3mm, khung sắt hộp mạ kẽm</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent">580.000₫ / m²</td>
                <td class="py-3 px-4 text-center text-gray-600">24 tháng</td>
              </tr>
              <tr class="hover:bg-brand-light/70">
                <td class="py-3 px-4 font-semibold text-gray-800">Hộp đèn hút nổi Mica 40x60cm</td>
                <td class="py-3 px-4 text-gray-600">Khung nhôm định hình, in UV 2 mặt, LED siêu sáng</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent">890.000₫ / bộ</td>
                <td class="py-3 px-4 text-center text-gray-600">12 tháng</td>
              </tr>
              <tr class="hover:bg-brand-light/70">
                <td class="py-3 px-4 font-semibold text-gray-800">Hộp đèn in bạt Hiflex / bạt 3M</td>
                <td class="py-3 px-4 text-gray-600">Bạt xuyên sáng chất lượng cao, khung sắt, đèn LED thanh</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent">480.000₫ / m²</td>
                <td class="py-3 px-4 text-center text-gray-600">12 tháng</td>
              </tr>
              <tr class="hover:bg-brand-light/70">
                <td class="py-3 px-4 font-semibold text-gray-800">Bảng LED ma trận / Neon Sign</td>
                <td class="py-3 px-4 text-gray-600">LED P10 ngoài trời chống nước / Neon Flex uốn theo mẫu</td>
                <td class="py-3 px-4 text-right font-bold text-brand-accent">Từ 950.000₫ / m²</td>
                <td class="py-3 px-4 text-center text-gray-600">12-24 tháng</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-[11px] sm:text-xs text-gray-500 mt-2 italic">
          * Lưu ý: Đơn giá mang tính tham khảo và có thể tối ưu hơn tùy diện tích, vị trí lắp đặt và yêu cầu thiết kế thực tế. Liên hệ 0906.558.169 để nhận báo giá chính xác trong 15 phút.
        </p>
      </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
    <section id="tin-tuc" class="py-6 sm:py-8 bg-brand-light border-t border-gray-200">
      <div class="ttt-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base">Tin tức &amp; Kinh nghiệm làm bảng hiệu</h2>
          <span class="text-[11px] sm:text-xs text-gray-500">Cập nhật mới nhất</span>
        </div>
        <div id="blog-posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia-form" class="py-6 sm:py-9 bg-white">
      <div class="ttt-container">
        <div class="rounded-2xl bg-gradient-to-br from-brand-primary to-brand-dark text-white p-5 sm:p-8 shadow-lg">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
            <div class="lg:col-span-5">
              <p class="text-xs font-bold uppercase tracking-wider text-brand-gold mb-1">Tư vấn &amp; Khảo sát miễn phí</p>
              <h2 class="text-lg sm:text-2xl font-extrabold uppercase leading-snug">
                Gửi Yêu Cầu Tư Vấn &amp; Nhận Báo Giá Nhanh
              </h2>
              <p class="text-xs sm:text-sm text-blue-100 mt-2.5 leading-relaxed">
                Để lại thông tin loại bảng hiệu bạn cần làm, đội ngũ kỹ thuật của <strong>Thanh Thành Thịnh</strong> sẽ liên hệ tư vấn vật liệu phù hợp ngân sách, lên bản vẽ thiết kế và báo giá tận xưởng.
              </p>
              <div class="mt-4 space-y-2 text-xs sm:text-sm text-blue-50">
                <p><i class="fa-solid fa-check-circle text-brand-gold mr-2"></i>Khảo sát đo đạc trực tiếp tại Đà Nẵng</p>
                <p><i class="fa-solid fa-check-circle text-brand-gold mr-2"></i>Báo giá minh bạch, không phát sinh chi phí</p>
                <p><i class="fa-solid fa-check-circle text-brand-gold mr-2"></i>Thi công nhanh gọn, đúng tiến độ khai trương</p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <form id="quote-request-form" onsubmit="handleQuoteSubmit(event)" class="bg-white text-gray-800 rounded-xl p-4 sm:p-6 shadow-md space-y-3">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <div>
                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                  </div>
                  <div>
                    <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                    <input id="q-phone" type="tel" required placeholder="VD: 0906 558 169" class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                  </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <div>
                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                    <select id="q-service" class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                      <option value="Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)</option>
                      <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / LED vẫy)</option>
                      <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Đèn LED ma trận / Neon Sign / Màn hình LED</option>
                      <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                      <option value="Bảng hiệu trọn gói Spa / Cafe / Shop / Công ty">Bảng hiệu trọn gói Spa / Cafe / Shop / Công ty</option>
                    </select>
                  </div>
                  <div>
                    <label for="q-size" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến / Địa chỉ lắp</label>
                    <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m, Q. Liên Chiểu" class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                  </div>
                </div>
                <div>
                  <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu thêm</label>
                  <textarea id="q-note" rows="3" placeholder="Mô tả ý tưởng bảng hiệu, màu sắc mong muốn hoặc thời gian cần lắp đặt..." class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                </div>
                <button type="submit" class="w-full py-2.5 sm:py-3 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-xs sm:text-sm font-bold uppercase tracking-wide shadow transition">
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi Yêu Cầu Báo Giá Ngay
                </button>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ ==================== -->
    <section id="lien-he" class="py-6 sm:py-8 bg-brand-light border-t border-gray-200">
      <div class="ttt-container">
        <div class="flatsome-section-title">
          <h2 class="text-xs sm:text-sm md:text-base">Bản đồ chỉ đường &amp; Fanpage Facebook</h2>
          <span class="text-[11px] sm:text-xs text-gray-500">150 Mẹ Suốt, P. Hòa Khánh, Đà Nẵng</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 sm:gap-5">
          <!-- Google Map trực tiếp ngoài trang chủ -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <i class="fa-solid fa-map-location-dot text-brand-accent shrink-0"></i>
                <span class="text-xs sm:text-sm font-bold text-brand-primary truncate">150 Mẹ Suốt, Phường Hòa Khánh, TP Đà Nẵng</span>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=150+M%E1%BA%B9+Su%E1%BB%91t,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="text-[11px] font-semibold text-brand-primary hover:underline whitespace-nowrap shrink-0"
              >
                Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[340px] bg-gray-100">
              <iframe
                title="Bản đồ Công ty TNHH TM - DV & Quảng Cáo Thanh Thành Thịnh"
                src="https://maps.google.com/maps?q=150%20M%E1%BA%B9%20Su%E1%BB%91t,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Fanpage Facebook ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
              <div class="flex items-center gap-2">
                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                <span class="text-xs sm:text-sm font-bold text-gray-800">Fanpage Chính Thức</span>
              </div>
              <a
                href="https://www.facebook.com/"
                target="_blank"
                rel="noopener noreferrer"
                class="text-[11px] font-semibold text-[#1877F2] hover:underline"
              >
                Theo dõi trang
              </a>
            </div>

            <!-- Giao diện thẻ Fanpage chuẩn Facebook Page Plugin -->
            <div class="p-4 flex-1 flex flex-col justify-between">
              <div>
                <div class="relative rounded-xl overflow-hidden border border-gray-200">
                  <!-- Ảnh bìa Fanpage -->
                  <div class="h-32 sm:h-36 relative bg-gradient-to-r from-brand-primary to-brand-dark">
                    <img
                      src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w800"
                      alt="Ảnh bìa Fanpage Thanh Thành Thịnh"
                      class="w-full h-full object-cover opacity-55"
                      onerror="this.style.display='none'"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                    <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                      <img
                        src="https://lh3.googleusercontent.com/d/1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp=w200"
                        alt="Avatar Fanpage Thanh Thành Thịnh"
                        class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white shadow shrink-0"
                        onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp&sz=w200';}else{this.src='https://placehold.co/80x80/0B3B8C/ffffff?text=TTT';}"
                      />
                      <div class="text-white min-w-0">
                        <p class="text-xs sm:text-sm font-bold leading-tight truncate">Quảng Cáo Thanh Thành Thịnh</p>
                        <p class="text-[11px] text-gray-200">3.850 người theo dõi • Đà Nẵng</p>
                      </div>
                    </div>
                  </div>
                  <div class="p-3 bg-gray-50 flex items-center justify-between gap-2">
                    <a
                      href="https://www.facebook.com/"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="flex-1 py-1.5 px-3 rounded-md bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold text-center transition"
                    >
                      <i class="fa-solid fa-thumbs-up mr-1"></i>Thích Trang
                    </a>
                    <a
                      href="https://zalo.me/0906558169"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="flex-1 py-1.5 px-3 rounded-md bg-white border border-gray-300 hover:bg-gray-100 text-gray-700 text-xs font-semibold text-center transition"
                    >
                      <i class="fa-brands fa-facebook-messenger text-[#1877F2] mr-1"></i>Nhắn Tin
                    </a>
                  </div>
                </div>

                <!-- Bài cập nhật gần nhất trên Fanpage -->
                <div class="mt-3 p-3 rounded-lg bg-brand-light border border-gray-200 text-xs text-gray-600">
                  <p class="font-semibold text-gray-800 mb-1">
                    <i class="fa-solid fa-bullhorn text-brand-accent mr-1"></i>Hoạt động mới tại xưởng Thanh Thành Thịnh
                  </p>
                  <p class="leading-relaxed">
                    Hoàn thiện bàn giao bảng hiệu mặt dựng Alu, chữ nổi Mica viền Inox vàng gương &amp; hộp đèn LED vẫy cho khách hàng tại Hòa Khánh, Đà Nẵng. Nhận khảo sát thiết kế miễn phí!
                  </p>
                </div>
              </div>

              <div class="mt-3 pt-3 border-t border-gray-100 flex items-center justify-between text-xs text-gray-500">
                <span>Website: <strong class="text-brand-primary">thanhthanhthinh.com</strong></span>
                <span>Hotline: <strong class="text-brand-accent">0906.558.169</strong></span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER FLATSOME ==================== -->
  <footer class="bg-[#082454] text-blue-100 pt-8 pb-6 border-t-4 border-brand-accent">
    <div class="ttt-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-white/15">
        <!-- Cột 1: Thông tin công ty -->
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://lh3.googleusercontent.com/d/1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp=w300"
              alt="Logo Thanh Thành Thịnh"
              class="h-10 w-auto bg-white p-1 rounded object-contain"
              onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1D7Mqc2hghdCOnp9uDtSTh7ld_GfNEHhp&sz=w300';}else{this.src='https://placehold.co/120x48/ffffff/0B3B8C?text=TTT';}"
            />
            <span class="text-xs font-extrabold uppercase text-white leading-snug">
              CÔNG TY TNHH TM - DV &amp; QUẢNG CÁO THANH THÀNH THỊNH
            </span>
          </div>
          <ul class="space-y-1.5 text-xs text-blue-100/90">
            <li><i class="fa-solid fa-location-dot text-brand-gold mr-1.5"></i>150 Mẹ Suốt, Phường Hòa Khánh, TP Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-brand-gold mr-1.5"></i>Hotline / Zalo: <a href="tel:0906558169" class="font-bold text-white hover:underline">0906.558.169</a></li>
            <li><i class="fa-solid fa-globe text-brand-gold mr-1.5"></i>Website: thanhthanhthinh.com</li>
            <li><i class="fa-solid fa-building text-brand-gold mr-1.5"></i>MST: 0401513552</li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h3 class="text-xs font-bold uppercase text-white tracking-wider mb-3 border-b border-white/20 pb-1.5">Dịch Vụ Bảng Hiệu</h3>
          <ul class="space-y-1.5 text-xs">
            <li><a href="#cat-chu-noi" class="hover:text-brand-gold transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-brand-gold transition">Bảng hiệu hộp đèn Hiflex, Mica hút nổi</a></li>
            <li><a href="#cat-den-led" class="hover:text-brand-gold transition">Đèn LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-brand-gold transition">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-brand-gold transition">Thi công bảng hiệu theo ngành nghề</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h3 class="text-xs font-bold uppercase text-white tracking-wider mb-3 border-b border-white/20 pb-1.5">Thông Tin Hữu Ích</h3>
          <ul class="space-y-1.5 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-brand-gold transition">Giới thiệu Thanh Thành Thịnh</a></li>
            <li><a href="#du-an" class="hover:text-brand-gold transition">Dự án thi công thực tế</a></li>
            <li><a href="#bang-gia" class="hover:text-brand-gold transition">Bảng giá thi công bảng hiệu</a></li>
            <li><a href="#tin-tuc" class="hover:text-brand-gold transition">Tin tức &amp; Tư vấn vật liệu</a></li>
            <li><a href="#bao-gia-form" class="hover:text-brand-gold transition">Yêu cầu khảo sát &amp; báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Giờ làm việc -->
        <div>
          <h3 class="text-xs font-bold uppercase text-white tracking-wider mb-3 border-b border-white/20 pb-1.5">Giờ Làm Việc</h3>
          <p class="text-xs leading-relaxed text-blue-100/90">
            Thứ 2 – Thứ 7: 07:30 – 17:30<br />
            Hỗ trợ tư vấn &amp; báo giá qua Zalo / Điện thoại: <strong>24/7</strong>
          </p>
          <div class="mt-3 flex items-center gap-2">
            <a href="https://zalo.me/0906558169" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white text-xs font-bold transition">Zalo 0906.558.169</a>
            <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition">Facebook</a>
          </div>
        </div>
      </div>

      <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-blue-200/80 text-center sm:text-left">
        <p>&copy; 2026 CÔNG TY TNHH TM - DV &amp; QUẢNG CÁO THANH THÀNH THỊNH. Bản quyền thuộc thanhthanhthinh.com.</p>
        <p>Thiết kế giao diện chuẩn Flatsome UX Builder</p>
      </div>
    </div>
  </footer>

  <!-- ==================== BỘ NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI) ==================== -->
  <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Liên hệ Facebook Fanpage"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <i class="fa-brands fa-facebook-f w-5 h-5 flex items-center justify-center text-sm"></i>
      <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0906558169"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0906.558.169"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <span class="w-5 h-5 flex items-center justify-center text-[11px] font-extrabold bg-white text-[#0068FF] rounded-full">Z</span>
      <span class="hidden sm:inline text-xs font-bold pr-1">Zalo Chat</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0906558169"
      aria-label="Gọi Hotline 0906.558.169"
      class="relative hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-red-700 text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition"
    >
      <i class="fa-solid fa-phone-volume w-5 h-5 flex items-center justify-center text-sm"></i>
      <span class="text-xs font-extrabold tracking-wide pr-1">0906.558.169</span>
    </a>
  </div>

  <!-- ==================== MODAL XEM NHANH SẢN PHẨM / DỰ ÁN (FLATSOME QUICK VIEW) ==================== -->
  <div id="product-modal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4" onclick="closeProductModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl relative" onclick="event.stopPropagation()">
      <button
        type="button"
        onclick="closeProductModal()"
        aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="product-modal-content" class="grid grid-cols-1 sm:grid-cols-2"></div>
    </div>
  </div>

  <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
  <div id="article-modal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4" onclick="closeArticleModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[85vh] overflow-y-auto shadow-2xl relative p-5 sm:p-6" onclick="event.stopPropagation()">
      <button
        type="button"
        onclick="closeArticleModal()"
        aria-label="Đóng bài viết"
        class="absolute top-3 right-3 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="article-modal-body"></div>
    </div>
  </div>

  <!-- ==================== NGĂN GIỎ HÀNG BÁO GIÁ (FLATSOME CART DRAWER) ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[330px] max-w-[90vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
      <span class="text-sm font-bold uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ Hàng Báo Giá</span>
      <button type="button" onclick="toggleCartDrawer(false)" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center" aria-label="Đóng giỏ hàng">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
    <div class="p-4 border-t border-gray-200 bg-gray-50">
      <div class="flex items-center justify-between text-sm font-bold mb-3">
        <span class="text-gray-700">Tạm tính:</span>
        <span id="cart-total-price" class="text-brand-accent">0₫</span>
      </div>
      <button
        type="button"
        onclick="checkoutCartToForm()"
        class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-xs font-bold uppercase transition"
      >
        Gửi Danh Sách Nhận Báo Giá
      </button>
    </div>
  </aside>

  <!-- ==================== HỘP THÔNG BÁO (THAY THẾ ALERT) ==================== -->
  <div id="toast-box" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-xl bg-gray-900 text-white text-xs sm:text-sm font-medium shadow-xl flex items-center gap-2 max-w-[92vw]">
    <i class="fa-solid fa-circle-check text-green-400"></i>
    <span id="toast-message"></span>
  </div>

  <!-- ==================== JAVASCRIPT XỬ LÝ DỮ LIỆU, BANNER 3S, TÌM KIẾM & GIỎ HÀNG ==================== -->
  <script>
    /**
     * Hàm chuyển đổi Google Drive File ID sang đường dẫn ảnh hiển thị ổn định
     * Có sẵn link dự phòng khi tải ảnh
     */
    function driveImg(id) {
      return `https://lh3.googleusercontent.com/d/${id}=w800`;
    }
    function driveFallback(id, label) {
      const safeLabel = encodeURIComponent(label.slice(0, 26));
      return `if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=${id}&sz=w800';}else{this.src='https://placehold.co/600x600/0B3B8C/ffffff?text=${safeLabel}';}`;
    }
    function formatVND(num) {
      return num.toLocaleString('vi-VN') + '₫';
    }

    /**
     * Dữ liệu toàn bộ sản phẩm & dự án theo đúng danh mục, tên gọi và ID ảnh Google Drive của khách hàng
     */
    const PRODUCTS = [
      // 1. Bảng hiệu chữ nổi
      {
        id: 'cn-1',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Mica (có đèn / không đèn)',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 1450000,
        price: 1190000,
        unit: '/ m²',
        desc: 'Gia công mặt mica vàng xuyên sáng Đài Loan kết hợp viền inox 304 vàng gương sang trọng, gắn LED âm bản siêu bền, phù hợp mặt tiền cửa hàng và showroom.'
      },
      {
        id: 'cn-2',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 3100000,
        price: 2650000,
        unit: '/ m²',
        desc: 'Chất liệu Inox 304 vàng đồng cao cấp chống oxy hóa ngoài trời, cắt laser fiber sắc nét, uốn nổi theo tỷ lệ chuẩn, đẳng cấp cho bảng hiệu công ty và khách sạn.'
      },
      {
        id: 'cn-3',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Tôn sơn tĩnh điện',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 1650000,
        price: 1350000,
        unit: '/ m²',
        desc: 'Chữ nổi tôn mạ kẽm dày 1-1.5mm sơn tĩnh điện bền màu theo thời gian, kết cấu chắc chắn, chịu gió bão cực tốt cho tòa nhà, nhà xưởng, siêu thị.'
      },
      {
        id: 'cn-4',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1100000,
        price: 890000,
        unit: '/ m²',
        desc: 'Chữ nổi cắt từ tấm Aluminium ngoài trời siêu nhẹ, bền màu, chi phí tiết kiệm, dễ dàng kết hợp đèn LED chiếu sáng hoặc gắn trên mặt dựng Alu.'
      },

      // 2. Bảng hiệu hộp đèn
      {
        id: 'hd-1',
        category: 'hop-den',
        subLabel: 'Hộp đèn bạt Hiflex / bạt 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 620000,
        price: 490000,
        unit: '/ m²',
        desc: 'Hộp đèn khung sắt hộp mạ kẽm, căng bạt Hiflex xuyên sáng in kỹ thuật số sắc nét, gắn đèn LED thanh tiết kiệm điện, thi công nhanh gọn.'
      },
      {
        id: 'hd-2',
        category: 'hop-den',
        subLabel: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1150000,
        price: 890000,
        unit: '/ bộ',
        desc: 'Mica hút nổi 2 mặt viền nhôm định hình chống gỉ, in UV trực tiếp sắc nét, ánh sáng LED đều đẹp giúp cửa hàng thu hút khách từ xa cả hai chiều.'
      },
      {
        id: 'hd-3',
        category: 'hop-den',
        subLabel: 'Hộp đèn siêu mỏng (tranh điện)',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1350000,
        price: 1080000,
        unit: '/ bộ',
        desc: 'Tranh điện khung nhôm bật nắp hoặc nắp hít nam châm siêu mỏng chỉ 1.5–2cm, dễ dàng thay đổi poster menu cho trà sữa, nhà hàng, spa, rạp chiếu phim.'
      },
      {
        id: 'hd-4',
        category: 'hop-den',
        subLabel: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 1400000,
        price: 1150000,
        unit: '/ bộ',
        desc: 'Biển LED vẫy 2 mặt chạy hiệu ứng nhấp nháy nổi bật, bóng LED ruồi siêu sáng chống nước IP65, thu hút ánh nhìn cực mạnh vào buổi tối.'
      },

      // 3. Bảng hiệu đèn LED & Điện tử
      {
        id: 'led-1',
        category: 'den-led',
        subLabel: 'Bảng hiệu LED ma trận (chạy chữ)',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 2200000,
        price: 1850000,
        unit: '/ m²',
        desc: 'Bảng LED ma trận chạy chữ đổi nội dung linh hoạt qua điện thoại Wifi, hiển thị chương trình khuyến mãi cực kỳ hiệu quả cho cửa hàng, nhà thuốc, vàng bạc.'
      },
      {
        id: 'led-2',
        category: 'den-led',
        subLabel: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1500000,
        price: 1200000,
        unit: '/ bộ',
        desc: 'Uốn chữ, logo nghệ thuật bằng dây LED Neon Flex silicon an toàn điện 12V, không vỡ, màu sắc rực rỡ, tạo điểm check-in ấn tượng cho quán cafe, bar, studio.'
      },
      {
        id: 'led-3',
        category: 'den-led',
        subLabel: 'Màn hình LED quảng cáo',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 14500000,
        price: 12500000,
        unit: '/ m²',
        desc: 'Cung cấp & lắp đặt màn hình LED Full Color trong nhà và ngoài trời (P3, P4, P5), hình ảnh sắc nét, độ sáng cao, trình chiếu video quảng cáo chuyên nghiệp.'
      },

      // 4. Mặt dựng & Trang trí nội ngoại thất
      {
        id: 'md-1',
        category: 'mat-dung',
        subLabel: 'Ốp mặt dựng Alu (Aluminium)',
        name: 'Thi công tấm Alu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 720000,
        price: 580000,
        unit: '/ m²',
        desc: 'Ốp mặt dựng tấm Aluminium chống nắng mưa, cách nhiệt, đường ron sắc nét, biến diện mạo mặt tiền cửa hàng và tòa nhà trở nên hiện đại, bề thế.'
      },
      {
        id: 'md-2',
        category: 'mat-dung',
        subLabel: 'Vách ngăn CNC / Cắt khắc Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 950000,
        price: 760000,
        unit: '/ m²',
        desc: 'Cắt khắc hoa văn vách ngăn CNC trên nhựa Pima, MDF, Alu hoặc gỗ công nghiệp chính xác từng milimet, nâng tầm thẩm mỹ cho phòng khách, spa và văn phòng.'
      },
      {
        id: 'md-3',
        category: 'mat-dung',
        subLabel: 'Tranh dán tường, decal kính văn phòng',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 360000,
        price: 280000,
        unit: '/ m²',
        desc: 'In UV tranh dán tường 3D khổ lớn trên vải lụa cao cấp không phai màu, kết hợp dán decal mờ logo kính văn phòng thi công sạch đẹp trong ngày.'
      },

      // 5. Dịch vụ theo ngành nghề
      {
        id: 'nn-1',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Spa / Thẩm mỹ viện',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 6800000,
        price: 5600000,
        unit: '/ gói',
        desc: 'Thiết kế trọn gói bảng hiệu Spa, Thẩm mỹ viện phong cách tinh tế: nền Alu / thanh lam sóng kết hợp chữ nổi Inox vàng gương hoặc Mica sáng chân sang trọng.'
      },
      {
        id: 'nn-2',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 5400000,
        price: 4500000,
        unit: '/ gói',
        desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng ấn tượng với chữ nổi đèn LED, hộp đèn menu, đèn Neon Sign tạo không gian nổi bật ngày và đêm.'
      },
      {
        id: 'nn-3',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Shop thời trang / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 6200000,
        price: 5100000,
        unit: '/ gói',
        desc: 'Giải pháp bảng hiệu mặt tiền & vách logo cho Shop thời trang, Showroom hiện đại, màu sắc chuẩn nhận diện thương hiệu, thu hút khách hàng ngay từ cái nhìn đầu tiên.'
      },
      {
        id: 'nn-4',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 4200000,
        price: 3450000,
        unit: '/ gói',
        desc: 'Thi công bảng tên công ty Inox ăn mòn, bảng mặt tiền văn phòng, bảng chỉ dẫn nhà xưởng chuẩn quy định, độ bền cao và thể hiện sự chuyên nghiệp.'
      },

      // 6. Dự án đã làm
      {
        id: 'da-1',
        category: 'du-an',
        subLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        oldPrice: 8900000,
        price: 7500000,
        unit: '/ công trình',
        desc: 'Dự án thi công trọn gói bảng hiệu mặt tiền ốp Alu, chữ nổi Mica có đèn sáng rực rỡ cho Quán sữa chua cô Tây tại Đà Nẵng.'
      },
      {
        id: 'da-2',
        category: 'du-an',
        subLabel: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        oldPrice: 12500000,
        price: 10800000,
        unit: '/ công trình',
        desc: 'Thi công hệ thống hộp đèn nhận diện và bảng hiệu mặt tiền chuẩn bộ quy chuẩn thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'da-3',
        category: 'du-an',
        subLabel: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        oldPrice: 6500000,
        price: 5400000,
        unit: '/ công trình',
        desc: 'Thi công vách Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sáng chân sang trọng, nâng tầm hình ảnh doanh nghiệp khi đón tiếp đối tác.'
      },
      {
        id: 'da-4',
        category: 'du-an',
        subLabel: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        oldPrice: 4800000,
        price: 3950000,
        unit: '/ công trình',
        desc: 'Thiết kế và lắp đặt bộ chữ nổi nghệ thuật kết hợp ánh sáng điểm nhấn ấn tượng, hoàn thiện tỉ mỉ đến từng chi tiết.'
      }
    ];

    /**
     * Dữ liệu bài viết tin tức trang chủ
     */
    const ARTICLES = [
      {
        id: 'art-1',
        title: 'Nên Chọn Chữ Nổi Mica Hay Chữ Nổi Inox Cho Bảng Hiệu Mặt Tiền?',
        date: '18/12/2026',
        category: 'Tư vấn vật liệu',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh chi tiết độ bền, thẩm mỹ, khả năng xuyên sáng và chi phí giữa chữ nổi Mica và Inox 304 để tối ưu ngân sách.',
        content: `
          <p class="mb-3">Khi làm bảng hiệu quảng cáo tại Đà Nẵng, hai dòng vật liệu được lựa chọn nhiều nhất là <strong>chữ nổi Mica</strong> và <strong>chữ nổi Inox 304</strong>.</p>
          <p class="mb-3"><strong>1. Chữ nổi Mica:</strong> Bảng màu đa dạng, xuyên sáng tốt khi gắn LED bên trong, chi phí hợp lý. Rất phù hợp với quán cafe, shop thời trang, cửa hàng bán lẻ cần sự trẻ trung, rực rỡ vào buổi tối.</p>
          <p class="mb-3"><strong>2. Chữ nổi Inox 304:</strong> Bề mặt vàng gương, trắng xước hoặc vàng đồng cực kỳ sang trọng, chịu nắng gió biển Đà Nẵng không gỉ sét. Đặc biệt phù hợp cho Spa, Thẩm mỹ viện, Công ty, Khách sạn.</p>
          <p><strong>Giải pháp kết hợp tối ưu:</strong> Sử dụng <em>chữ nổi mặt Mica viền Inox vàng gương</em> giúp vừa sang trọng ban ngày vừa sáng rực ban đêm. Liên hệ Thanh Thành Thịnh 0906.558.169 để xem mẫu thực tế!</p>
        `
      },
      {
        id: 'art-2',
        title: 'Quy Trình Thi Công Mặt Dựng Alu Bền Đẹp Chịu Mưa Bão Tại Đà Nẵng',
        date: '12/12/2026',
        category: 'Kỹ thuật thi công',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Tiêu chuẩn khung sắt hộp mạ kẽm, độ dày tấm Alu ngoài trời và kỹ thuật bắn keo silicone chống thấm giúp bảng hiệu bền trên 10 năm.',
        content: `
          <p class="mb-3">Đà Nẵng có khí hậu nắng gắt và mùa mưa bão mạnh, do đó kỹ thuật thi công <strong>mặt dựng Alu</strong> đóng vai trò quyết định đến độ an toàn và tuổi thọ công trình.</p>
          <p class="mb-3">Tại <strong>Quảng Cáo Thanh Thành Thịnh</strong>, toàn bộ khung xương sử dụng sắt hộp mạ kẽm chống rỉ (25x25 hoặc 30x30 dày 1.2mm), hàn liên kết chắc chắn vào tường chịu lực.</p>
          <p>Tấm Alu sử dụng dòng ngoài trời (PVDF) độ dày nhôm từ 0.21mm trở lên, phay rãnh gấp mép sắc nét và đi keo chuyên dụng đảm bảo thẩm mỹ phẳng mịn suốt nhiều năm.</p>
        `
      },
      {
        id: 'art-3',
        title: 'Top Mẫu Hộp Đèn Hút Nổi & LED Vẫy Thu Hút Khách Hàng Cho Quán Cafe, Spa',
        date: '05/12/2026',
        category: 'Xu hướng thiết kế',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        excerpt: 'Hộp đèn hút nổi mica tròn, vuông, chữ nhật 40x60cm giúp tăng 200% độ nhận diện hai chiều cho mặt bằng phố.',
        content: `
          <p class="mb-3">Với những cửa hàng nằm trên các tuyến phố đông đúc, người đi đường thường khó nhìn thấy bảng hiệu chính diện từ xa. Lúc này, <strong>hộp đèn Mica hút nổi</strong> và <strong>hộp đèn LED vẫy</strong> gắn vuông góc mặt tiền là giải pháp cực kỳ hiệu quả.</p>
          <p class="mb-3">Kích thước phổ biến như 40x60cm, tròn 60cm hoặc elip giúp hiển thị rõ logo thương hiệu ở cả hai chiều di chuyển, tiêu thụ điện năng rất thấp nhưng mang lại hiệu quả kéo khách trực tiếp vượt trội.</p>
        `
      },
      {
        id: 'art-4',
        title: 'Kinh Nghiệm Thiết Kế Backdrop Quầy Lễ Tân Văn Phòng Chuẩn Nhận Diện',
        date: '28/11/2026',
        category: 'Trang trí nội thất',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        excerpt: 'Cách phối màu nền vách, kích thước logo chữ nổi và ánh sáng hắt chân giúp không gian đón khách chuyên nghiệp hơn.',
        content: `
          <p class="mb-3">Quầy lễ tân là "bộ mặt" đầu tiên khi khách hàng và đối tác bước vào doanh nghiệp. Một <strong>Backdrop lễ tân</strong> đẹp cần đảm bảo tỷ lệ logo cân đối với chiều rộng bức tường, màu nền tương phản tốt với màu chữ thương hiệu.</p>
          <p>Các chất liệu được ưa chuộng gồm tấm PVC vân đá, lam sóng gỗ nhựa hoặc kính cường lực sơn màu kết hợp logo chữ nổi Inox/Mica sáng chân LED dịu mắt.</p>
        `
      }
    ];

    // Trạng thái giỏ hàng
    let cart = [];

    /**
     * Tạo mã HTML thẻ sản phẩm chuẩn theme Flatsome:
     * - % giảm giá tròn ở góc trái trên
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt mất chữ
     * - Giá gốc gạch ngang + giá ưu đãi nổi bật
     */
    function createProductCardHTML(item) {
      const discount = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
      return `
        <article class="flatsome-product-card">
          <div class="flatsome-product-img cursor-pointer" onclick="openProductModal('${item.id}')">
            <span class="flatsome-sale-badge">-${discount}%</span>
            <img
              src="${driveImg(item.driveId)}"
              alt="${item.name}"
              loading="lazy"
              onerror="${driveFallback(item.driveId, item.name)}"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] text-gray-400 leading-tight mb-1 break-words">${item.subLabel}</p>
              <h3
                onclick="openProductModal('${item.id}')"
                class="text-[12px] sm:text-[13px] font-semibold text-gray-800 hover:text-brand-primary leading-snug cursor-pointer break-words"
              >
                ${item.name}
              </h3>
            </div>
            <div class="mt-2 pt-2 border-t border-gray-100">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <span class="text-[11px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                <span class="text-[13px] sm:text-sm font-bold text-brand-accent">${formatVND(item.price)}</span>
              </div>
              <div class="mt-2 flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center"
                >
                  <i class="fa-solid fa-cart-plus mr-1"></i>Thêm
                </button>
                <button
                  type="button"
                  onclick="openProductModal('${item.id}')"
                  class="py-1.5 px-2.5 rounded-lg border border-gray-200 hover:border-brand-primary text-gray-600 hover:text-brand-primary text-[11px] font-semibold transition"
                  aria-label="Xem chi tiết ${item.name}"
                >
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /**
     * Render các danh mục sản phẩm & dự án ra giao diện
     */
    function renderAllSections() {
      const mapping = {
        'chu-noi': 'grid-chu-noi',
        'hop-den': 'grid-hop-den',
        'den-led': 'grid-den-led',
        'mat-dung': 'grid-mat-dung',
        'nganh-nghe': 'grid-nganh-nghe',
        'du-an': 'grid-du-an'
      };

      Object.keys(mapping).forEach((catKey) => {
        const container = document.getElementById(mapping[catKey]);
        if (!container) return;
        const items = PRODUCTS.filter((p) => p.category === catKey);
        container.innerHTML = items.map(createProductCardHTML).join('');
      });

      // Render bài viết tin tức trang chủ
      const blogContainer = document.getElementById('blog-posts-grid');
      if (blogContainer) {
        blogContainer.innerHTML = ARTICLES.map((art) => `
          <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col cursor-pointer" onclick="openArticleModal('${art.id}')">
            <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
              <img
                src="${driveImg(art.driveId)}"
                alt="${art.title}"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                onerror="${driveFallback(art.driveId, art.title)}"
              />
            </div>
            <div class="p-3.5 flex flex-col flex-1 justify-between">
              <div>
                <div class="flex items-center justify-between text-[10px] text-gray-400 mb-1.5">
                  <span class="font-semibold text-brand-primary uppercase">${art.category}</span>
                  <span>${art.date}</span>
                </div>
                <h3 class="text-[13px] font-bold text-gray-800 hover:text-brand-primary leading-snug mb-1.5">
                  ${art.title}
                </h3>
                <p class="text-xs text-gray-500 leading-relaxed">${art.excerpt}</p>
              </div>
              <span class="mt-3 text-[11px] font-bold text-brand-accent inline-flex items-center">
                Đọc bài viết <i class="fa-solid fa-arrow-right ml-1"></i>
              </span>
            </div>
          </article>
        `).join('');
      }
    }

    /* ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG ==================== */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideTimer = null;

    function updateSliderUI() {
      const track = document.getElementById('hero-slides-track');
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById(`slider-dot-${i}`);
        if (dot) {
          dot.className = i === currentSlide
            ? 'w-6 h-2 rounded-full bg-brand-gold transition-all'
            : 'w-2.5 h-2 rounded-full bg-white/60 transition-all';
        }
      }
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % totalSlides;
      updateSliderUI();
      resetSlideTimer();
    }

    function prevSlide() {
      currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
      updateSliderUI();
      resetSlideTimer();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSliderUI();
      resetSlideTimer();
    }

    function resetSlideTimer() {
      if (slideTimer) clearInterval(slideTimer);
      slideTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSliderUI();
      }, 3000); // Tự trượt sau mỗi 3 giây
    }

    // Hỗ trợ vuốt ngang trên điện thoại cho Banner
    function initBannerTouchSwipe() {
      const slider = document.getElementById('hero-slider');
      if (!slider) return;
      let startX = 0;
      slider.addEventListener('touchstart', (e) => {
        startX = e.changedTouches[0].clientX;
      }, { passive: true });
      slider.addEventListener('touchend', (e) => {
        const diffX = e.changedTouches[0].clientX - startX;
        if (Math.abs(diffX) > 40) {
          if (diffX < 0) nextSlide();
          else prevSlide();
        }
      }, { passive: true });
    }

    /* ==================== TÌM KIẾM SẢN PHẨM ==================== */
    function handleSearchSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('header-search-input');
      const keyword = (input.value || '').trim().toLowerCase();
      const section = document.getElementById('search-results-section');
      const grid = document.getElementById('search-results-grid');
      const heading = document.getElementById('search-results-heading');

      if (!keyword) {
        clearSearch();
        return;
      }

      const matches = PRODUCTS.filter((p) =>
        p.name.toLowerCase().includes(keyword) ||
        p.subLabel.toLowerCase().includes(keyword) ||
        p.desc.toLowerCase().includes(keyword)
      );

      section.classList.remove('hidden');
      heading.textContent = `Kết quả tìm kiếm cho "${input.value.trim()}" (${matches.length})`;
      if (matches.length === 0) {
        grid.innerHTML = `<div class="col-span-full bg-white rounded-xl p-6 text-center text-xs sm:text-sm text-gray-500 border border-gray-200">Không tìm thấy mẫu bảng hiệu phù hợp. Vui lòng thử từ khóa khác như: Mica, Inox, Alu, Hộp đèn, LED...</div>`;
      } else {
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }
      section.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function clearSearch() {
      document.getElementById('header-search-input').value = '';
      document.getElementById('search-results-section').classList.add('hidden');
    }

    /* ==================== MODAL CHI TIẾT SẢN PHẨM ==================== */
    function openProductModal(id) {
      const item = PRODUCTS.find((p) => p.id === id);
      if (!item) return;
      const discount = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
      const modal = document.getElementById('product-modal');
      const content = document.getElementById('product-modal-content');

      content.innerHTML = `
        <div class="relative bg-gray-100 aspect-square sm:aspect-auto">
          <span class="flatsome-sale-badge">-${discount}%</span>
          <img
            src="${driveImg(item.driveId)}"
            alt="${item.name}"
            class="w-full h-full object-cover"
            onerror="${driveFallback(item.driveId, item.name)}"
          />
        </div>
        <div class="p-4 sm:p-6 flex flex-col justify-between">
          <div>
            <p class="text-[11px] font-semibold uppercase text-brand-primary mb-1">${item.subLabel}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-gray-900 leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2 mt-2.5">
              <span class="text-xs text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-lg font-extrabold text-brand-accent">${formatVND(item.price)}</span>
              <span class="text-xs text-gray-500">${item.unit}</span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 mt-3 leading-relaxed">${item.desc}</p>
            <ul class="mt-3 space-y-1 text-xs text-gray-600">
              <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Khảo sát &amp; lên thiết kế miễn phí tại Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Gia công trực tiếp xưởng 150 Mẹ Suốt, Hòa Khánh</li>
              <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Bảo hành dài hạn, hỗ trợ nhanh chóng</li>
            </ul>
          </div>
          <div class="mt-4 pt-3 border-t border-gray-100 flex flex-col sm:flex-row gap-2">
            <button
              type="button"
              onclick="addToCart('${item.id}'); closeProductModal();"
              class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase transition"
            >
              <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
            </button>
            <a
              href="https://zalo.me/0906558169"
              target="_blank"
              rel="noopener noreferrer"
              class="flex-1 py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white text-xs font-bold uppercase text-center transition"
            >
              Tư vấn Zalo
            </a>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal(event) {
      const modal = document.getElementById('product-modal');
      if (!event || event.target === modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    /* ==================== MODAL BÀI VIẾT TIN TỨC ==================== */
    function openArticleModal(id) {
      const art = ARTICLES.find((a) => a.id === id);
      if (!art) return;
      const modal = document.getElementById('article-modal');
      const body = document.getElementById('article-modal-body');

      body.innerHTML = `
        <span class="text-[11px] font-bold uppercase text-brand-accent">${art.category} • ${art.date}</span>
        <h3 class="text-base sm:text-xl font-extrabold text-brand-primary mt-1 mb-3 leading-snug">${art.title}</h3>
        <img
          src="${driveImg(art.driveId)}"
          alt="${art.title}"
          class="w-full max-h-64 object-cover rounded-xl mb-4 border border-gray-200"
          onerror="${driveFallback(art.driveId, art.title)}"
        />
        <div class="text-xs sm:text-sm text-gray-700 leading-relaxed">${art.content}</div>
        <div class="mt-5 pt-4 border-t border-gray-100 flex items-center justify-between gap-2 flex-wrap">
          <span class="text-xs text-gray-500">Cần tư vấn chi tiết? Gọi <strong>0906.558.169</strong></span>
          <a href="#bao-gia-form" onclick="closeArticleModal()" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold uppercase">Nhận Báo Giá</a>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal(event) {
      const modal = document.getElementById('article-modal');
      if (!event || event.target === modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    /* ==================== GIỎ HÀNG BÁO GIÁ ==================== */
    function addToCart(productId) {
      const item = PRODUCTS.find((p) => p.id === productId);
      if (!item) return;
      const existing = cart.find((c) => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${item.name}" vào giỏ báo giá!`);
    }

    function updateCartQty(productId, delta) {
      const index = cart.findIndex((c) => c.id === productId);
      if (index === -1) return;
      cart[index].qty += delta;
      if (cart[index].qty <= 0) {
        cart.splice(index, 1);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cart-count-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-gray-400">
            <i class="fa-solid fa-cart-shopping text-3xl mb-2"></i>
            <p class="text-xs">Chưa có mẫu bảng hiệu nào trong giỏ hàng.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map((item) => `
        <div class="flex gap-2.5 items-center p-2.5 rounded-xl border border-gray-200 bg-white">
          <img
            src="${driveImg(item.driveId)}"
            alt="${item.name}"
            class="w-14 h-14 rounded-lg object-cover shrink-0 bg-gray-100"
            onerror="${driveFallback(item.driveId, item.name)}"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand-accent mt-0.5">${formatVND(item.price)}</p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-bold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function toggleCartDrawer(show) {
      const overlay = document.getElementById('cart-overlay');
      const drawer = document.getElementById('cart-drawer');
      if (show) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function checkoutCartToForm() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 mẫu bảng hiệu để nhận báo giá!');
        return;
      }
      const summary = cart.map((c) => `${c.name} (SL: ${c.qty})`).join(', ');
      document.getElementById('q-note').value = `Tôi cần báo giá các hạng mục: ${summary}`;
      toggleCartDrawer(false);
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã điền danh sách vào form báo giá, vui lòng nhập SĐT để gửi!');
    }

    /* ==================== MENU ĐIỆN THOẠI & FORM BÁO GIÁ ==================== */
    function toggleMobileMenu(show) {
      const overlay = document.getElementById('mobile-drawer-overlay');
      const drawer = document.getElementById('mobile-drawer');
      if (show) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      if (!name || !phone) return;
      document.getElementById('quote-request-form').reset();
      showToast(`Cảm ơn ${name}! Thanh Thành Thịnh sẽ gọi tư vấn qua số ${phone} trong ít phút.`);
    }

    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      const text = document.getElementById('toast-message');
      text.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 3600);
    }

    /* ==================== KHỞI TẠO KHI TẢI TRANG ==================== */
    window.addEventListener('DOMContentLoaded', () => {
      renderAllSections();
      renderCart();
      updateSliderUI();
      resetSlideTimer();
      initBannerTouchSwipe();

      const mobileBtn = document.getElementById('mobile-menu-open');
      if (mobileBtn) {
        mobileBtn.addEventListener('click', () => toggleMobileMenu(true));
      }
    });
  </script>
</body>
</html>
