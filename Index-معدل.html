<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>ماسح باركود المنتجات</title>
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
<style>
*{box-sizing:border-box}body{margin:0;background:#f1f5f9;color:#0f172a;font-family:Tahoma,Arial,sans-serif;padding:18px}
.card{max-width:520px;margin:20px auto;background:white;border-radius:20px;padding:18px;box-shadow:0 8px 28px #0f172a18}
h2{text-align:center;margin:5px 0 8px}p{text-align:center;color:#475569;font-size:14px}
#reader{width:100%;overflow:hidden;border-radius:14px}
button{width:100%;border:0;border-radius:12px;padding:14px;margin-top:12px;font-size:16px;font-weight:bold;background:#0284c7;color:white}
#status{margin-top:14px;text-align:center;font-weight:bold;color:#334155;min-height:24px}
#result{direction:ltr;text-align:center;font-size:22px;font-weight:bold;padding:12px;background:#ecfeff;border-radius:10px;word-break:break-all;display:none}
.small{font-size:12px;color:#64748b;text-align:center}
</style>
</head>
<body>
<div class="card">
<h2>ماسح باركود المنتجات</h2>
<p>وجّه الكاميرا إلى الباركود وثبّت الجوال لثوانٍ حتى تتم القراءة.</p>
<div id="reader"></div>
<div id="status">اضغط تشغيل الكاميرا واسمح بالوصول إليها.</div>
<div id="result"></div>
<button id="start">تشغيل الكاميرا</button>
<button id="again" style="display:none;background:#475569">مسح باركود آخر</button>
<div class="small">يدعم EAN-13 وEAN-8 وUPC وCode 128 وCode 39 وITF.</div>
</div>
<script>
let scanner=null, locked=false;
const statusEl=document.getElementById('status');
const resultEl=document.getElementById('result');
const formats=[
 Html5QrcodeSupportedFormats.EAN_13,
 Html5QrcodeSupportedFormats.EAN_8,
 Html5QrcodeSupportedFormats.UPC_A,
 Html5QrcodeSupportedFormats.UPC_E,
 Html5QrcodeSupportedFormats.CODE_128,
 Html5QrcodeSupportedFormats.CODE_39,
 Html5QrcodeSupportedFormats.ITF
];
function deliver(value){
 value=String(value||'').trim();
 if(!value||locked)return;
 locked=true;
 resultEl.textContent=value; resultEl.style.display='block';
 statusEl.textContent='تمت قراءة الباركود بنجاح';
 const payload={type:'PURCHASE_BARCODE_SCANNED',value};
 try{if(window.parent&&window.parent!==window)window.parent.postMessage(payload,'*')}catch(e){}
 try{if(window.opener&&!window.opener.closed)window.opener.postMessage(payload,'*')}catch(e){}
 if(scanner){scanner.stop().catch(()=>{});}
 document.getElementById('start').style.display='none';
 document.getElementById('again').style.display='block';
}
async function start(){
 locked=false; resultEl.style.display='none';
 statusEl.textContent='جاري تشغيل الكاميرا...';
 document.getElementById('start').disabled=true;
 try{
  if(!scanner) scanner=new Html5Qrcode('reader',{formatsToSupport:formats,verbose:false});
  const cameras=await Html5Qrcode.getCameras();
  if(!cameras.length)throw new Error('لم يتم العثور على كاميرا');
  const cam=cameras.find(c=>/back|rear|environment|خلف/i.test(c.label))||cameras[cameras.length-1];
  await scanner.start(cam.id,{fps:12,qrbox:(w,h)=>({width:Math.floor(Math.min(w,h)*0.82),height:Math.floor(Math.min(w,h)*0.42)}),aspectRatio:1.5},decoded=>deliver(decoded),()=>{});
  statusEl.textContent='الكاميرا تعمل — وجّهها إلى الباركود';
 }catch(e){
  statusEl.textContent='تعذر تشغيل/قراءة الكاميرا: '+(e.message||e);
 }
 document.getElementById('start').disabled=false;
}
document.getElementById('start').addEventListener('click',start);
document.getElementById('again').addEventListener('click',async()=>{
 locked=false;resultEl.style.display='none';document.getElementById('again').style.display='none';document.getElementById('start').style.display='block';await start();
});
</script>
</body>
</html>
