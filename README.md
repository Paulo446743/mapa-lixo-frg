<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Raio-X Limpeza Urbana - FRG + RMC | ODS 11</title>
<style>
body{font-family:Arial,sans-serif;background:#f0f2f5;margin:0;padding:20px}
.container{max-width:600px;margin:auto;background:#fff;padding:25px;border-radius:12px;box-shadow:0 2px 10px rgba(0,0,0,.1)}
h1{color:#1a7a3a;text-align:center;font-size:22px}
p{text-align:center;color:#555}
label{font-weight:bold;display:block;margin-top:15px}
select,input,textarea{width:100%;padding:12px;margin-top:5px;border:1px solid #ccc;border-radius:8px;box-sizing:border-box}
button{width:100%;background:#1a7a3a;color:#fff;border:none;padding:15px;margin-top:20px;border-radius:8px;font-size:16px;font-weight:bold;cursor:pointer}
#msg{text-align:center;font-weight:bold;margin-top:15px}
.badge{background:#e8f5e9;padding:10px;border-radius:8px;text-align:center;font-size:13px;margin-bottom:15px}
.resultados{background:#f9f9f9;padding:15px;border-radius:8px;margin-top:20px;font-size:14px}
</style>
</head>
<body>
<div class="container">
<h1>🗑️ Raio-X Limpeza Urbana</h1>
<p><b>Fazenda Rio Grande + Região Metropolitana de Curitiba</b><br>Projeto Anhanguera | ODS 11 - Cidades Sustentáveis</p>
<div class="badge">⚠️ O lixo da RMC é tratado em Fazenda Rio Grande.<br>Sua opinião ajuda a melhorar toda a região!</div>

<form id="formLixo">
<label>1. Em qual cidade você mora?</label>
<select name="cidade" required>
<option value="">Selecione...</option>
<option>Fazenda Rio Grande</option><option>Curitiba</option><option>Araucária</option>
<option>São José dos Pinhais</option><option>Pinhais</option><option>Colombo</option>
<option>Almirante Tamandaré</option><option>Campo Largo</option><option>Mandirituba</option>
<option>Quitandinha</option><option>Outra cidade da RMC</option>
</select>

<label>2. Qual seu bairro?</label>
<input type="text" name="bairro" placeholder="Ex: Eucaliptos, Centro, Gralha Azul..." required>

<label>3. Como você avalia a coleta de lixo na sua rua?</label>
<select name="avaliacao" required>
<option value="">Selecione...</option>
<option>Ótima</option><option>Boa</option><option>Regular</option><option>Ruim</option><option>Péssima</option>
</select>

<label>4. Você sabia que grande parte do lixo da RMC é tratado em Fazenda Rio Grande?</label>
<select name="sabia" required><option value="">Selecione...</option><option>Sim, sabia</option><option>Não, não sabia</option></select>

<label>5. Tem ponto de descarte irregular perto de você?</label>
<select name="descarte" required><option value="">Selecione...</option><option>Sim</option><option>Não</option></select>

<label>6. Comentário livre:</label>
<textarea name="comentario" rows="3" placeholder="Ex: Tem entulho acumulado na rua..."></textarea>

<button type="submit">ENVIAR RESPOSTA ✅</button>
<div id="msg"></div>
</form>

<div class="resultados">
<b>📊 Resultados até agora (neste aparelho):</b>
<div id="contador">Nenhuma resposta ainda.</div>
<button onclick="exportar()" style="background:#111">📥 BAIXAR RESPOSTAS EM EXCEL</button>
</div>

<p style="font-size:12px">Pesquisa anônima | 1 minuto | Aluno: Paulo Lachovicz - Anhanguera</p>
</div>

<script>
const SCRIPT_URL = "COLE_AQUI_SEU_LINK_DO_GOOGLE_APPS_SCRIPT";
const form = document.getElementById('formLixo');
const msg = document.getElementById('msg');

function atualizarContador(){
  const dados = JSON.parse(localStorage.getItem('respostas_lixo') || '[]');
  document.getElementById('contador').innerHTML = dados.length + ' respostas salvas.<br>' + dados.map(d=> '• ' + d.cidade + ' - ' + d.bairro + ' - ' + d.avaliacao).join('<br>');
}
atualizarContador();

form.addEventListener('submit', async (e)=>{
  e.preventDefault();
  msg.style.color = 'orange'; msg.textContent = "Enviando... aguarde...";
  const data = Object.fromEntries(new FormData(e.target).entries());
  data.data = new Date().toLocaleString('pt-BR');
  // 1. Salva local (não perde nunca)
  let lista = JSON.parse(localStorage.getItem('respostas_lixo') || '[]');
  lista.push(data);
  localStorage.setItem('respostas_lixo', JSON.stringify(lista));
  // 2. Tenta salvar no Google Sheets
  try{
    await fetch(SCRIPT_URL, {method:'POST', mode:'no-cors', headers:{'Content-Type':'application/json'}, body: JSON.stringify(data)});
  }catch(err){}
  msg.style.color = 'green'; msg.textContent = "✅ Obrigado! Sua resposta foi salva com sucesso!";
  e.target.reset(); atualizarContador();
});

function exportar(){
  const dados = JSON.parse(localStorage.getItem('respostas_lixo') || '[]');
  if(!dados.length){ alert('Ainda não tem respostas'); return; }
  let csv = "Data,Cidade,Bairro,Avaliacao,Sabia,Descarte,Comentario\n";
  dados.forEach(d=>{ csv += `"${d.data}","${d.cidade}","${d.bairro}","${d.avaliacao}","${d.sabia}","${d.descarte}","${d.comentario||''}"\n`; });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([csv], {type:'text/csv'}));
  a.download = 'respostas-mapa-lixo.csv'; a.click();
}
</script>
</body>
</html>