# AI4Snow · Conversational snowboard coaching

[![Original video, rider tracking, pose overlay and timing curves](media/tracking.gif)](https://gem-dot.github.io/snow.html)

**[Replay seven turns](https://gem-dot.github.io/snow.html) · [Watch the full run](media/snow.mp4) · [Watch a coaching session](media/session.mp4)**

## Project overview

Which part of a turn should I watch again? AI4Snow connects that question to a moment in the rider’s video. The rider can inspect the original footage alongside a tracked pose, replay a specific turn and ask for a drill.

## Community vision

You’re on the chairlift, replaying a clip a friend just filmed. You keep going back to the same two seconds. *That turn felt so much smoother. What did I do differently? How do I do it again?*

I want every rider to get a clear answer for free, with just a phone video. I’d love to build an open-source community around AI4Snow where riders share turns they’re curious about, coaches show what to look for, and developers build tools that help others spot the same moments in their own runs.

**By the time you get off the lift, you should have one thing you’re excited to try.**

[Get in touch](https://gem-dot.github.io/#community) and tell me what you’d like to learn, teach or build.

## Demo

![Recorded upload, tracking and review with processing time condensed](media/workflow.gif)

The full replay covers 17.23 seconds. The web session uses the first eight seconds of the same clip. It joins two recordings across the processing wait. The GIF condenses the interaction further.

## System architecture

![AI4Snow routes questions to the vision worker, stored evidence or teaching materials](media/snow-system.svg)

## Key features

- Jump from a coaching observation to the corresponding video frames.
- Ask a follow-up question using the same analysis or select two runs for comparison.
- Return to a saved session and inspect the evidence behind an answer.

## Computer vision pipeline

YOLOv8x detects people. ByteTrack associates detections across frames. RTMPose-X estimates 17 landmarks, then temporal refinement and outlier repair stabilize the pose sequence. From that sequence the system extracts turn timing and a visual estimate of loading.

In the replay, blue shows the visual estimate, gray shows the reference and orange marks the current frame.

## Agent workflow

Selecting a clip stages it for review. A request for analysis starts a vision job. LangGraph routes follow-up questions to a Motion Analyst, Session Comparator or Coaching Agent. SQLite keeps video jobs associated with the session.

In the recorded follow-up, the Motion Analyst checked job status, retrieved turn segments and read the metrics. A validator used the returned evidence to format the final answer.

![Recorded coaching exchange](media/coach.gif)

[Inspect the coach’s reply](media/reply.png) · [View the teaching sources](media/teaching.png)

## Knowledge retrieval

A general technique question can go straight to the teaching materials. In the recorded falling-leaf exercise, BM25 retrieved three CASI passages. The response shows the relevant manual pages. The system also supports JSBA material and optional hybrid retrieval.

## Evaluation

| Measurement | Recorded result |
| --- | --- |
| Full video | 517 frames at 30 fps |
| Frames with a tracked subject | 513 of 517 |
| Candidate turns in the full clip | 7 |
| Local processing time | 139.41 seconds |
| Separate browser test | 240 frames, one candidate turn |

These measurements describe one run. Track coverage counts the frames where the tracker reported a subject. Visual loading depends on viewpoint and occlusion. Measuring physical pressure requires sensors.

## Access

The [interactive replay](https://gem-dot.github.io/snow.html) runs in a browser with no installation. This repository contains demonstration material. The application source, model files, teaching collection and session records remain private.

© 2026 Huanbo Xu. All rights reserved. No commercial use or redistribution of these materials is authorized. Third-party materials remain the property of their respective owners.
