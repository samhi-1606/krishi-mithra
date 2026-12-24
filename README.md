**Krishi Mithra – Your Digital Farming Companion**

Krishi Mithra is an AI-powered agriculture platform designed to make farming a little easier and smarter. It brings useful farming information and tools together in one place so that farmers can make better decisions about their crops, water, weather, and market prices.

The idea behind this project is simple: farmers should be able to access important agricultural information without having to search through multiple platforms.

Our goal is to build a digital companion that helps farmers stay informed, understand problems on their farms, and make more confident farming decisions.

**Why We Built Krishi Mithra**

Farmers face many challenges every day. Unpredictable weather, crop diseases, changing market prices, water availability, and difficulty finding information about government schemes can all affect their farming decisions.

We wanted to bring solutions to these problems into a single platform.

With Krishi Mithra, farmers can explore different farming-related services, get useful information, and access tools that can support their day-to-day agricultural activities.

**What Can You Do With Krishi Mithra?**

Here are some of the main features we are working on:

- **Bhumi – AI Farming Assistant:** A chat-based assistant that helps farmers with common agriculture-related questions.
- **Weather Updates:** Check weather information and alerts that can help farmers plan their activities.
- **Market Prices:** Explore crop prices and compare available market information for crops such as rice, cotton, and maize.
- **Crop Health Monitoring:** View crop health information and explore disease detection features.
- **Pest Analysis:** Get information related to possible pest problems and suggested actions.
- **Water Management:** Access water-related information, risk monitoring, and dam release simulation features.
- **Crop Calendar:** Keep track of important farming activities and crop growth stages.
- **Government Schemes:** Explore information about agricultural schemes and support available to farmers.
- **Farm Inputs:** Find information related to seeds, soil analysis, fertilizers, and pest control.
- **Alerts and Notifications:** Stay updated with important farming-related information.

**Technologies We Used**

We used different technologies to build the frontend and backend of the platform.

| Part | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Maps | Leaflet, React Leaflet |
| Icons | Lucide React |
| Backend | Python, FastAPI |
| API Validation | Pydantic |
| HTTP Requests | HTTPX |
| Database Support | MongoDB, Motor |

**How the Project Works**

Krishi Mithra has two main parts:

**1. Frontend**

The frontend is what users interact with. It provides the dashboard, different farming tools, charts, maps, and other features. We built it using React and TypeScript.

**2. Backend**

The backend handles API requests and processes the information required by the frontend. We used FastAPI to create separate API routes for services such as weather, crop health, market prices, water management, and more.

The frontend communicates with the backend through REST APIs.

```text
             Farmer
                |
                v
        React Frontend
                |
                v
          REST APIs
                |
                v
         FastAPI Backend
                |
       -------------------
       |        |        |
     Weather  Crops    Market
       |        |        |
       -------------------
                |
                v
         Response to UI
```

**Project Structure**

```text
krishi-mithra/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── services/
│   │   └── main.py
│   └── requirements.txt
│
└── README.md
```

**Getting Started
**
Want to run the project on your local machine? Follow these steps.

### Prerequisites

Make sure you have installed:

- Node.js and npm
- Python 3.10 or later
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/samhi-1606/krishi-mithra.git
cd krishi-mithra
```

### 2. Set Up the Backend

Open a terminal and run:

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The backend should now be available at:

`http://localhost:8000`

You can explore the API documentation at:

`http://localhost:8000/docs`

### 3. Set Up the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at:

`http://localhost:5173`

## ⚙️ Environment Variables

Some services may require environment variables to work properly.

Create a `.env` file using the provided `.env.example` as a reference.

```env
MONGODB_URI=mongodb://localhost:27017/krishi_mithra
LLM_API_KEY=
OPEN_METEO_BASE_URL=https://api.open-meteo.com/v1
```

Add the required API keys and configuration values when setting up the corresponding services.

**Backend API Modules**

The backend is divided into different API modules to keep the project organized.

| Module | Purpose |
|---|---|
| Bhumi | Farming assistant and chat history |
| Weather | Weather information and alerts |
| Market Prices | Crop prices and market trends |
| Crop Health | Crop health analysis |
| Pest | Pest-related analysis |
| Water | Water availability and risk information |
| Crop Calendar | Crop activity schedules |
| Schemes | Government agriculture schemes |
| Farm Inputs | Seeds, soil, fertilizers, and pest control |
| Farmer | Farmer profiles and related information |
| Alerts | Farming notifications |

**Current Project Status**

Krishi Mithra is a work in progress. Some features currently use sample or demo data while we continue developing the platform.

For example:

- Market prices and trends currently use predefined sample data.
- Crop scanning and pest analysis include simulated results.
- The Bhumi assistant currently has a basic response mechanism; full LLM integration is still a work in progress.
- Weather information uses Open-Meteo with fallback data when the external service is unavailable.

We are continuing to improve these features and work towards making the platform more useful and reliable.

**What's Next?**

There is still a lot we would like to improve in Krishi Mithra. Some of our planned enhancements include:

- Improving the AI farming assistant with better agriculture-specific responses.
- Adding more reliable real-time market information.
- Improving crop disease detection and analysis.
- Expanding weather and water monitoring capabilities.
- Connecting more agricultural data sources.
- Making the platform easier to use for farmers with different levels of technical knowledge.

**Our Vision**

We believe technology can make a real difference in agriculture when it is designed around the needs of farmers.

Krishi Mithra is our attempt to bring useful digital tools, agricultural information, and smarter decision-making together in one place.

**Krishi Mithra – Growing Smarter, Farming Better.** 🌾

