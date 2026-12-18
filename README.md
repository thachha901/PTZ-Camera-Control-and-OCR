# PTZ Camera Control & Multi-Frame OCR System

An automated, closed-loop **PTZ (Pan-Tilt-Zoom)** camera control and **OCR (Optical Character Recognition)** system that patrols monitoring zones, tracks targets, applies adaptive optical zoom, and extracts verified text in real time.

---

## 1. Demo Video

https://github.com/user-attachments/assets/58e9d944-863d-4877-b4bd-e386746a2d2a

Newer version is available there: https://drive.google.com/file/d/1BZcSbZaCSV-MtewIN-Ql5ZpV3i76Bu-q/view?usp=sharing
---

## 2. High-Level Pipeline

```mermaid
flowchart LR
    A["PTZ Camera Stream"] --> B["Video Ingestion & Target Detection"]
    B --> C["Auto-Centering & Optical Zoom Control"]
    C -. "PTZ Feedback" .-> A
    C --> D["Image Quality Check"]
    D --> E["Multi-Frame OCR & Consensus"]
    E --> F["Event Storage & Web Dashboard"]
```

---

## 3. Key Capabilities

* **Automated Patrol & Target Acquisition:** Continuously monitors wide-angle presets and locks onto targets automatically.
* **Closed-Loop PTZ Control:** Steers pan/tilt and steps optical zoom adaptively to frame the target clearly without losing it from view.
* **Quality-Gated OCR:** Verifies focus stability and image sharpness before running text recognition.
* **Multi-Frame Consensus:** Aggregates OCR predictions across multiple frames to improve accuracy and filter out single-frame noise.

---

## 4. Project Structure

```text
PTZ-Camera-Control-and-OCR/
├── src/        # Stream processing, PTZ control loop, quality gate & OCR modules
├── configs/    # System & camera configuration templates
└── web_app.py  # Live monitoring & PTZ control dashboard
```

## 5. Recent Improvements

Recent updates cut end-to-end latency, both in PTZ control response and in OCR inference time.

## 6. Code Availability & Contact

The full source code is not published in this repository. For a walkthrough, a live demo, or work inquiries, contact **thachha901@gmail.com**.
