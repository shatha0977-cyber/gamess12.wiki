Welcome to the gamess12 wiki!
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <title>تصنيفات</title>
  <style>
    body { font-family: sans-serif; background:#f5f5f5; }
    #grid { display:flex; flex-wrap:wrap; gap:20px; }
    .card {
      width:180px; cursor:pointer; background:white;
      border-radius:10px; padding:10px; text-align:center;
      box-shadow:0 2px 5px rgba(0,0,0,0.2);
    }
    .card img { width:100%; border-radius:10px; }
    .badge { font-size:12px; color:#666; }
  </style>
</head>
<body>

<h2>شبكة التصنيفات</h2>
<div id="grid"></div>

<script>
const CATEGORIES = [
  {
    name: "أكلات", 
    cover: "food.jpg",
    images: ["food.jpg"],
    link: "https://www.canva.com/design/DAGmGN2Vxas/8uQL_HriC0Gs79oWZgR8Mw/view?utm_content=DAGmGN2Vxas&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hfb4420793e"
  },{
    name: "أعلام",
    cover: "download-4.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ],
    link:"https://www.canva.com/design/DAGmBCrSWlE/ExqBNrC92vubyY0eH-RFrw/view?utm_content=DAGmBCrSWlE&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h2c879244dd"
  },
    {
    name:"مطاعم",
    cover: "download-2.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ], link:"https://www.canva.com/design/DAGx0SQJF4s/pdmDzhU_RLqUnN79gS2X5A/view?utm_content=DAGx0SQJF4s&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h1a3a32245d" },
      {
    name: "براندات",
    cover: "download.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ],link:"https://www.canva.com/design/DAGx14ATjR8/yyoA9P5cOnulyjRykElpHQ/view?utm_content=DAGx14ATjR8&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h638c7f2a71"
  },  {
    name: "مشاهير",
    cover: "images.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ],link:"https://www.canva.com/design/DAGx2TVs5wM/3uydudG7qndnJTnV4fgEdw/view?utm_content=DAGx2TVs5wM&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hb25d49f601"
  },  {
    name: "برامج",
    cover: "download-1.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ]
  },  {
    name: "فواكه وخضراوات",
    cover: "download-5.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ]
  },{
    name: "حيوانات",
    cover: "download-6.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ]
  },
  {
    name: "ميك اب",
    cover: "download-3.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ]
  },
  {
    name: "افلام ومسلسلات",
    cover: "download-3.jpg",
    images: [
      "flag1.jpg",
      "flag2.jpg",
      "flag3.jpg"
    ]
  }
];

function renderGrid(list = CATEGORIES){
  const grid = document.getElementById("grid");
  grid.innerHTML = "";
  list.forEach((c)=>{
    const count = c.images.length;
    const el = document.createElement("article");
    el.className = "card";
    el.innerHTML = `
      <img src="${c.cover}" alt="${c.name}">
      <h3>${c.name} <span class="badge">${count ? count + " صورة" : "رابط"}</span></h3>
    `;
    if(c.link){
      el.addEventListener("click", ()=> window.location.href = c.link);
    } else {
      el.addEventListener("click", ()=> alert("عرض الصور: " + c.images.join(", ")));
    }
    grid.appendChild(el);
  });
}

renderGrid();
</script>
</body>
</html>