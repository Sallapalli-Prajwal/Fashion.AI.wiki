

<!--
OutfitVision – AI Personal Stylist
GitHub Wiki HTML Page
Paste this into a new Wiki page. GitHub supports inline HTML.
-->

<style>
  :root{
    --bg:#0f172a;--card:#111827;--ink:#e5e7eb;--muted:#94a3b8;--accent:#38bdf8;--ok:#22c55e;--warn:#f59e0b;--danger:#ef4444;
    --chip:#1f2937;--code:#0b1220;
  }
  html, body { background: var(--bg); color: var(--ink); font: 16px/1.6 system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, "Helvetica Neue", Arial, "Apple Color Emoji","Segoe UI Emoji"; }
  a { color: var(--accent); text-decoration: none; }
  a:hover { text-decoration: underline; }
  .page { max-width: 1000px; margin: 32px auto; padding: 24px; background: var(--card); border: 1px solid #1f2937; border-radius: 14px; }
  h1,h2,h3 { line-height: 1.25; }
  h1 { font-size: 2rem; margin: 0 0 16px; }
  h2 { font-size: 1.35rem; margin-top: 28px; border-left: 4px solid var(--accent); padding-left: 10px; }
  h3 { font-size: 1.05rem; margin-top: 18px; color: var(--muted); }
  .kicker { color: var(--muted); font-weight: 500; letter-spacing: .02em; }
  .toc { background: #0b1220; border:1px solid #1f2937; padding: 12px 14px; border-radius: 10px; }
  .toc a { margin-right: 14px; white-space: nowrap; }
  .grid { display: grid; gap: 12px; }
  .grid-2 { grid-template-columns: repeat(2, minmax(0,1fr)); }
  .chip { display: inline-block; background: var(--chip); color: var(--ink); border:1px solid #1f2937; padding: 2px 8px; border-radius: 999px; font-size: 12px; margin-right: 6px; }
  .note { border-left: 4px solid var(--accent); padding: 8px 12px; background: #0b1220; border-radius: 8px; }
  .ok { color: var(--ok); font-weight: 600; }
  .warn { color: var(--warn); font-weight: 600; }
  .danger { color: var(--danger); font-weight: 600; }
  table { width: 100%; border-collapse: collapse; background: #0b1220; border:1px solid #1f2937; border-radius: 10px; overflow: hidden; }
  th, td { border-bottom:1px solid #1f2937; padding: 10px 12px; text-align: left; vertical-align: top; }
  th { color: var(--muted); font-weight: 600; }
  code, pre { background: var(--code); color: #d6e7ff; border:1px solid #1f2937; border-radius: 10px; }
  code { padding: 2px 6px; }
  pre { padding: 14px; overflow: auto; }
  details { background:#0b1220; border:1px solid #1f2937; border-radius: 10px; padding: 10px 12px; }
  summary { cursor: pointer; font-weight: 600; }
  .kbd { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace; background:#0b1220; border:1px solid #1f2937; padding: 2px 6px; border-radius: 6px; }
  .footer { color: var(--muted); font-size: 12px; margin-top: 24px; }
</style>

<div class="page">

  <h1>🧥 OutfitVision – AI Personal Stylist</h1>
  <div class="kicker">Project 2 Proposal · ERN (Express · React · Node) · Google Vision + Gemini · Firestore · Cloud Run</div>

  <div class="toc">
    <strong>Table of Contents:</strong>
    <a href="#purpose">Purpose & Description</a> ·
    <a href="#mockups">Mockup Interfaces</a> ·
    <a href="#system-diagram">System Diagram</a> ·
    <a href="#flow">Flow of Control</a> ·
    <a href="#data-model">Data Model</a> ·
    <a href="#api">API Endpoints</a> ·
    <a href="#deployment">Deployment</a> ·
    <a href="#analytics">Analytics & Logging</a> ·
    <a href="#timeline">Milestones</a> ·
    <a href="#rubric">Rubric Mapping</a>
  </div>

  <!-- 1. PURPOSE -->
  <h2 id="purpose">1) App Purpose / Description</h2>
  <p><strong>OutfitVision</strong> is a Single Page Application that connects to a user’s <em>Pinterest</em> or <em>Google Photos</em> library, analyzes outfit photos using <strong>Google Vision API</strong>, and asks <strong>Google Gemini</strong> to interpret the results as style categories, descriptive summaries, and personalized outfit recommendations. Results are persisted in <strong>Google Firestore</strong> and visualized in a dashboard.</p>

  <div class="grid grid-2">
    <div class="note">
      <strong>Objectives</strong>
      <ul>
        <li>Fetch user outfit images from SocialNetwork X (Pinterest/Google Photos) via OAuth.</li>
        <li>Use Vision to detect clothing items, colors, patterns, accessories.</li>
        <li>Use Gemini to label overall style, generate captions, and suggest improvements.</li>
        <li>Store results per-image in Firestore; de-dupe via image URL key.</li>
        <li>Present trends (style mix, color frequency) + recommendations.</li>
      </ul>
    </div>
    <div>
      <span class="chip">ERN (Express · React · Node)</span>
      <span class="chip">Google Cloud Run</span>
      <span class="chip">Firestore</span>
      <span class="chip">Vision API</span>
      <span class="chip">Gemini API</span>
      <span class="chip">OAuth 2.0</span>
    </div>
  </div>

  <h3>Sample Output Row</h3>
  <table>
    <thead>
      <tr><th>Photo</th><th>Vision Tags</th><th>Gemini Summary</th><th>Style Category</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>outfit1.jpg</td>
        <td>blazer, jeans, sunglasses, loafers, navy, cotton</td>
        <td>Smart-casual with minimalist accessories; suitable for daytime meetings.</td>
        <td>Casual Chic</td>
      </tr>
    </tbody>
  </table>

  <!-- 2. MOCKUPS -->
  <h2 id="mockups">2) Mockup Interfaces (Figma Guide)</h2>

  <details open>
    <summary>Screen A — Login / Connect</summary>
    <ul>
      <li>CTA buttons: <span class="kbd">Connect Pinterest</span> · <span class="kbd">Connect Google Photos</span></li>
      <li>OAuth consent → redirect back with token stored server-side.</li>
    </ul>
  </details>

  <details open>
    <summary>Screen B — Gallery (Analyzed Photos)</summary>
    <ul>
      <li>Grid of user photos (thumbnail, processed badge, date).</li>
      <li>Hover → shows Vision tags; footer → Gemini caption & style chip.</li>
      <li>Bulk actions: Re-run analysis · Save to Style Profile.</li>
    </ul>
  </details>

  <details open>
    <summary>Screen C — AI Style Insights</summary>
    <ul>
      <li>Charts: Top colors (pie), Style categories (bar), Activity over time (line).</li>
      <li>“Generate Outfit Suggestions” → calls Gemini with user’s style profile.</li>
      <li>Download “My Style Summary” as PDF.</li>
    </ul>
  </details>

  <details>
    <summary>Screen D — Profile (History & Settings)</summary>
    <ul>
      <li>History of analyses (paginate). Reanalyze/Delete record.</li>
      <li>Privacy toggles, API key vault (server-side), sign out.</li>
    </ul>
  </details>

  <!-- 3. SYSTEM DIAGRAM -->
  <h2 id="system-diagram">3) System Diagram</h2>
  <pre>
React SPA (Vite/CRA)
   │  HTTPS (JWT/Firebase Auth optional)
   ▼
Express/Node API  (Cloud Run)
   ├─ OAuth clients → Pinterest / Google Photos
   ├─ Vision API    → label/color/object detection
   ├─ Gemini API    → style classification, captions, suggestions
   └─ Firestore     → persist {userId, photoURL, visionTags, geminiSummary, category, timestamps}
   ▲
   │
Analytics & Logs (structured)
  </pre>

  <!-- 4. FLOW -->
  <h2 id="flow">4) Flow of Control (Technical Details)</h2>

  <ol>
    <li><strong>Authenticate user</strong> via Pinterest or Google Photos (OAuth 2.0). Backend stores tokens securely (server-only).</li>
    <li><strong>Retrieve photos</strong> using provider APIs. Return list of image URLs to backend.</li>
    <li><strong>De-duplicate</strong>: query Firestore for existing <code>photoURL</code> keys; keep only unseen <code>[UP’]</code>.</li>
    <li><strong>Per-photo pipeline</strong>:
      <ol>
        <li>Vision: <code>images:annotate</code> (LABEL_DETECTION, optional IMAGE_PROPERTIES for colors).</li>
        <li>Gemini: prompt with Vision tags + minimal photo context → get style category, captions, suggestions.</li>
        <li>Compose record and <strong>store</strong> to Firestore.</li>
      </ol>
    </li>
    <li><strong>Retrieve & render</strong> user records for dashboards; compute aggregates client-side or via /stats endpoints.</li>
    <li><strong>Log & instrument</strong> every external API call (latency, status, cost counters).</li>
  </ol>

  <h3>Example: Vision Request</h3>
  <pre><code>{
  "requests": [{
    "image": { "source": { "imageUri": "&lt;photoURL&gt;" } },
    "features": [
      { "type": "LABEL_DETECTION", "maxResults": 10 },
      { "type": "IMAGE_PROPERTIES", "maxResults": 1 }
    ]
  }]
}</code></pre>

  <h3>Example: Gemini Prompt (server-side)</h3>
  <pre><code>System: You are a fashion stylist. Be concise and practical.
User: Analyze this outfit photo. Vision tags: [jeans, blazer, sunglasses, navy, loafers].
Return JSON with: summary, styleCategory (one of "Streetwear","Formal","Casual Chic","Vintage","Athleisure"), topColors[], suggestions[].
</code></pre>

  <!-- DATA MODEL -->
  <h2 id="data-model">Data Model (Firestore)</h2>

  <table>
    <thead><tr><th>Collection / Doc</th><th>Fields</th><th>Notes</th></tr></thead>
    <tbody>
      <tr>
        <td><code>users/{userId}</code></td>
        <td><code>displayName, email, createdAt</code></td>
        <td>Optional if using Firebase Auth; otherwise keep minimal profile.</td>
      </tr>
      <tr>
        <td><code>users/{userId}/outfits/{docId}</code></td>
        <td><code>photoURL (PK), visionTags[], topColors[], geminiSummary, styleCategory, suggestions[], processedAt</code></td>
        <td><code>docId</code> can be hash(photoURL).</td>
      </tr>
      <tr>
        <td><code>stats/{userId}</code></td>
        <td><code>styleCounts{…}, colorCounts{…}, lastUpdated</code></td>
        <td>Optional pre-aggregations for faster dashboards.</td>
      </tr>
    </tbody>
  </table>

  <!-- API -->
  <h2 id="api">Backend API Endpoints (Express)</h2>
  <table>
    <thead><tr><th>Method & Path</th><th>Description</th><th>Auth</th></tr></thead>
    <tbody>
      <tr><td><code>GET /auth/pinterest</code></td><td>Start OAuth flow</td><td>Public</td></tr>
      <tr><td><code>GET /auth/google-photos</code></td><td>Start OAuth flow</td><td>Public</td></tr>
      <tr><td><code>GET /photos</code></td><td>Fetch user photos from provider</td><td>Bearer token</td></tr>
      <tr><td><code>POST /analyze</code></td><td>Analyze new photos → Vision + Gemini → store</td><td>Bearer token</td></tr>
      <tr><td><code>GET /records</code></td><td>List processed records (paginate)</td><td>Bearer token</td></tr>
      <tr><td><code>GET /stats</code></td><td>Aggregated stats for charts</td><td>Bearer token</td></tr>
      <tr><td><code>DELETE /records/:id</code></td><td>Delete record</td><td>Bearer token</td></tr>
    </tbody>
  </table>

  <h3>Environment Variables</h3>
  <pre><code>PINTEREST_CLIENT_ID=
PINTEREST_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GCP_PROJECT_ID=
GOOGLE_APPLICATION_CREDENTIALS=/secrets/service_account.json
GEMINI_API_KEY=
VISION_API_KEY=
FIRESTORE_DB=(default)
JWT_SECRET= # if using custom auth
</code></pre>

  <!-- DEPLOYMENT -->
  <h2 id="deployment">Deployment (Google Cloud Run)</h2>
  <ol>
    <li>Build React (<span class="kbd">npm run build</span>), serve via Express static or separate bucket.</li>
    <li>Dockerize Node/Express; mount service account as secret for Firestore and Vision/Gemini auth.</li>
    <li>Deploy to Cloud Run (min instances 0–1; set concurrency and CPU as needed).</li>
    <li>Set allowed redirect URIs for OAuth to the Cloud Run URL.</li>
  </ol>

  <h3>Minimal Dockerfile (server)</h3>
  <pre><code>FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 8080
CMD ["node","server.js"]</code></pre>

  <!-- ANALYTICS -->
  <h2 id="analytics">Analytics & Logging</h2>
  <ul>
    <li>Log each external call: <code>{userId, provider, endpoint, latencyMs, status, costEst}</code>.</li>
    <li>Client events: page views, analyze clicks, suggestion downloads.</li>
    <li>Dashboards: calls/day, avg latency, success rate; user style trends.</li>
  </ul>

  <!-- TIMELINE -->
  <h2 id="timeline">Milestones & Due Dates</h2>
  <table>
    <thead><tr><th>Milestone</th><th>Deliverable</th><th>Status</th></tr></thead>
    <tbody>
      <tr><td>Proposal (Oct 4, 11pm)</td><td>Purpose, mockups, diagram, flow</td><td class="ok">Ready</td></tr>
      <tr><td>Alpha (Week N)</td><td>OAuth + photo fetch + Vision pipeline</td><td>Pending</td></tr>
      <tr><td>Beta (Week N+1)</td><td>Gemini integration + Firestore + charts</td><td>Pending</td></tr>
      <tr><td>RC</td><td>Cloud Run deploy + docs + demo script</td><td>Pending</td></tr>
      <tr><td>Final (Dec 2, 9:30am)</td><td>App + Docs + Presentation</td><td>Pending</td></tr>
      <tr><td>Peer Grading (Dec 5, 4pm)</td><td>Evaluate groups fairly</td><td>Pending</td></tr>
    </tbody>
  </table>

  <!-- RUBRIC -->
  <h2 id="rubric">Rubric Mapping (Quick Check)</h2>
  <ul>
    <li><strong>Proposal (20)</strong> — this page covers purpose, mockups, diagram, flow.</li>
    <li><strong>Application Completion/Function (core)</strong> — OAuth, Vision + Gemini, Firestore, deploy.</li>
    <li><strong>Documentation+</strong> — README, usage guide, API docs, diagrams.</li>
    <li><strong>Analytics</strong> — logs + usage charts; peer-review ready.</li>
  </ul>

  <hr/>
  <div class="footer">
    Tip: Link your Figma mockups and add screenshot thumbnails under <em>Mockup Interfaces</em>. Include a short demo GIF in the Gallery section after alpha.
  </div>
  <p> screenshots </p>
<img width="1311" height="812" alt="Screenshot 2025-10-14 100343" src="https://github.com/user-attachments/assets/4e2131f9-7a90-4ece-84ca-2d04cf36eb33" />
<img  width="1271" height="788" alt="Screenshot 2025-10-14 100359" src="https://github.com/user-attachments/assets/6333f0ba-dff0-4b56-b063-1ed96bfc54f2" />
<img width="506" height="473" alt="Screenshot 2025-10-14 100533" src="https://github.com/user-attachments/assets/dd14bef7-9a7a-4296-88d0-c4e2598806fc" />

</div>

