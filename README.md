# satu-hati-dua-arah
 Proyek produksi video drama sekolah menggunakan AI, Remotion, dan JavaScript.
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Satu Hati Dua Arah — Studio Reels</title>
<style>
:root{color-scheme:dark;--bg:#101923;--panel:#1b2936;--mint:#8de0c5;--muted:#aebdca}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:#f5f7fa;font:15px system-ui,Arial,sans-serif}
header{padding:18px 16px 12px;background:#142b2b;border-bottom:1px solid #31504c}
h1{font-size:20px;margin:0 0 4px}header p{margin:0;color:#c5d8d2;font-size:13px}
main{max-width:900px;margin:auto;padding:14px;display:grid;gap:14px}
.panel{background:var(--panel);border:1px solid #314252;border-radius:14px;padding:14px}
h2{font-size:16px;margin:0 0 10px}
label{display:block;color:#dce6ed;font-size:13px;margin:10px 0 5px}
input[type=file],input[type=text],textarea,select{width:100%;padding:11px;border-radius:9px;border:1px solid #526475;background:#101923;color:white;font:inherit}
textarea{min-height:76px;resize:vertical}
button{border:0;border-radius:10px;padding:12px 14px;background:var(--mint);color:#10221e;font-weight:700;font-size:14px}
button.secondary{background:#334657;color:white}button:disabled{opacity:.45}
.controls{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.preview-wrap{display:flex;justify-content:center;background:#0b1118;padding:12px;border-radius:12px}
canvas{width:min(100%,360px);height:auto;aspect-ratio:9/16;background:#273b45;border-radius:8px}
.note{color:var(--muted);font-size:12px;line-height:1.5}
.status{font-size:13px;color:var(--mint);min-height:20px;margin-top:8px}
@media(min-width:720px){main{grid-template-columns:1fr 1fr}.wide{grid-column:1/-1}}
</style>
</head>
<body>
<header><h1>🎬 SATU HATI DUA ARAH</h1><p>Studio animasi vertikal • Facebook Reels • Instagram Reels • TikTok</p></header>
<main>
<section class="panel">
<h2>1. Masukkan foto karakter</h2>
<label for="photo">Foto referensi Satria, Alya, dan Dimas</label>
<input id="photo" type="file" accept="image/*">
<p class="note">Gunakan foto bertiga yang sudah kamu kirim. Foto diproses di perangkat ini dan tidak diunggah ke server.</p>
<label for="scene">Adegan</label>
<select id="scene">
<option value="0">Adegan 1 — Pagi di kelas</option>
<option value="1">Adegan 2 — Catatan Alya</option>
<option value="2">Adegan 3 — Dimas datang</option>
<option value="3">Adegan 4 — Kejutan presentasi</option>
</select>
<label for="caption">Dialog / teks layar</label>
<textarea id="caption">Alya: Satria, kamu terlambat tujuh menit!</textarea>
<div class="controls" style="margin-top:10px">
<button id="apply">Tampilkan adegan</button>
<button id="motion" class="secondary">Putar pratinjau</button>
</div>
</section>
<section class="panel">
<h2>2. Pratinjau video 9:16</h2>
<div class="preview-wrap"><canvas id="stage" width="720" height="1280"></canvas></div>
<p class="note">Ukuran kanvas 720 × 1280 (rasio 9:16). Gerakan berupa animasi kamera pan/zoom pada foto, dengan judul dan subtitle.</p>
<div class="status" id="status">Unggah foto untuk memulai.</div>
</section>
<section class="panel wide">
<h2>3. Rekam dan ekspor</h2>
<div class="controls">
<button id="record">Rekam video 55 detik</button>
<button id="stop" class="secondary" disabled>Hentikan rekaman</button>
</div>
<p class="note">Ekspor menggunakan perekaman kanvas browser. Format yang tersedia bergantung pada browser; biasanya WebM, bukan MP4. Video ini adalah animasi foto dengan gerakan kamera, bukan animasi AI yang menggerakkan tubuh atau bibir karakter.</p>
<a id="download" hidden style="display:inline-block;margin-top:10px;color:#9de7ce" download="satu-hati-dua-arah-adegan.webm">Unduh video hasil rekaman</a>
</section>
</main>
<script>
const canvas=document.getElementById('stage'),ctx=canvas.getContext('2d');
const photo=document.getElementById('photo'),caption=document.getElementById('caption'),scene=document.getElementById('scene');
const statusEl=document.getElementById('status');
let img=null,playing=false,raf=0,start=0,recorder=null,chunks=[];
const titles=['PAGI DI KELAS','CATATAN ALYA','DIMAS DATANG','KEJUTAN BESOK PAGI'];
function roundedRect(c,x,y,w,h,r){c.beginPath();c.roundRect(x,y,w,h,r);c.fill()}
function draw(t=0){
 const w=canvas.width,h=canvas.height,i=Number(scene.value);
 const p=playing?((t-start)/5000):0;
 ctx.clearRect(0,0,w,h);
 const bg=ctx.createLinearGradient(0,0,w,h);bg.addColorStop(0,'#203c48');bg.addColorStop(1,'#101923');ctx.fillStyle=bg;ctx.fillRect(0,0,w,h);
 if(img){
   const scale=Math.max(w/img.width,h/img.height)*(1.04+0.10*Math.sin(p*1.2));
   const iw=img.width*scale,ih=img.height*scale;
   const drift=Math.sin(p*1.4)*24;
   const x=(w-iw)/2+drift,y=(h-ih)/2+Math.cos(p)*12;
   ctx.save();ctx.beginPath();ctx.rect(0,0,w,h);ctx.clip();ctx.drawImage(img,x,y,iw,ih);
   const shade=ctx.createLinearGradient(0,0,0,h);shade.addColorStop(0,'rgba(0,0,0,.18)');shade.addColorStop(.55,'rgba(0,0,0,0)');shade.addColorStop(1,'rgba(0,0,0,.78)');ctx.fillStyle=shade;ctx.fillRect(0,0,w,h);ctx.restore();
 }else{
   ctx.fillStyle='#d9e8e6';ctx.font='bold 34px system-ui';ctx.textAlign='center';ctx.fillText('UNGGAH FOTO KARAKTER',w/2,h/2-20);
   ctx.font='24px system-ui';ctx.fillText('Satria • Alya • Dimas',w/2,h/2+25);
 }
 ctx.textAlign='left';ctx.fillStyle='#a7efd5';ctx.font='bold 25px system-ui';ctx.fillText('SATU HATI DUA ARAH',42,72);
 ctx.fillStyle='white';ctx.font='bold 38px system-ui';ctx.fillText(titles[i],42,132);
 roundedRect(ctx,30,h-280,w-60,220,24);ctx.fillStyle='rgba(7,14,20,.78)';roundedRect(ctx,30,h-280,w-60,220,24);
 ctx.fillStyle='#fff';ctx.font='bold 28px system-ui';
 const words=caption.value.trim().split(/\s+/);let line='',lines=[],max=42;
 for(const word of words){const test=line?line+' '+word:word;if(test.length>max){lines.push(line);line=word}else line=test}if(line)lines.push(line);
 lines.slice(0,4).forEach((ln,n)=>ctx.fillText(ln,55,h-220+n*43));
 ctx.fillStyle='#b7c9d3';ctx.font='20px system-ui';ctx.fillText('EPISODE 2  •  ADEGAN '+(i+1),42,h-35);
 if(playing)raf=requestAnimationFrame(draw);
}
function stopPreview(){playing=false;cancelAnimationFrame(raf);draw()}
photo.addEventListener('change',e=>{const f=e.target.files[0];if(!f)return;const url=URL.createObjectURL(f);const im=new Image();im.onload=()=>{img=im;URL.revokeObjectURL(url);draw();statusEl.textContent='Foto berhasil dimuat. Pilih adegan dan pratinjau.'};im.src=url});
document.getElementById('apply').onclick=()=>{stopPreview();draw();statusEl.textContent='Adegan '+(Number(scene.value)+1)+' siap dipratinjau.'};
scene.onchange=()=>{stopPreview();draw()};
caption.oninput=()=>{if(!playing)draw()};
document.getElementById('motion').onclick=()=>{if(playing){stopPreview();statusEl.textContent='Pratinjau dihentikan.'}else{playing=true;start=performance.now();raf=requestAnimationFrame(draw);statusEl.textContent='Pratinjau sedang berjalan.'}};
document.getElementById('record').onclick=()=>{
 if(!img){statusEl.textContent='Unggah foto karakter terlebih dahulu.';return}
 const stream=canvas.captureStream(30);
 const mime=['video/webm;codecs=vp9','video/webm;codecs=vp8','video/webm'].find(x=>MediaRecorder.isTypeSupported(x));
 if(!mime){statusEl.textContent='Browser ini belum mendukung rekaman video kanvas.';return}
 chunks=[];recorder=new MediaRecorder(stream,{mimeType:mime});recorder.ondataavailable=e=>{if(e.data.size)chunks.push(e.data)};
 recorder.onstop=()=>{const blob=new Blob(chunks,{type:mime});const url=URL.createObjectURL(blob);const a=document.getElementById('download');a.href=url;a.hidden=false;statusEl.textContent='Video selesai dibuat. Tekan tautan Unduh video hasil rekaman.';document.getElementById('record').disabled=false;document.getElementById('stop').disabled=true;stopPreview()};
 recorder.start();document.getElementById('record').disabled=true;document.getElementById('stop').disabled=false;playing=true;start=performance.now();raf=requestAnimationFrame(draw);statusEl.textContent='Sedang merekam selama 55 detik…';
 setTimeout(()=>{if(recorder&&recorder.state==='recording')recorder.stop()},55000);
};
document.getElementById('stop').onclick=()=>{if(recorder&&recorder.state==='recording')recorder.stop()};
draw();
</script>
</body>
</html>
