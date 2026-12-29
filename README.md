
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maintenance Report</title>
<style>
  *{box-sizing:border-box} body{font-family:Arial,sans-serif;background:#e9eef2;margin:0;padding:12px}
  .page{background:#fff;max-width:820px;margin:auto;padding:20px;border-radius:10px}
  h1{text-align:center;margin:0;font-size:24px} h2{font-size:16px;background:#0b3d66;color:#fff;padding:8px 10px;border-radius:6px;margin-top:20px}
  .top{display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;background:#f2f6f9;padding:12px;border-radius:8px;margin-top:12px}
  label{font-size:13px;font-weight:bold;display:block;margin:10px 0 4px}
  input,select,textarea{width:100%;padding:10px;border:1px solid #ccc;border-radius:6px;font-size:14px}
  textarea{min-height:80px;resize:vertical}
  .row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
  .photos{display:grid;grid-template-columns:1fr 1fr;gap:10px}
  .photo-box{border:2px dashed #999;border-radius:8px;padding:8px;text-align:center;min-height:180px}
  .photo-box img{width:100%;max-height:180px;object-fit:cover;border-radius:6px;display:none}
  .photo-box input{border:none;padding:5px}
  .sig-box{border:1px solid #333;border-radius:6px;height:120px;width:100%;touch-action:none}
  .sig-row{display:grid;grid-template-columns:1fr 1fr;gap:15px}
  .btns{display:flex;gap:10px;flex-wrap:wrap;margin-top:20px}
  button{flex:1;padding:13px;border:none;border-radius:8px;font-weight:bold;font-size:15px;cursor:pointer}
  .print{background:#007bff;color:#fff} .clear{background:#ff9800;color:#fff} .folder{background:#28a745;color:#fff} .summ{background:#6f42c1;color:#fff}
  #folderName{font-size:13px;color:#333;margin-top:6px;text-align:center}
  .pdf-box{border:1px solid #ccc;border-radius:8px;padding:12px;background:#fafafa}
  .small{font-size:12px;color:#555}
  @media print{ body{background:#fff;padding:0} .no-print{display:none!important} .page{box-shadow:none;border-radius:0;max-width:100%} input,textarea{border:none;border-bottom:1px solid #999;border-radius:0} }
</style>
</head>
<body>
<div class="page">
  <h1>MAINTENANCE REPORT</h1>
  <p style="text-align:center;margin:5px 0;color:#555"><input type="text" placeholder="Company / Site Name - Type Here" style="text-align:center;border:none;border-bottom:1px solid #ccc"></p>

  <div class="top">
    <div><b>Report No:</b> <span id="reportNo" style="color:#d00;font-weight:bold"></span></div>
    <div><b>Date:</b> <span id="dateNow"></span></div>
  </div>

  <div class="row">
    <div><label>Location / Site</label><input type="text" placeholder="e.g. Kokopo Terminal"></div>
    <div><label>Equipment / Asset</label><input type="text" placeholder="e.g. Pump / Generator"></div>
  </div>
  <div class="row">
    <div><label>Work Order No</label><input type="text"></div>
    <div><label>Priority</label><select><option>Low</option><option>Medium</option><option>High</option><option>Urgent</option></select></div>
  </div>
  <div><label>Reported By</label><input type="text" placeholder="Name"></div>

  <h2>1. NON-CONFORMANCE REPORT</h2>
  <label>Non-Conformance Description / Fault Found</label>
  <textarea id="ncr" placeholder="Describe what was found, when, and impact..."></textarea>
  <div class="row">
    <div><label>Category</label><select><option>Mechanical</option><option>Electrical</option><option>Safety</option><option>Quality / Fuel</option><option>Other</option></select></div>
    <div><label>Risk / Impact</label><select><option>Minor</option><option>Moderate</option><option>Major</option><option>Critical - Shutdown</option></select></div>
  </div>
  <label>Immediate Action Taken</label>
  <textarea placeholder="e.g. Isolated pump, LOTO applied..."></textarea>

  <h2>2. ACTION ALLOCATION & COMMENTS</h2>
  <label>Action Required</label><textarea placeholder="What needs to be done?"></textarea>
  <div class="row">
    <div><label>Allocated To</label><input type="text" placeholder="Technician Name"></div>
    <div><label>Due Date</label><input type="date"></div>
  </div>
  <label>Allocation Comments / Supervisor Comments</label><textarea placeholder="Supervisor instructions, parts needed..."></textarea>
  <label>Parts / Materials Required</label><input type="text" placeholder="e.g. Seal kit, filter">

  <h2>3. ACTION COMPLETE SUMMARY</h2>
  <label>Work Completed</label><textarea placeholder="Describe repair, tests..."></textarea>
  <div class="row">
    <div><label>Date Completed</label><input type="date"></div>
    <div><label>Time Taken (hrs)</label><input type="number" placeholder="e.g. 3.5"></div>
  </div>
  <label>Test / Verification Result</label>
  <select><option>Pass - Returned to Service</option><option>Pass with Monitoring</option><option>Fail - Further Work Required</option></select>
  <label>Follow-up Required?</label><textarea placeholder="If any..."></textarea>

  <h2>4. PICTURES (4 Photos - Camera Upload)</h2>
  <div class="photos">
    <div class="photo-box"><b>Photo 1 - Before / Fault</b><img id="img1"><input type="file" accept="image/*" capture="environment" onchange="preview(this,'img1')"></div>
    <div class="photo-box"><b>Photo 2 - During Work</b><img id="img2"><input type="file" accept="image/*" capture="environment" onchange="preview(this,'img2')"></div>
    <div class="photo-box"><b>Photo 3 - After Repair</b><img id="img3"><input type="file" accept="image/*" capture="environment" onchange="preview(this,'img3')"></div>
    <div class="photo-box"><b>Photo 4 - Test / Other</b><img id="img4"><input type="file" accept="image/*" capture="environment" onchange="preview(this,'img4')"></div>
  </div>

  <h2>ADDITIONAL INFORMATION - Upload PDF & Auto Summarize</h2>
  <div class="pdf-box no-print">
    <label>Upload PDF Document (e.g. QC Log, Manual, Inspection Sheet, Email PDF)</label>
    <input type="file" id="pdfFile" accept="application/pdf">
    <label>Summary Length</label>
    <select id="sumLen"><option value="5">Short - 5 key points</option><option value="10" selected>Medium - 10 key points</option><option value="15">Detailed - 15 key points</option></select>
    <button type="button" class="summ" onclick="summarizePDF()" id="sumBtn">📄 Summarize PDF to Additional Information</button>
    <div id="pdfStatus" class="small" style="margin-top:8px"></div>
    <div id="pdfFileName" class="small"></div>
  </div>
  <label>Additional Information / Notes Summary</label>
  <textarea id="additionalInfo" style="min-height:160px" placeholder="Summary from PDF will appear here. You can also type or edit manually..."></textarea>
  <label>Source PDF File Name</label>
  <input type="text" id="sourcePdfName" placeholder="Auto-filled from uploaded PDF">

  <h2>NAME & SIGNATURES</h2>
  <div class="sig-row">
    <div>
      <label>Technician Name</label><input type="text" placeholder="Technician Name">
      <label>Technician Signature</label><canvas class="sig-box" id="sig1"></canvas>
      <button type="button" class="no-print" style="background:#eee;padding:6px;font-size:12px" onclick="clearSig('sig1')">Clear Signature</button>
      <label>Date</label><input type="date">
    </div>
    <div>
      <label>Supervisor Name</label><input type="text" placeholder="Supervisor Name">
      <label>Supervisor Signature</label><canvas class="sig-box" id="sig2"></canvas>
      <button type="button" class="no-print" style="background:#eee;padding:6px;font-size:12px" onclick="clearSig('sig2')">Clear Signature</button>
      <label>Date</label><input type="date">
    </div>
  </div>

  <div class="btns no-print">
    <button class="folder" onclick="chooseFolder()">📁 Select Folder to Save</button>
    <button class="print" onclick="window.print()">🖨️ Print / Save as PDF</button>
    <button class="clear" onclick="if(confirm('Clear all?')) location.reload()">Clear Form</button>
  </div>
  <div id="folderName" class="no-print">No folder selected - PDF will go to Downloads by default.</div>
  <p class="no-print" style="font-size:12px;text-align:center;color:#777">Tip: On Print screen, select Destination > Save as PDF > Choose folder.</p>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script>
pdfjsLib.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
const now=new Date();
const ymd=now.getFullYear()+String(now.getMonth()+1).padStart(2,'0')+String(now.getDate()).padStart(2,'0');
document.getElementById('reportNo').textContent='MR-'+ymd+'-'+Math.floor(100+Math.random()*900);
document.getElementById('dateNow').textContent=now.toLocaleDateString('en-GB')+' '+now.toLocaleTimeString([], {hour:'2-digit',minute:'2-digit'});

function preview(input,id){ const f=input.files[0]; if(!f) return; const img=document.getElementById(id); img.src=URL.createObjectURL(f); img.style.display='block'; }

function setupSig(id){
  const c=document.getElementById(id); const ctx=c.getContext('2d');
  function resize(){ c.width=c.offsetWidth; c.height=120; ctx.strokeStyle='#000'; ctx.lineWidth=2; ctx.lineCap='round'; }
  resize(); window.addEventListener('resize',resize);
  let drawing=false,last=null;
  function pos(e){ const r=c.getBoundingClientRect(); const t=e.touches?e.touches[0]:e; return {x:t.clientX-r.left,y:t.clientY-r.top}; }
  c.addEventListener('mousedown',e=>{drawing=true;last=pos(e)});
  c.addEventListener('mousemove',e=>{ if(!drawing)return; const p=pos(e); ctx.beginPath(); ctx.moveTo(last.x,last.y); ctx.lineTo(p.x,p.y); ctx.stroke(); last=p; });
  window.addEventListener('mouseup',()=>drawing=false);
  c.addEventListener('touchstart',e=>{e.preventDefault();drawing=true;last=pos(e)});
  c.addEventListener('touchmove',e=>{e.preventDefault(); if(!drawing)return; const p=pos(e); ctx.beginPath(); ctx.moveTo(last.x,last.y); ctx.lineTo(p.x,p.y); ctx.stroke(); last=p; });
  c.addEventListener('touchend',()=>drawing=false);
}
setupSig('sig1'); setupSig('sig2');
function clearSig(id){ const c=document.getElementById(id); c.getContext('2d').clearRect(0,0,c.width,c.height); }

async function chooseFolder(){
  try{ if(window.showDirectoryPicker){ const d=await window.showDirectoryPicker(); document.getElementById('folderName').textContent='Folder selected: '+d.name+' - When you Print > Save as PDF, choose this folder.'; } else alert('Use Print > Save as PDF and choose folder in save dialog.'); }catch(e){}
}

async function summarizePDF(){
  const file=document.getElementById('pdfFile').files[0];
  const status=document.getElementById('pdfStatus');
  if(!file){ alert('Please upload a PDF first'); return; }
  document.getElementById('sourcePdfName').value=file.name;
  document.getElementById('pdfFileName').textContent='Source: '+file.name+' ('+(file.size/1024/1024).toFixed(2)+' MB)';
  status.textContent='Reading PDF... please wait';
  try{
    const buf=await file.arrayBuffer();
    const pdf=await pdfjsLib.getDocument({data:[STRIPPED]
    let fullText='';
    for(let i=1;i<=pdf.numPages;i++){
      const page=await pdf.getPage(i);
      const tc=await page.getTextContent();
      const pageText=tc.items.map(it=>it.str).join(' ');
      fullText += '\n[Page '+i+'] '+pageText;
    }
    if(!fullText.trim()){ status.textContent='No readable text found in PDF (it may be scanned image only). Type notes manually.'; return; }
    const keywords=['fail','failed','non','defect','damage','leak','fault','issue','action','required','complete','repair','replace','inspect','check','test','result','pass','warning','critical','urgent','recommend','follow','due','date','pump','fuel','jet','quality','safety','maintenance','breakdown','shutdown','escalat'];
    let sentences=fullText.replace(/\n/g,' ').split(/(?<=[.!:;])\s+/).filter(s=>s.trim().length>25);
    sentences=sentences.filter(s=>s.length<400);
    let scored=sentences.map(s=>{ let score=0; const low=s.toLowerCase(); keywords.forEach(k=>{ if(low.includes(k)) score+=2; }); if(s.length>40 && s.length<200) score+=1; return {s:s.trim(), score}; });
    scored.sort((a,b)=>b.score-a.score);
    const limit=parseInt(document.getElementById('sumLen').value);
    const top=scored.slice(0,limit);
    const ordered=sentences.filter(s=>top.some(t=>t.s===s.trim())).slice(0,limit);
    const summary='SUMMARY FROM PDF: '+file.name+' ('+pdf.numPages+' pages)\n\n' + ordered.map((s,i)=> (i+1)+'. '+s.trim()).join('\n') + '\n\n---\nFull extracted notes (first 2000 chars):\n' + fullText.substring(0,2000);
    document.getElementById('additionalInfo').value=summary;
    status.textContent='Done! Summarized '+pdf.numPages+' pages, '+sentences.length+' notes found. Summary added to Additional Information. You can edit it.';
  }catch(e){ status.textContent='Error: '+e.message; }
}
</script>
</body>
</html>
