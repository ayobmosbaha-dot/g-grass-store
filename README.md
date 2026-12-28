
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>G*GRASS | المطابخ والإكسسوارات</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f5f5f2;color:#222}
header{background:#17251f;color:white;padding:20px;text-align:center}
header h1{margin:0;font-size:30px;letter-spacing:2px}
header p{margin:8px 0 0;color:#d8c9a3}
nav{background:#fff;padding:14px;display:flex;justify-content:center;gap:12px;flex-wrap:wrap}
button{border:0;padding:12px 18px;border-radius:7px;cursor:pointer;font-size:15px}
.primary{background:#b69b65;color:white}
.dark{background:#17251f;color:white}
.hero{text-align:center;padding:35px 15px;background:#e8e5dc}
.hero h2{font-size:25px}
.container{max-width:1100px;margin:auto;padding:20px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.card{background:white;border-radius:12px;overflow:hidden;box-shadow:0 2px 10px #0001}
.card img{width:100%;height:190px;object-fit:cover;background:#ddd}
.card-content{padding:15px}
.price{color:#987b43;font-weight:bold;font-size:19px}
input,textarea{width:100%;padding:12px;margin:7px 0;border:1px solid #ccc;border-radius:7px;font-size:15px}
.panel{background:white;padding:20px;border-radius:12px;margin:20px 0}
.hidden{display:none}
footer{background:#17251f;color:white;text-align:center;padding:25px;margin-top:30px}
</style>
</head>
<body>

<header>
<h1>G*GRASS</h1>
<p>للمطابخ والإكسسوارات</p>
</header>

<nav>
<button class="dark" onclick="showProducts()">الرئيسية</button>
<button class="primary" onclick="showCart()">🛒 السلة (<span id="count">0</span>)</button>
<button class="dark" onclick="adminLogin()">دخول الإدارة</button>
</nav>

<section class="hero">
<h2>اختار احتياجات مطبخك</h2>
<p>جودة وأناقة في عالم المطابخ والإكسسوارات</p>
</section>

<main class="container">

<section id="productsSection">
<h2>منتجاتنا</h2>
<div id="products" class="products"></div>
</section>

<section id="cartSection" class="panel hidden">
<h2>سلة الطلبات</h2>
<div id="cartItems"></div>
<h3>الإجمالي: <span id="total">0</span> د.ل</h3>
<input id="customer" placeholder="اسم الزبون">
<input id="phone" placeholder="رقم الهاتف">
<input id="address" placeholder="العنوان">
<textarea id="notes" placeholder="ملاحظات على الطلب"></textarea>
<button class="primary" onclick="sendOrder()">إرسال الطلب عبر واتساب</button>
<button class="dark" onclick="showProducts()">مواصلة التسوق</button>
</section>

<section id="adminSection" class="panel hidden">
<h2>لوحة إدارة المنتجات</h2>
<input id="adminEmail" type="email" placeholder="البريد الإلكتروني للمدير">
<input id="adminPassword" type="password" placeholder="كلمة المرور">
<button class="dark" onclick="checkAdmin()">دخول</button>
<div id="adminTools" class="hidden">
<hr>
<h3>إضافة منتج</h3>
<input id="pname" placeholder="اسم المنتج">
<input id="pprice" type="number" placeholder="السعر بالدينار">
<input id="pimage" type="file" accept="image/*">
<textarea id="pdesc" placeholder="وصف المنتج"></textarea>
<button class="primary" onclick="addProduct()">حفظ المنتج</button>
<h3>حذف منتج</h3>
<div id="deleteList"></div>
</div>
</section>

</main>

<footer>
<strong>G*GRASS للمطابخ والإكسسوارات</strong>
<p>زناته، بجانب حلويات</p>
<p>واتساب: 0922906804</p>
</footer>

<script>
const ADMIN_PASSWORD="123456";
const WHATSAPP="218922906804";

let products=JSON.parse(localStorage.getItem("gg_products")||"[]");
let cart={};

function saveProducts(){
 localStorage.setItem("gg_products",JSON.stringify(products));
}

function renderProducts(){
 const box=document.getElementById("products");
 box.innerHTML="";
 if(!products.length){
 box.innerHTML="<p>لا توجد منتجات حالياً. انتظر إضافة المنتجات من الإدارة.</p>";
 return;
 }
 products.forEach((p,i)=>{
 box.innerHTML+=`
 <div class="card">
 <img src="${p.image||'https://via.placeholder.com/400x250?text=G-GRASS'}" alt="صورة المنتج">
 <div class="card-content">
 <h3>${p.name}</h3>
 <p>${p.desc||""}</p>
 <p class="price">${p.price} د.ل</p>
 <button class="primary" onclick="addToCart(${i})">أضف للسلة</button>
 </div></div>`;
 });
}

function addToCart(i){
 cart[i]=(cart[i]||0)+1;
 updateCount();
 alert("تمت إضافة المنتج للسلة");
}

function updateCount(){
 document.getElementById("count").innerText=
 Object.values(cart).reduce((a,b)=>a+b,0);
}

function showProducts(){
 document.getElementById("productsSection").classList.remove("hidden");
 document.getElementById("cartSection").classList.add("hidden");
 document.getElementById("adminSection").classList.add("hidden");
}

function showCart(){
 document.getElementById("productsSection").classList.add("hidden");
 document.getElementById("adminSection").classList.add("hidden");
 document.getElementById("cartSection").classList.remove("hidden");
 let html="",total=0;
 Object.keys(cart).forEach(k=>{
 let p=products[k];
 if(!p)return;
 let sum=p.price*cart[k];
 total+=sum;
 html+=`<p>${p.name} × ${cart[k]} = ${sum} د.ل</p>`;
 });
 document.getElementById("cartItems").innerHTML=html||"السلة فارغة";
 document.getElementById("total").innerText=total;
}

function sendOrder(){
 if(!Object.keys(cart).length){alert("السلة فارغة");return;}
 let name=document.getElementById("customer").value;
 let phone=document.getElementById("phone").value;
 let address=document.getElementById("address").value;
 let notes=document.getElementById("notes").value;
 if(!name||!phone){alert("اكتب الاسم ورقم الهاتف");return;}
 let msg="طلب جديد من G*GRASS%0A";
 msg+="الاسم: "+name+"%0Aالهاتف: "+phone+"%0Aالعنوان: "+address+"%0A";
 let total=0;
 Object.keys(cart).forEach(k=>{
 let p=products[k];
 if(!p)return;
 msg+=p.name+" × "+cart[k]+"%0A";
 total+=p.price*cart[k];
 });
 msg+="الإجمالي: "+total+" د.ل%0Aالملاحظات: "+notes;
 window.open("https://wa.me/"+WHATSAPP+"?text="+msg,"_blank");
}

function adminLogin(){
 document.getElementById("productsSection").classList.add("hidden");
 document.getElementById("cartSection").classList.add("hidden");
 document.getElementById("adminSection").classList.remove("hidden");
}

async function checkAdmin(){
 const email=document.getElementById("adminEmail").value.trim();
 const password=document.getElementById("adminPassword").value;

 const {data,error}=await sb.auth.signInWithPassword({
   email,
   password
 });

 if(error){
   alert("بيانات الدخول غير صحيحة");
   return;
 }

 if(data.user.id!=="e66d1fe9-1e6b-402a-a70d-623a9b12bb8f"){
   await sb.auth.signOut();
   alert("هذا الحساب ليس مدير المتجر");
   return;
 }

 document.getElementById("adminTools").classList.remove("hidden");
 renderDeleteList();
}

async function addProduct(){
 let name=document.getElementById("pname").value.trim();
 let price=Number(document.getElementById("pprice").value);
 let file=document.getElementById("pimage").files[0];
 let desc=document.getElementById("pdesc").value.trim();

 if(!name || price<=0){
   alert("اكتب اسم المنتج والسعر");
   return;
 }

 if(!file){
   alert("اختار صورة المنتج");
   return;
 }

 let image="";

 const fileName=Date.now()+"_"+file.name;

 const {error:uploadError}=await sb.storage
   .from("products")
   .upload(fileName,file);

 if(uploadError){
   alert("فشل رفع الصورة: "+uploadError.message);
   return;
 }

 const {data:urlData}=sb.storage
   .from("products")
   .getPublicUrl(fileName);

 image=urlData.publicUrl;

 const {error}=await sb.from("products").insert({
   name:name,
   price:price,
   image_url:image,
   description:desc,
   is_active:true,
   stock:1
 });

 if(error){
   alert("فشل حفظ المنتج: "+error.message);
   return;
 }

 alert("تم حفظ المنتج والصورة بنجاح");

 document.getElementById("pname").value="";
 document.getElementById("pprice").value="";
 document.getElementById("pimage").value="";
 document.getElementById("pdesc").value="";

 await loadProducts();
}
async function editProduct(i){
 const p=products[i];

 const name=prompt("اسم المنتج:",p.name);
 if(name===null) return;

 const price=Number(prompt("السعر:",p.price));
 if(!price||price<=0) return alert("السعر غير صحيح");

 const image=prompt("رابط الصورة:",p.image||"");
 if(image===null) return;

 const desc=prompt("وصف المنتج:",p.desc||"");
 if(desc===null) return;

 const {error}=await sb.from("products").update({
   name:name.trim(),
   price:price,
   image_url:image.trim(),
   description:desc.trim()
 }).eq("id",p.id);

 if(error){
   alert("فشل التعديل: "+error.message);
   return;
 }

 alert("تم تعديل المنتج بنجاح");
 await loadProducts();
}


function renderDeleteList(){
 document.getElementById("deleteList").innerHTML=products.map((p,i)=>
 `<p>
 ${p.name}
 <button onclick="editProduct(${i})">تعديل</button>
 <button onclick="deleteProduct(${i})">حذف</button>
 </p>`
 ).join("");
}

async function deleteProduct(i){
 if(!confirm("هل تريد حذف المنتج؟")) return;

 const id=products[i].id;

 const {error}=await sb
   .from("products")
   .delete()
   .eq("id",id);

 if(error){
   alert("فشل الحذف: "+error.message);
   return;
 }

 alert("تم حذف المنتج");
 await loadProducts();
}

renderProducts();
</script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL = 'https://akfzlbjkopbwguqhhczn.supabase.co';
const SUPABASE_KEY = 'sb_publishable_p-GNveqEcKSBXCWe3rNS9g_SJnzhxGq';
const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
async function loadProducts(){
  const {data,error}=await sb
    .from("products")
    .select("*")
    .eq("is_active",true);

  if(error){
    alert("خطأ تحميل المنتجات: "+error.message);
    return;
  }

  products=data.map(p=>({
    id:p.id,
    name:p.name,
    price:p.price,
    desc:p.description,
    image:p.image_url
  }));

  renderProducts();
  renderDeleteList();
}
window.editProduct = function(i){
  const p = products[i];
  if(!p){ alert("المنتج غير موجود"); return; }

  const name = prompt("اسم المنتج:",p.name);
  if(name===null) return;

  const price = Number(prompt("السعر:",p.price));
  if(!price || price<=0) return alert("السعر غير صحيح");

  const image = prompt("رابط الصورة:",p.image||"");
  if(image===null) return;

  const desc = prompt("وصف المنتج:",p.desc||"");
  if(desc===null) return;

  sb.from("products").update({
    name:name.trim(),
    price:price,
    image_url:image.trim(),
    description:desc.trim()
  }).eq("id",p.id).then(({error})=>{
    if(error){ alert("فشل التعديل: "+error.message); return; }
    alert("تم تعديل المنتج بنجاح");
    loadProducts();
  });
};

loadProducts();
function renderDeleteList(){
 const box=document.getElementById("deleteList");
 if(!box) return;

 box.innerHTML=products.map((p,i)=>`
 <p>
 ${p.name}
 <button onclick="editProduct(${i})">تعديل</button>
 <button onclick="deleteProduct(${i})">حذف</button>
 </p>
 `).join("");
}
</script>
</body>
</html>
