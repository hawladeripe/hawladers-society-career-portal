# Hawladers Society Career Portal

![Hawladers Society Career Portal: home page on desktop, CV Review and CV writing on mobile](images/cover.png)

**A free, AI-assisted path to a first job for young people in Bangladesh.**
Live at **[hawladers.com](https://hawladers.com)** · Built and launched in December 2026 · Case study

> This repository is a case study. It explains the problem, the product and the engineering decisions, with screenshots and short code excerpts. The portal's full source code is private.

---

## At a glance

| | |
| --- | --- |
| **Organisation** | Hawladers Society, a volunteer-run non-profit (since 2019) that helps young people get their first job. Its rule: once you get a job, help three more people. |
| **My role** | Founder and product owner |
| **Users** | Students and fresh graduates (many on low-end phones and mobile data), volunteer professionals, admins |
| **Stack** | PHP 8.3, MariaDB, vanilla JavaScript, shared cPanel hosting, Cloudflare Workers AI, Groq as backup AI |
| **Timeline** | Plan on 10 Dec 2026 → live on hawladers.com on 15 Dec → version 1.11 on 17 Dec |
| **Size** | ~20,000 lines of PHP · 185 routes · 35 tables · 56 editable email templates · 9 background jobs · English and Bangla |

---

## The problem

Young people in Bangladesh without a professional network apply for jobs with weak CVs and no interview practice. Hawladers Society's volunteers helped them one-to-one, but they could not keep up, and the old WordPress site kept breaking: a background update left it stuck in maintenance mode, the host firewall blocked the plugin screens, and unused plugins still needed constant updates.

The constraints shaped every decision:

- **No budget.** Free tiers only: shared hosting and a daily free AI allowance.
- **Users who are not tech-savvy.** Many have only a phone, a photo of a paper CV, or a 15 MB Word file.
- **Two languages.** Every page must work in English and Bangla.
- **Personal data.** CVs hold phone numbers, addresses and work history.
- **Volunteers have day jobs.** They should not need another login.

## The solution

One portal that walks a young person through the path to a first job: **CV → test → interview → job**. Instant AI tools for tonight, and real volunteers for what AI cannot do.

![Get Help page: free AI tools first, volunteer services below](images/get-help.png)

### 1. CV Review by AI

The youth uploads a CV (PDF, Word or photos) and a job circular (link, file or pasted text). In about a minute they get a CV score, an ATS job-match score, format checks, what to fix first, stronger lines and missing keywords. Every page says clearly that an AI did the review, not a person.

The portal does **not** write the new CV. Instead the youth gets:
- a **ready prompt** to paste into a free AI (Gemini, or ChatGPT), which writes the new CV as Word and PDF;
- guidance for editing it themselves;
- the report by email (to themselves or a mentor) and as a printable PDF.

![CV Review on mobile: scores, next steps with a ready prompt, and a two-page photo CV made into a PDF](images/cv-review.png)

### 2. Any CV works, even a photo

Users who are not tech-savvy should never be blocked by a file. So the work happens in their browser before upload:
- **Photos** of a paper CV are straightened, resized and joined into one PDF.
- **Big Word files** keep their text, and their pictures are shrunk. In testing a 13.4 MB file became 0.3 MB and still opened in Word.
- **Big PDFs** are redrawn page by page; 16.8 MB became 0.1 MB. For a text PDF the browser also sends the PDF's own text, so no AI has to read pictures.
- **Scans** are read on the server by a vision model. A self-test picks the best free model; Llama 4 Scout read 96% of a sample CV, at about 26 seconds a page.

### 3. CV writing by AI

For youths with no CV at all, a guided form turns their details into a complete JSON prompt for their own AI assistant. That assistant asks follow-up questions, writes an ATS-friendly CV and returns it as Word and PDF. Nothing is stored on the server, and no portal AI allowance is used. The draft is kept only on the device, with a one-tap "Clear the form" for shared phones, and the youth can leave their phone and email out of the prompt.

![CV writing by AI: the form, the ready prompt and the JSON it builds](images/cv-writer.png)

### 4. Practice written tests

A timed test in a chat. The youth picks 15 to 30 minutes, and questions keep coming from a bank of 510 original questions (English, numbers, reasoning, workplace situations, plus a typing check) until time ends. Copy, paste and spelling help are switched off. AI scores each area, gives an English level and typing speed, and the report is emailed straight away. Each youth can take one test every 3 days.

![Practice test in progress](images/practice-test.png)

![Practice test report](images/test-report.png)

### 5. Mock jobs, run like real hiring

Practice positions go through real recruitment stages: apply with a CV, written test, panel interview, then selected or not. Panel members score on private links without signing in. Everyone gets feedback, cuts are real, and those selected get a certificate.

### 6. Volunteers work by email

Volunteers review CVs, take mock interviews and give career talks without ever signing in. They get task emails with the CV attached and simply reply. Replies are piped back into the portal and matched to the task. An admin checks each reply and releases it to the youth.

### 7. Admin built around the youth's journey

The dashboard shows only what needs action: requests to assign, volunteer replies to check, sessions to update and late tasks. Every youth has a "path to a job" view. Settings, email texts, AI behaviour and data-keeping periods can all be changed without code.

![Admin dashboard](images/admin-dashboard.png)

### Also

Help chat, interview prep (a ready prompt that researches the company and writes 28 likely questions with answers), skills pages, a blog, and the whole site in Bangla.

![Get help today panel, the Bangla home page and interview prep](images/help-bangla-prep.png)

---

## Architecture

```mermaid
flowchart LR
  Y["Youth on a phone<br/>English or Bangla"] -->|HTTPS| P
  A["Admins"] -->|/admin| P
  V["Volunteers<br/>email only"] <-->|tasks and replies| M

  subgraph H["Shared cPanel hosting"]
    P["PHP 8.3 front controller<br/>185 routes, strict CSP"]
    D[("MariaDB<br/>35 tables")]
    F["Private files<br/>outside the web root"]
    C["cron every 5 minutes<br/>9 jobs"]
    P --- D
    P --- F
    C --- D
  end

  P -->|signed requests| W["Cloudflare Worker<br/>AI bridge"]
  W --> AI["Workers AI<br/>text and vision models"]
  P -.->|free allowance used up| G["Groq<br/>backup AI"]
  P <--> M["Email<br/>SMTP out, piped in"]
  P --> CAL["Google Calendar<br/>and Meet"]
  Y -.->|copy-ready prompt| U["Youth's own Gemini or ChatGPT<br/>writes the CV as Word and PDF"]
```

- **Plain PHP, no framework.** No Composer and no build step. Each file does one job. Database changes run once, by themselves, on the first request after a deploy.
- **AI through a signed bridge.** The server signs each request (ECDSA P-256 with a timestamp), and a Cloudflare Worker checks the signature before calling Workers AI. No Cloudflare API token is kept on the web host.
- **Background work** runs from a single cron entry: AI scoring queues, reminders, the job board, OCR self-tests, a daily backup-AI health check and data retention.
- **Security.** A strict Content Security Policy with no inline scripts; sign-in codes stored hashed, valid 10 minutes, 5 tries; rate limits on sign-in and public forms; HTML sanitised against a whitelist; every private page checks on the server who owns it.

---

## Key decisions

| Decision | Why |
| --- | --- |
| **Rebuild in plain PHP instead of WordPress** | Shared hosting, no budget for managed services, and WordPress plugins caused most outages. Fewer moving parts means fewer surprises. |
| **Hand a prompt to the youth's own AI instead of generating the CV** | Writing a full CV uses a lot of AI. Free consumer assistants do it well and can return Word and PDF files. Our small daily budget goes to the part only we can do: reviewing the CV against the job. |
| **Process files in the browser** | Keeps the server's 4 MB limit and saves our bandwidth, while users still upload whatever they have. Done without WebAssembly or inline code, so the strict CSP stays unchanged. |
| **Plan for the AI running out** | "Come back tomorrow" was not acceptable. See below. |
| **Privacy by default** | Contact details are removed before text goes into AI prompts. Self-review CV text is deleted after 30 days, and admins never see it. Request files are deleted 180 days after closing. The CV writer stores nothing at all. |
| **Fair-use limits** | 3 AI CV Reviews and 2 report emails a day per youth, one practice test every 3 days, and caps on reading scanned pages. The free allowance is shared fairly, and nobody can drain it. |
| **Volunteers by email, not accounts** | Professionals with day jobs give their time more easily when helping is just replying to an email. |

### When the free AI runs out

Owner's rule: a young person who comes for help must never be sent away empty-handed.

```mermaid
flowchart TD
  R["CV Review sent"] --> Q{"Free Cloudflare AI<br/>left today?"}
  Q -->|yes| OK["Review ready in about a minute"]
  Q -->|no| B{"Backup AI ready<br/>and answering?"}
  B -->|yes| OK2["Review by the backup<br/>owner told once"]
  B -->|no| S["Saved for 6:05 am<br/>email when ready"]
  S --> HT["Get help today:<br/>self-review prompt, a volunteer,<br/>or message the team"]
```

- The backup is any OpenAI-compatible service; Groq's free plan is configured. A backup that fails to answer is treated as used up and retried every 30 minutes, so youths are never kept waiting on a dead service.
- A daily cron check tests the backup before anyone needs it.
- Warnings go only to the owner, at most one a day per kind. Youths see nothing until it affects them.

![Admin settings for the backup AI](images/admin-ai-fallback.png)

---

## Code excerpts

Short excerpts from the portal, lightly trimmed.

**Falling back without the youth noticing.** When Cloudflare's daily allowance is used up, text work goes to the backup. If the backup is also out, callers get a "used up" answer and show the help panel.

```php
function ai_backup_try(string $system, string $user, int $maxTokens): array
{
    $usedUp = ['ok' => false, 'error' => 'Daily AI allowance used up.', 'limit' => true];
    if (!ai_backup_ready() || ai_backup_out() || ai_backup_down()) {
        return $usedUp;
    }
    $res = ai_backup_call($system, $user, $maxTokens);
    if ($res['ok']) {
        ai_out_alert('backup_on');          // owner is told once, after the backup really answered
        return $res;
    }
    if (!empty($res['limit'])) {
        ai_mark_backup_out();               // backup's own daily limit: out until tomorrow
    } else {
        ai_mark_backup_down((string) $res['error']);  // not answering: try again in 30 minutes
    }
    return $usedUp;
}
```

**Not trusting the server's PHP build.** On launch day, CV uploads failed because the host's PHP build had no `fileinfo` extension. Since then, file types are read with `fileinfo` when it is there and from the file's first bytes when it is not.

```php
function file_mime(string $path): string
{
    if (class_exists('finfo')) {
        $m = (string) (new finfo(FILEINFO_MIME_TYPE))->file($path);
        if ($m !== '') {
            return strtolower($m);
        }
    }
    $h = (string) @file_get_contents($path, false, null, 0, 16);
    return match (true) {
        str_starts_with($h, '%PDF') => 'application/pdf',
        str_starts_with($h, "PK\x03\x04") => file_zip_mime($path),   // .docx is a zip
        str_starts_with($h, "\xD0\xCF\x11\xE0") => 'application/msword',
        str_starts_with($h, "\xFF\xD8\xFF") => 'image/jpeg',
        str_starts_with($h, "\x89PNG") => 'image/png',
        default => 'application/octet-stream',
    };
}
```

**The CV writer's prompt** (structure, abridged). It is built from the form with no AI call.

```json
{
  "task": "Write a complete, professional CV (resume) for me from the details in \"me\", aimed at \"target_job\". Then give it to me as two files: a Microsoft Word file (.docx) and a PDF file.",
  "who_i_am": "A young job seeker in Bangladesh, applying for entry-level or early-career jobs.",
  "steps": ["Read all of \"me\" and \"target_job\".", "If something important is missing, first ask me up to 5 short questions…", "…"],
  "rules": ["Use only facts from \"me\". Never invent a job, employer, date, number, degree, skill, certificate or award.", "…"],
  "layout": { "length": "One page…", "columns": "One column only… so an ATS can read every word.", "…": "…" },
  "target_job": { "job_title": "Customer service officer" },
  "me": { "full_name": "…", "education": ["…"], "experience": ["…"] }
}
```

---

## Testing and delivery

- **End-to-end browser tests** (Playwright) run against a local copy with a mock AI server. The mock can act out every failure the live site might meet: allowance used up, backup used up, backup not answering, a vision model failing.
- **Real files:** photo CVs, 13–17 MB Word and PDF files, scans, Bangla text and 390 px phone screens.
- **Releases** are versioned and documented in a living blueprint. They are deployed as checksummed packages that never include server configuration or secrets, then checked on the live site one page at a time.
- **24 versions** from 0.1 to 1.11 in eight days (10–17 Dec 2026), most of them shaped by the founder's review of the live site.

## What I learned

- **Design for the worst day, not the average one.** The AI contingency plan matters most on the day the free tier runs out.
- **The cheapest AI call is the one you hand to the user.** A good prompt for their own free assistant often beats generating the answer ourselves.
- **Meet people where they are.** A photo of a paper CV is a valid CV. The software adapts; the user does not.

## My role

I founded Hawladers Society and own this product. I defined the problem and the requirements, set the rules (fair-use limits, privacy, "never send a youth away"), made the product decisions, reviewed every release on the live site and ran the launch. Engineering was done with Claude (Anthropic) as an AI pair-engineer, under my direction.

---

<sub>Screenshots use made-up people and demo data. © Hawladers Society. Code excerpts are shown for illustration only.</sub>
