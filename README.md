# 🤖 Blog Agent | Automatic Blog Posting

An AI powered blog agent that writes and publishes blog posts by itself. It is built for my portfolio website, [naina-jangra.vercel.app](https://naina-jangra.vercel.app/#blog), and it also posts to my Blogger blog automatically every day, with no manual work.

**Live Blog:** [naina-jangra.vercel.app/#blog](https://naina-jangra.vercel.app/#blog)
**Blogger Blog:** [nainajangra.blogspot.com](https://nainajangra.blogspot.com)

---

## What It Does

- Picks a topic and researches it
- Writes a complete, SEO friendly blog post with AI
- Finds a matching image and uploads it
- Publishes the post on Blogger automatically
- Runs on a daily schedule, so the blog keeps growing on its own
- Has an admin panel on the portfolio site (AI Blog Agent) to manage posts

## How It Works

```
Scheduler (cron-job.org, daily 10:30)
        |
        v
   /api/auto-post   -->  Topic research (SerpAPI)
        |           -->  Blog writing (Groq AI)
        |           -->  Image (Pixabay) + upload (Cloudinary)
        v
   /api/blogger     -->  Publishes to Blogger (Blogger API)
```

## Tech Stack

| Part | Tool |
|---|---|
| Hosting and serverless API | Vercel |
| Blog writing | Groq API |
| Topic research | SerpAPI |
| Images | Pixabay API, Cloudinary |
| Publishing | Google Blogger API |
| Scheduling | cron-job.org |
| Frontend | HTML, CSS, JavaScript |

## Project Structure

```
Blog-Agent/
├── .github/workflows/   # GitHub automation workflows
├── api/                 # Serverless functions (auto-post, blogger)
├── blogger-agent/       # Blog agent code
├── index.html           # Main page
├── privacy.html         # Privacy policy page
├── vercel.json          # Vercel configuration
├── .gitignore
└── .vercelignore
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/jangra200806-tech/Blog-Agent.git
cd Blog-Agent
```

### 2. Get the API keys

- **Blogger API:** enable it in Google Cloud Console and get your Blogger blog ID from the Blogger dashboard URL
- **Groq API:** for writing the blog content
- **SerpAPI:** for topic research
- **Pixabay API:** for free images
- **Cloudinary:** free plan, for image uploads

### 3. Add environment variables

Add the keys in **Vercel → Project → Settings → Environment Variables**. Never put real keys in the code or push them to GitHub.

| Variable | Purpose |
|---|---|
| `BLOGGER_BLOG_ID` | Your Blogger blog ID |
| `CLOUDINARY_URL` | Cloudinary connection URL |
| `PUBLISH_MODE` | `live` posts directly, any other value keeps posts as drafts or test |
| Other API keys | Groq, SerpAPI, Pixabay and Google (Blogger) keys, with the same names used in the `api` folder |

### 4. Deploy on Vercel

1. Push the code to GitHub
2. Import the repository in Vercel
3. Add all environment variables
4. Deploy

### 5. Set up the daily schedule

1. Create a free account on [cron-job.org](https://cron-job.org)
2. Add a new cron job that calls your deployed `/api/auto-post` URL
3. Set the time to every day at 10:30
4. Save and enable it

## Security

- Keep all API keys in Vercel environment variables only
- Do not commit `.env` files (already covered by `.gitignore`)
- Keep the admin panel protected from public access

## Future Improvements

- Better topic selection based on what readers search for
- Posting to more platforms
- A simple dashboard showing published posts and errors

## Author

**Naina Jangra**, BCA student and website developer from Kaithal, Haryana.

- **Portfolio:** [naina-jangra.vercel.app](https://naina-jangra.vercel.app/)
- **GitHub:** [jangra200806-tech](https://github.com/jangra200806-tech)
- **LinkedIn:** [nainajangra](https://www.linkedin.com/in/nainajangra/)
- **Email:** [nainajangra009@gmail.com](mailto:nainajangra009@gmail.com)

---

Made with ❤️ in Kaithal, Haryana. © 2026 Naina Jangra
