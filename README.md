<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Supermarket Search & Navigation System</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
            padding-bottom: 40px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            background: linear-gradient(135deg, #2c8c3f 0%, #4CAF50 100%);
            color: white;
            padding: 25px 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            margin-bottom: 30px;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo i {
            font-size: 2.5rem;
        }

        .logo h1 {
            font-size: 2.2rem;
            font-weight: 700;
        }

        .subtitle {
            font-size: 1.1rem;
            opacity: 0.9;
            margin-top: 5px;
        }

        .search-container {
            background-color: white;
            border-radius: 50px;
            padding: 5px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            width: 450px;
            display: flex;
        }

        .search-input {
            border: none;
            padding: 15px 20px;
            font-size: 1.1rem;
            border-radius: 50px;
            flex-grow: 1;
            outline: none;
        }

        .search-btn {
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }

        .search-btn:hover {
            background-color: #3d8b40;
            transform: scale(1.05);
        }

        .main-content {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 30px;
        }

        .sidebar {
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            height: fit-content;
        }

        .sidebar h3 {
            color: #2c8c3f;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #eee;
            font-size: 1.4rem;
        }

        .category-list {
            list-style: none;
        }

        .category-item {
            padding: 12px 15px;
            margin-bottom: 8px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .category-item:hover {
            background-color: #f0f9f1;
        }

        .category-item.active {
            background-color: #e8f5e9;
            color: #2c8c3f;
            font-weight: 600;
        }

        .category-count {
            background-color: #4CAF50;
            color: white;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
        }

        .content-area {
            display: flex;
            flex-direction: column;
            gap: 30px;
        }

        .aisle-map {
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .aisle-map h3 {
            color: #2c8c3f;
            margin-bottom: 20px;
            font-size: 1.4rem;
        }

        .map-container {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 10px;
            margin-top: 20px;
        }

        .map-zone {
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            font-weight: 600;
            color: white;
            min-height: 80px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .zone-1 { background-color: #8BC34A; }
        .zone-2 { background-color: #2196F3; }
        .zone-3 { background-color: #FF9800; }
        .zone-4 { background-color: #9C27B0; }
        .zone-5 { background-color: #00BCD4; }
        .zone-6 { background-color: #795548; }

        .zone-label {
            font-size: 1.1rem;
            margin-bottom: 5px;
        }

        .zone-aisles {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        .results-section {
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .results-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .results-header h3 {
            color: #2c8c3f;
            font-size: 1.4rem;
        }

        .results-count {
            color: #666;
            font-size: 1rem;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }

        .product-card {
            border: 1px solid #e0e0e0;
            border-radius: 10px;
            padding: 20px;
            transition: all 0.3s;
            cursor: pointer;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
            border-color: #4CAF50;
        }

        .product-name {
            font-weight: 600;
            font-size: 1.1rem;
            margin-bottom: 8px;
            color: #333;
        }

        .product-category {
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 10px;
        }

        .product-location {
            display: flex;
            justify-content: space-between;
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px dashed #eee;
        }

        .aisle-info {
            display: flex;
            align-items: center;
            gap: 5px;
            color: #2c8c3f;
            font-weight: 600;
        }

        .shelf-info {
            color: #FF9800;
            font-weight: 600;
        }

        .item-detail {
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            display: none;
        }

        .item-detail.active {
            display: block;
        }

        .detail-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 25px;
        }

        .detail-name {
            font-size: 1.8rem;
            color: #333;
            margin-bottom: 5px;
        }

        .detail-category {
            color: #4CAF50;
            font-size: 1.1rem;
            font-weight: 600;
        }

        .detail-close {
            background: none;
            border: none;
            font-size: 1.5rem;
            color: #999;
            cursor: pointer;
            transition: color 0.2s;
        }

        .detail-close:hover {
            color: #ff5252;
        }

        .detail-body {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 30px;
        }

        .detail-info h4, .detail-location h4 {
            color: #2c8c3f;
            margin-bottom: 15px;
            font-size: 1.2rem;
        }

        .detail-location-card {
            background-color: #f9f9f9;
            padding: 20px;
            border-radius: 10px;
            border-left: 5px solid #4CAF50;
        }

        .location-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 12px;
            padding-bottom: 12px;
            border-bottom: 1px dashed #ddd;
        }

        .location-row:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }

        .location-label {
            color: #666;
            font-weight: 500;
        }

        .location-value {
            font-weight: 600;
            color: #333;
        }

        .directions-btn {
            background-color: #4CAF50;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 20px;
            transition: background-color 0.3s;
        }

        .directions-btn:hover {
            background-color: #3d8b40;
        }

        .aisle-visual {
            width: 100%;
            height: 200px;
            background-color: #f5f5f5;
            border-radius: 10px;
            margin-top: 15px;
            position: relative;
            overflow: hidden;
        }

        .shelf {
            position: absolute;
            width: 100%;
            height: 30px;
            background-color: #8D6E63;
            border-bottom: 3px solid #6D4C41;
        }

        .shelf-1 { bottom: 10px; }
        .shelf-2 { bottom: 50px; }
        .shelf-3 { bottom: 90px; }
        .shelf-4 { bottom: 130px; }
        .shelf-5 { bottom: 170px; }

        .item-marker {
            position: absolute;
            width: 40px;
            height: 40px;
            background-color: #FF9800;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10;
        }

        .shelf-label {
            position: absolute;
            right: 10px;
            color: #666;
            font-weight: bold;
        }

        footer {
            text-align: center;
            margin-top: 40px;
            color: #666;
            font-size: 0.9rem;
        }

        @media (max-width: 992px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .search-container {
                width: 350px;
            }
            
            .header-content {
                flex-direction: column;
                align-items: flex-start;
                gap: 20px;
            }
            
            .map-container {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        @media (max-width: 768px) {
            .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
            
            .detail-body {
                grid-template-columns: 1fr;
            }
            
            .map-container {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 576px) {
            .search-container {
                width: 100%;
            }
            
            .product-grid {
                grid-template-columns: 1fr;
            }
            
            .map-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-shopping-cart"></i>
                    <div>
                        <h1>Supermarket Navigator</h1>
                        <div class="subtitle">Find any item in the store with exact aisle location</div>
                    </div>
                </div>
                <div class="search-container">
                    <input type="text" class="search-input" id="searchInput" placeholder="Search for an item (e.g., 'apples', 'milk', 'bread')">
                    <button class="search-btn" id="searchBtn">
                        <i class="fas fa-search"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <div class="container">
        <div class="main-content">
            <div class="sidebar">
                <h3><i class="fas fa-list-alt"></i> Product Categories</h3>
                <ul class="category-list" id="categoryList">
                    <!-- Categories will be populated by JavaScript -->
                </ul>
            </div>
            
            <div class="content-area">
                <div class="aisle-map">
                    <h3><i class="fas fa-map-signs"></i> Store Layout Map</h3>
                    <div class="map-container">
                        <div class="map-zone zone-1">
                            <div class="zone-label">Zone 1</div>
                            <div class="zone-aisles">Aisles 1-5</div>
                            <div>Fresh Produce</div>
                        </div>
                        <div class="map-zone zone-2">
                            <div class="zone-label">Zone 2</div>
                            <div class="zone-aisles">Aisles 6-10</div>
                            <div>Dairy & Chilled</div>
                        </div>
                        <div class="map-zone zone-3">
                            <div class="zone-label">Zone 3</div>
                            <div class="zone-aisles">Aisles 11-14</div>
                            <div>Meat & Seafood</div>
                        </div>
                        <div class="map-zone zone-4">
                            <div class="zone-label">Zone 4</div>
                            <div class="zone-aisles">Aisles 15-16</div>
                            <div>Bakery</div>
                        </div>
                        <div class="map-zone zone-5">
                            <div class="zone-label">Zone 5</div>
                            <div class="zone-aisles">Aisles 17-20</div>
                            <div>Frozen Foods</div>
                        </div>
                        <div class="map-zone zone-6">
                            <div class="zone-label">Zone 6</div>
                            <div class="zone-aisles">Aisles 21-30</div>
                            <div>Pantry</div>
                        </div>
                    </div>
                </div>
                
                <div class="results-section">
                    <div class="results-header">
                        <h3><i class="fas fa-search"></i> Search Results</h3>
                        <div class="results-count" id="resultsCount">Showing 0 items</div>
                    </div>
                    <div class="product-grid" id="productGrid">
                        <!-- Products will be populated by JavaScript -->
                    </div>
                </div>
                
                <div class="item-detail" id="itemDetail">
                    <div class="detail-header">
                        <div>
                            <h2 class="detail-name" id="detailName">Product Name</h2>
                            <div class="detail-category" id="detailCategory">Category</div>
                        </div>
                        <button class="detail-close" id="detailClose">
                            <i class="fas fa-times"></i>
                        </button>
                    </div>
                    <div class="detail-body">
                        <div class="detail-info">
                            <h4>Product Information</h4>
                            <p id="detailDescription">Product description will appear here.</p>
                            <div class="aisle-visual" id="aisleVisual">
                                <!-- Shelf visualization will be added by JavaScript -->
                            </div>
                        </div>
                        <div class="detail-location">
                            <h4>Store Location</h4>
                            <div class="detail-location-card">
                                <div class="location-row">
                                    <span class="location-label">Aisle:</span>
                                    <span class="location-value" id="detailAisle">-</span>
                                </div>
                                <div class="location-row">
                                    <span class="location-label">Section:</span>
                                    <span class="location-value" id="detailSection">-</span>
                                </div>
                                <div class="location-row">
                                    <span class="location-label">Shelf Level:</span>
                                    <span class="location-value" id="detailShelf">-</span>
                                </div>
                                <div class="location-row">
                                    <span class="location-label">Position:</span>
                                    <span class="location-value" id="detailPosition">-</span>
                                </div>
                                <div class="location-row">
                                    <span class="location-label">Zone:</span>
                                    <span class="location-value" id="detailZone">-</span>
                                </div>
                            </div>
                            <button class="directions-btn" id="directionsBtn">
                                <i class="fas fa-directions"></i> Get Directions to This Item
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <footer>
            <p>Supermarket Navigation System &copy; 2023 | All product data is simulated for demonstration purposes</p>
            <p>This is a standalone application that runs entirely in your browser</p>
        </footer>
    </div>

    <script>
        // Supermarket Database
        const supermarketData = {
            aisles: [
                { id: 1, number: "1", name: "Fresh Fruits", zone: "Fresh Produce", side: "A", startPos: 1, endPos: 40 },
                { id: 2, number: "1", name: "Fresh Fruits", zone: "Fresh Produce", side: "B", startPos: 41, endPos: 80 },
                { id: 3, number: "2", name: "Fresh Vegetables", zone: "Fresh Produce", side: "A", startPos: 1, endPos: 40 },
                { id: 4, number: "2", name: "Fresh Vegetables", zone: "Fresh Produce", side: "B", startPos: 41, endPos: 80 },
                { id: 5, number: "3", name: "Organic Produce", zone: "Fresh Produce", side: "A", startPos: 1, endPos: 80 },
                { id: 6, number: "4", name: "Salad Bar & Pre-cut", zone: "Fresh Produce", side: "A", startPos: 1, endPos: 40 },
                { id: 7, number: "5", name: "Fresh Herbs", zone: "Fresh Produce", side: "A", startPos: 1, endPos: 30 },
                { id: 8, number: "6", name: "Milk & Cream", zone: "Dairy & Chilled", side: "A", startPos: 1, endPos: 50 },
                { id: 9, number: "7", name: "Cheese & Butter", zone: "Dairy & Chilled", side: "A", startPos: 1, endPos: 60 },
                { id: 10, number: "8", name: "Yogurt & Dairy Desserts", zone: "Dairy & Chilled", side: "A", startPos: 1, endPos: 70 },
                { id: 11, number: "9", name: "Eggs & Alternatives", zone: "Dairy & Chilled", side: "A", startPos: 1, endPos: 40 },
                { id: 12, number: "10", name: "Chilled Juices", zone: "Dairy & Chilled", side: "A", startPos: 1, endPos: 50 },
                { id: 13, number: "11", name: "Beef & Pork", zone: "Meat & Seafood", side: "A", startPos: 1, endPos: 60 },
                { id: 14, number: "12", name: "Poultry", zone: "Meat & Seafood", side: "A", startPos: 1, endPos: 50 },
                { id: 15, number: "13", name: "Seafood", zone: "Meat & Seafood", side: "A", startPos: 1, endPos: 40 },
                { id: 16, number: "14", name: "Deli & Cured Meats", zone: "Meat & Seafood", side: "A", startPos: 1, endPos: 60 },
                { id: 17, number: "15", name: "Fresh Bread & Rolls", zone: "Bakery", side: "A", startPos: 1, endPos: 50 },
                { id: 18, number: "16", name: "Pastries & Desserts", zone: "Bakery", side: "A", startPos: 1, endPos: 50 },
                { id: 19, number: "17", name: "Frozen Vegetables", zone: "Frozen Foods", side: "A", startPos: 1, endPos: 50 },
                { id: 20, number: "18", name: "Frozen Meals & Pizzas", zone: "Frozen Foods", side: "A", startPos: 1, endPos: 70 },
                { id: 21, number: "19", name: "Ice Cream & Desserts", zone: "Frozen Foods", side: "A", startPos: 1, endPos: 60 },
                { id: 22, number: "20", name: "Frozen Seafood & Meat", zone: "Frozen Foods", side: "A", startPos: 1, endPos: 40 },
                { id: 23, number: "21", name: "Canned Goods", zone: "Pantry", side: "A", startPos: 1, endPos: 80 },
                { id: 24, number: "22", name: "Pasta & Rice", zone: "Pantry", side: "A", startPos: 1, endPos: 70 },
                { id: 25, number: "23", name: "Cooking Oils & Spices", zone: "Pantry", side: "A", startPos: 1, endPos: 60 },
                { id: 26, number: "24", name: "Baking Supplies", zone: "Pantry", side: "A", startPos: 1, endPos: 70 },
                { id: 27, number: "25", name: "Breakfast Cereals", zone: "Pantry", side: "A", startPos: 1, endPos: 50 },
                { id: 28, number: "26", name: "Snacks & Cookies", zone: "Pantry", side: "A", startPos: 1, endPos: 80 },
                { id: 29, number: "27", name: "Beverages", zone: "Pantry", side: "A", startPos: 1, endPos: 70 },
                { id: 30, number: "28", name: "Coffee & Tea", zone: "Pantry", side: "A", startPos: 1, endPos: 60 },
                { id: 31, number: "29", name: "Condiments & Sauces", zone: "Pantry", side: "A", startPos: 1, endPos: 80 },
                { id: 32, number: "30", name: "International Foods", zone: "Pantry", side: "A", startPos: 1, endPos: 60 }
            ],
            
            categories: [
                { id: 1, name: "Fruits", count: 15 },
                { id: 2, name: "Vegetables", count: 18 },
                { id: 3, name: "Dairy & Eggs", count: 22 },
                { id: 4, name: "Meat & Poultry", count: 16 },
                { id: 5, name: "Seafood", count: 12 },
                { id: 6, name: "Bakery", count: 14 },
                { id: 7, name: "Frozen Foods", count: 18 },
                { id: 8, name: "Canned Goods", count: 12 },
                { id: 9, name: "Pasta, Rice & Grains", count: 14 },
                { id: 10, name: "Cooking Essentials", count: 16 },
                { id: 11, name: "Baking Supplies", count: 13 },
                { id: 12, name: "Breakfast Foods", count: 15 },
                { id: 13, name: "Snacks & Cookies", count: 20 },
                { id: 14, name: "Beverages", count: 18 },
                { id: 15, name: "Coffee & Tea", count: 10 },
                { id: 16, name: "Condiments & Sauces", count: 16 },
                { id: 17, name: "International Foods", count: 12 },
                { id: 18, name: "Organic & Health", count: 14 }
            ],
            
            // Over 200 products with specific aisle locations
            products: [
                // Fresh Fruits (15 items)
                { id: 1, name: "Red Apples", category: "Fruits", aisleId: 1, shelf: 3, position: 15, brand: "Fresh Farms" },
                { id: 2, name: "Green Apples", category: "Fruits", aisleId: 1, shelf: 3, position: 18, brand: "Fresh Farms" },
                { id: 3, name: "Bananas", category: "Fruits", aisleId: 1, shelf: 2, position: 5, brand: "Chiquita" },
                { id: 4, name: "Oranges", category: "Fruits", aisleId: 2, shelf: 3, position: 22, brand: "Sunkist" },
                { id: 5, name: "Strawberries", category: "Fruits", aisleId: 2, shelf: 1, position: 10, brand: "Driscoll's" },
                { id: 6, name: "Blueberries", category: "Fruits", aisleId: 2, shelf: 1, position: 12, brand: "Driscoll's" },
                { id: 7, name: "Grapes (Red)", category: "Fruits", aisleId: 1, shelf: 2, position: 25, brand: "Fresh Farms" },
                { id: 8, name: "Grapes (Green)", category: "Fruits", aisleId: 1, shelf: 2, position: 28, brand: "Fresh Farms" },
                { id: 9, name: "Pineapples", category: "Fruits", aisleId: 1, shelf: 4, position: 35, brand: "Del Monte" },
                { id: 10, name: "Watermelons", category: "Fruits", aisleId: 1, shelf: 1, position: 1, brand: "Local" },
                { id: 11, name: "Cantaloupe", category: "Fruits", aisleId: 1, shelf: 1, position: 3, brand: "Local" },
                { id: 12, name: "Mangoes", category: "Fruits", aisleId: 1, shelf: 3, position: 32, brand: "Mexican Import" },
                { id: 13, name: "Peaches", category: "Fruits", aisleId: 1, shelf: 3, position: 40, brand: "Local" },
                { id: 14, name: "Pears", category: "Fruits", aisleId: 1, shelf: 3, position: 38, brand: "Fresh Farms" },
                { id: 15, name: "Lemons", category: "Fruits", aisleId: 2, shelf: 3, position: 26, brand: "Sunkist" },
                
                // Fresh Vegetables (18 items)
                { id: 16, name: "Carrots", category: "Vegetables", aisleId: 3, shelf: 2, position: 12, brand: "Bunny Luv" },
                { id: 17, name: "Broccoli", category: "Vegetables", aisleId: 3, shelf: 2, position: 15, brand: "Mann's" },
                { id: 18, name: "Cauliflower", category: "Vegetables", aisleId: 3, shelf: 2, position: 18, brand: "Mann's" },
                { id: 19, name: "Potatoes (Russet)", category: "Vegetables", aisleId: 4, shelf: 1, position: 5, brand: "Idaho" },
                { id: 20, name: "Potatoes (Red)", category: "Vegetables", aisleId: 4, shelf: 1, position: 8, brand: "Idaho" },
                { id: 21, name: "Onions (Yellow)", category: "Vegetables", aisleId: 4, shelf: 1, position: 12, brand: "Local" },
                { id: 22, name: "Onions (Red)", category: "Vegetables", aisleId: 4, shelf: 1, position: 15, brand: "Local" },
                { id: 23, name: "Garlic", category: "Vegetables", aisleId: 4, shelf: 2, position: 20, brand: "Christopher Ranch" },
                { id: 24, name: "Tomatoes", category: "Vegetables", aisleId: 3, shelf: 3, position: 22, brand: "Local" },
                { id: 25, name: "Romaine Lettuce", category: "Vegetables", aisleId: 3, shelf: 1, position: 3, brand: "Earthbound Farm" },
                { id: 26, name: "Iceberg Lettuce", category: "Vegetables", aisleId: 3, shelf: 1, position: 5, brand: "Local" },
                { id: 27, name: "Spinach", category: "Vegetables", aisleId: 3, shelf: 1, position: 8, brand: "Earthbound Farm" },
                { id: 28, name: "Bell Peppers (Green)", category: "Vegetables", aisleId: 3, shelf: 3, position: 25, brand: "Local" },
                { id: 29, name: "Bell Peppers (Red)", category: "Vegetables", aisleId: 3, shelf: 3, position: 28, brand: "Local" },
                { id: 30, name: "Cucumbers", category: "Vegetables", aisleId: 3, shelf: 3, position: 32, brand: "Local" },
                { id: 31, name: "Zucchini", category: "Vegetables", aisleId: 3, shelf: 3, position: 35, brand: "Local" },
                { id: 32, name: "Mushrooms (White)", category: "Vegetables", aisleId: 7, shelf: 2, position: 15, brand: "Monterey" },
                { id: 33, name: "Mushrooms (Portobello)", category: "Vegetables", aisleId: 7, shelf: 2, position: 18, brand: "Monterey" },
                
                // Dairy & Eggs (22 items)
                { id: 34, name: "Whole Milk", category: "Dairy & Eggs", aisleId: 8, shelf: 2, position: 5, brand: "Organic Valley" },
                { id: 35, name: "2% Reduced Fat Milk", category: "Dairy & Eggs", aisleId: 8, shelf: 2, position: 10, brand: "Organic Valley" },
                { id: 36, name: "Skim Milk", category: "Dairy & Eggs", aisleId: 8, shelf: 2, position: 15, brand: "Organic Valley" },
                { id: 37, name: "Heavy Cream", category: "Dairy & Eggs", aisleId: 8, shelf: 3, position: 20, brand: "Horizon" },
                { id: 38, name: "Half & Half", category: "Dairy & Eggs", aisleId: 8, shelf: 3, position: 22, brand: "Horizon" },
                { id: 39, name: "Cheddar Cheese", category: "Dairy & Eggs", aisleId: 9, shelf: 3, position: 15, brand: "Tillamook" },
                { id: 40, name: "Mozzarella Cheese", category: "Dairy & Eggs", aisleId: 9, shelf: 3, position: 18, brand: "Tillamook" },
                { id: 41, name: "Swiss Cheese", category: "Dairy & Eggs", aisleId: 9, shelf: 3, position: 22, brand: "Tillamook" },
                { id: 42, name: "Cream Cheese", category: "Dairy & Eggs", aisleId: 9, shelf: 2, position: 8, brand: "Philadelphia" },
                { id: 43, name: "Butter (Salted)", category: "Dairy & Eggs", aisleId: 9, shelf: 2, position: 12, brand: "Land O'Lakes" },
                { id: 44, name: "Butter (Unsalted)", category: "Dairy & Eggs", aisleId: 9, shelf: 2, position: 15, brand: "Land O'Lakes" },
                { id: 45, name: "Greek Yogurt", category: "Dairy & Eggs", aisleId: 10, shelf: 3, position: 20, brand: "Chobani" },
                { id: 46, name: "Plain Yogurt", category: "Dairy & Eggs", aisleId: 10, shelf: 3, position: 25, brand: "Chobani" },
                { id: 47, name: "Vanilla Yogurt", category: "Dairy & Eggs", aisleId: 10, shelf: 3, position: 28, brand: "Yoplait" },
                { id: 48, name: "Strawberry Yogurt", category: "Dairy & Eggs", aisleId: 10, shelf: 3, position: 32, brand: "Yoplait" },
                { id: 49, name: "Large Eggs (White)", category: "Dairy & Eggs", aisleId: 11, shelf: 2, position: 10, brand: "Eggland's Best" },
                { id: 50, name: "Large Eggs (Brown)", category: "Dairy & Eggs", aisleId: 11, shelf: 2, position: 15, brand: "Eggland's Best" },
                { id: 51, name: "Extra Large Eggs", category: "Dairy & Eggs", aisleId: 11, shelf: 2, position: 18, brand: "Eggland's Best" },
                { id: 52, name: "Egg Whites", category: "Dairy & Eggs", aisleId: 11, shelf: 3, position: 22, brand: "Egg Beaters" },
                { id: 53, name: "Almond Milk", category: "Dairy & Eggs", aisleId: 12, shelf: 3, position: 25, brand: "Silk" },
                { id: 54, name: "Soy Milk", category: "Dairy & Eggs", aisleId: 12, shelf: 3, position: 28, brand: "Silk" },
                { id: 55, name: "Orange Juice", category: "Dairy & Eggs", aisleId: 12, shelf: 2, position: 15, brand: "Tropicana" },
                
                // Meat & Poultry (16 items)
                { id: 56, name: "Ground Beef (80/20)", category: "Meat & Poultry", aisleId: 13, shelf: 1, position: 10, brand: "Certified Angus" },
                { id: 57, name: "Ground Beef (93/7)", category: "Meat & Poultry", aisleId: 13, shelf: 1, position: 12, brand: "Certified Angus" },
                { id: 58, name: "Beef Steak (Ribeye)", category: "Meat & Poultry", aisleId: 13, shelf: 2, position: 20, brand: "Certified Angus" },
                { id: 59, name: "Beef Steak (Sirloin)", category: "Meat & Poultry", aisleId: 13, shelf: 2, position: 22, brand: "Certified Angus" },
                { id: 60, name: "Pork Chops", category: "Meat & Poultry", aisleId: 13, shelf: 3, position: 30, brand: "Smithfield" },
                { id: 61, name: "Pork Tenderloin", category: "Meat & Poultry", aisleId: 13, shelf: 3, position: 32, brand: "Smithfield" },
                { id: 62, name: "Bacon", category: "Meat & Poultry", aisleId: 16, shelf: 3, position: 25, brand: "Oscar Mayer" },
                { id: 63, name: "Chicken Breast (Boneless)", category: "Meat & Poultry", aisleId: 14, shelf: 1, position: 10, brand: "Tyson" },
                { id: 64, name: "Chicken Thighs (Boneless)", category: "Meat & Poultry", aisleId: 14, shelf: 1, position: 12, brand: "Tyson" },
                { id: 65, name: "Chicken Wings", category: "Meat & Poultry", aisleId: 14, shelf: 2, position: 20, brand: "Tyson" },
                { id: 66, name: "Whole Chicken", category: "Meat & Poultry", aisleId: 14, shelf: 2, position: 22, brand: "Perdue" },
                { id: 67, name: "Turkey Breast", category: "Meat & Poultry", aisleId: 14, shelf: 3, position: 30, brand: "Butterball" },
                { id: 68, name: "Ground Turkey", category: "Meat & Poultry", aisleId: 14, shelf: 3, position: 32, brand: "Butterball" },
                { id: 69, name: "Ham (Sliced)", category: "Meat & Poultry", aisleId: 16, shelf: 2, position: 18, brand: "Hillshire Farm" },
                { id: 70, name: "Salami", category: "Meat & Poultry", aisleId: 16, shelf: 2, position: 22, brand: "Genoa" },
                { id: 71, name: "Pepperoni", category: "Meat & Poultry", aisleId: 16, shelf: 2, position: 25, brand: "Hormel" },
                
                // Seafood (12 items)
                { id: 72, name: "Salmon Fillets", category: "Seafood", aisleId: 15, shelf: 1, position: 10, brand: "Farm Raised" },
                { id: 73, name: "Tilapia Fillets", category: "Seafood", aisleId: 15, shelf: 1, position: 12, brand: "Farm Raised" },
                { id: 74, name: "Cod Fillets", category: "Seafood", aisleId: 15, shelf: 2, position: 18, brand: "Wild Caught" },
                { id: 75, name: "Shrimp (Large)", category: "Seafood", aisleId: 15, shelf: 2, position: 22, brand: "Wild Caught" },
                { id: 76, name: "Shrimp (Medium)", category: "Seafood", aisleId: 15, shelf: 2, position: 25, brand: "Farm Raised" },
                { id: 77, name: "Crab Meat", category: "Seafood", aisleId: 15, shelf: 3, position: 30, brand: "Phillips" },
                { id: 78, name: "Lobster Tails", category: "Seafood", aisleId: 15, shelf: 3, position: 32, brand: "Maine" },
                { id: 79, name: "Scallops", category: "Seafood", aisleId: 15, shelf: 3, position: 35, brand: "Sea" },
                { id: 80, name: "Tuna Steaks", category: "Seafood", aisleId: 15, shelf: 1, position: 8, brand: "Wild Caught" },
                { id: 81, name: "Mahi Mahi", category: "Seafood", aisleId: 15, shelf: 1, position: 5, brand: "Wild Caught" },
                { id: 82, name: "Clams", category: "Seafood", aisleId: 15, shelf: 4, position: 38, brand: "Little Neck" },
                { id: 83, name: "Mussels", category: "Seafood", aisleId: 15, shelf: 4, position: 40, brand: "PEI" },
                
                // Bakery (14 items)
                { id: 84, name: "White Bread", category: "Bakery", aisleId: 17, shelf: 3, position: 20, brand: "Wonder" },
                { id: 85, name: "Wheat Bread", category: "Bakery", aisleId: 17, shelf: 3, position: 22, brand: "Nature's Own" },
                { id: 86, name: "Whole Grain Bread", category: "Bakery", aisleId: 17, shelf: 3, position: 25, brand: "Dave's Killer Bread" },
                { id: 87, name: "Baguette", category: "Bakery", aisleId: 17, shelf: 4, position: 30, brand: "Fresh Baked" },
                { id: 88, name: "Hamburger Buns", category: "Bakery", aisleId: 17, shelf: 2, position: 15, brand: "Wonder" },
                { id: 89, name: "Hot Dog Buns", category: "Bakery", aisleId: 17, shelf: 2, position: 18, brand: "Wonder" },
                { id: 90, name: "Bagels (Plain)", category: "Bakery", aisleId: 17, shelf: 3, position: 28, brand: "Thomas'" },
                { id: 91, name: "Bagels (Everything)", category: "Bakery", aisleId: 17, shelf: 3, position: 30, brand: "Thomas'" },
                { id: 92, name: "Croissants", category: "Bakery", aisleId: 18, shelf: 2, position: 20, brand: "Fresh Baked" },
                { id: 93, name: "Chocolate Chip Cookies", category: "Bakery", aisleId: 18, shelf: 3, position: 25, brand: "Chips Ahoy!" },
                { id: 94, name: "Oatmeal Cookies", category: "Bakery", aisleId: 18, shelf: 3, position: 28, brand: "Pepperidge Farm" },
                { id: 95, name: "Apple Pie", category: "Bakery", aisleId: 18, shelf: 4, position: 35, brand: "Mrs. Smith's" },
                { id: 96, name: "Blueberry Muffins", category: "Bakery", aisleId: 18, shelf: 2, position: 22, brand: "Entenmann's" },
                { id: 97, name: "Banana Nut Bread", category: "Bakery", aisleId: 18, shelf: 4, position: 38, brand: "Fresh Baked" },
                
                // Frozen Foods (18 items)
                { id: 98, name: "Frozen Peas", category: "Frozen Foods", aisleId: 19, shelf: 2, position: 15, brand: "Birds Eye" },
                { id: 99, name: "Frozen Corn", category: "Frozen Foods", aisleId: 19, shelf: 2, position: 18, brand: "Birds Eye" },
                { id: 100, name: "Frozen Broccoli", category: "Frozen Foods", aisleId: 19, shelf: 2, position: 20, brand: "Birds Eye" },
                { id: 101, name: "Frozen Mixed Vegetables", category: "Frozen Foods", aisleId: 19, shelf: 2, position: 22, brand: "Birds Eye" },
                { id: 102, name: "Frozen Strawberries", category: "Frozen Foods", aisleId: 19, shelf: 3, position: 25, brand: "Dole" },
                { id: 103, name: "Frozen Blueberries", category: "Frozen Foods", aisleId: 19, shelf: 3, position: 28, brand: "Dole" },
                { id: 104, name: "Frozen Pizza (Pepperoni)", category: "Frozen Foods", aisleId: 20, shelf: 3, position: 30, brand: "DiGiorno" },
                { id: 105, name: "Frozen Pizza (Cheese)", category: "Frozen Foods", aisleId: 20, shelf: 3, position: 32, brand: "DiGiorno" },
                { id: 106, name: "Frozen Lasagna", category: "Frozen Foods", aisleId: 20, shelf: 2, position: 22, brand: "Stouffer's" },
                { id: 107, name: "Frozen Mac & Cheese", category: "Frozen Foods", aisleId: 20, shelf: 2, position: 25, brand: "Stouffer's" },
                { id: 108, name: "Ice Cream (Vanilla)", category: "Frozen Foods", aisleId: 21, shelf: 1, position: 10, brand: "Ben & Jerry's" },
                { id: 109, name: "Ice Cream (Chocolate)", category: "Frozen Foods", aisleId: 21, shelf: 1, position: 12, brand: "Ben & Jerry's" },
                { id: 110, name: "Ice Cream (Strawberry)", category: "Frozen Foods", aisleId: 21, shelf: 1, position: 15, brand: "Häagen-Dazs" },
                { id: 111, name: "Frozen Waffles", category: "Frozen Foods", aisleId: 20, shelf: 4, position: 35, brand: "Eggo" },
                { id: 112, name: "Frozen French Fries", category: "Frozen Foods", aisleId: 19, shelf: 1, position: 8, brand: "Ore-Ida" },
                { id: 113, name: "Frozen Onion Rings", category: "Frozen Foods", aisleId: 19, shelf: 1, position: 10, brand: "Ore-Ida" },
                { id: 114, name: "Frozen Chicken Nuggets", category: "Frozen Foods", aisleId: 22, shelf: 2, position: 18, brand: "Tyson" },
                { id: 115, name: "Frozen Fish Sticks", category: "Frozen Foods", aisleId: 22, shelf: 2, position: 22, brand: "Gorton's" },
                
                // Canned Goods (12 items)
                { id: 116, name: "Canned Tomatoes", category: "Canned Goods", aisleId: 23, shelf: 3, position: 25, brand: "Hunt's" },
                { id: 117, name: "Canned Tomato Sauce", category: "Canned Goods", aisleId: 23, shelf: 3, position: 28, brand: "Hunt's" },
                { id: 118, name: "Canned Corn", category: "Canned Goods", aisleId: 23, shelf: 2, position: 20, brand: "Del Monte" },
                { id: 119, name: "Canned Green Beans", category: "Canned Goods", aisleId: 23, shelf: 2, position: 22, brand: "Del Monte" },
                { id: 120, name: "Canned Peas", category: "Canned Goods", aisleId: 23, shelf: 2, position: 25, brand: "Del Monte" },
                { id: 121, name: "Canned Tuna", category: "Canned Goods", aisleId: 23, shelf: 4, position: 30, brand: "StarKist" },
                { id: 122, name: "Canned Salmon", category: "Canned Goods", aisleId: 23, shelf: 4, position: 32, brand: "Bumble Bee" },
                { id: 123, name: "Canned Chicken", category: "Canned Goods", aisleId: 23, shelf: 4, position: 35, brand: "Swanson" },
                { id: 124, name: "Canned Beans (Black)", category: "Canned Goods", aisleId: 23, shelf: 3, position: 38, brand: "Bush's" },
                { id: 125, name: "Canned Beans (Kidney)", category: "Canned Goods", aisleId: 23, shelf: 3, position: 40, brand: "Bush's" },
                { id: 126, name: "Canned Beans (Pinto)", category: "Canned Goods", aisleId: 23, shelf: 3, position: 42, brand: "Bush's" },
                { id: 127, name: "Canned Soup (Chicken Noodle)", category: "Canned Goods", aisleId: 23, shelf: 5, position: 45, brand: "Campbell's" },
                
                // Pasta, Rice & Grains (14 items)
                { id: 128, name: "Spaghetti", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 3, position: 25, brand: "Barilla" },
                { id: 129, name: "Penne Pasta", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 3, position: 28, brand: "Barilla" },
                { id: 130, name: "Fettuccine", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 3, position: 30, brand: "Barilla" },
                { id: 131, name: "Lasagna Noodles", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 3, position: 32, brand: "Barilla" },
                { id: 132, name: "White Rice", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 2, position: 20, brand: "Uncle Ben's" },
                { id: 133, name: "Brown Rice", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 2, position: 22, brand: "Uncle Ben's" },
                { id: 134, name: "Basmati Rice", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 2, position: 25, brand: "Royal" },
                { id: 135, name: "Jasmine Rice", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 2, position: 28, brand: "Royal" },
                { id: 136, name: "Quinoa", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 4, position: 35, brand: "Ancient Harvest" },
                { id: 137, name: "Couscous", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 4, position: 38, brand: "Near East" },
                { id: 138, name: "Oatmeal", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 4, position: 40, brand: "Quaker" },
                { id: 139, name: "Instant Rice", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 2, position: 18, brand: "Minute Rice" },
                { id: 140, name: "Macaroni", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 3, position: 34, brand: "Barilla" },
                { id: 141, name: "Orzo", category: "Pasta, Rice & Grains", aisleId: 24, shelf: 3, position: 36, brand: "Barilla" },
                
                // Cooking Essentials (16 items)
                { id: 142, name: "Olive Oil", category: "Cooking Essentials", aisleId: 25, shelf: 3, position: 25, brand: "Bertolli" },
                { id: 143, name: "Vegetable Oil", category: "Cooking Essentials", aisleId: 25, shelf: 3, position: 28, brand: "Crisco" },
                { id: 144, name: "Canola Oil", category: "Cooking Essentials", aisleId: 25, shelf: 3, position: 30, brand: "Wesson" },
                { id: 145, name: "Salt", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 15, brand: "Morton" },
                { id: 146, name: "Black Pepper", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 18, brand: "McCormick" },
                { id: 147, name: "Garlic Powder", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 20, brand: "McCormick" },
                { id: 148, name: "Onion Powder", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 22, brand: "McCormick" },
                { id: 149, name: "Oregano", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 25, brand: "McCormick" },
                { id: 150, name: "Basil", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 28, brand: "McCormick" },
                { id: 151, name: "Cumin", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 30, brand: "McCormick" },
                { id: 152, name: "Paprika", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 32, brand: "McCormick" },
                { id: 153, name: "Cinnamon", category: "Cooking Essentials", aisleId: 25, shelf: 2, position: 35, brand: "McCormick" },
                { id: 154, name: "Soy Sauce", category: "Cooking Essentials", aisleId: 31, shelf: 3, position: 40, brand: "Kikkoman" },
                { id: 155, name: "Vinegar (White)", category: "Cooking Essentials", aisleId: 25, shelf: 4, position: 38, brand: "Heinz" },
                { id: 156, name: "Vinegar (Apple Cider)", category: "Cooking Essentials", aisleId: 25, shelf: 4, position: 40, brand: "Bragg" },
                { id: 157, name: "Baking Soda", category: "Cooking Essentials", aisleId: 26, shelf: 2, position: 20, brand: "Arm & Hammer" },
                
                // Baking Supplies (13 items)
                { id: 158, name: "All-Purpose Flour", category: "Baking Supplies", aisleId: 26, shelf: 3, position: 25, brand: "Gold Medal" },
                { id: 159, name: "Whole Wheat Flour", category: "Baking Supplies", aisleId: 26, shelf: 3, position: 28, brand: "Gold Medal" },
                { id: 160, name: "Sugar (White)", category: "Baking Supplies", aisleId: 26, shelf: 3, position: 30, brand: "Domino" },
                { id: 161, name: "Sugar (Brown)", category: "Baking Supplies", aisleId: 26, shelf: 3, position: 32, brand: "Domino" },
                { id: 162, name: "Powdered Sugar", category: "Baking Supplies", aisleId: 26, shelf: 3, position: 35, brand: "Domino" },
                { id: 163, name: "Baking Powder", category: "Baking Supplies", aisleId: 26, shelf: 2, position: 22, brand: "Clabber Girl" },
                { id: 164, name: "Vanilla Extract", category: "Baking Supplies", aisleId: 26, shelf: 2, position: 25, brand: "McCormick" },
                { id: 165, name: "Chocolate Chips", category: "Baking Supplies", aisleId: 26, shelf: 4, position: 38, brand: "Nestle Toll House" },
                { id: 166, name: "Cocoa Powder", category: "Baking Supplies", aisleId: 26, shelf: 4, position: 40, brand: "Hershey's" },
                { id: 167, name: "Cornstarch", category: "Baking Supplies", aisleId: 26, shelf: 4, position: 42, brand: "Argo" },
                { id: 168, name: "Yeast", category: "Baking Supplies", aisleId: 26, shelf: 2, position: 28, brand: "Fleischmann's" },
                { id: 169, name: "Shortening", category: "Baking Supplies", aisleId: 26, shelf: 4, position: 45, brand: "Crisco" },
                { id: 170, name: "Cake Mix (Chocolate)", category: "Baking Supplies", aisleId: 26, shelf: 5, position: 50, brand: "Betty Crocker" },
                
                // Breakfast Foods (15 items)
                { id: 171, name: "Corn Flakes", category: "Breakfast Foods", aisleId: 27, shelf: 3, position: 25, brand: "Kellogg's" },
                { id: 172, name: "Rice Krispies", category: "Breakfast Foods", aisleId: 27, shelf: 3, position: 28, brand: "Kellogg's" },
                { id: 173, name: "Cheerios", category: "Breakfast Foods", aisleId: 27, shelf: 3, position: 30, brand: "General Mills" },
                { id: 174, name: "Raisin Bran", category: "Breakfast Foods", aisleId: 27, shelf: 3, position: 32, brand: "Kellogg's" },
                { id: 175, name: "Granola", category: "Breakfast Foods", aisleId: 27, shelf: 4, position: 35, brand: "Nature Valley" },
                { id: 176, name: "Oatmeal Packets", category: "Breakfast Foods", aisleId: 27, shelf: 4, position: 38, brand: "Quaker" },
                { id: 177, name: "Pancake Mix", category: "Breakfast Foods", aisleId: 27, shelf: 2, position: 20, brand: "Aunt Jemima" },
                { id: 178, name: "Maple Syrup", category: "Breakfast Foods", aisleId: 27, shelf: 2, position: 22, brand: "Log Cabin" },
                { id: 179, name: "Honey", category: "Breakfast Foods", aisleId: 27, shelf: 2, position: 25, brand: "Sue Bee" },
                { id: 180, name: "Jam (Strawberry)", category: "Breakfast Foods", aisleId: 31, shelf: 4, position: 45, brand: "Smucker's" },
                { id: 181, name: "Jam (Grape)", category: "Breakfast Foods", aisleId: 31, shelf: 4, position: 48, brand: "Smucker's" },
                { id: 182, name: "Peanut Butter", category: "Breakfast Foods", aisleId: 31, shelf: 3, position: 35, brand: "Jif" },
                { id: 183, name: "Almond Butter", category: "Breakfast Foods", aisleId: 31, shelf: 3, position: 38, brand: "Justin's" },
                { id: 184, name: "Pop Tarts", category: "Breakfast Foods", aisleId: 27, shelf: 5, position: 40, brand: "Kellogg's" },
                { id: 185, name: "Breakfast Bars", category: "Breakfast Foods", aisleId: 27, shelf: 5, position: 42, brand: "Nature Valley" },
                
                // Snacks & Cookies (20 items)
                { id: 186, name: "Potato Chips", category: "Snacks & Cookies", aisleId: 28, shelf: 3, position: 25, brand: "Lay's" },
                { id: 187, name: "Tortilla Chips", category: "Snacks & Cookies", aisleId: 28, shelf: 3, position: 28, brand: "Doritos" },
                { id: 188, name: "Pretzels", category: "Snacks & Cookies", aisleId: 28, shelf: 3, position: 30, brand: "Rold Gold" },
                { id: 189, name: "Popcorn", category: "Snacks & Cookies", aisleId: 28, shelf: 4, position: 35, brand: "Orville Redenbacher's" },
                { id: 190, name: "Mixed Nuts", category: "Snacks & Cookies", aisleId: 28, shelf: 4, position: 38, brand: "Planters" },
                { id: 191, name: "Trail Mix", category: "Snacks & Cookies", aisleId: 28, shelf: 4, position: 40, brand: "Kirkland" },
                { id: 192, name: "Granola Bars", category: "Snacks & Cookies", aisleId: 28, shelf: 2, position: 20, brand: "Nature Valley" },
                { id: 193, name: "Chocolate Bars", category: "Snacks & Cookies", aisleId: 28, shelf: 5, position: 45, brand: "Hershey's" },
                { id: 194, name: "Crackers (Saltine)", category: "Snacks & Cookies", aisleId: 28, shelf: 2, position: 22, brand: "Nabisco" },
                { id: 195, name: "Crackers (Ritz)", category: "Snacks & Cookies", aisleId: 28, shelf: 2, position: 25, brand: "Nabisco" },
                { id: 196, name: "Cookies (Oreo)", category: "Snacks & Cookies", aisleId: 28, shelf: 5, position: 48, brand: "Nabisco" },
                { id: 197, name: "Cookies (Chips Ahoy!)", category: "Snacks & Cookies", aisleId: 28, shelf: 5, position: 50, brand: "Nabisco" },
                { id: 198, name: "Fruit Snacks", category: "Snacks & Cookies", aisleId: 28, shelf: 5, position: 52, brand: "Welch's" },
                { id: 199, name: "Beef Jerky", category: "Snacks & Cookies", aisleId: 28, shelf: 4, position: 42, brand: "Jack Link's" },
                { id: 200, name: "Cheese Crackers", category: "Snacks & Cookies", aisleId: 28, shelf: 2, position: 28, brand: "Cheez-It" },
                { id: 201, name: "Rice Cakes", category: "Snacks & Cookies", aisleId: 28, shelf: 4, position: 44, brand: "Quaker" },
                { id: 202, name: "Peanuts", category: "Snacks & Cookies", aisleId: 28, shelf: 4, position: 46, brand: "Planters" },
                { id: 203, name: "Sunflower Seeds", category: "Snacks & Cookies", aisleId: 28, shelf: 4, position: 48, brand: "David" },
                { id: 204, name: "Pita Chips", category: "Snacks & Cookies", aisleId: 28, shelf: 3, position: 32, brand: "Stacy's" },
                { id: 205, name: "Veggie Straws", category: "Snacks & Cookies", aisleId: 28, shelf: 3, position: 34, brand: "Sensible Portions" },
                
                // Beverages (18 items)
                { id: 206, name: "Cola", category: "Beverages", aisleId: 29, shelf: 3, position: 25, brand: "Coca-Cola" },
                { id: 207, name: "Diet Cola", category: "Beverages", aisleId: 29, shelf: 3, position: 28, brand: "Coca-Cola" },
                { id: 208, name: "Lemon-Lime Soda", category: "Beverages", aisleId: 29, shelf: 3, position: 30, brand: "Sprite" },
                { id: 209, name: "Root Beer", category: "Beverages", aisleId: 29, shelf: 3, position: 32, brand: "A&W" },
                { id: 210, name: "Ginger Ale", category: "Beverages", aisleId: 29, shelf: 3, position: 35, brand: "Canada Dry" },
                { id: 211, name: "Sparkling Water", category: "Beverages", aisleId: 29, shelf: 2, position: 20, brand: "LaCroix" },
                { id: 212, name: "Bottled Water", category: "Beverages", aisleId: 29, shelf: 1, position: 10, brand: "Aquafina" },
                { id: 213, name: "Sports Drink", category: "Beverages", aisleId: 29, shelf: 4, position: 38, brand: "Gatorade" },
                { id: 214, name: "Energy Drink", category: "Beverages", aisleId: 29, shelf: 4, position: 40, brand: "Red Bull" },
                { id: 215, name: "Iced Tea", category: "Beverages", aisleId: 29, shelf: 4, position: 42, brand: "Lipton" },
                { id: 216, name: "Apple Juice", category: "Beverages", aisleId: 29, shelf: 2, position: 22, brand: "Mott's" },
                { id: 217, name: "Cranberry Juice", category: "Beverages", aisleId: 29, shelf: 2, position: 25, brand: "Ocean Spray" },
                { id: 218, name: "Grape Juice", category: "Beverages", aisleId: 29, shelf: 2, position: 28, brand: "Welch's" },
                { id: 219, name: "Pineapple Juice", category: "Beverages", aisleId: 29, shelf: 2, position: 30, brand: "Dole" },
                { id: 220, name: "Tomato Juice", category: "Beverages", aisleId: 29, shelf: 2, position: 32, brand: "Campbell's" },
                { id: 221, name: "Vegetable Juice", category: "Beverages", aisleId: 29, shelf: 2, position: 35, brand: "V8" },
                { id: 222, name: "Lemonade", category: "Beverages", aisleId: 29, shelf: 4, position: 45, brand: "Minute Maid" },
                { id: 223, name: "Fruit Punch", category: "Beverages", aisleId: 29, shelf: 4, position: 48, brand: "Hawaiian Punch" },
                
                // Coffee & Tea (10 items)
                { id: 224, name: "Coffee (Ground)", category: "Coffee & Tea", aisleId: 30, shelf: 3, position: 25, brand: "Folgers" },
                { id: 225, name: "Coffee (Whole Bean)", category: "Coffee & Tea", aisleId: 30, shelf: 3, position: 28, brand: "Starbucks" },
                { id: 226, name: "Coffee (Decaf)", category: "Coffee & Tea", aisleId: 30, shelf: 3, position: 30, brand: "Folgers" },
                { id: 227, name: "Coffee Pods", category: "Coffee & Tea", aisleId: 30, shelf: 4, position: 35, brand: "Keurig" },
                { id: 228, name: "Black Tea", category: "Coffee & Tea", aisleId: 30, shelf: 2, position: 20, brand: "Lipton" },
                { id: 229, name: "Green Tea", category: "Coffee & Tea", aisleId: 30, shelf: 2, position: 22, brand: "Lipton" },
                { id: 230, name: "Herbal Tea", category: "Coffee & Tea", aisleId: 30, shelf: 2, position: 25, brand: "Celestial Seasonings" },
                { id: 231, name: "Earl Grey Tea", category: "Coffee & Tea", aisleId: 30, shelf: 2, position: 28, brand: "Twinings" },
                { id: 232, name: "Chai Tea", category: "Coffee & Tea", aisleId: 30, shelf: 2, position: 30, brand: "Bigelow" },
                { id: 233, name: "Instant Coffee", category: "Coffee & Tea", aisleId: 30, shelf: 4, position: 38, brand: "Nescafé" },
                
                // Condiments & Sauces (16 items)
                { id: 234, name: "Ketchup", category: "Condiments & Sauces", aisleId: 31, shelf: 3, position: 25, brand: "Heinz" },
                { id: 235, name: "Mustard", category: "Condiments & Sauces", aisleId: 31, shelf: 3, position: 28, brand: "French's" },
                { id: 236, name: "Mayonnaise", category: "Condiments & Sauces", aisleId: 31, shelf: 3, position: 30, brand: "Hellmann's" },
                { id: 237, name: "BBQ Sauce", category: "Condiments & Sauces", aisleId: 31, shelf: 3, position: 32, brand: "Sweet Baby Ray's" },
                { id: 238, name: "Hot Sauce", category: "Condiments & Sauces", aisleId: 31, shelf: 3, position: 35, brand: "Tabasco" },
                { id: 239, name: "Worcestershire Sauce", category: "Condiments & Sauces", aisleId: 31, shelf: 3, position: 38, brand: "Lea & Perrins" },
                { id: 240, name: "Salad Dressing (Ranch)", category: "Condiments & Sauces", aisleId: 31, shelf: 4, position: 40, brand: "Hidden Valley" },
                { id: 241, name: "Salad Dressing (Italian)", category: "Condiments & Sauces", aisleId: 31, shelf: 4, position: 42, brand: "Wish-Bone" },
                { id: 242, name: "Salad Dressing (Caesar)", category: "Condiments & Sauces", aisleId: 31, shelf: 4, position: 45, brand: "Cardini's" },
                { id: 243, name: "Salsa (Mild)", category: "Condiments & Sauces", aisleId: 31, shelf: 4, position: 48, brand: "Pace" },
                { id: 244, name: "Salsa (Medium)", category: "Condiments & Sauces", aisleId: 31, shelf: 4, position: 50, brand: "Pace" },
                { id: 245, name: "Pasta Sauce (Marinara)", category: "Condiments & Sauces", aisleId: 31, shelf: 5, position: 55, brand: "Prego" },
                { id: 246, name: "Pasta Sauce (Alfredo)", category: "Condiments & Sauces", aisleId: 31, shelf: 5, position: 58, brand: "Bertolli" },
                { id: 247, name: "Teriyaki Sauce", category: "Condiments & Sauces", aisleId: 31, shelf: 5, position: 60, brand: "Kikkoman" },
                { id: 248, name: "Steak Sauce", category: "Condiments & Sauces", aisleId: 31, shelf: 5, position: 62, brand: "A1" },
                { id: 249, name: "Tartar Sauce", category: "Condiments & Sauces", aisleId: 31, shelf: 5, position: 65, brand: "Kraft" },
                
                // International Foods (12 items)
                { id: 250, name: "Soy Sauce", category: "International Foods", aisleId: 32, shelf: 3, position: 25, brand: "Kikkoman" },
                { id: 251, name: "Rice Noodles", category: "International Foods", aisleId: 32, shelf: 3, position: 28, brand: "Thai Kitchen" },
                { id: 252, name: "Curry Paste", category: "International Foods", aisleId: 32, shelf: 3, position: 30, brand: "Mae Ploy" },
                { id: 253, name: "Coconut Milk", category: "International Foods", aisleId: 32, shelf: 3, position: 32, brand: "Chaokoh" },
                { id: 254, name: "Taco Shells", category: "International Foods", aisleId: 32, shelf: 2, position: 20, brand: "Old El Paso" },
                { id: 255, name: "Taco Seasoning", category: "International Foods", aisleId: 32, shelf: 2, position: 22, brand: "Old El Paso" },
                { id: 256, name: "Refried Beans", category: "International Foods", aisleId: 32, shelf: 2, position: 25, brand: "Rosarita" },
                { id: 257, name: "Enchilada Sauce", category: "International Foods", aisleId: 32, shelf: 2, position: 28, brand: "Old El Paso" },
                { id: 258, name: "Olives", category: "International Foods", aisleId: 32, shelf: 4, position: 35, brand: "California" },
                { id: 259, name: "Artichoke Hearts", category: "International Foods", aisleId: 32, shelf: 4, position: 38, brand: "Reese" },
                { id: 260, name: "Pesto", category: "International Foods", aisleId: 32, shelf: 4, position: 40, brand: "Classico" },
                { id: 261, name: "Tahini", category: "International Foods", aisleId: 32, shelf: 4, position: 42, brand: "Joyva" }
            ]
        };

        // App State
        let currentCategory = "all";
        let currentSearch = "";
        let currentProducts = [...supermarketData.products];
        
        // DOM Elements
        const categoryListEl = document.getElementById('categoryList');
        const productGridEl = document.getElementById('productGrid');
        const resultsCountEl = document.getElementById('resultsCount');
        const searchInputEl = document.getElementById('searchInput');
        const searchBtnEl = document.getElementById('searchBtn');
        const itemDetailEl = document.getElementById('itemDetail');
        const detailCloseEl = document.getElementById('detailClose');
        const detailNameEl = document.getElementById('detailName');
        const detailCategoryEl = document.getElementById('detailCategory');
        const detailAisleEl = document.getElementById('detailAisle');
        const detailSectionEl = document.getElementById('detailSection');
        const detailShelfEl = document.getElementById('detailShelf');
        const detailPositionEl = document.getElementById('detailPosition');
        const detailZoneEl = document.getElementById('detailZone');
        const aisleVisualEl = document.getElementById('aisleVisual');
        const directionsBtnEl = document.getElementById('directionsBtn');
        
        // Initialize the app
        function initApp() {
            renderCategories();
            renderProducts();
            
            // Event Listeners
            searchBtnEl.addEventListener('click', handleSearch);
            searchInputEl.addEventListener('keyup', (e) => {
                if (e.key === 'Enter') handleSearch();
            });
            
            detailCloseEl.addEventListener('click', () => {
                itemDetailEl.classList.remove('active');
            });
            
            directionsBtnEl.addEventListener('click', showDirections);
        }
        
        // Render categories in sidebar
        function renderCategories() {
            categoryListEl.innerHTML = '';
            
            // Add "All Categories" option
            const allCategoriesItem = document.createElement('li');
            allCategoriesItem.className = `category-item ${currentCategory === 'all' ? 'active' : ''}`;
            allCategoriesItem.innerHTML = `
                <span>All Categories</span>
                <span class="category-count">${supermarketData.products.length}</span>
            `;
            allCategoriesItem.addEventListener('click', () => {
                currentCategory = 'all';
                filterProducts();
                updateCategorySelection();
            });
            categoryListEl.appendChild(allCategoriesItem);
            
            // Add each category
            supermarketData.categories.forEach(category => {
                const categoryItem = document.createElement('li');
                categoryItem.className = `category-item ${currentCategory === category.name ? 'active' : ''}`;
                categoryItem.innerHTML = `
                    <span>${category.name}</span>
                    <span class="category-count">${category.count}</span>
                `;
                categoryItem.addEventListener('click', () => {
                    currentCategory = category.name;
                    filterProducts();
                    updateCategorySelection();
                });
                categoryListEl.appendChild(categoryItem);
            });
        }
        
        // Update active category in sidebar
        function updateCategorySelection() {
            document.querySelectorAll('.category-item').forEach(item => {
                item.classList.remove('active');
            });
            
            if (currentCategory === 'all') {
                document.querySelectorAll('.category-item')[0].classList.add('active');
            } else {
                const categoryItems = document.querySelectorAll('.category-item');
                for (let i = 1; i < categoryItems.length; i++) {
                    if (categoryItems[i].querySelector('span').textContent === currentCategory) {
                        categoryItems[i].classList.add('active');
                        break;
                    }
                }
            }
        }
        
        // Filter products based on category and search
        function filterProducts() {
            let filtered = supermarketData.products;
            
            // Filter by category
            if (currentCategory !== 'all') {
                filtered = filtered.filter(product => product.category === currentCategory);
            }
            
            // Filter by search term
            if (currentSearch.trim() !== '') {
                const searchTerm = currentSearch.toLowerCase();
                filtered = filtered.filter(product => 
                    product.name.toLowerCase().includes(searchTerm) || 
                    product.category.toLowerCase().includes(searchTerm) ||
                    product.brand.toLowerCase().includes(searchTerm)
                );
            }
            
            currentProducts = filtered;
            renderProducts();
        }
        
        // Render products in the grid
        function renderProducts() {
            productGridEl.innerHTML = '';
            
            if (currentProducts.length === 0) {
                productGridEl.innerHTML = `
                    <div style="grid-column: 1 / -1; text-align: center; padding: 40px; color: #666;">
                        <i class="fas fa-search" style="font-size: 3rem; margin-bottom: 20px; opacity: 0.5;"></i>
                        <h3>No products found</h3>
                        <p>Try a different search term or category</p>
                    </div>
                `;
                resultsCountEl.textContent = `Showing 0 items`;
                return;
            }
            
            currentProducts.forEach(product => {
                const aisle = supermarketData.aisles.find(a => a.id === product.aisleId);
                const productCard = document.createElement('div');
                productCard.className = 'product-card';
                productCard.innerHTML = `
                    <div class="product-name">${product.name}</div>
                    <div class="product-category">${product.category} • ${product.brand}</div>
                    <div class="product-location">
                        <div class="aisle-info">
                            <i class="fas fa-map-marker-alt"></i>
                            <span>Aisle ${aisle.number}${aisle.side}</span>
                        </div>
                        <div class="shelf-info">
                            <i class="fas fa-layer-group"></i>
                            <span>Shelf ${product.shelf}</span>
                        </div>
                    </div>
                `;
                productCard.addEventListener('click', () => showProductDetail(product));
                productGridEl.appendChild(productCard);
            });
            
            resultsCountEl.textContent = `Showing ${currentProducts.length} items`;
        }
        
        // Show product detail view
        function showProductDetail(product) {
            const aisle = supermarketData.aisles.find(a => a.id === product.aisleId);
            
            // Update detail view content
            detailNameEl.textContent = product.name;
            detailCategoryEl.textContent = `${product.category} • ${product.brand}`;
            detailAisleEl.textContent = `Aisle ${aisle.number}${aisle.side}`;
            detailSectionEl.textContent = aisle.name;
            detailShelfEl.textContent = `Level ${product.shelf} (${getShelfDescription(product.shelf)})`;
            detailPositionEl.textContent = `Position ${product.position}`;
            detailZoneEl.textContent = aisle.zone;
            
            // Create shelf visualization
            aisleVisualEl.innerHTML = '';
            for (let i = 1; i <= 5; i++) {
                const shelf = document.createElement('div');
                shelf.className = `shelf shelf-${i}`;
                shelf.style.bottom = `${(i-1)*40 + 10}px`;
                
                const shelfLabel = document.createElement('div');
                shelfLabel.className = 'shelf-label';
                shelfLabel.textContent = `Shelf ${i}`;
                shelf.appendChild(shelfLabel);
                
                aisleVisualEl.appendChild(shelf);
            }
            
            // Add item marker
            const itemMarker = document.createElement('div');
            itemMarker.className = 'item-marker';
            itemMarker.style.bottom = `${(product.shelf-1)*40 + 25}px`;
            itemMarker.textContent = product.name.split(' ')[0].substring(0, 3);
            aisleVisualEl.appendChild(itemMarker);
            
            // Store product for directions
            directionsBtnEl.dataset.productId = product.id;
            
            // Show detail view
            itemDetailEl.classList.add('active');
            
            // Scroll to detail view
            itemDetailEl.scrollIntoView({ behavior: 'smooth' });
        }
        
        // Get shelf description
        function getShelfDescription(shelfLevel) {
            switch(shelfLevel) {
                case 1: return 'Bottom';
                case 2: return 'Lower Middle';
                case 3: return 'Middle';
                case 4: return 'Upper Middle';
                case 5: return 'Top';
                default: return 'Middle';
            }
        }
        
        // Handle search
        function handleSearch() {
            currentSearch = searchInputEl.value;
            filterProducts();
        }
        
        // Show directions to product
        function showDirections() {
            const productId = parseInt(directionsBtnEl.dataset.productId);
            const product = supermarketData.products.find(p => p.id === productId);
            const aisle = supermarketData.aisles.find(a => a.id === product.aisleId);
            
            alert(`Directions to ${product.name}:\n\n1. Go to ${aisle.zone} (Zone ${getZoneNumber(aisle.zone)})\n2. Find Aisle ${aisle.number}${aisle.side}: "${aisle.name}"\n3. Look at Shelf ${product.shelf} (${getShelfDescription(product.shelf)})\n4. The item is at position ${product.position} from the entrance of the aisle.\n\nHappy shopping!`);
        }
        
        // Get zone number from zone name
        function getZoneNumber(zoneName) {
            const zones = {
                "Fresh Produce": 1,
                "Dairy & Chilled": 2,
                "Meat & Seafood": 3,
                "Bakery": 4,
                "Frozen Foods": 5,
                "Pantry": 6
            };
            return zones[zoneName] || "?";
        }
        
        // Initialize the app when DOM is loaded
        document.addEventListener('DOMContentLoaded', initApp);
    </script>
</body>
</html>
