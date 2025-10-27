<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Lembrete Escolar</title>
  <meta name="description" content="Lembretes escolares personalizados pelo usuário. Login com Google, email e outros métodos." />

  <style>
    :root{
      --bg:#F6FBFF;
      --card:#FFFFFF;
      --accent:#7FB3D5;
      --accent-2:#F7E7A9;
      --muted:#7A7A7A;
      --success:#7ED3A6;
      --danger:#FF8A8A;
      --radius:12px;
      --shadow: 0 6px 18px rgba(20,40,80,0.06);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    html,body{height:100%;margin:0;background:linear-gradient(180deg,var(--bg),#FFFFFF 60%);}
    .container{max-width:1000px;margin:28px auto;padding:20px;}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:56px;height:56px;border-radius:10px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;box-shadow:var(--shadow)}
    h1{margin:0;font-size:20px}
    p.lead{margin:0;color:var(--muted);font-size:14px}
    .card{background:var(--card);border-radius:var(--radius);box-shadow:var(--shadow);padding:18px}
    main{display:grid;grid-template-columns:320px 1fr;gap:20px;margin-top:18px}
    .sidebar .card{padding:16px}
    .signin-btn{display:flex;gap:10px;align-items:center;padding:10px;border-radius:10px;border:1px solid rgba(0,0,0,0.06);cursor:pointer}
    .signin-btn img{width:20px;height:20px}
    .or{margin:10px 0;text-align:center;color:var(--muted);font-size:13px}
    label{display:block;font-size:13px;margin-top:8px}
    input[type="text"], input[type="email"], input[type="password"], input[type="datetime-local"], textarea, select{
      width:100%;padding:10px;margin-top:6px;border-radius:8px;border:1px solid #E9EEF5;background:#FBFEFF;box-sizing:border-box
    }
    button.primary{background:var(--accent);color:#fff;padding:10px 12px;border-radius:10px;border:0;cursor:pointer}
    button.ghost{background:transparent;border:1px solid rgba(0,0,0,0.06);padding:8px 10px;border-radius:8px}
    .reminder-form{display:grid;grid-template-columns:1fr auto;gap:10px;align-items:start}
    .reminder-list{margin-top:12px;display:grid;gap:10px}
    .reminder{display:flex;align-items:center;gap:12px;padding:12px;border-radius:10px;border:1px solid rgba(10,20,40,0.04);background:linear-gradient(180deg,rgba(255,255,255,0.6),rgba(250,250,255,0.7))}
    .reminder .meta{flex:1}
    .reminder .title{font-weight:600}
    .reminder .time{font-size:13px;color:var(--muted)}
    .chip{padding:6px 8px;border-radius:999px;font-size:12px}
    .controls{display:flex;gap:8px}
    .small{padding:6px 8px;font-size:13px}
    footer{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}
    @media (max-width:880px){main{grid-template-columns:1fr} .logo{width:48px;height:48px}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">LE</div>
        <div>
          <h1>Lembrete Escolar</h1>
          <p class="lead">Lembretes personalizados para tarefas, provas e trabalhos.</p>
        </div>
      </div>
      <div id="user-info" style="text-align:right">
        <div id="greeting">Faça login para começar</div>
      </div>
    </header>

    <main>
      <aside class="sidebar">
        <div class="card" id="loginCard">
          <h3>Entrar / Registrar</h3>
          <div style="margin-top:12px">
            <div class="signin-btn" id="googleBtn" title="Entrar com Google">
              <img src="https://www.gstatic.com/devrel-devsite/prod/vbd6a3a0b0b2ac5a76e9f5a8b3c5beea5f6f1c5d1f3a7b6c6b8e8b6a5a5a5a5a7/logo.png" alt="G"/>
              <div>Entrar com Google</div>
            </div>
          </div>
          <div class="or">ou</div>
          <form id="emailLogin">
            <label for="email">Email</label>
            <input id="email" type="email" placeholder="seu@email.com" required />
            <label for="senha">Senha</label>
            <input id="senha" type="password" placeholder="senha" />
            <div style="display:flex;gap:8px;margin-top:10px">
              <button type="submit" class="primary">Entrar</button>
              <button type="button" id="demoRegister" class="ghost">Cadastrar</button>
            </div>
          </form>
        </div>

        <div class="card" id="prefsCard" style="margin-top:12px">
          <h4>Preferências</h4>
          <label>Notificações do navegador</label>
          <button id="requestNotify" class="small">Ativar</button>
          <label style="margin-top:8px">Tema</label>
          <select id="themeSelect">
            <option value="school">Padrão escolar</option>
            <option value="calm">Calmo</option>
            <option value="mint">Verde menta</option>
          </select>
        </div>
      </aside>

      <section>
        <div class="card">
          <h3>Meus lembretes</h3>
          <div style="margin-top:8px;color:var(--muted)">Adicione tarefas, provas ou trabalhos. Você pode editar, marcar como concluído e remover.</div>
          <form id="addForm" class="reminder-form" style="margin-top:12px">
            <div>
              <input id="title" type="text" placeholder="Título (ex: Prova de História)" required />
              <textarea id="desc" placeholder="Descrição (opcional)" rows="2" style="margin-top:8px"></textarea>
              <label for="when">Data e hora</label>
              <input id="when" type="datetime-local" />
            </div>
            <div style="display:flex;flex-direction:column;gap:8px">
              <button type="submit" class="primary">Adicionar</button>
              <button type="button" id="clearAll" class="ghost">Apagar tudo</button>
            </div>
          </form>
          <div class="reminder-list" id="list"></div>
        </div>
        <footer>
          © Lembrete Escolar — desenvolvido para fins educativos.
        </footer>
      </section>
    </main>
  </div>

  <script>
    const el = id=>document.getElementById(id);
    let currentUser=null;
    function keyForUser(email){return 'lembretes::'+email;}
    function saveReminders(email,data){localStorage.setItem(keyForUser(email),JSON.stringify(data));}
    function loadReminders(email){try{return JSON.parse(localStorage.getItem(keyForUser(email)))||[];}catch(e){return []}}
    function formatDate(d){if(!d) return ''; const dt=new Date(d); return dt.toLocaleString();}
    function renderList(){
      const list = el('list'); list.innerHTML='';
      if(!currentUser){ list.innerHTML='<div style="color:var(--muted)">Faça login para ver seus lembretes.</div>'; return }
      const items = loadReminders(currentUser.email);
      if(items.length===0){ list.innerHTML='<div style="color:var(--muted)">Nenhum lembrete — adicione o primeiro!</div>'; return }
      items.sort((a,b)=>(a.when||'')>(b.when||'')?1:-1);
      items.forEach((it,idx)=>{
        const node = document.createElement('div'); node.className='reminder';
        node.innerHTML=`
          <div style="width:8px;height:48px;border-radius:8px;background:${it.done?'var(--success)':'var(--accent)'}"></div>
          <div class="meta">
            <div class="title">${it.title} ${it.done?'<span class="chip" style="background:var(--success)">Concluído</span>':''}</div>
            <div class="time">${it.when?formatDate(it.when):'<em>Sem data</em>'}</div>
            <div style="margin-top:8px;color:var(--muted)">${it.desc||''}</div>
          </div>
          <div class="controls">
            <button class="small" data-action="toggle" data-idx="${idx}">${it.done?'Desmarcar':'Marcar'}</button>
            <button class="small" data-action="edit" data-idx="${idx}">Editar</button>
            <button class="small" data-action="delete" data-idx="${idx}">Apagar</button>
          </div>
        `;
        list.appendChild(node);
      });
    }

    el('addForm').addEventListener('submit', e=>{e.preventDefault(); if(!currentUser){alert('Faça login primeiro.'); return} const title=el('title').value.trim(); if(!title) return alert('Digite um título'); const desc=el('desc').value.trim(); const when=el('when').value||null; const items=loadReminders(currentUser.email); items.push({title,desc,when,done:false}); saveReminders(currentUser.email,items); el('title').value=''; el('desc').value=''; el('when').value=''; renderList();});
    el('clearAll').addEventListener('click',()=>{if(!currentUser)return alert('Faça login'); if(!confirm('Apagar todos os lembretes?')) return; saveReminders(currentUser.email,[]); renderList();});

    function setUser(user){currentUser=user; el('greeting').textContent=user?`Olá, ${user.name||user.email}`:'Faça login para começar'; renderList();}

    el('emailLogin').addEventListener('submit', e=>{e.preventDefault(); const email=el('email').value.trim(); if(!email) return alert('Digite email'); const user={email:email,name: email.split('@')[0]}; if(!localStorage.getItem(keyForUser(email))) saveReminders(email,[]); setUser(user); alert('Logado como '+email);});
    el('demoRegister').addEventListener('click', ()=>{const email=prompt('Informe um email para cadastrar'); if(!email) return; saveReminders(email,[]); alert('Conta criada. Faça login usando o email.');});
    renderList();
  </script>
</body>
</html>
