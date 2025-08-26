<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>doubleA — Daraz Scraper (Playwright + Python)</title>
  <style>
    body { font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; line-height:1.6; color:#0b0b0b; padding:28px; background:#f8fafc; }
    .container { max-width:900px; margin:0 auto; background:#fff; padding:28px; border-radius:10px; box-shadow:0 6px 20px rgba(15,23,42,0.06); }
    h1 { margin:0 0 8px; font-size:28px; color:#111827; }
    p.lead { margin:0 0 18px; color:#374151; }
    h2 { margin-top:22px; color:#111827; }
    ul { margin:10px 0 18px 20px; color:#374151; }
    code, pre { background:#0f172a10; padding:6px 10px; border-radius:6px; font-family: "SFMono-Regular", Menlo, Monaco, "Roboto Mono", monospace; }
    pre { overflow:auto; }
    .note { background:#fffbeb; border-left:4px solid #f59e0b; padding:10px 12px; border-radius:6px; color:#92400e; margin:12px 0; }
    footer { margin-top:28px; color:#6b7280; font-size:13px; }
    a { color:#0f62fe; text-decoration:none; }
  </style>
</head>
<body>
  <div class="container">
    <h1>doubleA</h1>
    <p class="lead"><strong>Educational scraper built with Python &amp; Playwright</strong>, extracting product info into CSV. I built this project while learning Playwright — it’s my first step in web automation and scraping.</p>

    <h2>What it does</h2>
    <ul>
      <li>Scrapes multiple product pages from <strong>Daraz</strong></li>
      <li>Automatically paginates between pages</li>
      <li>Uses rotating user agents and random short delays</li>
      <li>Uses the <strong>Rich</strong> library for colorful terminal output</li>
      <li>Saves the scraped data into a <strong>CSV</strong> file</li>
    </ul>

    <h2>Why I built this</h2>
    <p>This project is part of my learning journey. I wanted to practice real-world automation with Playwright and showcase my progress as I begin my career in programming.</p>

    <h2>How to run</h2>
    <p>Make sure you have Python 3.9+ installed. Then install dependencies and Playwright:</p>
    <pre><code>pip install playwright rich
playwright install</code></pre>

    <p>Run the script (example):</p>
    <pre><code>python playwright_daraz_scraper.py "handfree" --max 100 --batch 5</code></pre>

    <p>Or if your script uses positional/argparse style:</p>
    <pre><code>python playwright_daraz_scraper.py --query "handfree" --max 100 --batch 5</code></pre>

    <h2>Output</h2>
    <p>The script saves results into a CSV file automatically, for example:</p>
    <pre><code>handfree_products_1.csv</code></pre>

    <h2>Sample CSV</h2>
    <pre><code>name,price
"Samsung Galaxy A14",39999
"Infinix Note 12",54999</code></pre>

    <div class="note">
      <strong>Disclaimer:</strong> This project is for <strong>educational purposes only</strong>. Scraping Daraz (or any other site) may violate the site's Terms of Service. Use responsibly and respect robots.txt / ToS.
    </div>

    <footer>
      <p>Built by <strong>abdullahamin12</strong>. <br/>Project shows learning progress with Playwright and Python — a beginning for a developer career.</p>
    </footer>
  </div>
</body>
</html>

