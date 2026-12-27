# VistaraBI

VistaraBI turns business spreadsheets into dashboards. Upload your files and it cleans them, works out what kind of business they describe, picks the numbers worth tracking and explains them in plain language.

It is a final-year computer engineering project, made for small businesses without a data team.

## What it does

1. **Upload and clean** raw files.
2. **Work out the business type:** retail, e-commerce, finance, healthcare, manufacturing, services, SaaS or education.
3. **Pick and calculate** the key numbers (KPIs).
4. **Build a dashboard** and let you share it with a link.
5. **Answer questions** about the data in a chat.
6. **Set goals** and suggest steps to reach them.
7. **Forecast** what may come next.
8. **Write a report** you can export.

There are demo dashboards for each business type at `/demo`.

## Stack

Next.js, React, TypeScript, PostgreSQL and Prisma. AI runs on your own computer with Ollama, or through a cloud provider. Forecasting uses Python with Prophet.

## Run it

The app is in `vistarabi-landing/`. You need Node.js 20, PostgreSQL, Python 3.10 and, for local AI, [Ollama](https://ollama.com).

```bash
cd vistarabi-landing
npm install
pip install pandas prophet
cp .env.example .env        # fill in the database, sign-in and AI settings
npx prisma migrate dev
npm run dev                 # http://localhost:3000
```

Or start the app with PostgreSQL and Ollama in Docker:

```bash
cd vistarabi-landing
docker-compose up -d
```

## More detail

- [App README](vistarabi-landing/README.md): modules and AI models.
- [Project review 1](https://github.com/atreyakamat/vistara-review-1): the first review slides.
- `waste/` holds old reports and notes that are no longer kept up to date.
