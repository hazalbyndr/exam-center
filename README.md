# Sınav Merkezi | Exam Center

**🚀 Live Demo:** [Try Exam Center](https://exam-center-wheat.vercel.app)

Sınav Merkezi is a Turkish-language **educational frontend prototype** built with React 19 and Vite 8. It follows an exam from the teacher’s question bank to the student’s results and the administrator’s reports.

All three roles share data through `localStorage` in one browser profile on one origin. There is **no backend, database, or server-side authentication**. Use fictional data only.

## Run locally

Use Node.js 24 with npm. From the directory containing `package.json` and `package-lock.json`, run

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. No environment variables or database setup are required.

| Command | Purpose |
| --- | --- |
| `npm run build` | Create the production site in `dist/` |
| `npm run preview` | Serve the production build locally after building |
| `npm run lint` | Check the source with ESLint |
| `npm audit` | Check the dependency tree against known advisories |

## Try the demo

Select the role **before** entering its credentials. All three sample accounts use the public demo password `1234`.

| Role | Email | What to explore |
| --- | --- | --- |
| Öğretmen · Teacher | `ogretmen@example.com` | Question bank, exam creation and student progress |
| Öğrenci · Student | `ali@example.com` | Timed exams, question navigation and score history |
| Admin · Administrator | `admin@example.com` | Account status, roles, exam visibility and reports |

All seed accounts are fictional and use the reserved `example.com` domain. Use synthetic data for any additional accounts.

### Follow one exam across roles

Keep the same browser profile, host and port throughout the walkthrough.

1. Sign in as the teacher. Choose **+ Yeni Sınav**, enter a title and date, then select **Devam**. Choose **TEST SINAVI**, continue and select the first question about Türkiye’s capital. Click **Sınavı Yayınla** to publish.
2. Select **Çıkış Yap** and sign in as the student. Find the new exam, select **Sınava Gir**, choose **Ankara** and click **Sınavı Tamamla**. This one-question exam should score 100%.
3. Sign out and sign in as the administrator. Explore **Raporlar** for summary statistics or **Kullanıcılar** to manage demo accounts.

The welcome screen’s **Oturum Verisini Sıfırla** action clears the app’s saved exams, questions, results and accounts for this origin after confirmation. It restores the demo defaults on reload. The current demo uses version 4 storage keys. Older demo data is left untouched and is not imported.

## Question formats and grading

Teachers can save drafts or publish multiple-choice, written-response and mixed exams. Multiple-choice questions use an answer key and point values. Written responses are saved with their questions and marked **Öğretmen değerlendirmesi bekleniyor** (awaiting teacher review). Written and mixed exams have no final grade while review is pending. They count as submissions but do not affect averages, pass rates or pass/fail filters. The prototype does not include a manual grading screen.

The browser submits the current answers once when time expires. Keep the exam page open. Refreshing the page during an attempt loses unsaved answers.

For bulk entry, paste numbered questions or select a TXT file or text-based PDF. Scanned images require OCR outside this app. Put each option on its own line.

```text
1. What is the capital of Türkiye?
A) Istanbul
B) Ankara
C) Izmir
D) Bursa
```

Review the answer key before importing. The parser selects the first option by default, so choose **B** for this example.

## Security and limitations

- Anyone with access to the browser can inspect or change demo credentials, answer keys, roles and scores. The password reminder displays the stored password. Never enter a real password or student record.
- Data stays in the current browser profile and origin. Other devices and different preview URLs have separate data. Clearing site data removes saved work.
- PDF.js 6.5.438 and its matching worker are bundled locally and loaded on demand. Use small, trusted sample documents. Text extraction depends on the layout of the PDF.
- The interface requests DM Sans from Google Fonts. External resources may be unavailable offline.

## Vercel deployment settings

The app uses React state for navigation and builds to static files. For a [Vite project on Vercel](https://vercel.com/docs/frameworks/frontend/vite), use the following settings.

| Setting | Value |
| --- | --- |
| Root directory | Directory containing `package.json` |
| Framework preset | Vite |
| Node.js | 24.x |
| Install command | `npm ci` |
| Build command | `npm run build` |
| Output directory | `dist` |

After building, run `npm run preview` and repeat the walkthrough at the preview URL. A hosted deployment still stores each visitor’s data separately.

## Project structure

- `src/main.jsx` mounts the React application and loads the global styles.
- `src/App.jsx` contains the role screens, demo data, storage helpers, question parser and grading logic.
- `src/readPdf.js` extracts text from PDFs in the browser.
- `src/index.css` defines global styles.
- `vite.config.js` configures the React plugin.
- `package-lock.json` pins the dependency tree for reproducible installs.
