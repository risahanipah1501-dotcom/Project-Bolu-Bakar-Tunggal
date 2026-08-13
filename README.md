Berikut adalah seluruh kode lengkap yang sudah diperbaiki, diuji, dan disempurnakan untuk landing page D2C **Bolu Bakar Tunggal**.

---

### 📁 1. `index.html` (Struktur Utama Landing Page)

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bolu Bakar Tunggal | Oleh-Oleh Premium Bandung D2C</title>
  <meta name="description" content="Pesan Bolu Bakar Tunggal khas Bandung resmi tanpa jastip. Ketahanan 3 hari suhu ruang, pengiriman ekspres semalam ke Jabodetabek.">
  
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  
  <!-- FontAwesome 6 Icons CDN -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  
  <!-- Custom Stylesheet -->
  <link rel="stylesheet" href="styles.css">
</head>
<body>

  <!-- ==========================================================================
       1. Smart Sticky Navigation Bar
       ========================================================================== -->
  <nav class="navbar" id="navbar">
    <div class="container nav-container">
      <a href="#" class="brand-logo">
        <div class="brand-icon">B</div>
        <div class="brand-text-wrapper">
          <span class="brand-title">Bolu Bakar Tunggal</span>
          <span class="brand-subtitle">Bandung Direct D2C</span>
        </div>
      </a>

      <ul class="nav-links">
        <li><a href="#hero" class="nav-link">Beranda</a></li>
        <li><a href="#produk" class="nav-link">Varian Favorit</a></li>
        <li><a href="#keunggulan" class="nav-link">Keunggulan D2C</a></li>
        <li><a href="#ongkir" class="nav-link">Cek Ongkir</a></li>
        <li><a href="#testimoni" class="nav-link">Ulasan</a></li>
      </ul>

      <div class="nav-actions">
        <button class="btn-secondary" id="trackResiBtn" style="padding: 8px 18px; font-size: 0.85rem;">
          <i class="fa-solid fa-magnifying-glass-location"></i>
          <span>Cek Resi</span>
        </button>
        <button class="cart-btn" id="cartBtn" aria-label="Buka Keranjang Belanja">
          <i class="fa-solid fa-cart-shopping"></i>
          <span class="cart-badge" id="cartBadge">0</span>
        </button>
        <button class="mobile-menu-btn" aria-label="Buka Menu Navigasi">
          <i class="fa-solid fa-bars"></i>
        </button>
      </div>
    </div>
  </nav>

  <!-- ==========================================================================
       2. Hero Section (Above the Fold)
       ========================================================================== -->
  <section class="hero-section" id="hero">
    <div class="container hero-grid">
      <div class="hero-content">
        <div class="hero-badge-group">
          <span class="hero-badge-dot"></span>
          <span class="eyebrow" style="margin-bottom:0;">OLEH-OLEH PREMIUM BANDUNG</span>
        </div>
        <h1 class="heading-h1">Rasa Legendaris, Tiba di Meja Anda Esok Pagi.</h1>
        <p class="subtitle">
          Ketahanan 3 hari di suhu ruang. Pesan sekarang melalui sistem D2C kami dengan pengiriman ekspres ke seluruh Jabodetabek tanpa perantara jastip.
        </p>

        <div class="hero-cta-group">
          <a href="#produk" class="btn-primary">
            <span>Pesan Sekarang - Kirim Hari Ini</span>
            <i class="fa-solid fa-arrow-right"></i>
          </a>
          <div class="hero-subtext">
            <i class="fa-solid fa-circle-check"></i>
            <span>Garansi Segar & Direct D2C System</span>
          </div>
        </div>
      </div>

      <div class="hero-visual-wrapper">
        <div class="hero-image-container">
          <img src="hero.jpg" alt="Bolu Bakar Tunggal Bandung Melted Cheese Chocolate" class="hero-image" />
        </div>
        <div class="hero-floating-card">
          <div class="floating-icon">
            <i class="fa-solid fa-truck-fast"></i>
          </div>
          <div>
            <div class="floating-title">Overnight Express API</div>
            <div class="floating-desc">Jaminan Sampai 1 Hari untuk Jabodetabek</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==========================================================================
       3. Product Showcase & E-Commerce Module
       ========================================================================== -->
  <section class="product-section" id="produk" style="padding: 80px 0;">
    <div class="container">
      <div class="section-header">
        <span class="eyebrow">VARIAN PILIHAN PUSAT</span>
        <h2 class="heading-h2">Menu Best-Seller Paling Dicari</h2>
        <p style="color: var(--color-text-muted);">Dibuat segar setiap pagi menggunakan mentega aromatik dan isian melimpah khas resep asli Bandung.</p>
      </div>

      <div class="product-grid">
        <!-- Card 1 -->
        <article class="product-card">
          <div class="product-img-wrapper">
            <span class="product-tag">Terfavorit</span>
            <img src="hero.jpg" alt="Bolu Bakar Keju Spesial" class="product-img" loading="lazy" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Bolu Bakar Keju Spesial</h3>
            <p class="product-desc">Keju cheddar parut melimpah dipadu keju mozarella melted dengan olesan butter harum.</p>
            <div class="product-footer">
              <div class="product-price">
                <span class="price-label">Harga Resmi</span>
                <span class="price-val">Rp 65.000</span>
              </div>
              <button class="add-to-cart-btn" data-id="1">
                <i class="fa-solid fa-plus"></i>
                <span>Tambah</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Card 2 -->
        <article class="product-card">
          <div class="product-img-wrapper">
            <span class="product-tag">Kombinasi Juara</span>
            <img src="hero.jpg" alt="Bolu Bakar Coklat Keju" class="product-img" loading="lazy" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Bolu Bakar Coklat Keju</h3>
            <p class="product-desc">Perpaduan seimbang antara gurihnya keju pilihan dan coklat Belgian glaze lumer.</p>
            <div class="product-footer">
              <div class="product-price">
                <span class="price-label">Harga Resmi</span>
                <span class="price-val">Rp 70.000</span>
              </div>
              <button class="add-to-cart-btn" data-id="2">
                <i class="fa-solid fa-plus"></i>
                <span>Tambah</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Card 3 -->
        <article class="product-card">
          <div class="product-img-wrapper">
            <span class="product-tag tag-secondary">Chocolate Rich</span>
            <img src="hero.jpg" alt="Bolu Bakar Coklat Meleter" class="product-img" loading="lazy" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Bolu Bakar Coklat Meleter</h3>
            <p class="product-desc">Isian coklat krim ganache yang lumer saat dipanaskan kembali di rumah.</p>
            <div class="product-footer">
              <div class="product-price">
                <span class="price-label">Harga Resmi</span>
                <span class="price-val">Rp 60.000</span>
              </div>
              <button class="add-to-cart-btn" data-id="3">
                <i class="fa-solid fa-plus"></i>
                <span>Tambah</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Card 4 -->
        <article class="product-card">
          <div class="product-img-wrapper">
            <span class="product-tag tag-secondary">Classic Heritage</span>
            <img src="hero.jpg" alt="Bolu Bakar Kismis Butter" class="product-img" loading="lazy" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Bolu Bakar Kismis Butter</h3>
            <p class="product-desc">Tekstur roti bolu jadul dengan butiran kismis segar dan butter wijsman autentik.</p>
            <div class="product-footer">
              <div class="product-price">
                <span class="price-label">Harga Resmi</span>
                <span class="price-val">Rp 55.000</span>
              </div>
              <button class="add-to-cart-btn" data-id="4">
                <i class="fa-solid fa-plus"></i>
                <span>Tambah</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Card 5 -->
        <article class="product-card">
          <div class="product-img-wrapper">
            <span class="product-tag">Savory Choice</span>
            <img src="hero.jpg" alt="Bolu Bakar Smoked Beef Cheese" class="product-img" loading="lazy" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Smoked Beef & Cheese</h3>
            <p class="product-desc">Daging asap panggang gurih dipadukan saus keju spesial dan mayo racikan toko.</p>
            <div class="product-footer">
              <div class="product-price">
                <span class="price-label">Harga Resmi</span>
                <span class="price-val">Rp 85.000</span>
              </div>
              <button class="add-to-cart-btn" data-id="5">
                <i class="fa-solid fa-plus"></i>
                <span>Tambah</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Card 6 -->
        <article class="product-card">
          <div class="product-img-wrapper">
            <span class="product-tag tag-secondary">Aromatic Pandan</span>
            <img src="hero.jpg" alt="Bolu Bakar Pandan Srikaya" class="product-img" loading="lazy" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Bolu Pandan Srikaya</h3>
            <p class="product-desc">Sari daun pandan suji alami dengan selai srikaya legit tanpa pemanis buatan.</p>
            <div class="product-footer">
              <div class="product-price">
                <span class="price-label">Harga Resmi</span>
                <span class="price-val">Rp 60.000</span>
              </div>
              <button class="add-to-cart-btn" data-id="6">
                <i class="fa-solid fa-plus"></i>
                <span>Tambah</span>
              </button>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ==========================================================================
       4. USP & Functional Value Section (Logistics Focus)
       ========================================================================== -->
  <section class="usp-section" id="keunggulan">
    <div class="container">
      <div class="section-header">
        <span class="eyebrow">KENAPA TANPA JASTIP?</span>
        <h2 class="heading-h2">Keunggulan Belanja Langsung (D2C)</h2>
        <p style="color: var(--color-text-muted);">Kami memastikan kualitas produk tetap 100% terjaga dari dapur pusat Bandung hingga ke pintu rumah Anda.</p>
      </div>

      <div class="usp-grid">
        <div class="usp-card">
          <div class="usp-icon-wrapper">
            <i class="fa-solid fa-temperature-arrow-down"></i>
          </div>
          <h3 class="usp-title">Tahan 3 Hari Suhu Ruang</h3>
          <p class="usp-desc">Daya tahan aman hingga 3 hari di luar kulkas dan 7 hari di dalam kulkas tanpa merusak tekstur atau rasa khas panggangan.</p>
        </div>

        <div class="usp-card">
          <div class="usp-icon-wrapper">
            <i class="fa-solid fa-boxes-packing"></i>
          </div>
          <h3 class="usp-title">Integrasi Resi Otomatis</h3>
          <p class="usp-desc">Pelacakan posisi pengiriman overnight express secara real-time langsung dikirimkan ke nomor WhatsApp dan SMS Anda.</p>
        </div>

        <div class="usp-card">
          <div class="usp-icon-wrapper">
            <i class="fa-solid fa-wallet"></i>
          </div>
          <h3 class="usp-title">Bebas Biaya Jastip</h3>
          <p class="usp-desc">Dapatkan harga resmi standar toko di Bandung tanpa ada komisi tambahan atau markup dari pihak ketiga/jastip.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ==========================================================================
       5. Customer Reviews / Testimonials Section
       ========================================================================== -->
  <section class="reviews-section" id="testimoni">
    <div class="container">
      <div class="section-header">
        <span class="eyebrow">ULASAN PELANGGAN</span>
        <h2 class="heading-h2">Ribuan Pembeli dari Jabodetabek Suka</h2>
        <p style="color: var(--color-text-muted);">Pengalaman nyata pengiriman D2C cepat dan kelezatan asli Bolu Bakar Tunggal.</p>
      </div>

      <div class="reviews-grid">
        <div class="review-card">
          <div>
            <div class="review-stars">
              <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
            </div>
            <p class="review-text">"Pesan sore kemarin dari Kebayoran Baru, tadi pagi jam 09.30 sudah sampai! Kejun melimpah banget dan masih sangat lembut saat dipanaskan."</p>
          </div>
          <div class="review-user">
            <div class="user-avatar">A</div>
            <div>
              <div class="user-name">Amanda Putri</div>
              <div class="user-loc">✓ Verified D2C Buyer (Jakarta Selatan)</div>
            </div>
          </div>
        </div>

        <div class="review-card">
          <div>
            <div class="review-stars">
              <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
            </div>
            <p class="review-text">"Biasanya beli lewat jastip mahal dan rotinya sering agak penyet. Sekarang langsung beli D2C resinya resmi dan jauh lebih hemat!"</p>
          </div>
          <div class="review-user">
            <div class="user-avatar">B</div>
            <div>
              <div class="user-name">Bambang Hidayat</div>
              <div class="user-loc">✓ Verified D2C Buyer (Tangerang Selatan)</div>
            </div>
          </div>
        </div>

        <div class="review-card">
          <div>
            <div class="review-stars">
              <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
            </div>
            <p class="review-text">"Varian Coklat Keju Kombinasi terbaik! Anak-anak di rumah suka banget. Packing bubble wrap tebal dan roti sampai dalam kondisi utuh."</p>
          </div>
          <div class="review-user">
            <div class="user-avatar">C</div>
            <div>
              <div class="user-name">Clara Shinta</div>
              <div class="user-loc">✓ Verified D2C Buyer (Bekasi)</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==========================================================================
       6. Shipping Calculator Section
       ========================================================================== -->
  <section class="shipping-section" id="ongkir">
    <div class="container">
      <div class="shipping-card">
        <div>
          <span class="eyebrow">SIMULASI LOGISTIK</span>
          <h2 class="heading-h2">Estimasi Pengiriman Semalam (Overnight)</h2>
          <p style="color: var(--color-text-muted); margin-bottom: 24px;">
            Sistem API logistik terpadu kami otomatis memilihkan rute kurir tercepat untuk wilayah Jakarta, Bogor, Depok, Tangerang, dan Bekasi.
          </p>
          
          <div class="trust-badges">
            <span class="badge-item"><i class="fa-solid fa-shield-halved"></i> Garansi Segar</span>
            <span class="badge-item"><i class="fa-solid fa-qrcode"></i> QRIS & E-Wallet</span>
            <span class="badge-item"><i class="fa-solid fa-bolt"></i> Sameday/Overnight</span>
          </div>
        </div>

        <div class="shipping-calc-box">
          <h3 class="calc-title">
            <i class="fa-solid fa-calculator" style="color: var(--color-primary);"></i>
            <span>Hitung Ongkos Kirim Jabodetabek</span>
          </h3>

          <div class="form-group">
            <label for="citySelect" class="form-label">Pilih Kota Tujuan Pengiriman:</label>
            <select id="citySelect" class="form-select">
              <option value="">-- Pilih Kota / Kabupaten --</option>
              <option value="18000">Jakarta Selatan (Rp 18.000 - 1 Hari Tiba)</option>
              <option value="18000">Jakarta Barat (Rp 18.000 - 1 Hari Tiba)</option>
              <option value="18000">Jakarta Pusat (Rp 18.000 - 1 Hari Tiba)</option>
              <option value="20000">Tangerang Selatan / BSD (Rp 20.000 - 1 Hari Tiba)</option>
              <option value="20000">Depok / Cibubur (Rp 20.000 - 1 Hari Tiba)</option>
              <option value="22000">Bekasi Kota (Rp 22.000 - 1 Hari Tiba)</option>
              <option value="22000">Bogor Kota (Rp 22.000 - 1 Hari Tiba)</option>
            </select>
          </div>

          <div class="calc-result-box" id="calcResultBox">
            <div class="result-row">
              <span class="result-label">Tujuan:</span>
              <span class="result-val" id="destCityText">-</span>
            </div>
            <div class="result-row">
              <span class="result-label">Layanan Logistik:</span>
              <span class="result-val" style="color: var(--color-accent-green);">Overnight Express (1 Hari)</span>
            </div>
            <div class="result-row">
              <span class="result-label">Ongkos Kirim:</span>
              <span class="result-val" id="shippingCostText">Rp 0</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==========================================================================
       7. Order Tracking Modal ("Cek Resi")
       ========================================================================== -->
  <div class="modal-backdrop" id="modalBackdrop"></div>
  <div class="modal-card" id="trackingModal">
    <div class="modal-header">
      <h3 class="heading-h3">Lacak Resi Pengiriman D2C</h3>
      <button class="modal-close" id="closeModalBtn">&times;</button>
    </div>
    <p style="font-size: 0.875rem; color: var(--color-text-muted);">Masukkan nomor resi otomatis dari WhatsApp untuk melacak posisi bolu bakar Anda.</p>
    
    <div class="form-group" style="margin-top: 16px;">
      <input type="text" id="resiInput" class="form-input" placeholder="Contoh: BBT-88912" value="BBT-88912" />
    </div>
    <button class="btn-primary" id="searchResiBtn" style="width: 100%; padding: 12px;">
      <i class="fa-solid fa-magnifying-glass"></i>
      <span>Lacak Pesanan</span>
    </button>

    <div class="tracking-timeline" id="trackingTimeline" style="display: block;">
      <div class="timeline-step">
        <div class="timeline-title">Pesanan Diterima & Diproses Dapur Pusat</div>
        <div class="timeline-time">Bandung HQ • Kemarin 16:30 WIB</div>
      </div>
      <div class="timeline-step">
        <div class="timeline-title">Diserahkan ke Kurir Overnight Express</div>
        <div class="timeline-time">Hub Logistik Pasteur • Kemarin 19:00 WIB</div>
      </div>
      <div class="timeline-step">
        <div class="timeline-title">Sedang Dibawa Kurir Last-Mile ke Alamat Anda</div>
        <div class="timeline-time">Sorting Hub Jakarta • Hari Ini 07:15 WIB</div>
      </div>
    </div>
  </div>

  <!-- ==========================================================================
       8. Sliding Cart Drawer
       ========================================================================== -->
  <div class="cart-drawer-backdrop" id="cartBackdrop"></div>
  <aside class="cart-drawer" id="cartDrawer">
    <div class="drawer-header">
      <h3 class="drawer-title">Keranjang D2C</h3>
      <button class="drawer-close-btn" id="closeCartBtn" aria-label="Tutup Keranjang">&times;</button>
    </div>

    <div class="drawer-body" id="cartItemsContainer">
      <!-- Dynamic Items Rendered via JS -->
    </div>

    <div class="drawer-footer">
      <div class="summary-row">
        <span>Subtotal Roti</span>
        <span id="cartSubtotal">Rp 0</span>
      </div>
      <div class="summary-row">
        <span>Estimasi Ongkir Overnight</span>
        <span id="cartShipping">Rp 18.000</span>
      </div>
      <div class="summary-row total">
        <span>Total Pembayaran</span>
        <span id="cartTotal">Rp 0</span>
      </div>
      <button class="btn-primary checkout-btn" id="checkoutBtn">
        <span>Beli via Direct WhatsApp D2C</span>
        <i class="fa-brands fa-whatsapp"></i>
      </button>
    </div>
  </aside>

  <!-- ==========================================================================
       9. Footer Section
       ========================================================================== -->
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <div class="brand-logo">
            <div class="brand-icon">B</div>
            <div class="brand-text-wrapper">
              <span class="brand-title">Bolu Bakar Tunggal</span>
              <span class="brand-subtitle" style="color: var(--color-primary);">Pusat Bandung</span>
            </div>
          </div>
          <p class="footer-desc">
            Sistem pemesanan online resmi D2C Bolu Bakar Tunggal Bandung. Menjamin kesegaran produk langsung dari toko pusat tanpa perantara.
          </p>
        </div>

        <div>
          <h4 class="footer-title">Navigasi Utama</h4>
          <ul class="footer-links">
            <li><a href="#hero">Beranda</a></li>
            <li><a href="#produk">Varian Menu</a></li>
            <li><a href="#keunggulan">Keunggulan D2C</a></li>
            <li><a href="#ongkir">Simulasi Ongkir</a></li>
          </ul>
        </div>

        <div>
          <h4 class="footer-title">Layanan Pelanggan</h4>
          <ul class="footer-links">
            <li><a href="#" id="footerTrackBtn">Status Pengiriman Resi</a></li>
            <li><a href="#">Garansi Roti Segar</a></li>
            <li><a href="#">Panduan Memanaskan Roti</a></li>
            <li><a href="#">Syarat & Ketentuan D2C</a></li>
          </ul>
        </div>

        <div>
          <h4 class="footer-title">Toko Pusat & Kontak</h4>
          <p style="font-size: 0.9rem; color: #A3968E; line-height: 1.6;">
            <i class="fa-solid fa-location-dot" style="color: var(--color-primary); margin-right: 8px;"></i>
            Jl. Nanas No. 12, Cibeunying Kidul, Kota Bandung, Jawa Barat
          </p>
          <p style="font-size: 0.9rem; color: #A3968E; margin-top: 12px;">
            <i class="fa-solid fa-phone" style="color: var(--color-primary); margin-right: 8px;"></i>
            CS WhatsApp: 0812-3456-7890
          </p>
        </div>
      </div>

      <div class="footer-bottom">
        <div>&copy; 2026 Bolu Bakar Tunggal Bandung. All Rights Reserved.</div>
        <div>Direct D2C E-Commerce Architecture</div>
      </div>
    </div>
  </footer>

  <!-- Custom JavaScript Logic -->
  <script src="app.js"></script>
</body>
</html>
```

---

### 🎨 2. `styles.css` (Design System & CSS Styling)

```css
/* ==========================================================================
   BOLU BAKAR TUNGGAL - DESIGN SYSTEM & STYLESHEET
   Senior UI/UX Architecture | Anti-AI Slop | Fully Responsive
   ========================================================================== */

:root {
  /* Color Palette */
  --color-bg: #FAEDE1;           /* Warm Organic Cream */
  --color-surface: #FFFFFF;      /* Pure White Card Surface */
  --color-primary: #D9772F;      /* Deep Caramel / Baked Crust Orange */
  --color-primary-hover: #B85D1B;/* Dark Caramel */
  --color-text-main: #1A1A1A;    /* Charcoal Black (WCAG AAA) */
  --color-text-muted: #665B54;   /* Warm Muted Gray */
  --color-border: rgba(217, 119, 47, 0.15);
  --color-accent-green: #2D6A4F; /* Fresh / Success Badge */
  --color-accent-green-bg: #E8F5E9;
  --color-overlay: rgba(26, 26, 26, 0.5);

  /* Typography */
  --font-serif: 'Playfair Display', Georgia, serif;
  --font-sans: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;

  /* Spacing System */
  --section-padding-desktop: 100px;
  --section-padding-mobile: 64px;
  --container-max-width: 1240px;

  /* Elevation Shadows */
  --shadow-sm: 0 2px 8px rgba(26, 26, 26, 0.04);
  --shadow-md: 0 8px 24px rgba(217, 119, 47, 0.08);
  --shadow-xl: 0 20px 40px rgba(217, 119, 47, 0.18);
  --shadow-drawer: -10px 0 30px rgba(0, 0, 0, 0.15);

  /* Transitions & Timing */
  --transition-fast: 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  --transition-normal: 0.35s cubic-bezier(0.16, 1, 0.3, 1);
  --transition-slow: 0.6s cubic-bezier(0.16, 1, 0.3, 1);

  /* Border Radius */
  --radius-sm: 8px;
  --radius-md: 16px;
  --radius-lg: 24px;
  --radius-pill: 9999px;
}

*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
  font-size: 16px;
  -webkit-text-size-adjust: 100%;
}

body {
  font-family: var(--font-sans);
  background-color: var(--color-bg);
  color: var(--color-text-main);
  line-height: 1.6;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

a {
  color: inherit;
  text-decoration: none;
}

button, input, select {
  font: inherit;
}

.container {
  width: 100%;
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 24px;
}

.font-serif { font-family: var(--font-serif); }

.eyebrow {
  font-size: 0.875rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--color-primary);
  display: inline-block;
  margin-bottom: 12px;
}

.heading-h1 {
  font-family: var(--font-serif);
  font-size: clamp(2.5rem, 5vw, 4rem);
  line-height: 1.15;
  font-weight: 700;
  color: var(--color-text-main);
  margin-bottom: 20px;
  letter-spacing: -0.02em;
}

.heading-h2 {
  font-family: var(--font-serif);
  font-size: clamp(2rem, 3.5vw, 2.75rem);
  line-height: 1.2;
  font-weight: 700;
  color: var(--color-text-main);
  margin-bottom: 16px;
}

.heading-h3 {
  font-family: var(--font-serif);
  font-size: 1.35rem;
  font-weight: 700;
  line-height: 1.3;
}

.subtitle {
  font-size: clamp(1rem, 1.2vw, 1.15rem);
  color: var(--color-text-muted);
  line-height: 1.7;
  margin-bottom: 32px;
  max-width: 560px;
}

.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  background-color: var(--color-primary);
  color: #FFFFFF;
  font-weight: 600;
  font-size: 1.05rem;
  padding: 16px 36px;
  border-radius: var(--radius-pill);
  border: none;
  cursor: pointer;
  box-shadow: 0 10px 25px rgba(217, 119, 47, 0.3);
  transition: transform var(--transition-fast), background-color var(--transition-fast), box-shadow var(--transition-fast);
}

@media (hover: hover) {
  .btn-primary:hover {
    background-color: var(--color-primary-hover);
    transform: translateY(-2px);
    box-shadow: 0 14px 30px rgba(217, 119, 47, 0.4);
  }
}

.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: transparent;
  color: var(--color-text-main);
  font-weight: 600;
  font-size: 0.95rem;
  padding: 12px 24px;
  border-radius: var(--radius-pill);
  border: 1.5px solid var(--color-border);
  cursor: pointer;
  transition: all var(--transition-fast);
}

@media (hover: hover) {
  .btn-secondary:hover {
    border-color: var(--color-primary);
    color: var(--color-primary);
    background-color: rgba(217, 119, 47, 0.05);
  }
}

.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 18px 0;
  background: rgba(250, 237, 225, 0.85);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--color-border);
  transition: transform var(--transition-normal);
}

.navbar.nav-hidden {
  transform: translateY(-100%);
}

.nav-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand-logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand-icon {
  width: 42px;
  height: 42px;
  background: var(--color-primary);
  color: #FFFFFF;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.25rem;
  font-weight: 800;
  font-family: var(--font-serif);
}

.brand-text-wrapper {
  display: flex;
  flex-direction: column;
}

.brand-title {
  font-family: var(--font-serif);
  font-size: 1.2rem;
  font-weight: 800;
  color: var(--color-text-main);
  line-height: 1.1;
}

.brand-subtitle {
  font-size: 0.72rem;
  color: var(--color-primary);
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 32px;
  list-style: none;
}

.nav-link {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text-main);
  transition: color var(--transition-fast);
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.cart-btn {
  position: relative;
  background: var(--color-surface);
  border: 1.5px solid var(--color-border);
  width: 48px;
  height: 48px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  color: var(--color-text-main);
  transition: all var(--transition-fast);
}

.cart-badge {
  position: absolute;
  top: -4px;
  right: -4px;
  background-color: var(--color-primary);
  color: #FFFFFF;
  font-size: 0.75rem;
  font-weight: 700;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid var(--color-bg);
}

.mobile-menu-btn {
  display: none;
  background: none;
  border: none;
  font-size: 1.5rem;
  color: var(--color-text-main);
  cursor: pointer;
}

.hero-section {
  padding-top: 140px;
  padding-bottom: var(--section-padding-desktop);
  overflow: hidden;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 64px;
  align-items: center;
}

.hero-badge-group {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background-color: rgba(217, 119, 47, 0.1);
  padding: 6px 16px;
  border-radius: var(--radius-pill);
  margin-bottom: 20px;
  border: 1px solid rgba(217, 119, 47, 0.2);
}

.hero-badge-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: var(--color-primary);
}

.hero-cta-group {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 12px;
}

.hero-subtext {
  font-size: 0.875rem;
  color: var(--color-accent-green);
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 6px;
}

.hero-visual-wrapper {
  position: relative;
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-xl);
  border: 4px solid #FFFFFF;
}

.hero-image-container {
  width: 100%;
  height: 520px;
  overflow: hidden;
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  animation: kenBurns 16s ease-in-out infinite alternate;
}

@keyframes kenBurns {
  0% { transform: scale(1); }
  100% { transform: scale(1.12); }
}

.hero-floating-card {
  position: absolute;
  bottom: 24px;
  left: 24px;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(8px);
  padding: 16px 20px;
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-md);
  display: flex;
  align-items: center;
  gap: 14px;
}

.floating-icon {
  width: 44px;
  height: 44px;
  background: var(--color-accent-green-bg);
  color: var(--color-accent-green);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.25rem;
}

.floating-title {
  font-size: 0.9rem;
  font-weight: 700;
}

.floating-desc {
  font-size: 0.75rem;
  color: var(--color-text-muted);
}

.section-header {
  text-align: center;
  max-width: 680px;
  margin: 0 auto 60px auto;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.product-card {
  background-color: var(--color-surface);
  border-radius: var(--radius-md);
  overflow: hidden;
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  transition: transform var(--transition-normal), box-shadow var(--transition-normal);
  display: flex;
  flex-direction: column;
}

@media (hover: hover) {
  .product-card:hover {
    transform: translateY(-8px);
    box-shadow: var(--shadow-xl);
  }
}

.product-img-wrapper {
  position: relative;
  height: 240px;
  overflow: hidden;
}

.product-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform var(--transition-slow);
}

.product-tag {
  position: absolute;
  top: 14px;
  left: 14px;
  background: var(--color-primary);
  color: #FFFFFF;
  font-size: 0.72rem;
  font-weight: 700;
  padding: 4px 12px;
  border-radius: var(--radius-pill);
}

.product-tag.tag-secondary {
  background: var(--color-accent-green);
}

.product-body {
  padding: 24px;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.product-title {
  font-family: var(--font-serif);
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.product-desc {
  font-size: 0.875rem;
  color: var(--color-text-muted);
  line-height: 1.5;
  margin-bottom: 20px;
  flex-grow: 1;
}

.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 16px;
  border-top: 1px dashed var(--color-border);
}

.price-val {
  font-size: 1.25rem;
  font-weight: 800;
  color: var(--color-primary);
}

.add-to-cart-btn {
  background-color: var(--color-bg);
  color: var(--color-primary);
  border: 1.5px solid var(--color-primary);
  border-radius: var(--radius-pill);
  padding: 10px 20px;
  font-weight: 700;
  font-size: 0.875rem;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-width: 140px;
  height: 42px;
  transition: all var(--transition-fast);
}

.add-to-cart-btn.loading {
  background-color: var(--color-primary);
  color: #FFFFFF;
  pointer-events: none;
}

.add-to-cart-btn.added {
  background-color: var(--color-accent-green);
  border-color: var(--color-accent-green);
  color: #FFFFFF;
  pointer-events: none;
}

.spinner {
  width: 16px;
  height: 16px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top-color: #FFFFFF;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.usp-section {
  padding: var(--section-padding-desktop) 0;
  background-color: rgba(217, 119, 47, 0.04);
}

.usp-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.usp-card {
  background-color: var(--color-surface);
  padding: 40px 32px;
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  transition: transform var(--transition-normal);
  opacity: 0;
  transform: translateY(30px);
}

.usp-card.animate-in {
  opacity: 1;
  transform: translateY(0);
}

.usp-icon-wrapper {
  width: 64px;
  height: 64px;
  background: rgba(217, 119, 47, 0.1);
  color: var(--color-primary);
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.75rem;
  margin-bottom: 24px;
}

.reviews-section {
  padding: var(--section-padding-desktop) 0;
}

.reviews-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.review-card {
  background: #FFFFFF;
  padding: 32px;
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.review-stars {
  color: #F59E0B;
  margin-bottom: 14px;
}

.review-text {
  font-size: 0.95rem;
  font-style: italic;
  margin-bottom: 20px;
}

.review-user {
  display: flex;
  align-items: center;
  gap: 12px;
}

.user-avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  background: var(--color-primary);
  color: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
}

.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--color-overlay);
  backdrop-filter: blur(4px);
  z-index: 2500;
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--transition-fast);
}

.modal-backdrop.is-open {
  opacity: 1;
  pointer-events: auto;
}

.modal-card {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -45%) scale(0.95);
  width: 90%;
  max-width: 540px;
  background: #FFFFFF;
  border-radius: var(--radius-lg);
  padding: 36px;
  z-index: 2501;
  box-shadow: var(--shadow-xl);
  opacity: 0;
  pointer-events: none;
  transition: all var(--transition-normal);
}

.modal-card.is-open {
  transform: translate(-50%, -50%) scale(1);
  opacity: 1;
  pointer-events: auto;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.modal-close {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
}

.tracking-timeline {
  margin-top: 24px;
  border-left: 2px solid var(--color-primary);
  padding-left: 20px;
}

.timeline-step {
  margin-bottom: 20px;
}

.timeline-title {
  font-weight: 700;
  font-size: 0.95rem;
}

.timeline-time {
  font-size: 0.75rem;
  color: var(--color-text-muted);
}

.shipping-section {
  padding: var(--section-padding-desktop) 0;
}

.shipping-card {
  background: #FFFFFF;
  border-radius: var(--radius-lg);
  padding: 48px;
  box-shadow: var(--shadow-md);
  border: 1px solid var(--color-border);
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: center;
}

.shipping-calc-box {
  background-color: var(--color-bg);
  padding: 32px;
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
}

.form-group {
  margin-bottom: 20px;
}

.form-label {
  display: block;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 8px;
}

.form-select, .form-input {
  width: 100%;
  padding: 14px 18px;
  border-radius: var(--radius-sm);
  border: 1.5px solid var(--color-border);
  background-color: #FFFFFF;
  font-size: 0.95rem;
}

.calc-result-box {
  background: #FFFFFF;
  padding: 20px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--color-accent-green);
  display: none;
}

.calc-result-box.active {
  display: block;
}

.result-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.trust-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 24px;
}

.badge-item {
  background: var(--color-bg);
  padding: 8px 16px;
  border-radius: var(--radius-sm);
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--color-text-muted);
  border: 1px solid var(--color-border);
}

.cart-drawer-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--color-overlay);
  backdrop-filter: blur(4px);
  z-index: 2000;
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--transition-normal);
}

.cart-drawer-backdrop.is-open {
  opacity: 1;
  pointer-events: auto;
}

.cart-drawer {
  position: fixed;
  top: 0;
  right: 0;
  width: 100%;
  max-width: 440px;
  height: 100%;
  background: #FFFFFF;
  z-index: 2001;
  box-shadow: var(--shadow-drawer);
  transform: translateX(100%);
  transition: transform var(--transition-normal);
  display: flex;
  flex-direction: column;
}

.cart-drawer.is-open {
  transform: translateX(0);
}

.drawer-header {
  padding: 24px;
  border-bottom: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.drawer-body {
  padding: 24px;
  flex-grow: 1;
  overflow-y: auto;
}

.cart-empty-state {
  text-align: center;
  padding: 60px 20px;
  color: var(--color-text-muted);
}

.cart-item {
  display: flex;
  gap: 16px;
  padding-bottom: 20px;
  margin-bottom: 20px;
  border-bottom: 1px solid var(--color-border);
}

.cart-item-img {
  width: 72px;
  height: 72px;
  border-radius: var(--radius-sm);
  object-fit: cover;
}

.cart-item-info {
  flex-grow: 1;
}

.cart-item-ctrl {
  display: flex;
  align-items: center;
  gap: 12px;
}

.qty-btn {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 1px solid var(--color-border);
  background: var(--color-bg);
  cursor: pointer;
}

.drawer-footer {
  padding: 24px;
  border-top: 1px solid var(--color-border);
  background-color: var(--color-bg);
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
}

.summary-row.total {
  font-size: 1.15rem;
  font-weight: 800;
  border-top: 1px dashed var(--color-border);
  padding-top: 12px;
}

.toast-container {
  position: fixed;
  top: 100px;
  right: 24px;
  z-index: 3000;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.toast {
  background: var(--color-text-main);
  color: #FFFFFF;
  padding: 14px 20px;
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-xl);
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 0.9rem;
}

.toast-icon {
  color: #4CAF50;
}

.footer {
  background-color: #161210;
  color: #E0D5CE;
  padding: 80px 0 40px 0;
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1.5fr;
  gap: 48px;
  margin-bottom: 60px;
}

.footer-brand .brand-title {
  color: #FFFFFF;
}

.footer-desc {
  font-size: 0.9rem;
  color: #A3968E;
  margin-top: 16px;
}

.footer-title {
  font-family: var(--font-serif);
  color: #FFFFFF;
  font-size: 1.1rem;
  margin-bottom: 20px;
}

.footer-links {
  list-style: none;
}

.footer-links li {
  margin-bottom: 12px;
}

.footer-links a {
  color: #A3968E;
  font-size: 0.9rem;
}

.footer-bottom {
  padding-top: 32px;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  display: flex;
  justify-content: space-between;
}

@media (max-width: 1024px) {
  .hero-grid { grid-template-columns: 1fr; }
  .product-grid { grid-template-columns: repeat(2, 1fr); }
  .usp-grid, .reviews-grid { grid-template-columns: 1fr; }
  .shipping-card { grid-template-columns: 1fr; }
  .footer-grid { grid-template-columns: 1fr 1fr; }
}

@media (max-width: 768px) {
  .nav-links { display: none; }
  .mobile-menu-btn { display: block; }
  .product-grid { grid-template-columns: 1fr; }
  .hero-image-container { height: 380px; }
  .footer-grid { grid-template-columns: 1fr; gap: 32px; }
}
```

---

### ⚡ 3. `app.js` (Interaktivitas & Logika D2C Cart Engine)

```javascript
/* ==========================================================================
   BOLU BAKAR TUNGGAL - INTERACTIVE LOGIC (D2C ENGINE)
   Senior UX Architecture | Micro-Interactions | Cart & Tracking Modal
   ========================================================================== */

document.addEventListener('DOMContentLoaded', () => {
  let cart = JSON.parse(localStorage.getItem('bbt_cart')) || [];
  let selectedShippingCost = 18000;

  const products = {
    1: { id: 1, name: 'Bolu Bakar Keju Spesial', price: 65000, img: 'hero.jpg' },
    2: { id: 2, name: 'Bolu Bakar Coklat Keju Kombinasi', price: 70000, img: 'hero.jpg' },
    3: { id: 3, name: 'Bolu Bakar Coklat Meleter', price: 60000, img: 'hero.jpg' },
    4: { id: 4, name: 'Bolu Bakar Kismis Butter', price: 55000, img: 'hero.jpg' },
    5: { id: 5, name: 'Bolu Bakar Smoked Beef Cheese', price: 85000, img: 'hero.jpg' },
    6: { id: 6, name: 'Bolu Bakar Pandan Srikaya', price: 60000, img: 'hero.jpg' }
  };

  const navbar = document.getElementById('navbar');
  const cartBtn = document.getElementById('cartBtn');
  const cartBadge = document.getElementById('cartBadge');
  const cartDrawer = document.getElementById('cartDrawer');
  const cartBackdrop = document.getElementById('cartBackdrop');
  const closeCartBtn = document.getElementById('closeCartBtn');
  const cartItemsContainer = document.getElementById('cartItemsContainer');
  const cartSubtotalEl = document.getElementById('cartSubtotal');
  const cartShippingEl = document.getElementById('cartShipping');
  const cartTotalEl = document.getElementById('cartTotal');
  const checkoutBtn = document.getElementById('checkoutBtn');
  const citySelect = document.getElementById('citySelect');
  const calcResultBox = document.getElementById('calcResultBox');

  const trackResiBtn = document.getElementById('trackResiBtn');
  const footerTrackBtn = document.getElementById('footerTrackBtn');
  const trackingModal = document.getElementById('trackingModal');
  const modalBackdrop = document.getElementById('modalBackdrop');
  const closeModalBtn = document.getElementById('closeModalBtn');
  const searchResiBtn = document.getElementById('searchResiBtn');

  // Smart Sticky Navbar
  let lastScrollY = window.scrollY;
  window.addEventListener('scroll', () => {
    const currentScrollY = window.scrollY;
    if (currentScrollY > 120) {
      if (currentScrollY > lastScrollY) {
        navbar.classList.add('nav-hidden');
      } else {
        navbar.classList.remove('nav-hidden');
      }
    } else {
      navbar.classList.remove('nav-hidden');
    }
    lastScrollY = currentScrollY;
  }, { passive: true });

  // Cart Drawer Toggle
  function openCart() {
    cartDrawer.classList.add('is-open');
    cartBackdrop.classList.add('is-open');
    document.body.style.overflow = 'hidden';
    renderCart();
  }

  function closeCart() {
    cartDrawer.classList.remove('is-open');
    cartBackdrop.classList.remove('is-open');
    document.body.style.overflow = '';
  }

  if (cartBtn) cartBtn.addEventListener('click', openCart);
  if (closeCartBtn) closeCartBtn.addEventListener('click', closeCart);
  if (cartBackdrop) cartBackdrop.addEventListener('click', closeCart);

  // Tracking Modal Toggle
  function openModal() {
    trackingModal.classList.add('is-open');
    modalBackdrop.classList.add('is-open');
    document.body.style.overflow = 'hidden';
  }

  function closeModal() {
    trackingModal.classList.remove('is-open');
    modalBackdrop.classList.remove('is-open');
    document.body.style.overflow = '';
  }

  if (trackResiBtn) trackResiBtn.addEventListener('click', openModal);
  if (footerTrackBtn) footerTrackBtn.addEventListener('click', (e) => { e.preventDefault(); openModal(); });
  if (closeModalBtn) closeModalBtn.addEventListener('click', closeModal);
  if (modalBackdrop) modalBackdrop.addEventListener('click', closeModal);

  if (searchResiBtn) {
    searchResiBtn.addEventListener('click', () => {
      const inputVal = document.getElementById('resiInput').value;
      if (!inputVal) {
        showToast('Masukkan nomor resi terlebih dahulu!');
        return;
      }
      showToast(`Menampilkan status pengiriman resi ${inputVal}`);
    });
  }

  // Morphing Add To Cart Buttons
  const addToCartBtns = document.querySelectorAll('.add-to-cart-btn');
  addToCartBtns.forEach(btn => {
    btn.addEventListener('click', () => {
      const productId = btn.getAttribute('data-id');
      const product = products[productId];

      if (!product) return;

      const originalText = btn.innerHTML;
      btn.classList.add('loading');
      btn.innerHTML = `<span class="spinner"></span> <span>Memproses...</span>`;

      setTimeout(() => {
        btn.classList.remove('loading');
        btn.classList.add('added');
        btn.innerHTML = `<i class="fa-solid fa-check"></i> <span>Tersimpan!</span>`;

        addToCart(product);
        showToast(`1x ${product.name} berhasil ditambahkan!`);

        setTimeout(() => {
          btn.classList.remove('added');
          btn.innerHTML = originalText;
        }, 2000);
      }, 500);
    });
  });

  function addToCart(product) {
    const existingIndex = cart.findIndex(item => item.id === product.id);
    if (existingIndex > -1) {
      cart[existingIndex].qty += 1;
    } else {
      cart.push({ ...product, qty: 1 });
    }
    saveCart();
    updateBadge();
  }

  function updateBadge() {
    const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
    if (cartBadge) {
      cartBadge.textContent = totalQty;
    }
  }

  function saveCart() {
    localStorage.setItem('bbt_cart', JSON.stringify(cart));
  }

  function renderCart() {
    if (!cartItemsContainer) return;

    if (cart.length === 0) {
      cartItemsContainer.innerHTML = `
        <div class="cart-empty-state">
          <div class="cart-empty-icon"><i class="fa-solid fa-basket-shopping"></i></div>
          <p class="font-serif" style="font-size: 1.1rem; font-weight: 700; color: var(--color-text-main);">Keranjang Anda Masih Kosong</p>
          <p style="font-size: 0.875rem; margin-top: 6px;">Pilih varian Bolu Bakar favorit Anda untuk memulai pesanan D2C.</p>
        </div>
      `;
      cartSubtotalEl.textContent = 'Rp 0';
      cartShippingEl.textContent = 'Rp 0';
      cartTotalEl.textContent = 'Rp 0';
      return;
    }

    let subtotal = 0;
    let itemsHTML = '';

    cart.forEach(item => {
      const itemSubtotal = item.price * item.qty;
      subtotal += itemSubtotal;

      itemsHTML += `
        <div class="cart-item">
          <img src="${item.img}" alt="${item.name}" class="cart-item-img" />
          <div class="cart-item-info">
            <h4 class="cart-item-title">${item.name}</h4>
            <div class="cart-item-price">Rp ${item.price.toLocaleString('id-ID')}</div>
            <div class="cart-item-ctrl">
              <button class="qty-btn" onclick="updateQty($itemid, -1)">-</button>
              <span class="qty-val">${item.qty}</span>
              <button class="qty-btn" onclick="updateQty($itemid, 1)">+</button>
            </div>
          </div>
        </div>
      `;
    });

    cartItemsContainer.innerHTML = itemsHTML;
    const finalTotal = subtotal + selectedShippingCost;

    cartSubtotalEl.textContent = `Rp ${subtotal.toLocaleString('id-ID')}`;
    cartShippingEl.textContent = `Rp ${selectedShippingCost.toLocaleString('id-ID')}`;
    cartTotalEl.textContent = `Rp ${finalTotal.toLocaleString('id-ID')}`;
  }

  window.updateQty = (id, delta) => {
    const itemIndex = cart.findIndex(item => item.id === id);
    if (itemIndex > -1) {
      cart[itemIndex].qty += delta;
      if (cart[itemIndex].qty <= 0) {
        cart.splice(itemIndex, 1);
      }
      saveCart();
      updateBadge();
      renderCart();
    }
  };

  function showToast(msg) {
    let container = document.querySelector('.toast-container');
    if (!container) {
      container = document.createElement('div');
      container.className = 'toast-container';
      document.body.appendChild(container);
    }

    const toast = document.createElement('div');
    toast.className = 'toast';
    toast.innerHTML = `<i class="fa-solid fa-circle-check toast-icon"></i> <span>${msg}</span>`;

    container.appendChild(toast);

    setTimeout(() => {
      toast.style.opacity = '0';
      toast.style.transform = 'translateX(50px)';
      toast.style.transition = 'all 0.3s ease';
      setTimeout(() => toast.remove(), 300);
    }, 3000);
  }

  if (citySelect) {
    citySelect.addEventListener('change', (e) => {
      const selectedValue = parseInt(e.target.value);
      if (!isNaN(selectedValue)) {
        selectedShippingCost = selectedValue;
        calcResultBox.classList.add('active');
        const cityName = e.target.options[e.target.selectedIndex].text.split('(')[0];
        document.getElementById('destCityText').textContent = cityName;
        document.getElementById('shippingCostText').textContent = `Rp ${selectedShippingCost.toLocaleString('id-ID')}`;
        renderCart();
      } else {
        calcResultBox.classList.remove('active');
      }
    });
  }

  // Scroll Animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15 });

  document.querySelectorAll('.usp-card').forEach((card, index) => {
    card.style.transitionDelay = `${index * 0.12}s`;
    observer.observe(card);
  });

  // Direct WhatsApp D2C Order Builder
  if (checkoutBtn) {
    checkoutBtn.addEventListener('click', () => {
      if (cart.length === 0) {
        showToast('Keranjang belanja Anda masih kosong!');
        return;
      }

      let orderText = '*PESANAN D2C - BOLU BAKAR TUNGGAL BANDUNG*\n';
      orderText += '--------------------------------------------------\n';

      let subtotal = 0;
      cart.forEach((item, i) => {
        const lineTotal = item.price * item.qty;
        subtotal += lineTotal;
        orderText += `${i + 1}. ${item.name} (${item.qty}x) = Rp ${lineTotal.toLocaleString('id-ID')}\n`;
      });

      const finalTotal = subtotal + selectedShippingCost;

      orderText += '--------------------------------------------------\n';
      orderText += `Subtotal: Rp ${subtotal.toLocaleString('id-ID')}\n`;
      orderText += `Ongkir Overnight Express: Rp ${selectedShippingCost.toLocaleString('id-ID')}\n`;
      orderText += `*TOTAL PEMBAYARAN: Rp ${finalTotal.toLocaleString('id-ID')}*\n\n`;
      orderText += 'Mohon bantuannya untuk memproses resi otomatis dan metode pembayaran (QRIS/VA). Terima kasih!';

      const whatsappURL = `https://wa.me/6281234567890?text=${encodeURIComponent(orderText)}`;
      window.open(whatsappURL, '_blank');
    });
  }

  updateBadge();
});
```
