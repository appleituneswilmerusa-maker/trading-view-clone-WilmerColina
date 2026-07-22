# TradingView Clone

A full-stack stock market trading platform inspired by TradingView. Built with Spring Boot (backend) and React + Vite (frontend), featuring real-time price updates, interactive candlestick charts, portfolio management, watchlists, price alerts, and market news.

> Built as a fintech portfolio project by [Shubham Gupta](https://github.com/shubhamgupta0258) and [Prince Kumar](https://github.com/princekumar284)

---

## Live Demo

> Coming soon — will be deployed on Railway (backend) + Vercel (frontend)

---

## Features

- **User Authentication** — Register, Login, Logout with JWT-based security
- **JWT Access + Refresh Token** — Short-lived access token (15 min) + long-lived refresh token (7 days) stored as HTTP-only cookie
- **Candlestick Charts** — Interactive OHLCV charts using lightweight-charts library (TradingView)
- **Real-Time Price Updates** — Live price streaming via WebSocket
- **Symbol Search** — Browse and search stock/crypto symbols
- **Watchlist** — Add/remove symbols to personal watchlist
- **Paper Trading** — Buy and sell stocks with a virtual portfolio
- **Portfolio Dashboard** — View current holdings, P&L, and trade history
- **Price Alerts** — Set price alerts that trigger when a symbol crosses a target price
- **Market News** — Latest financial news powered by Finnhub API
- **Bollinger Bands** — Technical indicator overlay on charts
- **Rounded Candle Series** — Custom rounded candlestick series renderer

---

## Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot 3.5 | Backend framework |
| Spring Security | Authentication & authorization |
| JWT (JJWT) | Access token + refresh token |
| PostgreSQL | Primary relational database |
| Redis | Refresh token session storage |
| Flyway | Database migration management |
| Lombok | Boilerplate reduction (@Data, @Builder, etc.) |
| Maven | Build tool |
| Docker | Local PostgreSQL & Redis containers |

### Frontend
| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| Vite | Build tool and dev server |
| Axios | HTTP client (with credentials support) |
| lightweight-charts | TradingView charting library |
| React Router | Client-side routing |

### External APIs
| API | Purpose |
|---|---|
| Finnhub | Real-time stock prices, symbols, and news |
| Alpha Vantage | Historical OHLCV candle data |

---

## Project Structure

```
trading-view-clone/
├── trading-backend/          # Spring Boot application
│   ├── src/main/java/com/tradingapp/
│   │   ├── controller/       # REST API endpoints
│   │   ├── service/          # Business logic
│   │   ├── model/            # JPA entities
│   │   ├── repository/       # Spring Data JPA repos
│   │   ├── security/         # JWT filter, UserDetails
│   │   ├── dto/              # Request/Response objects
│   │   ├── config/           # Security, WebSocket config
│   │   └── exception/        # Global exception handler
│   ├── src/main/resources/
│   │   ├── application.yaml
│   │   └── db/migration/     # Flyway SQL migrations (V1, V2, V3...)
│   ├── .env                  # Local env variables (NOT committed)
│   └── run.ps1               # PowerShell script to load .env and start backend
│
└── trading-frontend/         # React + Vite application
    ├── src/
    │   ├── pages/            # LoginPage, RegisterPage, ChartPage, PortfolioPage
    │   ├── components/       # NewsFeed and other reusable components
    │   ├── context/          # AuthContext (global auth state)
    │   ├── api/              # Axios API functions (authApi.js etc.)
    │   └── utils/            # Chart primitives (Bollinger Bands, Rounded Candles)
    └── vite.config.js
```

---

## API Endpoints

### Auth — `/api/auth`
| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register new user |
| POST | `/login` | Login, returns access token + sets refresh cookie |
| POST | `/refresh` | Get new access token using refresh cookie |
| POST | `/logout` | Invalidate refresh token from Redis |

### Symbols — `/api/symbols`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | List all available symbols |

### Candles — `/api/candles`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/{symbol}` | Get OHLCV candle data for a symbol |

### Watchlist — `/api/watchlist`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Get user's watchlist |
| POST | `/` | Add symbol to watchlist |
| DELETE | `/{symbol}` | Remove symbol from watchlist |

### Portfolio — `/api/portfolio`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Get portfolio summary and holdings |

### Trades — `/api/trades`
| Method | Endpoint | Description |
|---|---|---|
| POST | `/buy` | Buy a stock |
| POST | `/sell` | Sell a stock |
| GET | `/history` | Get trade history |

### Alerts — `/api/alerts`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Get user's price alerts |
| POST | `/` | Create a new price alert |
| DELETE | `/{id}` | Delete an alert |

### News — `/api/news`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/{symbol}` | Get latest news for a symbol |

---

## Local Setup

### Prerequisites
- Java 17+
- Node.js 18+
- Docker Desktop
- Maven (or use the included `mvnw` wrapper)

### 1. Clone the repository
```bash
git clone https://github.com/shubhamgupta0258/trading-view-clone.git
cd trading-view-clone
```

### 2. Start Docker containers (PostgreSQL + Redis)
```bash
docker run -d --name trading-postgres \
  -e POSTGRES_DB=tradingdb \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 postgres:15

docker run -d --name trading-redis \
  -p 6379:6379 redis:7
```

### 3. Configure environment variables
Create a `.env` file inside `trading-backend/`:
```env
JWT_SECRET=your_jwt_secret_here
FINNHUB_API_KEY=your_finnhub_api_key
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
```

> Get free API keys from [Finnhub](https://finnhub.io) and [Alpha Vantage](https://www.alphavantage.co)

### 4. Run the backend
```powershell
cd trading-backend
.\run.ps1
```
Backend starts at `http://localhost:8080`

### 5. Run the frontend
```bash
cd trading-frontend
npm install
npm run dev
```
Frontend starts at `http://localhost:5173`

---

## Security Design

- `.env` file is in `.gitignore` and is **never committed to GitHub**
- Refresh token is stored as an **HTTP-only cookie** (not accessible by JavaScript — XSS safe)
- Passwords are hashed with **BCrypt** before storing in the database
- Access tokens expire in **15 minutes**; refresh tokens expire in **7 days** (stored in Redis)
- All protected routes require a valid `Authorization: Bearer <token>` header

---

## Environment Variables Reference

| Variable | Description |
|---|---|
| `JWT_SECRET` | Secret key for signing JWT tokens |
| `FINNHUB_API_KEY` | API key for Finnhub (real-time prices + news) |
| `ALPHA_VANTAGE_API_KEY` | API key for Alpha Vantage (historical candle data) |

---

## License

MIT
