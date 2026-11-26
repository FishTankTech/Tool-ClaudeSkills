Business card
Output is ONE self-contained HTML file. No PDF, no preview image: the user exports from the browser.

Fixed layout (do not redesign)
Accent top rule; brand, name, title top-left; grayscale headshot top-right; heavy divider; italic tagline bottom-left; contacts bottom-right with single-letter accent labels. Only colors, fonts and content change per brand.

Presets
A null value is not saved yet: ask for it, never invent it or borrow it from another brand. Once answered, offer to update this skill. The first . in brand, if there is one, is drawn in the accent color.

field	my-brand
brand	null
name	null
title	null
tagline	null
phone	null
email	null
website	null (optional)
paper	null
ink	null
muted	null
accent	null
brand_font	null
name_font	null
tag_font	null
mono_font	null
New brand: ask for brand, text, contacts, colors and fonts (any Fontsource family), then offer to save it as a preset.

Inputs
Headshot is required, always grayscale, embedded. If none was supplied, ask. Never link a file path.
Contacts: at most three lines: P (phone), E (email), optional W (website).
Back: only when asked. Brand plus a URL and its QR code.
Build
npm install @fontsource/<family> for each family used; pip install --break-system-packages pillow qrcode.
Write card.json (the values below are made-up examples showing the format; never put them on a real card):
```json

{"brand":"Example.Studio","name":"Your Name","title":"Your Title",
 "tagline":"Your tagline goes here.",
 "contacts":[["P","+1 (555) 555 - 0100"],["E","hello@example.com"]],
 "paper":"#ffffff","ink":"#111111","muted":"#555555","accent":"#2457d6",
 "brand_font":"inter 900","name_font":"inter 700",
 "tag_font":"source-serif-4 400 italic","mono_font":"space-mono 400",
 "headshot":"headshot.jpg","back_url":null}
Save the script below as build.py and run python build.py card.json card.html from the folder holding node_modules.
If Playwright is available, run the check below. Fix any reported overflow by reducing that element's font size slightly (never below 6pt) and rebuild. Look at a screenshot yourself.
Send only the HTML, with the print note.
```python

import sys, json, base64, io, html
from PIL import Image, ImageOps

c = json.load(open(sys.argv[1]))
e = html.escape
b64 = lambda b: base64.b64encode(b).decode()
assert len(c["contacts"]) <= 3, "max three contact lines"

faces, font = [], {}
for role in ("brand", "name", "tag", "mono"):
    fam, weight, *style = c[role + "_font"].split()
    style = style[0] if style else "normal"
    data = open(f"node_modules/@fontsource/{fam}/files/{fam}-latin-{weight}-{style}.woff2", "rb").read()
    faces.append(f"@font-face{{font-family:'{role}';src:url(data:font/woff2;base64,{b64(data)}) format('woff2')}}")
    font[role] = f"'{role}'"

img = ImageOps.exif_transpose(Image.open(c["headshot"])).convert("L")
img = ImageOps.fit(img, (600, 600), centering=(0.5, 0.4))
buf = io.BytesIO(); img.save(buf, "JPEG", quality=92)

contacts = "".join(f'<div><span class="label">{e(k)}</span>{e(v)}</div>' for k, v in c["contacts"])
brand = e(c["brand"]).replace(".", '<span class="dot">.</span>', 1)

back = ""
if c.get("back_url"):
    import qrcode
    q = qrcode.QRCode(border=4); q.add_data(c["back_url"]); q.make()
    m = q.get_matrix(); n = len(m)
    d = "".join(f"M{x} {y}h1v1h-1z" for y, r in enumerate(m) for x, v in enumerate(r) if v)
    back = f'''<div class="card back"><div class="brand">{brand}</div>
<svg viewBox="0 0 {n} {n}" shape-rendering="crispEdges"><rect width="{n}" height="{n}" fill="#fff"/><path d="{d}" fill="#000"/></svg>
<div class="url">{e(c["back_url"].split("//")[-1].rstrip("/"))}</div></div>'''

css = f''':root{{--paper:{c["paper"]};--ink:{c["ink"]};--muted:{c["muted"]};--accent:{c["accent"]};--bleed:.125in}}
@page{{size:3.75in 2.25in;margin:0}}
*{{margin:0;padding:0;box-sizing:border-box;-webkit-print-color-adjust:exact;print-color-adjust:exact}}
body{{background:#555;display:flex;flex-direction:column;align-items:center;gap:24px;padding:40px}}
.card{{width:3.75in;height:2.25in;position:relative;overflow:hidden;flex-shrink:0;background:var(--paper);color:var(--ink);
 display:flex;flex-direction:column;justify-content:space-between;
 padding:calc(var(--bleed) + .2in + 4px) calc(var(--bleed) + .24in) calc(var(--bleed) + .2in)}}
.card::before{{content:"";position:absolute;inset:0 0 auto;height:calc(var(--bleed) + 4px);background:var(--accent)}}
.top{{display:flex;justify-content:space-between;align-items:flex-start;gap:8px}}
.brand{{font-family:{font["brand"]};font-size:17pt;line-height:.95;text-transform:uppercase;white-space:nowrap}}
.dot,.label{{color:var(--accent)}}
.name{{font-family:{font["name"]};font-size:9.5pt;margin-top:4px}}
.title,.contacts,.url{{font-family:{font["mono"]}}}
.title{{font-size:7pt;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);margin-top:1px}}
.shot{{width:.66in;height:.66in;flex-shrink:0;border:2px solid var(--ink);object-fit:cover}}
.divider{{height:2px;background:var(--ink);opacity:.85;margin:8px 0}}
.bottom{{display:flex;justify-content:space-between;align-items:flex-end;gap:8px}}
.tag{{font-family:{font["tag"]};font-size:8pt;color:var(--muted)}}
.contacts{{font-size:6.8pt;line-height:1.6;text-align:right;white-space:nowrap}}
.label{{margin-right:4px}}
.back{{align-items:center;justify-content:center;gap:6px}}
.back svg{{width:.95in;height:.95in}}
.url{{font-size:7pt}}
@media screen{{.card::after{{content:"";position:absolute;inset:var(--bleed);outline:1px dashed #888}}}}
@media print{{body{{display:block;padding:0;background:none}}.card{{break-after:page}}.card:last-child{{break-after:auto}}}}'''

open(sys.argv[2], "w").write(f'''<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><title>{e(c["brand"].replace(".", " "))} — Business Card</title>
<style>{"".join(faces)}{css}</style></head><body>
<div class="card front"><div class="top"><div><div class="brand">{brand}</div>
<div class="name">{e(c["name"])}</div><div class="title">{e(c["title"])}</div></div>
<img class="shot" src="data:image/jpeg;base64,{b64(buf.getvalue())}" alt="{e(c["name"])}"></div>
<div><div class="divider"></div><div class="bottom"><div class="tag">{e(c["tagline"])}</div>
<div class="contacts">{contacts}</div></div></div></div>{back}
</body></html>''')
Overflow check (python check.py card.html):

```python

import sys, pathlib
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    b = p.chromium.launch(); pg = b.new_page()
    pg.goto(pathlib.Path(sys.argv[1]).resolve().as_uri()); pg.evaluate("document.fonts.ready")
    print(pg.evaluate("""() => {
      const bad = [], card = document.querySelector('.front').getBoundingClientRect(), safe = 96 * 0.25;
      for (const s of ['.brand','.name','.title','.shot','.tag','.contacts']) {
        const r = document.querySelector('.front ' + s).getBoundingClientRect();
        if (r.left < card.left+safe-1 || r.right > card.right-safe+1 || r.top < card.top+safe-1 || r.bottom > card.bottom-safe+1) bad.push(s + ' outside safe area');
      }
      const hit = (a,c) => { a=document.querySelector(a).getBoundingClientRect(); c=document.querySelector(c).getBoundingClientRect();
        return a.right>c.left && c.right>a.left && a.bottom>c.top && c.bottom>a.top };
      if (hit('.brand','.shot') || hit('.title','.shot')) bad.push('text overlaps headshot');
      const t = document.querySelector('.tag');
      if (t.getBoundingClientRect().height > 30) bad.push('tagline wraps past two lines');
      return bad.length ? bad : 'OK';
    }"""))
    pg.screenshot(path="check.png", full_page=True); b.close()
Print note to give with the file
Open in Chrome, Print, Save as PDF, margins None, scale 100%, Background graphics on. The page is 3.75 × 2.25 in (0.125 in bleed) and trims to 3.5 × 2 in. The dashed trim line shows on screen only. Ask the print shop whether it wants RGB or CMYK: this file is RGB.

