// ==UserScript==
// @name         Kianda bot + Corrida — tudo em um
// @match        https://mwangole.ao/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==
// UM SÓ SCRIPT (substitui o "Kianda bot" e o "Corrida"). Funciona também colado na consola.
// TODAS as opções arrancam DESLIGADAS. Liga só o que queres no painel.
// No ecrã inicial do TELEFONE aparecem 2 apps: "Bot" (primeiro) e "Corrida".
//   Bot     = Estado · Loja · Trabalho · Telefone · Kambas · Tribunal · Mover · Ecrã
//   Corrida = minimapa, marcar/gravar percurso, calibrar volante e iniciar a corrida
// Atalhos: Alt+V abre/esconde o Bot · Alt+C abre/esconde a Corrida · Alt+K pausa/retoma o bot · Alt+P pára a corrida.
// Consola: pararTudo() remove tudo (bot e corrida).
// Enquanto a corrida está ativa, o resto do bot fica em pausa (para não mexer em menus a meio da condução).
// A cena 3D (para ATM, Voar e Corrida) é lida uma vez e partilhada pelas duas partes. Precisa da aba visível ~1,5 s.
// O botão ✕ do painel e o botão Início do telefone voltam ao ecrã inicial do telefone.

(() => {
  // ---------- limpa versões anteriores ----------
  try { window.pararTudo?.(); } catch {}
  try { window.kiandaBot?.destroy(); } catch {}
  try { window.__passeioOff?.(); } catch {}          // versão antiga do script da Corrida
  if (window.autoAudiencia) clearInterval(window.autoAudiencia);
  ['ocultarTribunal', 'painelAuto', 'kiandaPainelHost', 'kiandaBarBtn', 'kiandaPhoneApp', 'kiandaPhoneAppCorrida',
   'kiandaPhoneScr', 'kiandaPhoneCss', 'kiandaTerm'].forEach(id => document.getElementById(id)?.remove());

  // ================= CONFIG =================
  // --- Vitais (limite editável no painel, em Loja) ---
  const ENERGIA = { item: 'Gasosa gelada',             barra: 'gas',    limite: 50 };
  const COMIDA  = { item: 'Banana assada com ginguba', barra: 'comida', limite: 50 };
  const REGRAS = [ENERGIA, COMIDA];

  // --- Banga (dançar) --- limite editável no painel, em Estado
  const BANGA = { barra: 'banga', limite: 50 };
  const BANGA_MS = 1000;
  const DANCAR_CADA_MS = 4000;

  // --- Mover (ATM + Voar) ---
  const ATM = { x: 55, z: 27 };
  const RAIO_MARGINAL = 60;
  const MEU_NOME = 'avatar:Pezy Nunes ᴾᴺᴱ';          // o teu avatar (a Corrida também usa este nome por defeito)
  const VOO = { vel: 8, max: 60 };

  // --- Transferências ---
  const KAMBA = "33d6487d-6e8a-4fd2-969a-45ad72147cea"; // Pezy Nunes (fixo)
  const destino = { id: KAMBA, nome: 'Pezy Nunes', modo: 'tudo', valor: 0 };
  const RESERVA_KZ = 0;
  const MIN_TRANSFERIR_KZ = 1000;
  const TRANSFER_CADA_MS = 60 * 1000;
  const FECHAR_TELEFONE = true;
  const DELAY = 350;
  const TIMEOUT = 5000;

  // --- Trabalho ---
  const VITAIS_MS = 500;
  const LOOP_MS = 500;
  const MENUS_MS = 1500;
  const ESPERA_COMPRA_MS = 1500;
  const CLIQUE_MIN_MS = 300;
  const EMPREGOS_MS = 10 * 1000;
  const ESPERA_QUADRADO_MS = 12000;
  const CHECK_QUADRADO_MS = 200;
  const LEVAR_MIN_MS = 2000;
  const AVISO_MS = 30000;
  const BARRAS_MS = 1000;

  // --- Barra de dinheiro ---
  const DINHEIRO_MS = 2000;
  const EFEITO_DINHEIRO = true;

  // --- Tribunal ---
  const INTERVALO_TRIB = 500;
  const PAUSA_APOS_CLIQUE = 1500;
  const TENTATIVAS = 3;
  const ESPERA_CONFIRMAR = 3000;

  // ================= ESTADO (tudo desligado) =================
  let alive = true;
  let pausa = false;
  let transferindo = false;
  let dandoPrenda = false;
  let movendo = false;
  let correndo = false;     // a Corrida está a conduzir (ou a calibrar): o resto fica em pausa
  const estado = {
    trabalho: false, empregos: false, candidatar: false, vitais: false, banga: false,
    tribunal: false, esconder: false, transferir: false,
  };
  let voto = 'aud-culpado';
  const pode = (k) => alive && !pausa && !transferindo && !dandoPrenda && !movendo && !correndo && (k ? estado[k] : true);

  // ================= UTIL =================
  let setStatus = () => {};
  const log = (...a) => { console.log(...a); setStatus(a.join(' ')); };
  const warn = (...a) => { console.warn(...a); setStatus('⚠ ' + a.join(' ')); };

  const sleep = (ms) => new Promise(r => setTimeout(r, ms));
  const clicar = (el) => el.click();
  const num = s => parseInt(String(s).replace(/[^\d]/g, ""), 10) || 0;
  const visible = el => !!el && el.offsetParent !== null;
  const q = s => { const e = document.querySelector(s); return visible(e) ? e : null; };
  const norm = (t) => String(t || '').normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().trim();

  const pronto = (b) =>
    !!b && !b.disabled &&
    !b.classList.contains('disabled') &&
    !b.querySelector('.m-xa-cd')?.textContent.trim();

  const ultimoAviso = {};
  const avisar = (chave, msg) => {
    if (Date.now() - (ultimoAviso[chave] || 0) < AVISO_MS) return;
    ultimoAviso[chave] = Date.now();
    warn(msg);
  };

  const acharAba = (texto) =>
    [...document.querySelectorAll('button.m-tab')]
      .find(t => t.textContent.replace(/\s+/g, ' ').includes(texto));

  const byText = txt =>
    [...document.querySelectorAll("button")].find(
      b => visible(b) && b.textContent.trim().toLowerCase().includes(txt.toLowerCase())
    );

  // ================= CENA 3D (partilhada: Mover e Corrida) =================
  // Só pode haver UMA captura de cada vez (ela troca o Array.prototype.sort por instantes).
  let cena = null, capturaEmCurso = null;
  function capturarCena() {
    if (capturaEmCurso) return capturaEmCurso;
    return capturaEmCurso = new Promise((res) => {
      const orig = Array.prototype.sort; let raiz = null;
      Array.prototype.sort = function (...a) {
        try { const it = this[0]; if (it && it.object && it.object.isObject3D) { let r = it.object; while (r.parent) r = r.parent; raiz = r; } } catch {}
        return orig.apply(this, a);
      };
      setTimeout(() => { Array.prototype.sort = orig; capturaEmCurso = null; if (raiz) cena = raiz; res(!!raiz); }, 1500);
    });
  }
  const avatares = () => { const l = []; if (cena) cena.traverse(o => { if (o.name && o.name.startsWith('avatar:')) l.push(o); }); return l; };
  const nomeAv = (o) => o.name.replace(/^avatar:/, '');
  const mundoXZ = (o) => { const v = o.position.clone(); o.getWorldPosition(v); return { x: v.x, z: v.z }; };

  // ================= ESCONDER JANELAS (opcional) =================
  const estiloOcultar = document.createElement("style");
  estiloOcultar.id = "ocultarTribunal";
  estiloOcultar.textContent = `
    .m-trib-back, .m-trib-card, .m-modal-back, .m-modal {
      opacity: 0 !important; pointer-events: none !important; background: transparent !important;
      backdrop-filter: none !important; -webkit-backdrop-filter: none !important;
      filter: none !important; box-shadow: none !important;
    }
  `;
  const sincronizarEsconder = () => {
    const deve = alive && !pausa && estado.esconder;
    if (deve && !estiloOcultar.isConnected) document.head.appendChild(estiloOcultar);
    if (!deve && estiloOcultar.isConnected) estiloOcultar.remove();
  };

  // ================= MENUS (Estado / Loja / Trabalho) =================
  const MENUS = [
    { nome: 'Estado',   visivel: () => !!document.querySelector('.m-vit-row') },
    { nome: 'Loja',     visivel: () => !!document.querySelector('.m-hb[data-tip="Loja"].on, .m-food') },
    { nome: 'Trabalho', visivel: () => !!document.querySelector('.m-wk-row') },
  ];
  const botaoMenu = (nome) => document.querySelector(`button.m-hb[data-tip="${nome}"]`);

  let abrindoMenus = false;
  const garantirMenus = async (nomes = MENUS.map(m => m.nome)) => {
    if (abrindoMenus) return;
    abrindoMenus = true;
    try {
      for (const m of MENUS) {
        if (!nomes.includes(m.nome)) continue;
        const btn = botaoMenu(m.nome);
        if (m.visivel() || btn?.classList.contains('on')) continue;
        if (!btn) { avisar('menu-' + m.nome, `[menus] Botão "${m.nome}" não encontrado.`); continue; }
        clicar(btn);
        log(`[menus] Abri "${m.nome}"`);
        await sleep(600);
      }
      if (nomes.includes('Loja') && !document.querySelector('.m-food')) {
        const aba = acharAba('Comes');
        if (aba && !aba.classList.contains('on')) {
          clicar(aba);
          log('[menus] Abri a aba "Comes & Bebes"');
          await sleep(400);
        } else if (!aba) {
          avisar('aba-comes', '[menus] Aba "Comes & Bebes" não encontrada (a Loja abriu?).');
        }
      }
    } finally {
      abrindoMenus = false;
    }
  };

  // ================= VITAIS =================
  const ultimaCompra = {};
  const lerBarra = (k) => {
    const el = document.querySelector(`.m-vit-row[data-k="${k}"] [role="meter"]`);
    return el ? Number(el.getAttribute('aria-valuenow')) : null;
  };
  const acharItem = (nome) =>
    [...document.querySelectorAll('.m-food')].find(
      el => el.querySelector(':scope > b')?.textContent.trim() === nome
    );

  const cicloVitais = () => {
    for (const { item, barra, limite } of REGRAS) {
      const valor = lerBarra(barra);
      if (valor === null) { avisar('barra-' + barra, `[vitais] Barra "${barra}" não encontrada (menu Estado).`); continue; }
      if (valor >= limite) continue;
      if (Date.now() - (ultimaCompra[item] || 0) < ESPERA_COMPRA_MS) continue;
      const btn = acharItem(item)?.querySelector('button.go');
      if (!btn) { avisar('item-' + item, `[vitais] "${item}" não encontrado (Loja > Comes & Bebes).`); continue; }
      if (btn.disabled) { avisar('dis-' + item, `[vitais] "${item}" desativado (sem dinheiro?).`); continue; }
      clicar(btn);
      ultimaCompra[item] = Date.now();
      log(`[vitais] Comprei "${item}" (${barra} estava em ${valor})`);
    }
  };

  // ================= BANGA (Ações -> dança) =================
  const DANCA = 'Semba';
  const danca = () =>
    [...document.querySelectorAll('button.m-pop-i')].find(b =>
      b.getClientRects().length > 0 && norm(b.querySelector('b')?.textContent) === norm(DANCA));

  let dancando = false, ultimaDanca = 0;
  const cicloBanga = async () => {
    if (dancando) return;
    const valor = lerBarra(BANGA.barra);
    if (valor === null) { avisar('barra-banga', '[banga] Barra "Banga" não encontrada (menu Estado).'); return; }
    if (valor >= BANGA.limite) return;
    if (Date.now() - ultimaDanca < DANCAR_CADA_MS) return;
    dancando = true;
    try {
      let item = danca();
      let mais = null;
      if (!item) {
        mais = [...document.querySelectorAll('button.m-ab.m-ab-more')].find(b => b.getClientRects().length > 0);
        if (!mais) { avisar('acoes', '[banga] Botão "Ações" não encontrado.'); return; }
        if (mais.disabled) { log('[banga] Ações indisponível (a dançar?)'); return; }
        clicar(mais);
        await sleep(450);
        item = danca();
      }
      ultimaDanca = Date.now();
      if (!item) {
        const nomes = [...document.querySelectorAll('button.m-pop-i b')].map(x => x.textContent.trim()).join(', ');
        avisar('danca', `[banga] "${DANCA}" não está no menu Ações. Opções: ${nomes || 'nenhuma'}`);
        if (mais && document.querySelector('button.m-pop-i')) clicar(mais);
        return;
      }
      clicar(item);
      log(`[banga] ${DANCA}! (banga estava em ${valor})`);
    } finally {
      dancando = false;
    }
  };

  // ================= SELETORES DO TURNO =================
  const SEL_TURNO  = 'button.m-xa[data-xa="shop:shift"]';
  const SEL_TAREFA = 'button.m-xa[data-xa^="work:"]';
  const SEL_LEVAR  = 'button.m-xa[data-xa="work:levar"]';
  const SEL_BOTAO  = `${SEL_TURNO}, ${SEL_TAREFA}`;

  const modalTurno = () =>
    [...document.querySelectorAll('.m-modal')].find(m => /Turno feito/i.test(m.textContent));
  const estaTrabalhando = () =>
    [...document.querySelectorAll(SEL_BOTAO)].some(visible) || !!modalTurno();

  let ultimoLevar = 0;
  const clicarLevar = () => {
    const b = document.querySelector(SEL_LEVAR);
    if (!pronto(b) || Date.now() - ultimoLevar < LEVAR_MIN_MS) return false;
    clicar(b);
    ultimoLevar = Date.now();
    log(`[trabalho] ${b.title || 'Leva-me ao posto'}`);
    return true;
  };

  // ================= EMPREGOS =================
  let tentando = false;

  const tentarEmpregos = async () => {
    if (tentando) return;
    if (estaTrabalhando()) {
      avisar('emp-ocupado', '[empregos] Já estás num turno (ou há botão de turno visível). Não procuro outro.');
      return;
    }
    tentando = true;
    try {
      for (let t = 0; t < 3 && !document.querySelector('.m-wk-row'); t++) {
        while (abrindoMenus) await sleep(100);
        await garantirMenus(['Trabalho']);
        const fimEsp = Date.now() + 2000;
        while (!document.querySelector('.m-wk-row') && Date.now() < fimEsp) await sleep(100);
      }

      const aba = acharAba('O meu trabalho') || acharAba('meu trabalho');
      if (aba && !aba.classList.contains('on')) { clicar(aba); await sleep(400); }

      const total = document.querySelectorAll('.m-wk-row').length;
      if (!total) { avisar('janela', '[empregos] Não vejo nenhuma linha de emprego (.m-wk-row). A janela "O meu trabalho" abriu?'); return; }
      log(`[empregos] ${total} empregos encontrados`);

      const nomeRow = (r) => r.querySelector('.m-wk-tx > b')?.textContent.trim() || '';
      const infoPag = (r) => {
        const t = r.textContent.replace(/\s+/g, ' ');
        const dia = t.match(/hoje\s*([\d\s.,]*\d)\s*Kz\s*de\s*([\d\s.,]*\d)\s*Kz/i);
        if (dia) { const y = num(dia[1]), z = num(dia[2]); return { tipo: 0, cap: z, resta: Math.max(0, z - y) }; }
        const pt = t.match(/([\d\s.,]*\d)\s*Kz\s*por turno/i);
        if (pt) return { tipo: 1, cap: num(pt[1]), resta: 1 };
        return { tipo: 2, cap: 0, resta: 1 };
      };
      const ordem = [...document.querySelectorAll('.m-wk-row')]
        .filter(r => !/por tarefa/i.test(r.textContent.replace(/\s+/g, ' ')))   // nada de empregos de rua (500 Kz por tarefa)
        .map((r) => ({ i: [...document.querySelectorAll('.m-wk-row')].indexOf(r), nomeReal: nomeRow(r), ...infoPag(r) }))
        .sort((a, b) => a.tipo - b.tipo
          || (b.resta > 0) - (a.resta > 0)
          || b.cap - a.cap
          || b.resta - a.resta
          || a.i - b.i);
      const fmt = (o) => `${o.nomeReal || '#' + (o.i + 1)} (${o.tipo === 1 ? o.cap + ' Kz/turno' : o.tipo === 0 ? (o.resta ? 'limite ' + o.cap + ', faltam ' + o.resta : 'limite de hoje atingido') : '?'})`;
      log('[empregos] Ordem: ' + ordem.map(fmt).join(' > '));

      for (const item of ordem) {
        if (!alive || !estado.empregos || estaTrabalhando()) return;
        const rows = [...document.querySelectorAll('.m-wk-row')];
        const row = (item.nomeReal && rows.find(r => nomeRow(r) === item.nomeReal)) || rows[item.i];
        if (!row) continue;

        const nome = item.nomeReal || ('#' + (item.i + 1));
        const btn = row.querySelector('button.go');
        if (!btn) { log(`[empregos] ${nome}: sem botão "go" (${row.textContent.replace(/\s+/g, ' ').trim().slice(0, 60)})`); continue; }
        if (btn.disabled) { log(`[empregos] ${nome}: botão desativado`); continue; }

        log(`[empregos] A tentar: ${nome} (${btn.textContent.trim()})`);
        clicar(btn);

        const fim = Date.now() + ESPERA_QUADRADO_MS;
        while (alive && estado.empregos && Date.now() < fim) {
          clicarLevar();
          if (estaTrabalhando()) break;
          await sleep(CHECK_QUADRADO_MS);
        }
        if (estaTrabalhando()) { log(`[empregos] Turno começou: ${nome}`); return; }
        log(`[empregos] ${nome}: não começou, próximo...`);
      }
      log('[empregos] Nenhum disponível. Tento de novo em 10 s.');
    } finally {
      tentando = false;
    }
  };

  // ================= CICLO DO TRABALHO =================
  let ultimoClique = 0;
  const cicloTrabalho = () => {
    const btnMais = modalTurno()?.querySelector('.m-modal-foot button.go');
    if (btnMais && !btnMais.disabled) {
      clicar(btnMais);
      log('[trabalho] Turno feito -> Mais um turno');
      return;
    }
    if (Date.now() - ultimoClique < CLIQUE_MIN_MS) return;
    const turno = document.querySelector(SEL_TURNO);
    if (pronto(turno)) {
      clicar(turno);
      ultimoClique = Date.now();
      log('[trabalho] Começar o turno');
      return;
    }
    if (clicarLevar()) { ultimoClique = Date.now(); return; }
    const tarefa = [...document.querySelectorAll(SEL_TAREFA)]
      .find(b => b.dataset.xa !== 'work:levar' && pronto(b));
    if (tarefa) {
      clicar(tarefa);
      ultimoClique = Date.now();
      log(`[trabalho] ${tarefa.title || 'Tarefa'}`);
    }
  };

  // ================= TRIBUNAL =================
  let trOcupado = false;
  const disponivel = (el) => !!el && !el.disabled && el.getAttribute("aria-disabled") !== "true";
  const trClicar = (el) => {
    el.click();
    trOcupado = true;
    setTimeout(() => (trOcupado = false), PAUSA_APOS_CLIQUE);
  };
  const contarVotou = () => {
    const card = document.querySelector(".m-trib-card");
    return card ? (card.textContent.match(/\(votou\)/g) || []).length : 0;
  };
  const getVoto = () => document.querySelector(`button[data-testid="${voto}"]`);
  const getIrTribunal = () => {
    const modal = [...document.querySelectorAll(".m-modal")]
      .find((m) => m.textContent.includes("Audiência no Tribunal"));
    if (!modal) return null;
    return [...modal.querySelectorAll("button")]
      .find((b) => b.textContent.trim() === "Ir ao Tribunal") || null;
  };
  const votado = (antes) => {
    const btn = getVoto();
    return !btn || btn.disabled || contarVotou() > antes;
  };
  const fecharTrib = () => {
    const x = document.querySelector(".m-trib-x") || document.querySelector(".m-trib-ft .m-trib-btn.go");
    if (x) x.click();
  };
  const votarEFechar = (tentativa = 1) => {
    const btn = getVoto();
    if (!disponivel(btn)) { trOcupado = false; return; }
    const antes = contarVotou();
    btn.click();
    trOcupado = true;
    log(`[tribunal] Votei (${voto === 'aud-culpado' ? 'culpado' : 'inocente'})`);
    const inicio = Date.now();
    const checar = setInterval(() => {
      if (!alive || pausa || !estado.tribunal) { clearInterval(checar); trOcupado = false; return; }
      if (votado(antes)) {
        clearInterval(checar);
        fecharTrib();
        setTimeout(() => (trOcupado = false), PAUSA_APOS_CLIQUE);
      } else if (Date.now() - inicio > ESPERA_CONFIRMAR) {
        clearInterval(checar);
        if (tentativa < TENTATIVAS) votarEFechar(tentativa + 1);
        else { warn("[tribunal] Voto não confirmado após " + TENTATIVAS + " tentativas."); trOcupado = false; }
      }
    }, 200);
  };
  const cicloTribunal = () => {
    if (trOcupado) return;
    if (disponivel(getVoto())) return votarEFechar();
    if (document.querySelector(".m-trib-ok")) {
      fecharTrib();
      trOcupado = true;
      setTimeout(() => (trOcupado = false), PAUSA_APOS_CLIQUE);
      return;
    }
    const ir = getIrTribunal();
    if (disponivel(ir)) return trClicar(ir);
    const juri = document.querySelector('button[data-xa="aud:juri"]');
    if (disponivel(juri)) return trClicar(juri);
    const ver = document.querySelector('button[data-xa="aud:ver"]');
    if (disponivel(ver)) return trClicar(ver);
  };

  // ================= TRANSFERÊNCIAS =================
  let restanteKz = 0;
  const fixo = () => destino.modo === 'valor';
  let lendoKambas = false;
  let noTelefone = false;                                    // painel do bot aberto dentro do telefone
  let reabrirBot = false;
  const transfOk = () => alive && !pausa && (estado.transferir || lendoKambas);
  const transfRun = () => transfOk() && estado.transferir;

  async function waitFor(fn, label) {
    const t0 = Date.now();
    while (Date.now() - t0 < TIMEOUT) {
      if (!transfOk()) throw new Error("parado");
      const el = fn();
      if (el) return el;
      await sleep(50);
    }
    throw new Error("Não encontrei: " + label);
  }
  async function cliqueEsperar(fn, label) {
    const el = await waitFor(fn, label);
    el.click();
    await sleep(DELAY);
  }
  function setInput(input, value) {
    const setter = Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, "value").set;
    input.focus();
    setter.call(input, String(value));
    input.dispatchEvent(new Event("input", { bubbles: true }));
    input.dispatchEvent(new Event("change", { bubbles: true }));
  }
  const pillBalance = () => {
    const el = document.querySelector(".m-bankpill b");
    return el ? num(el.textContent) : null;
  };

  async function irParaListaTransferir() {
    if (noTelefone) { reabrirBot = true; desmontar(); await sleep(DELAY); }
    if (q('.m-ph-ks .m-ph-k')) return;
    if (!q('.m-kd-act[data-act="transferir"]')) {
      if (!q('.m-ph-app[data-app="banco"]') && !q(".m-ph-scr")) {
        await cliqueEsperar(() => document.querySelector('.m-hb[data-tip="Telefone (B)"]'), "Telefone (B)");
      }
      if (!q('.m-kd-act[data-act="transferir"]')) {
        await cliqueEsperar(() => q('.m-ph-app[data-app="banco"]'), "Kianda");
      }
    }
    await cliqueEsperar(() => q('.m-kd-act[data-act="transferir"]'), "Transferir (menu)");
    await waitFor(() => q('.m-ph-ks .m-ph-k'), "lista dos teus kambas");
  }

  async function cicloTransferencia() {
    await irParaListaTransferir();
    await cliqueEsperar(() => document.querySelector(`.m-ph-k[data-kamba="${destino.id}"]`),
      "Contacto " + destino.nome + (destino.id === KAMBA ? " (não está nos kambas desta conta?)" : ""));

    const input = await waitFor(() => q('input[data-testid="phone-amount"]'), "input do valor");
    await sleep(DELAY);

    const info = document.querySelector(".m-ph-dim")?.innerText || "";
    const balance = num((info.match(/Saldo:\s*([\d\s\u00a0.,]+)Kz/i) || [])[1]);
    const limit = num((info.match(/at[eé]\s*([\d\s\u00a0.,]+)Kz/i) || [])[1]) || Infinity;
    const target = fixo() ? Math.min(restanteKz, balance, limit) : Math.min(balance - RESERVA_KZ, limit);
    if (target <= 0) throw new Error("Nada para transferir (saldo 0, abaixo da reserva ou ilegível)");

    const opts = [...document.querySelectorAll(".m-ph-qs button")]
      .filter(b => !b.disabled)
      .map(b => ({ b, v: num(b.textContent) }));
    const exact = opts.find(o => o.v === target);
    if (exact) exact.b.click(); else setInput(input, target);
    log("[transferir] Valor:", target, exact ? "(botão)" : "(input)");
    await sleep(DELAY);

    await cliqueEsperar(() => byText("continuar"), "Continuar");
    await cliqueEsperar(() => q('[data-testid="phone-confirm"]'), "Transferir (confirmar)");
    await cliqueEsperar(() => byText("voltar ao kianda"), "Voltar ao Kianda");
    return target;
  }

  async function fecharTelefone(forcar = false) {
    if (!FECHAR_TELEFONE && !forcar) return;
    const b = document.querySelector('.m-hb[data-tip="Telefone (B)"]');
    if (b && b.classList.contains('on')) { b.click(); await sleep(DELAY); }
  }

  async function lerKambasTelefone() {
    transferindo = true; lendoKambas = true;
    try {
      await irParaListaTransferir();
      await sleep(300);
      const lista = [...document.querySelectorAll('.m-ph-k[data-kamba]')].map(el => ({
        id: el.dataset.kamba,
        nome: limpo(el.querySelector('.m-ph-ktx b')?.textContent),
        sub: limpo(el.querySelector('.m-ph-ktx small')?.textContent),
      }));
      q('.m-ph-back')?.click();
      await sleep(DELAY);
      return lista;
    } finally {
      try { await fecharTelefone(true); } catch {}
      lendoKambas = false; transferindo = false;
      if (reabrirBot) { reabrirBot = false; abrirTelefoneBot(); }
    }
  }

  async function mainTransferencias() {
    let fails = 0, proxima = 0;
    while (alive) {
      await sleep(1000);
      if (!transfRun()) continue;
      if (fixo() && !(restanteKz > 0)) continue;
      if (Date.now() < proxima) continue;
      if (tentando || abrindoMenus || trOcupado || dandoPrenda || transferindo || correndo) continue;

      const pill = pillBalance();
      if (pill === null || (fixo() ? pill < restanteKz : pill - RESERVA_KZ < MIN_TRANSFERIR_KZ)) continue;

      transferindo = true;
      try {
        while (transfRun()) {
          const antes = pillBalance();
          if (antes === null || (fixo() ? antes < restanteKz : antes - RESERVA_KZ < MIN_TRANSFERIR_KZ)) break;
          const enviado = await cicloTransferencia();

          const t0 = Date.now();
          let agora = pillBalance();
          while (agora === antes && Date.now() - t0 < TIMEOUT && transfRun()) {
            await sleep(100);
            agora = pillBalance();
          }
          if (agora === antes) throw new Error("o saldo não mudou");
          fails = 0;
          log("[transferir] Saldo:", antes, "->", agora);
          if (fixo()) {
            restanteKz -= enviado;
            if (restanteKz <= 0) {
              estado.transferir = false;
              refrescar();
              log("[transferir] Concluído: " + destino.nome + " recebeu o valor escolhido.");
              break;
            }
          }
        }
        proxima = Date.now() + TRANSFER_CADA_MS;
      } catch (e) {
        if (e.message !== "parado") {
          fails++;
          warn("[transferir] falhou: " + e.message + " (tentativa " + fails + ")");
          byText("voltar ao kianda")?.click();
          proxima = Date.now() + Math.min(1500 * fails, 15000);
        }
      } finally {
        try { await fecharTelefone(); } catch {}
        transferindo = false;
        if (reabrirBot) { reabrirBot = false; abrirTelefoneBot(); }
      }
    }
  }

  // ================= PRENDAS (Kambas -> Dar prenda) =================
  const vis2 = (el) => !!el && el.getClientRects().length > 0;
  const limpo = (t) => String(t || '').replace(/\s+/g, ' ').trim();
  const nomeDe = (el) => limpo(el.querySelector('.m-sd-ring-nm, .m-sd-conv-tx > b, b, strong')?.textContent);
  const temLista = () => !!document.querySelector('.m-sd-ringi, .m-sd-conv');
  const itensTodos = () => [...document.querySelectorAll('.m-sd-all button:not(.m-sd-allh):not(.m-sd-giftbtn)')];

  let prendaAbort = false;

  const esperar = async (fn, ms, label) => {
    const t0 = Date.now();
    while (Date.now() - t0 < ms) {
      if (!alive || pausa || prendaAbort) throw new Error('parado');
      const v = fn();
      if (v) return v;
      await sleep(80);
    }
    throw new Error('Não encontrei: ' + label);
  };

  const menuKambas = () =>
    [...document.querySelectorAll('button.m-hb[data-tip]')]
      .find(b => /kamba|amigo|social|conversa|mensag|chat/.test(norm(b.dataset.tip)));

  async function abrirKambas() {
    if (temLista() || document.querySelector('.m-sd-search')) return;
    const b = menuKambas();
    if (!b) throw new Error('Não encontrei o botão do menu Kambas. Abre-o à mão e tenta outra vez.');
    if (!b.classList.contains('on')) { clicar(b); log('[prenda] Abri o menu Kambas'); }
    await esperar(() => temLista() || document.querySelector('.m-sd-search'), 4000, 'lista de kambas');
    await sleep(300);
  }

  async function expandirTodos() {
    const h = document.querySelector('.m-sd-allh');
    if (!h || itensTodos().length) return;
    clicar(h);
    await sleep(700);
    if (!itensTodos().length) avisar('todos', '[prenda] Não consegui abrir "Todos os kambas": só aparecem os online e as conversas.');
  }

  function lerKambas() {
    const mapa = new Map();
    const add = (nome, online) => {
      if (!nome) return;
      const antigo = mapa.get(nome);
      if (antigo) { antigo.online = antigo.online || online; return; }
      mapa.set(nome, { nome, online });
    };
    document.querySelectorAll('.m-sd-ringi').forEach(el => add(nomeDe(el), true));
    document.querySelectorAll('.m-sd-conv').forEach(el => {
      if (el.querySelector('.m-sd-team')) return;
      add(nomeDe(el), !!el.querySelector('.m-sd-dot'));
    });
    itensTodos().forEach(el => add(nomeDe(el), !!el.querySelector('.m-sd-dot')));
    return [...mapa.values()];
  }

  const acharKamba = (nome) =>
    [...document.querySelectorAll('.m-sd-ringi, .m-sd-conv, .m-sd-all button:not(.m-sd-allh):not(.m-sd-giftbtn)')]
      .find(el => !el.querySelector('.m-sd-team') && nomeDe(el) === nome);

  async function voltarLista() {
    if (temLista()) return;
    const v = [...document.querySelectorAll('button')].filter(vis2).find(b =>
      /voltar|back/.test(norm((b.title || '') + ' ' + (b.getAttribute('aria-label') || ''))) || /^[‹←]$/.test(b.textContent.trim()));
    if (v) clicar(v);
    try { await esperar(temLista, 2000, 'lista de kambas'); }
    catch { throw new Error('Não consegui voltar à lista de kambas'); }
  }

  const haveGift = () => num(document.querySelector('.m-sd-gift-have .m-price b')?.textContent);

  async function darPrenda(nome, i, n, modo, valor, nota) {
    await abrirKambas();
    let el = acharKamba(nome);
    if (!el) { await expandirTodos(); el = acharKamba(nome); }
    if (!el) throw new Error('não encontrei "' + nome + '" na lista');

    let gb = el.querySelector('.m-sd-giftbtn');
    if (gb) { clicar(gb); }
    else {
      clicar(el);
      gb = await esperar(() => {
        const bs = [...document.querySelectorAll('button.m-sd-giftbtn')].filter(vis2);
        return bs.find(b => norm(b.title).includes(norm(nome)))
          || (bs.length && bs.every(b => !/prenda a/.test(norm(b.title))) ? bs[0] : null);
      }, 4000, 'botão de prenda de ' + nome);
      await sleep(250);
      clicar(gb);
    }

    const painel = await esperar(() => document.querySelector('.m-sd-gift-in'), 4000, 'menu da prenda');
    await sleep(300);

    const aba = painel.querySelector('.m-sd-gift-tabs button');
    if (aba && !aba.classList.contains('on')) { clicar(aba); await sleep(250); }

    const tenho = haveGift();
    if (tenho < 1) { const e = new Error('sem kumbu na carteira'); e.fatal = true; throw e; }

    const input = painel.querySelector('.m-sd-gift-amt input');
    if (!input) throw new Error('campo do valor não encontrado');
    const maxIn = Number(input.max) || Infinity;

    let quanto;
    if (modo === 'tudo') quanto = tenho;
    else {
      if (tenho < valor) { const e = new Error(`só tens ${tenho} Kz (querias dar ${valor})`); e.fatal = true; throw e; }
      quanto = valor;
    }
    quanto = Math.min(quanto, tenho, maxIn);
    if (quanto < 1) throw new Error('valor a dar é 0');

    setInput(input, quanto);
    await sleep(200);
    if (nota) { const nt = painel.querySelector('.m-sd-gift-note'); if (nt) setInput(nt, nota); await sleep(150); }

    const go = await esperar(() => { const g = painel.querySelector('.m-sd-gift-go'); return g && !g.disabled ? g : null; }, 3000, 'botão de enviar (ativo)');
    clicar(go);
    log(`[prenda] A dar ${quanto} Kz a ${nome}…`);

    const modal = await esperar(() =>
      [...document.querySelectorAll('.m-modal')].find(m => /prenda n[aã]o se desfaz/i.test(limpo(m.textContent))),
      4000, 'confirmação da prenda');
    const tx = limpo(modal.querySelector('.m-modal-tx')?.textContent || modal.textContent);
    const mq = tx.match(/Dar\s+([\d\s.,]+?)\s*Kz\s+a\s+(.+?)\?/i);
    const voltarBtn = [...modal.querySelectorAll('.m-modal-foot button')].find(b => !b.classList.contains('go'));
    const recusar = (motivo) => { if (voltarBtn) clicar(voltarBtn); throw new Error(motivo); };
    if (mq && num(mq[1]) !== quanto) recusar(`o jogo pede confirmar ${num(mq[1])} Kz (esperava ${quanto})`);
    if (!norm(tx).includes(norm(nome))) recusar('a confirmação não é para "' + nome + '"');
    const confirmar = modal.querySelector('.m-modal-foot button.go');
    if (!confirmar) throw new Error('botão "Dar a prenda" não encontrado');
    clicar(confirmar);

    const t0 = Date.now();
    for (;;) {
      if (!alive || pausa || prendaAbort) throw new Error('parado');
      const erro = limpo(document.querySelector('.m-sd-gift-err')?.textContent);
      if (erro) throw new Error(erro);
      if (!document.querySelector('.m-sd-gift-in') || haveGift() < tenho) break;
      if (Date.now() - t0 > 5000) throw new Error('não consegui confirmar o envio');
      await sleep(100);
    }
    log(`[prenda] ✔ ${quanto} Kz → ${nome}`);
    await sleep(500);
    await voltarLista();
    return quanto;
  }

  async function executarPrendas(nomes, modo, valor, nota, fim, extra = {}) {
    dandoPrenda = true; prendaAbort = false;
    let ok = 0;
    try {
      for (let i = 0; i < nomes.length; i++) {
        if (prendaAbort || !alive || pausa) break;
        try {
          if (modo === 'partes') {
            let falta = extra.total, voltas = 0;
            while (falta > 0 && voltas < 1000) {
              if (prendaAbort || !alive || pausa) throw new Error('parado');
              const parte = Math.min(extra.porVez, falta);
              const enviado = await darPrenda(nomes[i], i, nomes.length, 'valor', parte, nota);
              falta -= enviado; voltas++; ok++;
              log(`[prenda] ${nomes[i]}: faltam ${Math.max(0, falta)} Kz`);
              await sleep(500);
            }
          } else {
            await darPrenda(nomes[i], i, nomes.length, modo, valor, nota); ok++;
          }
        }
        catch (e) {
          if (e.message === 'parado') break;
          warn(`[prenda] ${nomes[i]}: ${e.message}`);
          if (e.fatal) break;
          try { await voltarLista(); } catch {}
        }
        await sleep(500);
      }
    } finally {
      dandoPrenda = false;
      log(modo === 'partes' ? `[prenda] Fim: ${ok} prendas enviadas.` : `[prenda] Fim: ${ok}/${nomes.length} prendas dadas.`);
      fim?.();
    }
  }

  // ================= CANDIDATURAS (Trabalho > Ver > Ir até lá > Ver > Candidatar-me) =================
  // Só se candidata a empregos de carreira SEM requisitos: salta os bloqueados (.lock / "Precisa de…"),
  // os que pedem exame, os que já tens (✓) e os de rua ("por tarefa", que começam na hora sem candidatura).
  const tN = (t) => norm(String(t || '').replace(/[\u2060\u00a0\u200b]/g, ' ')).replace(/\s+/g, ' ').trim();
  const modalBtn = (re) => {
    for (const m of document.querySelectorAll('.m-modal')) {
      if (!vis2(m)) continue;
      const b = [...m.querySelectorAll('.m-modal-foot button')].find(x => re.test(tN(x.textContent)));
      if (b) return b;
    }
    return null;
  };
  const modalAberto = () => [...document.querySelectorAll('.m-modal')].find(vis2) || null;
  const linhasVagas = () => [...document.querySelectorAll('.m-wk-row')]
    .filter(r => [...r.querySelectorAll('button')].some(b => tN(b.textContent) === 'ver'));
  const nomeVaga = (r) => limpo(r.querySelector('.m-wk-tx > b')?.textContent);
  const elegivel = (r) => {
    const t = tN(r.textContent);
    return !r.classList.contains('lock') && !r.querySelector('.m-wk-need')
      && !/✓/.test(r.textContent) && !/exame/.test(t) && !/por tarefa/.test(t);
  };
  const candOk = () => alive && !pausa && !correndo && estado.candidatar;
  let candidatando = false;

  async function abrirListaVagas() {
    while (abrindoMenus) await sleep(100);
    await garantirMenus(['Trabalho']);
    const fim = Date.now() + 2500;
    while (!document.querySelector('.m-wk-row') && Date.now() < fim) await sleep(100);
    if (linhasVagas().length) return true;
    for (const aba of [...document.querySelectorAll('button.m-tab')]) {     // a lista de vagas está noutro separador
      if (/meu trabalho/.test(tN(aba.textContent)) || aba.classList.contains('on')) continue;
      clicar(aba); await sleep(500);
      if (linhasVagas().length) return true;
    }
    return linhasVagas().length > 0;
  }

  async function fecharModal() {
    const m = modalAberto(); if (!m) return;
    const bs = [...m.querySelectorAll('.m-modal-foot button')];
    const b = bs.find(x => !x.classList.contains('go')) || bs[0];           // nunca carrega no botão principal de um modal desconhecido
    if (b) { clicar(b); await sleep(400); }
  }

  async function candidatarUma(nome) {
    const t0 = Date.now();
    let foiAte = false, longe = 0, ultVer = 0;
    while (Date.now() - t0 < 90000) {
      if (!candOk()) throw new Error('parado');

      const cand = modalBtn(/candidatar/);
      if (cand) {                                                           // 2.º "Ver": menu com "Candidatar-me"
        clicar(cand);
        log(`[candidatar] Candidatei-me: ${nome}`);
        await sleep(1000);
        const r = modalAberto();
        if (r) { log('[candidatar] Resposta: ' + limpo(r.textContent).slice(0, 110)); await fecharModal(); }
        return;
      }
      const ir = modalBtn(/ir ate la/);
      if (ir) {                                                             // 1.º "Ver": menu com "Ir até lá"
        if (!foiAte || longe >= 3) {
          clicar(ir); foiAte = true; longe = 0;
          log(`[candidatar] A ir até ao local: ${nome}`);
          await sleep(4000);
        } else {                                                            // ainda a caminho: fecha e volta a tentar daqui a pouco
          longe++;
          const nao = modalBtn(/agora nao/); if (nao) clicar(nao);
          await sleep(3000);
        }
        continue;
      }
      const outro = modalAberto();
      if (outro) {                                                          // modal inesperado (exame, aviso…): não mexe, salta
        log(`[candidatar] ${nome}: ${limpo(outro.textContent).slice(0, 110)}`);
        await fecharModal();
        return;
      }

      if (Date.now() - ultVer < 1500) { await sleep(200); continue; }
      if (!(await abrirListaVagas())) { await sleep(500); continue; }
      const row = linhasVagas().find(r => nomeVaga(r) === nome);
      const ver = row && [...row.querySelectorAll('button')].find(b => tN(b.textContent) === 'ver');
      if (!ver) { log(`[candidatar] ${nome}: já não aparece na lista.`); return; }
      clicar(ver); ultVer = Date.now();
      await sleep(700);
    }
    throw new Error(`${nome}: demorou demasiado`);
  }

  async function iniciarCandidaturas() {
    if (candidatando) return;
    candidatando = true; movendo = true;                                    // o resto do bot fica em pausa enquanto anda
    const tentadas = new Set();
    try {
      for (;;) {
        if (!candOk()) break;
        if (!(await abrirListaVagas())) { warn('[candidatar] Não encontrei a lista de empregos (botões "Ver").'); break; }
        const alvo = linhasVagas().filter(elegivel).map(nomeVaga).find(n => n && !tentadas.has(n));
        if (!alvo) { log(`[candidatar] Sem mais vagas sem requisitos (${tentadas.size} tentadas).`); break; }
        tentadas.add(alvo);
        log(`[candidatar] A tratar de: ${alvo}`);
        try { await candidatarUma(alvo); }
        catch (e) { if (e.message === 'parado') break; warn('[candidatar] ' + e.message); try { await fecharModal(); } catch {} }
        await sleep(800);
      }
    } finally {
      candidatando = false; movendo = false;
      if (estado.candidatar) { estado.candidatar = false; refrescar(); }
    }
  }

  // ================= TIMERS (só agem se a opção estiver ligada) =================
  const timers = [
    setInterval(() => pode('vitais') && cicloVitais(), VITAIS_MS),
    setInterval(() => pode('trabalho') && cicloTrabalho(), LOOP_MS),
    setInterval(() => pode('banga') && cicloBanga(), BANGA_MS),
    setInterval(() => {
      if (!pode()) return;
      const precisa = [];
      if (estado.vitais) precisa.push('Estado', 'Loja');
      if (estado.banga && !precisa.includes('Estado')) precisa.push('Estado');
      if (estado.empregos && !estaTrabalhando()) precisa.push('Trabalho');
      if (precisa.length) garantirMenus(precisa);
    }, MENUS_MS),
    setInterval(() => pode('empregos') && tentarEmpregos(), EMPREGOS_MS),
    setInterval(() => pode('tribunal') && cicloTribunal(), INTERVALO_TRIB),
  ];
  mainTransferencias();

  // ================= PAINEL (visual e menus iguais aos do jogo) =================
  const svg = (inner) =>
    `<svg class="ico" viewBox="0 0 24 24" aria-hidden="true"><g fill="none" stroke="#111" stroke-width="1.6" stroke-linejoin="round" stroke-linecap="round">${inner}</g></svg>`;

  const ICON = {
    comida: svg(`<ellipse cx="12" cy="15" rx="9.4" ry="5.4" fill="#fff8ea"/><ellipse cx="12" cy="14.2" rx="5.6" ry="2.8" fill="#f07f22"/><path d="M5.2 3.2v5.2M3.6 3.2v3.6a1.6 1.6 0 0 0 3.2 0V3.2M5.2 8.4v1.4" stroke-width="1.4"/><path d="M19.4 3c-1.6 1-2 3-1.8 5.6h1.8V10" stroke-width="1.4"/>`),
    gas:    svg(`<path d="M13.8 2L5 13.4h6.2L9.6 22l9.4-12h-6.4z" fill="#ffcb00"/>`),
    banga:  svg(`<circle cx="12" cy="12" r="9.6" fill="#ffcb00"/><circle cx="8.6" cy="10" r="1.2" fill="#111" stroke="none"/><circle cx="15.4" cy="10" r="1.2" fill="#111" stroke="none"/><path d="M7.6 14c1.2 2 2.6 3 4.4 3s3.2-1 4.4-3" stroke-width="1.8"/>`),
    saude:  svg(`<path d="M12 21s-8.6-5.4-8.6-11.4A4.9 4.9 0 0 1 12 6.7a4.9 4.9 0 0 1 8.6 2.9C20.6 15.6 12 21 12 21z" fill="#cc092f"/><path d="M8.4 9.6c.4-1 1.2-1.6 2.2-1.6" stroke="#fff" stroke-width="1.4"/>`),
    banga_alerta: svg(`<path d="M12 21.2s-9-5.6-9-11.8A5 5 0 0 1 12 6.5a5 5 0 0 1 9 2.9c0 6.2-9 11.8-9 11.8z" fill="#cc092f"/><path d="M4.6 12.6h3.6l1.7-3 2.6 5.4 1.9-3.6h5" stroke="#fff" stroke-width="1.8"/>`),
    loja:   svg(`<path d="M5 8h14l-1.2 12H6.2z" fill="#ffcb00"/><path d="M9 8V6.5a3 3 0 0 1 6 0V8"/>`),
    trabalho: svg(`<rect x="3" y="8" width="18" height="12" rx="2" fill="#f07f22"/><path d="M9 8V6h6v2M3 13.5h18"/>`),
    telefone: svg(`<rect x="7" y="2.5" width="10" height="19" rx="2.5" fill="#fff"/><path d="M10 5.5h4"/><circle cx="12" cy="18.3" r=".9" fill="#111" stroke="none"/>`),
    tribunal: svg(`<path d="M12 3v17M7 20h10M5 7h14"/><path d="M5 7l-3 6a3 3 0 0 0 6 0z" fill="#ffcb00"/><path d="M19 7l-3 6a3 3 0 0 0 6 0z" fill="#ffcb00"/>`),
    ecra:   svg(`<path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z" fill="#fff"/><circle cx="12" cy="12" r="3" fill="#111"/>`),
    prenda: svg(`<path d="M4.2 11.2h15.6V21H4.2z" fill="#ffcb00"/><path d="M3 7.8h18v3.4H3z" fill="#ffe45c"/><path d="M10.4 7.8h3.2V21h-3.2z" fill="#cc092f"/><path d="M12 7.8C10.6 4.4 6.6 3.4 6.6 5.8c0 1.4 2.4 2 5.4 2zM12 7.8c1.4-3.4 5.4-4.4 5.4-2 0 1.4-2.4 2-5.4 2z" fill="#cc092f"/>`),
    kumbu:  svg(`<circle cx="12" cy="12" r="9.6" fill="#ffcb00"/><circle cx="12" cy="12" r="6.6" stroke="#c98f00" stroke-width="1.4"/>`),
    banco:  svg(`<rect x="1.8" y="4.6" width="20.4" height="14.8" rx="2.2" fill="#0b3d6e"/><rect x="4.4" y="8.4" width="4.6" height="3.6" rx=".8" fill="#ffcb00" stroke-width="1.1"/><path d="M4.4 15.6h4M10.6 15.6h4" stroke="#fff" stroke-width="1.5"/>`),
    bot:    svg(`<rect x="4" y="8" width="16" height="12" rx="3" fill="#fff"/><path d="M12 8V4"/><circle cx="12" cy="3.4" r="1.3" fill="#ffcb00"/><circle cx="9" cy="13.5" r="1.3" fill="#111" stroke="none"/><circle cx="15" cy="13.5" r="1.3" fill="#111" stroke="none"/>`),
    corrida: svg(`<path d="M5 21V3.5"/><path d="M5 4.5h14.5l-3 4.2 3 4.2H5z" fill="#fff"/><path d="M5 4.5h4.8v4.2H5zM14.6 4.5h3.2l-1.2 1.7-.3.4h-1.7zM9.8 8.7h4.8v4.2H9.8z" fill="#111" stroke="none"/>`),
  };
  ICON.nuvem = svg(`<path d="M7 18.5h10.2a4 4 0 0 0 .6-7.95A5.6 5.6 0 0 0 7.1 9.4 4.6 4.6 0 0 0 7 18.5z" fill="#bfe3ff"/><path d="M9 14.5h6" stroke="#fff" stroke-width="1.6"/>`);
  ICON.atm = svg(`<rect x="4" y="3" width="16" height="18" rx="2.5" fill="#fff"/><rect x="7" y="6" width="10" height="5" rx="1" fill="#2e9e4f"/><path d="M8 15h8M8 18h4"/>`);

  // Corpo da secção/app "Corrida" (a lógica está em iniciarCorrida, mais abaixo)
  const CORRIDA_HTML = `
    <div class="row"><span>Eu:</span><select id="coEu"></select><button class="btn s" id="coDet" style="flex:0 0 auto;padding:5px 8px">Detetar-me</button></div>
    <button class="btn s" id="coScan">1) 🗺 Escanear mapa</button>
    <canvas id="coMapa" width="250" height="190"></canvas>
    <div class="row"><button class="btn s" id="zMais">＋</button><button class="btn s" id="zMenos">－</button><button class="btn s" id="zSeg">⌖ Seguir-me</button></div>
    <div class="nota">Roda = zoom · arrastar = mover · duplo clique = seguir-me. Azul: eu · vermelho: outros · cinzento: obstáculo · azul-claro: água · laranja: pontos e rota.</div>
    <div class="csec">🏁 Percurso</div>
    <label class="op"><input type="checkbox" id="coMarcar"><span>2) Marcar pontos: clica no minimapa, por ordem</span></label>
    <label class="op"><input type="checkbox" id="coGravar"><span>…ou gravar: conduz o percurso e eu guardo os pontos</span></label>
    <div class="row"><button class="btn s" id="coUndo">↶ Desfazer</button><button class="btn s" id="coLimpar">Limpar</button></div>
    <button class="btn g" id="coGuardar">✔ Guardar pontos (parar de marcar)</button>
    <div class="row"><button class="btn s" id="coExp">💾 Exportar JSON</button><button class="btn s" id="coImp">📂 Importar JSON</button></div>
    <input type="file" id="coFile" accept=".json,application/json" style="display:none">
    <textarea id="coJson" placeholder="JSON aqui (para copiar/colar)"></textarea>
    <div class="nota" id="coInfo">0 pontos</div>
    <label class="op"><input type="checkbox" id="coCirc"><span>Circuito (volta ao 1.º ponto)</span></label>
    <label class="op"><input type="checkbox" id="coEvitar" checked><span>Evitar avatares (pontos vermelhos)</span></label>
    <label class="op"><input type="checkbox" id="coPancada" checked><span>Reagir a pancadas (marcha-atrás)</span></label>
    <div class="lim">Voltas <input type="number" id="coVoltas" min="1" max="20" value="1"> Margem <input type="number" id="coMargem" min="1" max="12" step="0.5" value="3"> u</div>
    <div class="lim">Vel. reta <input type="number" id="coVmax" min="5" max="300" value="30"> Vel. curva <input type="number" id="coVcur" min="3" max="150" value="12"> u/s</div>
    <button class="btn s" id="coCal">3) Calibrar volante</button>
    <button class="btn g" id="coGo">4) ▶ Iniciar corrida</button>
    <div class="nota">Para calibrar, pára o carro em espaço aberto: ele acelera uns segundos e vira. Os pontos ficam guardados no navegador. Alt+P pára.</div>
    <div class="st" id="coSt">Carrega em "Escanear mapa".</div>`;

  const SECOES = [
    {
      id: 'estado', titulo: 'Estado', ic: 'saude', barras: true,
      opcoes: [{ k: 'banga', t: 'Dançar Semba (Ações) quando a Banga estiver baixa' }],
      limiteBanga: true,
    },
    {
      id: 'loja', titulo: 'Loja · Comes & Bebes', ic: 'loja',
      opcoes: [{ k: 'vitais', t: 'Comprar comida e bebida quando estiver em baixo' }],
      limites: true,
    },
    {
      id: 'trabalho', titulo: 'Trabalho', ic: 'trabalho',
      opcoes: [
        { k: 'empregos', t: 'O meu trabalho: procurar emprego sozinho' },
        { k: 'candidatar', t: 'Candidatar-me a empregos sem requisitos (Ver › Ir até lá › Candidatar-me)' },
        { k: 'trabalho', t: 'Turnos: começar, "Leva-me ao posto" e "Mais um turno"' },
      ],
    },
    {
      id: 'telefone', titulo: 'Telefone · Kianda', ic: 'telefone',
      destino: true,
      opcoes: [{ k: 'transferir', t: 'Transferir o dinheiro do banco para o destino' }],
    },
    { id: 'kambas', titulo: 'Kambas · Dar prenda', ic: 'prenda', prenda: true },
    {
      id: 'tribunal', titulo: 'Tribunal · Audiências', ic: 'tribunal',
      opcoes: [{ k: 'tribunal', t: 'Votar nas audiências' }],
      voto: true,
    },
    { id: 'mover', titulo: 'Mover · ATM e Voar', ic: 'nuvem', mover: true },
    {
      id: 'ecra', titulo: 'Ecrã', ic: 'ecra',
      opcoes: [{ k: 'esconder', t: 'Esconder janelas (todos os modais)' }],
    },
    { id: 'corrida', titulo: 'Corrida', ic: 'corrida', corrida: true },   // só aparece no app "Corrida"
  ];

  const BARRAS = [
    { k: 'comida', nome: 'Comida', hint: 'Sobe a comer: vendedores, quiosques, a Kitanda e a tua casa.' },
    { k: 'gas',    nome: 'Energia', hint: 'Sobe a descansar: num banco, em casa, a dormir na cama, com um café ou uma gasosa.' },
    { k: 'banga',  nome: 'Banga',  hint: 'Sobe a conviver: conversa com gente perto, dança, prendas e a tua casa decorada.',
      eff: 'Em baixo ganhas menos no trabalho e nos concursos.', forte: true },
    { k: 'saude',  nome: 'Saúde',  hint: 'Sobe sozinha com as outras três em dia. O hospital e a farmácia tratam dela.' },
  ];

  const host = document.createElement('div');
  host.id = 'kiandaPainelHost';
  host.style.cssText = 'all:initial;display:none;position:fixed;top:0;left:0;width:0;height:0;z-index:2147483647;';
  const sh = host.attachShadow({ mode: 'open' });
  sh.innerHTML = `
    <style>
      *{box-sizing:border-box}
      .ico{width:100%;height:100%;display:block}
      .box{position:fixed;width:310px;background:#fff8ea;color:#111;border:2.5px solid #111;border-radius:14px;
           font:600 12px/1.3 system-ui,-apple-system,sans-serif;box-shadow:4px 4px 0 #111;user-select:none;overflow:hidden}
      .head{display:flex;align-items:center;gap:8px;padding:7px 9px;cursor:grab;touch-action:none;
            background:#cc092f;color:#fff;border-bottom:2.5px solid #111}
      .head:active{cursor:grabbing}
      .box.min .head{border-bottom:0}
      .head .logo{width:24px;height:24px;flex:none}
      .title{flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-weight:800;font-size:13px}
      .hb{border:2px solid #111;background:#fff;color:#111;border-radius:7px;width:26px;height:24px;cursor:pointer;
          font:800 13px/1 system-ui;box-shadow:0 2px 0 #111;padding:0}
      .hb:active{transform:translateY(2px);box-shadow:none}
      .body{padding:9px;display:flex;flex-direction:column;gap:8px;max-height:calc(100vh - 100px);overflow-y:auto}
      .body>*{flex:none}
      .body{scrollbar-width:thin;scrollbar-color:#111 #fff8ea;overscroll-behavior:contain}
      .pr-list{overscroll-behavior:contain}
      .box.min .body{display:none}

      /* painel dentro do telefone */
      .box.emb{position:absolute;inset:0;width:auto;border:0;border-radius:0;box-shadow:none;display:flex;flex-direction:column}
      .box.emb .head{cursor:default;border-radius:0}
      .box.emb .body{flex:1;min-height:0;max-height:none!important}
      #bMin{display:none}

      /* modos: "Bot" mostra tudo menos a Corrida; "Corrida" mostra só a Corrida */
      .box:not(.m-corrida) details.sec[data-sec="corrida"]{display:none}
      .box.m-corrida details.sec:not([data-sec="corrida"]){display:none}
      .box.m-corrida details.sec>summary{display:none}
      .box.m-corrida details.sec{border:0;background:transparent;border-radius:0}
      .box.m-corrida .sb{padding:0}
      .box.m-corrida .geral,.box.m-corrida .money{display:none}
      .box.m-corrida .head{background:#2e9e4f}

      /* barra de dinheiro */
      .money{display:flex;gap:6px;padding:6px 9px;background:#fff8ea;border-bottom:2.5px solid #111;flex:none}
      .box.min .money{display:none}
      .mchip{flex:1;min-width:0;display:flex;align-items:center;gap:6px;background:#fff;border:2px solid #111;border-radius:10px;padding:3px 7px}
      .mchip .mi{width:20px;height:20px;flex:none}
      .mchip b{font-weight:800;font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;transition:color .8s}
      .mchip.up b{color:#1f8a3f}
      .mchip.down b{color:#cc092f}

      details.sec{background:#fff;border:2px solid #111;border-radius:12px;overflow:hidden}
      details.sec>summary{list-style:none;cursor:pointer;padding:6px 9px;background:#ffcb00;display:flex;align-items:center;gap:8px;
                          font-weight:800;font-size:12.5px}
      details.sec[open]>summary{border-bottom:2px solid #111}
      details.sec>summary::-webkit-details-marker{display:none}
      details.sec>summary .si{width:22px;height:22px;flex:none}
      details.sec>summary::after{content:'▾';margin-left:auto}
      details.sec:not([open])>summary::after{content:'▸'}
      .sb{padding:8px;display:flex;flex-direction:column;gap:7px}

      .intro{display:flex;align-items:center;gap:8px;background:#fff8ea;border:2px solid #111;border-radius:10px;padding:5px 8px;font-weight:700}
      .intro .ii{width:22px;height:22px;flex:none}
      .intro.warn{background:#ffe3e8}

      .mis{display:flex;align-items:center;gap:8px;background:#fff8ea;border:2px solid #111;border-radius:10px;padding:6px 8px}
      .mis.forte{background:#fff1c2}
      .mis-ic{width:32px;height:32px;flex:none;background:#fff;border:2px solid #111;border-radius:9px;padding:3px}
      .mis-tx{flex:1;min-width:0;display:flex;flex-direction:column;gap:3px}
      .mis-tx>b{font-size:12.5px;font-weight:800}
      .bar-p{height:10px;background:#fff;border:2px solid #111;border-radius:6px;overflow:hidden}
      .bar-p i{display:block;height:100%;width:0;background:#999;transition:width .3s,background .3s}
      .bar-p.green i{background:#2e9e4f}.bar-p.yellow i{background:#ffcb00}.bar-p.red i{background:#cc092f}
      .hint{font-weight:500;font-size:10px;line-height:1.25;opacity:.7}
      .eff{font-weight:700;font-size:10px;line-height:1.25;color:#cc092f}
      .vn{width:30px;text-align:right;font-weight:800;font-size:17px;flex:none}
      .vn.green{color:#1f8a3f}.vn.yellow{color:#c98f00}.vn.red{color:#cc092f}

      .op{display:flex;align-items:center;gap:8px;cursor:pointer;padding:6px 8px;background:#fff8ea;border:2px solid #111;border-radius:10px}
      .op:has(input:checked){background:#ffe08a}
      .op input{width:18px;height:18px;accent-color:#cc092f;cursor:pointer;flex:none;margin:0}
      .op span{font-weight:700}

      .lim{display:flex;align-items:center;gap:8px;font-weight:600;padding:2px 2px;flex-wrap:wrap}
      .lim .li{width:20px;height:20px;flex:none}
      .lim input,.sub select,.row select{background:#fff;color:#111;border:2px solid #111;border-radius:7px;padding:2px 4px;font:700 12px system-ui}
      .lim input{width:52px}
      .sub{display:flex;align-items:center;gap:8px;font-weight:700;padding:0 2px}

      .row{display:flex;gap:8px;align-items:center}
      .row select{flex:1;min-width:0}
      .btn{flex:1;border:2px solid #111;border-radius:10px;padding:7px 4px;cursor:pointer;color:#fff;font:800 12px system-ui;
           background:#555;box-shadow:0 3px 0 #111}
      .btn:active{transform:translateY(3px);box-shadow:none}
      .btn.p{background:#cc092f}
      .btn.g{background:#2e9e4f}
      .st{background:#fff;border:2px dashed #111;border-radius:10px;padding:6px 8px;font-weight:500;min-height:2.9em;word-break:break-word}
      .pr-top{display:flex;align-items:center;gap:8px}
      .pr-top .btn{flex:none;padding:5px 9px}
      .pr-top .nota{flex:1;text-align:right}
      .nota{font-weight:500;font-size:10.5px;opacity:.7}
      .pr-in{width:100%;background:#fff;color:#111;border:2px solid #111;border-radius:8px;padding:5px 7px;font:600 12px system-ui}
      .pr-list{max-height:170px;overflow-y:auto;background:#fff8ea;border:2px solid #111;border-radius:10px;padding:3px;display:flex;flex-direction:column;gap:1px;scrollbar-width:thin;scrollbar-color:#111 #fff8ea}
      .pr-it{display:flex;align-items:center;gap:7px;padding:4px 6px;border-radius:7px;cursor:pointer;font-weight:700}
      .pr-it:hover{background:#ffe9a8}
      .pr-it:has(input:checked){background:#ffe08a}
      .pr-it input{width:16px;height:16px;accent-color:#cc092f;margin:0;flex:none}
      .pr-it span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
      .pr-dot{width:9px;height:9px;border-radius:50%;background:#2e9e4f;border:1.5px solid #111;flex:none}
      .btn.s{background:#fff;color:#111;padding:5px 4px}
      #trValor{width:96px}
      #prTotal,#prPorVez{width:84px}
      .lim input:disabled{opacity:.45}
      .bar-p.blue i{background:#4aa8ff}
      .vn.blue{color:#1f6fc4}
      .sub select{flex:1;min-width:0}
      .btn:disabled{opacity:.55;cursor:default}
      .btn{touch-action:none}

      /* Corrida */
      .csec{font-weight:800;font-size:12px;border-bottom:2px solid #111;padding-bottom:2px;margin-top:2px}
      #coMapa{width:100%;height:auto;border:2px solid #111;border-radius:8px;background:#fff;image-rendering:pixelated;display:block;touch-action:none;cursor:grab}
      #coJson{width:100%;height:110px;font:10px/1.25 ui-monospace,monospace;border:2px solid #111;border-radius:8px;display:none;background:#fff;color:#111}
      .box.m-corrida .op input{accent-color:#2e9e4f}
    </style>
    <div class="box">
      <div class="head">
        <span class="logo">${ICON.bot}</span>
        <span class="title">Kianda bot</span>
        <button class="hb" id="bMin" title="Minimizar / expandir">–</button>
        <button class="hb" id="bX" title="Voltar ao ecrã inicial do telefone (o bot continua a funcionar)">✕</button>
      </div>
      <div class="money">
        <div class="mchip" id="mCart" title="Carteira (dinheiro vivo)"><span class="mi">${ICON.kumbu}</span><b>–</b></div>
        <div class="mchip" id="mBanco" title="Banco Kianda"><span class="mi">${ICON.banco}</span><b>–</b></div>
      </div>
      <div class="body">
        ${SECOES.map(s => `
          <details class="sec" open data-sec="${s.id}">
            <summary><span class="si">${ICON[s.ic]}</span>${s.titulo}</summary>
            <div class="sb">
              ${s.barras ? `
                <div class="intro" id="intro"><span class="ii">${ICON.banga_alerta}</span><span id="introTx">Tudo em dia.</span></div>
                ${BARRAS.map(b => `
                  <div class="mis${b.forte ? ' forte' : ''}" data-b="${b.k}">
                    <div class="mis-ic">${ICON[b.k]}</div>
                    <div class="mis-tx">
                      <b>${b.nome}</b>
                      <div class="bar-p"><i></i></div>
                      <small class="hint">${b.hint}</small>
                      ${b.eff ? `<small class="eff">${b.eff}</small>` : ''}
                    </div>
                    <span class="vn">–</span>
                  </div>`).join('')}
              ` : ''}
              ${(s.opcoes || []).map(o => `
                <label class="op"><input type="checkbox" data-k="${o.k}"><span>${o.t}</span></label>
              `).join('')}
              ${s.limites ? `
                <div class="lim"><span class="li">${ICON.comida}</span>Comida: comprar abaixo de <input type="number" min="0" max="100" id="limComida" value="${COMIDA.limite}"></div>
                <div class="lim"><span class="li">${ICON.gas}</span>Energia: comprar abaixo de <input type="number" min="0" max="100" id="limEnergia" value="${ENERGIA.limite}"></div>
              ` : ''}
              ${s.destino ? `
                <div class="pr-top"><button class="btn s" id="trAtual">↻ Ler kambas</button><span class="nota" id="trNome">Destino: Pezy Nunes ★</span></div>
                <input class="pr-in" id="trBusca" placeholder="Procurar kamba…" autocomplete="off">
                <div class="pr-list" id="trLista"></div>
                <div id="trValBox" class="sb" style="padding:0">
                  <label class="op"><input type="radio" name="trModo" value="tudo" checked><span>Transferir tudo (repete a cada minuto)</span></label>
                  <label class="op"><input type="radio" name="trModo" value="valor"><span>Escolher o valor (envia uma vez)</span></label>
                  <div class="lim"><span class="li">${ICON.kumbu}</span>Valor <input type="number" min="1" step="1" id="trValor" placeholder="0"> Kz</div>
                </div>
                <div class="nota">O Pezy fica sempre fixo no topo e é o destino por defeito. Para qualquer destino podes transferir tudo ou escolher quanto enviar.</div>
              ` : ''}
              ${s.prenda ? `
                <div class="pr-top"><button class="btn s" id="prAtual">↻ Atualizar lista</button><span class="nota" id="prCount">0 kambas</span></div>
                <input class="pr-in" id="prBusca" placeholder="Procurar kamba…" autocomplete="off">
                <div class="pr-list" id="prLista"></div>
                <div class="row"><button class="btn s" id="prTodos">Selecionar visíveis</button><button class="btn s" id="prNenhum">Limpar</button></div>
                <label class="op"><input type="radio" name="prModo" value="tudo"><span>Dar tudo (a 1 kamba)</span></label>
                <label class="op"><input type="radio" name="prModo" value="valor" checked><span>Escolher um valor</span></label>
                <div class="lim"><span class="li">${ICON.kumbu}</span>Dar <input type="number" min="1" step="1" id="prValor" value="100"> Kz a cada</div>
                <label class="op"><input type="radio" name="prModo" value="partes"><span>Valor total, enviado por partes</span></label>
                <div class="lim"><span class="li">${ICON.kumbu}</span>Total <input type="number" min="1" step="1" id="prTotal" value="1000"> Kz</div>
                <div class="lim"><span class="li">${ICON.kumbu}</span>Por vez <input type="number" min="1" step="1" id="prPorVez" value="100"> Kz</div>
                <input class="pr-in" id="prNota" maxlength="140" placeholder="Dedicatória (opcional)">
                <div class="row"><button class="btn g" id="prDar">Dar prenda (0)</button><button class="btn" id="prParar" hidden>⏹ Parar</button></div>
                <div class="nota">A lista é lida do jogo (online, conversas e "Todos os kambas"). Pede confirmação antes de dar.</div>
              ` : ''}
              ${s.mover ? `
                <div class="pr-top"><button class="btn s" id="mvLer">↻ Ler cena</button><span class="nota" id="mvInfo">Lê a cena para ver o teu avatar.</span></div>
                <div class="sub">Eu: <select id="selEu"></select></div>
                <button class="btn g" id="bAtm"><span style="display:inline-block;width:18px;height:18px;vertical-align:-4px;margin-right:4px">${ICON.atm}</span>Ir para o ATM</button>
                <label class="op"><input type="checkbox" id="chkVoo"><span>Voar (Espaço sobe · Shift desce)</span></label>
                <div class="mis">
                  <div class="mis-ic">${ICON.nuvem}</div>
                  <div class="mis-tx"><b>Altitude</b><div class="bar-p blue"><i id="vooBar"></i></div><small class="hint" id="vooSub">Voo desligado</small></div>
                  <span class="vn blue" id="vooN">0</span>
                </div>
                <div class="row"><button class="btn s" id="bSobe">▲ Subir</button><button class="btn s" id="bDesce">▼ Descer</button></div>
                <div class="nota">Segura os botões (ou as teclas) para subir e descer.</div>
                <div class="lim"><span class="li">${ICON.nuvem}</span>Velocidade <input type="number" min="1" max="60" id="vooVel" value="${VOO.vel}"> Altura máx. <input type="number" min="1" max="500" id="vooMax" value="${VOO.max}"></div>
                <button class="btn g" id="bAterrar">Aterrar</button>
              ` : ''}
              ${s.limiteBanga ? `
                <div class="lim"><span class="li">${ICON.banga}</span>Banga: dançar abaixo de <input type="number" min="0" max="100" id="limBanga" value="${BANGA.limite}"></div>
              ` : ''}
              ${s.voto ? `
                <div class="sub">Voto:
                  <select id="voto"><option value="aud-culpado">Culpado</option><option value="aud-inocente">Inocente</option></select>
                </div>` : ''}
              ${s.corrida ? CORRIDA_HTML : ''}
            </div>
          </details>
        `).join('')}
        <div class="geral" style="display:flex;flex-direction:column;gap:8px">
          <div class="row">
            <button class="btn p" id="bPausa">⏸ Pausar</button>
            <button class="btn" id="bOff">⏹ Desligar tudo</button>
          </div>
          <button class="btn s" id="bRem" title="Para tudo e tira o bot (e a corrida) da página">Remover o bot da página</button>
          <div class="st" id="st">Tudo desligado. Liga só o que queres.</div>
        </div>
      </div>
    </div>`;
  document.body.appendChild(host);

  const box = sh.querySelector('.box');
  const stEl = sh.getElementById('st');
  const titleEl = sh.querySelector('.title');
  const bPausa = sh.getElementById('bPausa');
  const checks = [...sh.querySelectorAll('input[type=checkbox][data-k]')];
  let modo = 'bot';                                   // app aberto no telefone: 'bot' ou 'corrida'

  // O jogo captura a roda (zoom da câmara): o painel trata ele próprio do scroll.
  box.addEventListener('wheel', (e) => {
    e.stopPropagation();
    let el = e.composedPath()[0];
    const k = e.deltaMode === 1 ? 16 : e.deltaMode === 2 ? 400 : 1;
    const dy = e.deltaY * k;
    while (el) {
      if (el.nodeType === 1 && el.scrollHeight > el.clientHeight + 1 && /(auto|scroll)/.test(getComputedStyle(el).overflowY)) {
        const podeBaixo = dy > 0 && el.scrollTop + el.clientHeight < el.scrollHeight - 1;
        const podeCima = dy < 0 && el.scrollTop > 0;
        if (podeBaixo || podeCima) { el.scrollTop += dy; break; }
      }
      el = el.parentElement;
    }
    e.preventDefault();
  }, { passive: false });
  ['touchstart', 'touchmove'].forEach(t => box.addEventListener(t, (e) => e.stopPropagation(), { passive: true }));

  setStatus = (m) => { stEl.textContent = m.length > 120 ? m.slice(0, 117) + '…' : m; };

  let phoneBtns = [];   // apps "Bot" e "Corrida" no ecrã inicial do telefone

  const refrescar = () => {
    const n = Object.values(estado).filter(Boolean).length;
    titleEl.textContent = modo === 'corrida'
      ? 'Corrida' + (correndo ? ' · a correr' : '')
      : `Kianda bot · ${pausa ? 'EM PAUSA' : n + ' ligada' + (n === 1 ? '' : 's')}`;
    bPausa.textContent = pausa ? '▶ Retomar' : '⏸ Pausar';
    bPausa.className = 'btn ' + (pausa ? 'g' : 'p');
    checks.forEach(c => { c.checked = !!estado[c.dataset.k]; });
    atualizarBadge();
  };

  const setPausa = (v) => {
    pausa = v;
    sincronizarEsconder();
    refrescar();
    log(pausa ? '[bot] EM PAUSA' : '[bot] RETOMADO');
  };

  checks.forEach(c => c.addEventListener('change', () => {
    const k = c.dataset.k;
    if (k === 'transferir' && c.checked && !prepararTransferencia()) { c.checked = false; return; }
    estado[k] = c.checked;
    if (k === 'esconder') sincronizarEsconder();
    if (c.checked && k === 'candidatar') iniciarCandidaturas();
    if (c.checked && k === 'empregos') garantirMenus(['Trabalho']).then(() => pode('empregos') && tentarEmpregos());
    if (c.checked && k === 'vitais') garantirMenus(['Estado', 'Loja']);
    if (c.checked && k === 'banga') garantirMenus(['Estado']);
    refrescar();
    log(`[painel] ${k}: ${c.checked ? 'LIGADO' : 'desligado'}`);
  }));

  sh.getElementById('voto').addEventListener('change', (e) => { voto = e.target.value; });

  const ligarLimite = (id, regra) => {
    const el = sh.getElementById(id);
    el.addEventListener('change', () => {
      const v = Math.min(100, Math.max(0, parseInt(el.value, 10) || 0));
      regra.limite = v;
      el.value = v;
      log(`[painel] ${regra.barra}: comprar abaixo de ${v}`);
    });
    el.addEventListener('keydown', (e) => e.stopPropagation());
  };
  ligarLimite('limComida', COMIDA);
  ligarLimite('limEnergia', ENERGIA);
  ligarLimite('limBanga', BANGA);

  bPausa.addEventListener('click', () => setPausa(!pausa));
  sh.getElementById('bOff').addEventListener('click', () => {
    Object.keys(estado).forEach(k => (estado[k] = false));
    sincronizarEsconder();
    refrescar();
    log('[painel] Tudo desligado.');
  });
  sh.getElementById('bX').addEventListener('click', () => togglePainel(false));
  sh.getElementById('bRem').addEventListener('click', () => destruir());

  // ---- Telefone · destino da transferência ----
  const trLista = sh.getElementById('trLista');
  const trBusca = sh.getElementById('trBusca');
  const trNome = sh.getElementById('trNome');
  const trAtual = sh.getElementById('trAtual');
  const PEZY = { id: KAMBA, nome: 'Pezy Nunes', sub: 'fixo' };
  let kambasTel = [];

  const trValor = sh.getElementById('trValor');
  const trModo = () => sh.querySelector('input[name="trModo"]:checked')?.value || 'tudo';
  const aplicarValor = () => {
    destino.modo = trModo();
    destino.valor = destino.modo === 'valor' ? (parseInt(trValor.value, 10) || 0) : 0;
    trValor.disabled = destino.modo !== 'valor';
    restanteKz = fixo() ? destino.valor : 0;
    if (fixo() && !(destino.valor > 0) && estado.transferir) {
      estado.transferir = false; refrescar();
      warn('[transferir] Escolhe o valor a transferir para ' + destino.nome + '.');
    }
  };
  const prepararTransferencia = () => {
    aplicarValor();
    if (fixo() && !(destino.valor > 0)) { warn('[transferir] Escolhe o valor a transferir para ' + destino.nome + '.'); return false; }
    return true;
  };
  sh.querySelectorAll('input[name="trModo"]').forEach(r => r.addEventListener('change', aplicarValor));
  trValor.addEventListener('input', aplicarValor);
  trValor.addEventListener('keydown', (e) => e.stopPropagation());

  const semNome = (t) => !t || !t.replace(/[\s\u3164\u115f\u1160\u200b-\u200f\u2800]/g, '');
  const rotulo = (k) => (semNome(k.nome) ? '(sem nome)' : k.nome) + (k.sub ? ' · ' + k.sub : '');

  const trRender = () => {
    const f = norm(trBusca.value);
    const outros = kambasTel.filter(k => k.id !== PEZY.id && (!f || norm(k.nome + ' ' + k.sub).includes(f)));
    const itens = [PEZY, ...outros];
    trLista.textContent = '';
    itens.forEach(k => {
      const lb = document.createElement('label');
      lb.className = 'pr-it';
      const rd = document.createElement('input');
      rd.type = 'radio'; rd.name = 'trDest';
      rd.checked = destino.id === k.id;
      rd.addEventListener('change', () => {
        destino.id = k.id;
        destino.nome = k.id === PEZY.id ? PEZY.nome : (semNome(k.nome) ? 'kamba ' + k.id.slice(0, 6) : k.nome);
        trNome.textContent = 'Destino: ' + destino.nome + (k.id === PEZY.id ? ' ★' : '');
        const sug = k.id === PEZY.id ? 'tudo' : 'valor';
        const r = sh.querySelector(`input[name="trModo"][value="${sug}"]`);
        if (r) r.checked = true;
        aplicarValor();
        log('[transferir] Destino: ' + destino.nome);
      });
      lb.append(rd);
      const sp = document.createElement('span');
      sp.textContent = k.id === PEZY.id ? 'Pezy Nunes ★ (fixo)' : rotulo(k);
      lb.append(sp);
      trLista.append(lb);
    });
  };

  trAtual.addEventListener('click', async () => {
    if (dandoPrenda || transferindo) { warn('[transferir] Espera que a outra tarefa acabe.'); return; }
    trAtual.disabled = true;
    try {
      kambasTel = await lerKambasTelefone();
      trRender();
      log(`[transferir] ${kambasTel.length} kambas lidos do telefone.`);
    } catch (e) { if (e.message !== 'parado') warn('[transferir] ' + e.message); }
    trAtual.disabled = false;
  });
  trBusca.addEventListener('input', trRender);
  trBusca.addEventListener('keydown', (e) => e.stopPropagation());
  trRender();
  aplicarValor();

  // ---- Kambas · Dar prenda (painel) ----
  const prLista = sh.getElementById('prLista');
  const prBusca = sh.getElementById('prBusca');
  const prCount = sh.getElementById('prCount');
  const prDar = sh.getElementById('prDar');
  const prParar = sh.getElementById('prParar');
  const prAtual = sh.getElementById('prAtual');
  let kambas = [];
  const prSel = new Set();
  let prConfirma = null;

  const prModo = () => sh.querySelector('input[name="prModo"]:checked')?.value || 'valor';
  const prValor = () => parseInt(sh.getElementById('prValor').value, 10) || 0;
  const prTotal = () => parseInt(sh.getElementById('prTotal').value, 10) || 0;
  const prPorVez = () => parseInt(sh.getElementById('prPorVez').value, 10) || 0;
  const prAtualizarCampos = () => {
    const m = prModo();
    sh.getElementById('prValor').disabled = m !== 'valor';
    sh.getElementById('prTotal').disabled = m !== 'partes';
    sh.getElementById('prPorVez').disabled = m !== 'partes';
  };
  sh.querySelectorAll('input[name="prModo"]').forEach(r => r.addEventListener('change', prAtualizarCampos));
  prAtualizarCampos();

  const prBotao = () => {
    prDar.className = 'btn g';
    prDar.textContent = `Dar prenda (${prSel.size})`;
  };

  const prRender = () => {
    const f = norm(prBusca.value);
    const visiveis = kambas.filter(k => !f || norm(k.nome).includes(f));
    prLista.textContent = '';
    visiveis.forEach(k => {
      const lb = document.createElement('label');
      lb.className = 'pr-it';
      const cb = document.createElement('input');
      cb.type = 'checkbox';
      cb.checked = prSel.has(k.nome);
      cb.addEventListener('change', () => { cb.checked ? prSel.add(k.nome) : prSel.delete(k.nome); prBotao(); });
      lb.append(cb);
      if (k.online) { const d = document.createElement('i'); d.className = 'pr-dot'; d.title = 'Online'; lb.append(d); }
      const sp = document.createElement('span');
      sp.textContent = k.nome;
      lb.append(sp);
      prLista.append(lb);
    });
    if (!visiveis.length) {
      const e = document.createElement('div');
      e.className = 'nota';
      e.textContent = kambas.length ? 'Nenhum kamba com esse nome.' : 'Carrega em "Atualizar lista".';
      prLista.append(e);
    }
    prCount.textContent = `${kambas.length} kambas · ${prSel.size} selecionados`;
  };

  prAtual.addEventListener('click', async () => {
    if (dandoPrenda || transferindo) return;
    prAtual.disabled = true;
    try {
      await abrirKambas();
      await expandirTodos();
      kambas = lerKambas();
      prRender();
      prBotao();
      log(`[prenda] ${kambas.length} kambas lidos do jogo.`);
    } catch (e) { if (e.message !== 'parado') warn('[prenda] ' + e.message); }
    prAtual.disabled = false;
  });
  prBusca.addEventListener('input', prRender);
  prBusca.addEventListener('keydown', (e) => e.stopPropagation());
  sh.getElementById('prValor').addEventListener('keydown', (e) => e.stopPropagation());
  sh.getElementById('prNota').addEventListener('keydown', (e) => e.stopPropagation());
  ['prTotal', 'prPorVez'].forEach(id => sh.getElementById(id).addEventListener('keydown', (e) => e.stopPropagation()));
  sh.getElementById('prTodos').addEventListener('click', () => {
    const f = norm(prBusca.value);
    kambas.filter(k => !f || norm(k.nome).includes(f)).forEach(k => prSel.add(k.nome));
    prRender(); prBotao();
  });
  sh.getElementById('prNenhum').addEventListener('click', () => { prSel.clear(); prRender(); prBotao(); });

  const prFim = () => {
    prDar.disabled = false; prParar.hidden = true; prAtual.disabled = false; prBotao();
  };

  prDar.addEventListener('click', () => {
    if (dandoPrenda) return;
    if (transferindo) { warn('[prenda] Espera que a transferência acabe.'); return; }
    const nomes = kambas.filter(k => prSel.has(k.nome)).map(k => k.nome);
    if (!nomes.length) { warn('[prenda] Seleciona pelo menos um kamba.'); return; }
    const modo = prModo(), valor = prValor();
    const total = prTotal(), porVez = Math.min(prPorVez(), total);
    if (modo === 'valor' && valor < 1) { warn('[prenda] Escreve um valor maior que 0.'); return; }
    if (modo === 'partes' && (total < 1 || prPorVez() < 1)) { warn('[prenda] Escreve o total e quanto enviar por vez (maior que 0).'); return; }
    if (modo === 'tudo' && nomes.length !== 1) { warn('[prenda] "Dar tudo" é só para 1 kamba: seleciona apenas um.'); return; }

    if (!prConfirma) {
      const desc = modo === 'tudo' ? 'tudo'
        : modo === 'partes' ? `${total} Kz (${Math.ceil(total / porVez)}× de ${porVez})`
        : `${valor} Kz a cada`;
      const soma = (modo === 'partes' && nomes.length > 1) ? ` = ${total * nomes.length} Kz` : '';
      prDar.className = 'btn p';
      prDar.textContent = `Confirmar: dar ${desc} a ${nomes.length}?${soma}`;
      prConfirma = setTimeout(() => { prConfirma = null; prBotao(); }, 6000);
      return;
    }
    clearTimeout(prConfirma); prConfirma = null;
    prDar.disabled = true; prAtual.disabled = true; prParar.hidden = false;
    prDar.textContent = 'A dar prendas…';
    executarPrendas(nomes, modo, valor, limpo(sh.getElementById('prNota').value), prFim, { total, porVez });
  });
  prParar.addEventListener('click', () => { prendaAbort = true; log('[prenda] A parar…'); });
  prRender(); prBotao();

  // ---- Mover · ATM e Voar ----
  const $ = (id) => sh.getElementById(id);
  let lendoCena = false;

  const euAv = () => avatares().find(a => a.uuid === $('selEu').value) || avatares().find(a => a.name === MEU_NOME);
  function irPara(me, x, z) {
    const w = me.position.clone(); me.getWorldPosition(w); w.x = x; w.z = z;
    const l = me.parent ? me.parent.worldToLocal(w) : w;
    me.position.x = l.x; me.position.z = l.z;
  }
  function preencherEu() {
    const antes = $('selEu').value;
    $('selEu').textContent = '';
    avatares().forEach(a => { const o = document.createElement('option'); o.value = a.uuid; o.textContent = nomeAv(a); $('selEu').append(o); });
    const meu = avatares().find(a => a.uuid === antes) || avatares().find(a => a.name === MEU_NOME);
    if (meu) $('selEu').value = meu.uuid;
  }
  async function lerCena(silencioso) {
    $('mvLer').disabled = true;
    if (!silencioso) log('[mover] A ler a cena… (mantém a aba visível)');
    const ok = await capturarCena();
    $('mvLer').disabled = false;
    if (!cena) { $('mvInfo').textContent = 'Não li a cena. Tenta outra vez.'; warn('[mover] Não consegui ler a cena (aba visível?).'); return false; }
    preencherEu();
    $('mvInfo').textContent = ok ? `${avatares().length} players na sala.` : 'Cena antiga (não consegui reler).';
    if (!silencioso) log('[mover] Cena lida.');
    return true;
  }
  $('mvLer').addEventListener('click', () => lerCena(false));
  const posMundo = (o) => { const v = o.position.clone(); o.getWorldPosition(v); return v; };

  const salaAtual = () => norm(document.querySelector('.m-rc-nm')?.textContent || '');
  const naMarginal = () => salaAtual().includes('marginal');

  async function garantirNaMarginal(fresco) {
    const btn = document.querySelector('button.m-hb[data-tip="Navegador"]');
    if (!btn) { warn('[mover] Botão "Navegador" não encontrado.'); return false; }

    const abrimos = !btn.classList.contains('on');
    if (abrimos) clicar(btn);

    try {
      await esperar(() => document.querySelector('.m-nv-row[data-room="marginal"]'), 4000, 'Marginal de Luanda (Navegador)');
      await sleep(400);

      const sala = salaAtual();
      if (sala) {
        if (naMarginal()) { log('[mover] Já estás na Marginal.'); return true; }
        log(`[mover] Estás em "${document.querySelector('.m-rc-nm').textContent.trim()}": vou para a Marginal.`);
      } else if (fresco) {
        const eu = euAv();
        if (eu) {
          const p = posMundo(eu);
          if (Math.hypot(p.x - ATM.x, p.z - ATM.z) <= RAIO_MARGINAL) { log('[mover] Já estás na Marginal.'); return true; }
        }
      }

      const ir = document.querySelector('.m-nv-row[data-room="marginal"] button[data-testid="nav-rapida"]');
      if (!ir || ir.disabled) { warn('[mover] "Ir já" indisponível.'); return false; }

      clicar(ir);
      cena = null;
      await sleep(2000);

      const fim = Date.now() + 10000;
      while (Date.now() < fim) {
        if (!alive || pausa) throw new Error('parado');
        await capturarCena();
        preencherEu();
        if (euAv() && (naMarginal() || !salaAtual())) break;
        await sleep(300);
      }
      return !!euAv();
    } finally {
      const b2 = document.querySelector('button.m-hb[data-tip="Navegador"]');
      if (abrimos && b2 && b2.classList.contains('on')) clicar(b2);
    }
  }

  $('bAtm').addEventListener('click', async () => {
    if (movendo) return;
    movendo = true; $('bAtm').disabled = true;
    try {
      cena = null;
      const fresco = await lerCena(true);
      if (!(await garantirNaMarginal(fresco))) return;
      const me = euAv();
      if (!me) return warn('[mover] Não achei o teu avatar na Marginal. Carrega em "Ler cena".');
      irPara(me, ATM.x, ATM.z);
      log('[mover] Teleportou para o ATM.');
    } catch (e) {
      if (e.message !== 'parado') warn('[mover] ' + e.message);
    } finally {
      movendo = false; $('bAtm').disabled = false;
    }
  });
  ['vooVel', 'vooMax'].forEach(id => $(id).addEventListener('keydown', (e) => e.stopPropagation()));

  const voo = { on: false, me: null, p: null, base: 0, y: 0, up: false, down: false, land: false, acessor: false };
  let vooRaf = 0, vooPrev = 0;

  function travarY(me) {
    const p = me.position;
    try {
      Object.defineProperty(p, 'y', { configurable: true, enumerable: true, get: () => voo.y, set: () => {} });
      voo.acessor = true;
    } catch { voo.acessor = false; }
    voo.p = p;
  }
  function soltarY() {
    const p = voo.p; if (!p) return;
    if (voo.acessor) { try { delete p.y; } catch {} }
    p.y = voo.base;
    voo.p = null; voo.acessor = false;
  }
  function vooUI(alt, max) {
    $('vooN').textContent = Math.round(alt);
    $('vooBar').style.width = Math.max(0, Math.min(100, alt / max * 100)) + '%';
    $('vooSub').textContent = voo.land ? 'A aterrar…' : (alt < 0.05 ? 'No chão' : 'A voar');
  }
  function desligarVoo(texto) {
    if (vooRaf) cancelAnimationFrame(vooRaf);
    vooRaf = 0; voo.on = false; voo.up = voo.down = voo.land = false;
    soltarY(); voo.me = null;
    $('chkVoo').checked = false;
    $('vooSub').textContent = 'Voo desligado'; $('vooN').textContent = '0'; $('vooBar').style.width = '0%';
    if (texto) log(texto);
  }
  function vooTick(t) {
    if (!voo.on) return;
    vooRaf = requestAnimationFrame(vooTick);
    const dt = Math.min(0.1, (t - (vooPrev || t)) / 1000); vooPrev = t;
    const me = voo.me;
    if (!me || !me.parent) { desligarVoo('[mover] O avatar saiu da cena: voo desligado.'); return; }
    const vel = Math.max(1, parseFloat($('vooVel').value) || VOO.vel);
    const max = Math.max(1, parseFloat($('vooMax').value) || VOO.max);
    const dir = voo.land ? -1 : (voo.up ? 1 : 0) - (voo.down ? 1 : 0);
    voo.y = Math.min(voo.base + max, Math.max(voo.base, voo.y + dir * vel * dt));
    if (!voo.acessor) me.position.y = voo.y;
    const alt = voo.y - voo.base;
    vooUI(alt, max);
    if (voo.land && alt <= 0.02) desligarVoo('[mover] Aterrou.');
  }
  async function ligarVoo() {
    if (voo.on) { voo.land = false; return; }
    if (!cena) await lerCena(true);
    const me = euAv();
    if (!me) { $('chkVoo').checked = false; return warn('[mover] Lê a cena e escolhe o teu avatar em "Eu".'); }
    voo.me = me; voo.base = me.position.y; voo.y = voo.base + 1.5;
    voo.up = voo.down = voo.land = false; voo.on = true;
    travarY(me);
    vooPrev = 0; vooRaf = requestAnimationFrame(vooTick);
    log(`[mover] Voo ligado (${voo.acessor ? 'altura fixa' : 'modo simples'}). Espaço sobe · Shift desce.`);
  }
  function aterrar() {
    if (!voo.on) return;
    voo.land = true; voo.up = voo.down = false;
    $('chkVoo').checked = false;
    log('[mover] A aterrar…');
  }
  $('chkVoo').addEventListener('change', (e) => { e.target.checked ? ligarVoo() : aterrar(); });
  $('bAterrar').addEventListener('click', aterrar);

  const segurar = (id, k) => {
    const b = $(id);
    b.addEventListener('pointerdown', (e) => {
      if (!voo.on) { warn('[mover] Ativa o voo primeiro.'); return; }
      voo.land = false; voo[k] = true; $('chkVoo').checked = true;
      b.setPointerCapture(e.pointerId);
    });
    ['pointerup', 'pointercancel', 'lostpointercapture'].forEach(ev => b.addEventListener(ev, () => { voo[k] = false; }));
  };
  segurar('bSobe', 'up'); segurar('bDesce', 'down');

  const vooTecla = (e, v) => {
    if (!voo.on) return;
    const t = e.composedPath ? e.composedPath()[0] : e.target;
    if (t && /^(INPUT|TEXTAREA|SELECT)$/.test(t.tagName)) return;
    if (e.code === 'Space') { voo.up = v; if (v) voo.land = false; e.preventDefault(); }
    else if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') voo.down = v;
  };
  const vooKd = (e) => vooTecla(e, true), vooKu = (e) => vooTecla(e, false);
  const vooBlur = () => { voo.up = voo.down = false; };
  window.addEventListener('keydown', vooKd, true);
  window.addEventListener('keyup', vooKu, true);
  window.addEventListener('blur', vooBlur);

  // ---- barras do Estado ----
  const cacheBarra = {};
  let cacheIntro = '';
  const atualizarBarras = () => {
    const baixas = [];
    BARRAS.forEach(b => {
      const linha = sh.querySelector(`.mis[data-b="${b.k}"]`);
      const meter = document.querySelector(`.m-vit-row[data-k="${b.k}"] [role="meter"]`);
      let chave, v = null, cor = '';
      if (!meter) chave = 'x';
      else {
        v = Number(meter.getAttribute('aria-valuenow'));
        cor = ['green', 'yellow', 'red'].find(c => meter.classList.contains(c))
          || (v >= 60 ? 'green' : v >= 30 ? 'yellow' : 'red');
        chave = v + '|' + cor;
      }
      if (cor === 'red') baixas.push(b.nome);
      if (cacheBarra[b.k] === chave) return;
      cacheBarra[b.k] = chave;
      const barra = linha.querySelector('.bar-p'), n = linha.querySelector('.vn');
      barra.classList.remove('green', 'yellow', 'red');
      n.classList.remove('green', 'yellow', 'red');
      if (!meter) { barra.firstElementChild.style.width = '0%'; n.textContent = '–'; return; }
      barra.firstElementChild.style.width = Math.max(0, Math.min(100, v)) + '%';
      barra.classList.add(cor); n.classList.add(cor); n.textContent = v;
    });
    const temEstado = !!document.querySelector('.m-vit-row');
    const msg = !temEstado ? 'Abre o menu Estado para ver as barras.'
      : baixas.length ? `Atenção: ${baixas.join(', ')} em baixo.` : 'Tudo em dia.';
    if (msg === cacheIntro) return;
    cacheIntro = msg;
    sh.getElementById('intro').classList.toggle('warn', temEstado && baixas.length > 0);
    sh.getElementById('introTx').textContent = msg;
  };
  timers.push(setInterval(() => alive && atualizarBarras(), BARRAS_MS));

  // ---- barra de dinheiro (carteira + banco), calma ----
  const fmtKz = (n) => String(n).replace(/\B(?=(\d{3})+(?!\d))/g, '\u00a0') + '\u00a0Kz';
  const lerCarteira = () => {
    const el = document.querySelector('.m-wallet:not(.m-bankpill) b');
    return el ? num(el.textContent) : null;
  };
  const chips = [
    { el: sh.getElementById('mCart'),  ler: lerCarteira, ant: null, t: null },
    { el: sh.getElementById('mBanco'), ler: pillBalance,  ant: null, t: null },
  ];
  const efeitoDinheiro = (c, delta) => {
    if (!EFEITO_DINHEIRO) return;
    c.el.classList.remove('up', 'down');
    c.el.classList.add(delta > 0 ? 'up' : 'down');
    c.el.title = (c.el.id === 'mCart' ? 'Carteira' : 'Banco Kianda') + ` · última mudança: ${delta > 0 ? '+' : '−'}${fmtKz(Math.abs(delta))}`;
    clearTimeout(c.t);
    c.t = setTimeout(() => c.el.classList.remove('up', 'down'), 1200);
  };
  const atualizarDinheiro = () => {
    chips.forEach(c => {
      const v = c.ler();
      if (v === c.ant) return;
      const b = c.el.querySelector('b');
      if (v === null) { b.textContent = '–'; c.ant = null; return; }
      if (c.ant !== null) efeitoDinheiro(c, v - c.ant);
      b.textContent = fmtKz(v);
      c.ant = v;
    });
  };
  timers.push(setInterval(() => alive && atualizarDinheiro(), DINHEIRO_MS));
  atualizarDinheiro();

  // ================= CORRIDA (o carro segue o percurso marcado/gravado no minimapa) =================
  // Corre dentro do mesmo painel (app "Corrida"). Partilha com o bot: a cena 3D, o painel e as teclas de atalho.
  function iniciarCorrida() {
    const $ = (id) => sh.getElementById(id);
    const st = (t) => { console.log('[corrida]', t); const e = $('coSt'); if (e) e.textContent = t.slice(0, 420); };
    let vivo = true, ultimaRaiz = null;
    let meuNome = MEU_NOME.replace(/^avatar:/, '');
    const timersC = [];
    const secC = sh.querySelector('details[data-sec="corrida"]');
    ['keydown', 'keyup', 'keypress'].forEach(t => secC.addEventListener(t, e => e.stopPropagation()));   // escrever nos campos não manda teclas ao jogo
    const num = (id, def) => { const e = $(id), v = parseFloat(e && e.value); return isFinite(v) ? v : def; };

    // ==CORE_START==
    // ---------- mapa (grelha que se ajusta ao tamanho do mundo) ----------
    let GX0 = -45, GZ0 = -45;
    let S = 1, W = 220, H = 160;
    const Z_AGUA = 90;
    const MARGEM_AGUA = 1;
    const AGUA_Z_MIN = -1e9;
    const FOLGA_CHAO = 0.05;
    const Y0 = 0.4, Y1 = 1.8, ALT_MIN = 0.45;
    let bloq, dil, liv, barr, agua, vazio, aguaY, topo;
    let folga = false;
    const alocar = () => {
      bloq = new Uint8Array(W * H); dil = new Uint8Array(W * H);
      liv = new Uint8Array(W * H);
      barr = new Uint8Array(W * H);
      agua = new Uint8Array(W * H);
      vazio = new Uint8Array(W * H);
      aguaY = new Float32Array(W * H); topo = new Float32Array(W * H);
    };
    alocar();

    const aguaPorZ = () => {
      agua.fill(0);
      for (let r = 0; r < H; r++) if (GZ0 + (r + 0.5) * S > Z_AGUA) for (let k = 0; k < W; k++) agua[r * W + k] = 1;
    };
    aguaPorZ();

    const celula = (x, z) => {
      const k = Math.floor((x - GX0) / S), r = Math.floor((z - GZ0) / S);
      return (k < 0 || k >= W || r < 0 || r >= H) ? -1 : r * W + k;
    };
    const centro = (c) => ({ x: GX0 + ((c % W) + 0.5) * S, z: GZ0 + (((c / W) | 0) + 0.5) * S });
    const livre = (c) => c >= 0 && !agua[c] && !barr[c] && (!(folga ? bloq[c] : dil[c]) || liv[c] === 1);

    function rasterizar(ax, ay, az, bx, by, bz, cx, cy, cz, fn) {
      const k0 = Math.max(0, Math.floor((Math.min(ax, bx, cx) - GX0) / S)), k1 = Math.min(W - 1, Math.floor((Math.max(ax, bx, cx) - GX0) / S));
      const r0 = Math.max(0, Math.floor((Math.min(az, bz, cz) - GZ0) / S)), r1 = Math.min(H - 1, Math.floor((Math.max(az, bz, cz) - GZ0) / S));
      if (k1 < k0 || r1 < r0) return;
      const gc = celula((ax + bx + cx) / 3, (az + bz + cz) / 3); if (gc >= 0) fn(gc, (ay + by + cy) / 3);
      const den = (bz - cz) * (ax - cx) + (cx - bx) * (az - cz);
      if (Math.abs(den) < 1e-9) return;
      const e = 0.001;
      for (let r = r0; r <= r1; r++) for (let k = k0; k <= k1; k++) {
        const x = GX0 + (k + 0.5) * S, z = GZ0 + (r + 0.5) * S;
        const l1 = ((bz - cz) * (x - cx) + (cx - bx) * (z - cz)) / den;
        const l2 = ((cz - az) * (x - cx) + (ax - cx) * (z - cz)) / den;
        const l3 = 1 - l1 - l2;
        if (l1 >= -e && l2 >= -e && l3 >= -e) fn(r * W + k, l1 * ay + l2 * by + l3 * cy);
      }
    }

    const NOME_AGUA = /water|[aá]gua|\bsea\b|ocean|oceano|\bbay\b|ba[ií]a|river|\brio\b|lake|lago|lagoon|\bmar\b/i;
    function pareceAgua(o) {
      if (NOME_AGUA.test(o.name || '')) return true;
      const m = Array.isArray(o.material) ? o.material[0] : o.material;
      const c = m && m.color; if (!c) return false;
      if (!(c.b > 0.35 && c.b > c.r * 1.4 && c.b > c.g * 1.05)) return false;
      try {
        o.geometry.computeBoundingBox();
        const bb = o.geometry.boundingBox.clone().applyMatrix4(o.matrixWorld);
        return (bb.max.x - bb.min.x) * (bb.max.z - bb.min.z) > 400 && (bb.max.y - bb.min.y) < 0.6 && bb.max.y < 1.0;
      } catch { return false; }
    }

    const MAXC = 700;
    function calcularGrelha(raiz, extra) {
      raiz.updateMatrixWorld(true);
      const M = raiz.matrixWorld.constructor, caixas = [];
      const rec = (o) => {
        if (o.visible === false || (o.name && o.name.startsWith('avatar'))) return;
        if (o.isMesh && !o.isSkinnedMesh && o.geometry && o.geometry.attributes && o.geometry.attributes.position &&
            !/^(far|lampPools|floodlights|headBeam)$/.test(o.name || '') && !pareceAgua(o)) {
          try {
            if (!o.geometry.boundingBox) o.geometry.computeBoundingBox();
            const g = o.geometry.boundingBox;
            const add = (e) => {
              let x0 = Infinity, x1 = -Infinity, z0 = Infinity, z1 = -Infinity;
              for (const x of [g.min.x, g.max.x]) for (const y of [g.min.y, g.max.y]) for (const z of [g.min.z, g.max.z]) {
                const wx = e[0] * x + e[4] * y + e[8] * z + e[12], wz = e[2] * x + e[6] * y + e[10] * z + e[14];
                if (wx < x0) x0 = wx; if (wx > x1) x1 = wx; if (wz < z0) z0 = wz; if (wz > z1) z1 = wz;
              }
              if (isFinite(x0 + x1 + z0 + z1) && x1 - x0 < 1500 && z1 - z0 < 1500) caixas.push([x0, x1, z0, z1]);
            };
            if (o.isInstancedMesh) { const tmp = new M(), mm = new M(); for (let i = 0; i < o.count; i++) { o.getMatrixAt(i, tmp); mm.multiplyMatrices(o.matrixWorld, tmp); add(mm.elements); } }
            else add(o.matrixWorld.elements);
          } catch {}
        }
        for (const c of o.children) rec(c);
      };
      rec(raiz);
      let x0 = Infinity, x1 = -Infinity, z0 = Infinity, z1 = -Infinity;
      if (caixas.length) {
        const med = (v) => v.slice().sort((a, b) => a - b)[v.length >> 1];
        const mx = med(caixas.map(b => (b[0] + b[1]) / 2)), mz = med(caixas.map(b => (b[2] + b[3]) / 2));
        for (const b of caixas) {
          if (Math.hypot((b[0] + b[1]) / 2 - mx, (b[2] + b[3]) / 2 - mz) > 1500) continue;
          x0 = Math.min(x0, b[0]); x1 = Math.max(x1, b[1]); z0 = Math.min(z0, b[2]); z1 = Math.max(z1, b[3]);
        }
      }
      for (const p of extra || []) { x0 = Math.min(x0, p.x - 20); x1 = Math.max(x1, p.x + 20); z0 = Math.min(z0, p.z - 20); z1 = Math.max(z1, p.z + 20); }
      if (!isFinite(x0 + x1 + z0 + z1)) { x0 = -45; x1 = 175; z0 = -45; z1 = 115; }
      x0 -= 4; x1 += 4; z0 -= 4; z1 += 4;
      const spanX = Math.max(60, x1 - x0), spanZ = Math.max(60, z1 - z0);
      S = Math.max(1, Math.ceil(Math.max(spanX, spanZ) / MAXC * 2) / 2);
      W = Math.ceil(spanX / S); H = Math.ceil(spanZ / S);
      GX0 = Math.floor(x0); GZ0 = Math.floor(z0);
      alocar();
      return { W, H, S };
    }

    function construirMapa(raiz, opts = {}) {
      bloq.fill(0); dil.fill(0);
      raiz.updateMatrixWorld(true);
      const marca = (x, z) => { const c = celula(x, z); if (c >= 0) bloq[c] = 1; };
      const IGNORAR = new Set(['water', 'far', 'pavement', 'lampPools', 'floodlights', 'headBeam']);
      const temAvatar = (o) => { for (let p = o; p; p = p.parent) if (p.name && p.name.startsWith('avatar')) return true; return false; };
      const visivelTudo = (o) => { for (let p = o; p; p = p.parent) if (p.visible === false) return false; return true; };
      const tri = (ax, ay, az, bx, by, bz, cx, cy, cz) => {
        const mn = Math.min(ay, by, cy), mx = Math.max(ay, by, cy);
        if (mx < Y0 || mn > Y1) return;
        if (Math.min(mx, Y1) - Math.max(mn, Y0) < ALT_MIN) return;
        const ux = bx - ax, uy = by - ay, uz = bz - az, vx = cx - ax, vy = cy - ay, vz = cz - az;
        const nx = uy * vz - uz * vy, ny = uz * vx - ux * vz, nz = ux * vy - uy * vx, len = Math.hypot(nx, ny, nz);
        if (len < 1e-9 || Math.abs(ny) / len > 0.7) return;
        const d = (x1, y1, z1, x2, y2, z2) => Math.hypot(x2 - x1, y2 - y1, z2 - z1);
        const m = Math.max(d(ax, ay, az, bx, by, bz), d(bx, by, bz, cx, cy, cz), d(cx, cy, cz, ax, ay, az));
        const n = Math.min(300, Math.max(1, Math.ceil(m / (S * 0.5))));
        for (let i = 0; i <= n; i++) for (let j = 0; j <= n - i; j++) {
          const u = i / n, v = j / n, w = 1 - u - v, y = w * ay + u * by + v * cy;
          if (y < Y0 || y > Y1) continue;
          marca(w * ax + u * bx + v * cx, w * az + u * bz + v * cz);
        }
      };
      let nMesh = 0, nTri = 0, nMeshAgua = 0, nInv = 0;
      const M = raiz.matrixWorld.constructor;
      const triangulos = (o, e, cb) => {
        const g = o.geometry, pos = g.attributes.position, idx = g.index;
        const nv = pos.count, P = new Float32Array(nv * 3);
        for (let i = 0; i < nv; i++) {
          const x = pos.getX(i), y = pos.getY(i), z = pos.getZ(i);
          P[i * 3]     = e[0] * x + e[4] * y + e[8] * z + e[12];
          P[i * 3 + 1] = e[1] * x + e[5] * y + e[9] * z + e[13];
          P[i * 3 + 2] = e[2] * x + e[6] * y + e[10] * z + e[14];
        }
        const nt = idx ? idx.count / 3 : nv / 3;
        for (let t = 0; t < nt; t++) {
          const a = idx ? idx.getX(t * 3) : t * 3, b = idx ? idx.getX(t * 3 + 1) : t * 3 + 1, c = idx ? idx.getX(t * 3 + 2) : t * 3 + 2;
          cb(P[a*3], P[a*3+1], P[a*3+2], P[b*3], P[b*3+1], P[b*3+2], P[c*3], P[c*3+1], P[c*3+2]);
        }
        return nt;
      };
      const cadaInstancia = (o, fn) => {
        if (o.isInstancedMesh) {
          const tmp = new M(), mm = new M();
          for (let i = 0; i < o.count; i++) { o.getMatrixAt(i, tmp); mm.multiplyMatrices(o.matrixWorld, tmp); fn(mm.elements); }
        } else fn(o.matrixWorld.elements);
      };
      const meshValido = (o) => o.isMesh && !o.isSkinnedMesh && o.geometry && o.geometry.attributes && o.geometry.attributes.position;

      raiz.traverse(o => {
        if (!meshValido(o)) return;
        if (IGNORAR.has(o.name) || pareceAgua(o) || temAvatar(o)) return;
        const mat = Array.isArray(o.material) ? o.material[0] : o.material;
        const invisivel = !visivelTudo(o) || (mat && (mat.visible === false || mat.colorWrite === false || (mat.transparent && mat.opacity < 0.15)));
        if (invisivel) { if (!opts.invisiveis) return; nInv++; }
        nMesh++;
        cadaInstancia(o, (e) => { nTri += triangulos(o, e, tri); });
      });

      // ---- água e chão ----
      agua.fill(0); aguaY.fill(-Infinity); topo.fill(-Infinity); vazio.fill(0);
      const nomesAgua = new Set();
      raiz.traverse(o => {
        if (!meshValido(o) || !pareceAgua(o) || temAvatar(o) || !visivelTudo(o)) return;
        nMeshAgua++; nomesAgua.add(o.name || '(sem nome)');
        cadaInstancia(o, (e) => triangulos(o, e, (ax, ay, az, bx, by, bz, cx, cy, cz) =>
          rasterizar(ax, ay, az, bx, by, bz, cx, cy, cz, (c, y) => { agua[c] = 1; if (y > aguaY[c]) aguaY[c] = y; })));
      });
      let nAgua0 = 0; for (let c = 0; c < W * H; c++) nAgua0 += agua[c];

      const SEM_CHAO = new Set(['far', 'lampPools', 'floodlights', 'headBeam']);
      raiz.traverse(o => {
        if (!meshValido(o) || pareceAgua(o) || SEM_CHAO.has(o.name) || temAvatar(o) || !visivelTudo(o)) return;
        const mat = Array.isArray(o.material) ? o.material[0] : o.material;
        if (mat && mat.transparent && mat.opacity < 0.15) return;
        cadaInstancia(o, (e) => triangulos(o, e, (ax, ay, az, bx, by, bz, cx, cy, cz) => {
          if (Math.min(ay, by, cy) > 1.0) return;
          const ux = bx - ax, uy = by - ay, uz = bz - az, vx = cx - ax, vy = cy - ay, vz = cz - az;
          const nx = uy * vz - uz * vy, ny = uz * vx - ux * vz, nz = ux * vy - uy * vx, len = Math.hypot(nx, ny, nz);
          if (len < 1e-9 || Math.abs(ny) / len < 0.7) return;
          rasterizar(ax, ay, az, bx, by, bz, cx, cy, cz, (c, y) => { if (y <= 1.0 && y > topo[c]) topo[c] = y; });
        }));
      });
      let nChao = 0; for (let c = 0; c < W * H; c++) if (topo[c] > -Infinity) nChao++;
      const chaoOk = nChao > 0.2 * W * H;

      for (let r = 0; r < H; r++) for (let k = 0; k < W; k++) {
        const c = r * W + k;
        if (!agua[c]) continue;
        if (topo[c] > aguaY[c] - FOLGA_CHAO) agua[c] = 0;
        else if (GZ0 + (r + 0.5) * S < AGUA_Z_MIN) agua[c] = 0;
      }
      let nAgua = 0; for (let c = 0; c < W * H; c++) nAgua += agua[c];
      let modoAgua = `cena (${nAgua} de ${nAgua0} células; ${[...nomesAgua].slice(0, 3).join(', ') || 'nenhum mesh'})`;
      if (nAgua > 0.6 * W * H) { agua.fill(0); nAgua = 0; modoAgua = 'ignorada (cobria o mapa quase todo)'; }
      if (nAgua === 0) {
        if (chaoOk) modoAgua += ' → vou pelo chão'; else { aguaPorZ(); modoAgua = 'corte Z (sem água nem chão detetados)'; }
      } else if (MARGEM_AGUA > 0) {
        const src = agua.slice();
        for (let r = 0; r < H; r++) for (let k = 0; k < W; k++) if (src[r * W + k])
          for (let dr = -MARGEM_AGUA; dr <= MARGEM_AGUA; dr++) for (let dk = -MARGEM_AGUA; dk <= MARGEM_AGUA; dk++) {
            const rr = r + dr, kk = k + dk;
            if (rr >= 0 && rr < H && kk >= 0 && kk < W) agua[rr * W + kk] = 1;
          }
      }
      let modoChao;
      if (chaoOk) {
        for (let c = 0; c < W * H; c++) if (topo[c] === -Infinity && !agua[c]) { vazio[c] = 1; bloq[c] = 1; }
        modoChao = `${Math.round(100 * nChao / (W * H))}% do mapa tem chão`;
      } else modoChao = 'chão não detetado (ignorado)';

      const RAIO = Math.max(1, Math.round(2 / S));
      for (let r = 0; r < H; r++) for (let k = 0; k < W; k++) if (bloq[r * W + k])
        for (let dr = -RAIO; dr <= RAIO; dr++) for (let dk = -RAIO; dk <= RAIO; dk++) {
          const rr = r + dr, kk = k + dk;
          if (rr >= 0 && rr < H && kk >= 0 && kk < W) dil[rr * W + kk] = 1;
        }
      return { nMesh, nTri, nMeshAgua, modoAgua, modoChao, nInv };
    }

    // ---------- caminhos ----------
    const DIRS = [[1, 0, 1], [-1, 0, 1], [0, 1, 1], [0, -1, 1], [1, 1, 1.4142], [1, -1, 1.4142], [-1, 1, 1.4142], [-1, -1, 1.4142]];

    function livrePerto(c, raio = 6) {
      if (livre(c)) return c;
      if (c < 0) return -1;
      const r0 = (c / W) | 0, k0 = c % W;
      for (let rad = 1; rad <= raio; rad++)
        for (let dr = -rad; dr <= rad; dr++) for (let dk = -rad; dk <= rad; dk++) {
          if (Math.max(Math.abs(dr), Math.abs(dk)) !== rad) continue;
          const rr = r0 + dr, kk = k0 + dk;
          if (rr >= 0 && rr < H && kk >= 0 && kk < W && livre(rr * W + kk)) return rr * W + kk;
        }
      return -1;
    }

    function linhaLivre(ax, az, bx, bz) {
      const d = Math.hypot(bx - ax, bz - az), n = Math.max(1, Math.ceil(d / 0.4));
      for (let i = 0; i <= n; i++) if (!livre(celula(ax + (bx - ax) * i / n, az + (bz - az) * i / n))) return false;
      return true;
    }

    let bufN = 0, bGs, bDe, bFe, bGv, bGen = 0;
    function planearBase(x0, z0, x1, z1) {
      const s = livrePerto(celula(x0, z0)), g = livrePerto(celula(x1, z1));
      if (s < 0 || g < 0) return null;
      if (bufN !== W * H) { bufN = W * H; bGs = new Float32Array(bufN); bDe = new Int32Array(bufN); bFe = new Uint32Array(bufN); bGv = new Uint32Array(bufN); bGen = 0; }
      const gen = ++bGen, gs = bGs, de = bDe, fe = bFe, gv = bGv;
      const gx = g % W, gr = (g / W) | 0;
      const heur = (c) => { const dx = Math.abs((c % W) - gx), dz = Math.abs(((c / W) | 0) - gr); return (dx + dz) + (1.4142 - 2) * Math.min(dx, dz); };
      const hf = [], hc = [];
      const push = (f, c) => {
        let i = hf.length; hf.push(f); hc.push(c);
        while (i > 0) { const p = (i - 1) >> 1; if (hf[p] <= f) break; hf[i] = hf[p]; hc[i] = hc[p]; i = p; }
        hf[i] = f; hc[i] = c;
      };
      const pop = () => {
        const c = hc[0], lf = hf.pop(), lc = hc.pop();
        if (hf.length) {
          let i = 0;
          for (;;) {
            let l = 2 * i + 1; if (l >= hf.length) break;
            if (l + 1 < hf.length && hf[l + 1] < hf[l]) l++;
            if (hf[l] >= lf) break;
            hf[i] = hf[l]; hc[i] = hc[l]; i = l;
          }
          hf[i] = lf; hc[i] = lc;
        }
        return c;
      };
      gs[s] = 0; gv[s] = gen; de[s] = -1; push(heur(s), s);
      let achou = false;
      while (hf.length) {
        const c = pop();
        if (fe[c] === gen) continue; fe[c] = gen;
        if (c === g) { achou = true; break; }
        const r = (c / W) | 0, k = c % W;
        for (const [dk, dr, custo] of DIRS) {
          const rr = r + dr, kk = k + dk;
          if (rr < 0 || rr >= H || kk < 0 || kk >= W) continue;
          const n = rr * W + kk;
          if (fe[n] === gen || !livre(n)) continue;
          if (dk && dr && (!livre(r * W + kk) || !livre(rr * W + k))) continue;
          const ng = gs[c] + custo;
          if (ng < (gv[n] === gen ? gs[n] : Infinity)) { gs[n] = ng; gv[n] = gen; de[n] = c; push(ng + heur(n), n); }
        }
      }
      if (!achou) return null;
      const cells = []; for (let c = g; c !== -1; c = de[c]) cells.push(c);
      cells.reverse();
      const pts = cells.map(centro);
      pts[0] = { x: x0, z: z0 };
      const out = [pts[0]];
      let i = 0;
      while (i < pts.length - 1) {
        let j = pts.length - 1;
        while (j > i + 1 && !linhaLivre(pts[i].x, pts[i].z, pts[j].x, pts[j].z)) j--;
        out.push(pts[j]); i = j;
      }
      return out;
    }
    // ==CORE_END==

    // ---------- memória mínima: por onde já passaste (a pé ou de carro) é livre ----------
    const KB = 100000, KO = 50000;
    const chave = (x, z) => (Math.floor(x) + KO) * KB + (Math.floor(z) + KO);
    const chaveXZ = (k) => ({ x: Math.floor(k / KB) - KO + 0.5, z: (k % KB) - KO + 0.5 });
    const memLiv = new Set(); let memSujo = false;
    const CHAVE_LS = 'passeio_corrida_livre_v1:' + location.host;
    function aprenderM(x, z) {
      const c = celula(x, z); if (c < 0 || agua[c]) return;
      const k = chave(x, z); if (barr[c]) barr[c] = 0;
      if (!memLiv.has(k)) { memLiv.add(k); memSujo = true; }
      liv[c] = 1;
    }
    function reaplicarMemoria() {
      liv.fill(0);
      for (const k of memLiv) { const p = chaveXZ(k), c = celula(p.x, p.z); if (c >= 0 && !agua[c]) liv[c] = 1; }
    }
    function salvarLocal() { try { localStorage.setItem(CHAVE_LS, JSON.stringify([...memLiv].slice(-30000))); return true; } catch { return false; } }
    try { const a = JSON.parse(localStorage.getItem(CHAVE_LS) || '[]'); if (Array.isArray(a)) a.forEach(k => { if (Number.isFinite(k)) memLiv.add(k); }); } catch {}

    // ---------- quem sou eu (o carro é o meu avatar) ----------
    const euAv = () => avatares().find(a => a.uuid === $('coEu').value);
    function preencherEu() {
      const antes = $('coEu').value;
      $('coEu').textContent = '';
      avatares().sort((a, b) => nomeAv(a).localeCompare(nomeAv(b))).forEach(a => {
        const o = document.createElement('option'); o.value = a.uuid; o.textContent = nomeAv(a); $('coEu').append(o);
      });
      const meu = avatares().find(a => a.uuid === antes) || (meuNome && avatares().find(a => nomeAv(a) === meuNome));
      if (meu) $('coEu').value = meu.uuid;
    }

    // ---------- minimapa (com zoom) ----------
    const ctx = $('coMapa').getContext('2d');
    const off = document.createElement('canvas'), octx = off.getContext('2d');
    let img = null, imgT = 0;
    let zoom = 1, seguir = true, vcx = 0, vcz = 0;
    const VW = 250, VH = 190;
    function novaImagem() { off.width = W; off.height = H; img = octx.createImageData(W, H); imgT = 0; }
    novaImagem();
    function prepararGrelha() { const eu = euAv(); calcularGrelha(cena, eu ? [mundoXZ(eu)] : []); novaImagem(); }
    const px = (x) => (x - GX0) / S, pz = (z) => (z - GZ0) / S;
    const escMapa = () => Math.min(VW / W, VH / H) * zoom;
    function pintar() {
      const d = img.data;
      for (let c = 0; c < W * H; c++) {
        const o = c * 4; let r, g, b;
        if (agua[c]) { r = 150; g = 190; b = 230; }
        else if (barr[c]) { r = 235; g = 130; b = 50; }
        else if (vazio[c] && !liv[c]) { r = 175; g = 180; b = 200; }
        else if (dil[c] && liv[c]) { r = 200; g = 235; b = 190; }
        else if (dil[c]) { r = 80; g = 80; b = 80; }
        else { r = 255; g = 248; b = 234; }
        d[o] = r; d[o + 1] = g; d[o + 2] = b; d[o + 3] = 255;
      }
      octx.putImageData(img, 0, 0);
    }
    function desenhar() {
      if (Date.now() - imgT > 1000) { imgT = Date.now(); pintar(); }
      const sc = escMapa(), u = 1 / sc, eu = euAv();
      if (zoom <= 1) { vcx = W / 2; vcz = H / 2; }
      else if (seguir && eu && eu.parent) { const p = mundoXZ(eu); vcx = px(p.x); vcz = pz(p.z); }
      ctx.setTransform(1, 0, 0, 1, 0, 0); ctx.fillStyle = '#fff'; ctx.fillRect(0, 0, VW, VH);
      ctx.setTransform(sc, 0, 0, sc, VW / 2 - vcx * sc, VH / 2 - vcz * sc);
      ctx.imageSmoothingEnabled = sc < 1;
      ctx.drawImage(off, 0, 0);
      avatares().forEach(a => { if (a === eu) return; const p = mundoXZ(a); ctx.fillStyle = '#cc092f'; ctx.fillRect(px(p.x) - 2 * u, pz(p.z) - 2 * u, 4 * u, 4 * u); });
      if (eu) { const p = mundoXZ(eu); ctx.fillStyle = '#1f6fc4'; ctx.strokeStyle = '#fff'; ctx.lineWidth = u; ctx.beginPath(); ctx.arc(px(p.x), pz(p.z), 5 * u, 0, 7); ctx.fill(); ctx.stroke(); }
      ctx.setTransform(1, 0, 0, 1, 0, 0);
    }
    const setZoom = (z) => { zoom = Math.min(12, Math.max(1, z)); desenhar(); };
    $('zMais').onclick = () => setZoom(zoom * 1.5);
    $('zMenos').onclick = () => setZoom(zoom / 1.5);
    $('zSeg').onclick = () => { seguir = true; if (zoom === 1) setZoom(3); else desenhar(); };
    $('coMapa').addEventListener('wheel', (e) => { e.preventDefault(); e.stopPropagation(); setZoom(zoom * (e.deltaY < 0 ? 1.25 : 0.8)); }, { passive: false });
    let arr = null;
    $('coMapa').addEventListener('pointerdown', (e) => { arr = { x: e.clientX, y: e.clientY }; $('coMapa').setPointerCapture(e.pointerId); });
    $('coMapa').addEventListener('pointermove', (e) => {
      if (!arr || zoom <= 1) return;
      const k = VW / $('coMapa').getBoundingClientRect().width, sc = escMapa();
      vcx -= (e.clientX - arr.x) * k / sc; vcz -= (e.clientY - arr.y) * k / sc; arr = { x: e.clientX, y: e.clientY };
      seguir = false; desenhar();
    });
    $('coMapa').addEventListener('pointerup', () => { arr = null; });
    $('coMapa').addEventListener('dblclick', () => { seguir = true; desenhar(); });

    // ---------- ler cena / detetar-me ----------
    const foraDaGrelha = (x, z) => celula(x, z) < 0;
    const txtInfo = (info, t0) => `Mapa feito em ${Date.now() - t0} ms (${info.nMesh} meshes). Água: ${info.modoAgua}. Chão: ${info.modoChao}. Grelha ${W}×${H}${S > 1 ? ' (' + S + ' u/célula)' : ''}.`;
    let ultimoBuild = 0, reconstruindo = false, ultimaPos = null, ultimoRecap = 0, recapturando = false;
    function reconstruir(motivo) {
      if (!cena || reconstruindo) return;
      reconstruindo = true;
      try {
        prepararGrelha();
        const t0 = Date.now(); const info = construirMapa(cena, { invisiveis: true });
        ultimaRaiz = cena; reaplicarMemoria(); ultimoBuild = Date.now();
        st(`Mapa atualizado (${motivo}). ` + txtInfo(info, t0)); desenhar();
      } finally { reconstruindo = false; }
    }
    async function lerCena(forcar) {
      $('coScan').disabled = true; st('A ler a cena… (mantém a aba visível)');
      await capturarCena();
      $('coScan').disabled = false;
      if (!cena) { st('Não li a cena. Tenta outra vez com o jogo visível.'); return false; }
      if (forcar || cena !== ultimaRaiz) {
        prepararGrelha();
        const t0 = Date.now(); const info = construirMapa(cena, { invisiveis: true }); ultimaRaiz = cena; reaplicarMemoria(); ultimoBuild = Date.now();
        st(txtInfo(info, t0));
      } else st('Cena atualizada.');
      preencherEu();
      const eu = euAv();
      if (eu) { meuNome = nomeAv(eu); ultimaPos = mundoXZ(eu); }
      desenhar();
      return true;
    }
    $('coEu').onchange = () => { const a = euAv(); if (a) meuNome = nomeAv(a); };
    $('coDet').onclick = async () => {
      if (!cena && !(await lerCena(false))) return;
      st('Conduz uns metros agora (4 s)… vou ver qual avatar se mexe mais.');
      const lista = avatares(), ini = lista.map(a => mundoXZ(a)), acum = lista.map(() => 0);
      let ant = ini;
      for (let i = 0; i < 20; i++) {
        await sleep(200);
        lista.forEach((a, k) => { if (!a.parent) return; const p = mundoXZ(a); acum[k] += Math.hypot(p.x - ant[k].x, p.z - ant[k].z); ant[k] = p; });
      }
      const ord = lista.map((a, k) => ({ a, d: acum[k] })).sort((x, y) => y.d - x.d);
      if (!ord.length || ord[0].d < 1) { st('Ninguém se mexeu. Anda um pouco e tenta outra vez.'); return; }
      $('coEu').value = ord[0].a.uuid; meuNome = nomeAv(ord[0].a);
      st('Deve ser: ' + nomeAv(ord[0].a) + ` (andou ${ord[0].d.toFixed(1)}).`);
      desenhar();
    };

    // ---------- teclas (W/A/S/D simuladas) ----------
    const TECLAS = { w: ['w', 'KeyW', 87], a: ['a', 'KeyA', 65], s: ['s', 'KeyS', 83], d: ['d', 'KeyD', 68] };
    const premidas = new Set();
    function enviarTecla(tipo, t) {
      const [key, code, kc] = TECLAS[t];
      const ev = new KeyboardEvent(tipo, { key, code, keyCode: kc, which: kc, bubbles: true, cancelable: true, composed: true });
      try { Object.defineProperty(ev, 'keyCode', { get: () => kc }); Object.defineProperty(ev, 'which', { get: () => kc }); } catch {}
      const ae = document.activeElement;
      const alvoEv = (ae && ae !== document.body && ae !== host && !/^(INPUT|TEXTAREA|SELECT)$/.test(ae.tagName)) ? ae : document.body;
      alvoEv.dispatchEvent(ev);
    }
    function setTeclas(novas) {
      for (const t of [...premidas]) if (!novas.has(t)) { enviarTecla('keyup', t); premidas.delete(t); }
      for (const t of novas) if (!premidas.has(t)) { enviarTecla('keydown', t); premidas.add(t); }
    }
    const soltar = () => setTeclas(new Set());

    // ---------- tarefas periódicas ----------
    let calibrandoVol = false;
    timersC.push(
      setInterval(() => {                                // só desenha com o app Corrida aberto no telefone
        if (!vivo || !cena || !noTelefone || modo !== 'corrida') return;
        if (!$('coEu').options.length) preencherEu();
        desenhar();
      }, 250),
      setInterval(() => {                                // mantém o mapa atualizado quando mudas de sítio (nunca durante a corrida)
        if (!vivo || !cena || reconstruindo || recapturando || calibrandoVol || corr.ativa) return;
        if (!noTelefone || modo !== 'corrida') return;   // (só trabalha quando estás a usar a Corrida)
        const agora = Date.now(), eu = euAv();
        if (!eu || !eu.parent) {
          if (agora - ultimoRecap > 4000) {
            recapturando = true; ultimoRecap = agora;
            capturarCena().then(() => { recapturando = false; preencherEu(); if (vivo && cena && euAv()) reconstruir('cena nova'); });
          }
          return;
        }
        const p = mundoXZ(eu);
        if (ultimaPos && Math.hypot(p.x - ultimaPos.x, p.z - ultimaPos.z) > 25) { ultimaPos = p; reconstruir('mudaste de sítio'); return; }
        ultimaPos = p;
        if (foraDaGrelha(p.x, p.z)) reconstruir('estás fora da zona lida');
      }, 1000),
      setInterval(() => { if (vivo && memSujo && salvarLocal()) memSujo = false; }, 20000)
    );

    // ---------- Corrida ----------
    const CHAVE_COR = 'passeio_corrida_v1:' + location.host, CHAVE_COR_CAL = 'passeio_corrida_cal_v1:' + location.host;
    const corr = { ativa: false, pts: [], rota: [], alvos: [], base: 0, idx: 0, wpAtual: 0, volta: 1, voltas: 1, sinal: 0, taxa: 0,
      pausaAte: 0, raf: 0, hist: [], rumo: null, semMov: 0, reAte: 0, reLado: 'a', nRe: 0, ultReplan: 0, ultMsg: 0, timer: 0,
      ultS: 0, ultBate: 0, ultFreio: 0, giroDesde: 0, speed: 0 };
    try { const g = JSON.parse(localStorage.getItem(CHAVE_COR) || '[]'); if (Array.isArray(g)) g.slice(0, 500).forEach(p => { if (p && Number.isFinite(p.x) && Number.isFinite(p.z)) corr.pts.push({ x: p.x, z: p.z }); }); } catch {}
    try { const c = JSON.parse(localStorage.getItem(CHAVE_COR_CAL) || 'null'); if (c && (c.sinal === 1 || c.sinal === -1)) { corr.sinal = c.sinal; corr.taxa = +c.taxa || 0; } } catch {}
    const salvarCor = () => { try { localStorage.setItem(CHAVE_COR, JSON.stringify(corr.pts)); } catch {} };
    const wrapA = (a) => Math.atan2(Math.sin(a), Math.cos(a));
    const clampN = (v, a, b) => Math.max(a, Math.min(b, v));

    const infoCor = () => {
      const el = $('coInfo'); if (!el) return;
      el.textContent = corr.pts.length + ' ponto(s)' + (corr.sinal ? ' · volante calibrado' : ' · volante por calibrar') +
        (corr.ativa ? ` · a correr (ponto ${Math.min(corr.base + corr.wpAtual + 1, corr.base + corr.alvos.length)}/${corr.base + corr.alvos.length}, volta ${corr.volta}/${corr.voltas})` : '');
    };
    infoCor();

    const objCarro = () => { const e = euAv(); return e && e.parent ? e : null; };

    // ---- marcar pontos no minimapa ----
    function adicionarPonto(x, z) {
      const c = celula(x, z); if (c < 0) { st('Corrida: ponto fora do mapa.'); return false; }
      const f = livrePerto(c, 4); if (f < 0) { st('Corrida: aí não dá para passar (obstáculo ou água).'); return false; }
      const p = centro(f), u = corr.pts[corr.pts.length - 1];
      if (u && Math.hypot(u.x - p.x, u.z - p.z) < 2) return false;
      corr.pts.push(p); salvarCor(); infoCor(); desenhar(); return true;
    }
    {
      const cv = $('coMapa'); let dn = null;
      cv.addEventListener('pointerdown', (e) => { dn = { x: e.clientX, y: e.clientY }; });
      cv.addEventListener('pointerup', (e) => {
        if (!dn) return; const moved = Math.hypot(e.clientX - dn.x, e.clientY - dn.y); dn = null;
        if (moved > 5 || !$('coMarcar').checked || corr.ativa) return;
        const rc = cv.getBoundingClientRect(), k = VW / rc.width, sc = escMapa();
        const gx = ((e.clientX - rc.left) * k - VW / 2) / sc + vcx, gz = ((e.clientY - rc.top) * k - VH / 2) / sc + vcz;
        adicionarPonto(GX0 + gx * S, GZ0 + gz * S);
      });
    }
    $('coGuardar').onclick = () => {
      $('coMarcar').checked = false; $('coGravar').checked = false; salvarCor(); infoCor(); desenhar();
      st(`Corrida: ${corr.pts.length} ponto(s) guardados. Já não marco mais pontos. Calibra o volante e inicia.`);
    };
    $('coUndo').onclick = () => { corr.pts.pop(); salvarCor(); infoCor(); desenhar(); };
    $('coLimpar').onclick = () => { corr.pts.length = 0; corr.rota = []; salvarCor(); infoCor(); desenhar(); };
    $('coScan').onclick = async () => { if (corr.ativa) { st('Corrida: pára a corrida antes de escanear.'); return; } await lerCena(true); infoCor(); };
    $('coGravar').onchange = () => {
      if ($('coGravar').checked) { corr.pts.length = 0; $('coMarcar').checked = false; st('Corrida: a gravar. Conduz o percurso; desliga a gravação no fim.'); }
      else { salvarCor(); st(`Corrida: gravados ${corr.pts.length} pontos.`); }
      infoCor(); desenhar();
    };
    corr.timer = setInterval(() => {                     // gravação do percurso (e aprende que por onde passaste é livre)
      if (!vivo || !cena || !$('coGravar').checked || corr.ativa) return;
      const me = objCarro(); if (!me) return;
      const p = mundoXZ(me); aprenderM(p.x, p.z);
      const u = corr.pts[corr.pts.length - 1];
      if (!u || Math.hypot(u.x - p.x, u.z - p.z) >= 12) { corr.pts.push({ x: +p.x.toFixed(1), z: +p.z.toFixed(1) }); salvarCor(); infoCor(); }
    }, 300);

    // ---- planear a rota ----
    function planearRota(origem, desde = 0) {
      if (!corr.pts.length) return { erro: 'sem pontos marcados.' };
      const R = Math.max(1, Math.round(num('coMargem', 3) / S));
      const dil0 = dil, dil2 = new Uint8Array(W * H);
      for (let r = 0; r < H; r++) for (let k = 0; k < W; k++) if (bloq[r * W + k])
        for (let dr = -R; dr <= R; dr++) { const rr = r + dr; if (rr < 0 || rr >= H) continue; for (let dk = -R; dk <= R; dk++) { const kk = k + dk; if (kk >= 0 && kk < W) dil2[rr * W + kk] = 1; } }
      dil = dil2;
      let apertado = 0;
      try {
        const seg = (a, b) => {
          let r = planearBase(a.x, a.z, b.x, b.z);
          if (!r) { folga = true; try { r = planearBase(a.x, a.z, b.x, b.z); } finally { folga = false; } if (r) apertado++; }
          return r;
        };
        const circ = $('coCirc').checked && corr.pts.length > 1;
        const alvos = (circ && desde >= corr.pts.length) ? [corr.pts[0]] : corr.pts.slice(Math.min(desde, corr.pts.length - 1));
        if (circ && desde < corr.pts.length) alvos.push(corr.pts[0]);
        const rota = []; let ant = origem;
        for (let i = 0; i < alvos.length; i++) {
          const s = seg(ant, alvos[i]); if (!s) return { erro: `não há caminho até ao ponto ${desde + i + 1}.` };
          for (let j = rota.length ? 1 : 0; j < s.length; j++) rota.push(s[j]);
          ant = alvos[i];
        }
        if (rota.length < 2) return { erro: 'rota demasiado curta.' };
        const suave = [rota[0]];
        for (let i = 1; i < rota.length - 1; i++) {
          const p0 = rota[i - 1], p1 = rota[i], p2 = rota[i + 1];
          const l1 = Math.hypot(p1.x - p0.x, p1.z - p0.z), l2 = Math.hypot(p2.x - p1.x, p2.z - p1.z);
          if (l1 < 0.5 || l2 < 0.5) { suave.push(p1); continue; }
          const t = Math.min(6, l1 * 0.4, l2 * 0.4);
          const a = { x: p1.x + (p0.x - p1.x) / l1 * t, z: p1.z + (p0.z - p1.z) / l1 * t }, b = { x: p1.x + (p2.x - p1.x) / l2 * t, z: p1.z + (p2.z - p1.z) / l2 * t };
          if (linhaLivre(a.x, a.z, b.x, b.z)) suave.push(a, b); else suave.push(p1);
        }
        suave.push(rota[rota.length - 1]);
        return { rota: suave, alvos, apertado, base: desde };
      } finally { dil = dil0; }
    }
    function replanejar(p, desde = 0) {
      const r = planearRota(p, desde);
      if (r.erro) { st('Corrida: ' + r.erro); return false; }
      corr.rota = r.rota; corr.alvos = r.alvos; corr.base = r.base || 0; corr.idx = 0; corr.wpAtual = 0; corr.ultReplan = Date.now();
      st(`Corrida: rota com ${r.rota.length} pontos${r.apertado ? ` (${r.apertado} troço(s) apertado(s): passa mais perto das paredes)` : ''}.`);
      return true;
    }
    function pontoAdiante(R, i, t, dist) {
      let resto = dist, A = { x: R[i].x + ((R[i + 1] || R[i]).x - R[i].x) * t, z: R[i].z + ((R[i + 1] || R[i]).z - R[i].z) * t };
      for (let j = i; j < R.length - 1; j++) {
        const B = R[j + 1], L = Math.hypot(B.x - A.x, B.z - A.z);
        if (L >= resto) { const f = L ? resto / L : 0; return { x: A.x + (B.x - A.x) * f, z: A.z + (B.z - A.z) * f, fim: false }; }
        resto -= L; A = B;
      }
      const U = R[R.length - 1]; return { x: U.x, z: U.z, fim: true };
    }

    // ---- calibrar o volante ----
    $('coCal').onclick = async () => {
      if (corr.ativa || calibrandoVol) return;
      if (!cena && !(await lerCena(false))) return;
      const me = objCarro(); if (!me) { st('Corrida: não encontro o teu avatar (escolhe quem és em "Eu" ou carrega em Detetar-me).'); return; }
      calibrandoVol = true; correndo = true; soltar();
      try {
        st('Corrida: a calibrar o volante (o carro vai andar uns segundos)…');
        const amostra = () => { const p = mundoXZ(me); return { x: p.x, z: p.z, t: Date.now() }; };
        setTeclas(new Set(['w'])); await sleep(900); const a = amostra(); await sleep(500); const b = amostra();
        setTeclas(new Set(['w', 'd'])); await sleep(250); const c = amostra(); await sleep(500); const d = amostra();
        setTeclas(new Set(['s'])); await sleep(1300); soltar();
        if (Math.hypot(b.x - a.x, b.z - a.z) < 1 || Math.hypot(d.x - c.x, d.z - c.z) < 1) { st('Corrida: o carro quase não andou com o W. Estás dentro do carro?'); return; }
        const h1 = Math.atan2(b.z - a.z, b.x - a.x), h2 = Math.atan2(d.z - c.z, d.x - c.x), dth = wrapA(h2 - h1), dt = ((c.t + d.t) / 2 - (a.t + b.t) / 2) / 1000;
        if (Math.abs(dth) < 0.08) { st('Corrida: o D não fez o carro virar. Tenta com mais espaço ou acelera mais.'); return; }
        corr.sinal = dth > 0 ? 1 : -1; corr.taxa = Math.abs(dth) / Math.max(0.2, dt);
        try { localStorage.setItem(CHAVE_COR_CAL, JSON.stringify({ sinal: corr.sinal, taxa: corr.taxa })); } catch {}
        st(`Corrida: volante calibrado (D vira ${corr.sinal > 0 ? 'no sentido positivo' : 'no sentido negativo'}, ~${corr.taxa.toFixed(1)} rad/s).`);
      } finally { soltar(); calibrandoVol = false; correndo = corr.ativa; infoCor(); refrescar(); }
    };

    // ---- evitar outros avatares (pontos vermelhos) ----
    let avCache = [], avCacheT = 0;
    function evitar(p, speed) {
      const out = { desvio: 0, vMax: Infinity, travar: false };
      if (corr.rumo == null) return out;
      const agora = Date.now();
      if (agora - avCacheT > 150) { avCacheT = agora; avCache = avatares(); }
      const eu = objCarro(), alcance = 8 + speed * 0.6, R = 4;
      for (const a of avCache) {
        if (a === eu || !a.parent || (meuNome && nomeAv(a) === meuNome)) continue;
        const q = mundoXZ(a), dx = q.x - p.x, dz = q.z - p.z, d = Math.hypot(dx, dz);
        if (d > alcance || d < 2.5) continue;
        const rel = wrapA(Math.atan2(dz, dx) - corr.rumo);
        if (Math.abs(rel) > 1.4) continue;
        const lat = Math.abs(Math.sin(rel)) * d;
        if (lat > R) continue;
        const forca = clampN((R - lat) / R, 0, 1) * clampN((alcance - d) / alcance * 1.5, 0.3, 1);
        out.desvio += (rel > 0 ? -1 : 1) * 1.0 * forca;
        if (Math.abs(rel) < 0.5 && lat < 2 && d < 12) {
          out.vMax = Math.min(out.vMax, Math.max(18, (d - 3) * 3));
          if (d < 3.5 && speed > 6) out.travar = true;
        }
      }
      out.desvio = clampN(out.desvio, -0.9, 0.9);
      return out;
    }

    // ---- condução ----
    function terminarCorrida(msg) {
      corr.ativa = false; if (corr.raf) cancelAnimationFrame(corr.raf); corr.raf = 0;
      correndo = false; refrescar();                      // o bot retoma o que estava ligado
      setTeclas(new Set(['s'])); setTimeout(() => { if (!corr.ativa) soltar(); }, 700);
      $('coGo').textContent = '4) ▶ Iniciar corrida'; $('coGo').className = 'btn g';
      if (msg) st(msg); infoCor(); desenhar();
    }
    function corridaLoop() {
      if (!corr.ativa) return;
      corr.raf = requestAnimationFrame(corridaLoop);
      const agora = Date.now(), me = objCarro();
      if (!me || !me.parent) { soltar(); return; }
      const p = mundoXZ(me); ultimaPos = p;
      const H_ = corr.hist; H_.push({ t: agora, x: p.x, z: p.z }); while (H_.length && agora - H_[0].t > 500) H_.shift();
      if (agora < corr.pausaAte) { soltar(); return; }
      const o = H_[0], dtv = (agora - o.t) / 1000;
      const speed = dtv > 0.15 ? Math.hypot(p.x - o.x, p.z - o.z) / dtv : (corr.speed || 0);
      corr.speed = speed;
      if (speed > 1.5 && dtv > 0.15) corr.rumo = Math.atan2(p.z - o.z, p.x - o.x);

      const i3 = H_.find(q => agora - q.t <= 330);
      const mov3 = i3 && agora - i3.t > 260 ? Math.hypot(p.x - i3.x, p.z - i3.z) : Infinity;
      if ($('coPancada').checked && agora >= corr.reAte && speed > 6 && mov3 < 0.5 && agora - corr.ultBate > 1500 && agora - corr.ultFreio > 800) {
        corr.ultBate = agora; corr.nRe++;
        if (corr.nRe > 10) { terminarCorrida('Corrida: bati demasiadas vezes. Parei.'); return; }
        corr.reAte = agora + 700; corr.reLado = (corr.ultS > 0 ? 'a' : 'd');
        st(`Corrida: bati (${corr.nRe}x), marcha-atrás já.`); return;
      }

      const R = corr.rota;
      let melhorD = Infinity, mi = corr.idx, mt = 0;
      for (let i = corr.idx; i < Math.min(R.length - 1, corr.idx + 15); i++) {
        const a = R[i], b = R[i + 1], abx = b.x - a.x, abz = b.z - a.z, L2 = abx * abx + abz * abz || 1e-9;
        const t = clampN(((p.x - a.x) * abx + (p.z - a.z) * abz) / L2, 0, 1), d = Math.hypot(p.x - (a.x + abx * t), p.z - (a.z + abz * t));
        if (d < melhorD) { melhorD = d; mi = i; mt = t; }
      }
      corr.idx = mi;

      const wp = corr.alvos[corr.wpAtual];
      if (wp && Math.hypot(p.x - wp.x, p.z - wp.z) < Math.max(6, speed * 0.35)) { corr.wpAtual++; infoCor(); }
      const U = R[R.length - 1], dFim = Math.hypot(p.x - U.x, p.z - U.z);
      if (corr.wpAtual >= corr.alvos.length || (mi >= R.length - 2 && dFim < 5)) {
        if (corr.volta < corr.voltas && $('coCirc').checked) { corr.volta++; st(`Corrida: volta ${corr.volta}/${corr.voltas}.`); if (!replanejar(p)) terminarCorrida('Corrida: não consegui planear a volta.'); return; }
        terminarCorrida('Corrida concluída.'); return;
      }
      if (melhorD > Math.max(12, speed * 0.6) && agora - corr.ultReplan > 3000) { st('Corrida: saí da rota, replaneio.'); if (!replanejar(p, corr.base + corr.wpAtual)) terminarCorrida('Corrida: não consegui replanear.'); return; }

      if (agora < corr.reAte) { setTeclas(new Set(['s', corr.reLado])); return; }
      if (corr.reAte && agora >= corr.reAte) { corr.reAte = 0; if (!replanejar(p, corr.base + corr.wpAtual)) { terminarCorrida('Corrida: não consegui replanear.'); return; } }

      const Ld = clampN(3 + speed * 0.45, 5, 18), alvoP = pontoAdiante(R, mi, mt, Ld);
      const eRota = corr.rumo == null ? 0 : wrapA(Math.atan2(alvoP.z - p.z, alvoP.x - p.x) - corr.rumo);
      const av = $('coEvitar').checked ? evitar(p, speed) : { desvio: 0, vMax: Infinity, travar: false };
      const e = eRota + av.desvio, s = e * corr.sinal;
      corr.ultS = s;
      if (Math.abs(eRota) > 0.9 && speed > 2) { if (!corr.giroDesde) corr.giroDesde = agora; } else corr.giroDesde = 0;
      if (corr.giroDesde && agora - corr.giroDesde > 5000) {
        corr.giroDesde = 0; st('Corrida: andava às voltas, replaneio.');
        if (!replanejar(p, corr.base + corr.wpAtual)) terminarCorrida('Corrida: não consegui replanear.');
        return;
      }
      const c = Math.max(5, speed * 0.5); let maxT = 0, hAnt = null;
      for (let k = 0; k < 4; k++) {
        const a = pontoAdiante(R, mi, mt, k * c), b = pontoAdiante(R, mi, mt, (k + 1) * c);
        const h = Math.atan2(b.z - a.z, b.x - a.x); if (hAnt != null) maxT = Math.max(maxT, Math.abs(wrapA(h - hAnt))); hAnt = h;
      }
      const vMax = num('coVmax', 30), vCur = Math.min(vMax, num('coVcur', 12));
      let vAlvo = vCur + (vMax - vCur) * clampN(1 - maxT / 1.0, 0, 1);
      if (mi >= R.length - 4) vAlvo = Math.min(vAlvo, Math.max(4, dFim * 0.7));
      if (Math.abs(e) > 1.2 && speed > 6) vAlvo = Math.min(vAlvo, vCur * 0.6);
      if (av.vMax < Infinity) vAlvo = Math.min(vAlvo, av.vMax);
      if (corr.giroDesde && agora - corr.giroDesde > 1500) vAlvo = Math.min(vAlvo, 5);

      let wOn = true, sOn = false;
      if (speed > vAlvo + 3) { wOn = false; sOn = speed > vAlvo + 8; }
      else if (speed >= vAlvo) wOn = false;
      if (corr.rumo == null || speed < 2) wOn = true, sOn = false;
      if (av.travar) { wOn = false; sOn = true; }
      if (sOn) corr.ultFreio = agora;

      if (speed < 0.6 && wOn) { if (!corr.semMov) corr.semMov = agora; }
      else corr.semMov = 0;
      if (corr.semMov && agora - corr.semMov > 700) {
        corr.semMov = 0; corr.nRe++;
        if (corr.nRe > 10) { terminarCorrida('Corrida: ficou preso demasiadas vezes. Parei.'); return; }
        corr.reAte = agora + 700; corr.reLado = (s > 0 ? 'a' : 'd'); st(`Corrida: preso (${corr.nRe}x), marcha-atrás.`); return;
      }

      const ks = new Set(); if (wOn) ks.add('w'); if (sOn) ks.add('s');
      const duty = clampN(Math.abs(s) / 0.4, 0, 1);
      if (Math.abs(s) > 0.04 && ((agora % 100) / 100 < duty || Math.abs(s) > 0.9)) ks.add(s > 0 ? 'd' : 'a');
      setTeclas(ks);
      if (agora - corr.ultMsg > 2000) { corr.ultMsg = agora; console.log('[corrida]', 'vel', speed.toFixed(1), 'alvo', vAlvo.toFixed(1), 'erro', e.toFixed(2), 'curva', maxT.toFixed(2), 'dist rota', melhorD.toFixed(1), [...ks].join('')); }
    }
    $('coGo').onclick = async () => {
      if (corr.ativa) { terminarCorrida('Corrida parada.'); return; }
      if (calibrandoVol) return;
      if (!cena && !(await lerCena(false))) return;
      if (!corr.sinal) { st('Corrida: calibra o volante primeiro (botão 3).'); return; }
      const me = objCarro(); if (!me) { st('Corrida: escolhe quem és em "Eu" (ou carrega em Detetar-me).'); return; }
      if (foraDaGrelha(mundoXZ(me).x, mundoXZ(me).z)) { st('Corrida: o carro está fora do mapa lido. Escaneia outra vez (botão 1).'); return; }
      corr.voltas = $('coCirc').checked ? Math.max(1, Math.round(num('coVoltas', 1))) : 1; corr.volta = 1; corr.nRe = 0; corr.rumo = null; corr.hist = []; corr.semMov = 0; corr.reAte = 0; corr.pausaAte = 0; corr.ultBate = 0; corr.ultS = 0;
      if (!replanejar(mundoXZ(me), 0)) return;
      $('coMarcar').checked = false; $('coGravar').checked = false; salvarCor();
      corr.ativa = true; correndo = true; refrescar();   // o resto do bot fica em pausa enquanto corres
      $('coGo').textContent = '⏹ Parar corrida'; $('coGo').className = 'btn p';
      st(`Corrida: a começar (reta ${num('coVmax', 30)} u/s, curvas ${num('coVcur', 12)} u/s).`); infoCor();
      corr.raf = requestAnimationFrame(corridaLoop);
    };

    // ---- exportar / importar ----
    const montarJson = () => ({
      versao: 1, host: location.host, data: new Date().toISOString(),
      pontos: corr.pts, circuito: $('coCirc').checked,
      voltas: num('coVoltas', 1), margem: num('coMargem', 3), vReta: num('coVmax', 30), vCurva: num('coVcur', 12),
      calibracao: corr.sinal ? { sinal: corr.sinal, taxa: corr.taxa } : null,
      grelha: { GX0, GZ0, S, W, H }, livres: [...memLiv]
    });
    function importarJson(txt) {
      if (corr.ativa) { st('Corrida: pára a corrida antes de importar.'); return; }
      let j; try { j = JSON.parse(txt); } catch { st('JSON inválido.'); return; }
      if (!j || !Array.isArray(j.pontos)) { st('JSON sem "pontos".'); return; }
      corr.pts.length = 0; corr.rota = [];
      j.pontos.slice(0, 500).forEach(p => { if (p && Number.isFinite(p.x) && Number.isFinite(p.z)) corr.pts.push({ x: p.x, z: p.z }); });
      if (Array.isArray(j.livres)) { j.livres.forEach(k => { if (Number.isFinite(k)) memLiv.add(k); }); memSujo = true; reaplicarMemoria(); }
      const set = (id, v) => { if (v != null && Number.isFinite(+v)) $(id).value = v; };
      $('coCirc').checked = !!j.circuito; set('coVoltas', j.voltas); set('coMargem', j.margem); set('coVmax', j.vReta); set('coVcur', j.vCurva);
      if (j.calibracao && (j.calibracao.sinal === 1 || j.calibracao.sinal === -1)) {
        corr.sinal = j.calibracao.sinal; corr.taxa = +j.calibracao.taxa || 0;
        try { localStorage.setItem(CHAVE_COR_CAL, JSON.stringify({ sinal: corr.sinal, taxa: corr.taxa })); } catch {}
      }
      salvarCor(); infoCor(); desenhar();
      st(`Importados ${corr.pts.length} ponto(s). Escaneia o mapa (botão 1) se ainda não o fizeste e inicia.`);
    }
    $('coExp').onclick = async () => {
      const txt = JSON.stringify(montarJson());
      const ta = $('coJson'); ta.style.display = 'block'; ta.value = txt;
      try {
        const a = document.createElement('a');
        a.href = URL.createObjectURL(new Blob([txt], { type: 'application/json' }));
        a.download = 'corrida-' + location.host + '.json';
        document.body.appendChild(a); a.click(); a.remove();
        setTimeout(() => URL.revokeObjectURL(a.href), 5000);
      } catch {}
      try { await navigator.clipboard.writeText(txt); } catch {}
      st(`Exportado: ${corr.pts.length} ponto(s). Descarregado e copiado (também está na caixa de texto).`);
    };
    $('coImp').onclick = () => {
      const ta = $('coJson');
      if (ta.style.display === 'block' && ta.value.trim()) importarJson(ta.value);
      else $('coFile').click();
    };
    $('coFile').onchange = async (e) => { const f = e.target.files[0]; e.target.value = ''; if (f) importarJson(await f.text()); };

    // ---- ligações ----
    { const d0 = desenhar; desenhar = function () {        // desenha os pontos e a rota por cima do minimapa
        d0();
        if (!corr.pts.length && !corr.rota.length) return;
        const sc = escMapa(), u = 1 / sc;
        ctx.setTransform(sc, 0, 0, sc, VW / 2 - vcx * sc, VH / 2 - vcz * sc);
        if (corr.ativa && corr.rota.length) { ctx.strokeStyle = '#ff7a00'; ctx.lineWidth = 2.5 * u; ctx.beginPath(); corr.rota.forEach((q, i) => i ? ctx.lineTo(px(q.x), pz(q.z)) : ctx.moveTo(px(q.x), pz(q.z))); ctx.stroke(); }
        else if (corr.pts.length > 1) { ctx.strokeStyle = 'rgba(255,122,0,.7)'; ctx.setLineDash([3 * u, 3 * u]); ctx.lineWidth = 1.5 * u; ctx.beginPath(); corr.pts.forEach((q, i) => i ? ctx.lineTo(px(q.x), pz(q.z)) : ctx.moveTo(px(q.x), pz(q.z))); ctx.stroke(); ctx.setLineDash([]); }
        ctx.font = `bold ${9 * u}px system-ui`; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
        corr.pts.forEach((q, i) => { ctx.fillStyle = '#ff7a00'; ctx.strokeStyle = '#111'; ctx.lineWidth = u; ctx.beginPath(); ctx.arc(px(q.x), pz(q.z), 5 * u, 0, 7); ctx.fill(); ctx.stroke(); ctx.fillStyle = '#fff'; ctx.fillText(String(i + 1), px(q.x), pz(q.z)); });
        ctx.setTransform(1, 0, 0, 1, 0, 0);
      }; }
    { const rec0 = reconstruir; reconstruir = (m) => { if (corr.ativa || calibrandoVol) return; return rec0(m); }; }
    const onKeyCor = (e) => {
      if (!e.isTrusted || !corr.ativa) return;
      if (e.altKey && /^p$/i.test(e.key)) { terminarCorrida('Corrida parada (Alt+P).'); return; }
      const t = e.composedPath ? e.composedPath()[0] : e.target;
      if (t && /^(INPUT|TEXTAREA|SELECT)$/.test(t.tagName)) return;
      if (/^(w|a|s|d|arrowup|arrowdown|arrowleft|arrowright)$/i.test(e.key)) corr.pausaAte = Date.now() + 2500;   // tu assumes o volante
    };
    window.addEventListener('keydown', onKeyCor, true);

    return {
      parar: (msg) => { if (corr.ativa) terminarCorrida(msg); },
      destroy() {
        vivo = false;
        try { corr.ativa = false; if (corr.raf) cancelAnimationFrame(corr.raf); clearInterval(corr.timer); window.removeEventListener('keydown', onKeyCor, true); soltar(); } catch {}
        correndo = false;
        if (memSujo) salvarLocal();
        timersC.forEach(clearInterval);
      },
    };
  }

  // ================= PAINEL DENTRO DO TELEFONE =================
  // O painel fica no body (o jogo não lhe mexe) e é colocado por cima do .m-ph-scr.
  // Os dois apps (Bot e Corrida) usam o mesmo painel; muda só o que ele mostra.
  const HOST_CSS = host.style.cssText;
  let ultimoCss = '';
  let ultimoRect = null, raf = 0, semTelDesde = 0;

  const aplicarPos = () => {
    box.classList.toggle('emb', noTelefone);
    box.classList.toggle('m-corrida', modo === 'corrida');
    box.classList.remove('min');
  };

  function janelaTelefone(scr) {
    let el = scr.parentElement, fb = null;
    while (el && el !== document.body && el !== document.documentElement) {
      const cs = getComputedStyle(el);
      if (cs.position !== 'static') {
        if (/^-?\d+$/.test(cs.zIndex)) return { el, z: cs.zIndex };
        if (!fb && (cs.position === 'fixed' || cs.position === 'absolute')) fb = { el, z: 'auto' };
      }
      el = el.parentElement;
    }
    return fb;
  }

  let ultimoZ = '2147483647', ultimoRaio = '0', corrPos = null;
  function posicionar() {
    const scr = document.querySelector('.m-ph-scr');
    if (scr && scr.getClientRects().length) {
      const r = scr.getBoundingClientRect();
      ultimoRect = { l: r.left, t: r.top, w: r.width, h: r.height };
      ultimoRaio = getComputedStyle(scr).borderRadius || '0';
      semTelDesde = 0;
      const j = janelaTelefone(scr);
      if (j) {
        if (!host.isConnected || host.parentNode !== j.el.parentNode) j.el.after(host);
        ultimoZ = j.z;
      } else {
        ultimoZ = '2147483647';
        if (!host.isConnected) document.body.appendChild(host);
      }
    } else {
      if (!ultimoRect) return false;
      if (!semTelDesde) semTelDesde = Date.now();
      if (Date.now() - semTelDesde > 1500) return false;
      if (!host.isConnected) document.body.appendChild(host);
    }
    const { l, t, w, h } = ultimoRect;
    if (!corrPos) corrPos = { L: l, T: t, W: w, H: h };
    const montarCss = () => `all:initial;display:block;position:fixed;overflow:hidden;border-radius:${ultimoRaio};` +
      `left:${corrPos.L}px;top:${corrPos.T}px;width:${corrPos.W}px;height:${corrPos.H}px;z-index:${ultimoZ};`;
    let css = montarCss();
    if (css !== ultimoCss) { host.style.cssText = css; ultimoCss = css; }
    const hr = host.getBoundingClientRect();
    if (hr.width > 1 && hr.height > 1 && corrPos.W > 0 && corrPos.H > 0) {
      const sx = hr.width / corrPos.W, sy = hr.height / corrPos.H;
      const eL = l - hr.left, eT = t - hr.top, eW = w - hr.width, eH = h - hr.height;
      if (Math.abs(eL) > 0.3 || Math.abs(eT) > 0.3 || Math.abs(eW) > 0.3 || Math.abs(eH) > 0.3) {
        corrPos.L += eL / sx; corrPos.T += eT / sy; corrPos.W += eW / sx; corrPos.H += eH / sy;
        css = montarCss(); host.style.cssText = css; ultimoCss = css;
      }
    }
    return true;
  }

  function seguir() {
    raf = 0;
    if (!alive || !noTelefone) return;
    if (!posicionar()) { desmontar(); return; }
    raf = requestAnimationFrame(seguir);
  }

  function montarNoTelefone() {
    ultimoRect = null; semTelDesde = 0; corrPos = null;
    if (!posicionar()) return false;
    noTelefone = true;
    aplicarPos(); refrescar(); atualizarBarras();
    if (!raf) raf = requestAnimationFrame(seguir);
    return true;
  }

  function desmontar() {
    cancelAnimationFrame(raf); raf = 0;
    host.style.cssText = HOST_CSS; ultimoCss = ''; ultimoRect = null; corrPos = null;
    if (host.parentNode !== document.body) document.body.appendChild(host);
    noTelefone = false;
    aplicarPos(); atualizarBadge();
  }

  async function abrirTelefoneBot() {
    if (noTelefone) return;
    if (!document.querySelector('.m-ph-scr')) {
      const b = document.querySelector('.m-hb[data-tip="Telefone (B)"]');
      if (!b) { warn('[bot] Botão do telefone não encontrado.'); return; }
      b.click();
      const t0 = Date.now();
      while (alive && !document.querySelector('.m-ph-scr') && Date.now() - t0 < 3000) await sleep(80);
    }
    montarNoTelefone();
  }

  // m = 'bot' | 'corrida'. Sem "v": se esse app já está aberto fecha, senão abre (ou muda para ele).
  function togglePainel(v, m = 'bot') {
    const abrir = v === undefined ? !(noTelefone && modo === m) : v;
    if (abrir) {
      modo = m; aplicarPos(); refrescar();
      abrirTelefoneBot();
    } else if (noTelefone) desmontar();
  }

  // botão Início do telefone fecha o app
  const onHome = (e) => { if (noTelefone && e.target.closest?.('.m-ph-home')) desmontar(); };
  document.addEventListener('click', onHome, true);

  // ================= APPS "BOT" E "CORRIDA" NO TELEFONE (.m-ph-apps) =================
  // Aparecem no ecrã inicial do telefone, iguais aos outros apps (Kianda, Mensagens, Kambas...).
  const APPS = [
    { id: 'kiandaPhoneApp',        nome: 'Bot',     modo: 'bot',     ic: ICON.bot,     cor: '#cc092f' },
    { id: 'kiandaPhoneAppCorrida', nome: 'Corrida', modo: 'corrida', ic: ICON.corrida, cor: '#2e9e4f' },
  ];

  function atualizarBadge() {
    const n = Object.values(estado).filter(Boolean).length;
    phoneBtns.forEach(({ app, el }) => {
      if (!el.isConnected) return;
      const em = el.querySelector('em');
      if (em) {
        const txt = app.modo === 'bot' ? (pausa ? 'II' : (n ? String(n) : '')) : (correndo ? '▶' : '');
        em.textContent = txt;
        em.style.display = txt ? '' : 'none';
      }
      el.title = app.modo === 'bot'
        ? `Kianda bot · ${pausa ? 'em pausa' : n + ' ligada' + (n === 1 ? '' : 's')} (Alt+V abre/esconde)`
        : `Corrida${correndo ? ' · a correr' : ''} (Alt+C abre/esconde)`;
    });
  }

  function injetarApp() {
    if (!alive) return;
    const grelha = document.querySelector('.m-ph-apps');
    if (!grelha) return;
    if (phoneBtns.length === APPS.length && phoneBtns.every(p => p.el.isConnected && p.el.parentElement === grelha)) return;
    APPS.forEach(a => grelha.querySelectorAll('#' + a.id).forEach(e => e.remove()));
    phoneBtns = [];
    [...APPS].reverse().forEach(app => {                         // prepend por ordem inversa: Bot fica primeiro, Corrida a seguir
      const el = document.createElement('button');
      el.id = app.id;
      el.type = 'button';
      el.className = 'm-ph-app';
      el.innerHTML = `<span class="m-ph-aic" style="--ac:${app.cor}">${app.ic.replace('class="ico"', 'class="m-ico"')}<em style="display:none"></em></span><small>${app.nome}</small>`;
      el.addEventListener('click', (e) => { e.preventDefault(); e.stopPropagation(); togglePainel(true, app.modo); });
      grelha.prepend(el);
      phoneBtns.push({ app, el });
    });
    atualizarBadge();
  }
  timers.push(setInterval(injetarApp, 300));     // o jogo redesenha o telefone: se os apps desaparecerem, voltam
  injetarApp();

  // ================= CONTROLO =================
  const corridaApi = iniciarCorrida();

  const onKey = (e) => {
    const k = e.key.toLowerCase();
    if (e.altKey && (k === 'k' || k === 'v' || k === 'c')) {
      e.preventDefault(); e.stopImmediatePropagation();      // o jogo não vê estes atalhos
      if (k === 'k') setPausa(!pausa);
      else if (k === 'v') togglePainel(undefined, 'bot');
      else togglePainel(undefined, 'corrida');
    }
  };
  window.addEventListener('keydown', onKey, true);

  function destruir() {
    alive = false;
    prendaAbort = true;
    try { corridaApi.destroy(); } catch {}
    try { desligarVoo(); } catch {}
    window.removeEventListener('keydown', vooKd, true);
    window.removeEventListener('keyup', vooKu, true);
    window.removeEventListener('blur', vooBlur);
    timers.forEach(clearInterval);
    window.removeEventListener('keydown', onKey, true);
    document.removeEventListener('click', onHome, true);
    desmontar();
    sincronizarEsconder();
    host.remove();
    APPS.forEach(a => document.getElementById(a.id)?.remove());
    document.getElementById('kiandaBarBtn')?.remove();
    console.log('Tudo parado.');
  }
  window.pararTudo = destruir;
  window.kiandaBot = {
    start: () => setPausa(false),
    stop: () => setPausa(true),
    destroy: destruir,
    corrida: () => togglePainel(true, 'corrida'),
  };

  aplicarPos();
  refrescar();
  atualizarBarras();
  console.log('Kianda bot + Corrida carregado. TUDO DESLIGADO. Apps "Bot" e "Corrida" no telefone. Alt+V bot · Alt+C corrida · Alt+K pausa · Alt+P pára a corrida · pararTudo() remove.');
})();
