<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#101411">
  <title>DEEP — A place to talk</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0; background: #101411; color: #f2f4f1;
      font-family: Arial, Helvetica, sans-serif;
    }
    .wrap { width: min(720px, 92%); margin: auto; }
    header {
      padding: 22px 0; border-bottom: 1px solid #303a33;
      font-size: 24px; font-weight: 800; letter-spacing: 5px;
    }
    header span, .accent { color: #b8d5bd; }
    .hero { padding: 65px 0 42px; }
    .eyebrow { color: #b8d5bd; font-size: 12px; letter-spacing: 3px; }
    h1 { font-size: clamp(42px, 10vw, 66px); line-height: 1.03; margin: 18px 0; }
    h1 span { color: #b8d5bd; }
    .intro { color: #aab4ac; font-size: 17px; line-height: 1.7; max-width: 570px; }
    .button {
      display: inline-block; border: 0; border-radius: 12px; padding: 15px 20px;
      background: #b8d5bd; color: #142017; text-decoration: none;
      font-size: 16px; font-weight: 700; margin-top: 20px; cursor: pointer;
    }
    .button.secondary { background: #252e28; color: #f2f4f1; border: 1px solid #39443c; }
    section { scroll-margin-top: 20px; }
    .panel, .post {
      background: #1a211c; border: 1px solid #303a33;
      border-radius: 16px; padding: 20px; margin: 18px 0;
    }
    #write { display: none; }
    #write:target { display: block; }
    label { display: block; color: #c5cec7; margin: 14px 0 7px; }
    input, textarea, select {
      width: 100%; padding: 13px; border-radius: 10px;
      border: 1px solid #3a463d; background: #101612;
      color: #fff; font: inherit;
    }
    textarea { min-height: 145px; resize: vertical; }
    .hint { color: #aab4ac; font-size: 13px; line-height: 1.5; }
    .post p { white-space: pre-wrap; overflow-wrap: anywhere; line-height: 1.6; }
    .post small { color: #aab4ac; }
    .tag { color: #b8d5bd; font-size: 12px; letter-spacing: 1px; }
    .feed-empty { color: #aab4ac; padding: 18px 0; }
    footer { border-top: 1px solid #303a33; margin-top: 45px; padding: 25px 0 40px; color: #aab4ac; font-size: 13px; }
  </style>
</head>
<body>
  <div class="wrap">
    <header>DEEP<span>.</span></header>

    <main>
      <section class="hero" id="home">
        <div class="eyebrow">A SPACE TO BE HEARD</div>
        <h1>You can talk<br><span>about it here.</span></h1>
        <p class="intro">
          Whatever is on your mind, you don't have to keep it to yourself.
          Share your thoughts, listen to others and respond with kindness.
        </p>
        <a class="button" href="#write">Start a conversation →</a>
      </section>

      <section class="panel" id="write">
        <h2>What's on your mind?</h2>
        <p class="hint">Write as much or as little as you want. You can use Anonymous as your display name.</p>
        <form id="postForm">
          <label for="displayName">Display name (optional)</label>
          <input id="displayName" maxlength="30" placeholder="Anonymous">
          <label for="message">Your conversation</label>
          <textarea id="message" maxlength="3000" placeholder="You can talk about it here..." required></textarea>
          <button class="button" type="submit">Post conversation</button>
          <a class="button secondary" href="#home">Cancel</a>
        </form>
      </section>

      <section id="conversations">
        <h2>Conversations</h2>
        <p class="hint">A place to share and listen without judgement.</p>
        <div id="feed"><p class="feed-empty">No conversations yet. You can start the first one.</p></div>
      </section>
    </main>

    <footer>
      <strong>DEEP.</strong> — Some conversations deserve more time.
      <p>Prototype: posts are saved only in this browser on this device. They are not shared with other visitors yet.</p>
      <p>Please protect your privacy. Don't post addresses, phone numbers, passwords or other identifying details.</p>
    </footer>
  </div>

  <script>
    const KEY = "deep_first_working_prototype";
    const form = document.getElementById("postForm");
    const feed = document.getElementById("feed");
    let posts = [];

    try {
      const stored = JSON.parse(localStorage.getItem(KEY) || "[]");
      if (Array.isArray(stored)) posts = stored;
    } catch (error) {
      posts = [];
    }

    function renderPosts() {
      feed.replaceChildren();
      if (posts.length === 0) {
        const empty = document.createElement("p");
        empty.className = "feed-empty";
        empty.textContent = "No conversations yet. You can start the first one.";
        feed.appendChild(empty);
        return;
      }

      posts.forEach(function(post) {
        const article = document.createElement("article");
        article.className = "post";

        const tag = document.createElement("div");
        tag.className = "tag";
        tag.textContent = "COMMUNITY CONVERSATION";

        const message = document.createElement("p");
        message.textContent = post.message;

        const author = document.createElement("small");
        author.textContent = "Posted by " + post.name + " · " + post.date;
article.append(tag, message, author);
        feed.appendChild(article);
      });
    }

    form.addEventListener("submit", function(event) {
      event.preventDefault();

      const message = document.getElementById("message").value.trim();
      const name = document.getElementById("displayName").value.trim() || "Anonymous";

      if (!message) {
        alert("Write something first.");
        return;
      }

      posts.unshift({
        name: name,
        message: message,
        date: new Date().toLocaleString()
      });

      try {
        localStorage.setItem(KEY, JSON.stringify(posts));
      } catch (error) {
        alert("This browser could not save the post on this device.");
      }

      form.reset();
      history.replaceState(null, "", "#conversations");
      renderPosts();
      document.getElementById("conversations").scrollIntoView({ behavior: "smooth" });
    });

    renderPosts();
  </script>
</body>
</html>
