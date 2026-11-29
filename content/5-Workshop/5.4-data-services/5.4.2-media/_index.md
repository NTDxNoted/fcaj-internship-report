---
title: "S3 Images, Audio & Amazon Polly"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
translationKey: "workshop-5-4-2"
---

### 1. Private Media Storage in Amazon S3 (`wordmotion-topic-images`)

1. Create bucket **`wordmotion-topic-images`** in `us-east-1` with **Block all public access** enabled.
2. Organize application media under two dedicated prefixes:
   * **`topic-images/`**: Topic and vocabulary visual assets.
   * **`vocabulary-audio/`**: Synthesized `.mp3` pronunciation files.
3. Configure bucket **CORS** so browsers can stream assets directly via **15-minute Presigned GET URLs**:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedOrigins": [
      "https://main.d3ffvw6ykpsyix.amplifyapp.com",
      "http://localhost:3000"
    ],
    "MaxAgeSeconds": 3000
  }
]
```

{{< workshop-image file="5.4.2-s3-objects.png" alt="Application media objects in topic-images/ and vocabulary-audio/" caption="Figure 5.4.2.1. Application image and MP3 objects stored in wordmotion-topic-images." >}}

---

### 2. Amazon Polly Pronunciation Synthesis (`Joanna`)

When vocabulary is created, the backend invokes **Amazon Polly (`SynthesizeSpeech`)** using voice **`Joanna`**, **`Standard`** engine, and **`MP3`** output, persisting the resulting audio in `vocabulary-audio/`. Learners replay existing S3 files through signed URLs without triggering repeated TTS charges.

{{< workshop-image file="5.4.2-polly.png" alt="Polly Joanna configuration and audio playback control" caption="Figure 5.4.2.2. Amazon Polly configuration (Joanna / Standard / MP3) and pronunciation playback in the application." >}}
