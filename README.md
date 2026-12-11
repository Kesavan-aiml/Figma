# Ex09 Event Registration Web Application
## Date:11/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

~~~
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sign in</title>
<style>
  *{box-sizing:border-box;margin:0}
  body{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:28px;padding:24px;
    font-family:Inter,-apple-system,"Segoe UI",system-ui,sans-serif;color:#f3f4f8;background:#0b0d17;position:relative;overflow:hidden}
  /* blurred colour blobs */
  body::before{content:"";position:fixed;inset:0;z-index:-1;
    background:
      radial-gradient(40% 45% at 12% 8%,#4a1f9c 0%,transparent 70%),
      radial-gradient(35% 40% at 28% 78%,#6b1c4a 0%,transparent 70%),
      radial-gradient(35% 40% at 100% 100%,#0b5f8a 0%,transparent 70%),
      #0b0d17}
  /* logo: replace .logo with <img src="your-logo.png" alt="Saveetha Engineering College"> */
  .logo{display:flex;align-items:center;gap:14px}
  .logo .seal{width:38px;height:38px;border-radius:50%;background:#3b82f6;border:3px solid #dbeafe}
  .logo b{display:block;color:#2a3bb3;font-weight:500;letter-spacing:.03em;line-height:1.1}
  .logo .tag{display:inline-block;background:#e11d2a;color:#fff;font-size:10px;font-weight:700;padding:1px 6px;margin-left:8px}
  .logo .aff{display:block;background:#facc15;color:#1e1b4b;font-size:9px;font-weight:700;padding:1px 8px;margin-top:2px}
  .logo .code small{display:block;background:#2a3bb3;color:#fff;font-size:9px;font-weight:700;padding:1px 4px}
  .logo .code strong{font-size:30px;color:#2a3bb3;letter-spacing:.04em}

  .card{width:100%;max-width:380px;padding:40px 38px 34px;border-radius:30px;
    background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.14);
    box-shadow:0 20px 60px rgba(0,0,0,.35);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px)}
  h1{font-size:24px;font-weight:700;text-align:center;letter-spacing:-.02em}
  .sub{font-size:14px;color:#c4c8d6;text-align:center;margin:8px 0 28px}
  label{display:block;font-size:13px;font-weight:600;margin-bottom:8px}
  input{width:100%;height:44px;padding:0 14px;font:inherit;font-size:15px;color:#fff;
    background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);border-radius:12px;margin-bottom:18px}
  input::placeholder{color:#9aa0b4}
  input:focus-visible{outline:2px solid #a5b4fc;outline-offset:2px}
  button{width:100%;height:44px;margin-top:6px;border:0;border-radius:12px;cursor:pointer;
    font:inherit;font-size:15px;font-weight:600;color:#111;background:linear-gradient(180deg,#e8e9ff,#fff)}
  button:hover{filter:brightness(.96)}
  .alt{margin-top:22px;text-align:center;font-size:14px;color:#c4c8d6}
  .alt a{color:#fff;font-weight:600;text-decoration:underline;text-underline-offset:3px}
</style>
</head>
<body>
  <div class="logo" role="img" aria-label="Saveetha Engineering College, TNEA code 1216">
    <span class="seal"></span>
    <div><b>SAVEETHA<span class="tag">AUTONOMOUS</span><br>ENGINEERING COLLEGE</b><span class="aff">AFFILIATED TO ANNA UNIVERSITY</span></div>
    <div class="code"><small>TNEA CODE</small><strong>1216</strong></div>
  </div>

  <form class="card" onsubmit="event.preventDefault();alert('Signed in (demo)')">
    <h1>Sign in</h1>
    <p class="sub">Welcome back — we kept your seat warm.</p>
    <label for="email">Email</label>
    <input id="email" type="email" placeholder="you@example.com" autocomplete="email" required>
    <label for="pw">Password</label>
    <input id="pw" type="password" placeholder="Your password" autocomplete="current-password" required>
    <button type="submit">Enter dashboard</button>
    <p class="alt">First time here? <a href="#">Create an account</a></p>
  </form>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Conference registration</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  *{box-sizing:border-box;margin:0}
  body{min-height:100vh;font-family:Poppins,system-ui,sans-serif;color:#fff;background:#3d3fcb;position:relative;overflow-x:hidden}
  /* dotted texture on the left and right edges */
  body::before{content:"";position:fixed;inset:0;pointer-events:none;
    background-image:radial-gradient(rgba(120,200,255,.35) 1px,transparent 1.5px);background-size:14px 14px;
    -webkit-mask-image:linear-gradient(90deg,#000 0,transparent 22%,transparent 78%,#000 100%);
            mask-image:linear-gradient(90deg,#000 0,transparent 22%,transparent 78%,#000 100%)}
  .lines{position:fixed;inset:0;width:100%;height:100%;pointer-events:none}
  .lines path{fill:none;stroke:#e92bc2;stroke-width:3}
  .lines circle{fill:#e92bc2}
  main{position:relative;max-width:700px;margin:0 auto;padding:56px 24px 64px}
  h1{font-size:34px;font-weight:700;margin-bottom:34px}
  .intro{font-size:15px;line-height:1.5;margin-bottom:44px;max-width:680px}
  h2{font-size:20px;font-weight:700;margin-bottom:28px}
  h2 span{margin-right:6px}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:26px 44px}
  label{display:block;font-size:15px;margin-bottom:12px}
  .ctl{display:flex;align-items:center;width:100%;height:42px;background:rgba(255,255,255,.12);
    border:1px solid rgba(255,255,255,.3);padding:0 12px;gap:8px}
  .ctl:focus-within{outline:2px solid #fff;outline-offset:2px}
  .ctl input,.ctl select{flex:1;min-width:0;height:100%;background:transparent;border:0;color:#fff;font:inherit;font-size:15px;outline:0}
  .ctl select{appearance:none;-webkit-appearance:none;cursor:pointer}
  .ctl select option{color:#111}
  .ctl svg{flex:none;width:16px;height:16px;fill:#e0e0ff}
  .ctl.sel{padding-right:0}
  .ctl.sel .chev{border-left:1px solid rgba(255,255,255,.3);height:60%;display:grid;place-items:center;width:40px}
  .phone .cc{flex:none;width:52px;font-size:15px}
  .next{margin-top:30px;display:inline-flex;align-items:center;gap:8px;height:42px;padding:0 19px;border:0;cursor:pointer;
    background:#e92bc2;color:#fff;font:inherit;font-size:15px;font-weight:500}
  .next:hover{background:#d11fb0}
  @media (max-width:640px){
    .grid{grid-template-columns:1fr}
    main{padding-top:40px}
  }
</style>
</head>
<body>
  <svg class="lines" viewBox="0 0 1100 690" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
    <path d="M243 0 L315 80 H895 L963 0"/>
    <path d="M0 444 H160 L315 290"/>
    <path d="M160 444 L285 566"/>
    <path d="M612 600 H860 L968 480 H1100"/>
    <circle cx="315" cy="290" r="9"/><circle cx="160" cy="444" r="9"/><circle cx="612" cy="600" r="9"/>
  </svg>

  <main>
    <h1>Welcome!</h1>
    <p class="intro">We're excited to have you join us at this year's conference. Please fill out this form to complete your registration.</p>

    <form onsubmit="event.preventDefault();alert('Step 1 saved (demo)')">
      <h2><span>1</span> Personal Information</h2>
      <div class="grid">
        <div><label for="name">Full Name:</label><div class="ctl"><input id="name" autocomplete="name" required></div></div>
        <div><label for="job">Job Title:</label><div class="ctl"><input id="job" autocomplete="organization-title"></div></div>

        <div><label for="org">Company/Org:</label><div class="ctl"><input id="org" autocomplete="organization"></div></div>
        <div><label for="ind">Industry:</label>
          <div class="ctl sel"><select id="ind"><option value=""></option><option>Technology</option><option>Education</option><option>Healthcare</option><option>Finance</option><option>Manufacturing</option><option>Other</option></select>
            <span class="chev"><svg viewBox="0 0 24 24"><path d="M7 10l5 5 5-5z"/></svg></span></div></div>

        <div><label for="tel">Contact Number:</label>
          <div class="ctl phone"><select class="cc" aria-label="Country code"><option>🇺🇸</option><option>🇮🇳</option><option>🇬🇧</option><option>🇦🇪</option></select>
            <input id="tel" type="tel" inputmode="tel" autocomplete="tel"></div></div>
        <div><label for="mail">Work Email:</label>
          <div class="ctl"><svg viewBox="0 0 24 24"><path d="M2 5h20v14H2z M2 5l10 8 10-8" /><path d="M3 6l9 7 9-7" fill="none" stroke="#3d3fcb" stroke-width="1.5"/></svg>
            <input id="mail" type="email" autocomplete="email" required></div></div>
      </div>
      <button class="next" type="submit">Next <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.4"><path d="M5 12h14M13 6l6 6-6 6"/></svg></button>
    </form>
  </main>
</body>
</html>


~~~

## OUTPUT:

<img width="1917" height="840" alt="Screenshot 2026-12-11 141617" src="https://github.com/user-attachments/assets/9d179227-d0ff-446c-af68-4826848332f0" />
<img width="1905" height="851" alt="Screenshot 2026-12-11 141719" src="https://github.com/user-attachments/assets/84c92f86-d00d-456d-a347-4ac31e6c83ff" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
