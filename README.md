# Daily News

Bản tin tiếng Việt hằng ngày về **AI ứng dụng trong phát triển phần mềm**. Nội dung tổng hợp từ Reddit, Hacker News, X, YouTube và web thông qua skill [last30days](https://github.com/mvanhorn/last30days-skill).

- 🌐 Trang: https://sontvwork.github.io/daily-news/

```
Grok Automation (05:30 VN) → repo sontvwork/daily-news-inbox: grok/DATE.json (tin X, prompt GROK_PROMPT.md)
Claude Code Routine (07:00 VN = cron 0 0 * * * UTC, cloud)
  → scripts/grok.py fetch: tải tin Grok, kiểm từng bài X qua fxtwitter → news/raw/DATE/grok.json (thiếu file thì bỏ qua)
  → domain (skill news-research, agent chính tự làm): scripts/research.sh = last30days --discover (3 leg, --days 1),
      chấm điểm mọi domain trong một lượt (scripts/judge.py) → news/raw/
  → follow-up tới hạn (followups/): sub-agent news-researcher (tối đa 2 cái song song), last30days topic mode (--days N)
  → Claude gộp ứng viên last30days + Grok, đọc sâu (scripts/deepread.py), viết news/YYYY-MM-DD.md (tiếng Việt; follow-up là các tin đầu) + 1–3 dòng tóm tắt
  → scripts/publish.sh: xoá bản tin quá 30 ngày + follow-up đã xử lý → feed.xml (library feed) + trang card (theme/) → guard → commit "news: DATE" → push main
      → GitHub Actions deploy news/ lên Pages → kiểm tra link live → Google Chat
  (lỗi ở bất kỳ bước nào → kênh cảnh báo riêng, báo bước bị fail)
GitHub Actions watchdog 08:30 VN: chưa có bản tin hôm nay → kênh cảnh báo
Reply vào session routine "ngày mai báo cáo về X" → skill news-followup → scripts/followup.sh
  → followups/<DUE>-<slug>.json, commit "followup: add DUE slug", push main
```

## Cấu trúc


| Đường dẫn                       | Vai trò                                                                                                            |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `.claude/skills/last30days/`        | Skill vendored, pin commit trong`.vendored-from`                                                                    |
| `config/news.env`                   | Cấu hình không bí mật: domain, lookback, số ngày lưu trữ (`RETENTION_DAYS`), URL Pages                       |
| `scripts/research.sh`               | Wrapper engine:`preflight`, `nominate`, `resume` (leg 2 + 3), `research`, `finalize`, `oneshot`, `topic` (follow-up), `status` |
| `scripts/judge.py`                  | Chấm điểm một lượt cho mọi domain: `digest` (nomination cần chấm), `split` (kiểm tra + ghi judgments cho leg 2), `candidates` (ứng viên sau leg 2) |
| `.claude/skills/news-research/`     | Quy trình research domain cho agent chính (leg 1 → chấm điểm → leg 2 + finalize)                                 |
| `.claude/agents/news-researcher.md` | Sub-agent research 1 follow-up (topic mode), trả báo cáo cho agent chính                                           |
| `.claude/skills/news-followup/`     | Skill ghi chỉ thị follow-up khi người dùng reply vào session routine                                               |
| `scripts/grok.py`                   | Tin X do Grok gom (repo inbox): `fetch` (kiểm bài X qua fxtwitter → `news/raw/DATE/grok.json`), `candidates` (ứng viên Grok cho bước viết bài) |
| `GROK_PROMPT.md` + `GROK_SETUP.md`  | Prompt dán vào Grok Automation + cấu hình, lịch sử chỉnh sửa                                                      |
| `scripts/followup.py` + `followup.sh` | Follow-up: luật (ngày, slug, tối đa 3/ngày) + `add`/`cancel`/`list`/`due`; `followup.sh` commit + push           |
| `followups/`                        | Chỉ thị đang chờ: `<DUE>-<slug>.json` (ngoài `news/` nên không deploy Pages)                                        |
| `scripts/news.py`                   | `validate`, `prune` (xoá bản tin quá hạn), `site` (feed.xml + render trang + kiểm tra link), `link`, `summary`, `verify-live` |
| `scripts/site_render.py` + `theme/` | Renderer riêng: template`index.html`, `brief.html`, `404.html`, `style.css` (card dashboard, light/dark)           |
| `scripts/guard.sh`                  | Hàng rào an toàn: chỉ cho phép thay đổi trong`news/` (+ commit `followup:` đúng 1 file), không xoá (trừ bản tin quá hạn, follow-up đã xử lý), không lộ secret |
| `scripts/publish.sh`                | Cách duy nhất để commit/push; mọi lỗi đều gửi kênh cảnh báo                                                  |
| `scripts/dev.sh`                    | Chạy lại ở local để test (`build`, `notify`): không commit/push, guard chỉ cảnh báo, Google Chat mặc định dry-run |
| `scripts/notify.sh`                 | Gửi webhook Google Chat: tin tóm tắt → team, lỗi → kênh cảnh báo                                                           |
| `news/`                             | Site root:`YYYY-MM-DD.md`, `raw/YYYY-MM-DD/`, `index.html`, `404.html`, `feed.xml`, `briefs/`, `assets/style.css` (bản copy từ `theme/`) |
| `ROUTINE_PROMPT.md`                 | Prompt dán vào routine                                                                                            |
| `ROUTINE_SETUP.md`                  | Cấu hình routine (tên, lịch, environment) — trỏ đến `ROUTINE_PROMPT.md`                                          |

## Setup từ đầu

### 1. Google Chat incoming webhook

Cần **hai** webhook ở hai Space khác nhau:

- `GCHAT_WEBHOOK_URL`: Space của team, chỉ nhận tin tóm tắt.
- `GCHAT_ALERT_WEBHOOK_URL`: Space của người vận hành, nhận tin lỗi. Thiếu biến này thì tin lỗi không được gửi.

Làm cho từng Space:

1. Mở Space nhận tin → tên Space → **Apps & integrations** → **Webhooks** → **Add webhook**.
2. Đặt tên, chọn icon rồi **Save** và copy URL (dạng `https://chat.googleapis.com/v1/spaces/.../messages?key=...&token=...`).
3. URL này là **secret**: chỉ lưu trong env của cloud environment, GitHub secret và `.env.local` (local, đã gitignore). Tuyệt đối không commit.

### 2. GitHub repo + Pages

1. Repo `sontvwork/daily-news` (public).
2. **Settings → Pages → Build and deployment → Source: GitHub Actions**. Workflow `.github/workflows/pages.yml` deploy thư mục `news/` mỗi lần có push vào `main` chạm `news/**`.
3. **Không** bật branch protection hay ruleset cho `main`. Nếu bật, routine sẽ bị từ chối push.
4. Mọi commit trên `main` phải do chính tài khoản sở hữu routine author (xem mục 6). Repo này đặt `user.email` cục bộ là email noreply của `sontvwork`.
5. **Settings → Secrets and variables → Actions → New repository secret**: `GCHAT_ALERT_WEBHOOK_URL` = URL webhook kênh cảnh báo. Workflow watchdog dùng secret này.

### 3. Quyền GitHub cho routine

Cài [Claude GitHub App](https://github.com/apps/claude) cho repo, hoặc chạy `/web-setup` trong Claude Code CLI.

### 4. Tạo routine

- Chạy `/schedule` trong một session Claude Code *local* (lệnh này không có trong cloud session). Hoặc làm trên web tại [claude.ai/code/routines](https://claude.ai/code/routines) → **New routine**.
- Dán nguyên nội dung [`ROUTINE_PROMPT.md`](ROUTINE_PROMPT.md) vào ô prompt. Cấu hình còn lại (tên, repo, lịch, connectors) xem [`ROUTINE_SETUP.md`](ROUTINE_SETUP.md). Chọn repo `sontvwork/daily-news`. Ở mục **Connectors**, bỏ hết connector.
- Cloud environment nằm ngay trong form tạo routine này (không phải một mục riêng trên claude.ai/code), làm ngay sau khi dán prompt. Đặt tên `daily-news`, rồi cấu hình:
  - **Network access: Full.** Mức **Trusted** mặc định chặn reddit, Hacker News, YouTube, polymarket… (lỗi `403 host_not_allowed`). `chat.googleapis.com` thì đã nằm sẵn trong `*.googleapis.com`. Nếu muốn dùng **Custom**, phải liệt kê đủ domain của mọi nguồn và tick **Also include default list of common package managers**.
  - **Environment variables** (mỗi dòng `KEY=value`):

    ```
    SETUP_COMPLETE=true
    GCHAT_WEBHOOK_URL=<url webhook kênh team>
    GCHAT_ALERT_WEBHOOK_URL=<url webhook kênh cảnh báo>
    XAI_API_KEY=<key>                 # tuỳ chọn: bật nguồn X qua Grok x_search (trả phí, console.x.ai)
    XQUIK_API_KEY=<key>               # tuỳ chọn: bật nguồn X qua xquik.com (thay cho XAI_API_KEY)
    SCRAPECREATORS_API_KEY=<key>      # tuỳ chọn: dự phòng Reddit/YouTube khi IP cloud bị chặn (không phải nguồn X)
    BRAVE_API_KEY=<key>               # tuỳ chọn: web search
    OPENROUTER_API_KEY=<key>          # tuỳ chọn: LLM lập kế hoạch truy vấn + xếp hạng lại tin (leg 2), ~$1.3/tháng
    LAST30DAYS_REASONING_PROVIDER=openrouter        # đi kèm OPENROUTER_API_KEY: ép dùng OpenRouter
    LAST30DAYS_PLANNER_MODEL=anthropic/claude-haiku-5.5
    LAST30DAYS_RERANK_MODEL=anthropic/claude-haiku-5.5
    ```

    ⚠️ Ai dùng chung environment này đều đọc được các biến trên, nên hãy giữ environment ở chế độ riêng tư. Mục **API credentials** (chỉ có trên Pro/Max) không dùng được cho webhook, vì key của webhook nằm trong URL chứ không nằm trong header. Engine cũng chỉ bật nguồn khi thấy key trong env, nên các API key vẫn phải để ở env vars. **Không** đưa `AUTH_TOKEN`/`CT0` (cookie X) lên cloud.
  - **Setup script**: dán nội dung `scripts/setup_cloud.sh`.
- Trigger: **Schedule → Daily, 07:00** (giờ local). Muốn đặt cron chính xác thì chạy `/schedule update` và nhập `0 0 * * *` (UTC). Kiểm tra next run hiển thị đúng 07:00 giờ Việt Nam. Lịch đặt đúng giờ chẵn có thể chạy trễ vài phút; ngày của bản tin luôn tính theo `Asia/Ho_Chi_Minh` nên không bị ảnh hưởng.

## Chạy thử thủ công

- **Cloud**: trang routine → **Run now**, hoặc `/schedule run` trong CLI. Mở session của run để đọc transcript. Lưu ý: chấm xanh chỉ có nghĩa là session không gặp lỗi hạ tầng.
- **Local** (macOS/Linux, Python ≥ 3.12, `jq`):

  ```bash
  printf 'GCHAT_WEBHOOK_URL=%s\n' '<url>' > .env.local && chmod 600 .env.local   # bỏ bước này để dry-run
  printf 'GCHAT_ALERT_WEBHOOK_URL=%s\n' '<url>' >> .env.local                  # kênh nhận tin lỗi
  printf 'XAI_API_KEY=%s\n' '<key>' >> .env.local                               # tuỳ chọn: bật nguồn X (hoặc XQUIK_API_KEY)
  bash scripts/research.sh preflight
  # Mở Claude Code trong repo và yêu cầu: "Làm theo prompt trong ROUTINE_PROMPT.md"
  # Hoặc tự chạy từng lệnh trong ROUTINE_PROMPT.md.
  DATE=$(TZ=Asia/Ho_Chi_Minh date +%F)
  bash scripts/publish.sh "$DATE" --no-push                                  # build + guard, tin nhắn ở chế độ dry-run
  DRY_RUN=1 bash scripts/notify.sh failure "$DATE" test 'thử "ký tự" đặc biệt'
  ```

  Chạy lại để test (không commit/push, code chưa commit vẫn chạy được):

  ```bash
  # Viết lại bài: yêu cầu Claude Code "Chạy lại bước viết bài cho $DATE" (dữ liệu: news/raw/$DATE/), rồi:
  bash scripts/dev.sh build  "$DATE"          # validate → prune → build → guard (chỉ cảnh báo) → notify dry-run
  bash scripts/dev.sh notify "$DATE" --send   # chỉ gửi lại tin Google Chat thật, tiền tố "[TEST] "
  git checkout -- news/ followups/ && git clean -fd news/ followups/  # bỏ kết quả test
  ```

  Config local của last30days (`~/.config/last30days/.env`) có thể bật nhiều nguồn hơn trên cloud.

## Vận hành

- **Đổi chủ đề / cửa sổ thời gian**: sửa `config/news.env` (`DOMAINS`, `LOOKBACK_DAYS`) bằng tay. Routine không được sửa file này.
- **Đổi giao diện**: sửa `theme/style.css`, `theme/index.html`, `theme/brief.html` (placeholder `$tên` của `string.Template`). HTML của từng card nằm trong `scripts/site_render.py`. Xem thử bằng `python3 scripts/news.py site <DATE>` rồi mở `news/index.html`, sau đó commit tay; lần chạy kế tiếp routine sẽ render lại mọi trang theo theme mới. `library feed` của engine giờ chỉ dùng để tạo `feed.xml`: nó chạy trong thư mục tạm, và tên trang bài lấy từ feed nên link cũ không đổi.
- **Cập nhật skill**: `scripts/vendor_skill.sh [ref]`, review diff rồi commit tay.
- **Chạy lại trong ngày**: `news/YYYY-MM-DD.md` bị ghi đè, không sinh file trùng. Tên trang bài ổn định nên `library feed` không phải xoá trang nào.
- **Lưu trữ 30 ngày**: mỗi lần publish, `news.py prune` xoá `.md`, `raw/` và trang bài của các ngày cũ hơn `RETENTION_DAYS` (tính lùi từ DATE của bản tin), gộp vào commit `news: DATE`. Chỉ xoá khỏi `main` và site, history git vẫn giữ. Link cũ trong Google Chat mở ra trang `404.html` "bản tin đã quá hạn lưu trữ".
- **Theo dõi riêng một topic (follow-up)**: sau khi routine chạy xong, reply vào session đó, ví dụ *"ngày mai báo cáo về phản ứng của cộng đồng về Gemini 4 Argon"*. Skill `news-followup` sẽ ghi `followups/<DUE>-<slug>.json` rồi push (commit `followup: add DUE slug`). Tới ngày `DUE`, routine research topic bằng last30days topic mode và đặt thành tin đầu tiên (nhiều follow-up thì là tin 1…N). Không có dữ liệu thì vẫn có 1 tin ngắn "chưa thấy phản ứng đáng kể". Publish xong thì follow-up bị xoá trong commit `news: DATE`.
  - Luật: `DUE` từ ngày mai tới +14 ngày, tối đa 3 follow-up/ngày, slug không trùng. Follow-up trễ (ngày `DUE` routine lỗi) được làm bù ở lần chạy sau.
  - Huỷ / xem: reply *"huỷ theo dõi X"*, *"đang theo dõi gì"*; hoặc ở local `bash scripts/followup.sh cancel <slug>` / `list`.
- **Thứ bị chặn bởi guard**: file ngoài `news/` (trừ commit `followup:` chạm đúng file của nó), xoá hoặc đổi tên file (trừ file có ngày của bản tin đã quá hạn và follow-up có due ≤ DATE), merge commit, commit message khác `news: YYYY-MM-DD` / `followup: add|cancel YYYY-MM-DD slug`, secret nằm trong nội dung.

## Rủi ro đã biết

- GitHub không dùng được làm nguồn trên cloud: proxy của sandbox chỉ cho gọi `repos/{owner}/{repo}/...` của repo gắn với session, còn `/search/*` luôn trả 403 *"sessions are bound to their configured repositories"*. Proxy thay header Authorization, nên đổi token/PAT hay thêm repo cho GitHub App đều vô ích. Vì vậy `EXCLUDE_SOURCES` mặc định có `github`.
- Nguồn X chỉ chạy khi có key trả phí trong env (cloud: env vars của environment, bước 4; local: `.env.local`, `research.sh` tự `source`). Không có key thì engine tự bỏ qua X, `research.sh preflight` không liệt kê `x`.
  - `XAI_API_KEY`: key API xAI/Grok tạo ở console.x.ai. Engine gọi Grok với tool `x_search`. Khi env không có key Google/OpenAI, Grok còn được dùng để lập kế hoạch truy vấn và xếp hạng lại tin, nên tốn thêm token.
  - `XQUIK_API_KEY`: xquik.com. Có cả hai key thì engine ưu tiên xAI, xquik làm dự phòng; ép một backend bằng `LAST30DAYS_X_BACKEND=xai|xquik`.
  - `SCRAPECREATORS_API_KEY` **không** bật được X. Muốn tắt hẳn X: thêm `x` vào `EXCLUDE_SOURCES` trong `config/news.env`.
- Bước research sâu (leg 2) dùng LLM để lập kế hoạch truy vấn và xếp hạng lại tin. Engine tự chọn provider theo key có trong env (Google → OpenAI → xAI → OpenRouter); không có key nào thì dùng điểm từ khoá (kém chính xác hơn rõ rệt).
  - Nên dùng OpenRouter + `anthropic/claude-haiku-5.5` cho cả hai vai trò (benchmark 11/10/2026: rẻ hơn và chính xác hơn `google/gemini-3.1-flash-lite`; `deepseek/deepseek-v4.1-flash` có lúc phản hồi chậm hơn timeout 90s của engine nên bị gửi lại và tính tiền 2 lần).
  - Luôn đặt `LAST30DAYS_REASONING_PROVIDER=openrouter`: nếu không, khi env có `XAI_API_KEY` thì Grok sẽ giành vai trò này và tốn hơn nhiều.
  - Dùng key OpenRouter riêng, có đặt credit limit. Model trả JSON hỏng thì engine âm thầm quay về điểm từ khoá; dấu hiệu trong log: `[Planner]`/`[Rerank] ... failed`.
- IP datacenter của cloud dễ bị Reddit/YouTube chặn. ScrapeCreators đỡ được một phần. Xem `bash scripts/research.sh status <slug> <DATE>`.
- `--days 1` và ngưỡng tin cậy của engine khiến có ngày ra "không có tin mới nổi bật". Đây là kết quả hợp lệ.
- Routines đang research preview: UI, giới hạn và quy tắc push có thể thay đổi. Routine tính vào hạn mức run mỗi ngày của tài khoản.
- Cron của GitHub Actions (watchdog) có thể trễ vài phút đến vài chục phút.
- Trang Pages của repo public ai cũng xem được.
