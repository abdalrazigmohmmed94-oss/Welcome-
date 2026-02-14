<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>  مكتب زوبة  للعقارات</title>
    <style>
        body { font-family: sans-serif; margin: 0; background: #f4f4f4; text-align: center; }
        header { background: #2c3e50; color: white; padding: 1rem; }
        .container { padding: 20px; }
        .property-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; }
        .card { background: white; padding: 15px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        form { background: #fff; padding: 20px; margin-bottom: 30px; border-radius: 8px; display: inline-block; width: 90%; max-width: 400px; }
        input, select { width: 90%; padding: 10px; margin: 5px 0; border: 1px solid #ccc; border-radius: 5px; }
        button { background: #27ae60; color: white; border: none; padding: 10px 20px; border-radius: 5px; cursor: pointer; width: 95%; }
    </style>
</head>
<body>
    <header><h1>🏠 إدارة مكتب زوبةللعقارات موقعك السكني الافضل  </h1></header>
    
    <div class="container">
         <h3>إضافة عقار جديد</h3> 
        <form action="/add" method="POST">
            <input type="text" name="title" placeholder="عنوان العقار" required>
            <input type="text" name="location" placeholder="الموقع" required>
            <input type="number" name="price" placeholder="السعر" required>
            <select name="type">
                 <option value="شقة">شقة</option> 
                 <option value="فيلا">فيلا</option> 
                <option value="محل">محل</option>
            </select>
            <input type="text" name="status" placeholder="الحالة (بيع/إيجار)">
             <button type="submit">حفظ العقار</button> 
        </form>

        <hr>
         <h2>قائمة العقارات</h2> 
        <div class="property-grid">
            {% for prop in properties %}
            <div class="card">
                <h3>{{ prop[1] }}</h3>
                 <p>📍 الموقع: الازهري م }}</p>تقاطع الصريج 
                <p>💰 السعر: {{ prop[3] }} جنيه</p>
                 <p>🏷️ النوع: {{ pبيع وشراء[4] }} | {{ ايجار استبدال[5] }}</p> 
            </div>
            {% endfor %}
        </div>
    </div>
</body>
</html>
