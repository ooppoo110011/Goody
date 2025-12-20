<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mini Markup Page</title>
  <style>
    body { font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial; margin:0; background:#0b1020; color:#e8ecff; }
    header { padding: 32px 18px; background: rgba(255,255,255,0.06); border-bottom: 1px solid rgba(255,255,255,0.14); }
    main { max-width: 900px; margin: 0 auto; padding: 18px; }
    .card { background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.14); border-radius: 14px; padding: 16px; margin: 12px 0; }
    .pill { display:inline-block; padding: 6px 10px; border-radius: 999px; border:1px solid rgba(255,255,255,0.18); background: rgba(255,255,255,0.08); margin-right: 8px; }
    a { color:#9ad1ff; text-decoration: none; }
    a:hover { text-decoration: underline; }
    button { cursor:pointer; padding: 10px 12px; border-radius: 12px; border:1px solid rgba(255,255,255,0.2);
             background: rgba(255,255,255,0.08); color:#e8ecff; }
  </style>
</head>
<body>
  <header>
    <h1>My Markup Mini Page</h1>
    <p>A tiny site made with <b>HTML</b> + <b>CSS</b> (markup + styling).</p>
    <span class="pill">Fast</span>
    <span class="pill">Simple</span>
    <span class="pill">Offline</span>
  </header>

  <main>
    <section class="card">
      <h2>About</h2>
      <p>
        This page is pure markup (HTML) with a little CSS. You can edit any text and reload.
      </p>
    </section>

    <section class="card">
      <h2>Checklist</h2>
      <ul>
        <li>✅ Use headings, paragraphs, lists</li>
        <li>✅ Add links</li>
        <li>✅ Add a button</li>
      </ul>
      <p><a href="https://developer.mozilla.org/en-US/docs/Web/HTML" target="_blank">Learn HTML (MDN)</a></p>
      <button onclick="alert('Markup is working ✅')">Click me</button>
    </section>

    <section class="card">
      <h2>Simple Form</h2>
      <form onsubmit="event.preventDefault(); alert('Submitted!');">
        <label>
          Your name:
          <input style="margin-left:8px; padding:8px; border-radius:10px; border:1px solid rgba(255,255,255,0.18); background:rgba(255,255,255,0.06); color:#e8ecff;"
                 placeholder="Type here" />
        </label>
        <button style="margin-left:10px;">Submit</button>
      </form>
    </section>
  </main>
</body>
</html>