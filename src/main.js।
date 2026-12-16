import "./style.css";

const app = document.querySelector("#app");

let lang = "bn";

const copy = {
  bn: {
    sub: "সংগঠনের সদস্যদের নিরাপদ যোগাযোগ",
    login: "সদস্য প্রবেশ",
    id: "সদস্য আইডি",
    pass: "পাসওয়ার্ড",
    enter: "প্রবেশ করুন",
    notice: "নোটিশ বোর্ড",
    members: "সদস্য তালিকা",
    chat: "গ্রুপ আলোচনা",
    events: "কার্যক্রম",
    demo: "এটি প্রাথমিক UI ডেমো। Firebase যুক্ত করলে লগইন ও ডেটা সংরক্ষণ চালু হবে।"
  },
  en: {
    sub: "Secure communication for organization members",
    login: "Member sign in",
    id: "Member ID",
    pass: "Password",
    enter: "Sign in",
    notice: "Notice board",
    members: "Members",
    chat: "Group discussion",
    events: "Events",
    demo: "This is an initial UI demo. Connect Firebase to enable sign-in and data storage."
  }
};

function render() {
  const t = copy[lang];

  app.innerHTML = `
    <header>
      <div class="mark">✦</div>
      <div>
        <b>UNITY CONNECT</b>
        <small>${t.sub}</small>
      </div>
      <button id="language">
        ${lang === "bn" ? "English" : "বাংলা"}
      </button>
    </header>

    <main>
      <section class="hero">
        <span class="eyebrow">MEMBERS COMMUNITY</span>
        <h1>একসাথে যুক্ত,<br><em>একসাথে এগিয়ে</em></h1>
        <p>${t.demo}</p>
      </section>

      <section class="panel">
        <h2>${t.login}</h2>

        <label>
          ${t.id}
          <input placeholder="UC-000001" />
        </label>

        <label>
          ${t.pass}
          <input type="password" placeholder="••••••••" />
        </label>

        <button class="primary" id="signin">
          ${t.enter}
        </button>

        <p class="hint">
          প্রবেশের জন্য সংগঠনের দেওয়া সদস্য আইডি প্রয়োজন।
        </p>
      </section>

      <section class="tiles">
        <article><span>▤</span><b>${t.notice}</b></article>
        <article><span>◎</span><b>${t.members}</b></article>
        <article><span>◌</span><b>${t.chat}</b></article>
        <article><span>▦</span><b>${t.events}</b></article>
      </section>
    </main>

    <footer>UNITY CONNECT · Community platform</footer>
  `;

  document.querySelector("#language").onclick = () => {
    lang = lang === "bn" ? "en" : "bn";
    render();
  };

  document.querySelector("#signin").onclick = () => {
    alert(
      lang === "bn"
        ? "এটি এখনো ডেমো। Firebase Authentication সেটআপ প্রয়োজন।"
        : "Demo only. Firebase Authentication setup is required."
    );
  };
}

render();
