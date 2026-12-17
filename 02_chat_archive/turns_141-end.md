# Chat archive: turns 141–end (15–17 Dec 2026)

Summary: this range covers the close of the archive work (turn 141 marks turns 0–140 complete), the GitHub push of the repo (user created https://github.com/ufbash/alphasights-final-prep; Claude installed the Claude GitHub App via Chrome, scoped to that repo, and pushed), the mock-interview kit, the post-mock assessment, Kai confirmed for Friday 9am, the improved questions, the 12-sports challenge, study timings, the Quizlet sets, the Recall Studio knowledge pack, and the mock-calls role-play. Tool-call XML and noise are dropped from Claude turns; user turns are verbatim.

---

## Turn 141: Claude

[Tool work: edited PROGRESS.md to mark "Complete: turns 0–140 (as of 15 Dec, morning). Attachment contents (e.g. the Angel transcript) are not in the archive; only their names are."; remaining list changed to: the GitHub push, Bashir's ❓ answers, and the focused version (only when Bashir asks); committed "Chat archive complete through turn 140"; rechecked GitHub API for the repo.]

Everything is now in the local repo: the full chat archive (all 140 turns), the six-part v3 script, the interviewer research, the review notes, the gap list and all your source files. It still isn't on GitHub, because I can't create a repo from here and **alphasights-final-prep** doesn't exist on your account yet. Create it at github.com/new (private, no README) and I'll push straight away.

The archive keeps your messages word for word but couldn't capture what was inside attachments, such as Angel's transcript; it only notes that they were sent. If you still have that transcript, re-send it and I'll add it.

Your [❓] answers are still open (why you left Nigeria and why not Canada, why you moved to Regent, Caplimo's revenue or margin, whether the Tesco job has ended, one Uninn Infinity example, one negotiation deal). I'll build the short study version and the Quizlet sets when you ask.

## Turn 142: User

I have created it, its https://github.com/ufbash/alphasights-final-prep. control chrome to push it

## Turn 143: Claude

[Tool work: add_repo (push access) for ufbash/alphasights-final-prep; loaded the Chrome skill and tools; opened github.com/settings/installations and /settings/apps/authorizations; went to github.com/apps/claude/installations/new. Asked the user (AskUserQuestion) for approval: the Claude GitHub App was only authorised, not installed, so the session could not see the new private repo; proposed "Only select repositories", tick only alphasights-final-prep, Install & Authorize (read/write on code, PRs, issues, workflows, hooks; read-only on public repos; removable under Settings → Applications). Approval was given. Selected only ufbash/alphasights-final-prep, clicked Install & Authorize, finished linking, re-ran add_repo, set remote origin to https://github.com/ufbash/alphasights-final-prep, pushed main, registered the repo root, updated PROGRESS.md to "Pushed to https://github.com/ufbash/alphasights-final-prep (private) on 15 Dec. The Claude GitHub App is installed for this repo only.", pushed again, confirmed the remote head, closed the Chrome tab.]

The repo is now on GitHub and fully up to date: **https://github.com/ufbash/alphasights-final-prep** (private, 14 commits).

To get there, I used Chrome to install the Claude GitHub App, limited to this one repo as you approved, then pushed from here. Chrome couldn't push the files itself because they're stored here, not on your computer. If you ever want to remove that access, it's under GitHub Settings → Applications → Installed GitHub Apps.

To find things in the repo:
- `PROGRESS.md` says what's done and what's next.
- `01_script/v3/README.md` gives the reading order for the six script parts.
- `02_chat_archive/` has the whole chat, all 140 turns.
- `MISSED.md` lists what's still open.

From now on I'll work from the repo instead of rereading the chat.

Your 11:30 mock is next. Read the personal answers file (A–D) and the method file (L) before it. Your one-line answers on the open questions (Nigeria and Canada, Regent, Caplimo margin, Tesco, Uninn, a negotiation deal) can come whenever you're ready.

## Turn 144: User

Okay, let's have the mock calls. Which do we start with? And would it be better to open a new chat within this project file for the interview specifically so as to not rot your context. That means you'll need to send all the information needed for the interview to the chat and probably tell it to access the local repo, maybe, whichever you think is best or whichever method would be the most realistic. ?

## Turn 145: Claude

[Created file: 05_mock/Mock_Interview_Kit.md (also written to the project as claude/Mock_Interview_Kit.md). Full text in that file. Contents in brief:
- Header: candidate Bashir (Umar Farouk Bashir); role AlphaSights Associate, Client Service (Arabic speaker), Dubai (DUB CO27); real interview Wed 16 Dec 2026, 10:00 UK / 14:00 Dubai, Google Meet, ~1 hour, with Kai Schewe or Nikoloz Adeishvili (or another senior manager). Answer key = project docs claude/v3/ (A-D_personal_deep, E-F_stories_deep, K_company_and_role, L_method, M_arabic, G-J_personal_interviewers_rules); repo github.com/ufbash/alphasights-final-prep. Never read the key back to him.
- Realism rules: stay in character, one question at a time, no coaching; "why?" drilling (2-3 on decisions, weaknesses, why hire/not hire); hold him to his own words; interrupt after ~90 s or if he doesn't answer first; switch to Arabic once unannounced (Gulf-flavoured standard Arabic, 2-3 questions: intro, why AlphaSights, follow-up); one on-the-spot expert question (5 min) plus a short mock call (hesitant expert pushing back on rate, asks "who's the client?"); end with "What questions do you have for me?"; then feedback.
- Mock 1 (Nikoloz Adeishvili, VP PE & Corporate Accounts, Dubai; joined 2019 as Associate, Manager Consulting Accounts 2021-24, VP now; NYU Abu Dhabi Economics; casual but probing, tests consistency): ~55 min run of show: "Ignore the CV, tell me about yourself" then a why-chain (school, Ontario diploma, UK/Portsmouth and "why not Canada?", EFB, Caplimo, Warwick/FinTech, consulting vs expert networks) 12 min; Caplimo commercial probe (must say $290k worth of vehicles delivered, NOT revenue) 5 min; what makes an Associate succeed 3 min; career wants, 5 years, other processes (REAWM like GS; BCG Lagos) 5 min; expert question 5 min (e.g. PE fund looking at a GCC frozen-food distributor); mock call 6 min (busy former Head of Procurement, asks who the client is, wants higher rate); Arabic switch 4 min; weakness drilled 3 min; his questions 5 min.
- Mock 2 (Kai Schewe, SVP Middle East & Africa; joined as PE Associate 2017; Manager PE Europe; Manager Client Development MEA 2020-23; VP Consulting 2023-25; interim region head 2025; SVP since Jan 2026; values hard work, drive, ownership, team growth; AI pioneer; energetic, commercially direct): ~50 min: tell me about yourself; drive and values examples; the Christmas shipment ($400 ethics, "ransom?", who decided); AI (use of AI, will AI replace Associates, AlphaGPT); role (typical day, three misconceptions, how Associates are measured, products incl. when to use a survey instead of calls); region (Saudi consulting slowdown, Africa coverage); expert question (UAE data-centre cooling demand); why hire / why not; Caplimo pulling him away; short Arabic switch; his questions.
- Consistency facts: goes by Bashir ("Umar Farouk" on paper); start May 2027 (MSc completes spring 2027 after April assessment; never "illness" unless true); Caplimo co-founded 2021, 28 projects (7 imports, 12 facelifts, 9 restorations), over $290,000 worth of vehicles delivered, three equal co-founders (Ahmed logistics, Fahad sourcing/customs, Bashir US sourcing and strategy), day-to-day handed over, adviser from May 2027; round 1 answers (REAWM like GS; "calmer and more confident"; Uninn Infinity asked); round 2 case (Lanza buy side, Mazumdar sell side; feedback: use procurement for buyer's view, map value chain first, Head-of level not CEOs); Tesco 20-30 vacancies a day across ~5 stores, ~1,000 applicants reviewed, 200-300 called a week; Regent top 10% and best-comeback award; OSSD 70%; Portsmouth First; GS project Distinction; Arabic "proficient"; Hausa native; Japanese not claimed. Never says: politics for money, religion, "9-to-5", procrastination, list of ventures, a PhD, leaving after 2 years, "consulting is narrow", competitor's simulation, "ransom", "$290k revenue".
- Open gaps to probe: why he left Nigeria / why not Canada; Premier to Regent move and catch-up; Caplimo revenue/margin; whether Tesco has ended (tense); one Uninn Infinity example; one negotiation deal; what he did at the paint event.
- Feedback format: verdict hire/borderline/no hire in 2 lines; score 1-5 with evidence on answer-first structure/length, depth and numbers, consistency/truthfulness, commercial and role understanding, expert-question method (clarify, map, match, titles, 5 criteria, defend), mock call (firm, equal, compliance, rate, close), Arabic, quality of his questions; top 3 fixes with exact wording; anything scripted/artificial (Reddit candidate failed partly through over-preparation); new facts for the answer key.]
[Also copied the six v3 files to the project as claude/v3/*.md; committed "Add mock interview kit..." and pushed. Then noticed GitHub redirected: the repo had been renamed to ufbash/docs; set origin to https://github.com/ufbash/docs.git and confirmed the latest commit is up.]

Yes, open a new chat in this project for the mocks. This chat is very long, and a fresh interviewer will be sharper, stay in character better, and not carry my coaching habits. Start with the **Nikoloz-style mock**. It's the more likely format and the harder one: "ignore the CV", "why?" behind every decision, consistency checks, a 5-minute expert question and a firm mock call. Do the **Kai-style** one after a short break.

The new chat won't need this conversation. I've saved an interviewer brief in the project, **claude/Mock_Interview_Kit.md**. It covers both personas, a run-of-show for each, the checks on what you've said in earlier rounds, your open gaps, and a scoring rubric. I've also copied all six v3 answer files into the project under **claude/v3/**, so the interviewer can check your answers against them without reading them to you.

Paste this into the new chat:

```
Read the project doc claude/Mock_Interview_Kit.md and use the claude/v3/ docs as your private answer key. Run Mock 1 (Nikoloz style) exactly as the kit describes: stay in character, one question at a time, drill with "why?", hold me to my own words, interrupt if I run long or don't answer first, switch to Arabic once without warning, include the 5-minute expert question and the mock call. No feedback until the end, then give the feedback in the kit's format. Start now with your greeting and first question.
```

To make it realistic:
- Use voice dictation and answer out loud, without looking at your notes.
- Time your answers: aim for under 90 seconds each.
- When the feedback comes, paste its "new facts" list back to me. I'll add them to the answer files and the repo.

The GitHub push reported that the repo has moved to **ufbash/docs**. I've pointed the local copy there and the latest commit is up. If you didn't rename it yourself, check it's still set to Private, since it holds your transcripts.

## Turn 146: User

I have just completed the interview mock with the other chat. Have a look at it and let me know your own assessment. I only managed to do one yesterday and was just gearing up for the interview today. But I received some news that I guess we can interpret as positive. The interview has once again been moved up. And in this new invitation that we were sent, I managed to see who is actually going to interview us. It is indeed going to be Kai that's going to interview us. However, first read through my interview run. I can give it to you if you need it in detail.

## Turn 147: Claude

[Tool work: read an artifact (slug 4b6d317c-a888-4f8d-a6a0-96feda6d2392), listed recent chats, and read the mock-interview chat (conversation e6c59049-fb54-47f9-9f9c-f1f7dcb3c2b4) in pages, all 72 turns.]

I've read the whole mock run, all 72 turns. My verdict is **borderline, but every problem is fixable this morning.** The substance is good enough to pass. What would cost you the offer is three mistakes you made yourself, and with Kai you can avoid all of them.

**What was genuinely strong**
- **Your school answer, once pushed.** The extra accounting lessons with the top student, after 90% had dropped accounting, as the only male non-boarder staying back. That's the most convincing thing you said all session. It works because it's specific and clearly unrehearsed.
- **The Ontario diploma and Portsmouth decisions.** Evidence-based and honest. You owned that Portsmouth wasn't top 30 and explained why it was still the right choice.
- **The expert question (4/5).** You asked two clarifying questions, mapped the chain, matched it to the client's question, named Head-of titles and justified them. When pushed on fast-food chains, you defended your choice first and then adapted, which is exactly the right order.
- **The call opening and "who's the client?"** Both clean.

**What would sink you, in order of damage**
1. **"Total revenue of $290,000 at a margin of 35%."** You said it in your first minute and it fell apart after two questions. Kai started on the private equity side, so he'll read numbers the same way. Say "over $290,000 worth of vehicles delivered" and nothing else. Leave the 35% out unless you know exactly what it's a percentage of.
2. **Raising the PhD yourself.** Nobody asked; it came out in your Portsmouth answer. Say "I wanted my degree and a master's done early" and stop there. If Kai asks directly about further study, give the true version in one sentence: "Maybe one day, but my focus for the foreseeable future is building a career here."
3. **The rate collapsed on the mock call.** You opened with "Sorry", asked four questions at once, said "lower" with no figure, promised follow-up work at their rate, then gave up the close. **Decide your number now.** "For someone with your background, the client's budget is $500 for the hour, at a time that suits you. Shall we do Wednesday at 11 or Thursday at 3?" If they push back: "I hear you. I'll note your $800 for projects where it fits. For this one, $500 is what I have." Then go quiet and let them answer.
4. **Your answers sounded memorised.** The deal walkthrough came out as bullet points, and the Arabic introduction and your weakness were word for word from the script. Keep the points but say them like you're talking to someone. The accounting-lessons answer is the tone to aim for.
5. **The small inconsistencies all add up to "can I trust what he says?"**
   - "I'd need to confirm" your BCG stage. Know it and say it in two words.
   - Facelifters in Lagos: 15 this time, 20 last time. Pick one.
   - Tesco: give one line, "20 to 30 vacancies a day across about five stores", and stop.
   - Caplimo hours: you said "closest to zero". Only say that if it's literally true. Otherwise say "a few hours a month advising".

**Kai changes the emphasis**
- He'll care most about drive, ownership and your use of AI. Lead with the 60-firm outreach story, Caplimo end to end, and your AI answer: AI handles the volume, and you keep the judgement.
- He built the Middle East and Africa business from Dubai, so the Africa angle (Nigeria, Hausa, Arabic) is your best hook. Ask him how the team is growing its Africa coverage.
- He ran the consulting side for three years, so never knock consulting.
- He came up from Associate on the PE side, so expect him to ask how deals make money. Have the Camry walkthrough ready, in your own words.
- The Arabic follow-up asked for a story and you gave a general description. Have the Christmas car ready as three sentences in Arabic: who, what went wrong, how you decided.
- Don't mention bowling, and don't quote the careers video to him. The "Kai" in that video is a London Associate, not him.

**What time is the interview now?** Tell me and I'll plan the time you have left. If there's time, I'd run three quick drills: your opening without the revenue line, the rate negotiation with a real number, and the Christmas car in Arabic. I'll also add the new facts from the mock to the answer files.

## Turn 148: User

The interview is on friday, I also made a few particularly questions we could ask as the ones we have could seem generic and or boring. To be fully prepared what should I go over(resources, ours or external), what are the improvements that should be made and what is your general feedback from the mock.

I wrote 2 questions earlier. The first that came to my mind to ask Kai is that since Alpha Sites is an AI forward company, and it seems as though Dubai is representative of the willingness and proactiveness to adopt AI, how does he see the integration of agentic AI into the current workflow of clients, service associates, particularly since tools like Alpha GPT (research how it works in depth) have already been implemented. Is it just a matter of time before a more agentic workflow takes over, since Part of what gives AlphaSet its competitive edge is speed. Then will agentic processes speed up what associates can do. By making a lot of the processes agentic while allowing them to remain at the helm and truly manage client and expert relationships.

Secondly, is how important are the soft skills such as being able to articulate oneself confidently in an office and working environment, thinking quickly, to be able to handle both clients and experts despite a possible lower understanding of technical details. Would they say that being able to hold your own holds just as much weight in client calls and or expert interactions as much as technical skills or knowledge do?

Weaker question to ask: Also how does the closeness between Associates and managers in Dubai actually play out day to day. Aramide told me that she has found her (superiors) to be within the same generation and only a few years older(We can ask if the relative closeness in age does not allow for a more growing opportunity for those in the care or under managers due to them also not being that far into their career to have a mountain of experience to install into associates. (Obviously improve the question)
For interesting things about me that we could include: Im into sports, gym and quite driven. And so I have challenged myself to develop myself competitively in 12 sports in 12 Months. Starting with the Essential because I can’t swim: Swimming(First class is after this meeting), then next month moving onto some that I am alright at but amateur: Tennis, Padel, MMA, Powerlifting, Golf,Football, Bowling, Long distance Running, Cycling, Go-Karting,

## Turn 149: Claude

[Tool work: web searches and a fetch of https://www.alphasights.com/platform/ on AlphaGPT and AlphaSights AI; created 06_updates/2026-12-17_post_mock_updates.md (also written to the project as claude/Post_Mock_Updates_17Dec.md); updated PROGRESS.md ("Last updated Thu 17 Dec 2026. Interview moved to FRIDAY 18 Dec with Kai Schewe (confirmed). READ 06_updates/2026-12-17_post_mock_updates.md FIRST: it overrides v3 where they conflict."); committed "Post-mock updates: fixed intro, rate script, PhD rule, Arabic story, AlphaGPT research, improved Kai questions, 12-sports line" and pushed.]

[Created file: 06_updates/2026-12-17_post_mock_updates.md. Key content, abridged (full text in that file):

1. Fixed wording. Standard intro (~45 s, replaces A1): "I'm finishing an MSc in FinTech at Warwick, after a First in Economics, Finance and Banking at Portsmouth. Alongside my studies I co-founded Caplimo, a vehicle import business in Nigeria: 28 projects, over $290,000 worth of vehicles, from US auctions through to customs in Nigeria. I did an industry project for Goldman Sachs Asset Management's real estate team, graded Distinction, and until this month I was at Tesco's recruitment hub, handling 20 to 30 vacancies a day. The thread through all of it: I find the right source quickly for someone who has to make a decision, and I own the result." Never: "revenue", "35% margin", "Warwick Business School is top 5", extra Tesco figures (25-30 stores a week, 80 vacancies). If asked about margin: "I'd rather not quote a margin from memory. The figure I can stand behind is over $290,000 of vehicles delivered across 28 projects."
Rate on the mock call (replaces L4 step 5): "What rate do you usually work at?" -> (they say $800) -> "For someone with your background, the client's budget on this project is $500 for the hour, at a time that suits you. That's the budget across every expert on the project. Does Wednesday at 11 or Thursday at 3 work better?" If they push: "I hear you. I'll note your $800 for projects where it fits. For this one, $500 is what I have." Then stop talking. Never: start with "sorry", more than one question per turn, "lower" without a number, promise follow-up work at their rate, "if that doesn't work, I understand".
PhD: never volunteer; in B5 say "I wanted my degree and a master's done early" and stop. If Kai asks directly: "Maybe one day, in my thirties, but my focus for the foreseeable future is building a career here."
BCG: say the actual stage in two words [open question: which stage]; never "I'd need to confirm". Caplimo time now: only what is literally true ("close to zero" only if it is; otherwise "a few hours a month advising").
Arabic story (Christmas car, mock asked for a specific situation and got a general description): "أصعب موقف كان قبل عيد الميلاد: سائق شاحنة ألغينا التعاقد معه سجّل سيارة أحد عملائنا باسمه لدى شركتي الشحن، فمنع شحنها. حاولنا لمدة أسبوعين إثبات الملكية، واستعنّا بوكيل شحن محترف في أمريكا. كنت أريد اللجوء إلى القضاء، لكن شريكيّ قالا إن ذلك سيورّط العميل ويؤخّر سيارته شهراً، فاتفقنا جميعاً على دفع أربعمئة دولار، ولحقت السيارة بآخر سفينة قبل العطلة. تعلّمت أن أتحقق من الشركاء قبل الاعتماد عليهم، وأن تكون مصلحة العميل هي المعيار."

2. New facts from the mock (now part of the answer key): Regent about #2 among Cambridge international schools in Nigeria; caught up at Regent via extra accounting lessons after school with the year's top performer after ~90% dropped accounting, only male non-boarder staying back (strongest unscripted detail); moved schools by father's decision, prompted by Bashir and his sister, two older siblings went to Premier from nursery to graduation; Regent subjects economics, business, accounting and finance, computer science, geography, literature; Portsmouth ranked ~35-40, Manchester (top 10) wanted a foundation or gap year; father's car was a proof of concept, earned nothing; facelifters at the start: pick ONE figure (said both 15 and 20 in Lagos) [open question]; among the first ~5 million ChatGPT users (Dec 2022); Tesco past tense, role ended; OSSD route competitive; line "an inch deep, a mile wide" (from an AlphaSights video), fine to use once.

3. AlphaGPT / AlphaSights AI research (alphasights.com/platform, 17 Dec): AlphaGPT searches AlphaSights' research library plus the client firm's own past expert transcripts; at launch pulls the "pre-diligence view: key players, open questions and where opinion splits"; in delivery synthesises "a structured view". AI Researcher / AI Interviewer can run expert conversations and return answers in writing, audio/video or structured interactive survey output. AI-guided surveys built "in minutes" (plan: gather context, draft outline, write questions, implement logic, test end to end). Note taking (live summaries), MCP connector (pushes transcripts/insights into the client's tools incl. frontier models), Market Maps, Private Library, AlphaNow. Human side: "a dedicated client service team who custom-source experts"; "Not names pulled from a database, but the right people, chosen for you"; "A genuine white-glove service, not a self-serve directory"; transcripts "Transcribed by our specialist team for accuracy". Speed claims: launch "only takes a couple of minutes"; transcripts "within minutes of the call"; SOC 2 certified. The page never uses the word "agent". Competitor: AlphaSense (owner of Tegus) launched SuperAnalyst, an "always-on AI agent", plus AI-led expert calls; claims 250,000+ transcripts; its comparison page calls AlphaGPT "limited" (competitor claim, treat carefully). Use with Kai: "AI takes the volume (pre-diligence view, transcripts, summaries, even standard interviews), so the Associate's value moves to judgement: finding and vetting the exact right human for the niche question, and managing the relationship." and "Agentic tools could make each Associate faster across more projects, but speed only matters if the match is right."

4. Questions for Kai (ask 2, keep 1 spare): (1) AI: "Your platform already gives clients a pre-diligence view through AlphaGPT, and an AI Interviewer can run some conversations. As more of the workflow becomes agentic, where do you see the Associate adding the most value in two or three years, and what should someone joining now get great at first?" (optional opener "I've heard the Dubai office has been quick to adopt AI..."; don't say who told you). (2) Africa: "How is the Dubai team growing its Africa coverage, and where could someone with Nigerian, Hausa and Arabic skills add most?" (3) Credibility on calls: "When an Associate is on the phone with a senior expert in an industry they only started researching that morning, how much of winning that call is confidence and credibility rather than technical depth? You started as an Associate on PE projects. What separated the people who handled those calls well early on?" (4) Spare, coaching: "Aramide mentioned the managers are often only a few years ahead of their Associates. What's the advantage of that, and how does the team make sure Associates also get the deeper coaching that comes with more senior experience?" (leave Aramide's name out if preferred: "I've heard the managers are often only a few years ahead..."). Retired: "What should I master in my first three months?" and "What makes an Associate succeed?".

5. 12 sports in 12 months: "Outside work I'm into sport and the gym, and I've set myself a challenge: twelve sports in twelve months, aiming to reach a competitive standard in each. I started with the one I couldn't do at all, swimming. My first lesson was this week. Next month it's tennis, then padel, powerlifting, golf, football, bowling, long-distance running, cycling and so on. It's the same thing I like about this job: a new area every month, and a clear target to hit." Keep honest ("aiming for a competitive standard"); don't list all 12; replaces the G2 sport line; keep CCTV project and community event as other two "interesting" points.]

I've put everything into one file to read before Friday: **Post_Mock_Updates_17Dec.md**, in the Alphasights project and in your GitHub repo. Where it conflicts with the earlier answer files, it wins.

## My feedback on the mock
The substance is good enough to pass; three mistakes you made yourself are what would cost you.
- **Strongest:**
  - Your school story once pushed: the after-school accounting lessons as the only male day student staying back. Specific, true, unrehearsed.
  - Your diploma and university choices, explained with evidence.
  - The expert question: you clarified, mapped the chain, named the right job titles, then held your ground before adapting.
- **What cost you:**
  - Saying "$290k revenue at a 35% margin" in your first minute, then not being able to defend it.
  - Bringing up the PhD when nobody asked.
  - The rate on the mock call: you said "sorry", asked four questions in a row, never gave a number, then gave up the close.
- **Underneath all three:** answers ran too long, and some came out word for word from the script (the deal walkthrough, the Arabic introduction, the weakness).

## What to improve (exact wording is in the file)
1. **New 45-second introduction.** Say "worth of vehicles delivered", no margin, and one Tesco line in the past tense.
2. **The rate, with a real number:** "$500 for the hour… Wednesday at 11 or Thursday at 3?" If they push back: "I'll note your $800 for projects where it fits. For this one, $500 is what I have." Then stop talking.
3. **The PhD:** never bring it up. If Kai asks, one line: "Maybe one day, but my focus is building a career here."
4. **Small things, each one decided in advance:**
   - your BCG stage, in two words
   - one figure for how many people were doing facelifts in Lagos
   - Caplimo hours: say only what's literally true
5. **An Arabic story ready** (the Christmas car, five sentences). The mock asked for a specific situation and you gave a general description.
6. **Cut the script.** Say each answer three different ways out loud until the points stick but the wording doesn't.

## What to go over, in order
**Our material:**
1. The post-mock update file (20 min).
2. The personal answers file (A–D) and the stories file (E–F). For Kai, focus on drive, Caplimo, the Christmas car and your AI answer.
3. The company file (K), especially how AlphaSights makes money, BREAD, surveys versus calls, AI, the Saudi slowdown and where the industry is heading.
4. One expert drill and one mock call from the method file (L), out loud.
5. Arabic: your introduction, plus the new Christmas story.

**Outside sources:**
- AlphaSights' platform page (alphasights.com/platform), read once for the AI wording.
- Kai's LinkedIn profile, looked at once and never quoted.
- The Associate Interview Guide pages on the day-to-day and the career path.

**On AlphaGPT** (I researched it as you asked):
- At the start of a project, AlphaGPT searches AlphaSights' research library alongside the transcripts from the client firm's own past calls, and pulls out the pre-diligence view: key players, open questions and where opinion splits.
- Their platform also has an AI Interviewer, which asks experts your questions and returns answers in writing, as audio or video recordings, or as structured, interactive survey output.
- Their human pitch is "a dedicated client service team who custom-source experts" and "Not names pulled from a database, but the right people, chosen for you", and "A genuine white-glove service, not a self-serve directory".
- The platform page never uses the word "agent", while AlphaSense, the rival that owns Tegus, has launched SuperAnalyst, which runs workflows across its whole platform, completing multi-step research projects and monitoring markets.

So your "agentic" question is timely. Ask it as curiosity, not as a prediction that agents will take over.

## Your questions, improved (ask two, keep one spare)
1. **AI** (yours, tightened): "Your platform already gives clients a pre-diligence view through AlphaGPT, and an AI Interviewer can run some conversations. As more of the workflow becomes agentic, where do you see the Associate adding the most value in two or three years, and what should someone joining now get great at first?"
2. **Credibility on calls** (yours, reframed so it doesn't hint at a weakness): "When an Associate is on the phone with a senior expert in an industry they only started researching that morning, how much of winning that call is confidence and credibility rather than technical depth? You started as an Associate on PE projects. What separated the people who handled those calls well early on?"
3. **Spare, on Africa:** "How is the Dubai team growing its Africa coverage?" Kai built that business, so it's your strongest hook.

Your age-gap question is in the file, reworded as "what's the advantage of managers being close in age, and how do Associates still get deeper coaching?". As you wrote it, it could sound like a criticism of young managers.

## The 12-sports challenge: use it
It's a great "tell me something not on your CV" answer. It shows drive, and starting with swimming because you couldn't swim shows humility. Keep it honest: say "aiming for a competitive standard in each", and give three or four examples rather than all twelve. The wording is in the file.

Two things I need from you:
- What time on Friday is the interview?
- Your BCG stage and the Lagos figure, so I can lock them into the file.

Good luck with the swimming lesson.

## Turn 150: User

How long should I take to go over 2-4(individually and in total) and what would be the most effective study method to hammer them into my long term memory

## Turn 151: Claude

Plan on about **2.5 hours for the first pass**, then two short reviews (tonight and tomorrow morning). That's about **3.5 hours in total**. Don't try to cover everything in those files. Cover the cards Kai is most likely to ask about.

| Item | What to cover | First pass | Review tonight | Review in the morning |
|---|---|---|---|---|
| **2. Your story and stories** | A–D: the intro, the "ignore the CV" intro, school, the Ontario diploma, the UK/Portsmouth, Caplimo's start and first customer, Caplimo now, Tesco, why expert networks, why AlphaSights, why Dubai, five years, BCG. E–F: drive, results, adaptability, humility, empathy, the Christmas car (and the $400 ethics question), your AI answer, both weaknesses with their "why?", why hire / why not, strengths, the hardest part of the job. **About 26 cards.** | **85–90 min** | 15 min | 10 min |
| **3. Company and role** | K2 how they make money, K6 BREAD, K7 what an Associate does, K9 the three misconceptions, K11 products plus surveys vs calls, K12 AI (with the new AlphaGPT notes), K14 the Saudi news, K15 the Dubai office, K18 where the industry is heading. **9 cards.** | **35–40 min** | 10 min | 5 min |
| **4. Method** | One 5-minute expert question, timed and out loud, then checked against L1. One mock call where you practise only the rate line, recorded on your phone. Then redo whichever part was weak. | **25–30 min** | 5 min (the rate line only) | 5 min (the rate line and the Arabic story) |
| **Total** | | **≈ 2.5 hours** | **≈ 30 min** | **≈ 20 min** |

## How to make it stick
1. **Test yourself; don't reread.** For each card, read only the question, cover the answer and say yours out loud. Then check it against the file and mark it ✓, ~ or ✗. Retrieving an answer strengthens memory far more than rereading it. Rereading only feels like learning.
2. **Speak it, and time it.** It's a spoken interview, so practise spoken: aim for 60–90 seconds, answer first. If an answer runs long, cut it and say it again straight away.
3. **Learn three anchors, not a script.** Reduce each answer to a headline, a number and a link to the role. For example, the Christmas car becomes "client's car blocked → co-founders' call, paid $400 → vet partners, client first". Writing all your anchors on **one page** is itself a strong memory exercise. That page is what you look over tomorrow morning.
4. **Say each answer three different ways.** It makes recall stronger and fixes the "sounds memorised" problem from the mock.
5. **Shuffle the order.** Kai won't ask in file order, so mix A–F and K cards together once you've been through them once.
6. **Record 3–4 answers and play them back at 1.5× speed.** Use the intro, the Christmas car, your AI answer and the rate line. You'll hear filler words and long setups at once.
7. **Space it out, and sleep on it.** Tonight, redo only the ~ and ✗ cards just before bed; sleep is when recall gets locked in. In the morning, go through the one-page anchors out loud, then the intro, the rate line and the Arabic story. Stop at least 30 minutes before the interview.

One honest caveat: true long-term memory needs spacing over several days. With one night, the three passes plus sleep are the best you can do, and they're enough for fluent recall tomorrow.

I can turn the ~45 key cards into a short Quizlet set (question on the front, your three anchors on the back) so you can do this in Learn mode tonight. What time is the interview tomorrow? That decides when your morning review should start.

## Turn 152: User

it's at 9am, go ahead and make the quizlet set

## Turn 153: Claude

[Tool work: loaded the Quizlet tools; generated a Quizlet set (request 328f37fa-c836-4aa2-b474-4e56de85023f), waited for completion.]
[Created Quizlet set: "AlphaSights Final with Kai (Fri 9am) – Questions & Anchor Points (Bashir)", 55 cards (term = interview question, definition = anchor points), https://quizlet.com/gb/1249119731/alphasights-final-with-kai-fri-9am-questions-anchor-points-bashir-flash-cards/?source=claude_app . Full card text is in the generation request in this chat; it condenses the answers in 06_updates/2026-12-17_post_mock_updates.md and the v3 files. Card groups: personal (tell me about yourself, "ignore the CV", school/Regent, changes since school, OSSD, UK/Portsmouth, EFB, Warwick/FinTech, Caplimo deal economics, Caplimo now, Tesco, GS project, why expert networks, why AlphaSights, why Dubai, five years, other processes/BCG, PhD rule, Arabic level); values stories (drive, results, adaptability, humility, empathy, the Christmas car, "wasn't $400 a ransom?"); AI answer; weaknesses 1 and 2; why hire / why not; strengths; hardest part; 12 sports; company and role (how AlphaSights makes money, BREAD, what an Associate does, three misconceptions, products and survey vs call, AlphaGPT and AI, industry and competitors, Saudi slowdown, industry in five years, Dubai office, key facts); method (expert question 6 steps, 5 screening criteria, mock call flow, $800 rate card, mock call objections, reflection on case round); Kai profile; my questions for Kai; never-say list; Christmas car in Arabic anchors.]

Your Quizlet set is ready, with all 55 cards: **[AlphaSights Final with Kai: Questions & Anchor Points](https://quizlet.com/gb/1249119731/alphasights-final-with-kai-fri-9am-questions-anchor-points-bashir-flash-cards/?source=claude_app)**. Each card has the question on the front and your anchor points on the back. It already includes the fixes from the mock: the new intro, the $500 rate line, the PhD rule, your improved questions for Kai, the 12-sports answer and the Christmas car in Arabic.

**How to use it:** answer each card **out loud before you flip it**, keeping to 60–90 seconds. Then check the back and star anything you missed or fumbled. Don't type the answers; this is a spoken interview, so practise speaking.

**Your timetable to 9am:**

| When | What |
|---|---|
| After swimming, about 2.5 hours | First pass through all 55, plus one timed expert question and the rate line recorded on your phone |
| Before bed (about 30 min) | **Starred cards only.** Then sleep, which is when it gets locked in |
| Friday 7:30–7:50 | Your one page of anchors, then the intro, the rate line and the Arabic story out loud |
| 8:20 | Stop studying. Eat, water, get your setup ready |
| 8:40 | Test the camera, light and Meet link |
| 8:57 | Join |

Check that the invite says 9am UK time (that's 1pm in Dubai), so nothing catches you out. Enjoy the swimming lesson. It'll give you a nice fresh detail for the "12 sports" answer tomorrow.

## Turn 154: User

There are a few things I noticed, the quizlet cars are not as detailed as the first set. I understand that you said we should use anchor points however that should be for me to write down while practicing no? I need them to have as much information as possible. Also the swim lesson is tomorrow not today. I was simply telling you, Also the answes to questions for humility, adaptability and drive are not representative of me truly, you know that(you know a lot about me and who I am) the other two are good. Let's think of better ones. Include CCTV project for how I use Ai also some answers to questions such as driven seem out of place(Stating the 20 revisions before an approval. Yes it's a good story that should probably be included somewhere but referencing a 5 year old story might come off, weird?).

## Turn 155: Claude

[Tool work: read memory files (home-cameras, autodata, hobbies); generated two new Quizlet sets with FULL spoken answers (plus follow-ups and watch-outs); appended section 6 "Changes Bashir asked for (17 Dec, 16:47)" to 06_updates/2026-12-17_post_mock_updates.md; committed "Bashir's 17 Dec changes: new drive/adaptability/humility stories, AI story with CCTV, strengths, swim timing; full-answer Quizlet sets" and pushed.]
[Created Quizlet set: "AlphaSights Final with Kai – My Story, Values & Tough Questions (FULL answers, Bashir)", 40 cards, https://quizlet.com/gb/1249138383/alphasights-final-with-kai-my-story-values-tough-questions-full-answers-bashir-flash-cards/?source=claude_app . Full text in the generation request in this chat. Cards: tell me about yourself; ignore the CV; what pushed you towards business; secondary school; changes since school; OSSD; UK/Portsmouth; EFB; Warwick/FinTech; how Caplimo started; how a deal makes money; Caplimo today; Layer3NG; Uninn Infinity; GS project; Tesco; why expert networks; why AlphaSights; why Dubai; Arabic; five years; other processes; PhD; five values (drive, results-orientation, adaptability, humility, empathy); Christmas car; the $400 "ransom" question; AI use; weaknesses 1 and 2; why hire / not hire; three strengths; hardest part/rejection; something not on CV; prioritising; team conflict.]
[Created Quizlet set: "AlphaSights Final with Kai – Company, Role, Method & Kai (FULL answers, Bashir)", 26 cards, https://quizlet.com/gb/1249138585/alphasights-final-with-kai-company-role-method-kai-full-answers-bashir-flash-cards/?source=claude_app . Full text in the generation request in this chat. Cards: what AlphaSights does; how it makes money and Associate metrics; clients and how each uses experts; what is private equity; conflict of interest and compliance; BREAD; what an Associate does; typical day; three misconceptions; career path; products beyond calls and survey vs calls; AlphaGPT and AI; industry and competitors; news/region; industry in five years; Dubai office; first three months/expert relationships; expert question 6 steps; practice Saudi frozen-food distributor answer; mock call full flow; mock call $800 rate; objections; case-round reflection; Kai Schewe profile; my questions for Kai; never-say/consistency rules; Christmas car in Arabic.]
[Section 6 appended to the post-mock updates file (summary): detail level now FULL spoken answers (Bashir writes his own anchors when practising); swimming first lesson is Friday after the interview, so on the day say "my first lesson is this week"; NEW Drive story (a First while running Caplimo remotely across three countries: overnight US auctions, shipping/customs coordinated with co-founders, USD/EUR/NGN, countdown tracker in his own tool; now MSc alongside full-time Tesco, 20-30 vacancies a day; backups 60-firm outreach, 12 sports); NEW Adaptability story (moving to UK at 17 he couldn't do hands-on facelifts in Abuja, reinvented Caplimo as remote import brokerage sourcing from US auctions and German dealers while co-founders ran logistics and customs; learned auction rules, ST-8B paperwork, 51.47% CIF duty across three time zones; backup press-release flip); NEW Humility story (GS feedback: investors care about traceability not precision, rebuilt evaluation with 18 comparisons graded A/B/C, Distinction and referral; backups asking Daniel for feedback, learning to swim as an adult); NEW AI answer with three examples (pricing tool built with AI coding tools and confirmed-sale rule; AI summaries in case study with every profile verified; home cameras in Abuja: own software on the existing recorder to recognise household members and alert on unfamiliar people, run from the UK with the installer as hands on site, framed as a personal project in progress); Strengths: "Driven" uses recent proof; the 20-revisions story stays only in origin answers ("ignore the CV", "how Caplimo started"). Still to confirm: literal truth of new Drive/Adaptability details; one Lagos facelifter figure (15 or 20); BCG stage; Caplimo hours.]

I've rebuilt the Quizlet sets with full spoken answers. Each card now has the complete answer you'd say, plus the likely follow-ups and things to avoid. You can write your own anchor points from them as you practise.

1. **[My Story, Values & Tough Questions](https://quizlet.com/gb/1249138383/alphasights-final-with-kai-my-story-values-tough-questions-full-answers-bashir-flash-cards/?source=claude_app)**, 40 cards
2. **[Company, Role, Method & Kai](https://quizlet.com/gb/1249138585/alphasights-final-with-kai-company-role-method-kai-full-answers-bashir-flash-cards/?source=claude_app)**, 26 cards

**What changed, based on your notes:**
- **Drive:** a First while running Caplimo remotely across three countries. That meant overnight US auctions, shipping and customs coordinated with Ahmed and Fahad, and payments in dollars, euros and naira. Then your MSc alongside full-time Tesco work. Backups are the 60-firm outreach and your 12 sports in 12 months.
- **Adaptability:** when you moved to the UK at 17 you couldn't do hands-on facelifts in Abuja any more. So you turned Caplimo into a remote import brokerage, learning US auctions, export paperwork and the 51.47% duty across three time zones.
- **Humility:** the Goldman Sachs feedback. Senior stakeholders told you that you were measuring the wrong thing, so you rebuilt the whole evaluation and got a Distinction and a referral. Backups are asking Daniel for feedback and learning to swim as an adult.
- **AI:** now three examples: the pricing tool you build with AI coding tools, the AI summaries in your case study, and your home cameras project in Abuja. That's your own software on the existing system, recognising family members and alerting on unfamiliar faces, run from the UK with the installer as your hands on site. I've framed it as a personal project in progress, not a business.
- **Strengths:** "driven" now uses recent proof. The 20-revisions story stays only where it belongs, in "Who are you?" and "How did Caplimo start?", as your origin story.
- **Swimming:** the card now says "my first lesson is this week", which is true when you say it tomorrow.

The earlier 55-card anchors set still works for a two-minute look before you join, but these two sets are what to study.

Before you use the new drive and adaptability stories, check each detail is literally true. In particular:
- Did Ahmed and Fahad handle logistics and customs from when you moved?
- Were you sourcing from German dealers back then?

Fill in one Lagos figure (15 or 20) and your BCG stage, then say them the same way every time. Everything is saved in the repo too.

