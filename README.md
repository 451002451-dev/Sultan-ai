<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sultan AI</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #c9a84c;
    --gold-light: #f0d080;
    --dark: #0a0a0f;
    --dark2: #111118;
    --dark3: #1a1a25;
    --text: #e8e0d0;
    --text-dim: #8a8070;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Cairo', sans-serif;
    background: var(--dark);
    color: var(--text);
    height: 100vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  /* Background */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: 
      radial-gradient(ellipse 80% 60% at 50% -20%, rgba(201,168,76,0.12) 0%, transparent 70%),
      radial-gradient(ellipse 50% 40% at 80% 80%, rgba(201,168,76,0.06) 0%, transparent 60%);
    pointer-events: none;
    z-index: 0;
  }

  /* Header */
  header {
    position: relative;
    z-index: 10;
    text-align: center;
    padding: 20px;
    border-bottom: 1px solid rgba(201,168,76,0.15);
    background: rgba(10,10,15,0.8);
    backdrop-filter: blur(10px);
  }

  .logo {
    font-size: 1.8rem;
    font-weight: 900;
    letter-spacing: 2px;
    background: linear-gradient(135deg, var(--gold), var(--gold-light), var(--gold));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .logo-sub {
    font-size: 0.75rem;
    color: var(--text-dim);
    letter-spacing: 4px;
    text-transform: uppercase;
    margin-top: 2px;
  }

  .crown {
    font-size: 1.2rem;
    margin: 0 8px;
  }

  /* Chat area */
  #chat {
    flex: 1;
    overflow-y: auto;
    padding: 24px;
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  #chat::-webkit-scrollbar { width: 4px; }
  #chat::-webkit-scrollbar-track { background: transparent; }
  #chat::-webkit-scrollbar-thumb { background: rgba(201,168,76,0.3); border-radius: 2px; }

  /* Welcome message */
  .welcome {
    text-align: center;
    padding: 40px 20px;
    animation: fadeIn 0.8s ease;
  }

  .welcome-icon {
    font-size: 3rem;
    margin-bottom: 16px;
    filter: drop-shadow(0 0 20px rgba(201,168,76,0.5));
  }

  .welcome h2 {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--gold);
    margin-bottom: 8px;
  }

  .welcome p {
    color: var(--text-dim);
    font-size: 0.9rem;
    line-height: 1.8;
  }

  /* Messages */
  .msg {
    display: flex;
    gap: 12px;
    animation: slideIn 0.3s ease;
    max-width: 85%;
  }

  .msg.user {
    align-self: flex-start;
    flex-direction: row-reverse;
  }

  .msg.bot {
    align-self: flex-end;
  }

  .msg-avatar {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1rem;
    flex-shrink: 0;
  }

  .msg.user .msg-avatar {
    background: rgba(201,168,76,0.15);
    border: 1px solid rgba(201,168,76,0.3);
  }

  .msg.bot .msg-avatar {
    background: linear-gradient(135deg, rgba(201,168,76,0.3), rgba(240,208,128,0.1));
    border: 1px solid rgba(201,168,76,0.4);
  }

  .msg-bubble {
    padding: 12px 16px;
    border-radius: 16px;
    font-size: 0.92rem;
    line-height: 1.7;
  }

  .msg.user .msg-bubble {
    background: rgba(201,168,76,0.1);
    border: 1px solid rgba(201,168,76,0.2);
    border-top-right-radius: 4px;
  }

  .msg.bot .msg-bubble {
    background: rgba(26,26,37,0.9);
    border: 1px solid rgba(255,255,255,0.06);
    border-top-left-radius: 4px;
  }

  /* Typing indicator */
  .typing {
    display: flex;
    align-items: center;
    gap: 4px;
    padding: 12px 16px;
  }

  .typing span {
    width: 6px;
    height: 6px;
    background: var(--gold);
    border-radius: 50%;
    animation: bounce 1.2s infinite;
    opacity: 0.7;
  }

  .typing span:nth-child(2) { animation-delay: 0.2s; }
  .typing span:nth-child(3) { animation-delay: 0.4s; }

  /* Input area */
  .input-area {
    position: relative;
    z-index: 10;
    padding: 16px 24px 24px;
    background: rgba(10,10,15,0.9);
    backdrop-filter: blur(10px);
    border-top: 1px solid rgba(201,168,76,0.1);
  }

  .input-wrap {
    display: flex;
    gap: 10px;
    align-items: flex-end;
    background: var(--dark3);
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 16px;
    padding: 10px 10px 10px 16px;
    transition: border-color 0.2s;
  }

  .input-wrap:focus-within {
    border-color: rgba(201,168,76,0.5);
    box-shadow: 0 0 20px rgba(201,168,76,0.08);
  }

  #userInput {
    flex: 1;
    background: transparent;
    border: none;
    outline: none;
    color: var(--text);
    font-family: 'Cairo', sans-serif;
    font-size: 0.92rem;
    resize: none;
    max-height: 120px;
    line-height: 1.6;
    direction: rtl;
  }

  #userInput::placeholder { color: var(--text-dim); }

  #sendBtn {
    width: 40px;
    height: 40px;
    border-radius: 10px;
    border: none;
    background: linear-gradient(135deg, var(--gold), var(--gold-light));
    color: var(--dark);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
    transition: all 0.2s;
    flex-shrink: 0;
  }

  #sendBtn:hover { transform: scale(1.05); box-shadow: 0 4px 15px rgba(201,168,76,0.4); }
  #sendBtn:active { transform: scale(0.95); }
  #sendBtn:disabled { opacity: 0.4; cursor: not-allowed; transform: none; }

  /* API key notice */
  .api-notice {
    text-align: center;
    padding: 8px;
    font-size: 0.75rem;
    color: var(--text-dim);
    margin-top: 8px;
  }

  .api-notice a {
    color: var(--gold);
    text-decoration: none;
  }

  /* API Key input */
  .api-setup {
    background: rgba(201,168,76,0.05);
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 12px;
    padding: 16px;
    margin-bottom: 12px;
    display: flex;
    gap: 8px;
    align-items: center;
    flex-wrap: wrap;
  }

  .api-setup label {
    font-size: 0.82rem;
    color: var(--gold);
    white-space: nowrap;
  }

  .api-setup input {
    flex: 1;
    min-width: 200px;
    background: var(--dark2);
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 8px;
    padding: 6px 12px;
    color: var(--text);
    font-family: monospace;
    font-size: 0.82rem;
    outline: none;
    direction: ltr;
  }

  .api-setup button {
    background: rgba(201,168,76,0.15);
    border: 1px solid rgba(201,168,76,0.3);
    border-radius: 8px;
    padding: 6px 14px;
    color: var(--gold);
    cursor: pointer;
    font-family: 'Cairo', sans-serif;
    font-size: 0.82rem;
    transition: all 0.2s;
  }

  .api-setup button:hover { background: rgba(201,168,76,0.25); }

  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes slideIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes bounce { 0%, 60%, 100% { transform: translateY(0); } 30% { transform: translateY(-8px); } }
</style>
</head>
<body>

<header>
  <div class="logo"><span class="crown">👑</span> Sultan AI <span class="crown">👑</span></div>
  <div class="logo-sub">مساعدك الذكي</div>
</header>

<div id="chat">
  <div class="welcome">
    <div class="welcome-icon">👑</div>
    <h2>أهلاً بك في Sultan AI</h2>
    <p>مساعدك الذكي جاهز للإجابة على أسئلتك<br>اسأل عن أي شيء تريد!</p>
  </div>
</div>

<div class="input-area">
  <div class="api-setup" id="apiSetup">
    <label>🔑 مفتاح API:</label>
    <input type="password" id="apiKeyInput" placeholder="أدخل مفتاح Claude API الخاص بك..." />
    <button onclick="saveKey()">حفظ</button>
  </div>
  <div class="input-wrap">
    <textarea id="userInput" placeholder="اكتب سؤالك هنا..." rows="1"></textarea>
    <button id="sendBtn" onclick="sendMessage()">➤</button>
  </div>
  <div class="api-notice">
    احصل على مفتاح API من <a href="https://console.anthropic.com" target="_blank">console.anthropic.com</a>
  </div>
</div>

<script>
  let apiKey = '';
  const chat = document.getElementById('chat');
  const input = document.getElementById('userInput');
  const btn = document.getElementById('sendBtn');

  function saveKey() {
    apiKey = document.getElementById('apiKeyInput').value.trim();
    if (apiKey) {
      document.getElementById('apiSetup').style.display = 'none';
      addMsg('bot', 'تم حفظ المفتاح! أنا Sultan AI جاهز لمساعدتك 👑');
    }
  }

  input.addEventListener('input', function() {
    this.style.height = 'auto';
    this.style.height = Math.min(this.scrollHeight, 120) + 'px';
  });

  input.addEventListener('keydown', function(e) {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      sendMessage();
    }
  });

  function addMsg(role, text) {
    const div = document.createElement('div');
    div.className = `msg ${role}`;
    div.innerHTML = `
      <div class="msg-avatar">${role === 'user' ? '👤' : '👑'}</div>
      <div class="msg-bubble">${text.replace(/\n/g, '<br>')}</div>
    `;
    chat.appendChild(div);
    chat.scrollTop = chat.scrollHeight;
    return div;
  }

  function showTyping() {
    const div = document.createElement('div');
    div.className = 'msg bot';
    div.id = 'typing';
    div.innerHTML = `
      <div class="msg-avatar">👑</div>
      <div class="msg-bubble">
        <div class="typing"><span></span><span></span><span></span></div>
      </div>
    `;
    chat.appendChild(div);
    chat.scrollTop = chat.scrollHeight;
  }

  function removeTyping() {
    const t = document.getElementById('typing');
    if (t) t.remove();
  }

  const history = [];

  async function sendMessage() {
    const text = input.value.trim();
    if (!text) return;

    if (!apiKey) {
      alert('الرجاء إدخال مفتاح API أولاً');
      return;
    }

    addMsg('user', text);
    history.push({ role: 'user', content: text });
    input.value = '';
    input.style.height = 'auto';
    btn.disabled = true;
    showTyping();

    try {
      const res = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-api-key': apiKey,
          'anthropic-version': '2023-06-01',
          'anthropic-dangerous-direct-browser-access': 'true'
        },
        body: JSON.stringify({
          model: 'claude-sonnet-4-20250514',
          max_tokens: 1024,
          system: 'أنت Sultan AI، مساعد ذكي باللغة العربية. أجب بشكل مفيد ومحترم على جميع الأسئلة المشروعة. تجنب المحتوى الضار أو غير الأخلاقي.',
          messages: history
        })
      });

      const data = await res.json();
      removeTyping();

      if (data.content && data.content[0]) {
        const reply = data.content[0].text;
        history.push({ role: 'assistant', content: reply });
        addMsg('bot', reply);
      } else if (data.error) {
        addMsg('bot', `❌ خطأ: ${data.error.message}`);
      }
    } catch (e) {
      removeTyping();
      addMsg('bot', '❌ حدث خطأ في الاتصال. تحقق من المفتاح والاتصال بالإنترنت.');
    }

    btn.disabled = false;
  }
</script>
</body>
</html>
