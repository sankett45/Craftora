# Craftora – AI-Driven Art Authentication & Digital Marketplace

> A technology-driven ecosystem connecting traditional craftsmanship with AI-powered authentication, digital identity, and blockchain-backed provenance.

---

## 🌐 About Craftora

Craftora is a digital platform designed to strengthen trust in the traditional art ecosystem by combining artificial intelligence, multimodal search, and blockchain technology.

The platform provides tools for artisans to digitally register their creations, establish verifiable ownership records, discover similar artwork, and connect with customers through an integrated marketplace.

By combining intelligent automation with decentralized verification, Craftora aims to make artwork registration, authentication, and discovery more accessible and reliable.

### Core Features

- 🤖 **Intelligent Artisan Onboarding** – Conversational artwork registration powered by Google Gemini and natural-language processing.
- 🔍 **Multimodal Artwork Analysis** – Image and text similarity detection to identify potentially matching creations.
- ⛓️ **Blockchain-Based Provenance** – Immutable artwork registration records anchored to the Polygon network.
- 🛍️ **AI-Assisted Marketplace Discovery** – Vector-based retrieval for improved product discovery using Pinecone.
- 🏷️ **Digital Artwork Identity** – Unique CraftID generation with QR-enabled verification for physical creations.

---

## 🏗️ System Architecture

Craftora uses a modular architecture with independent services for AI-driven interactions, artwork identity management, blockchain operations, and marketplace functionality.

```text
┌────────────────────────────────────────────────────────────┐
│                 Google Cloud Run                            │
│                  Deployment Layer                           │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  Shop Frontend (Angular)  ←→  Shop Backend (FastAPI)       │
│                                                            │
│  Agentic Web-UI            ←→  Agentic Service              │
│                                  (Gemini + ADK)             │
│                                                            │
│  Master-IP Backend (FastAPI)                                │
│    ├── /create       → CraftID Generation                  │
│    ├── /verify       → Blockchain Verification             │
│    ├── /search       → Multimodal Search                   │
│    └── Chain Batcher → Background Transaction Processing   │
│                                                            │
├────────────────────────────────────────────────────────────┤
│                    Data Infrastructure                      │
│                                                            │
│    MongoDB Atlas       → CraftIDs and Products             │
│    Pinecone            → Vector Search                     │
│    Neon PostgreSQL     → Agent Sessions                    │
│    Polygon Blockchain  → Immutable Provenance Records      │
└────────────────────────────────────────────────────────────┘
```

### Service Breakdown

| Service | Responsibility |
|---|---|
| Agentic Service | Conversational AI and artisan onboarding |
| Master-IP Backend | Artwork registration, verification, and similarity search |
| Chain Batcher | Background blockchain transaction processing |
| Shop Backend | Marketplace APIs and product management |
| Shop Frontend | User-facing marketplace interface |

---

## 🛠️ Technology Stack

### Google AI & Cloud

- **Google Gemini 2.0 Flash** – Conversational AI processing.
- **Google Agent Development Kit (ADK)** – AI agent development framework.
- **Firebase Authentication** – User authentication and identity management.
- **Google Cloud Run** – Application hosting and deployment.
- **Angular** – Frontend framework.

### AI / Machine Learning

- **OpenAI CLIP (ViT-B/32)** – Image embeddings and visual similarity.
- **Sentence-Transformers** – Semantic text embeddings.
- **Pinecone** – Vector database and similarity retrieval.

### Backend & Databases

- **Python & FastAPI** – Backend services and REST API development.
- **MongoDB Atlas** – NoSQL data storage.
- **Neon PostgreSQL** – Relational database for agent sessions.
- **Web3.py** – Blockchain integration.

### Blockchain

- **Solidity** – Smart contract development.
- **Polygon Amoy Testnet** – Blockchain network for provenance anchoring.

---

## 📋 Prerequisites

Make sure the following tools and services are available before starting:

| Requirement | Version / Purpose |
|---|---|
| Python | 3.11+ |
| Node.js | 18+ |
| npm | Package management |
| Git | Version control |
| MongoDB Atlas | Database |
| Pinecone | Vector database |
| Neon PostgreSQL | Agent session storage |
| Google API Key | Gemini integration |
| MetaMask | Blockchain wallet |
| Polygon Amoy MATIC | Testnet transactions |

You will also need the appropriate API credentials and cloud service configurations.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sankett45/Craftora.git
cd Craftora
```

### 2. Configure the Master-IP Service

This service manages CraftID generation, artwork verification, similarity search, and blockchain anchoring.

Navigate to the backend:

```bash
cd master-ip/server
```

Create a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

For Windows:

```powershell
venv\Scripts\activate
```

Install dependencies:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Generate signing keys:

```bash
cd chain/keys

openssl ecparam -name prime256v1 -genkey -noout -out sign_priv.pem

openssl ec -in sign_priv.pem -pubout -out sign_pub.pem
```

Configure the blockchain anchorer key:

```bash
echo "0xYOUR_PRIVATE_KEY_HERE" > anchorer_key.txt
cd ../..
```

Create the `.env` file using the configuration below.

Start the API:

```bash
PYTHONPATH=.. uvicorn app.main:app --reload --port 8000
```

#### Start the Chain Batcher

Open another terminal:

```bash
cd master-ip/server
source venv/bin/activate
python -m chain.batcher
```

### 3. Configure the Agentic AI Service

Navigate to the service directory:

```bash
cd agentic
```

Create and activate the environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

For Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Configure the `.env` file and launch the service:

```bash
PORT=8080 adk web
```

Alternatively:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8080
```

### 4. Configure the Marketplace Backend

Navigate to:

```bash
cd shop/shop-backend
```

Create the environment and install dependencies:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Configure the `.env` file.

Start the backend:

```bash
uvicorn app.main:app --reload --port 8001
```

### 5. Configure the Marketplace Frontend

Navigate to:

```bash
cd shop/shop-frontend
```

Install frontend dependencies:

```bash
npm install
```

Update the configuration in:

```text
src/environments/environments.ts
```

Configure the Firebase credentials and backend API URLs.

Start the Angular development server:

```bash
npm start
```

Alternatively:

```bash
ng serve
```

Access the application at:

```text
http://localhost:4200
```

---

## 🔑 Environment Variables

Each backend service requires its own environment configuration.

### Master-IP Service

Location: `master-ip/server/.env`

```env
# MongoDB
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
DB_NAME=masterip_db

# JWT
SECRET_KEY=your_secret_key_here

# Pinecone - Image Index
PINECONE_API_KEY=your_pinecone_api_key
INDEX_HOST=https://your-index.svc.pinecone.io

# Pinecone - Text Index
PINECONE_ENV=us-east1-aws
PINECONE_TEXT_INDEX=text

# Blockchain
WEB3_RPC_URL=https://rpc-amoy.polygon.technology
CHAIN_ID=80002
ANCHOR_CONTRACT_ADDRESS=0xYourDeployedContractAddress

# Anchorer Private Key
ANCHORER_PRIVATE_KEY=/absolute/path/to/master-ip/server/chain/keys/anchorer_key.txt

# Signing Keys
SIGNER_KEY_PATH=/absolute/path/to/master-ip/server/chain/keys/sign_priv.pem
PLATFORM_PUBKEY_PATH=/absolute/path/to/master-ip/server/chain/keys/sign_pub.pem

# Queue & Batcher
ANCHOR_QUEUE_COLL=anchor_queue
BATCH_LIMIT=5
POLL_INTERVAL=10
```

### Agentic Service

Location: `agentic/.env`

```env
# Neon PostgreSQL
SESSION_SERVICE_URI=postgresql://username:password@host.neon.tech/database?sslmode=require
DATABASE_URL=postgresql://username:password@host.neon.tech/database?sslmode=require

# Google AI
MODEL_NAME=gemini-2.0-flash
GOOGLE_API_KEY=your_google_api_key_here
GOOGLE_GENAI_USE_VERTEXAI=FALSE

# Port
PORT=8080
```

### Marketplace Backend

Location: `shop/shop-backend/.env`

```env
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
DB_NAME=shop_db
```

**Security:** Replace all placeholder values with your own credentials. Never upload actual API keys, database passwords, private keys, or `.env` files to a public repository.

---

## 🧪 API Testing

The following examples demonstrate the primary Master-IP service endpoints.

### 1. Artwork Registration

Create a digital identity for an artisan and their artwork.

```bash
curl -sS -X POST "http://localhost:8000/create" \
  -H "Content-Type: application/json" \
  -d '{
    "artisan": {
      "name": "Sample Artisan",
      "location": "Mithila, Bihar",
      "contact_number": "9876543210",
      "email": "artisan@example.com",
      "aadhaar_number": "XXXX-XXXX-XXXX"
    },
    "art": {
      "name": "Madhubani Painting",
      "description": "Traditional artwork depicting rural folklore",
      "photo": "https://example.com/image.jpg"
    }
  }' | jq
```

### 2. Artwork Verification

Retrieve the verification information associated with a CraftID.

```bash
curl -s "http://localhost:8000/verify/CID-00001" | jq
```

### 3. Similarity Search

Find potentially related artwork using a natural-language query.

```bash
curl -X POST "http://localhost:8000/search" \
  -H "Content-Type: application/json" \
  -d '{
    "query_text": "traditional Madhubani painting",
    "top_k": 5
  }' | jq
```

### 4. Blockchain Transaction Verification

Monitor the chain batcher and retrieve the transaction hash.

Verify the transaction through PolygonScan:

```text
https://amoy.polygonscan.com/tx/0xYOUR_TX_HASH
```

Replace the placeholder with the actual transaction hash.

---

## 🔧 Troubleshooting

### Port Conflicts

Identify processes occupying a specific port:

```bash
lsof -i :8000
```

Terminate the process:

```bash
kill -9 <PID>
```

### Pinecone Connectivity

- Validate the Pinecone API key.
- Verify the configured index host.
- Ensure the required indexes are available.
- Check network connectivity.

### Blockchain Transaction Issues

- Verify the anchorer key configuration.
- Ensure the wallet has Polygon Amoy testnet MATIC.
- Check the deployed smart contract address.
- Validate the RPC endpoint.

### MongoDB Connectivity

- Verify the MongoDB connection URI.
- Confirm database credentials.
- Whitelist your IP address in MongoDB Atlas.
- Check the configured database name.

---

## 📁 Repository Structure

```text
Craftora/
│
├── agentic/                  # Conversational AI service
│
├── master-ip/                # Artwork identity and verification
│
├── shop/
│   ├── shop-backend/         # Marketplace backend
│   │
│   └── shop-frontend/        # Angular application
│
└── README.md
```

---

## 📜 License & Attribution

This repository contains material from the original Kalakaari project.

The original project README identifies the project as MIT-licensed. The applicable original license text and copyright notices must be retained when redistributing the code. Refer to the original repository and verify its licensing before distribution.

Original project: https://github.com/shashankpatil28/kalakaari-ai-solution

---

## 🙌 Acknowledgments

The project makes use of technologies and services from:

- Google AI and Google Cloud
- Polygon Network
- OpenAI
- Pinecone
- MongoDB Atlas
- Neon PostgreSQL
- Open-source developer community

---

**Craftora – Preserving Creativity Through Intelligent Technology.**
