<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="MT Mongolia Travel — Монгол орны аяллын нэгдсэн платформ">
<title>MT | Mongolia Travel</title>
<style>
:root{--dark:#102e35;--gold:#d9a94f;--bg:#f5f7f8;--muted:#64748b}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:Arial,sans-serif;color:#172b32;background:var(--bg)}
header{background:var(--dark);color:white;padding:15px 6%;display:flex;align-items:center;justify-content:space-between;gap:12px;position:sticky;top:0;z-index:5}
.logo{font-size:27px;font-weight:900;letter-spacing:2px}.logo span{color:var(--gold)}
nav{display:flex;align-items:center;gap:18px}nav a{color:white;text-decoration:none;font-size:13px}
select,input,button{font:inherit}#language{padding:9px;border:0;border-radius:7px}
.hero{min-height:460px;padding:60px 8%;display:flex;align-items:center;color:white;background:linear-gradient(90deg,#071d22dd,#071d2233),url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1600') center/cover}
.hero-content{max-width:650px}.eyebrow{color:#f2c979;font-weight:bold;letter-spacing:2px}
.hero h1{font-size:clamp(38px,7vw,65px);margin:20px 0;line-height:1.12}.hero p{line-height:1.8;font-size:17px}
.btn{display:inline-block;background:var(--gold);color:#142d32;text-decoration:none;padding:13px 21px;border:0;border-radius:7px;font-weight:bold;cursor:pointer;margin-top:20px}
section{padding:55px 6%}.heading{text-align:center;font-size:30px;margin-bottom:12px}
.subheading{text-align:center;color:var(--muted);margin-bottom:28px;line-height:1.6}
.searchbox{max-width:720px;margin:0 auto 28px;display:flex;gap:10px}
.searchbox input,.searchbox select{min-width:0;flex:1;padding:14px;border:1px solid #d8e0e4;border-radius:8px;background:white}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;max-width:700px;margin:25px auto}
.stat{background:white;border-radius:10px;padding:18px;text-align:center}.stat strong{display:block;font-size:25px;color:#b27b24}
.stat span{font-size:12px;color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:18px}
.card{background:white;border-radius:13px;overflow:hidden;box-shadow:0 4px 15px #102e3510}
.card img{width:100%;height:155px;object-fit:cover}.card-body{padding:17px}
.card h3{font-size:19px;margin-bottom:7px}.card p{font-size:13px;line-height:1.6;color:var(--muted);min-height:42px}
.tags{display:flex;flex-wrap:wrap;gap:6px;margin-top:12px}.tag{background:#edf3f1;color:#31594e;border-radius:20px;padding:5px 9px;font-size:11px}
.card a{color:#96681e;font-weight:bold;text-decoration:none;font-size:13px;display:inline-block;margin-top:15px}
#detail{display:none;background:white;border-radius:14px;padding:22px;margin-top:24px;box-shadow:0 5px 20px #0001}
#detail img{width:100%;max-height:300px;object-fit:cover;border-radius:10px;margin:15px 0}
#detail p{line-height:1.8;color:#53636a}#detail ul{padding-left:22px;line-height:2;margin:12px 0}
.info{background:#102e35;color:white;text-align:center}.info p{max-width:700px;margin:18px auto;line-height:1.9;color:#d7e1e2}
.info-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:15px;margin-top:28px}
.info-item{background:#ffffff12;padding:20px;border-radius:10px}
footer{background:#091f25;color:white;text-align:center;padding:30px;line-height:2}footer span{color:var(--gold)}
.empty{text-align:center;padding:35px;color:var(--muted);grid-column:1/-1}
@media(max-width:650px){header{flex-wrap:wrap;padding:12px 5%}nav{width:100%;justify-content:space-between;gap:7px}nav a{font-size:11px}.hero{min-height:420px;padding:40px 7%}section{padding:42px 5%}.searchbox{flex-direction:column}.stats{gap:7px}.stat{padding:12px 5px}.stat strong{font-size:21px}.heading{font-size:25px}}
</style>
</head>
<body>
<header>
 <div class="logo">M<span>T</span></div>
 <nav>
  <a href="#home" data-t="home">Нүүр</a><a href="#regions" data-t="regions">Бүс нутаг</a>
  <a href="#about" data-t="about">Бидний тухай</a><a href="#contact" data-t="contact">Холбоо</a>
  <select id="language" aria-label="Choose language" onchange="setLanguage(this.value)">
   <option value="mn">MN</option><option value="en">EN</option><option value="jp">日本語</option>
  </select>
 </nav>
</header>
<div class="hero" id="home"><div class="hero-content">
 <div class="eyebrow">MONGOLIA • TRAVEL • DISCOVER</div>
 <h1 data-t="heroTitle">Монгол орныг хамтдаа нээцгээе</h1>
 <p data-t="heroText">Монголын үзэсгэлэнт байгаль, түүх, соёл, аялал жуулчлалын үйлчилгээг нэг дороос.</p>
 <a href="#regions" class="btn" data-t="explore">Аяллын газрууд үзэх →</a>
</div></div>
<section id="regions">
 <h2 class="heading" data-t="regionTitle">Монгол орны аяллын бүс нутгууд</h2>
 <p class="subheading" data-t="regionSub">21 аймаг болон нийслэлийн аяллын газруудтай танилцаарай.</p>
 <div class="stats">
  <div class="stat"><strong>21</strong><span data-t="province">Аймаг</span></div>
  <div class="stat"><strong>1</strong><span data-t="capital">Нийслэл</span></div>
  <div class="stat"><strong>3</strong><span data-t="languages">Хэл</span></div>
 </div>
 <div class="searchbox">
  <input id="search" type="search" placeholder="Аймаг, аяллын газар хайх..." data-placeholder="search" oninput="renderRegions()">
  <select id="filter" onchange="renderRegions()" aria-label="Filter by region">
   <option value="all">Бүх бүс нутаг</option><option value="north">Хойд бүс</option>
   <option value="south">Өмнөд бүс</option><option value="west">Баруун бүс</option>
   <option value="east">Зүүн бүс</option><option value="central">Төвийн бүс</option>
  </select>
 </div>
 <div class="grid" id="regionGrid"></div><div id="detail"></div>
</section>
<section class="info" id="about">
 <h2 class="heading" data-t="aboutTitle">MT Mongolia Travel гэж юу вэ?</h2>
 <p data-t="aboutText">MT бол Монгол орны аяллын газрууд болон аялал жуулчлалын байгууллагуудын үйлчилгээг нэг дороос хайж, харьцуулж, захиалах боломж бүрдүүлэх зорилготой нэгдсэн платформ юм.</p>
 <div class="info-grid">
  <div class="info-item">🏔️<h3 data-t="f1">Аяллын газрууд</h3></div><div class="info-item">🏨<h3 data-t="f2">Байр, үйлчилгээ</h3></div>
  <div class="info-item">🚙<h3 data-t="f3">Тээвэр, хөтөч</h3></div><div class="info-item">🌏<h3 data-t="f4">Олон хэл</h3></div>
 </div>
</section>
<section id="contact">
 <h2 class="heading" data-t="contactTitle">Бидэнтэй холбогдох</h2>
 <p class="subheading" data-t="contactText">Аяллын үйлчилгээ болон хамтын ажиллагааны талаар холбогдоорой.</p>
 <div style="text-align:center"><a class="btn" href="mailto:YOUR_EMAIL@example.com" data-t="email">Имэйл илгээх</a></div>
</section>
<footer><div class="logo">M<span>T</span> TRAVEL</div><p>Discover Mongolia 🇲🇳</p><p>© 2026 MT Mongolia Travel</p><p data-t="footer">Монгол орныг хамтдаа нээцгээе.</p></footer>
<script>
const regions=[
{id:"ub",n:"Улаанбаатар",en:"Ulaanbaatar",jp:"ウランバートル",zone:"central",s:["Чингис хаан музей","Богд хааны ордон музей","Зайсан"],d:"Монгол Улсын нийслэл, түүх соёл, музей, хотын аяллын төв.",de:"The capital of Mongolia, with museums, history and city tours.",dj:"モンゴルの首都。博物館、歴史、都市観光を楽しめます。",img:"photo-1500530855697-b586d89ba3ee"},
{id:"arkhangai",n:"Архангай",en:"Arkhangai",jp:"アルハンガイ",zone:"central",s:["Тэрхийн цагаан нуур","Тайхар чулуу","Хоргын тогоо"],d:"Галт уул, нуур, уулсын үзэсгэлэнт байгаль.",de:"Volcanic landscapes, lakes and beautiful mountains.",dj:"火山、湖、美しい山々が広がる地域です。",img:"photo-1470770841072-f978cf4d019e"},
{id:"bayanolgii",n:"Баян-Өлгий",en:"Bayan-Ulgii",jp:"バヤン・ウルギー",zone:"west",s:["Алтай Таван богд","Потанины мөсөн гол","Бүргэдийн баяр"],d:"Алтайн өндөр уулс, казах соёл, бүргэдээр ан хийх уламжлал.",de:"High Altai mountains, Kazakh culture and eagle hunting traditions.",dj:"アルタイ山脈、カザフ文化、鷹狩りの伝統を体験できます。",img:"photo-1464822759023-fed622ff2c3b"},
{id:"bayankhongor",n:"Баянхонгор",en:"Bayankhongor",jp:"バヤンホンゴル",zone:"south",s:["Шаргалжуут","Их Богд уул"],d:"Рашаан, уулс, говь хээрийн аялал.",de:"Hot springs, mountains and steppe landscapes.",dj:"温泉、山、草原の風景を楽しめます。",img:"photo-1509316785289-025f5b846b35"},
{id:"bulgan",n:"Булган",en:"Bulgan",jp:"ボルガン",zone:"north",s:["Уран тогоо","Хутаг-Өндөр"],d:"Ой тайга, галт уулын тогтоц, байгалийн аялал.",de:"Forests, volcanic formations and nature trips.",dj:"森林、火山地形、自然観光が魅力です。",img:"photo-1448375240586-882707db888b"},
{id:"govi_altai",n:"Говь-Алтай",en:"Govi-Altai",jp:"ゴビ・アルタイ",zone:"west",s:["Ээж хайрхан","Хасагт хайрхан"],d:"Говь, уулс, өвөрмөц тогтоц бүхий байгаль.",de:"Desert landscapes, mountains and unique rock formations.",dj:"砂漠、山々、独特な地形が見られます。",img:"photo-1509316785289-025f5b846b35"},
{id:"govisumber",n:"Говьсүмбэр",en:"Govisumber",jp:"ゴビスンベル",zone:"central",s:["Чойрын богд уул","Орон нутгийн дурсгалт газрууд"],d:"Түүхэн дурсгал, говийн бүсийн аялал.",de:"Historic sites and Gobi region landscapes.",dj:"歴史的な名所とゴビ地方の景観があります。",img:"photo-1464822759023-fed622ff2c3b"},
{id:"darkhan",n:"Дархан-Уул",en:"Darkhan-Uul",jp:"ダルハン・オール",zone:"north",s:["Дархан хот","Морин хуурын хөшөө"],d:"Хотын соёл, орон нутгийн аялал.",de:"City culture and local sightseeing.",dj:"都市文化と地域観光を楽しめます。",img:"photo-1519608487953-e999c86e7455"},
{id:"dornogovi",n:"Дорноговь",en:"Dornogovi",jp:"ドルノゴビ",zone:"east",s:["Хамарын хийд","Энергийн төв"],d:"Говийн байгаль, хийд, түүх соёлын аялал.",de:"Gobi scenery, monasteries and cultural history.",dj:"ゴビの自然、寺院、歴史文化を楽しめます。",img:"photo-1509316785289-025f5b846b35"},
{id:"dornod",n:"Дорнод",en:"Dornod",jp:"ドルノド",zone:"east",s:["Буйр нуур","Халхгол"],d:"Зүүн Монголын уудам тал, нуур, түүхэн газар.",de:"Eastern Mongolia's vast grasslands, lakes and history.",dj:"東モンゴルの広大な草原、湖、歴史的な場所があります。",img:"photo-1500530855697-b586d89ba3ee"},
{id:"dundgovi",n:"Дундговь",en:"Dundgovi",jp:"ドンドゴビ",zone:"south",s:["Их газрын чулуу","Бага газрын чулуу"],d:"Байгалийн өвөрмөц хад чулуут тогтоц.",de:"Distinctive rock formations and desert scenery.",dj:"独特な岩の地形と砂漠の景観が魅力です。",img:"photo-1509316785289-025f5b846b35"},
{id:"zavkhan",n:"Завхан",en:"Zavkhan",jp:"ザブハン",zone:"west",s:["Отгонтэнгэр","Улаагчны хар нуур"],d:"Өндөр уулс, нуур, тайгын байгаль.",de:"High mountains, lakes and forest landscapes.",dj:"高い山々、湖、森林の自然を楽しめます。",img:"photo-1470770841072-f978cf4d019e"},
{id:"orkhon",n:"Орхон",en:"Orkhon",jp:"オルホン",zone:"central",s:["Эрдэнэт хот","Орон нутгийн аяллын газрууд"],d:"Уул уурхайн хотын түүх, соёл, орон нутгийн аялал.",de:"Local history, culture and city experiences.",dj:"地域の歴史、文化、都市観光を楽しめます。",img:"photo-1519608487953-e999c86e7455"},
{id:"uvurkhangai",n:"Өвөрхангай",en:"Uvurkhangai",jp:"ウブルハンガイ",zone:"central",s:["Хархорин","Эрдэнэ Зуу хийд","Орхоны хөндий"],d:"Эртний нийслэл, түүхэн дурсгал, нүүдэлчдийн соёл.",de:"Ancient capital, historic monuments and nomadic culture.",dj:"古都、歴史的遺跡、遊牧文化を体験できます。",img:"photo-1500530855697-b586d89ba3ee"},
{id:"umnugovi",n:"Өмнөговь",en:"Umnugovi",jp:"ウムヌゴビ",zone:"south",s:["Ёлын ам","Хонгорын элс","Баянзаг"],d:"Говийн элсэн манхан, хавцал, үлэг гүрвэлийн олдвор.",de:"Sand dunes, canyons and dinosaur fossil sites.",dj:"砂丘、渓谷、恐竜化石の発見地があります。",img:"photo-1509316785289-025f5b846b35"},
{id:"sukhbaatar",n:"Сүхбаатар",en:"Sukhbaatar",jp:"スフバートル",zone:"east",s:["Дарьганга","Шилийн богд"],d:"Зүүн бүсийн галт уул, тал нутаг, түүхэн газар.",de:"Eastern volcanic landscapes, grasslands and history.",dj:"東部の火山地形、草原、歴史的な名所があります。",img:"photo-1500530855697-b586d89ba3ee"},
{id:"selenge",n:"Сэлэнгэ",en:"Selenge",jp:"セレンゲ",zone:"north",s:["Амарбаясгалант хийд","Сэлэнгэ мөрөн"],d:"Ой мод, гол мөрөн, хийд, байгалийн аялал.",de:"Forests, rivers, monasteries and nature trips.",dj:"森林、川、寺院、自然観光が楽しめます。",img:"photo-1448375240586-882707db888b"},
{id:"tuv",n:"Төв",en:"Tuv",jp:"トゥブ",zone:"central",s:["Манзушир хийд","Горхи-Тэрэлж"],d:"Улаанбаатарын ойролцоох уул, байгаль, соёлын аялал.",de:"Mountains, nature and cultural trips near Ulaanbaatar.",dj:"ウランバートル近郊の山、自然、文化観光があります。",img:"photo-1470770841072-f978cf4d019e"},
{id:"uvs",n:"Увс",en:"Uvs",jp:"ウブス",zone:"west",s:["Увс нуур","Хяргас нуур"],d:"Томоохон нуурууд, шувуу ажиглалт, байгалийн аялал.",de:"Large lakes, birdwatching and nature experiences.",dj:"大きな湖、バードウォッチング、自然体験が楽しめます。",img:"photo-1470770841072-f978cf4d019e"},
{id:"khovd",n:"Ховд",en:"Khovd",jp:"ホブド",zone:"west",s:["Хар-Ус нуур","Мөнххайрхан"],d:"Нуур, өндөр уулс, олон ястны соёл.",de:"Lakes, high mountains and diverse local cultures.",dj:"湖、高山、多様な民族文化が魅力です。",img:"photo-1464822759023-fed622ff2c3b"},
{id:"khuvsgul",n:"Хөвсгөл",en:"Khuvsgul",jp:"フブスグル",zone:"north",s:["Хөвсгөл нуур","Хатгал","Цаатан иргэдийн нутаг"],d:"Цэнгэг нуур, тайга, цаа бугын уламжлалт соёл.",de:"Crystal-clear lake, taiga forests and reindeer culture.",dj:"透明な湖、タイガの森、トナカイ文化を体験できます。",img:"photo-1470770841072-f978cf4d019e"},
{id:"khentii",n:"Хэнтий",en:"Khentii",jp:"ヘンティー",zone:"east",s:["Бурхан Халдун","Балдан Бэрээвэн хийд"],d:"Түүхэн дурсгал, Их хаадын өлгий нутаг.",de:"Historic landmarks and the homeland of great khans.",dj:"歴史的名所と偉大なハーンゆかりの地です。",img:"photo-1464822759023-fed622ff2c3b"}
];
const words={
mn:{home:"Нүүр",regions:"Бүс нутаг",about:"Бидний тухай",contact:"Холбоо",heroTitle:"Монгол орныг хамтдаа нээцгээе",heroText:"Монголын үзэсгэлэнт байгаль, түүх, соёл, аялал жуулчлалын үйлчилгээг нэг дороос.",explore:"Аяллын газрууд үзэх →",regionTitle:"Монгол орны аяллын бүс нутгууд",regionSub:"21 аймаг болон нийслэлийн аяллын газруудтай танилцаарай.",province:"Аймаг",capital:"Нийслэл",languages:"Хэл",search:"Аймаг, аяллын газар хайх...",all:"Бүх бүс нутаг",north:"Хойд бүс",south:"Өмнөд бүс",west:"Баруун бүс",east:"Зүүн бүс",central:"Төвийн бүс",places:"Аяллын газрууд",more:"Дэлгэрэнгүй →",map:"Газрын зураг нээх →",aboutTitle:"MT Mongolia Travel гэж юу вэ?",aboutText:"MT бол Монгол орны аяллын газрууд болон аялал жуулчлалын байгууллагуудын үйлчилгээг нэг дороос хайж, харьцуулж, захиалах боломж бүрдүүлэх зорилготой нэгдсэн платформ юм.",f1:"Аяллын газрууд",f2:"Байр, үйлчилгээ",f3:"Тээвэр, хөтөч",f4:"Олон хэл",contactTitle:"Бидэнтэй холбогдох",contactText:"Аяллын үйлчилгээ болон хамтын ажиллагааны талаар холбогдоорой.",email:"Имэйл илгээх",footer:"Монгол орныг хамтдаа нээцгээе.",empty:"Тохирох бүс нутаг олдсонгүй."},
en:{home:"Home",regions:"Regions",about:"About",contact:"Contact",heroTitle:"Discover Mongolia Together",heroText:"Explore Mongolia's beautiful nature, history, culture and travel services in one place.",explore:"Explore destinations →",regionTitle:"Explore Mongolia's Regions",regionSub:"Discover destinations across 21 provinces and the capital.",province:"Provinces",capital:"Capital",languages:"Languages",search:"Search province or destination...",all:"All regions",north:"North",south:"South",west:"West",east:"East",central:"Central",places:"Destinations",more:"Learn more →",map:"Open map →",aboutTitle:"About MT Mongolia Travel",aboutText:"MT is a travel platform designed to help visitors discover, compare and request bookings for destinations and tourism services across Mongolia.",f1:"Destinations",f2:"Hotels & Services",f3:"Transport & Guides",f4:"Languages",contactTitle:"Contact Us",contactText:"Contact us about travel services and partnerships.",email:"Send Email",footer:"Let's discover Mongolia together.",empty:"No matching regions found."},
jp:{home:"ホーム",regions:"地域",about:"概要",contact:"お問い合わせ",heroTitle:"一緒にモンゴルを発見しましょう",heroText:"モンゴルの美しい自然、歴史、文化、旅行サービスを一か所でご紹介します。",explore:"旅行先を見る →",regionTitle:"モンゴルの旅行地域",regionSub:"21の県と首都の観光地をご覧ください。",province:"県",capital:"首都",languages:"言語",search:"県や観光地を検索...",all:"すべての地域",north:"北部",south:"南部",west:"西部",east:"東部",central:"中央部",places:"観光地",more:"詳細を見る →",map:"地図を開く →",aboutTitle:"MT Mongolia Travelについて",aboutText:"MTはモンゴル各地の観光地や旅行サービスを検索、比較し、予約リクエストできる旅行プラットフォームです。",f1:"観光地",f2:"宿泊・サービス",f3:"交通・ガイド",f4:"多言語",contactTitle:"お問い合わせ",contactText:"旅行サービスや提携についてお問い合わせください。",email:"メールを送る",footer:"一緒にモンゴルを発見しましょう。",empty:"該当する地域が見つかりません。"}
};
let lang="mn";
function setLanguage(l){
 lang=l;
 document.documentElement.lang=l==="jp"?"ja":l;
 document.querySelectorAll("[data-t]").forEach(el=>{const k=el.dataset.t;if(words[l][k])el.textContent=words[l][k]});
 document.getElementById("search").placeholder=words[l].search;
 const f=document.getElementById("filter");
 [...f.options].forEach(o=>{if(words[l][o.value])o.textContent=words[l][o.value]});
 renderRegions();
}
function currentName(r){return r[lang==="mn"?"n":lang==="en"?"en":"jp"]}
function currentDesc(r){return r[lang==="mn"?"d":lang==="en"?"de":"dj"]}
function renderRegions(){
 const q=document.getElementById("search").value.toLocaleLowerCase().trim();
 const zone=document.getElementById("filter").value;
 const list=regions.filter(r=>{
  const haystack=[r.n,r.en,r.jp,...r.s,r.d,r.de,r.dj].join(" ").toLocaleLowerCase();
  return (zone==="all"||r.zone===zone)&&haystack.includes(q);
 });
 const grid=document.getElementById("regionGrid");
 grid.innerHTML="";
 document.getElementById("detail").style.display="none";
 if(!list.length){grid.innerHTML='<div class="empty">'+words[lang].empty+'</div>';return}
 list.forEach(r=>{
  const card=document.createElement("article");card.className="card";
  const img=document.createElement("img");img.src=`https://images.unsplash.com/${r.img}?w=700&q=80`;img.alt=currentName(r);img.loading="lazy";
  const body=document.createElement("div");body.className="card-body";
  const h=document.createElement("h3");h.textContent=currentName(r);
  const p=document.createElement("p");p.textContent=currentDesc(r);
  const tags=document.createElement("div");tags.className="tags";
  r.s.forEach(place=>{const tag=document.createElement("span");tag.className="tag";tag.textContent=place;tags.appendChild(tag)});
  const a=document.createElement("a");a.href="#detail";a.textContent=words[lang].more;a.addEventListener("click",e=>{e.preventDefault();showDetail(r.id)});
  body.append(h,p,tags,a);card.append(img,body);grid.appendChild(card);
 });
}
function showDetail(id){
 const r=regions.find(x=>x.id===id);if(!r)return;
 const detail=document.getElementById("detail");detail.replaceChildren();detail.style.display="block";
 const h=document.createElement("h2");h.textContent=currentName(r);
 const img=document.createElement("img");img.src=`https://images.unsplash.com/${r.img}?w=1200&q=85`;img.alt=currentName(r);
 const p=document.createElement("p");p.textContent=currentDesc(r);
 const sub=document.createElement("h3");sub.style.marginTop="18px";sub.textContent=words[lang].places;
 const ul=document.createElement("ul");r.s.forEach(place=>{const li=document.createElement("li");li.textContent=place;ul.appendChild(li)});
 const a=document.createElement("a");a.className="btn";a.target="_blank";a.rel="noopener";a.textContent=words[lang].map;
 a.href="https://www.google.com/maps/search/?api=1&query="+encodeURIComponent(r.n+" Mongolia");
 detail.append(h,img,p,sub,ul,a);detail.scrollIntoView({behavior:"smooth",block:"start"});
}
renderRegions();
</script>
</body>
</html>
