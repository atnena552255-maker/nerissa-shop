<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>nerissa.aik - 線上購物網站</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #000;
            color: #fff;
            padding-top: 70px;
        }

        /* 頂部導航 */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: #1a1a1a;
            box-shadow: 0 2px 10px rgba(255,255,255,0.1);
            z-index: 1000;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #b19cd9;
        }

        .nav-tabs {
            display: flex;
            gap: 20px;
        }

        .tab-btn {
            background: none;
            border: none;
            font-size: 16px;
            cursor: pointer;
            padding: 8px 12px;
            border-radius: 5px;
            transition: background-color 0.3s;
            color: #fff;
        }

        .tab-btn.active {
            background-color: #333;
            color: #b19cd9;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logout-btn {
            background-color: #333;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            color: #fff;
        }

        /* 主要內容區域 */
        .main-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .category-title {
            font-size: 24px;
            margin-bottom: 20px;
            color: #b19cd9;
            border-bottom: 2px solid #333;
            padding-bottom: 10px;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }

        .product-card {
            background-color: #1a1a1a;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(255,255,255,0.1);
            transition: transform 0.3s;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .product-info {
            padding: 15px;
        }

        .product-name {
            font-size: 18px;
            margin-bottom: 8px;
            color: #fff;
        }

        .product-price {
            font-size: 18px;
            color: #ff9999;
            font-weight: bold;
            margin-bottom: 8px;
        }

        .product-stock {
            font-size: 14px;
            color: #aaa;
            margin-bottom: 10px;
        }

        .quantity-controls {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .quantity-btn {
            width: 30px;
            height: 30px;
            border: 1px solid #444;
            background-color: #2a2a2a;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
        }

        .quantity-input {
            width: 50px;
            height: 30px;
            text-align: center;
            border: 1px solid #444;
            border-radius: 5px;
            background-color: #2a2a2a;
            color: #fff;
        }

        /* 購物車圖標 */
        .cart-icon {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background-color: #b19cd9;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(255,255,255,0.2);
            z-index: 100;
        }

        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background-color: #ff4444;
            color: white;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
            font-weight: bold;
        }

        .cart-icon i {
            color: #000;
            font-size: 24px;
        }

        /* 購物車彈窗 */
        .cart-modal {
            position: fixed;
            top: 0;
            right: 0;
            width: 350px;
            height: 100vh;
            background-color: #1a1a1a;
            box-shadow: -2px 0 10px rgba(255,255,255,0.1);
            z-index: 1000;
            display: none;
            flex-direction: column;
        }

        .cart-header {
            padding: 20px;
            border-bottom: 1px solid #333;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .close-cart {
            background: none;
            border: none;
            font-size: 20px;
            cursor: pointer;
            color: #fff;
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 0;
            border-bottom: 1px solid #333;
        }

        .cart-item-info {
            flex: 1;
        }

        .cart-item-name {
            font-weight: bold;
            margin-bottom: 5px;
            color: #fff;
        }

        .cart-item-price {
            color: #ff9999;
        }

        .cart-item-controls {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .cart-footer {
            padding: 20px;
            border-top: 1px solid #333;
        }

        .total-amount {
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 15px;
            text-align: right;
            color: #fff;
        }

        .order-btn {
            width: 100%;
            padding: 12px;
            background-color: #b19cd9;
            color: #000;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            margin-bottom: 10px;
        }

        .save-btn {
            width: 100%;
            padding: 12px;
            background-color: #555;
            color: #fff;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        /* 登入頁面 */
        .login-page {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #000;
        }

        .login-container {
            background-color: #1a1a1a;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(255,255,255,0.1);
            width: 100%;
            max-width: 400px;
        }

        .login-title {
            text-align: center;
            margin-bottom: 30px;
            color: #b19cd9;
            font-size: 28px;
        }

        .input-group {
            margin-bottom: 20px;
        }

        .input-group label {
            display: block;
            margin-bottom: 8px;
            color: #ccc;
        }

        .input-group input {
            width: 100%;
            padding: 12px;
            border: 1px solid #444;
            border-radius: 5px;
            font-size: 16px;
            background-color: #2a2a2a;
            color: #fff;
        }

        .login-btn {
            width: 100%;
            padding: 12px;
            background-color: #b19cd9;
            color: #000;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        /* 注意事項 */
        .notice {
            background-color: #2a2a2a;
            padding: 15px;
            border-radius: 10px;
            margin: 20px 0;
            border-left: 4px solid #b19cd9;
        }

        .notice h3 {
            color: #b19cd9;
            margin-bottom: 10px;
        }

        .notice ul {
            padding-left: 20px;
        }

        .notice li {
            margin-bottom: 8px;
            color: #ccc;
        }

        .notice li strong {
            color: #b19cd9;
        }

        /* 管理員登入 */
        .admin-login {
            margin-top: 20px;
            padding: 15px;
            background-color: #222;
            border-radius: 5px;
            display: none;
        }

        .admin-login-btn {
            background-color: #ff4444;
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            margin-bottom: 10px;
        }

        /* 管理後台 */
        .admin-panel {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            background-color: #000;
        }

        .admin-tabs {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
        }

        .admin-tab-btn {
            padding: 10px 20px;
            background-color: #333;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            color: #fff;
        }

        .admin-tab-btn.active {
            background-color: #b19cd9;
            color: #000;
        }

        .admin-content {
            display: none;
        }

        .product-editor {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
        }

        .product-edit-card {
            border: 1px solid #444;
            border-radius: 8px;
            padding: 15px;
            background-color: #1a1a1a;
        }

        .edit-input {
            width: 100%;
            padding: 8px;
            margin: 5px 0;
            border: 1px solid #444;
            border-radius: 4px;
            background-color: #2a2a2a;
            color: #fff;
        }

        /* 儲存/傳送訂單彈窗 */
        .order-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.8);
            z-index: 2000;
            display: none;
            justify-content: center;
            align-items: center;
        }

        .order-modal-content {
            background-color: #1a1a1a;
            padding: 30px;
            border-radius: 10px;
            width: 90%;
            max-width: 500px;
            text-align: center;
        }

        .order-modal h3 {
            margin-bottom: 20px;
            color: #fff;
        }

        .order-modal-buttons {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-top: 20px;
        }

        .order-modal-btn {
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        .confirm-btn {
            background-color: #b19cd9;
            color: #000;
        }

        .cancel-btn {
            background-color: #555;
            color: #fff;
        }

        /* 付款記錄上傳頁面 */
        .payment-upload {
            display: none;
        }

        .upload-title {
            color: #fff;
            margin-bottom: 20px;
            font-size: 18px;
            text-align: center;
        }

        .upload-note {
            color: #aaa;
            margin-bottom: 20px;
            font-size: 14px;
            text-align: center;
        }

        .upload-area {
            border: 2px dashed #555;
            border-radius: 10px;
            padding: 40px;
            text-align: center;
            margin-bottom: 20px;
            cursor: pointer;
        }

        .upload-area:hover {
            border-color: #b19cd9;
        }

        .upload-btn {
            padding: 12px 24px;
            background-color: #b19cd9;
            color: #000;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        .hidden {
            display: none;
        }
        
        /* 成功提示 */
        .success-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.9);
            z-index: 3000;
            display: none;
            justify-content: center;
            align-items: center;
        }
        
        .success-content {
            background-color: #1a1a1a;
            padding: 40px;
            border-radius: 10px;
            max-width: 500px;
            text-align: center;
        }
        
        .success-icon {
            font-size: 60px;
            margin-bottom: 20px;
            color: #4CAF50;
        }
        
        .success-message {
            color: #fff;
            font-size: 18px;
            margin-bottom: 30px;
            line-height: 1.6;
        }
        
        .success-btn {
            padding: 12px 30px;
            background-color: #b19cd9;
            color: #000;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }
    </style>
</head>
<body>
    <!-- 登入頁面 -->
    <div id="loginPage" class="login-page">
        <div class="login-container">
            <h1 class="login-title">nerissa.aik</h1>
            <div class="input-group">
                <label for="accountInput">帳號 (000-500)</label>
                <input type="number" id="accountInput" min="0" max="500" placeholder="輸入帳號">
            </div>
            <button class="login-btn" onclick="login()">登入</button>
            
            <div class="notice">
                <h3>注意事項！</h3>
                <ul>
                    <li><strong>🤍</strong>截止日前可以無限儲存、修改訂單。請於截止日當日再按下傳送訂單<strong>🤍</strong></li>
                    <li><strong>🤍</strong>無論購買多少商品，都需要選擇付款方法和選擇包裝費<strong>🤍</strong></li>
                    <li><strong>🤍</strong>傳送訂單後可以截圖發給團主，然後私訊寫上地址等訊息<strong>🤍</strong></li>
                    <li><strong>🤍</strong>本店店主為香港居民。如購物者是內地人，請自行查看匯率，在支付金額時以相對人民幣付款即可！ <strong>🤍</strong></li>
                    <li><strong>🤍</strong>請注意！ ！此為無盈利團，除了產品費用，還需要支付畫師的美工費用。美工費為HKD10@1張圖，截止日期後將在群組通知分攤費用（如款式001共有100人購買，即每人付HKD0.1）<strong>🤍</strong></li>
                    <li><strong>🤍🤍</strong>請隨時查看群組公告有沒有最新的通知！ <strong>🤍🤍</strong></li>
                </ul>
            </div>
        </div>
    </div>

    <!-- 主頁面 -->
    <div id="mainPage" class="hidden">
        <!-- 頂部導航 -->
        <nav class="navbar">
            <div class="logo">nerissa.aik</div>
            <div class="nav-tabs">
                <button class="tab-btn active" data-tab="school">校禮</button>
                <button class="tab-btn" data-tab="zodiac">星座</button>
                <button class="tab-btn" data-tab="other">其他</button>
                <button class="tab-btn" data-tab="payment">付費方法</button>
                <button class="tab-btn" data-tab="admin-special">團長補貨專用</button>
            </div>
            <div class="user-info">
                <span id="currentAccount">帳號：--</span>
                <button class="logout-btn" onclick="logout()">登出</button>
            </div>
        </nav>

        <!-- 主要內容 -->
        <div class="main-content">
            <h2 class="category-title" id="categoryTitle">校禮</h2>
            <div class="products-grid" id="productsContainer">
                <!-- 商品將動態生成 -->
            </div>
            
            <div class="notice">
                <h3>注意事項！</h3>
                <ul>
                    <li><strong>🤍</strong>截止日前可以無限儲存、修改訂單。請於截止日當日再按下傳送訂單<strong>🤍</strong></li>
                    <li><strong>🤍</strong>無論購買多少商品，都需要選擇付款方法和選擇包裝費<strong>🤍</strong></li>
                    <li><strong>🤍</strong>傳送訂單後可以截圖發給團主，然後私訊寫上地址等訊息<strong>🤍</strong></li>
                    <li><strong>🤍</strong>本店店主為香港居民。如購物者是內地人，請自行查看匯率，在支付金額時以相對人民幣付款即可！ <strong>🤍</strong></li>
                    <li><strong>🤍</strong>請注意！ ！此為無盈利團，除了產品費用，還需要支付畫師的美工費用。美工費為HKD10@1張圖，截止日期後將在群組通知分攤費用（如款式001共有100人購買，即每人付HKD0.1）<strong>🤍</strong></li>
                    <li><strong>🤍🤍</strong>請隨時查看群組公告有沒有最新的通知！ <strong>🤍🤍</strong></li>
                </ul>
            </div>
        </div>

        <!-- 購物車圖標 -->
        <div class="cart-icon" onclick="toggleCart()">
            <i>🛒</i>
            <div class="cart-count" id="cartCount">0</div>
        </div>

        <!-- 購物車彈窗 -->
        <div class="cart-modal" id="cartModal">
            <div class="cart-header">
                <h3>我的購物車</h3>
                <button class="close-cart" onclick="toggleCart()">×</button>
            </div>
            <div class="cart-items" id="cartItems">
                <!-- 購物車項目將動態生成 -->
            </div>
            <div class="cart-footer">
                <div class="total-amount" id="totalAmount">總計：$0</div>
                <button class="save-btn" onclick="confirmSaveOrder()">儲存這次訂單</button>
                <button class="order-btn" onclick="confirmSendOrder()">傳送訂單</button>
            </div>
        </div>
    </div>

    <!-- 確認儲存訂單彈窗 -->
    <div class="order-modal" id="saveConfirmModal">
        <div class="order-modal-content">
            <h3>是否儲存這次訂單？</h3>
            <div class="order-modal-buttons">
                <button class="order-modal-btn confirm-btn" onclick="saveOrder()">是</button>
                <button class="order-modal-btn cancel-btn" onclick="closeSaveConfirmModal()">否</button>
            </div>
        </div>
    </div>

    <!-- 確認傳送訂單彈窗 -->
    <div class="order-modal" id="confirmModal">
        <div class="order-modal-content">
            <h3>是否傳送訂單？<br>傳送訂單後不能再更改</h3>
            <div class="order-modal-buttons">
                <button class="order-modal-btn confirm-btn" onclick="showPaymentUpload()">是</button>
                <button class="order-modal-btn cancel-btn" onclick="closeConfirmModal()">否</button>
            </div>
        </div>
    </div>

    <!-- 付款記錄上傳頁面 -->
    <div class="order-modal" id="paymentModal">
        <div class="order-modal-content">
            <h3 class="upload-title">請上傳付款記錄</h3>
            <p class="upload-note">注意：郵費到貨後再付。屆時請留意wx/wts群</p>
            
            <div class="upload-area" onclick="document.getElementById('paymentImage').click()">
                <p>點擊此處上傳圖片</p>
                <p id="fileName">尚未選擇文件</p>
            </div>
            <input type="file" id="paymentImage" accept="image/*" style="display: none;" onchange="updateFileName()">
            
            <button class="upload-btn" onclick="sendOrder()">確認傳送</button>
            <button class="order-modal-btn cancel-btn" onclick="closePaymentModal()" style="margin-top:10px;">取消</button>
        </div>
    </div>

    <!-- 成功上傳提示 -->
    <div class="success-modal" id="successModal">
        <div class="success-content">
            <div class="success-icon">✓</div>
            <div class="success-message">
                上載成功，請記住自己需要支付的金額。<br>
                如有需要可截圖儲存此畫面以留下證據。
            </div>
            <button class="success-btn" onclick="closeSuccessModal()">確定</button>
        </div>
    </div>

    <!-- 管理後台 -->
    <div id="adminPanel" class="admin-panel hidden">
        <h2 style="color:#fff;">管理後台</h2>
        <div class="admin-tabs">
            <button class="admin-tab-btn active" data-admin-tab="edit">編輯商品</button>
            <button class="admin-tab-btn" data-admin-tab="orders">查看訂單</button>
            <button class="admin-tab-btn" onclick="showMainPage()">返回購物</button>
        </div>
        
        <div id="editProducts" class="admin-content" style="display:block;">
            <h3 style="color:#fff; margin:20px 0;">編輯商品</h3>
            <div style="margin-bottom:20px;">
                <label style="color:#fff; margin-right:10px;">選擇類目：</label>
                <select id="categorySelect" onchange="loadProductsForEdit()" style="padding:8px; background-color:#2a2a2a; color:#fff; border:1px solid #444; border-radius:5px;">
                    <option value="school">校禮</option>
                    <option value="zodiac">星座</option>
                    <option value="other">其他</option>
                    <option value="payment">付費方法</option>
                </select>
            </div>
            <div class="product-editor" id="productEditor">
                <!-- 商品編輯器將動態生成 -->
            </div>
            <button class="save-btn" onclick="saveProducts()" style="margin:20px 10px 0 0; background-color:#b19cd9;">保存更改</button>
            <button class="save-btn" onclick="addNewProduct()" style="background-color:#b19cd9;">新增商品</button>
        </div>
        
        <div id="viewOrders" class="admin-content">
            <h3 style="color:#fff; margin:20px 0;">查看訂單</h3>
            <div class="order-list" id="orderList">
                <!-- 訂單將動態生成 -->
            </div>
        </div>
    </div>

    <!-- 團長補貨專用登入彈窗 -->
    <div class="order-modal" id="adminSpecialModal">
        <div class="order-modal-content">
            <h3 style="color:#fff;">團長補貨專用</h3>
            <div class="input-group">
                <label for="adminSpecialAccount" style="color:#ccc;">帳號</label>
                <input type="text" id="adminSpecialAccount" placeholder="輸入帳號" style="background-color:#2a2a2a; color:#fff; border:1px solid #444; padding:10px;">
            </div>
            <div class="input-group">
                <label for="adminSpecialPassword" style="color:#ccc;">密碼</label>
                <input type="password" id="adminSpecialPassword" placeholder="輸入密碼" style="background-color:#2a2a2a; color:#fff; border:1px solid #444; padding:10px;">
            </div>
            <button class="upload-btn" onclick="adminSpecialLogin()" style="margin-top:10px;">登入</button>
            <button class="order-modal-btn cancel-btn" onclick="closeAdminSpecialModal()" style="margin-top:10px;">取消</button>
        </div>
    </div>

    <script>
        // 模擬商品數據
        const productsData = {
            school: [
                { id: 1, name: "校徽鑰匙圈", price: 80, stock: 50, image: "https://placehold.co/250x200?text=校徽鑰匙圈" },
                { id: 2, name: "校服外套", price: 350, stock: 20, image: "https://placehold.co/250x200?text=校服外套" },
                { id: 3, name: "畢業紀念冊", price: 200, stock: 30, image: "https://placehold.co/250x200?text=畢業紀念冊" }
            ],
            zodiac: [
                { id: 4, name: "白羊座項鍊", price: 150, stock: 25, image: "https://placehold.co/250x200?text=白羊座項鍊" },
                { id: 5, name: "金牛座手鍊", price: 120, stock: 30, image: "https://placehold.co/250x200?text=金牛座手鍊" },
                { id: 6, name: "雙子座耳環", price: 100, stock: 40, image: "https://placehold.co/250x200?text=雙子座耳環" }
            ],
            other: [
                { id: 7, name: "保溫杯", price: 180, stock: 15, image: "https://placehold.co/250x200?text=保溫杯" },
                { id: 8, name: "帆布包", price: 120, stock: 35, image: "https://placehold.co/250x200?text=帆布包" }
            ],
            payment: [
                { id: 9, name: "信用卡付款", price: 0, stock: 100, image: "https://placehold.co/250x200?text=信用卡付款" },
                { id: 10, name: "轉帳付款", price: 0, stock: 100, image: "https://placehold.co/250x200?text=轉帳付款" }
            ]
        };

        // 當前用戶和購物車
        let currentUser = null;
        let cart = [];
        let currentCategory = 'school';
        let isAdmin = false;
        let paymentImageFile = null;

        // 初始化
        document.addEventListener('DOMContentLoaded', function() {
            // 綁定標籤切換事件
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const tab = this.getAttribute('data-tab');
                    if (tab === 'admin-special') {
                        showAdminSpecialLogin();
                    } else {
                        switchTab(tab);
                    }
                });
            });
            
            // 綁定管理員標籤切換事件
            document.querySelectorAll('.admin-tab-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const tab = this.getAttribute('data-admin-tab');
                    switchAdminTab(tab);
                });
            });
            
            // 初始化頁面
            renderProducts(productsData.school);
        });

        // 切換標籤
        function switchTab(category) {
            currentCategory = category;
            
            // 更新活躍標籤
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            event.target.classList.add('active');
            
            // 更新標題
            const titles = {
                school: '校禮',
                zodiac: '星座',
                other: '其他',
                payment: '付費方法'
            };
            document.getElementById('categoryTitle').textContent = titles[category];
            
            renderProducts(productsData[category]);
        }

        // 切換管理員標籤
        function switchAdminTab(tab) {
            // 更新活躍標籤
            document.querySelectorAll('.admin-tab-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            event.target.classList.add('active');
            
            // 顯示相應內容
            document.querySelectorAll('.admin-content').forEach(content => {
                content.style.display = 'none';
            });
            
            if (tab === 'edit') {
                document.getElementById('editProducts').style.display = 'block';
                loadProductsForEdit();
            } else if (tab === 'orders') {
                document.getElementById('viewOrders').style.display = 'block';
                loadOrders();
            }
        }

        // 顯示團長補貨專用登入
        function showAdminSpecialLogin() {
            document.getElementById('adminSpecialModal').style.display = 'flex';
        }

        // 關閉團長補貨專用登入
        function closeAdminSpecialModal() {
            document.getElementById('adminSpecialModal').style.display = 'none';
        }

        // 團長補貨專用登入
        function adminSpecialLogin() {
            const account = document.getElementById('adminSpecialAccount').value;
            const password = document.getElementById('adminSpecialPassword').value;
            
            if (account === 'lwwl' && password === '53309550') {
                isAdmin = true;
                closeAdminSpecialModal();
                showAdminPanel();
            } else {
                alert('帳號或密碼錯誤');
            }
        }

        // 渲染商品
        function renderProducts(products) {
            const container = document.getElementById('productsContainer');
            container.innerHTML = '';
            
            products.forEach(product => {
                const cartItem = cart.find(item => item.id === product.id);
                const quantity = cartItem ? cartItem.quantity : 0;
                
                container.innerHTML += `
                    <div class="product-card">
                        <img src="${product.image}" alt="${product.name}" class="product-image">
                        <div class="product-info">
                            <h3 class="product-name">${product.name}</h3>
                            <div class="product-price">$${product.price}</div>
                            <div class="product-stock">庫存：${product.stock} 件</div>
                            <div class="quantity-controls">
                                <button class="quantity-btn" onclick="updateQuantity(${product.id}, -1)">-</button>
                                <input type="number" class="quantity-input" value="${quantity}" min="0" max="${product.stock}" onchange="setQuantity(${product.id}, this.value)">
                                <button class="quantity-btn" onclick="updateQuantity(${product.id}, 1)">+</button>
                            </div>
                        </div>
                    </div>
                `;
            });
        }

        // 更新數量
        function updateQuantity(productId, change) {
            const product = getCurrentCategoryProducts().find(p => p.id === productId);
            if (!product) return;
            
            let cartItem = cart.find(item => item.id === productId);
            
            if (change === 1) {
                // 增加數量
                if (!cartItem) {
                    cart.push({ id: productId, quantity: 1 });
                } else if (cartItem.quantity < product.stock) {
                    cartItem.quantity += 1;
                }
            } else {
                // 減少數量
                if (cartItem) {
                    cartItem.quantity -= 1;
                    if (cartItem.quantity <= 0) {
                        cart = cart.filter(item => item.id !== productId);
                    }
                }
            }
            
            updateCartDisplay();
            renderProducts(getCurrentCategoryProducts());
        }

        // 設定數量
        function setQuantity(productId, value) {
            const product = getCurrentCategoryProducts().find(p => p.id === productId);
            if (!product) return;
            
            const quantity = parseInt(value) || 0;
            if (quantity <= 0) {
                cart = cart.filter(item => item.id !== productId);
            } else if (quantity <= product.stock) {
                let cartItem = cart.find(item => item.id === productId);
                if (cartItem) {
                    cartItem.quantity = quantity;
                } else {
                    cart.push({ id: productId, quantity: quantity });
                }
            } else {
                // 如果數量超過庫存，設為庫存數量
                let cartItem = cart.find(item => item.id === productId);
                if (cartItem) {
                    cartItem.quantity = product.stock;
                }
            }
            
            updateCartDisplay();
            renderProducts(getCurrentCategoryProducts());
        }

        // 獲取當前類目商品
        function getCurrentCategoryProducts() {
            return productsData[currentCategory] || [];
        }

        // 更新購物車顯示
        function updateCartDisplay() {
            // 更新計數
            const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
            document.getElementById('cartCount').textContent = totalItems;
            
            // 更新購物車內容
            updateCartItems();
        }

        // 更新購物車項目
        function updateCartItems() {
            const cartItemsContainer = document.getElementById('cartItems');
            const totalAmountContainer = document.getElementById('totalAmount');
            
            if (cart.length === 0) {
                cartItemsContainer.innerHTML = '<p style="text-align:center; padding:20px; color:#fff;">購物車是空的</p>';
                totalAmountContainer.textContent = '總計：$0';
                return;
            }
            
            let total = 0;
            let html = '';
            
            cart.forEach(item => {
                const product = getCurrentCategoryProducts().find(p => p.id === item.id) || 
                               Object.values(productsData).flat().find(p => p.id === item.id);
                
                if (product) {
                    const itemTotal = product.price * item.quantity;
                    total += itemTotal;
                    
                    html += `
                        <div class="cart-item">
                            <div class="cart-item-info">
                                <div class="cart-item-name">${product.name}</div>
                                <div class="cart-item-price">$${product.price} × ${item.quantity}</div>
                            </div>
                            <div class="cart-item-controls">
                                <button class="quantity-btn" onclick="updateQuantity(${product.id}, -1)">-</button>
                                <span>${item.quantity}</span>
                                <button class="quantity-btn" onclick="updateQuantity(${product.id}, 1)">+</button>
                                <button style="color:#ff4444; background:none; border:none; margin-left:10px;" onclick="removeFromCart(${product.id})">刪除</button>
                            </div>
                        </div>
                    `;
                }
            });
            
            cartItemsContainer.innerHTML = html;
            totalAmountContainer.textContent = `總計：$${total}`;
        }

        // 從購物車移除
        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            updateCartDisplay();
            renderProducts(getCurrentCategoryProducts());
        }

        // 切換購物車顯示
        function toggleCart() {
            const modal = document.getElementById('cartModal');
            modal.style.display = modal.style.display === 'flex' ? 'none' : 'flex';
            updateCartItems();
        }

        // 確認儲存訂單
        function confirmSaveOrder() {
            document.getElementById('saveConfirmModal').style.display = 'flex';
        }

        // 關閉儲存確認彈窗
        function closeSaveConfirmModal() {
            document.getElementById('saveConfirmModal').style.display = 'none';
        }

        // 儲存訂單 - 功能一：儲存後跳回初始登錄畫面
        function saveOrder() {
            if (cart.length === 0) {
                alert('購物車是空的');
                closeSaveConfirmModal();
                return;
            }
            
            if (!currentUser) {
                alert('請先登入');
                closeSaveConfirmModal();
                return;
            }
            
            // 保存訂單到本地存儲
            const savedOrders = JSON.parse(localStorage.getItem('savedOrders') || '{}');
            savedOrders[currentUser] = {
                cart: [...cart],
                timestamp: new Date().toLocaleString('zh-TW')
            };
            localStorage.setItem('savedOrders', JSON.stringify(savedOrders));
            
            // 關閉所有彈窗
            document.getElementById('saveConfirmModal').style.display = 'none';
            document.getElementById('cartModal').style.display = 'none';
            
            // 清空購物車
            cart = [];
            updateCartDisplay();
            
            // 跳回初始登錄帳號畫面
            document.getElementById('loginPage').classList.remove('hidden');
            document.getElementById('mainPage').classList.add('hidden');
            document.getElementById('adminPanel').classList.add('hidden');
            
            // 重置帳號輸入框
            document.getElementById('accountInput').value = '';
            
            // 清除當前用戶
            currentUser = null;
            
            alert('訂單已儲存！下次登入時會自動載入您儲存的訂單。');
        }

        // 確認傳送訂單
        function confirmSendOrder() {
            if (cart.length === 0) {
                alert('購物車是空的');
                return;
            }
            
            if (!currentUser) {
                alert('請先登入');
                return;
            }
            
            document.getElementById('confirmModal').style.display = 'flex';
        }

        // 關閉確認彈窗
        function closeConfirmModal() {
            document.getElementById('confirmModal').style.display = 'none';
        }

        // 顯示付款記錄上傳頁面
        function showPaymentUpload() {
            closeConfirmModal();
            document.getElementById('paymentModal').style.display = 'flex';
        }

        // 關閉付款記錄上傳頁面
        function closePaymentModal() {
            document.getElementById('paymentModal').style.display = 'none';
            paymentImageFile = null;
            document.getElementById('fileName').textContent = '尚未選擇文件';
        }

        // 關閉成功提示彈窗
        function closeSuccessModal() {
            document.getElementById('successModal').style.display = 'none';
        }

        // 更新文件名稱顯示
        function updateFileName() {
            const fileInput = document.getElementById('paymentImage');
            const fileName = document.getElementById('fileName');
            
            if (fileInput.files.length > 0) {
                fileName.textContent = fileInput.files[0].name;
                paymentImageFile = fileInput.files[0];
            } else {
                fileName.textContent = '尚未選擇文件';
            }
        }

        // 傳送訂單 - 功能二：傳送後清空購物車，顯示成功提示，跳回初始登錄畫面
        function sendOrder() {
            if (!paymentImageFile) {
                alert('請上傳付款記錄');
                return;
            }
            
            // 讀取圖片文件
            const reader = new FileReader();
            reader.onload = function(e) {
                // 計算總金額
                let total = 0;
                cart.forEach(item => {
                    const product = Object.values(productsData).flat().find(p => p.id === item.id);
                    if (product) {
                        total += product.price * item.quantity;
                    }
                });
                
                // 創建訂單
                const order = {
                    account: currentUser,
                    items: [...cart],
                    total: total,
                    timestamp: new Date().toLocaleString('zh-TW'),
                    paymentImage: e.target.result
                };
                
                // 保存訂單
                const orders = JSON.parse(localStorage.getItem('orders') || '[]');
                orders.push(order);
                localStorage.setItem('orders', JSON.stringify(orders));
                
                // 清空購物車
                cart = [];
                updateCartDisplay();
                
                // 關閉付款彈窗
                closePaymentModal();
                
                // 刪除儲存的訂單
                const savedOrders = JSON.parse(localStorage.getItem('savedOrders') || '{}');
                delete savedOrders[currentUser];
                localStorage.setItem('savedOrders', JSON.stringify(savedOrders));
                
                // 顯示成功提示
                document.getElementById('successModal').style.display = 'flex';
                
                // 延遲跳回初始登錄畫面
                setTimeout(function() {
                    // 關閉成功提示
                    document.getElementById('successModal').style.display = 'none';
                    
                    // 跳回初始登錄帳號畫面
                    document.getElementById('loginPage').classList.remove('hidden');
                    document.getElementById('mainPage').classList.add('hidden');
                    document.getElementById('adminPanel').classList.add('hidden');
                    
                    // 重置帳號輸入框
                    document.getElementById('accountInput').value = '';
                    
                    // 清除當前用戶
                    currentUser = null;
                }, 3000);
            };
            
            reader.readAsDataURL(paymentImageFile);
        }

        // 登入
        function login() {
            const account = document.getElementById('accountInput').value;
            
            if (account >= 0 && account <= 500) {
                currentUser = account.padStart(3, '0');
                document.getElementById('currentAccount').textContent = `帳號：${currentUser}`;
                document.getElementById('loginPage').classList.add('hidden');
                document.getElementById('mainPage').classList.remove('hidden');
                
                // 檢查是否有儲存的訂單
                loadSavedOrder();
                
                renderProducts(productsData.school);
            } else {
                alert('請輸入有效的帳號 (000-500)');
            }
        }

        // 登出
        function logout() {
            currentUser = null;
            cart = [];
            document.getElementById('loginPage').classList.remove('hidden');
            document.getElementById('mainPage').classList.add('hidden');
            document.getElementById('adminPanel').classList.add('hidden');
            document.getElementById('accountInput').value = '';
            updateCartDisplay();
        }

        // 顯示管理後台
        function showAdminPanel() {
            if (!isAdmin) {
                alert('需要管理員權限');
                return;
            }
            
            document.getElementById('mainPage').classList.add('hidden');
            document.getElementById('adminPanel').classList.remove('hidden');
            loadProductsForEdit();
            loadOrders();
        }

        // 顯示主頁面
        function showMainPage() {
            isAdmin = false;
            document.getElementById('adminPanel').classList.add('hidden');
            document.getElementById('mainPage').classList.remove('hidden');
            renderProducts(productsData.school);
        }

        // 載入商品以供編輯
        function loadProductsForEdit() {
            const category = document.getElementById('categorySelect').value;
            const products = productsData[category];
            const container = document.getElementById('productEditor');
            
            container.innerHTML = '';
            
            products.forEach(product => {
                container.innerHTML += `
                    <div class="product-edit-card">
                        <img src="${product.image}" alt="${product.name}" style="width:100%; height:150px; object-fit:cover; border-radius:5px;">
                        <input type="text" class="edit-input" value="${product.name}" data-field="name" data-id="${product.id}">
                        <input type="number" class="edit-input" value="${product.price}" data-field="price" data-id="${product.id}">
                        <input type="number" class="edit-input" value="${product.stock}" data-field="stock" data-id="${product.id}">
                        <button style="background-color:#ff4444; color:white; border:none; padding:5px 10px; border-radius:3px; cursor:pointer; margin-top:5px;" 
                                onclick="deleteProduct(${product.id}, '${category}')">刪除商品</button>
                    </div>
                `;
            });
        }

        // 刪除商品
        function deleteProduct(productId, category) {
            if (confirm('確定要刪除此商品嗎？')) {
                productsData[category] = productsData[category].filter(p => p.id !== productId);
                loadProductsForEdit();
            }
        }

        // 新增商品
        function addNewProduct() {
            const category = document.getElementById('categorySelect').value;
            const newProduct = {
                id: Date.now(), // 使用時間戳作為唯一ID
                name: "新商品",
                price: 0,
                stock: 0,
                image: "https://placehold.co/250x200?text=新商品"
            };
            
            productsData[category].push(newProduct);
            loadProductsForEdit();
        }

        // 保存商品
        function saveProducts() {
            // 更新商品數據
            document.querySelectorAll('.product-edit-card').forEach(card => {
                const inputs = card.querySelectorAll('.edit-input');
                const id = parseInt(inputs[0].getAttribute('data-id'));
                const category = document.getElementById('categorySelect').value;
                
                const product = productsData[category].find(p => p.id === id);
                if (product) {
                    product.name = inputs[0].value;
                    product.price = parseInt(inputs[1].value) || 0;
                    product.stock = parseInt(inputs[2].value) || 0;
                }
            });
            
            alert('商品資訊已保存！');
            showMainPage(); // 保存後返回購物頁面
        }

        // 載入訂單
        function loadOrders() {
            // 模擬訂單數據
            const orders = JSON.parse(localStorage.getItem('orders') || '[]');
            const container = document.getElementById('orderList');
            
            if (orders.length === 0) {
                container.innerHTML = '<p style="padding:20px; text-align:center; color:#fff;">目前還沒有最新訂單</p>';
                return;
            }
            
            let html = '';
            orders.forEach(order => {
                html += `
                    <div class="order-item" style="background-color:#1a1a1a; margin:10px 0; padding:15px; border-radius:5px; border:1px solid #333;">
                        <div style="color:#fff;"><strong>帳號：</strong>${order.account}</div>
                        <div style="color:#fff;"><strong>下單時間：</strong>${order.timestamp}</div>
                        <div style="color:#fff;"><strong>商品清單：</strong></div>
                        <ul style="color:#aaa;">
                            ${order.items.map(item => {
                                const product = Object.values(productsData).flat().find(p => p.id === item.id);
                                return `<li>${product ? product.name : '未知商品'} × ${item.quantity} ($${(product ? product.price : 0) * item.quantity})</li>`;
                            }).join('')}
                        </ul>
                        <div style="color:#fff;"><strong>總金額：</strong>$${order.total}</div>
                        ${order.paymentImage ? `<div><strong>付款記錄：</strong><img src="${order.paymentImage}" style="max-width:100%; margin-top:10px; border-radius:5px;" /></div>` : ''}
                    </div>
                `;
            });
            
            container.innerHTML = html;
        }

        // 載入儲存的訂單
        function loadSavedOrder() {
            if (!currentUser) return;
            
            const savedOrders = JSON.parse(localStorage.getItem('savedOrders') || '{}');
            const savedOrder = savedOrders[currentUser];
            
            if (savedOrder) {
                cart = savedOrder.cart;
                updateCartDisplay();
                alert('已載入您上次儲存的訂單！');
            }
        }
    </script>
</body>
</html>
