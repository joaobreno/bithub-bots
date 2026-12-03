---
name: Imagem de férias
description: Gere um PNG por período do plano de férias, com a janela de férias, os dias de folga extra que não gastam férias e os feriados devolvidos pelo optimize_vacation; use sempre que entregar um plano de férias.
---

# Imagem de férias

Transforma cada período do plano em um PNG no padrão visual da FPF: cartão escuro, calendário do mês (ou dos meses) e a faixa das férias.

Marcações do calendário:

- **Início e fim:** círculo verde-limão no primeiro e no último dia da janela.
- **Férias:** faixa verde contínua nos dias que gastam férias.
- **Folga extra:** faixa hachurada e número em destaque nos dias de `bonus` (fim de semana ou feriado colado à janela). São os dias que a otimização ganhou sem gastar férias.
- **Feriado:** ponto azul sob o número; o nome aparece no rodapé.

Os cards de cima mostram dias de férias, folga total com os extras, saída (primeiro dia de folga) e retorno (primeiro dia útil depois da folga).

## Preparar (uma vez por conversa)

1. Crie a pasta `ferias-png` na pasta temporária do sistema (`%TEMP%` no Windows, `$TMPDIR` ou `/tmp` no macOS e Linux).
2. Grave nela os dois arquivos abaixo pelo shell, sem alterar o conteúdo: o template como `ferias-template.txt` e o script como `gerar_ferias.py`. Use a extensão `.txt` no template: um arquivo `.html` pode abrir sozinho no navegador ao lado do chat.
3. Requisito: Python 3. O script usa o Playwright se estiver instalado; senão, usa o Edge ou o Chrome em modo headless. Não instale nada sem o usuário pedir. Se faltar tudo, mostre a mensagem de erro do script e entregue o plano em texto.

## Montar os argumentos

Para cada período, leia a opção escolhida na resposta do `optimize_vacation`:

| Argumento | De onde vem |
|---|---|
| `--inicio`, `--fim` | `window.start` e `window.end` |
| `--folga-inicio`, `--folga-fim` | `rest_period.start` e `rest_period.end`. Se não vierem, use o primeiro e o último dia do `calendar` com `marker` |
| `--feriados` | Os dias do `calendar` com `day_type` `holiday`, no formato `AAAA-MM-DD:Nome`, separados por vírgula. Tire vírgulas do nome |
| `--rotulo` | `Período 1 de 3` com férias divididas; `Férias` (omita) com período único; `Opção 2` para uma alternativa |
| `--nome` | Opcional. Título do card; padrão "Período de férias" |
| `--saida` | `ferias/periodo-<n>_<inicio>.png` na pasta de trabalho atual |

Não use `|`, `;`, `&` nem `^` nos argumentos: no Windows eles quebram a linha de comando.

## Gerar

```bash
python "<pasta temporária>/ferias-png/gerar_ferias.py" --inicio 2026-12-21 --fim 2027-01-09 --folga-inicio 2026-12-19 --folga-fim 2027-01-10 --feriados "2026-12-25:Natal,2027-01-01:Confraternização Universal" --rotulo "Período 1 de 2" --saida "ferias/periodo-1_2026-12-21.png"
```

Rode só esse comando, uma vez por período. O script cria uma cópia temporária do HTML, captura a imagem num navegador invisível e apaga a cópia.

Não abra o template nem nenhum arquivo `.html` no navegador do Bithub, em outro navegador ou com `start`/`open`, e não use as ferramentas `bithub_browser_*` nesta habilidade, nem para conferir. O usuário vê só o PNG final.

O script imprime o caminho absoluto do PNG. Se a linha começar com `Erro:`, corrija o argumento indicado e rode de novo.

Uma imagem mostra até três meses, contando a folga extra. Um período nunca passa disso, porque a ferramenta limita a janela a 30 dias.

## Conferir e entregar

- A folga total do card tem de ser igual a `rest_period.total_days`, e os extras a `rest_period.bonus_days`. Se não bater, confira `--folga-inicio` e `--folga-fim` antes de entregar.
- Anexe cada PNG na resposta, na ordem dos períodos, e escreva o caminho do arquivo embaixo.
- Não desenhe calendário em texto no lugar da imagem.

## Template (ferias-template.txt)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Período de férias</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,600;9..40,700&display=block" rel="stylesheet">
<style>
:root{--font:"DM Sans",system-ui,sans-serif;--xs:10px;--sm:12px;--md:14px;--base:16px;--lg:18px;--xl:22px;--x2:28px;
--s1:4px;--s2:8px;--s3:12px;--s4:16px;--s5:20px;--s6:24px;--s8:32px;--s12:48px;--r-md:10px;--r-xl:24px;--full:9999px;--cell:40px;
--bg:#383839;--surface:#1E1E1F;--sunken:rgba(0,0,0,.2);--border:rgba(255,255,255,.1);
--c1:rgba(255,255,255,.95);--c2:rgba(255,255,255,.65);--c3:rgba(255,255,255,.4);
--primary:#B3C50E;--primary-light:#D4E038;--primary-subtle:rgba(179,197,14,.15);--on-primary:#222223;--info:#2D8FD4;
--hatch:repeating-linear-gradient(135deg,rgba(212,224,56,.30) 0 2px,rgba(212,224,56,.06) 2px 7px)}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:var(--font);background:transparent;-webkit-font-smoothing:antialiased}
.canvas{display:inline-block;padding:var(--s6);background:var(--bg)}
.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r-xl);padding:var(--s8);color:var(--c1)}
.eyebrow{display:flex;align-items:center;gap:var(--s2);font-size:var(--sm);font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:var(--c3)}
.eyebrow::before{content:"";width:var(--s2);height:var(--s2);border-radius:var(--full);background:var(--primary)}
.title{margin-top:var(--s2);font-size:var(--x2);font-weight:700;line-height:1.1;letter-spacing:-.03em}
.subtitle{margin-top:var(--s1);font-size:var(--md);color:var(--c2)}
.stats{display:flex;gap:var(--s3);margin-top:var(--s6)}
.stat{flex:1;background:var(--sunken);border-radius:var(--r-md);padding:var(--s3) var(--s4)}
.stat-label{font-size:var(--xs);font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--c3)}
.stat-value{margin-top:var(--s1);font-size:var(--lg);font-weight:700;line-height:1.1;white-space:nowrap}
.stat-value small{font-size:var(--md);font-weight:500;color:var(--c2)}
.stat-value em{font-style:normal;font-size:var(--sm);font-weight:600;color:var(--primary-light)}
.months{display:flex;gap:var(--s12);margin-top:var(--s8)}
.month-name{font-size:var(--lg);font-weight:600;margin-bottom:var(--s4)}
.month-name span{color:var(--c3);font-weight:500}
.grid{display:grid;grid-template-columns:repeat(7,var(--cell));row-gap:var(--s1)}
.weekday{height:var(--s6);display:flex;align-items:center;justify-content:center;font-size:var(--xs);font-weight:600;letter-spacing:.08em;color:var(--c3)}
.day{position:relative;height:var(--cell);display:flex;align-items:center;justify-content:center}
.num{position:relative;z-index:1;width:var(--cell);height:var(--cell);border-radius:var(--full);display:flex;align-items:center;justify-content:center;font-size:var(--md);font-weight:500;color:var(--c1)}
.day.weekend .num{color:var(--c3)}
.day.band::before{content:"";position:absolute;inset:0;background:var(--primary-subtle)}
.day.band .num{color:var(--c1);font-weight:600}
.day.bonus::before{background:var(--hatch)}
.day.bonus .num{color:var(--primary-light);font-weight:700}
.day.round-left::before{border-top-left-radius:var(--full);border-bottom-left-radius:var(--full)}
.day.round-right::before{border-top-right-radius:var(--full);border-bottom-right-radius:var(--full)}
.day.half-left::before{left:50%;border-radius:0}
.day.half-right::before{right:50%;border-radius:0}
.day.half-left.half-right::before,.day.half-left.round-right::before,.day.half-right.round-left::before{display:none}
.day.edge .num{background:var(--primary);color:var(--on-primary);font-weight:700}
.day.holiday .num::after{content:"";position:absolute;bottom:var(--s1);width:var(--s1);height:var(--s1);border-radius:var(--full);background:var(--info)}
.card.single{--cell:48px;display:flex;flex-direction:column}
.card.single .layout{flex:1;display:flex;align-items:stretch;gap:var(--s12);margin-top:var(--s8)}
.card.single .stats{flex-direction:column;flex:1;margin-top:0}
.card.single .stat{display:flex;flex-direction:column;justify-content:center;padding:var(--s4) var(--s5)}
.card.single .stat-value{font-size:var(--xl)}
.card.single .months{margin-top:0}
.card.single .num{font-size:var(--base)}
.footer{margin-top:var(--s6);padding-top:var(--s5);border-top:1px solid var(--border)}
.legend{display:flex;flex-wrap:wrap;gap:var(--s3) var(--s5);font-size:var(--sm);color:var(--c2)}
.legend-item{display:flex;align-items:center;gap:var(--s2)}
.sw{border-radius:var(--full)}
.sw-edge{width:var(--s4);height:var(--s4);background:var(--primary)}
.sw-band{width:var(--s6);height:var(--s3);background:var(--primary-subtle)}
.sw-bonus{width:var(--s6);height:var(--s3);background:var(--hatch)}
.sw-holiday{width:var(--s2);height:var(--s2);background:var(--info)}
.holidays{margin-top:var(--s3);font-size:var(--sm);color:var(--c3);line-height:1.5}
.holidays b{font-weight:600;color:var(--c2)}
.error{font-size:var(--base)}
</style>
</head>
<body>
<div class="canvas" id="canvas"><div class="card" id="card"></div></div>
<script>
(() => {
  const MESES = ["Janeiro","Fevereiro","Março","Abril","Maio","Junho","Julho","Agosto","Setembro","Outubro","Novembro","Dezembro"];
  const MES = ["jan","fev","mar","abr","mai","jun","jul","ago","set","out","nov","dez"];
  const SEM = ["dom","seg","ter","qua","qui","sex","sáb"];
  const q = new URLSearchParams(location.search);
  const card = document.getElementById("card");
  const done = (state) => {
    const r = document.getElementById("canvas").getBoundingClientRect();
    Object.assign(document.body.dataset, { w: Math.ceil(r.width), h: Math.ceil(r.height), ready: state });
  };
  const fail = (msg) => { card.innerHTML = `<p class="error">${msg}</p>`; done("error"); };
  const parse = (s) => {
    const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec((s || "").trim());
    if (!m) return null;
    const d = new Date(+m[1], +m[2] - 1, +m[3]);
    return d.getMonth() === +m[2] - 1 && d.getDate() === +m[3] ? d : null;
  };
  const add = (d, n) => new Date(d.getFullYear(), d.getMonth(), d.getDate() + n);
  const key = (d) => `${d.getFullYear()}-${d.getMonth()}-${d.getDate()}`;
  const fmt = (d) => `${d.getDate()} ${MES[d.getMonth()]}`;
  const esc = (s) => s.replace(/[&<>"']/g, (c) => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));
  const days = (a, b) => Math.round((b - a) / 86400000) + 1;
  const weekend = (d) => d.getDay() === 0 || d.getDay() === 6;

  // Feriados vêm da resposta do optimize_vacation: "AAAA-MM-DD:Nome,AAAA-MM-DD:Nome"
  const feriados = new Map();
  for (const item of (q.get("feriados") || "").split(",")) {
    if (!item.trim()) continue;
    const [data, ...nome] = item.split(":");
    const d = parse(data);
    if (!d) return fail(`Feriado inválido: <b>${esc(item)}</b>. Use AAAA-MM-DD:Nome.`);
    feriados.set(key(d), { d, nome: nome.join(":").trim() });
  }
  const holiday = (d) => feriados.has(key(d));

  const inicio = parse(q.get("inicio")), fim = parse(q.get("fim"));
  if (!inicio || !fim) return fail("Informe <b>inicio</b> e <b>fim</b> no formato AAAA-MM-DD.");
  if (fim < inicio) return fail("A data de fim é anterior à data de início.");
  const fi = q.get("folga_inicio") ? parse(q.get("folga_inicio")) : inicio;
  const ff = q.get("folga_fim") ? parse(q.get("folga_fim")) : fim;
  if (!fi || !ff || fi > inicio || ff < fim) return fail("A folga precisa conter a janela de férias: <b>folga_inicio</b> ≤ inicio e <b>folga_fim</b> ≥ fim.");

  const span = (ff.getFullYear() - fi.getFullYear()) * 12 + ff.getMonth() - fi.getMonth();
  if (span > 2) return fail("A folga passa de três meses. Gere uma imagem por período.");

  const ferias = days(inicio, fim), folga = days(fi, ff), extra = folga - ferias;
  let retorno = add(ff, 1);
  while (weekend(retorno) || holiday(retorno)) retorno = add(retorno, 1);

  const nome = (q.get("nome") || "").trim();
  const rotulo = (q.get("rotulo") || "").trim();
  const faixa = inicio.getFullYear() === fim.getFullYear()
    ? `${fmt(inicio)} a ${fmt(fim)} de ${fim.getFullYear()}`
    : `${fmt(inicio)} de ${inicio.getFullYear()} a ${fmt(fim)} de ${fim.getFullYear()}`;

  const month = (y, m) => {
    const first = new Date(y, m, 1), last = new Date(y, m + 1, 0).getDate();
    let cells = ["D","S","T","Q","Q","S","S"].map((s) => `<div class="weekday">${s}</div>`).join("");
    cells += `<div class="day"></div>`.repeat(first.getDay());
    for (let n = 1; n <= last; n++) {
      const d = new Date(y, m, n), cls = ["day"];
      if (weekend(d)) cls.push("weekend");
      if (holiday(d)) cls.push("holiday");
      if (d >= fi && d <= ff) {
        const bonus = d < inicio || d > fim;
        cls.push("band", bonus ? "bonus" : "vac");
        if (+d === +inicio || +d === +fim) cls.push("edge");
        if (+d === +fi) cls.push(bonus ? "round-left" : "half-left");
        if (+d === +ff) cls.push(bonus ? "round-right" : "half-right");
        if (d.getDay() === 0 || n === 1) cls.push("round-left");
        if (d.getDay() === 6 || n === last) cls.push("round-right");
      }
      cells += `<div class="${cls.join(" ")}"><span class="num">${n}</span></div>`;
    }
    cells += `<div class="day"></div>`.repeat(42 - first.getDay() - last);
    return `<section><h2 class="month-name">${MESES[m]} <span>${y}</span></h2><div class="grid">${cells}</div></section>`;
  };
  const months = [];
  for (let i = 0; i <= span; i++) { const d = new Date(fi.getFullYear(), fi.getMonth() + i, 1); months.push(month(d.getFullYear(), d.getMonth())); }
  if (span === 0) card.classList.add("single");

  const noPeriodo = [...feriados.values()].filter((h) => h.d >= fi && h.d <= ff).sort((a, b) => a.d - b.d);
  const listaFeriados = noPeriodo.length
    ? `<p class="holidays">${noPeriodo.length === 1 ? "Feriado" : "Feriados"} na folga: ${noPeriodo.map((h) => `<b>${fmt(h.d)}</b> ${esc(h.nome)}`).join(" · ")}</p>` : "";
  const plural = (n, um, varios) => `${n} <small>${n === 1 ? um : varios}</small>`;

  card.innerHTML = `
    <div class="eyebrow">${rotulo ? esc(rotulo) : "Férias"}</div>
    <h1 class="title">${nome ? esc(nome) : "Período de férias"}</h1>
    <p class="subtitle">${faixa}</p>
    <div class="layout">
      <div class="stats">
        <div class="stat"><div class="stat-label">Férias</div><div class="stat-value">${plural(ferias, "dia", "dias")}</div></div>
        <div class="stat"><div class="stat-label">Folga total</div><div class="stat-value">${plural(folga, "dia", "dias")}${extra ? ` <em>+${extra} extra${extra === 1 ? "" : "s"}</em>` : ""}</div></div>
        <div class="stat"><div class="stat-label">Saída</div><div class="stat-value">${fmt(fi)} <small>${SEM[fi.getDay()]}</small></div></div>
        <div class="stat"><div class="stat-label">Retorno</div><div class="stat-value">${fmt(retorno)} <small>${SEM[retorno.getDay()]}</small></div></div>
      </div>
      <div class="months">${months.join("")}</div>
    </div>
    <div class="footer">
      <div class="legend">
        <span class="legend-item"><span class="sw sw-edge"></span>Início e fim</span>
        <span class="legend-item"><span class="sw sw-band"></span>Férias</span>
        <span class="legend-item"><span class="sw sw-bonus"></span>Folga extra, sem gastar férias</span>
        <span class="legend-item"><span class="sw sw-holiday"></span>Feriado</span>
      </div>
      ${listaFeriados}
    </div>`;

  document.fonts.ready.then(() => {
    if (card.classList.contains("single")) {
      const { width, height } = card.getBoundingClientRect();
      const side = Math.ceil(Math.max(width, height));
      card.style.width = card.style.height = `${side}px`;
    }
    done("ok");
  });
})();
</script>
</body>
</html>
```

## gerar_ferias.py

```python
"""Gera o PNG de um período de férias a partir de ferias-template.txt (mesma pasta)."""
import argparse, os, re, shutil, subprocess, sys, tempfile
from pathlib import Path
from urllib.parse import urlencode

TEMPLATE = Path(__file__).with_name("ferias-template.txt")
BROWSERS = [
    r"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe",
    r"C:\Program Files\Microsoft\Edge\Application\msedge.exe",
    r"C:\Program Files\Google\Chrome\Application\chrome.exe",
    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome",
    "/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge",
]


def with_playwright(url, saida, escala):
    from playwright.sync_api import sync_playwright
    with sync_playwright() as p:
        for opts in ({}, {"channel": "msedge"}, {"channel": "chrome"}):
            try:
                browser = p.chromium.launch(**opts)
                break
            except Exception:
                browser = None
        if browser is None:
            raise RuntimeError("Playwright sem navegador")
        page = browser.new_page(viewport={"width": 1600, "height": 1000}, device_scale_factor=escala)
        page.goto(url, wait_until="networkidle")
        page.wait_for_selector("body[data-ready]")
        if page.get_attribute("body", "data-ready") == "error":
            erro = page.inner_text("#card")
            browser.close()
            sys.exit(f"Erro: {erro}")
        page.locator("#canvas").screenshot(path=str(saida))
        browser.close()


def with_headless(url, saida, escala):
    exe = next((b for b in BROWSERS if Path(b).exists()), None) or shutil.which("chromium") or shutil.which("google-chrome")
    if not exe:
        sys.exit("Erro: instale o Playwright (pip install playwright) ou o Edge/Chrome.")
    perfil = tempfile.mkdtemp()
    base = [exe, "--headless=new", "--disable-gpu", "--hide-scrollbars", f"--user-data-dir={perfil}", "--virtual-time-budget=8000"]
    dom = subprocess.run(base + ["--dump-dom", url], capture_output=True, text=True, encoding="utf-8").stdout
    m = re.search(r'<body[^>]*data-w="(\d+)"[^>]*data-h="(\d+)"[^>]*data-ready="(\w+)"', dom)
    if not m:
        sys.exit("Erro: o navegador não renderizou a página.")
    if m.group(3) == "error":
        sys.exit("Erro: " + re.sub(r"<[^>]+>", "", re.search(r'class="error">(.*?)</p>', dom).group(1)))
    subprocess.run(base + [f"--force-device-scale-factor={escala}", f"--window-size={m.group(1)},{m.group(2)}",
                           f"--screenshot={saida.resolve()}", url], capture_output=True)
    shutil.rmtree(perfil, ignore_errors=True)
    if not saida.exists():
        sys.exit("Erro: o navegador não gerou o PNG.")


def main():
    ap = argparse.ArgumentParser(description="Gera o PNG de um período de férias.")
    ap.add_argument("--inicio", required=True, help="window.start (AAAA-MM-DD)")
    ap.add_argument("--fim", required=True, help="window.end (AAAA-MM-DD)")
    ap.add_argument("--folga-inicio", default="", help="rest_period.start")
    ap.add_argument("--folga-fim", default="", help="rest_period.end")
    ap.add_argument("--feriados", default="", help='"AAAA-MM-DD:Nome,AAAA-MM-DD:Nome"')
    ap.add_argument("--rotulo", default="", help='Ex.: "Período 1 de 3" ou "Opção 2"')
    ap.add_argument("--nome", default="", help="Título do card")
    ap.add_argument("--saida", default=None, help="Arquivo PNG")
    ap.add_argument("--escala", type=float, default=2)
    a = ap.parse_args()

    saida = Path(a.saida or f"ferias_{a.inicio}_{a.fim}.png")
    saida.parent.mkdir(parents=True, exist_ok=True)
    query = {"inicio": a.inicio, "fim": a.fim, "folga_inicio": a.folga_inicio, "folga_fim": a.folga_fim,
             "feriados": a.feriados, "rotulo": a.rotulo, "nome": a.nome}
    pasta = Path(tempfile.mkdtemp())
    html = pasta / "ferias.html"
    html.write_text(TEMPLATE.read_text(encoding="utf-8"), encoding="utf-8")
    url = f"{html.as_uri()}?{urlencode({k: v for k, v in query.items() if v})}"
    try:
        try:
            import playwright  # noqa: F401
            with_playwright(url, saida, a.escala)
        except (ImportError, RuntimeError):
            with_headless(url, saida, a.escala)
    finally:
        shutil.rmtree(pasta, ignore_errors=True)
    print(saida.resolve())


if __name__ == "__main__":
    main()
```
