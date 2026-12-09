LAB GURU SHANKAR – MCQ ACADEMY
================================

This is a static web-app starter for Cloudflare Pages.

Included:
- Responsive mobile/desktop interface
- 10 subject categories and agreed target counts (4,400 total)
- 20 reviewed starter/sample MCQs with explanations
- Subject and mixed practice, answer feedback, scoring, previous/next
- Local attempt tracking in the browser
- JSON question import/export and template download

IMPORTANT:
This package does NOT yet contain all 4,400 MCQs. The full question bank must be authored,
scientifically reviewed, and imported in batches. Imported questions and progress in this
starter version are stored only in the browser's localStorage, not shared between students.
There is no secure student login or cloud admin database in this starter version.

CLOUDFLARE PAGES DEPLOYMENT
1. Sign in to Cloudflare Dashboard.
2. Open Workers & Pages -> Create -> Pages -> Upload assets (Direct Upload).
3. Upload the contents of this folder (index.html must be at the root).
4. Deploy and test the generated *.pages.dev address.
5. In Pages -> Custom domains, add mcq.shankarshahi.com.np.
6. Cloudflare will guide you to add/confirm the required DNS record. Ensure the domain
   shankarshahi.com.np is already active in the same Cloudflare account and follow its
   current DNS instructions.

For a production student platform, add Cloudflare Workers + D1 (or another backend) for
authentication, shared question bank, admin roles and student progress. Do not put admin
passwords or secret API keys in this static HTML.
