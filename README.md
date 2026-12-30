# Job agent

Every 4 hours it finds new jobs, scores them against your resume, and for good matches writes a
cover letter, resume changes, preparation plan and interview questions with answers. You apply.

## Setup (GitHub runs it, so your computer can be off)
1. Get the keys:
   - AI: https://aistudio.google.com/apikey (Gemini, has a free tier with limits)
   - Jobs: https://developer.adzuna.com (app ID and app key)
   - Phone alerts (optional): in Telegram, message @BotFather, send /newbot and copy the token.
     Send your new bot "hi", then open https://api.telegram.org/bot<TOKEN>/getUpdates
     and copy the number at chat > id.
2. Edit resume.txt and config.yaml.
3. Create a **private** GitHub repository and push this folder (run these inside the folder):

       git init && git add . && git commit -m start
       git branch -M main
       git remote add origin https://github.com/YOURNAME/job-agent.git
       git push -u origin main

4. Repository Settings > Secrets and variables > Actions > New repository secret:
   LLM_API_KEY, ADZUNA_APP_ID, ADZUNA_APP_KEY, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID
5. Actions tab > job-agent > Run workflow. Results appear in the packs folder and on Telegram.

## Daily use (on your computer, Python 3.10+)
    git pull
    pip install -r requirements.txt
    export LLM_API_KEY=your_key          # Windows PowerShell: $env:LLM_API_KEY="your_key"
    python agent.py --list               # matched jobs
    python mock.py JOB_ID                # mock interview, type end for the report
    python agent.py --applied JOB_ID     # after you apply
    git add state.json packs && git commit -m update && git push

## Good to know
- Free AI tiers may use what you send to improve their products. Keep personal details out of resume.txt.
- Another AI service with an OpenAI-compatible API also works: set repository *variables*
  LLM_BASE_URL and LLM_MODEL (and the same names on your computer).
- Adzuna gives only a short part of each job description. Open the apply link, and for important jobs
  paste the full text into "description" in state.json before the mock interview.
- Adzuna's free plan has a monthly call limit. Keep the number of queries small.
- GitHub gives private repositories limited free minutes, and scheduled runs can start late.
- Check company facts yourself before the interview.
