<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>心語｜教師輔導日記</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0; background: #f1f4ef; color: #344b40;
      font-family: system-ui, sans-serif;
    }
    main { width: min(900px, 94%); margin: 32px auto; }
    section {
      background: white; padding: 24px; border-radius: 18px;
      margin-bottom: 18px; border: 1px solid #dce4da;
    }
    h1 { margin-top: 0; }
    p { line-height: 1.7; }
    label { display: block; margin: 14px 0 6px; font-weight: 600; }
    input, textarea, select {
      width: 100%; padding: 11px; border: 1px solid #ccd7cc;
      border-radius: 9px; font: inherit; background: white;
    }
    textarea { min-height: 100px; resize: vertical; }
    button {
      border: 0; border-radius: 9px; padding: 11px 16px;
      margin-top: 14px; margin-right: 6px; cursor: pointer;
      background: #456b55; color: white; font: inherit;
    }
    button.secondary { background: #e6ede6; color: #344b40; }
    button.danger { background: #9b4545; }
    .muted { color: #6d7c70; font-size: 14px; }
    .hidden { display: none; }
    .entry { border-top: 1px solid #e0e7df; padding: 18px 0; }
    .entry h3 { margin-bottom: 6px; }
    .content {
      white-space: pre-wrap; overflow-wrap: anywhere;
      background: #f7f9f6; padding: 12px; border-radius: 9px;
    }
    #message { overflow-wrap: anywhere; }
    .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    @media (max-width: 600px) {
      .grid { grid-template-columns: 1fr; }
      section { padding: 17px; }
    }
  </style>
</head>
<body>
<main>
  <section>
    <p class="muted">TEACHER SUPPORT · 心語</p>
    <h1>教師輔導日記</h1>
    <p>提供教師記錄學生近況、批改日記與追蹤關懷事項。</p>
    <p id="message" role="status">正在初始化網站……</p>
  </section>

  <section id="login">
    <h2>教師登入</h2>
    <form id="loginForm">
      <label for="email">教師電子郵件</label>
      <input id="email" type="email" autocomplete="username" required>
      <label for="password">密碼</label>
      <input id="password" type="password" autocomplete="current-password" required>
      <button type="submit">登入</button>
    </form>
  </section>

  <div id="app" class="hidden">
    <section>
      <p id="accountInfo"></p>
      <button id="logout" class="secondary">登出</button>
      <button id="refresh" class="secondary">重新整理日記</button>
    </section>

    <section>
      <h2 id="formTitle">新增學生日記</h2>
      <form id="journalForm">
        <div class="grid">
          <div>
            <label for="student">學生代稱</label>
            <input id="student" required maxlength="100"
              placeholder="建議使用代號，避免填寫完整姓名">
          </div>
          <div>
            <label for="className">班級</label>
            <input id="className" maxlength="100">
          </div>
          <div>
            <label for="journalDate">日記日期</label>
            <input id="journalDate" type="date" required>
          </div>
          <div>
            <label for="mood">學生自述心情（選填）</label>
            <select id="mood">
              <option value="">未填寫</option>
              <option value="1">1 — 很低落</option>
              <option value="2">2 — 不太好</option>
              <option value="3">3 — 普通</option>
              <option value="4">4 — 不錯</option>
              <option value="5">5 — 很好</option>
            </select>
          </div>
          <div>
            <label for="concern">關懷程度</label>
            <select id="concern">
              <option>一般</option>
              <option>留意</option>
              <option>優先關懷</option>
            </select>
          </div>
          <div>
            <label for="status">批改狀態</label>
            <select id="status">
              <option>待批改</option>
              <option>已批改</option>
              <option>需追蹤</option>
            </select>
          </div>
        </div>

        <label for="content">學生日記內容</label>
        <textarea id="content" required maxlength="20000"></textarea>

        <label for="feedback">教師回饋</label>
        <textarea id="feedback" maxlength="10000"></textarea>

        <label for="nextStep">後續關懷／追蹤事項</label>
        <textarea id="nextStep" maxlength="5000"></textarea>

        <button type="submit" id="saveBtn">儲存日記</button>
        <button type="button" id="cancelEdit" class="secondary hidden">
          取消編輯
        </button>
      </form>
    </section>

    <section>
      <h2>日記紀錄</h2>
      <label for="filter">篩選批改狀態</label>
      <select id="filter">
        <option value="">全部</option>
        <option>待批改</option>
        <option>已批改</option>
        <option>需追蹤</option>
      </select>
      <div id="entries"><p class="muted">尚未載入紀錄。</p></div>
    </section>
  </div>
</main>

<script>
(() => {
  // Supabase 專案網址與 Publishable key
  const SUPABASE_URL = "https://pjvrgnxekyfqermzpmmq.supabase.co";
  const SUPABASE_PUBLISHABLE_KEY = "sb_publishable_Bc5boxGv0iS8-JDns6AEfg_jhGfVjZF";

  const message = document.getElementById("message");
  const login = document.getElementById("login");
  const app = document.getElementById("app");
  let client;
  let currentUser = null;
  let editingId = null;
  let journals = [];

  const $ = id => document.getElementById(id);

  function say(text) {
    message.textContent = text;
  }

  function showApp(show) {
    login.classList.toggle("hidden", show);
    app.classList.toggle("hidden", !show);
  }

  function resetForm() {
    editingId = null;
    $("journalForm").reset();
    $("journalDate").value = new Date().toLocaleDateString("sv-SE");
    $("formTitle").textContent = "新增學生日記";
    $("saveBtn").textContent = "儲存日記";
    $("cancelEdit").classList.add("hidden");
  }

  function startEdit(item) {
    editingId = item.id;
    $("student").value = item.student_label;
    $("className").value = item.class_name || "";
    $("journalDate").value = item.journal_date;
    $("mood").value = item.mood == null ? "" : String(item.mood);
    $("concern").value = item.concern_level;
    $("status").value = item.status;
    $("content").value = item.journal_content;
    $("feedback").value = item.teacher_feedback || "";
    $("nextStep").value = item.next_step || "";
    $("formTitle").textContent = "編輯／批改日記";
    $("saveBtn").textContent = "儲存修改";
    $("cancelEdit").classList.remove("hidden");
    $("formTitle").scrollIntoView({ behavior: "smooth" });
  }

  function addText(parent, tag, text, className) {
    const el = document.createElement(tag);
    el.textContent = text ?? "";
    if (className) el.className = className;
    parent.appendChild(el);
    return el;
  }

  function renderEntries() {
    const container = $("entries");
    container.replaceChildren();
    const filter = $("filter").value;
    const visible = journals.filter(j => !filter || j.status === filter);

    if (!visible.length) {
      addText(container, "p", "目前沒有符合條件的紀錄。", "muted");
      return;
    }

    for (const item of visible) {
      const card = document.createElement("article");
      card.className = "entry";
      addText(card, "h3", item.student_label);
      addText(card, "p",
        `${item.class_name || "未填班級"}｜${item.journal_date}｜${item.status}`);
      addText(card, "p", `關懷程度：${item.concern_level}`);
      if (item.mood != null) addText(card, "p", `心情評分：${item.mood}/5`);

      addText(card, "h4", "日記內容");
      addText(card, "div", item.journal_content, "content");
      addText(card, "h4", "教師回饋");
      addText(card, "div", item.teacher_feedback || "尚未填寫", "content");
      addText(card, "h4", "後續追蹤");
      addText(card, "div", item.next_step || "尚未填寫", "content");

      const edit = document.createElement("button");
      edit.textContent = "編輯／批改";
      edit.addEventListener("click", () => startEdit(item));
      card.appendChild(edit);

      const del = document.createElement("button");
      del.textContent = "刪除";
      del.className = "danger";
      del.addEventListener("click", async () => {
        if (!confirm("確定刪除這筆日記？此操作無法復原。")) return;
        const { error } = await client.from("journals").delete().eq("id", item.id);
        if (error) {
          say("刪除失敗：" + error.message);
          return;
        }
        say("已刪除紀錄。");
        await loadJournals();
      });
      card.appendChild(del);
      container.appendChild(card);
    }
  }

  async function loadJournals() {
    say("正在載入日記……");
    const { data, error } = await client
      .from("journals")
      .select("*")
      .order("journal_date", { ascending: false })
      .order("created_at", { ascending: false });

    if (error) {
      say("讀取失敗：" + error.message +
        "。請確認資料表、RLS 及教師允許名單設定。");
      return;
    }

    journals = data || [];
    renderEntries();
    say("日記已從雲端載入。若清單為空，可能尚無紀錄。");
  }

  async function checkSession() {
    const { data, error } = await client.auth.getSession();
    if (error) {
      say("無法確認登入狀態：" + error.message);
      return;
    }

    currentUser = data.session?.user || null;
    if (!currentUser) {
      showApp(false);
      say("請使用核准的教師帳號登入。");
      return;
    }

    showApp(true);
    $("accountInfo").textContent = "已登入：" + currentUser.email;
    await loadJournals();
  }

  $("loginForm").addEventListener("submit", async event => {
    event.preventDefault();
    say("正在登入……");

    const { error } = await client.auth.signInWithPassword({
      email: $("email").value.trim(),
      password: $("password").value
    });

    if (error) {
      say("登入失敗：" + error.message);
      return;
    }

    $("password").value = "";
    await checkSession();
  });

  $("logout").addEventListener("click", async () => {
    const { error } = await client.auth.signOut();
    if (error) {
      say("登出失敗：" + error.message);
      return;
    }
    currentUser = null;
    journals = [];
    showApp(false);
    say("已登出。");
  });

  $("refresh").addEventListener("click", loadJournals);
  $("filter").addEventListener("change", renderEntries);
  $("cancelEdit").addEventListener("click", resetForm);

  $("journalForm").addEventListener("submit", async event => {
    event.preventDefault();
    if (!currentUser) {
      say("請先登入。");
      return;
    }

    const record = {
      student_label: $("student").value.trim(),
      class_name: $("className").value.trim(),
      journal_date: $("journalDate").value,
      mood: $("mood").value ? Number($("mood").value) : null,
      concern_level: $("concern").value,
      status: $("status").value,
      journal_content: $("content").value.trim(),
      teacher_feedback: $("feedback").value.trim(),
      next_step: $("nextStep").value.trim(),
      updated_at: new Date().toISOString()
    };

    if (!record.student_label || !record.journal_content || !record.journal_date) {
      say("請填寫學生代稱、日期及日記內容。");
      return;
    }

    $("saveBtn").disabled = true;
    say("正在儲存……");

    let result;
    if (editingId) {
      result = await client.from("journals")
        .update(record)
        .eq("id", editingId)
        .select("id");
    } else {
      result = await client.from("journals")
        .insert({ ...record, created_by: currentUser.id })
        .select("id");
    }

    $("saveBtn").disabled = false;

    if (result.error) {
      say("儲存失敗：" + result.error.message);
      return;
    }

    if (!result.data || result.data.length === 0) {
      say("沒有收到儲存確認。請重新整理紀錄並確認資料是否已更新。");
      return;
    }

    resetForm();
    say("儲存成功。");
    await loadJournals();
  });

  if (SUPABASE_PUBLISHABLE_KEY.startsWith("請在這裡")) {
    showApp(false);
    say("請先在程式碼中填入 Supabase Publishable key。");
    return;
  }

  if (!window.supabase) {
    say("無法載入 Supabase 程式庫，請檢查網路連線後重試。");
    return;
  }

  client = window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_PUBLISHABLE_KEY
  );

  resetForm();
  checkSession();

  client.auth.onAuthStateChange((_event, session) => {
    currentUser = session?.user || null;
    if (!currentUser) {
      showApp(false);
    }
  });
})();
</script>
</body>
</html>
