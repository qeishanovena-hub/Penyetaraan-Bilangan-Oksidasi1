<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kalkulator Penyetaraan Redoks (Metode Biloks)</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-hover: #0284c7;
      --border: #334155;
      --success: #22c55e;
      --error: #ef4444;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }

    body {
      margin: 0;
      background-color: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      padding: 2rem 1rem;
    }

    .container {
      width: 100%;
      max-width: 780px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 2rem;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
    }

    h1 {
      margin-top: 0;
      font-size: 1.6rem;
      color: var(--accent);
    }

    p.subtitle {
      color: var(--muted);
      margin-bottom: 1.25rem;
      line-height: 1.5;
    }

    .label-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.5rem;
      font-size: 0.92rem;
      font-weight: 600;
    }

    .presets {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.25rem;
    }

    .preset-btn {
      background: #0f172a;
      color: var(--text);
      border: 1px solid var(--border);
      padding: 0.4rem 0.8rem;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.85rem;
      transition: 0.2s;
    }

    .preset-btn:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    .input-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
      margin-bottom: 1.25rem;
    }

    input[type="text"] {
      flex: 1 1 320px;
      padding: 0.85rem 1rem;
      border-radius: 10px;
      border: 2px solid var(--border);
      background: #0f172a;
      color: var(--text);
      font-size: 1.05rem;
    }

    input[type="text"]:focus {
      outline: none;
      border-color: var(--accent);
    }

    button.primary {
      background: var(--accent);
      color: #0f172a;
      font-weight: 700;
      border: none;
      padding: 0.85rem 1.4rem;
      border-radius: 10px;
      cursor: pointer;
      font-size: 1rem;
      transition: 0.2s;
    }

    button.primary:hover {
      background: var(--accent-hover);
      color: #fff;
    }

    button.secondary {
      background: transparent;
      color: var(--muted);
      font-weight: 600;
      border: 1px solid var(--border);
      padding: 0.85rem 1rem;
      border-radius: 10px;
      cursor: pointer;
      font-size: 0.95rem;
      transition: 0.2s;
    }

    button.secondary:hover {
      border-color: var(--text);
      color: var(--text);
    }

    .result-box {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.25rem;
      display: none;
    }

    .result-box.active {
      display: block;
    }

    .result-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
      margin-bottom: 0.4rem;
    }

    .share-btn {
      background: #1e293b;
      color: var(--accent);
      border: 1px solid var(--border);
      padding: 0.35rem 0.75rem;
      border-radius: 6px;
      font-size: 0.8rem;
      cursor: pointer;
    }

    .share-btn:hover {
      border-color: var(--accent);
    }

    .balanced-eq {
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--success);
      margin-bottom: 1rem;
      word-break: break-word;
    }

    .error-msg {
      color: var(--error);
      font-weight: 600;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 0.75rem;
      font-size: 0.92rem;
    }

    th, td {
      text-align: left;
      padding: 0.6rem 0.75rem;
      border-bottom: 1px solid var(--border);
    }

    th {
      color: var(--muted);
      font-weight: 600;
    }

    .badge-ox {
      color: #fbbf24;
      font-weight: 600;
    }

    .badge-red {
      color: #38bdf8;
      font-weight: 600;
    }

    .hint {
      margin-top: 1.25rem;
      font-size: 0.85rem;
      color: var(--muted);
      line-height: 1.5;
    }

    code {
      background: #0f172a;
      padding: 0.15rem 0.4rem;
      border-radius: 4px;
      color: var(--accent);
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Penyetaraan Reaksi Redoks (Metode Biloks)</h1>
    <p class="subtitle">
      Ketik atau ganti persamaan reaksi kimia di bawah ini, lalu tekan <strong>Setarakan</strong> (atau tombol <strong>Enter</strong>).
    </p>

    <div class="label-row">
      <span>Masukkan Persamaan Reaksi:</span>
      <span style="color: var(--muted); font-weight: 400; font-size: 0.82rem;">Bebas diedit</span>
    </div>

    <div class="input-group">
      <input
        type="text"
        id="reactionInput"
        placeholder="Ketik reaksi di sini, misal: Zn + NO3- + H+ -> Zn^2+ + NH4+ + H2O"
        value="MnO4- + C2O4^2- + H+ -> Mn^2+ + CO2 + H2O"
      />
      <button class="primary" onclick="solveReaction()">Setarakan</button>
      <button class="secondary" onclick="clearInput()">Hapus</button>
    </div>

    <div class="presets">
      <span style="color: var(--muted); font-size: 0.85rem; align-self: center;">Contoh cepat:</span>
      <button class="preset-btn" onclick="setExample('MnO4- + C2O4^2- + H+ -> Mn^2+ + CO2 + H2O')">Asam 1</button>
      <button class="preset-btn" onclick="setExample('Cr2O7^2- + Fe^2+ + H+ -> Cr^3+ + Fe^3+ + H2O')">Asam 2</button>
      <button class="preset-btn" onclick="setExample('MnO4- + I- + H2O -> MnO2 + I2 + OH-')">Basa</button>
      <button class="preset-btn" onclick="setExample('Cu + HNO3 -> Cu(NO3)2 + NO + H2O')">Molekuler</button>
    </div>

    <div id="resultBox" class="result-box"></div>

    <div class="hint">
      <strong>Cara penulisan:</strong><br />
      • Pemisah reaktan &amp; produk: gunakan <code>-&gt;</code> atau <code>=</code><br />
      • Muatan ion: bisa ditulis <code>Fe^2+</code>, <code>Fe2+</code>, atau <code>C2O4^2-</code><br />
      • Pastikan menyertakan spesi pelengkap seperti <code>H+</code>, <code>OH-</code>, dan <code>H2O</code> jika reaksi berlangsung dalam suasana asam/basa.
    </div>
  </div>

  <script>
    // --- Utilitas Pecahan Eksak ---
    function gcd(a, b) {
      a = Math.abs(a);
      b = Math.abs(b);
      while (b !== 0) {
        const t = b;
        b = a % b;
        a = t;
      }
      return a;
    }

    function lcm(a, b) {
      return a === 0 || b === 0 ? 0 : Math.abs(a * b) / gcd(a, b);
    }

    function makeFrac(n, d = 1) {
      if (d === 0) throw new Error("Pembagian dengan nol.");
      if (d < 0) { n = -n; d = -d; }
      const g = gcd(n, d);
      return { n: n / g, d: d / g };
    }

    const subFrac = (a, b) => makeFrac(a.n * b.d - b.n * a.d, a.d * b.d);
    const mulFrac = (a, b) => makeFrac(a.n * b.n, a.d * b.d);
    const divFrac = (a, b) => makeFrac(a.n * b.d, a.d * b.n);

    // --- Pengurai Rumus Kimia & Muatan ---
    function parseSpecies(raw) {
      let str = raw.trim();
      let charge = 0;

      // Tangani muatan dengan caret (^2-, ^2+, ^-, ^+)
      const caretCharge = str.match(/\^(\d*)([+-])$/);
      if (caretCharge) {
        const mag = caretCharge[1] ? parseInt(caretCharge[1], 10) : 1;
        charge = caretCharge[2] === "+" ? mag : -mag;
        str = str.slice(0, caretCharge.index);
      } else {
        // Tangani muatan tanpa caret di akhir, misal MnO4-, Fe2+, SO42- (jika ditulis SO4^2- lebih aman, tapi dukung juga Fe2+)
        const plainCharge = str.match(/([+-])$/);
        if (plainCharge && str.length > 1) {
          const sign = plainCharge[1] === "+" ? 1 : -1;
          let body = str.slice(0, -1);
          // Cek apakah ada angka muatan tepat sebelum tanda +/- (misal Fe2+ -> Fe dan 2+)
          const trailingNum = body.match(/([A-Za-z\)])(\d+)$/);
          if (trailingNum && /[a-z\)]/.test(trailingNum[1])) {
            // Contoh: Fe2+ -> huruf kecil 'e' diikuti '2+' berarti muatan 2+
            charge = sign * parseInt(trailingNum[2], 10);
            body = body.slice(0, body.length - trailingNum[2].length);
          } else {
            charge = sign;
          }
          str = body;
        }
      }

      // Uraikan tanda kurung seperti (NO3)2
      while (str.includes("(")) {
        str = str.replace(/\(([^()]+)\)(\d*)/g, (_, inner, multStr) => {
          const mult = multStr ? parseInt(multStr, 10) : 1;
          return inner.replace(/([A-Z][a-z]*)(\d*)/g, (__, el, cntStr) => {
            const cnt = cntStr ? parseInt(cntStr, 10) : 1;
            return `${el}${cnt * mult}`;
          });
        });
      }

      const elements = {};
      const regex = /([A-Z][a-z]*)(\d*)/g;
      let match;
      let consumed = "";
      while ((match = regex.exec(str)) !== null) {
        const el = match[1];
        const cnt = match[2] ? parseInt(match[2], 10) : 1;
        elements[el] = (elements[el] || 0) + cnt;
        consumed += match[0];
      }

      if (consumed !== str || Object.keys(elements).length === 0) {
        throw new Error(`Rumus kimia tidak dikenali: "${raw}". Untuk ion poliatom bermuatan >1, gunakan tanda '^', misal C2O4^2-.`);
      }

      return { raw: raw.trim(), elements, charge };
    }

    // --- Estimasi Bilangan Oksidasi ---
    const GROUP1 = new Set(["Li", "Na", "K", "Rb", "Cs", "Fr"]);
    const GROUP2 = new Set(["Be", "Mg", "Ca", "Sr", "Ba", "Ra"]);

    function estimateOxidationStates(parsed) {
      const { elements, charge } = parsed;
      const keys = Object.keys(elements);
      const ox = {};

      if (keys.length === 1) {
        const el = keys[0];
        ox[el] = charge / elements[el];
        return ox;
      }

      for (const el of keys) {
        if (el === "F") ox[el] = -1;
        else if (GROUP1.has(el)) ox[el] = 1;
        else if (GROUP2.has(el)) ox[el] = 2;
        else if (el === "Al") ox[el] = 3;
      }

      if ("H" in elements && !("H" in ox)) {
        const nonMetals = keys.filter((k) => !GROUP1.has(k) && !GROUP2.has(k) && k !== "Al");
        ox["H"] = nonMetals.length === 1 ? -1 : 1;
      }

      if ("O" in elements && !("O" in ox)) {
        ox["O"] = parsed.raw === "H2O2" ? -1 : -2;
      }

      const unknown = keys.filter((k) => !(k in ox));
      if (unknown.length === 1) {
        const target = unknown[0];
        let knownSum = 0;
        for (const k of keys) {
          if (k !== target) knownSum += ox[k] * elements[k];
        }
        ox[target] = (charge - knownSum) / elements[target];
      }

      return ox;
    }

    // --- Penyelesai Matriks Stoikiometri ---
    function balanceEquations(reactants, products) {
      const all = [...reactants, ...products];
      const nCols = all.length;
      const elementSet = new Set();
      all.forEach((sp) => Object.keys(sp.elements).forEach((el) => elementSet.add(el)));

      const matrix = [];

      for (const el of elementSet) {
        const row = all.map((sp, idx) => {
          const val = sp.elements[el] || 0;
          return makeFrac(idx < reactants.length ? val : -val, 1);
        });
        matrix.push(row);
      }

      const chargeRow = all.map((sp, idx) =>
        makeFrac(idx < reactants.length ? sp.charge : -sp.charge, 1)
      );
      matrix.push(chargeRow);

      const nRows = matrix.length;
      let pivotRow = 0;
      const pivotCols = [];

      for (let col = 0; col < nCols && pivotRow < nRows; col++) {
        let sel = pivotRow;
        while (sel < nRows && matrix[sel][col].n === 0) sel++;
        if (sel === nRows) continue;

        [matrix[pivotRow], matrix[sel]] = [matrix[sel], matrix[pivotRow]];
        const pivotVal = matrix[pivotRow][col];
        for (let c = col; c < nCols; c++) {
          matrix[pivotRow][c] = divFrac(matrix[pivotRow][c], pivotVal);
        }

        for (let r = 0; r < nRows; r++) {
          if (r !== pivotRow && matrix[r][col].n !== 0) {
            const factor = matrix[r][col];
            for (let c = col; c < nCols; c++) {
              matrix[r][c] = subFrac(matrix[r][c], mulFrac(factor, matrix[pivotRow][c]));
            }
          }
        }

        pivotCols.push(col);
        pivotRow++;
      }

      const freeCols = [];
      for (let c = 0; c < nCols; c++) {
        if (!pivotCols.includes(c)) freeCols.push(c);
      }

      if (freeCols.length !== 1) {
        throw new Error("Reaksi tidak dapat disetarakan secara tunggal. Pastikan spesi seperti H+, OH-, atau H2O sudah ditulis.");
      }

      const freeCol = freeCols[0];
      const solFracs = Array(nCols).fill(makeFrac(0, 1));
      solFracs[freeCol] = makeFrac(1, 1);

      for (let r = 0; r < pivotCols.length; r++) {
        const pCol = pivotCols[r];
        solFracs[pCol] = mulFrac(makeFrac(-1, 1), matrix[r][freeCol]);
      }

      let commonDenom = 1;
      for (const f of solFracs) commonDenom = lcm(commonDenom, f.d);

      let ints = solFracs.map((f) => (f.n * commonDenom) / f.d);
      if (ints.every((v) => v < 0)) ints = ints.map((v) => -v);

      if (ints.some((v) => v <= 0)) {
        throw new Error("Koefisien tidak valid. Periksa kembali rumus spesi atau muatan ion.");
      }

      let commonGcd = ints[0];
      for (let i = 1; i < ints.length; i++) commonGcd = gcd(commonGcd, ints[i]);
      return ints.map((v) => v / commonGcd);
    }

    function setExample(eq) {
      const input = document.getElementById("reactionInput");
      input.value = eq;
      solveReaction();
    }

    function clearInput() {
      const input = document.getElementById("reactionInput");
      input.value = "";
      input.focus();
      document.getElementById("resultBox").classList.remove("active");
    }

    function copyShareLink(btn) {
      const eq = document.getElementById("reactionInput").value.trim();
      const url = new URL(window.location.href);
      url.searchParams.set("eq", eq);
      navigator.clipboard.writeText(url.toString()).then(() => {
        const oldText = btn.textContent;
        btn.textContent = "Link Tersalin!";
        setTimeout(() => (btn.textContent = oldText), 2000);
      });
    }

    function solveReaction() {
      const input = document.getElementById("reactionInput").value;
      const resultBox = document.getElementById("resultBox");
      resultBox.classList.add("active");

      try {
        const parts = input.split(/->|→|=/);
        if (parts.length !== 2) {
          throw new Error("Gunakan tanda '->' atau '=' untuk memisahkan ruas kiri (reaktan) dan ruas kanan (produk).");
        }

        // Pisahkan spesi berdasarkan '+' yang bukan bagian dari muatan ion
        const splitSpecies = (side) =>
          side
            .trim()
            .split(/\s+\+\s+|(?<=[A-Za-z0-9\)])\+(?=[A-Z])/)
            .map((s) => s.trim())
            .filter(Boolean);

        const reactantStrs = splitSpecies(parts[0]);
        const productStrs = splitSpecies(parts[1]);

        if (reactantStrs.length === 0 || productStrs.length === 0) {
          throw new Error("Reaktan dan produk tidak boleh kosong.");
        }

        const reactants = reactantStrs.map(parseSpecies);
        const products = productStrs.map(parseSpecies);
        const coeffs = balanceEquations(reactants, products);

        const rCoeffs = coeffs.slice(0, reactants.length);
        const pCoeffs = coeffs.slice(reactants.length);

        const formatSide = (list, cList) =>
          list.map((sp, i) => `${cList[i] === 1 ? "" : cList[i]}${sp.raw}`).join(" + ");

        const balancedStr = `${formatSide(reactants, rCoeffs)} → ${formatSide(products, pCoeffs)}`;

        // Analisis perubahan biloks
        const rOxMap = {};
        const pOxMap = {};
        reactants.forEach((sp) => {
          const ox = estimateOxidationStates(sp);
          for (const [el, val] of Object.entries(ox)) {
            if (!rOxMap[el]) rOxMap[el] = [];
            rOxMap[el].push({ spesi: sp.raw, biloks: val });
          }
        });
        products.forEach((sp) => {
          const ox = estimateOxidationStates(sp);
          for (const [el, val] of Object.entries(ox)) {
            if (!pOxMap[el]) pOxMap[el] = [];
            pOxMap[el].push({ spesi: sp.raw, biloks: val });
          }
        });

        let rowsHtml = "";
        for (const el of Object.keys(rOxMap)) {
          if (!pOxMap[el]) continue;
          for (const rItem of rOxMap[el]) {
            for (const pItem of pOxMap[el]) {
              if (rItem.biloks !== pItem.biloks) {
                const diff = pItem.biloks - rItem.biloks;
                const status =
                  diff > 0
                    ? `<span class="badge-ox">Oksidasi (+${diff})</span>`
                    : `<span class="badge-red">Reduksi (${diff})</span>`;
                rowsHtml += `
                  <tr>
                    <td><strong>${el}</strong></td>
                    <td>${rItem.spesi} (${rItem.biloks >= 0 ? "+" + rItem.biloks : rItem.biloks})</td>
                    <td>${pItem.spesi} (${pItem.biloks >= 0 ? "+" + pItem.biloks : pItem.biloks})</td>
                    <td>${status}</td>
                  </tr>
                `;
              }
            }
          }
        }

        resultBox.innerHTML = `
          <div class="result-header">
            <span style="color: var(--muted); font-size: 0.85rem;">Persamaan Reaksi Setara:</span>
            <button class="share-btn" onclick="copyShareLink(this)">Salin Link Soal</button>
          </div>
          <div class="balanced-eq">${balancedStr}</div>
          ${
            rowsHtml
              ? `<table>
                  <thead>
                    <tr>
                      <th>Unsur</th>
                      <th>Biloks Awal</th>
                      <th>Biloks Akhir</th>
                      <th>Perubahan</th>
                    </tr>
                  </thead>
                  <tbody>${rowsHtml}</tbody>
                </table>`
              : `<div style="color: var(--muted); font-size: 0.9rem;">Tidak terdeteksi perubahan biloks pada aturan standar.</div>`
          }
        `;
      } catch (err) {
        resultBox.innerHTML = `<div class="error-msg">Error: ${err.message}</div>`;
      }
    }

    // Dukung tombol Enter di kolom input
    document.getElementById("reactionInput").addEventListener("keydown", function (e) {
      if (e.key === "Enter") {
        solveReaction();
      }
    });

    // Muat persamaan dari parameter URL jika ada (?eq=...)
    window.addEventListener("DOMContentLoaded", () => {
      const params = new URLSearchParams(window.location.search);
      const sharedEq = params.get("eq");
      if (sharedEq) {
        document.getElementById("reactionInput").value = sharedEq;
      }
      solveReaction();
    });
  </script>
</body>
</html>
