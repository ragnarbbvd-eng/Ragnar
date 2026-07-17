# Ragnar
ሰላም እንኳን ወደዚ website በሰላም መጡ 
<!DOCTYPE html>
<html lang="am">
<head>
    <meta charset="UTF-8">
    <title>የፎቶ ቤት አገልግሎት</title>
    <style>
        body { font-family: sans-serif; background: #f4f4f4; padding: 20px; }
        .container { max-width: 500px; margin: auto; background: white; padding: 20px; border-radius: 10px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        .hidden { display: none; }
        input, select, button, textarea { width: 100%; padding: 10px; margin: 10px 0; box-sizing: border-box; }
        button { background: #27ae60; color: white; border: none; cursor: pointer; }
        .gallery { display: flex; justify-content: space-around; margin: 20px 0; }
        .gallery img { width: 150px; height: 150px; object-fit: cover; border-radius: 8px; }
    </style>
</head>
<body>

<!-- የምዝገባ ክፍል -->
<div class="container" id="loginArea">
    <h2>እንኳን ደህና መጡ!</h2>
    <input type="text" id="username" placeholder="ሙሉ ስም ያስገቡ">
    <button onclick="register()">መዝግቡ</button>
</div>

<!-- የፎቶ ማዘዣ ክፍል -->
<div class="container hidden" id="orderArea">
    <h2 id="welcomeMsg"></h2>
    
    <div class="gallery">
        <!-- Pinterest ሊንኮችን እዚህ ይለጥፉ -->
        <img src="https://i.pinimg.com/236x/photo1.jpg" alt="Photo 1">
        <img src="https://i.pinimg.com/236x/photo2.jpg" alt="Photo 2">
    </div>

    <label>የሚፈልጉት የፎቶ ብዛት:</label>
    <input type="number" id="photoCount" value="1" min="1" oninput="calculatePrice()">
    <p>ጠቅላላ ዋጋ: <span id="totalPrice">40</span> ብር</p>
    
    <label>ለማሰራት የሚፈልጉትን ፎቶ እዚህ ይስቀሉ:</label>
    <input type="file" multiple>
    
    <label>የክፍያ አማራጭ:</label>
    <select>
        <option>Telebirr</option>
        <option>CBE Birr</option>
    </select>

    <label>ማንኛውም አስተያየት ካለዎት:</label>
    <textarea rows="3" placeholder="ስለ ፎቶው ዝርዝር መግለጫ ይጻፉ..."></textarea>

    <button onclick="alert('ትዕዛዝዎ ተልኳል! ፎቶው እንደተዘጋጀ እናሳውቅዎታለን።')">ትዕዛዝ ይላኩ</button>
</div>

<script>
    function register() {
        const name = document.getElementById('username').value;
        if(name) {
            document.getElementById('loginArea').classList.add('hidden');
            document.getElementById('orderArea').classList.remove('hidden');
            document.getElementById('welcomeMsg').innerText = "እንኳን ደህና መጡ " + name;
        }
    }

    function calculatePrice() {
        const count = parseInt(document.getElementById('photoCount').value);
        let price = 0;
        if (count === 1) {
            price = 40;
        } else if (count === 2) {
            price = 70;
        } else {
            price = 70 + (count - 2) * 30;
        }
        document.getElementById('totalPrice').innerText = price;
    }
</script>

<div style="text-align:center; margin-top:20px;">
    <p>Created by <strong>Amanuel Libagn</strong></p>
    <p>ለበለጠ መረጃ: <a href="https://t.me/tbag115">@tbag115</a></p>
</div>

</body>
</html>
