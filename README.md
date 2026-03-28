<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SmartStock | Inventory AI</title>
    <style>
        :root {
            --primary: #00d2ff; /* Electric Cyan */
            --dark: #1a1a1a;
            --danger: #ff4b2b;
            --success: #2ecc71;
            --card-bg: #ffffff;
        }

        body {
            font-family: 'Inter', sans-serif;
            margin: 0;
            background-color: #f4f7f6;
            display: flex;
        }

        /* Sidebar Navigation */
        nav {
            width: 250px;
            height: 100vh;
            background: var(--dark);
            color: white;
            padding: 20px;
            position: fixed;
        }

        nav h2 { color: var(--primary); margin-bottom: 30px; }
        
        nav ul { list-style: none; padding: 0; }
        nav ul li {
            padding: 15px;
            cursor: pointer;
            border-bottom: 1px solid #333;
            transition: 0.3s;
        }

        nav ul li:hover { color: var(--primary); background: #252525; }

        /* Main Content */
        main {
            margin-left: 280px;
            padding: 40px;
            width: calc(100% - 320px);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background: var(--card-bg);
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        /* Forms & Inputs */
        input, select, button {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border-radius: 8px;
            border: 1px solid #ddd;
        }

        button {
            background: var(--primary);
            color: white;
            font-weight: bold;
            border: none;
            cursor: pointer;
        }

        /* AI Notification Area */
        #ai-alerts {
            background: #fff3f3;
            border-left: 5px solid var(--danger);
            padding: 15px;
            margin-bottom: 20px;
            display: none; /* Hidden by default */
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            border-radius: 10px;
            overflow: hidden;
        }

        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #eee; }
        .low-stock { color: var(--danger); font-weight: bold; }
    </style>
</head>
<body>

    <nav>
        <h2>SmartStock</h2>
        <ul>
            <li onclick="showSection('home')">Home</li>
            <li onclick="showSection('inventory')">Inventory</li>
            <li onclick="showSection('analytics')">Analytics</li>
            <li onclick="showSection('orders')">Suppliers & Orders</li>
        </ul>
    </nav>

    <main>
        <div id="ai-alerts">
            <h4 style="margin:0; color:var(--danger)">⚠️ AI Intelligence Alert: Danger Zone</h4>
            <p id="alert-msg" style="margin:5px 0 0 0; font-size: 0.9em;"></p>
        </div>

        <section id="home">
            <h1>Welcome Dashboard</h1>
            <div class="grid">
                <div class="card">
                    <h3>Top Selling</h3>
                    <p id="top-product">None yet</p>
                </div>
                <div class="card">
                    <h3>Total Value</h3>
                    <p id="total-value">₹0.00</p>
                </div>
            </div>

            <div class="card">
                <h3>Add New Product</h3>
                <input type="text" id="p-name" placeholder="Product Name">
                <input type="number" id="p-qty" placeholder="Quantity">
                <input type="number" id="p-price" placeholder="Price per unit">
                <button onclick="addProduct()">Add to Stock</button>
            </div>
        </section>

        <section id="inventory" style="display:none;">
            <h1>Live Inventory</h1>
            <table>
                <thead>
                    <tr>
                        <th>Product</th>
                        <th>Stock</th>
                        <th>Price</th>
                        <th>Action</th>
                    </tr>
                </thead>
                <tbody id="inventory-table">
                    </tbody>
            </table>
        </section>

        <section id="analytics" style="display:none;">
            <h1>Business Analytics</h1>
            <div class="card">
                <p>Check the dashboard for total stock valuation and turnover rates.</p>
                <canvas id="myChart" style="width:100%;max-width:600px"></canvas>
            </div>
        </section>
    </main>

    <script>
        let inventory = JSON.parse(localStorage.getItem('myStock')) || [];

        function addProduct() {
            const name = document.getElementById('p-name').value;
            const qty = parseInt(document.getElementById('p-qty').value);
            const price = parseFloat(document.getElementById('p-price').value);

            if(name && qty && price) {
                inventory.push({ name, qty, price, sales: 0 });
                updateData();
                alert("Product Added!");
            }
        }

        function updateData() {
            localStorage.setItem('myStock', JSON.stringify(inventory));
            renderInventory();
            checkAI();
            calculateFinances();
        }

        function renderInventory() {
            const table = document.getElementById('inventory-table');
            table.innerHTML = "";
            inventory.forEach((item, index) => {
                const isLow = item.qty < 5 ? "low-stock" : "";
                table.innerHTML += `
                    <tr>
                        <td>${item.name}</td>
                        <td class="${isLow}">${item.qty}</td>
                        <td>₹${item.price}</td>
                        <td><button onclick="sellItem(${index})" style="width:auto; padding:5px 10px;">Sell 1</button></td>
                    </tr>
                `;
            });
        }

        function sellItem(index) {
            if(inventory[index].qty > 0) {
                inventory[index].qty--;
                inventory[index].sales++;
                updateData();
            }
        }

        // The "AI" Logic
        function checkAI() {
            const alerts = document.getElementById('ai-alerts');
            const msg = document.getElementById('alert-msg');
            const lowItems = inventory.filter(i => i.qty < 5);

            if(lowItems.length > 0) {
                alerts.style.display = "block";
                msg.innerText = `Danger! ${lowItems.map(i => i.name).join(", ")} are running critically low. Reorder now.`;
            } else {
                alerts.style.display = "none";
            }
        }

        function calculateFinances() {
            let total = 0;
            let top = { name: "N/A", sales: -1 };

            inventory.forEach(item => {
                total += (item.qty * item.price);
                if(item.sales > top.sales) top = item;
            });

            document.getElementById('total-value').innerText = "₹" + total.toLocaleString();
            document.getElementById('top-product').innerText = top.name;
        }

        function showSection(id) {
            document.querySelectorAll('section').forEach(s => s.style.display = "none");
            document.getElementById(id).style.display = "block";
        }

        // Initial Load
        updateData();
    </script>
</body>
</html>
