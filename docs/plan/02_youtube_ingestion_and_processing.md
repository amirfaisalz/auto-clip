# Phase 2: YouTube Ingestion and Processing

## 4. Implement YouTube URL Ingestion

- **Validate URL**: robust validation logic to ensure the input is a valid YouTube video URL.
- **Fetch Video Metadata**: Retrieve title, duration, thumbnail, and channel information before processing.
- **Trigger Background Job**: Enqueue a task to initiate the download and processing pipeline.

## 5. Build Download and Storage Pipeline

- **Download Service**: Utilize `yt-dlp` or similar tools within a secure environment (serverless or container) to fetch the video.
- **Storage**: Upload the raw video file to the designated cloud storage bucket.
- **Job Logging**: Update the database with the job status (e.g., "downloading", "completed", "failed").

## 6. Video Cutting System

- **Segmentation**: Use `ffmpeg` to split the video into manageable segments or based on timestamps.
- **AI Highlight Detection**: Integrate an AI model to analyze the video and identify the most engaging parts.
- **Clip Storage**: Save the generated clips to cloud storage.
- **Metadata Creation**: Generate and store metadata for each clip, including duration, suggested titles, and tags.
