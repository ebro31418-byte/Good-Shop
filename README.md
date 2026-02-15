<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Good&amp;Shop — продавец и покупатели</title>
  <!-- Google Fonts & Font Awesome -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #f0f5fb;
      font-family: 'Plus Jakarta Sans', sans-serif;
      padding: 24px 20px;
      color: #1e293b;
    }

    .app-wrapper {
      max-width: 1300px;
      margin: 0 auto;
    }

    /* ------------- ГЛАВНЫЙ ХЕДЕР ------------- */
    .main-header {
      background: linear-gradient(135deg, #0f2b3d, #1b3b4f);
      border-radius: 32px;
      padding: 24px 32px;
      margin-bottom: 32px;
      box-shadow: 0 20px 35px -10px rgba(0, 35, 55, 0.4);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      border: 1px solid rgba(255, 215, 150, 0.2);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 18px;
    }

    .brand-icon {
      background: #fbbf24;
      width: 64px;
      height: 64px;
      border-radius: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 32px;
      color: #0a1c2c;
      box-shadow: 0 12px 18px -8px rgba(0, 0, 0, 0.5);
    }

    .brand-text h1 {
      font-size: 2.5rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: white;
      line-height: 1.1;
      text-shadow: 0 2px 5px rgba(0,0,0,0.2);
    }

    .brand-text .slogan {
      color: rgba(255, 235, 190, 0.9);
      font-weight: 500;
      font-size: 1rem;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .role-panel {
      display: flex;
      align-items: center;
      gap: 20px;
      background: rgba(255,255,255,0.1);
      backdrop-filter: blur(12px);
      padding: 8px 20px;
      border-radius: 60px;
      border: 1px solid rgba(255,215,120,0.3);
    }

    .role-badge {
      display: flex;
      align-items: center;
      gap: 10px;
      color: white;
      font-weight: 600;
      padding: 8px 16px;
      border-radius: 40px;
    }

    .role-badge.seller {
      background: #fbbf24;
      color: #0a1c2c;
    }

    .role-badge.buyer {
      background: #2e7d5e;
    }

    .role-btn {
      background: transparent;
      border: 1px solid rgba(255,255,255,0.3);
      color: white;
      padding: 8px 16px;
      border-radius: 40px;
      cursor: pointer;
      font-weight: 600;
      transition: 0.2s;
    }

    .role-btn:hover {
      background: rgba(255,255,255,0.2);
    }

    .stats-modern {
      background: rgba(255,255,255,0.1);
      backdrop-filter: blur(12px);
      padding: 12px 28px;
      border-radius: 60px;
      border: 1px solid rgba(255,215,120,0.3);
      display: flex;
      gap: 30px;
      color: white;
    }

    .stat-item {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 600;
    }

    .stat-item i {
      color: #fcd34d;
      font-size: 1.3rem;
    }

    /* ------------- ПАНЕЛЬ ЗАГРУЗКИ (ТОЛЬКО ДЛЯ ПРОДАВЦА) ------------- */
    .upload-panel {
      background: rgba(255,255,255,0.75);
      backdrop-filter: blur(16px);
      border-radius: 38px;
      padding: 28px 34px;
      margin-bottom: 36px;
      box-shadow: 0 20px 35px -12px rgba(0, 30, 50, 0.2);
      border: 1px solid rgba(255,255,255,0.7);
      transition: 0.3s;
    }

    .upload-panel.seller-only {
      border: 3px solid #fbbf24;
      background: rgba(255,255,255,0.85);
    }

    .upload-panel.buyer-hidden {
      opacity: 0.7;
      background: rgba(240, 245, 250, 0.5);
    }

    .panel-title {
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 1.5rem;
      font-weight: 700;
      color: #164863;
      margin-bottom: 26px;
    }

    .panel-title i {
      background: #d9eafb;
      padding: 12px;
      border-radius: 20px;
      color: #f59e0b;
    }

    .form-row {
      display: flex;
      flex-wrap: wrap;
      gap: 22px;
      align-items: flex-end;
    }

    .input-group {
      flex: 1 1 200px;
      min-width: 180px;
    }

    .input-group label {
      display: block;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      font-weight: 700;
      color: #3a5e77;
      margin-bottom: 8px;
    }

    .field-with-icon {
      display: flex;
      align-items: center;
      background: white;
      border: 1.5px solid #e2ecf5;
      border-radius: 24px;
      padding: 0.3rem 1.2rem;
      transition: all 0.2s;
      box-shadow: 0 5px 12px rgba(0,0,0,0.02);
    }

    .field-with-icon:focus-within {
      border-color: #fbbf24;
      box-shadow: 0 0 0 5px rgba(251, 191, 36, 0.2);
    }

    .field-with-icon i {
      color: #8ba9c9;
      width: 26px;
      font-size: 1.1rem;
    }

    .field-with-icon input, .field-with-icon select {
      width: 100%;
      border: none;
      background: transparent;
      padding: 12px 0;
      font-size: 1rem;
      font-weight: 500;
      outline: none;
    }

    /* зона фото (ИСПРАВЛЕНО: нормальное отображение превью) */
    .photo-zone {
      flex: 2;
      min-width: 300px;
      background: #ecf5fc;
      border-radius: 30px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 16px;
      border: 2px dashed #b9d4f0;
    }

    .photo-upload-row {
      display: flex;
      align-items: center;
      gap: 16px;
      flex-wrap: wrap;
    }

    .photo-preview-container {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-top: 10px;
    }

    .photo-preview {
      width: 80px;
      height: 80px;
      border-radius: 22px;
      background: #d3e2f5;
      background-size: cover;
      background-position: center;
      border: 3px solid white;
      box-shadow: 0 6px 12px rgba(0,0,0,0.1);
      position: relative;
    }

    .photo-preview .remove-photo {
      position: absolute;
      top: -8px;
      right: -8px;
      background: #ff4444;
      color: white;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 12px;
      border: 2px solid white;
    }

    .photo-actions {
      display: flex;
      gap: 8px;
      flex: 1;
      flex-wrap: wrap;
    }

    .photo-actions .file-label {
      background: #1e3b4f;
      color: white;
      padding: 12px 20px;
      border-radius: 40px;
      font-weight: 600;
      font-size: 0.9rem;
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
      transition: 0.2s;
      border: 1px solid #34657f;
      white-space: nowrap;
    }

    .photo-actions .file-label:hover {
      background: #254f68;
    }

    #fileInput {
      display: none;
    }

    .photo-actions input[type="url"] {
      border: none;
      background: white;
      border-radius: 60px;
      padding: 0 20px;
      font-size: 0.9rem;
      height: 48px;
      min-width: 200px;
      border: 1px solid #b3d1ea;
    }

    .btn-primary {
      background: linear-gradient(145deg, #f59e0b, #fbbf24);
      border: none;
      color: #0a1c2c;
      font-weight: 800;
      padding: 16px 38px;
      border-radius: 50px;
      font-size: 1.1rem;
      display: inline-flex;
      align-items: center;
      gap: 14px;
      cursor: pointer;
      box-shadow: 0 12px 20px -10px #b45309;
      transition: 0.2s;
      border: 1px solid #ffd966;
    }

    .btn-primary:hover:not(:disabled) {
      background: linear-gradient(145deg, #fbbf24, #f59e0b);
      transform: translateY(-3px);
      box-shadow: 0 22px 28px -12px #b45309;
    }

    .btn-primary:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    /* ------------- ВКЛАДКИ ------------- */
    .tabs-container {
      margin: 38px 0 28px;
    }

    .tabs-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      background: white;
      padding: 8px;
      border-radius: 80px;
      box-shadow: 0 8px 20px rgba(0, 30, 50, 0.1);
    }

    .tab-btn {
      border: none;
      background: transparent;
      padding: 14px 28px;
      border-radius: 60px;
      font-weight: 700;
      font-size: 1rem;
      color: #3b5f7a;
      display: flex;
      align-items: center;
      gap: 12px;
      cursor: pointer;
      transition: 0.2s;
    }

    .tab-btn i {
      color: #a6c1db;
    }

    .tab-btn.active {
      background: #1e3b4f;
      color: white;
      box-shadow: 0 6px 12px rgba(0, 40, 60, 0.3);
    }

    .tab-btn.active i {
      color: #fbbf24;
    }

    /* панель управления над сеткой */
    .grid-header-actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 24px 0 20px;
      flex-wrap: wrap;
      gap: 16px;
    }

    .category-badge {
      background: #e7f0fa;
      padding: 10px 28px;
      border-radius: 40px;
      font-weight: 700;
      color: #0e3b4f;
      border-left: 5px solid #fbbf24;
    }

    .clear-btn {
      background: white;
      border: 1px solid #dae9f5;
      padding: 12px 26px;
      border-radius: 50px;
      font-weight: 600;
      color: #4b6a88;
      cursor: pointer;
      transition: 0.2s;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .clear-btn:hover {
      background: #fef3e7;
      border-color: #f5b041;
      color: #a04000;
    }

    /* ------------- СЕТКА ТОВАРОВ ------------- */
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 26px;
    }

    .product-card {
      background: white;
      border-radius: 36px;
      overflow: hidden;
      box-shadow: 0 18px 30px -12px rgba(0, 30, 50, 0.15);
      transition: all 0.25s ease;
      border: 1px solid #e5f0fc;
      display: flex;
      flex-direction: column;
      position: relative;
      cursor: pointer;
    }

    .product-card:hover {
      transform: translateY(-10px);
      box-shadow: 0 28px 40px -15px #0f3d5a;
    }

    .card-image {
      height: 190px;
      background-size: cover;
      background-position: center;
      position: relative;
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      padding: 14px;
    }

    .qty-tag {
      background: rgba(10, 30, 40, 0.8);
      backdrop-filter: blur(8px);
      color: white;
      padding: 8px 16px;
      border-radius: 40px;
      font-size: 0.85rem;
      font-weight: 700;
      border: 1px solid rgba(255, 215, 0, 0.4);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .category-chip {
      background: #fbbf24;
      color: #0f2a38;
      border-radius: 40px;
      padding: 6px 14px;
      font-weight: 800;
      font-size: 0.7rem;
      text-transform: uppercase;
      border: 2px solid white;
    }

    .card-content {
      padding: 18px 18px 22px;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .card-title {
      font-weight: 800;
      font-size: 1.4rem;
      line-height: 1.2;
      margin-bottom: 10px;
      color: #0c2f41;
    }

    .price-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: auto;
      color: #2c5f8a;
      font-weight: 700;
      font-size: 1.2rem;
    }

    .price-uah {
      background: #e6f0fa;
      padding: 6px 15px;
      border-radius: 30px;
      color: #0e4b6e;
    }

    .meta-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 12px;
      color: #5b7994;
      font-size: 0.8rem;
    }

    .delete-item, .buy-item {
      background: none;
      border: 1px solid #e8ecf2;
      width: 42px;
      height: 42px;
      border-radius: 18px;
      color: #8da6c2;
      cursor: pointer;
      transition: 0.15s;
      font-size: 1.2rem;
      position: absolute;
      top: 12px;
      z-index: 10;
      background: white;
    }

    .delete-item {
      right: 12px;
    }

    .delete-item:hover {
      background: #ffebeb;
      border-color: #ffa7a7;
      color: #c0392b;
    }

    .buy-item {
      right: 60px;
      background: #2e7d5e;
      color: white;
      border: none;
    }

    .buy-item:hover {
      background: #3b9b75;
    }

    /* ------------- МОДАЛКА ------------- */
    .modal {
      display: none;
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.5);
      backdrop-filter: blur(8px);
      align-items: center;
      justify-content: center;
      z-index: 1000;
      padding: 20px;
    }

    .modal.active {
      display: flex;
    }

    .modal-content {
      background: white;
      max-width: 1000px;
      width: 100%;
      border-radius: 60px;
      max-height: 90vh;
      overflow-y: auto;
      padding: 30px 36px;
      box-shadow: 0 40px 70px #00000050;
      position: relative;
    }

    .modal-close {
      position: absolute;
      top: 28px; right: 32px;
      background: #f0f0f0;
      border: none;
      width: 52px;
      height: 52px;
      border-radius: 30px;
      font-size: 1.6rem;
      cursor: pointer;
    }

    .modal-gallery {
      margin: 25px 0 20px;
    }

    .modal-main-img {
      width: 100%;
      max-height: 300px;
      object-fit: contain;
      background: #f0f6fd;
      border-radius: 40px;
      padding: 10px;
    }

    .thumb-list {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-top: 15px;
    }

    .thumb-img {
      width: 80px;
      height: 80px;
      border-radius: 24px;
      background-size: cover;
      background-position: center;
      border: 3px solid transparent;
      cursor: pointer;
    }

    .thumb-img.active {
      border-color: #FBBF24;
    }

    .seller-info {
      background: #ebf5ff;
      border-radius: 48px;
      padding: 26px;
      margin-top: 25px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
    }

    .phone-block {
      display: flex;
      align-items: center;
      gap: 16px;
      font-size: 1.4rem;
      font-weight: 600;
    }

    .call-btn {
      background: #2e7d5e;
      color: white;
      border: none;
      padding: 16px 30px;
      border-radius: 60px;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 1.2rem;
      cursor: pointer;
    }

    .telegram-block a, .instagram-block a {
      text-decoration: none;
      padding: 16px 32px;
      border-radius: 60px;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 1.2rem;
    }

    .telegram-block a {
      background: #229ED9;
      color: white;
    }

    .instagram-block a {
      background: #d62976;
      color: white;
    }

    .empty-grid {
      grid-column: 1/-1;
      background: white;
      border-radius: 60px;
      padding: 80px 20px;
      text-align: center;
      color: #7d9fc0;
    }

    footer {
      margin-top: 60px;
      text-align: center;
      color: #3a5f7c;
    }

    .role-message {
      text-align: center;
      padding: 20px;
      background: #fff3cd;
      border-radius: 40px;
      margin-bottom: 20px;
      color: #856404;
    }
  </style>
</head>
<body>
<div class="app-wrapper">
  <!-- ХЕДЕР с переключателем ролей -->
  <header class="main-header">
    <div class="brand">
      <div class="brand-icon"><i class="fas fa-crown"></i></div>
      <div class="brand-text">
        <h1>Good&Shop</h1>
        <span class="slogan"><i class="fas fa-camera-retro"></i> продавец и покупатели</span>
      </div>
    </div>
    
    <div class="role-panel">
      <div class="role-badge seller" id="sellerBadge" style="display: none;">
        <i class="fas fa-user-tie"></i> Продавець
      </div>
      <div class="role-badge buyer" id="buyerBadge" style="display: none;">
        <i class="fas fa-user"></i> Покупець
      </div>
      <button class="role-btn" id="switchToSeller">Стати продавцем</button>
      <button class="role-btn" id="switchToBuyer">Стати покупцем</button>
    </div>

    <div class="stats-modern">
      <div class="stat-item"><i class="fas fa-cubes"></i> <span id="totalCount">0</span> товарів</div>
    </div>
  </header>

  <!-- ПАНЕЛЬ ДОБАВЛЕНИЯ (только для продавца) -->
  <div class="upload-panel" id="uploadPanel">
    <div class="panel-title"><i class="fas fa-plus-circle"></i> Додати новий товар (тільки для продавця)</div>
    <div class="form-row">
      <!-- зона фото - ИСПРАВЛЕНО -->
      <div class="photo-zone">
        <div class="photo-upload-row">
          <label for="fileInput" class="file-label"><i class="fas fa-images"></i> Вибрати з галереї</label>
          <input type="file" id="fileInput" accept="image/*" multiple>
          <input type="url" id="photoUrlInput" placeholder="або вставте посилання на фото" value="https://placehold.co/600x400/2b5f8a/white?text=Goods">
          <button class="small-btn" id="addUrlPhotoBtn" style="background:#fbbf24; border:none; border-radius:40px; padding:12px 20px; font-weight:600;">Додати URL</button>
        </div>
        <div class="photo-preview-container" id="photoPreviewContainer"></div>
      </div>

      <!-- название -->
      <div class="input-group">
        <label><i class="fas fa-tag"></i> Назва</label>
        <div class="field-with-icon">
          <i class="fas fa-pen-fancy"></i>
          <input type="text" id="itemNameInput" placeholder="Кросівки" value="Худі оверсайз">
        </div>
      </div>

      <!-- цена -->
      <div class="input-group">
        <label><i class="fas fa-hryvnia"></i> Ціна (₴)</label>
        <div class="field-with-icon">
          <i class="fas fa-coins"></i>
          <input type="number" id="itemPriceInput" min="0" value="1299">
        </div>
      </div>

      <!-- количество -->
      <div class="input-group">
        <label><i class="fas fa-hashtag"></i> Кількість</label>
        <div class="field-with-icon">
          <i class="fas fa-boxes"></i>
          <input type="number" id="itemQtyInput" min="1" value="3">
        </div>
      </div>

      <!-- категория -->
      <div class="input-group">
        <label><i class="fas fa-tab"></i> Категорія</label>
        <div class="field-with-icon">
          <i class="fas fa-layer-group"></i>
          <select id="categorySelect">
            <option value="Одяг" selected>🧥 Одяг</option>
          </select>
        </div>
      </div>

      <!-- описание -->
      <div class="input-group" style="flex: 2; min-width: 300px;">
        <label><i class="fas fa-align-left"></i> Опис</label>
        <div class="field-with-icon">
          <i class="fas fa-pencil"></i>
          <input type="text" id="itemDescInput" placeholder="Опис товару" value="100% бавовна, оверсайз, чорний">
        </div>
      </div>

      <!-- кнопка -->
      <button class="btn-primary" id="addItemBtn"><i class="fas fa-cloud-upload-alt"></i> Додати</button>
    </div>
  </div>

  <!-- Сообщение для покупателей -->
  <div id="buyerMessage" class="role-message" style="display: none;">
    <i class="fas fa-info-circle"></i> Ви в режимі покупця. Ви можете переглядати товари та купувати їх. Додавати товари може тільки продавець.
  </div>

  <!-- ВКЛАДКИ -->
  <div class="tabs-container">
    <div class="tabs-bar" id="tabBar">
      <button class="tab-btn active" data-category="all"><i class="fas fa-th-large"></i> Всі товари</button>
      <button class="tab-btn" data-category="Одяг"><i class="fas fa-tshirt"></i> Одяг</button>
    </div>
  </div>

  <!-- заголовок сетки -->
  <div class="grid-header-actions">
    <div class="category-badge" id="activeCategoryBadge">Всі товари</div>
    <button class="clear-btn" id="clearAllBtn"><i class="fas fa-trash-alt"></i> Очистити все</button>
  </div>

  <!-- карточки товаров -->
  <div class="products-grid" id="productsGrid"></div>

  <!-- МОДАЛКА -->
  <div class="modal" id="itemModal">
    <div class="modal-content" id="modalContent">
      <button class="modal-close" id="closeModalBtn"><i class="fas fa-times"></i></button>
      <h2 id="modalTitle" style="font-size: 2.2rem; margin-bottom: 5px;"></h2>
      <div style="color:#3a6f98; margin-bottom: 15px;" id="modalCategory"></div>
      <div style="font-size: 1.5rem; font-weight: 700; margin-bottom: 15px;" id="modalPrice"></div>
      
      <!-- галерея фото -->
      <div id="modalGallery" class="modal-gallery"></div>

      <div style="background: #f4f9ff; border-radius: 40px; padding: 22px;">
        <h3><i class="fas fa-align-left"></i> Опис</h3>
        <p id="modalDesc" style="font-size: 1.2rem; margin: 15px 0;"></p>
        <div><i class="fas fa-boxes"></i> В наявності: <span id="modalQty"></span> шт.</div>
      </div>

      <!-- контакты -->
      <div class="seller-info">
        <div class="phone-block">
          <i class="fas fa-phone-alt" style="color:#1e7e5a;"></i>
          <span>095 304 9252</span>
          <button class="call-btn" id="callBtn"><i class="fas fa-phone"></i> Зателефонувати</button>
        </div>
        <div class="telegram-block">
          <a href="https://t.me/Vadim4k_09" target="_blank"><i class="fab fa-telegram"></i> @Vadim4k_09</a>
        </div>
        <div class="instagram-block">
          <a href="https://instagram.com/VADIM4K_528276" target="_blank"><i class="fab fa-instagram"></i> @VADIM4K_528276</a>
        </div>
      </div>
    </div>
  </div>

  <footer>
    <i class="fas fa-crown"></i> Good&Shop · продавець і покупці
  </footer>
</div>

<script>
  (function() {
    // --- Роли (только один продавец) ---
    let currentRole = 'buyer'; // 'seller' или 'buyer'
    
    // --- Элементы DOM ---
    const sellerBadge = document.getElementById('sellerBadge');
    const buyerBadge = document.getElementById('buyerBadge');
    const switchToSeller = document.getElementById('switchToSeller');
    const switchToBuyer = document.getElementById('switchToBuyer');
    const uploadPanel = document.getElementById('uploadPanel');
    const buyerMessage = document.getElementById('buyerMessage');
    const fileInput = document.getElementById('fileInput');
    const photoUrlInput = document.getElementById('photoUrlInput');
    const addUrlPhotoBtn = document.getElementById('addUrlPhotoBtn');
    const photoPreviewContainer = document.getElementById('photoPreviewContainer');
    const itemNameInput = document.getElementById('itemNameInput');
    const itemPriceInput = document.getElementById('itemPriceInput');
    const itemQtyInput = document.getElementById('itemQtyInput');
    const categorySelect = document.getElementById('categorySelect');
    const itemDescInput = document.getElementById('itemDescInput');
    const addBtn = document.getElementById('addItemBtn');
    const productsGrid = document.getElementById('productsGrid');
    const tabBar = document.getElementById('tabBar');
    const activeCategoryBadge = document.getElementById('activeCategoryBadge');
    const clearAllBtn = document.getElementById('clearAllBtn');
    const totalCountSpan = document.getElementById('totalCount');
    const modal = document.getElementById('itemModal');
    const closeModalBtn = document.getElementById('closeModalBtn');
    const modalTitle = document.getElementById('modalTitle');
    const modalCategory = document.getElementById('modalCategory');
    const modalPrice = document.getElementById('modalPrice');
    const modalDesc = document.getElementById('modalDesc');
    const modalQty = document.getElementById('modalQty');
    const modalGallery = document.getElementById('modalGallery');
    const callBtn = document.getElementById('callBtn');

    // --- Массив товаров ---
    let goods = [];
    let tempPhotos = [];

    // --- Загрузка из localStorage ---
    const stored = localStorage.getItem('goodsRoles');
    if (stored) { try { goods = JSON.parse(stored); } catch(e){} }
    if (goods.length === 0) {
      goods.push({
        name: 'Косуха шкіряна',
        price: 4599,
        quantity: 2,
        category: 'Одяг',
        description: 'Натуральна шкіра, розмір 50, чорна. Є підклад.',
        photos: [
          'https://placehold.co/600x400/2d5f7e/f5e6d3?text=Jacket1',
          'https://placehold.co/600x400/3b6e9a/fae8d7?text=Jacket2',
          'https://placehold.co/600x400/1e4b6a/fce2c1?text=Jacket3'
        ],
        date: '15 кві'
      });
    }

    // --- Функция обновления UI в зависимости от роли ---
    function updateRoleUI() {
      if (currentRole === 'seller') {
        sellerBadge.style.display = 'flex';
        buyerBadge.style.display = 'none';
        uploadPanel.classList.remove('buyer-hidden');
        uploadPanel.classList.add('seller-only');
        buyerMessage.style.display = 'none';
        // Включаем все элементы формы
        document.querySelectorAll('#uploadPanel input, #uploadPanel select, #uploadPanel button').forEach(el => {
          el.disabled = false;
        });
      } else {
        sellerBadge.style.display = 'none';
        buyerBadge.style.display = 'flex';
        uploadPanel.classList.add('buyer-hidden');
        uploadPanel.classList.remove('seller-only');
        buyerMessage.style.display = 'block';
        // Отключаем все элементы формы
        document.querySelectorAll('#uploadPanel input, #uploadPanel select, #uploadPanel button').forEach(el => {
          el.disabled = true;
        });
      }
    }

    // --- Переключатели ролей ---
    switchToSeller.addEventListener('click', () => {
      currentRole = 'seller';
      updateRoleUI();
    });

    switchToBuyer.addEventListener('click', () => {
      currentRole = 'buyer';
      updateRoleUI();
    });

    // --- Функция обновления превью фото (ИСПРАВЛЕНО) ---
    function renderPhotoPreviews() {
      let html = '';
      tempPhotos.forEach((src, index) => {
        html += `
          <div class="photo-preview" style="background-image: url('${src}')">
            <span class="remove-photo" data-index="${index}"><i class="fas fa-times"></i></span>
          </div>
        `;
      });
      photoPreviewContainer.innerHTML = html;

      // Добавляем обработчики удаления
      document.querySelectorAll('.remove-photo').forEach(el => {
        el.addEventListener('click', (e) => {
          e.stopPropagation();
          const index = parseInt(e.currentTarget.dataset.index);
          tempPhotos.splice(index, 1);
          renderPhotoPreviews();
        });
      });
    }

    // --- Обработчики добавления фото ---
    fileInput.addEventListener('change', function() {
      const files = Array.from(fileInput.files);
      files.forEach(file => {
        if (file.type.startsWith('image/')) {
          const reader = new FileReader();
          reader.onload = (ev) => {
            tempPhotos.push(ev.target.result);
            renderPhotoPreviews();
          };
          reader.readAsDataURL(file);
        }
      });
      fileInput.value = '';
    });

    addUrlPhotoBtn.addEventListener('click', () => {
      const url = photoUrlInput.value.trim();
      if (url) {
        tempPhotos.push(url);
        renderPhotoPreviews();
        photoUrlInput.value = '';
      }
    });

    // --- Добавление товара (только для продавца) ---
    function addNewItem() {
      if (currentRole !== 'seller') {
        alert('Тільки продавець може додавати товари!');
        return;
      }

      const name = itemNameInput.value.trim() || 'Без назви';
      const price = parseFloat(itemPriceInput.value) || 0;
      const qty = parseInt(itemQtyInput.value, 10);
      const quantity = isNaN(qty) ? 1 : qty;
      const category = categorySelect.value;
      const description = itemDescInput.value.trim() || 'Немає опису';
      
      let photos = tempPhotos.slice();
      if (photos.length === 0) {
        photos = [photoUrlInput.value.trim() || 'https://placehold.co/600x400/bfdbfe/1e3b4f?text=Goods'];
      }

      const newItem = {
        name, price, quantity, category, description, photos,
        date: new Date().toLocaleDateString('ru-RU', { day: 'numeric', month: 'short' })
      };
      goods.push(newItem);

      // Очистка
      tempPhotos = [];
      renderPhotoPreviews();
      itemNameInput.value = '';
      itemPriceInput.value = '';
      itemQtyInput.value = 1;
      itemDescInput.value = '';
      
      renderGoods();
      saveToLocal();
    }

    addBtn.addEventListener('click', addNewItem);

    // --- Вкладки ---
    let currentCategory = 'all';
    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', function() {
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        this.classList.add('active');
        currentCategory = this.dataset.category;
        activeCategoryBadge.innerText = this.innerText.replace(/[🧥]/g, '').trim() || 'Всі товари';
        renderGoods();
      });
    });

    // --- Очистить всё (только для продавца) ---
    clearAllBtn.addEventListener('click', () => {
      if (currentRole !== 'seller') {
        alert('Тільки продавець може видаляти товари!');
        return;
      }
      if (confirm('Видалити всі товари?')) {
        goods = [];
        renderGoods();
        saveToLocal();
      }
    });

    // --- Рендер карточек ---
    function renderGoods() {
      let filtered = goods;
      if (currentCategory !== 'all') filtered = goods.filter(g => g.category === currentCategory);

      if (filtered.length === 0) {
        productsGrid.innerHTML = '<div class="empty-grid"><i class="fas fa-box-open"></i><br />Товарів поки немає</div>';
      } else {
        let html = '';
        for (let i = filtered.length - 1; i >= 0; i--) {
          const item = filtered[i];
          const globalIndex = goods.findIndex(g => 
            g.name === item.name && g.price === item.price && g.photos?.[0] === item.photos?.[0]
          );
          const idx = globalIndex !== -1 ? globalIndex : 0;
          const cover = item.photos?.[0] || 'https://placehold.co/600x400/bfdbfe/1e3b4f?text=Goods';
          
          html += `
            <div class="product-card" data-global-index="${idx}">
              ${currentRole === 'seller' ? 
                `<button class="delete-item" data-global-index="${idx}" onclick="event.stopPropagation();"><i class="fas fa-trash"></i></button>` : 
                `<button class="buy-item" onclick="event.stopPropagation(); promptPurchase(${idx})"><i class="fas fa-shopping-cart"></i></button>`
              }
              <div class="card-image" style="background-image: url('${cover}');">
                <span class="qty-tag"><i class="fas fa-box"></i> ${item.quantity} шт.</span>
                <span class="category-chip">${item.category}</span>
              </div>
              <div class="card-content">
                <div class="card-title">${escape(item.name)}</div>
                <div class="price-row">
                  <span class="price-uah">${item.price} ₴</span>
                </div>
                <div class="meta-row">
                  <span><i class="far fa-calendar-alt"></i> ${item.date || 'сьогодні'}</span>
                </div>
              </div>
            </div>
          `;
        }
        productsGrid.innerHTML = html;

        // Обработчики клика по карточке
        document.querySelectorAll('.product-card').forEach(card => {
          card.addEventListener('click', (e) => {
            if (e.target.closest('.delete-item') || e.target.closest('.buy-item')) return;
            const idx = card.dataset.globalIndex;
            if (idx !== undefined) openModal(parseInt(idx));
          });
        });

        // Обработчики удаления (только для продавца)
        if (currentRole === 'seller') {
          document.querySelectorAll('.delete-item').forEach(btn => {
            btn.addEventListener('click', (e) => {
              e.stopPropagation();
              const idx = btn.dataset.globalIndex;
              if (idx !== undefined) {
                goods.splice(parseInt(idx), 1);
                renderGoods();
                saveToLocal();
              }
            });
          });
        }
      }
      totalCountSpan.innerText = goods.length;
    }

    // --- Функция покупки ---
    window.promptPurchase = function(index) {
      const item = goods[index];
      if (!item) return;
      const qty = prompt(`Скільки одиниць "${item.name}" ви хочете купити? (В наявності: ${item.quantity})`, "1");
      if (qty) {
        const num = parseInt(qty);
        if (!isNaN(num) && num > 0 && num <= item.quantity) {
          alert(`Дякуємо за покупку! ${num} шт. товару "${item.name}" заброньовано. Продавець зв'яжеться з вами.`);
        } else {
          alert('Некоректна кількість або недостатньо товару');
        }
      }
    };

    function escape(str) {
      if (!str) return '';
      return str.replace(/[&<>"]/g, function(m) {
        if (m === '&') return '&amp;'; if (m === '<') return '&lt;'; if (m === '>') return '&gt;'; if (m === '"') return '&quot;';
        return m;
      });
    }

    // --- Модалка ---
    function openModal(index) {
      const item = goods[index];
      if (!item) return;
      modalTitle.innerText = item.name;
      modalCategory.innerText = item.category;
      modalPrice.innerText = `${item.price} ₴`;
      modalDesc.innerText = item.description;
      modalQty.innerText = item.quantity;

      let galHtml = '';
      if (item.photos && item.photos.length) {
        galHtml += `<img class="modal-main-img" src="${item.photos[0]}" id="mainModalImg">`;
        galHtml += `<div class="thumb-list">`;
        item.photos.forEach((src, i) => {
          galHtml += `<div class="thumb-img ${i === 0 ? 'active' : ''}" style="background-image: url('${src}')" data-src="${src}"></div>`;
        });
        galHtml += `</div>`;
      }
      modalGallery.innerHTML = galHtml;

      document.querySelectorAll('.thumb-img').forEach(thumb => {
        thumb.addEventListener('click', function() {
          document.querySelectorAll('.thumb-img').forEach(t => t.classList.remove('active'));
          this.classList.add('active');
          document.getElementById('mainModalImg').src = this.dataset.src;
        });
      });

      modal.classList.add('active');
    }

    closeModalBtn.addEventListener('click', () => modal.classList.remove('active'));
    window.addEventListener('click', (e) => { if (e.target === modal) modal.classList.remove('active'); });
    callBtn.addEventListener('click', () => alert('📞 Дзвоніть: 095 304 9252'));

    function saveToLocal() {
      localStorage.setItem('goodsRoles', JSON.stringify(goods));
    }

    // Инициализация
    updateRoleUI();
    renderGoods();
  })();
</script>
</body>
</html>
