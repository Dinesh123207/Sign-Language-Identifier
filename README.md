<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Sign-Language-Identifier — Project Banner" />
</p>

# Sign Language Identifier

## Detailed Summary

Python real-time hand sign language recognition script (`handsign.py`) accompanied by walkthrough notes (`code-explanation.txt`) and sample capture results demonstrating gesture detection and classification.

![1](https://github.com/Dinesh123207/Sign-Language-Identifier/assets/66234432/e87d26c9-90c9-4203-b14e-8c0310ce901c)
![2](https://github.com/Dinesh123207/Sign-Language-Identifier/assets/66234432/152dc1cb-d712-44bd-99a6-938a0577e16c)
![3](https://github.com/Dinesh123207/Sign-Language-Identifier/assets/66234432/b9f7220a-3053-420a-99a6-938a0577e16c)
![4](https://github.com/Dinesh123207/Sign-Language-Identifier/assets/66234432/80d710a4-8a69-4e8c-a82d-4cf032f27982)

## Architecture / Flow Diagram

```mermaid
flowchart LR
  CAM["Webcam Frame"] --> HS["Hand Landmark / Gesture Script (handsign.py)"]
  HS --> CLS["Sign Label Matching"]
  CLS --> OUT["Live Annotated Video Display"]
```

## Process Flow

```mermaid
flowchart LR
  A["1. Capture webcam frame"] --> B["2. Extract hand posture / features"]
  B --> C["3. Map features to sign class"]
  C --> D["4. Overlay recognized sign on screen"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python (`handsign.py`) |
| **Docs** | `code-explanation.txt` |
