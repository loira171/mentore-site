[index.html](https://github.com/user-attachments/files/23193869/index.html)
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mentore Bank</title>
  <style>
    :root{
      --blue-1:#0b66b0;
      --blue-2:#3b8fd3;
      --white:#ffffff;
      --btn-radius:999px;
      --font-stack:"Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }

    *{box-sizing:border-box;}

    html, body{
      height:100%;
      margin:0;
      font-family:var(--font-stack);
      color:var(--white);
      background: url("./hero.jpg.png") no-repeat center center fixed;
      background-size: cover;
    }

    .hero{
      min-height:100vh;
      position:relative;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:24px;
    }

    .buttons{
      position:absolute;
      left:50%;
      transform:translateX(-50%);
      bottom:12vh;
      width:min(92vw, 440px);
      display:flex;
      flex-direction:column;
      gap:14px;
    }

    .btn{
      display:block;
      width:100%;
      height:64px;
      line-height:64px;
      border-radius:var(--btn-radius);
      text-align:center;
      font-weight:800;
      font-size:18px;
      letter-spacing:0.5px;
      text-decoration:none;
      border:none;
      cursor:pointer;
      box-shadow:0 10px 24px rgba(0,0,0,0.18);
      transition:transform .08s ease, filter .2s ease, background .2s ease;
      user-select:none;
    }

    .btn:active{
      transform:scale(0.98);
    }

    .btn-primary{
      background:linear-gradient(180deg,var(--blue-2),var(--blue-1));
      color:var(--white);
    }

    .btn-secondary{
      background:var(--white);
      color:#111;
      border:2px solid rgba(0,0,0,0.05);
    }

    .chevron{
      position:absolute;
      left:50%;
      transform:translateX(-50%);
      bottom:8vh;
      width:0; height:0;
      border-left:10px solid transparent;
      border-right:10px solid transparent;
      border-top:12px solid rgba(255,255,255,0.9);
      opacity:.9;
    }

    @media (max-height:700px){
      .buttons{ bottom:9vh; }
      .chevron{ bottom:6vh; }
    }
  </style>
</head>
<body>
  <main class="hero" role="main">
    <nav class="buttons" aria-label="Ações principais">
      <a href="login.html" class="btn btn-primary">ABRIR SUA CONTA</a>
      <a href="login.html" class="btn btn-secondary">JÁ SOU CLIENTE</a>
    </nav>
    <div class="chevron" aria-hidden="true"></div>
  </main>
</body>
</html>




