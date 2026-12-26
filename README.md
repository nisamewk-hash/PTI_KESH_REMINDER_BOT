# Fleet Reminder Bot

Posts one reminder to one Telegram group every Wednesday. Runs on Cloudflare's free plan.
**Status: built, not yet deployed.**

## Change the reminder
Edit `src/settings.py` (message, day, time). On GitHub: open the file, click the pencil, save.
Cloudflare redeploys automatically. The default time is **09:00 Tashkent**.

## One-time setup
1. Upload the contents of this folder to a **private** GitHub repository (keep the folders).
2. In dash.cloudflare.com: Workers & Pages > Create > Import a repository. Pick it, keep the name
   `fleet-reminder-bot` and the deploy command `npx wrangler deploy`, then deploy.
3. In the Worker: Settings > Variables and Secrets. Add two **Secrets**: `BOT_TOKEN`
   (from BotFather) and `ADMIN_ID` (use `0` for now).
4. Open `https://<your-worker-address>/setup` once. It should say "Setup complete".
5. Send `/start` to the bot, put the number it shows into `ADMIN_ID`.
6. Add the bot to your fleet group and type `/setgroup` there (with "Remain anonymous" off).
7. Send `/status` to the bot privately. It should show ON, a group, and the next date.

## Commands (admin only)
/start /help /status /next /pause /resume, /test (private preview) and /setgroup.

## Behaviour
- At most one post per date. If Telegram does not confirm a send, it is not repeated and you get an alert.
- A clear rejection is retried once a minute, 5 attempts, then you get an alert.
- A delayed run still posts within 3 hours; after that the week is skipped.
- Logs: Worker > Observability. Free plan limits can change.
- Do not use the same bot token for another running bot: a bot has only one webhook.

## Files
    src/settings.py   what you edit          src/bot.py     reminder logic and commands
    src/entry.py      Cloudflare connection  wrangler.toml  deployment and schedule
    package.json      deployment tool        tests/         python -m unittest discover tests
