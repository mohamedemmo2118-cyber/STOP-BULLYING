# STOP BULLYING — Outcome Checklist

## Player-facing Arabic RTL game and onboarding
- [ ] The site is Arabic, Egyptian-friendly, mobile-first and responsive, with `lang="ar"`, `dir="rtl"`, Cairo or Tajawal typography, and accessible keyboard navigation, Arabic ARIA labels, sufficient contrast and large tap targets.
- [ ] The start screen has a prominent game/controller mark and neon “STOP BULLYING” title; intro text is exactly: “مهمتك: تعدّي 10 مراحل من مواقف حقيقية. كل قرار صح بيجيبلك XP، وكل غلطة بتخسّرك قلب ❤️. تقدر تنقذ الموقف؟”
- [ ] A player selects one of 6–8 emoji/illustrated avatars and a nickname, using an Arabic adjective+noun generator and/or typed nickname with a blocked-word filter; no real names are requested.
- [ ] The start action is labeled “▶ ابدأ المهمة”.

## Game rules, question delivery and progression
- [ ] Each game has 10 levels with one question per level and exactly 3 options per question, exactly one of which is correct.
- [ ] If more than 10 questions are active, a game selects 10 randomly with category balance; question and option order are shuffled on every game.
- [ ] A game begins with 3 lives. A correct answer gives +10 XP; a wrong answer loses one life.
- [ ] The HUD shows lives, “⚡ N XP”, “LVL x/10”, and a glowing gradient progress bar.
- [ ] After answering, options lock; the correct option is green, a selected incorrect option is red; the explanation card begins “✅ برافو! ...” or “❌ مش دقيق. ...”; the continuation button says “التالي” except the final level, which says “شوف النتيجة”.
- [ ] A game ends at zero lives or after level 10.
- [ ] Three consecutive correct answers show a visual “🔥 كومبو” effect; combo gives no extra points unless an admin setting enables it.
- [ ] Each power-up is usable once per game: 💡 تلميح shows a hint; ✂️ 50/50 removes one wrong option; ❤️ قلب إضافي is available only below max lives. Admin settings can turn power-ups on/off.
- [ ] Between levels, a game-style map has 10 nodes; completed nodes glow, the current node pulses, and level 10 is a “BOSS” node. The final level uses a boss-style presentation with a health bar that drops on each correct answer.

## Results, badges and sharing
- [ ] End title is selected by result: XP >= 80: “LEVEL CLEARED! إنت بطل ضد التنمر”; lives remain but XP < 80: “أداء كويس، وتقدر تعمل أحسن”; lives = 0: “GAME OVER… جرب تاني!”. Medal is 🏆 / 🥈 / 💪 respectively.
- [ ] The result shows “⚡ score / 100 XP”.
- [ ] Badges are awarded by exact rules and shown as glowing pills and stored in the database: 🛡️ المدافع (>=5 correct); 📢 المبلّغ الشجاع (>=8 correct); ❤️ ثلاث قلوب سليمة (finished with 3 lives); 🏆 بدون أخطاء (10/10); 🌱 بداية البطل (if none of the above).
- [ ] Support text is exactly: “لو إنت أو حد تعرفه بيتعرض للتنمر، احكي لشخص كبير بتثق فيه زي أهلك أو مدرسك. مش لوحدك.” A “محتاج مساعدة؟” button opens the admin-managed helplines page.
- [ ] Result actions include “العب تاني”, “📋 انسخ نتيجتي” (copies “خلصت لعبة Stop Bullying بـ {score} XP 🎮 تقدر تكسر رقمي؟ {site link}”), and “🏅 المتصدرين”.
- [ ] A styled shareable result card includes nickname, avatar, XP, badges and site name; it downloads as PNG and uses Web Share API where available.

## Public pages and safety information
- [ ] `/leaderboard` shows top 10 all-time with tabs “اليوم / الأسبوع / كل الأوقات”, avatar, nickname, XP, badge count, and highlights the current player's rank.
- [ ] `/help` lists admin-managed active helplines/trusted resources by country, defaults to an Egypt placeholder to be filled later, and says talking to a trusted adult is the first step.
- [ ] A short Arabic privacy page explains that no personal data is collected.
- [ ] No chat, comments, or free-text player content exists except the nickname field. No ads or third-party trackers are added.

## Persistence, correctness and security
- [ ] The database represents: questions (text, JSON options, correct index 0–2, explanation, optional hint, category, difficulty, active flag, creator/timestamps); players (unique nickname/avatar); game sessions (player, start/finish, XP, correct count, lives, badges, completion, power-ups used); session answers (session/question, chosen index, correctness, timestamp); blocked words (word/language); helplines (country/name/phone/website/description/active/order); site settings (key/value); admin profiles (user/role); and audit log (user/action/entity/id/diff/time).
- [ ] NEVER send `correct_index` to the browser before that player answers. Validate answers server-side and return correctness plus explanation only after submission. Compute XP, lives and badges on the server, not the client.
- [ ] Public reads expose only active questions without correctness data, safe leaderboard data, active helplines and public settings; score/session writes go through validated server endpoints with rate limiting/basic anti-cheat rejecting impossible scores, duplicate submissions and finished sessions.
- [ ] Admin data and endpoints are restricted to authenticated users with an `admin` or `editor` role; authorization is checked server-side. The `admin` role can do everything; `editor` can manage questions only and cannot manage settings, users or blocked words.
- [ ] Nickname filtering checks the database-maintained blocked-word list in Arabic and English and normalizes Arabic diacritics and letter variants.
- [ ] Add rate limiting and bot protection (e.g. Turnstile/hCaptcha) on score submission and admin login, or explicitly document a platform/credential blocker where a CAPTCHA integration cannot be supported.
- [ ] Collect no player real names, email addresses, phone numbers, school names or precise location; identify players only by nickname/avatar and anonymous session/device ID.
- [ ] Development has no fake admin identity or login bypass; admin UI follows the actual supported authentication flow.

## Visual system, motion and accessibility
- [ ] Dark neon gaming style defaults to background `#0a0b14` with purple radial glow `#2a1066`, cards `#12142a`, text `#e8ecff`, muted `#9aa3d0`, cyan `#00f0ff`, pink `#ff2bd6`, success `#39ff88`, danger `#ff3d71`, borders `#2a2f66`.
- [ ] Cards have 14px radius, cyan glow border and subtle inner pink glow. Buttons use cyan-to-pink gradient, dark bold text and glow; option buttons glow on hover. Headings have neon text shadow; progress uses a glowing cyan-to-pink gradient.
- [ ] Correct answers and level clear have glow/confetti feedback; wrong answers have screen shake; screen transitions are smooth and the map's current node pulses.
- [ ] Optional correct/wrong/level-clear/game-over sounds default muted and have a visible mute toggle. All motion respects `prefers-reduced-motion`.
- [ ] Light/dark system preference is supported gracefully; neon dark remains the default and primary design.

## Admin dashboard and content operations
- [ ] `/admin` has a real login/session flow, rejects wrong-role access, includes a session timeout and logout; admin UI is Arabic RTL, readable and consistent with the neon theme.
- [ ] Dashboard cards show total games, games today, completion rate, average XP, total players and active questions. Charts show games per day for the last 30 days, XP distribution and category performance.
- [ ] Dashboard includes top 10 most-missed questions by wrong-answer rate with edit shortcut, and top 10 easiest questions by correct rate.
- [ ] Questions table supports search, category/difficulty/active filters, sorting, pagination and bulk activate/deactivate/delete/category-change actions.
- [ ] Question add/edit form requires question text, exactly 3 options, radio selection of the correct option, explanation, optional hint, category, difficulty and active toggle; validates all required fields, distinct options and maximum lengths; previews the question as in game.
- [ ] Question deletion requires confirmation; soft delete/deactivate is recommended. Questions can be duplicated.
- [ ] Questions import from CSV/JSON with downloadable template and rejected-row validation report; all questions export to CSV/JSON.
- [ ] Question edit view shows times shown and percent correct.
- [ ] Players list/search shows best scores; moderation supports hiding/deleting a score, renaming/removing an inappropriate nickname, banning a nickname, and resetting leaderboard (with strong confirmation, optionally by period).
- [ ] Blocked-word manager can add/remove/bulk-import Arabic and English terms and applies normalization during nickname checks.
- [ ] Helplines manager can add/edit/delete/reorder by country, set name/phone/website/description, and activate/deactivate; changes appear immediately on `/help`.
- [ ] Admin-only settings edit site title, lives count (default 3), XP per correct (default 10), questions per game (default 10), enable/disable power-ups and combo, default muted sounds, intro text and support message; changes apply without redeploy.
- [ ] Admin-only user/role tools invite/add by email, assign admin/editor, disable users, and always retain at least one admin, subject to supported auth capabilities.
- [ ] Audit log is read-only, filterable by user and action, and records question edits/deletions, settings changes and score moderation with diffs.

## Seed questions and content
- [ ] Seed all 10 supplied Arabic questions exactly as provided, preserving their specified category, three options, correct option and explanation: classroom appearance mockery (bystander); embarrassing WhatsApp image (cyber); being bullied at school (verbal); bullying is only physical (myths); hurtful “joking” (verbal); witnessing bullying while afraid (bystander); bully is always strong/confident (myths); new student alone (social_exclusion); fake abusive account (cyber); repeated behavior after apology (verbal).
- [ ] Each seeded question has a short auto-written hint that does not reveal its answer and can be edited by admin.

## Managed stack, documentation and delivery
- [ ] Use Manus-managed React/Express/tRPC/Drizzle and MySQL-compatible database instead of Next.js/Supabase/PostgreSQL; document this adjustment. Use Manus OAuth for admins rather than Supabase email/password; bootstrap the owner as first admin and document assigning eligible OAuth users admin/editor roles.
- [ ] Store initial site settings, the 10 seed questions, and one sample Egypt helpline placeholder in committed migrations/seed data; migrations are deterministic and seed logic does not overwrite later admin edits on restart.
- [ ] `README.md` is English and covers setup, environment variables, migrations/seeds, deployment, admin onboarding, and adding questions.
- [ ] `public/manus-routes.json` lists every app page route from source and is kept synchronized; dev runtime is declared through the platform configuration.
- [ ] Type diagnostics, available project checks and build succeed; application HTTP readiness and route-manifest response are verified. Validate on mobile-sized and desktop layouts through source/code/HTTP checks; never claim browser/device testing without evidence.
- [ ] Save the completed project as a checkpoint on the canonical repository; publish the final version and provide a URL only after publication is confirmed. Direct the owner to change site visibility to public from the publication result card if necessary.
- [ ] Provide a concise handoff distinguishing implemented behavior, stack substitutions, and any unsupported/deferred items. No private credentials are to be sent in chat.
