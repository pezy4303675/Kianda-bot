// ==UserScript==
// @name         Kianda bot — tudo em um (painel por menus)
// @match        *://SEU-SITE-DO-JOGO/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==
// Funciona também colado na consola (o cabeçalho acima é só um comentário).
// TODAS as opções arrancam DESLIGADAS. Liga só o que queres no painel.
// O painel está dividido pelos mesmos menus do jogo:
//   Estado · Loja · Trabalho · Telefone · Tribunal · Ecrã
// Mover: "Ir para o ATM" e "Voar" (precisa de "Ler cena" uma vez, com a aba visível).
// "Ir para o ATM" lê o nome da sala (.m-rc-nm): só usa Navegador > "Ir já" se NÃO estiveres na Marginal.
// Alt+K = pausa/retoma tudo.  Alt+V = abre/esconde o painel.  Consola: pararTudo()  remove tudo.
// O app "Bot" no ecrã inicial do TELEFONE (primeiro da lista) abre o painel DENTRO do telefone (ou Alt+V).
// O botão ✕ do painel e o botão Início do telefone voltam ao ecrã inicial do telefone.
// Barra de dinheiro (carteira + banco) no topo do painel: atualiza devagar e só muda a cor do número.
// Transferir: em qualquer destino (incluindo o Pezy) escolhes "Transferir tudo" ou "Escolher o valor".

(() => {
  // ---------- limpa versões anteriores ----------
  try { window.pararTudo?.(); } catch {}
  try { window.kiandaBot?.destroy(); } catch {}
  if (window.autoAudiencia) clearInterval(window.autoAudiencia);
  document.getElementById('ocultarTribunal')?.remove();
  document.getElementById('painelAuto')?.remove();
  document.getElementById('kiandaPainelHost')?.remove();
  document.getElementById('kiandaBarBtn')?.remove();
  document.getElementById('kiandaPhoneApp')?.remove();
  document.getElementById('kiandaPhoneScr')?.remove();
  document.getElementById('kiandaPhoneCss')?.remove();
  document.getElementById('kiandaTerm')?.remove();

  // ================= CONFIG =================
  // --- Vitais (limite editável no painel, em Loja) ---
  const ENERGIA = { item: 'Gasosa gelada',             barra: 'gas',    limite: 50 };
  const COMIDA  = { item: 'Banana assada com ginguba', barra: 'comida', limite: 50 };
  const REGRAS = [ENERGIA, COMIDA];

  // --- Banga (dançar) --- limite editável no painel, em Estado
  const BANGA = { barra: 'banga', limite: 50 };
  const BANGA_MS = 1000;                // ritmo do ciclo
  const DANCAR_CADA_MS = 4000;          // pausa mínima entre tentativas de dançar

  // --- Mover (ATM + Voar) ---
  const ATM = { x: 55, z: 27 };                      // coordenadas do ATM (na Marginal de Luanda)
  const RAIO_MARGINAL = 60;                          // a menos disto do ATM = já estás na Marginal (plano B, se não der para ler o nome da sala)
  const MEU_NOME = 'avatar:Pezy Nunes ᴾᴺᴱ';          // o teu avatar (podes trocar no painel, em "Eu")
  const VOO = { vel: 8, max: 60 };                   // velocidade (unidades/s) e altitude máxima por defeito

  // --- Transferências ---
  const KAMBA = "33d6487d-6e8a-4fd2-969a-45ad72147cea"; // Pezy Nunes (fixo, por defeito em qualquer conta)
  const destino = { id: KAMBA, nome: 'Pezy Nunes', modo: 'tudo', valor: 0 };  // modo 'tudo' ou 'valor' (escolhe no painel, em Telefone)
  const RESERVA_KZ = 0;                 // dinheiro a deixar na conta (ex.: para comprar comida)
  const MIN_TRANSFERIR_KZ = 1000;       // só transfere se houver pelo menos isto (acima da reserva)
  const TRANSFER_CADA_MS = 60 * 1000;   // pausa entre rondas de transferência
  const FECHAR_TELEFONE = true;         // fecha o telefone no fim de cada ronda
  const DELAY = 350;                    // pausa entre cliques do telefone
  const TIMEOUT = 5000;                 // espera máx. por um elemento do telefone

  // --- Trabalho ---
  const VITAIS_MS = 500;
  const LOOP_MS = 500;
  const MENUS_MS = 1500;
  const ESPERA_COMPRA_MS = 1500;
  const CLIQUE_MIN_MS = 300;
  const EMPREGOS_MS = 10 * 1000;        // pausa entre rondas de procura de emprego
  const ESPERA_QUADRADO_MS = 12000;     // espera máx. por cada emprego começar
  const CHECK_QUADRADO_MS = 200;
  const LEVAR_MIN_MS = 2000;
  const AVISO_MS = 30000;
  const BARRAS_MS = 1000;               // refresco das barras do painel

  // --- Barra de dinheiro ---
  const DINHEIRO_MS = 2000;             // refresco da barra de dinheiro
  const EFEITO_DINHEIRO = true;         // false = sem cor nenhuma quando o valor muda

  // --- Tribunal ---
  const INTERVALO_TRIB = 500;
  const PAUSA_APOS_CLIQUE = 1500;
  const TENTATIVAS = 3;
  const ESPERA_CONFIRMAR = 3000;

  // ================= ESTADO (tudo desligado) =================
  let alive = true;
  let pausa = false;
  let transferindo = false; // enquanto true, o resto fica em pausa
  let dandoPrenda = false;  // enquanto true, o resto fica em pausa
  let movendo = false;      // a viajar/teleportar: o resto fica em pausa
  const estado = {
    trabalho: false,
    empregos: false,
    vitais: false,
    banga: false,
    tribunal: false,
    esconder: false,
    transferir: false,
  };
  let voto = 'aud-culpado'; // ou 'aud-inocente'
  const pode = (k) => alive && !pausa && !transferindo && !dandoPrenda && !movendo && (k ? estado[k] : true);

  // ================= UTIL =================
  let setStatus = () => {};
  const log = (...a) => { console.log(...a); setStatus(a.join(' ')); };
  const warn = (...a) => { console.warn(...a); setStatus('⚠ ' + a.join(' ')); };

  const sleep = (ms) => new Promise(r => setTimeout(r, ms));
  const clicar = (el) => el.click();
  const num = s => parseInt(String(s).replace(/[^\d]/g, ""), 10) || 0;
  const visible = el => !!el && el.offsetParent !== null;
  const q = s => { const e = document.querySelector(s); return visible(e) ? e : null; };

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

  // ================= ESCONDER JANELAS (opcional) =================
  const estiloOcultar = document.createElement("style");
  estiloOcultar.id = "ocultarTribunal";
  estiloOcultar.textContent = `
    .m-trib-back, .m-trib-card, .m-modal-back, .m-modal {
      opacity: 0 !important;
      pointer-events: none !important;
      background: transparent !important;
      backdrop-filter: none !important;
      -webkit-backdrop-filter: none !important;
      filter: none !important;
      box-shadow: none !important;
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

  const botaoMenu = (nome) =>
    document.querySelector(`button.m-hb[data-tip="${nome}"]`);

  let abrindoMenus = false;
  const garantirMenus = async (nomes = MENUS.map(m => m.nome)) => {
    if (abrindoMenus) return;
    abrindoMenus = true;
    try {
      for (const m of MENUS) {
        if (!nomes.includes(m.nome)) continue;   // só os menus pedidos
        const btn = botaoMenu(m.nome);
        if (m.visivel() || btn?.classList.contains('on')) continue; // já aberto: não clicar (fecharia)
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
  const DANCA = 'Semba';                // nome da dança no menu "Ações" (muda aqui se quiseres outra)
  const norm = (t) => String(t || '').normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().trim();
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
        if (mais && document.querySelector('button.m-pop-i')) clicar(mais);   // fecha o menu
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

  // só conta botões VISÍVEIS (um botão escondido não significa que estás a trabalhar)
  const estaTrabalhando = () =>
    [...document.querySelectorAll(SEL_BOTAO)].some(visible) || !!modalTurno();

  // "Leva-me ao posto": leva o personagem sozinho ao quadrado amarelo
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
      // abre o menu Trabalho e espera mesmo que as linhas apareçam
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

      // Ordena do que mais paga para o que menos paga, só com o que a janela "O meu trabalho" mostra:
      //  - empregos oficiais: "hoje X Kz de LIMITE Kz"  -> o LIMITE diário é o melhor sinal do nível de pagamento
      //    (os que já bateram o limite hoje ficam no fim, porque já não pagam mais)
      //  - empregos de kambas: "N Kz por turno"        -> vêm depois dos oficiais, do maior para o menor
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
        .map((r, i) => ({ i, nomeReal: nomeRow(r), ...infoPag(r) }))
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
        const btn = row.querySelector('button.go'); // nunca "Demitir-me"
        if (!btn) { log(`[empregos] ${nome}: sem botão "go" (${row.textContent.replace(/\s+/g, ' ').trim().slice(0, 60)})`); continue; }
        if (btn.disabled) { log(`[empregos] ${nome}: botão desativado`); continue; }

        log(`[empregos] A tentar: ${nome} (${btn.textContent.trim()})`);
        clicar(btn);

        const fim = Date.now() + ESPERA_QUADRADO_MS;
        while (alive && estado.empregos && Date.now() < fim) {
          clicarLevar(); // vai sozinho ao quadrado amarelo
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
    const btnMais = modalTurno()?.querySelector('.m-modal-foot button.go'); // nunca "Descansar"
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

  const disponivel = (el) =>
    !!el && !el.disabled && el.getAttribute("aria-disabled") !== "true";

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
    const x =
      document.querySelector(".m-trib-x") ||
      document.querySelector(".m-trib-ft .m-trib-btn.go");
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
  let restanteKz = 0;                                        // quanto falta enviar (modo "valor")
  const fixo = () => destino.modo === 'valor';              // transferência de valor escolhido (1 vez)
  let lendoKambas = false;                                   // a ler a lista de kambas do telefone
  let noTelefone = false;                                    // painel do bot aberto dentro do telefone
  let reabrirBot = false;                                    // reabrir o app depois de usar o telefone
  const transfOk = () => alive && !pausa && (estado.transferir || lendoKambas);
  const transfRun = () => transfOk() && estado.transferir;   // só as transferências a sério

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

  // Abre o telefone > Kianda > Transferir e espera pela lista "Os teus kambas".
  async function irParaListaTransferir() {
    // se o painel do bot está no ecrã do telefone, tira-o da frente (volta no fim)
    if (noTelefone) { reabrirBot = true; desmontar(); await sleep(DELAY); }
    if (q('.m-ph-ks .m-ph-k')) return;               // já estamos na lista
    // Só abre o que ainda não está aberto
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

  // Lê "Os teus kambas" da página Transferir do telefone (real, de qualquer conta).
  async function lerKambasTelefone() {
    transferindo = true; lendoKambas = true;       // pausa o resto enquanto mexe no telefone
    try {
      await irParaListaTransferir();
      await sleep(300);
      const lista = [...document.querySelectorAll('.m-ph-k[data-kamba]')].map(el => ({
        id: el.dataset.kamba,
        nome: limpo(el.querySelector('.m-ph-ktx b')?.textContent),
        sub: limpo(el.querySelector('.m-ph-ktx small')?.textContent),
      }));
      q('.m-ph-back')?.click();                    // volta ao menu do Kianda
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
      if (fixo() && !(restanteKz > 0)) continue;     // valor por escolher / já enviado
      if (Date.now() < proxima) continue;
      if (tentando || abrindoMenus || trOcupado || dandoPrenda || transferindo) continue; // não interromper outras tarefas

      const pill = pillBalance();
      if (pill === null || (fixo() ? pill < restanteKz : pill - RESERVA_KZ < MIN_TRANSFERIR_KZ)) continue;

      transferindo = true; // pausa as outras funções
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
          if (fixo()) {                                  // valor escolhido: envia só isso e desliga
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
          byText("voltar ao kianda")?.click(); // tenta sair de um ecrã preso
          proxima = Date.now() + Math.min(1500 * fails, 15000);
        }
      } finally {
        try { await fecharTelefone(); } catch {}
        transferindo = false; // o resto retoma
        if (reabrirBot) { reabrirBot = false; abrirTelefoneBot(); }
      }
    }
  }

  // ================= PRENDAS (Kambas -> Dar prenda) =================
  // A lista de kambas é LIDA DO JOGO (online, conversas e "Todos os kambas"),
  // por isso é sempre a da conta que estiver aberta.
  const vis2 = (el) => !!el && el.getClientRects().length > 0;       // funciona também com elementos "fixed"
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
      if (el.querySelector('.m-sd-team')) return;                    // "Equipa Mwangolé" não é um kamba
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

    // Se a própria linha tiver o botão de prenda usa-o; senão abre a conversa/perfil.
    let gb = el.querySelector('.m-sd-giftbtn');
    if (gb) { clicar(gb); }
    else {
      clicar(el);
      gb = await esperar(() => {
        const bs = [...document.querySelectorAll('button.m-sd-giftbtn')].filter(vis2);
        // só aceita o botão da conversa certa (o título diz "Dar uma prenda a <nome>")
        return bs.find(b => norm(b.title).includes(norm(nome)))
          || (bs.length && bs.every(b => !/prenda a/.test(norm(b.title))) ? bs[0] : null);
      }, 4000, 'botão de prenda de ' + nome);
      await sleep(250);
      clicar(gb);
    }

    const painel = await esperar(() => document.querySelector('.m-sd-gift-in'), 4000, 'menu da prenda');
    await sleep(300);

    // separador "Kumbu"
    const aba = painel.querySelector('.m-sd-gift-tabs button');
    if (aba && !aba.classList.contains('on')) { clicar(aba); await sleep(250); }

    const tenho = haveGift();
    if (tenho < 1) { const e = new Error('sem kumbu na carteira'); e.fatal = true; throw e; }

    const input = painel.querySelector('.m-sd-gift-amt input');
    if (!input) throw new Error('campo do valor não encontrado');
    const maxIn = Number(input.max) || Infinity;

    let quanto;
    if (modo === 'tudo') quanto = tenho;                                          // tudo, a 1 pessoa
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

    // Confirmação do jogo: "Dar X Kz a <nome>? Uma prenda não se desfaz."  [Voltar] [Dar a prenda]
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

    // confirma: o menu fecha ou o kumbu desce; se aparecer erro, mostra-o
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
    return quanto;                                   // o que foi mesmo enviado (o jogo pode limitar por prenda)
  }

  async function executarPrendas(nomes, modo, valor, nota, fim, extra = {}) {
    dandoPrenda = true; prendaAbort = false;
    let ok = 0;
    try {
      for (let i = 0; i < nomes.length; i++) {
        if (prendaAbort || !alive || pausa) break;
        try {
          if (modo === 'partes') {
            // total enviado em partes de "porVez" (a última leva o que sobrar), a cada kamba selecionado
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
  // Ícones no mesmo estilo do jogo: traço preto 1.6, cantos redondos, cores chapadas.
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
  };

  ICON.nuvem = svg(`<path d="M7 18.5h10.2a4 4 0 0 0 .6-7.95A5.6 5.6 0 0 0 7.1 9.4 4.6 4.6 0 0 0 7 18.5z" fill="#bfe3ff"/><path d="M9 14.5h6" stroke="#fff" stroke-width="1.6"/>`);
  ICON.atm = svg(`<rect x="4" y="3" width="16" height="18" rx="2.5" fill="#fff"/><rect x="7" y="6" width="10" height="5" rx="1" fill="#2e9e4f"/><path d="M8 15h8M8 18h4"/>`);

  // Estrutura espelha a barra de menus do jogo.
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
  ];

  // Mesma ordem e mesmos textos do menu Estado do jogo.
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

      /* barra de dinheiro (calma: só a cor do número muda um instante) */
      .money{display:flex;gap:6px;padding:6px 9px;background:#fff8ea;border-bottom:2.5px solid #111;flex:none}
      .box.min .money{display:none}
      .mchip{flex:1;min-width:0;display:flex;align-items:center;gap:6px;background:#fff;border:2px solid #111;border-radius:10px;padding:3px 7px}
      .mchip .mi{width:20px;height:20px;flex:none}
      .mchip b{font-weight:800;font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;transition:color .8s}
      .mchip.up b{color:#1f8a3f}
      .mchip.down b{color:#cc092f}

      /* secções = janelas dos menus */
      details.sec{background:#fff;border:2px solid #111;border-radius:12px;overflow:hidden}
      details.sec>summary{list-style:none;cursor:pointer;padding:6px 9px;background:#ffcb00;display:flex;align-items:center;gap:8px;
                          font-weight:800;font-size:12.5px}
      details.sec[open]>summary{border-bottom:2px solid #111}
      details.sec>summary::-webkit-details-marker{display:none}
      details.sec>summary .si{width:22px;height:22px;flex:none}
      details.sec>summary::after{content:'▾';margin-left:auto}
      details.sec:not([open])>summary::after{content:'▸'}
      .sb{padding:8px;display:flex;flex-direction:column;gap:7px}

      /* intro (como "Atenção: Banga em baixo.") */
      .intro{display:flex;align-items:center;gap:8px;background:#fff8ea;border:2px solid #111;border-radius:10px;padding:5px 8px;font-weight:700}
      .intro .ii{width:22px;height:22px;flex:none}
      .intro.warn{background:#ffe3e8}

      /* linhas das barras (como m-mis / m-vit-row) */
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

      /* opções (interruptores) */
      .op{display:flex;align-items:center;gap:8px;cursor:pointer;padding:6px 8px;background:#fff8ea;border:2px solid #111;border-radius:10px}
      .op:has(input:checked){background:#ffe08a}
      .op input{width:18px;height:18px;accent-color:#cc092f;cursor:pointer;flex:none;margin:0}
      .op span{font-weight:700}

      .lim{display:flex;align-items:center;gap:8px;font-weight:600;padding:2px 2px}
      .lim .li{width:20px;height:20px;flex:none}
      .lim input,.sub select{background:#fff;color:#111;border:2px solid #111;border-radius:7px;padding:2px 4px;font:700 12px system-ui}
      .lim input{width:52px}
      .sub{display:flex;align-items:center;gap:8px;font-weight:700;padding:0 2px}

      .row{display:flex;gap:8px}
      .btn{flex:1;border:2px solid #111;border-radius:10px;padding:7px 4px;cursor:pointer;color:#fff;font:800 12px system-ui;
           background:#555;box-shadow:0 3px 0 #111}
      .btn:active{transform:translateY(3px);box-shadow:none}
      .btn.p{background:#cc092f}
      .btn.g{background:#2e9e4f}
      .st{background:#fff;border:2px dashed #111;border-radius:10px;padding:6px 8px;font-weight:500;min-height:2.9em;word-break:break-word}
      /* Kambas · Dar prenda */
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
            </div>
          </details>
        `).join('')}
        <div class="row">
          <button class="btn p" id="bPausa">⏸ Pausar</button>
          <button class="btn" id="bOff">⏹ Desligar tudo</button>
        </div>
        <button class="btn s" id="bRem" title="Para tudo e tira o bot da página">Remover o bot da página</button>
        <div class="st" id="st">Tudo desligado. Liga só o que queres.</div>
      </div>
    </div>`;
  document.body.appendChild(host);

  const box = sh.querySelector('.box');
  const head = sh.querySelector('.head');
  const stEl = sh.getElementById('st');
  const titleEl = sh.querySelector('.title');
  const bPausa = sh.getElementById('bPausa');
  const checks = [...sh.querySelectorAll('input[type=checkbox][data-k]')];

  // Scroll do rato/toque: o jogo captura a roda (zoom da câmara) e bloqueava o scroll do painel.
  // Aqui o painel trata ele próprio da roda e não deixa o evento chegar ao jogo.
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
    e.preventDefault();                       // nunca faz zoom no jogo por baixo do painel
  }, { passive: false });
  ['touchstart', 'touchmove'].forEach(t => box.addEventListener(t, (e) => e.stopPropagation(), { passive: true }));

  setStatus = (m) => { stEl.textContent = m.length > 120 ? m.slice(0, 117) + '…' : m; };

  let phoneBtn = null;   // app "Bot" no ecrã inicial do telefone

  const refrescar = () => {
    const n = Object.values(estado).filter(Boolean).length;
    titleEl.textContent = `Kianda bot · ${pausa ? 'EM PAUSA' : n + ' ligada' + (n === 1 ? '' : 's')}`;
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
    if (c.checked && k === 'empregos') garantirMenus(['Trabalho']).then(() => pode('empregos') && tentarEmpregos());
    if (c.checked && k === 'vitais') garantirMenus(['Estado', 'Loja']);
    if (c.checked && k === 'banga') garantirMenus(['Estado']);
    refrescar();
    log(`[painel] ${k}: ${c.checked ? 'LIGADO' : 'desligado'}`);
  }));

  sh.getElementById('voto').addEventListener('change', (e) => { voto = e.target.value; });

  // limites de compra (Loja)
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
  // Qualquer destino (incluindo o Pezy): "tudo" ou "valor escolhido".
  const aplicarValor = () => {
    destino.modo = trModo();
    destino.valor = destino.modo === 'valor' ? (parseInt(trValor.value, 10) || 0) : 0;
    trValor.disabled = destino.modo !== 'valor';
    restanteKz = fixo() ? destino.valor : 0;
    if (fixo() && !(destino.valor > 0) && estado.transferir) {      // nunca "tudo" por engano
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
    const itens = [PEZY, ...outros];                // Pezy sempre fixo no topo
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
        // sugestão ao mudar de destino: Pezy = tudo; outra pessoa = escolher valor (podes trocar)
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
  const prAtualizarCampos = () => {                  // só o campo do modo escolhido fica ativo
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
      sp.textContent = k.nome;                      // textContent: nomes com símbolos estranhos ficam seguros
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

    // 1.º clique = pede confirmação (dar dinheiro não tem volta)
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
  let cena = null, lendoCena = false;

  // apanha a raiz da cena 3D do jogo (precisa da aba visível ~1,5 s)
  function capturarCena() {
    return new Promise((res) => {
      if (lendoCena) return res(false);
      lendoCena = true;
      const orig = Array.prototype.sort;
      let raiz = null;
      Array.prototype.sort = function (...a) {
        try {
          const it = this[0];
          if (it && it.object && it.object.isObject3D) { let r = it.object; while (r.parent) r = r.parent; raiz = r; }
        } catch {}
        return orig.apply(this, a);
      };
      setTimeout(() => { Array.prototype.sort = orig; lendoCena = false; if (raiz) cena = raiz; res(!!raiz); }, 1500);
    });
  }
  const avatares = () => { const l = []; if (cena) cena.traverse(o => { if (o.name && o.name.startsWith('avatar:')) l.push(o); }); return l; };
  const nomeAv = (o) => o.name.replace(/^avatar:/, '');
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

  // Sala atual: o jogo mostra o nome em .m-rc-nm (ex.: "Hospital Municipal da Maianga").
  const salaAtual = () => norm(document.querySelector('.m-rc-nm')?.textContent || '');
  const naMarginal = () => salaAtual().includes('marginal');

  // Se não estás na Marginal: Navegador > Marginal de Luanda > "Ir já". Devolve true se ficaste lá.
  async function garantirNaMarginal(fresco) {
    const btn = document.querySelector('button.m-hb[data-tip="Navegador"]');
    if (!btn) { warn('[mover] Botão "Navegador" não encontrado.'); return false; }

    const abrimos = !btn.classList.contains('on');       // se já está aberto, não clicar (fecharia)
    if (abrimos) clicar(btn);

    try {
      // espera o Navegador abrir (a lista de salas e o nome da sala atual)
      await esperar(() => document.querySelector('.m-nv-row[data-room="marginal"]'), 4000, 'Marginal de Luanda (Navegador)');
      await sleep(400);

      const sala = salaAtual();
      if (sala) {
        if (naMarginal()) { log('[mover] Já estás na Marginal.'); return true; }
        log(`[mover] Estás em "${document.querySelector('.m-rc-nm').textContent.trim()}": vou para a Marginal.`);
      } else if (fresco) {
        // não consegui ler o nome da sala: uso a posição como plano B
        const eu = euAv();
        if (eu) {
          const p = posMundo(eu);
          if (Math.hypot(p.x - ATM.x, p.z - ATM.z) <= RAIO_MARGINAL) { log('[mover] Já estás na Marginal.'); return true; }
        }
      }

      const ir = document.querySelector('.m-nv-row[data-room="marginal"] button[data-testid="nav-rapida"]');
      if (!ir || ir.disabled) { warn('[mover] "Ir já" indisponível.'); return false; }

      clicar(ir);
      cena = null;                                         // a cena antiga já não vale
      await sleep(2000);

      // espera a Marginal carregar: o nome da sala muda e a cena nova aparece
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
      if (abrimos && b2 && b2.classList.contains('on')) clicar(b2);   // fecha o Navegador se fomos nós a abri-lo
    }
  }

  $('bAtm').addEventListener('click', async () => {
    if (movendo) return;
    movendo = true; $('bAtm').disabled = true;
    try {
      cena = null;                                            // relê SEMPRE a cena (pode ter mudado de sala)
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

  // Voar: segura a altura (y) do avatar; quem manda é a nossa altitude.
  const voo = { on: false, me: null, p: null, base: 0, y: 0, up: false, down: false, land: false, acessor: false };
  let vooRaf = 0, vooPrev = 0;

  function travarY(me) {
    const p = me.position;
    try {
      Object.defineProperty(p, 'y', { configurable: true, enumerable: true, get: () => voo.y, set: () => {} });
      voo.acessor = true;
    } catch { voo.acessor = false; }          // sem isto, escreve y a cada frame
    voo.p = p;
  }
  function soltarY() {
    const p = voo.p; if (!p) return;
    if (voo.acessor) { try { delete p.y; } catch {} }
    p.y = voo.base;                           // volta ao chão de onde saíste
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
    if (voo.on) { voo.land = false; return; }                     // estava a aterrar: continua a voar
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

  // botões "segurar" (também funcionam no telemóvel)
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

  // teclas: Espaço sobe · Shift desce (ignora quando estás a escrever num campo)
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

  // ---- barras do Estado (espelham o jogo; só tocam no ecrã quando algo muda) ----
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
      if (cacheBarra[b.k] === chave) return;              // nada mudou: não toca no ecrã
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
  // Atualiza a cada DINHEIRO_MS, só mexe no ecrã quando o valor muda,
  // e o "efeito" é só o número ficar verde/vermelho por um instante.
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
      if (v === c.ant) return;                       // nada mudou: não toca no ecrã
      const b = c.el.querySelector('b');
      if (v === null) { b.textContent = '–'; c.ant = null; return; }
      if (c.ant !== null) efeitoDinheiro(c, v - c.ant);
      b.textContent = fmtKz(v);
      c.ant = v;
    });
  };
  timers.push(setInterval(() => alive && atualizarDinheiro(), DINHEIRO_MS));
  atualizarDinheiro();

  // ================= PAINEL DENTRO DO TELEFONE =================
  // O painel fica no body (o jogo não lhe mexe) e é colocado por cima do .m-ph-scr.
  // Nunca é re-parentado nem escondido: não pisca e não perde scroll/foco.
  // A posição é seguida a cada frame; se o jogo redesenhar o telefone por um
  // instante, o painel fica na última posição conhecida.
  const HOST_CSS = host.style.cssText;
  let ultimoCss = '';
  let ultimoRect = null, raf = 0, semTelDesde = 0;

  const aplicarPos = () => {
    box.classList.toggle('emb', noTelefone);
    box.classList.remove('min');
  };

  // Acha a "janela" do jogo que contém o ecrã do telefone (para copiar o seu z-index).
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

  let ultimoZ = '2147483647', ultimoRaio = '0', corr = null;
  function posicionar() {
    const scr = document.querySelector('.m-ph-scr');
    if (scr && scr.getClientRects().length) {
      const r = scr.getBoundingClientRect();
      ultimoRect = { l: r.left, t: r.top, w: r.width, h: r.height };      // sem arredondar
      ultimoRaio = getComputedStyle(scr).borderRadius || '0';
      semTelDesde = 0;
      // fica logo a seguir à janela do telefone, com o mesmo z-index:
      // as janelas que o jogo põe por cima do telefone ficam por cima do painel também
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
      if (Date.now() - semTelDesde > 1500) return false;   // telefone fechado de verdade
      if (!host.isConnected) document.body.appendChild(host);
    }
    const { l, t, w, h } = ultimoRect;
    if (!corr) corr = { L: l, T: t, W: w, H: h };
    const montarCss = () => `all:initial;display:block;position:fixed;overflow:hidden;border-radius:${ultimoRaio};` +
      `left:${corr.L}px;top:${corr.T}px;width:${corr.W}px;height:${corr.H}px;z-index:${ultimoZ};`;
    let css = montarCss();
    if (css !== ultimoCss) { host.style.cssText = css; ultimoCss = css; }
    // auto-correção: mede onde o painel ficou de facto e ajusta ao ecrã do telefone
    // (compensa ancestrais com transform/scale e desvios de sub-pixel, no mesmo frame)
    const hr = host.getBoundingClientRect();
    if (hr.width > 1 && hr.height > 1 && corr.W > 0 && corr.H > 0) {
      const sx = hr.width / corr.W, sy = hr.height / corr.H;
      const eL = l - hr.left, eT = t - hr.top, eW = w - hr.width, eH = h - hr.height;
      if (Math.abs(eL) > 0.3 || Math.abs(eT) > 0.3 || Math.abs(eW) > 0.3 || Math.abs(eH) > 0.3) {
        corr.L += eL / sx; corr.T += eT / sy; corr.W += eW / sx; corr.H += eH / sy;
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
    ultimoRect = null; semTelDesde = 0; corr = null;
    if (!posicionar()) return false;
    noTelefone = true;
    aplicarPos(); atualizarBadge(); atualizarBarras();
    if (!raf) raf = requestAnimationFrame(seguir);
    return true;
  }

  function desmontar() {
    cancelAnimationFrame(raf); raf = 0;
    host.style.cssText = HOST_CSS; ultimoCss = ''; ultimoRect = null; corr = null;
    if (host.parentNode !== document.body) document.body.appendChild(host);
    noTelefone = false;
    aplicarPos(); atualizarBadge();
  }

  async function abrirTelefoneBot() {
    if (noTelefone) return;                                   // já aberto: não refaz nada
    if (!document.querySelector('.m-ph-scr')) {
      const b = document.querySelector('.m-hb[data-tip="Telefone (B)"]');
      if (!b) { warn('[bot] Botão do telefone não encontrado.'); return; }
      b.click();
      const t0 = Date.now();
      while (alive && !document.querySelector('.m-ph-scr') && Date.now() - t0 < 3000) await sleep(80);
    }
    montarNoTelefone();
  }

  function togglePainel(v) {
    const abrir = v === undefined ? !noTelefone : v;
    if (abrir) abrirTelefoneBot();
    else if (noTelefone) desmontar();
  }

  // botão Início do telefone fecha o app
  const onHome = (e) => { if (noTelefone && e.target.closest?.('.m-ph-home')) desmontar(); };
  document.addEventListener('click', onHome, true);

  // ================= APP "BOT" NO TELEFONE (.m-ph-apps) =================
  // Aparece no ecrã inicial do telefone, igual aos outros apps (Kianda, Mensagens, Kambas...).
  // Sem data-app (o jogo não o trata como app dele) e o clique não sobe para o jogo.
  const ICON_APP = ICON.bot.replace('class="ico"', 'class="m-ico"');

  function atualizarBadge() {
    if (!phoneBtn || !phoneBtn.isConnected) return;
    const n = Object.values(estado).filter(Boolean).length;
    const em = phoneBtn.querySelector('em');
    if (em) {
      em.textContent = pausa ? 'II' : String(n);
      em.style.display = (pausa || n) ? '' : 'none';
    }
    phoneBtn.title = `Kianda bot · ${pausa ? 'em pausa' : n + ' ligada' + (n === 1 ? '' : 's')} (Alt+V abre/esconde)`;
  }

  function injetarApp() {
    if (!alive) return;
    const grelha = document.querySelector('.m-ph-apps');
    if (!grelha) return;                                          // o telefone não está no ecrã inicial
    if (phoneBtn && phoneBtn.isConnected && phoneBtn.parentElement === grelha) return;
    grelha.querySelectorAll('#kiandaPhoneApp').forEach(e => e.remove());
    phoneBtn = document.createElement('button');
    phoneBtn.id = 'kiandaPhoneApp';
    phoneBtn.type = 'button';
    phoneBtn.className = 'm-ph-app';
    phoneBtn.innerHTML =
      `<span class="m-ph-aic" style="--ac:#cc092f">${ICON_APP}<em style="display:none"></em></span><small>Bot</small>`;
    phoneBtn.addEventListener('click', (e) => { e.preventDefault(); e.stopPropagation(); togglePainel(true); });
    grelha.prepend(phoneBtn);                                     // primeiro da lista
    atualizarBadge();
  }
  // o jogo redesenha o telefone ao abrir/fechar: se o app desaparecer, volta a pô-lo
  timers.push(setInterval(injetarApp, 300));
  injetarApp();

  // ================= CONTROLO =================
  const onKey = (e) => {
    const k = e.key.toLowerCase();
    if (e.altKey && (k === 'k' || k === 'v')) {
      e.preventDefault(); e.stopImmediatePropagation();      // o jogo não vê estes atalhos
      if (k === 'k') setPausa(!pausa); else togglePainel();
    }
  };
  window.addEventListener('keydown', onKey, true);

  function destruir() {
    alive = false;
    prendaAbort = true;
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
    phoneBtn?.remove();
    document.getElementById('kiandaPhoneApp')?.remove();
    document.getElementById('kiandaBarBtn')?.remove();
    console.log('Tudo parado.');
  }
  window.pararTudo = destruir;
  window.kiandaBot = {
    start: () => setPausa(false),
    stop: () => setPausa(true),
    destroy: destruir,
  };

  aplicarPos();
  refrescar();
  atualizarBarras();
  console.log('Kianda bot carregado. TUDO DESLIGADO. Usa o painel. Alt+K pausa/retoma. Alt+V abre/esconde. pararTudo() remove.');
})();
