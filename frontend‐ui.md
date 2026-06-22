<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Frontend-UI</h1>
<p>Dashboard interface for SecOps Intelligence. Served as static files via Nginx. All business logic runs client-side in JavaScript; backend services are called over REST / Webhook.</p>
<h2>Role</h2>
<p>The frontend is a presentation layer only. Summarization, similarity scoring, email rendering, and dispatch all happen in the backend. The frontend triggers, edits, buffers, and previews.</p>
<h2>Files</h2>
<pre><code>frontend/
├── index.html   # structure + styles
└── app.js       # all interaction logic
</code></pre>
<p>Nginx mounts the whole <code>./frontend</code> directory, so <code>app.js</code> is served automatically with no extra config.</p>
<h2>Backend Endpoints</h2>

Constant | Address | Purpose
-- | -- | --
API_URL | :8001/api/news | Fetch news list (dashboard-api)
N8N_WEBHOOK | :5678/webhook/cyber-news | Trigger summary + similarity
RENDER_URL | :8002/render | 3 articles -> HTML email (render-service)
DISPATCHER_URL | :8080/app/v1 | Mass dispatch (news-dispatcher)


<h2>State</h2>
<ul>
<li><code>globalNewsData</code> — cached news list for modals to read.</li>
<li><code>digestQueue</code> (localStorage) — articles added to the weekly digest, max 3.</li>
<li><code>pendingHtml</code> — rendered email HTML awaiting dispatch confirmation.</li>
</ul>
<h2>Flow</h2>
<pre><code class="language-mermaid">sequenceDiagram
  participant U as User
  participant loadFeed
  participant openNewsModal
  participant triggerAnalysis
  participant openDigestModal
  participant addToQueue
  participant confirmDispatch
  U-&gt;&gt;loadFeed: page load / 30s interval
  loadFeed--&gt;&gt;U: render cards
  U-&gt;&gt;openNewsModal: click card
  U-&gt;&gt;triggerAnalysis: click "Analyze"
  triggerAnalysis--&gt;&gt;openDigestModal: json { data, similarity }
  U-&gt;&gt;addToQueue: click "Add to digest"
  alt queue &lt; 3
    addToQueue-&gt;&gt;loadFeed: saveQueue -&gt; reload
  else queue === 3
    addToQueue-&gt;&gt;addToQueue: POST /render -&gt; pendingHtml
    addToQueue--&gt;&gt;U: openPreviewModal(html)
    U-&gt;&gt;confirmDispatch: click "Dispatch"
    confirmDispatch-&gt;&gt;loadFeed: clearQueue -&gt; reload
  end
</code></pre>
<h2>Modals</h2>
<p><strong>News Preview</strong> — shows the raw title / summary of a clicked card, with an "Analyze" button.</p>
<p><strong>Digest Editor</strong> — left: six editable fields (title, date, scope, impact, summary, url); right: Word2Vec customer similarity (Top 20). Fields are pre-filled from the JSON returned by n8n and can be edited.</p>
<p><strong>Email Preview</strong> — once the 3rd article is added, the full email HTML from render-service is shown in an <code>&lt;iframe srcdoc&gt;</code>. Dispatch only happens after confirmation.</p>
<h2>Functions</h2>
<p><strong>Feed</strong></p>
<ul>
<li><code>loadFeed()</code> — fetch and render news cards, mark items already in the queue; polls every 30s.</li>
</ul>
<p><strong>Queue</strong></p>
<ul>
<li><code>getQueue()</code> / <code>saveQueue()</code> — read/write localStorage.</li>
<li><code>clearQueue()</code> — empty the queue.</li>
<li><code>updateQueueBar()</code> — update the 3-slot progress bar and button label (1/3 -&gt; 2/3 -&gt; 3/3).</li>
</ul>
<p><strong>News Modal</strong></p>
<ul>
<li><code>openNewsModal(index)</code> / <code>closeNewsModal()</code> — open/close news preview.</li>
<li><code>triggerAnalysis(url)</code> — fetch the n8n webhook, wait for JSON, then open the editor. Uses fetch instead of page redirect so the user stays on the dashboard and the queue can accumulate.</li>
</ul>
<p><strong>Digest Editor</strong></p>
<ul>
<li><code>openDigestModal(json)</code> / <code>closeDigestModal()</code> — fill fields, render similarity chart.</li>
<li><code>renderSimilarityChart(scores)</code> — sort, take Top 20, draw bars.</li>
<li><code>collectPayload()</code> — gather the six fields; each textarea is split by newline into a <code>list[str]</code>, forming the dict render-service expects.</li>
<li><code>copyDigest()</code> — copy the current summary as plain text.</li>
</ul>
<p><strong>Dispatch</strong></p>
<ul>
<li><code>addToQueue()</code> — push to the queue. First two articles close the modal and reload; the 3rd calls render-service then opens the preview.</li>
<li><code>openPreviewModal(html)</code> / <code>closePreviewModal()</code> — load email preview via <code>srcdoc</code>.</li>
<li><code>confirmDispatch()</code> — call dispatcher, clear queue on success.</li>
</ul>
<p><strong>Settings</strong></p>
<ul>
<li><code>toggleSettings()</code> / <code>refreshSourceList()</code> / <code>addNewRss()</code> / <code>deleteSource(url)</code> — RSS source CRUD against dashboard-api's <code>/api/rss-sources</code>.</li>
</ul>
<h2>Design Notes</h2>
<p><strong>Why fetch instead of redirect</strong>
The old version used <code>window.location.href</code> to jump to n8n, which left the dashboard and made multi-article accumulation impossible. With fetch the user stays on the page, so localStorage accumulation works.</p>
<p><strong>Why the editor lives in the frontend, not the n8n-returned page</strong>
n8n's Respond to Webhook serves HTML in a sandboxed iframe where <code>localStorage</code> is blocked (missing <code>allow-same-origin</code>), so cross-page accumulation fails. n8n was changed to return JSON only, and the editor + queue logic moved to the frontend.</p>
<p><strong>Why preview before dispatch</strong>
AI summary quality is inconsistent. Showing the actual email via iframe before sending prevents bad content from going out to customers.</p>
<h2>CORS Notes</h2>
<p>The frontend must be served over HTTP (not <code>file://</code>, which gives a <code>null</code> origin and gets blocked). All backend services must enable CORS: n8n via <code>N8N_CORS_ALLOW_ORIGIN</code>, render-service and dispatcher by setting <code>Access-Control-Allow-Origin</code> at the application layer.</p></body></html><!--EndFragment-->
</body>
</html>