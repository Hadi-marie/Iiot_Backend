# ShieldNet: AI Intrusion Detection Platform for Industrial IoT

ShieldNet detects attacks on industrial networks and alerts operators in real time. Devices send network-flow features to the API, a LightGBM model scores each flow, and the platform logs the result, raises an alert or blocks the device.

This repository contains the **backend**. It was built as a junior project at Arab International University by a team of five.

## Features

- **Attack detection:** scores 28 network-flow features per request and returns a probability and an action (`normal`, `alert` or `block`)
- **Real-time alerts:** WebSocket channels for device monitoring and the company dashboard
- **Signed device messages:** HMAC-SHA256 signatures, timestamp checks and one-time nonces protect against replay attacks
- **Multi-tenant accounts:** each company manages its own network, devices, alerts and reports
- **Access control:** JWT login for company admins and super admins, with rate limits on company login and registration
- **Subscriptions:** Stripe checkout with separate model settings per plan
- **Offline detection:** a background worker marks silent devices as offline and creates an alert
- **Support chatbot:** Arabic and English answers retrieved from a Qdrant vector database
- **Feedback analysis:** an LSTM model, served with ONNX Runtime, labels the sentiment of user feedback

## How it works

```mermaid
flowchart LR
    D[IIoT device] -- signed heartbeat --> WS[WebSocket /monitor]
    C[API client] -- flow features --> P[POST /ml/predict]
    P --> M[LightGBM model]
    M --> R{Attack?}
    R -- no --> DB[(PostgreSQL)]
    R -- yes --> A[Alert or block device]
    A --> DB
    A --> UI[WebSocket /ws/dashboard]
    WS --> DB
```

## Tech stack

| Area | Tools |
| --- | --- |
| API | Python, FastAPI, Uvicorn, WebSockets |
| Database | PostgreSQL, SQLAlchemy |
| Machine learning | LightGBM, scikit-learn, ONNX Runtime, Hugging Face Hub |
| Chatbot | Qdrant, TF-IDF + LSA embeddings, optional OpenAI or Ollama |
| Security | JWT, bcrypt, HMAC-SHA256, SlowAPI |
| Services | Stripe, Resend |

## Project structure

```text
app/
  main.py        application setup and routers
  coree/         password hashing, JWT and access control
  models/        SQLAlchemy models (18 tables)
  routes/        59 REST endpoints and 2 WebSocket channels
  utils/         model inference, sentiment, email, heartbeat checks
  chatbot/       retrieval-based support chatbot
seed_plans.py    creates the subscription plans
```

## Getting started

**You need:** Python 3.12, PostgreSQL, and access to the model files on Hugging Face. Qdrant is only needed for the chatbot.

1. Clone the repository and install the packages:

   ```bash
   git clone https://github.com/Hadi-marie/Iiot_Backend.git
   cd Iiot_Backend
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and set your own values:

   | Variable | Purpose |
   | --- | --- |
   | `DATABASE_URL` | PostgreSQL connection string |
   | `SECRET_KEY` | Signs login tokens. Use a long random value |
   | `HF_TOKEN` | Downloads the model files |
   | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Payments |
   | `FRONTEND_URL` | Dashboard address |
   | `RESEND_API_KEY` | Emails (add this one yourself) |
   | `SUPER_ADMIN_SECRET` | Allows super admin registration (add this one yourself) |

3. Start the API. The database tables are created on first run:

   ```bash
   uvicorn app.main:app --reload
   ```

4. In a second terminal, add the subscription plans:

   ```bash
   python seed_plans.py
   ```

Open <http://localhost:8000/docs> for the interactive API documentation.

## Machine learning

The team compared six algorithms (Random Forest, a deep neural network, LightGBM, Decision Tree, Logistic Regression and SVM) on the public [WUSTL-IIOT-2021](https://www.cse.wustl.edu/~jain/iiot2/) dataset. It has 1,194,464 network flows, and 7.28% of them are attacks. LightGBM was selected for the platform.

**Evaluation status:** the project's reported test scores were measured on wavelet-compressed samples, while the API scores one flow at a time. The model is due to be re-evaluated on individual flows, and results will be added here afterwards.

## Current limitations

- Trained and tested on benchmark data, not live industrial traffic
- Classifies a flow as normal or attack, without naming the attack type
- No automated tests yet

## My role

I built this backend and worked on model training. The chatbot was built by a teammate, and I integrated it into the platform.

**Hadi Marre** · [LinkedIn](https://www.linkedin.com/in/hadi-marre-9454652a1) · [GitHub](https://github.com/Hadi-marie)
