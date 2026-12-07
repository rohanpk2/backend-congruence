# Congruence Backend

Backend for Congruence, an AI-powered therapy intelligence platform. It ingests recorded sessions and produces emotion and congruence timelines, transcripts, and clinical notes for therapists.

## What it does

- Session ingestion: video/audio upload, ffmpeg audio extraction, frame sampling
- Transcription into diarized, timestamped segments
- Facial-expression and engagement analysis (deepface) into a per-second congruence timeline
- Clinical note generation (SOAP plus custom note styles) with OpenAI
- A conversational agent over a client's session history
- PostgreSQL storage; Docker Compose and droplet deploy scripts included

## Stack

FastAPI, PostgreSQL, TensorFlow + deepface, OpenAI, Docker.

## Run it

```bash
cp .env.example .env   # set DATABASE_URL and OPENAI_API_KEY
docker compose up --build
```

## License

MIT
