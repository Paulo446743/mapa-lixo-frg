<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Raio-X Limpeza Urbana</title>
<style>
body{font-family:Arial,sans-serif;background:#f2f2f2;padding:15px}
.box{background:#fff;padding:20px;border-radius:12px;max-width:600px;margin:auto}
h1{font-size:22px} label{font-weight:bold;display:block;margin-top:15px}
select,input,textarea{width:100%;padding:10px;margin-top:5px;border:1px solid #ccc;border-radius:8px}
button{background:#1a73e8;color:#fff;border:0;padding:14px;width:100%;border-radius:8px;font-size:16px;margin-top:20px}
#msg{background:#d4edda;padding:12px;border-radius:8px;margin-top:15px;display:none}
</style>
</head>
<body>
<div class="box">
<h1>🗑️ Raio-X Limpeza Urbana</h1>
<p>Fazenda Rio Grande + Região Metropolitana de Curitiba</p>
<label>1. Qual é a sua cidade?</label>
<select id="cidade"><option>Fazenda Rio Grande</option><option>Mandirituba</option><option>Araucária</option><option>São José dos Pinhais</option><option>Curitiba</option><option>Outra</option></select>
<label>2. Qual é o seu bairro?</label>
<input id="bairro" placeholder="Ex: Eucalipto">
<label>3. Como você avalia a coleta de lixo no seu bairro?</label>
<select id="avaliacao"><option>Boa</option><option>Regular</option><option>Ruim</option><option>Péssima</option></select>
<label>4. Você sabia que existe ponto de descarte de entulho?</label>
<select id="sabia"><option>Sim</option><option>Não</option></select>
<label>5. Você já viu descarte irregular no seu bairro?</label>
<select id="descarte"><option>Sim</option><option>Não</option></select>
<label>6. Comentário / Sugestão</label>
<textarea id="comentario" rows="3"></textarea>
<button onclick="enviar()">Enviar Resposta</button>
<div id="msg">✅ Resposta enviada! Obrigado!</div>
<p id="contador"></p>
</div>
<script>
const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbz6ZGpuwYMFjDIN2M-lTAloTOUiKM8nggGg1L3_4gHoK6Y-GjtLj8trupnsFFX9_Jn9/exec";
function atualizar(){ let l = JSON.parse(localStorage.getItem('respostas')||'[]'); document.getElementById('contador').innerText = "Resultados até agora (neste aparelho): " + l.length + " respostas salvas."; }
function enviar(){
  let dados = {cidade:document.getElementById('cidade').value, bairro:document.getElementById('bairro').value, avaliacao:document.getElementById('avaliacao').value, sabia:document.getElementById('sabia').value, descarte:document.getElementById('descarte').value, comentario:document.getElementById('comentario').value};
  if(!dados.bairro){ alert("Preencha o bairro"); return; }
  let l = JSON.parse(localStorage.getItem('respostas')||'[]'); l.push(dados); localStorage.setItem('respostas', JSON.stringify(l));
  fetch(SCRIPT_URL, {method:'POST', mode:'no-cors', headers:{'Content-Type':'application/json'}, body: JSON.stringify(dados)}).then(()=>{ document.getElementById('msg').style.display='block'; atualizar(); }).catch(()=>{ document.getElementById('msg').style.display='block'; atualizar(); });
}
atualizar();
</script>
</body>
</html>