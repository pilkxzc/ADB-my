# Browser Manager - Multi-Profile Browser Automation Platform

A production-grade, compliant multi-profile browser manager built with Python that isolates sessions per profile, persists cookies/localStorage, manages proxies, and provides automation capabilities. Built with **no fingerprint spoofing** or undetection features - fully compliant with website terms of service.

## 🚀 Features

### Core Capabilities
- **Multi-Profile Management**: Create, clone, archive, and manage isolated browser profiles
- **Session Persistence**: Automatic save/restore of cookies, localStorage, and permissions
- **Proxy Integration**: Per-profile HTTP/SOCKS5 proxy support with health monitoring
- **Script Automation**: Python-based automation scripts with scheduling
- **Security First**: JWT authentication, role-based access, encryption at rest
- **Modern UI**: Clean web interface with real-time updates via WebSocket
- **Compliance**: No fingerprint spoofing - uses only documented browser APIs

### Technology Stack
- **Backend**: FastAPI + SQLModel + SQLite
- **Browser**: Playwright (Chromium + Firefox)
- **Security**: bcrypt + JWT + Fernet encryption
- **Database**: SQLite with Alembic migrations
- **Frontend**: Modern web UI (planned PySide6 desktop app)
- **Automation**: Cron-based scheduling with APScheduler

## 📋 Requirements

- Python 3.11+
- Node.js (for Playwright browser installation)
- SQLite

## 🛠️ Installation

### 1. Clone and Setup

```bash
git clone <repository-url>
cd browser-manager
python -m pip install -r requirements.txt
```

### 2. Install Playwright Browsers

```bash
playwright install chromium firefox
# Optional: Install system dependencies
playwright install-deps
```

### 3. Environment Configuration

```bash
cp env.example .env
# Edit .env with your settings
```

**Important Security Settings:**
```bash
# Generate secure keys for production
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
# Use output for ENCRYPTION_KEY in .env

# Generate JWT secret
python -c "import secrets; print(secrets.token_urlsafe(32))"
# Use output for JWT_SECRET_KEY in .env
```

### 4. Database Setup

```bash
# Run migrations
alembic upgrade head

# Create admin user (development)
python scripts/create_admin.py --email admin@example.com --password admin123
```

### 5. Run Application

```bash
# Development mode
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

# Production mode
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

Access the application at `http://localhost:8000`

## 📚 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure_password",
  "role": "user"
}
```

#### Login
```http
POST /auth/token
Content-Type: application/x-www-form-urlencoded

username=user@example.com&password=secure_password
```

#### Get Current User
```http
GET /auth/me
Authorization: Bearer <token>
```

### Profile Management

#### Create Profile
```http
POST /profiles/
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Marketing Profile",
  "tags": "marketing,social",
  "browser": "chromium",
  "timezone": "America/New_York",
  "language": "en-US",
  "notes": "Profile for marketing campaigns",
  "startup_urls": ["https://example.com"],
  "proxy_id": 1
}
```

#### List Profiles
```http
GET /profiles/?skip=0&limit=10&tags=marketing
Authorization: Bearer <token>
```

#### Clone Profile
```http
POST /profiles/{profile_id}/clone
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Marketing Profile Copy"
}
```

#### Export Profile
```http
POST /profiles/{profile_id}/export
Authorization: Bearer <token>
```

#### Import Profile
```http
POST /profiles/import
Authorization: Bearer <token>
Content-Type: multipart/form-data

file=@profile_export.zip
```

### Proxy Management

#### Create Proxy
```http
POST /proxies/
Authorization: Bearer <token>
Content-Type: application/json

{
  "label": "US Proxy Server",
  "type": "http",
  "host": "proxy.example.com",
  "port": 8080,
  "username": "user",
  "password": "pass"
}
```

#### Test Proxy
```http
POST /proxies/{proxy_id}/test
Authorization: Bearer <token>
```

#### Test All Proxies
```http
POST /proxies/test-all
Authorization: Bearer <token>
```

### Script Management

#### Create Script
```http
POST /scripts/
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Login Automation",
  "description": "Automated login flow",
  "code": "from playwright.async_api import async_playwright\n\nasync def run(page):\n    await page.goto('https://example.com/login')\n    await page.fill('#email', 'user@example.com')\n    await page.fill('#password', 'password')\n    await page.click('#login-btn')",
  "default_timeout_ms": 30000,
  "tags": "login,automation"
}
```

#### Validate Script
```http
POST /scripts/{script_id}/validate
Authorization: Bearer <token>
```

#### Validate Code (without saving)
```http
POST /scripts/validate-code
Authorization: Bearer <token>
Content-Type: application/json

{
  "code": "print('Hello, World!')"
}
```

### Run Management

#### Create Run
```http
POST /runs/
Authorization: Bearer <token>
Content-Type: application/json

{
  "script_id": 1,
  "profile_id": 1
}
```

#### Get Run Logs
```http
GET /runs/{run_id}/logs
Authorization: Bearer <token>
```

#### Cancel Run
```http
PUT /runs/{run_id}/cancel
Authorization: Bearer <token>
```

#### Stream Live Logs (WebSocket)
```javascript
const ws = new WebSocket('ws://localhost:8000/runs/1/stream');
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(data);
};
```

## 🗃️ Database Schema

### Core Models

```python
# User Model
class User(TimestampMixin, table=True):
    id: Optional[int] = Field(primary_key=True)
    email: str = Field(unique=True, index=True)
    password_hash: str
    role: UserRole = Field(default=UserRole.USER)
    is_active: bool = Field(default=True)

# Profile Model
class Profile(TimestampMixin, table=True):
    id: Optional[int] = Field(primary_key=True)
    name: str = Field(index=True)
    tags: str = Field(default="")
    browser: BrowserType = Field(default=BrowserType.CHROMIUM)
    timezone: str = Field(default="UTC")
    language: str = Field(default="en-US")
    notes_encrypted: Optional[str] = None
    storage_path: str
    startup_urls: str = Field(default="")
    is_archived: bool = Field(default=False)
    owner_id: int = Field(foreign_key="user.id")
    proxy_id: Optional[int] = Field(foreign_key="proxy.id")

# Proxy Model
class Proxy(TimestampMixin, table=True):
    id: Optional[int] = Field(primary_key=True)
    label: str = Field(index=True)
    type: ProxyType
    host: str
    port: int
    username: Optional[str] = None
    password_encrypted: Optional[str] = None
    last_latency_ms: Optional[int] = None
    last_ok: Optional[datetime] = None
    is_active: bool = Field(default=True)

# Script Model
class Script(TimestampMixin, table=True):
    id: Optional[int] = Field(primary_key=True)
    name: str = Field(index=True)
    description: Optional[str] = None
    code: str
    default_timeout_ms: int = Field(default=30000)
    tags: str = Field(default="")
    is_active: bool = Field(default=True)

# Run Model
class Run(TimestampMixin, table=True):
    id: Optional[int] = Field(primary_key=True)
    started_at: datetime = Field(default_factory=datetime.utcnow)
    ended_at: Optional[datetime] = None
    status: RunStatus = Field(default=RunStatus.PENDING)
    log_path: Optional[str] = None
    stdout_tail: Optional[str] = None
    error_message: Optional[str] = None
    script_id: int = Field(foreign_key="script.id")
    profile_id: int = Field(foreign_key="profile.id")
```

## 🔒 Security Features

### Authentication & Authorization
- **JWT Tokens**: Secure stateless authentication
- **Role-Based Access**: Admin and user roles
- **Password Hashing**: bcrypt with salt
- **Token Expiration**: Configurable token lifetime

### Data Protection
- **Encryption at Rest**: Fernet encryption for sensitive data
- **Encrypted Fields**: 
  - Profile notes
  - Proxy passwords
  - Any user-defined sensitive data
- **Secure Key Management**: Environment-based key configuration

### Compliance
- **No Fingerprint Spoofing**: Uses only documented browser APIs
- **Transparent Operation**: All browser actions are visible
- **User Consent**: Geolocation and permissions require explicit user action
- **Audit Trail**: Comprehensive logging of all actions

## 📁 Project Structure

```
browser-manager/
├── app/
│   ├── api/                    # API route handlers
│   │   ├── auth.py            # Authentication endpoints
│   │   ├── profiles.py        # Profile management
│   │   ├── proxies.py         # Proxy management
│   │   ├── scripts.py         # Script management
│   │   ├── runs.py            # Run management
│   │   └── schedules.py       # Schedule management
│   ├── core/                  # Core services
│   │   ├── config.py          # Configuration management
│   │   ├── security.py        # Authentication/authorization
│   │   └── encryption.py      # Data encryption
│   ├── db/                    # Database layer
│   │   ├── database.py        # Database connection
│   │   └── models.py          # SQLModel definitions
│   ├── services/              # Business logic services
│   │   ├── browser.py         # Playwright browser management
│   │   ├── scheduler.py       # Script scheduling
│   │   └── notifications.py   # Email notifications
│   ├── gui/                   # PySide6 desktop application
│   │   ├── main.py           # Main window
│   │   ├── widgets/          # Custom widgets
│   │   └── styles/           # UI themes
│   ├── scripts/              # Sample automation scripts
│   │   ├── login_example.py
│   │   ├── monitor_price.py
│   │   └── form_submit.py
│   └── tests/                # Test suite
│       ├── test_api/
│       ├── test_services/
│       └── fixtures/
├── alembic/                  # Database migrations
├── docker/                   # Docker configuration
├── docs/                     # Additional documentation
└── scripts/                  # Utility scripts
```

## 🐳 Docker Deployment

### Build and Run

```bash
# Build image
docker build -t browser-manager .

# Run with docker-compose
docker-compose up -d
```

### Docker Compose Configuration

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=sqlite:///./data/browser_manager.db
      - SECRET_KEY=${SECRET_KEY}
      - JWT_SECRET_KEY=${JWT_SECRET_KEY}
      - ENCRYPTION_KEY=${ENCRYPTION_KEY}
    volumes:
      - ./data:/app/data
      - ./browser_profiles:/app/browser_profiles
      - ./logs:/app/logs
    restart: unless-stopped
```

## 📦 Packaging

### PyInstaller Build

```bash
# Install build dependencies
pip install pyinstaller

# Build standalone executable
pyinstaller browser_manager.spec

# Output in dist/ directory
```

### Distribution

The application can be distributed as:
- **Standalone executable**: Single file with all dependencies
- **Docker container**: For server deployment
- **Python package**: For development/integration

## 🧪 Testing

### Run Tests

```bash
# Unit tests
pytest app/tests/

# API tests
pytest app/tests/test_api/

# Browser automation tests
pytest app/tests/test_services/test_browser.py

# Coverage report
pytest --cov=app --cov-report=html
```

### Test Configuration

```python
# pytest.ini
[tool:pytest]
testpaths = app/tests
python_files = test_*.py
python_functions = test_*
addopts = --strict-markers -v
markers =
    unit: Unit tests
    integration: Integration tests
    browser: Browser automation tests
    slow: Slow running tests
```

## 🔧 Development

### Setup Development Environment

```bash
# Install development dependencies
pip install -r requirements.txt

# Install pre-commit hooks
pre-commit install

# Run linting
ruff check app/
mypy app/

# Format code
ruff format app/
```

### Environment Variables

Key environment variables for development:

```bash
# Development settings
APP_ENV=development
APP_DEBUG=true
LOG_LEVEL=DEBUG

# Database
DATABASE_URL=sqlite:///./browser_manager_dev.db

# Browser settings
BROWSER_HEADLESS=false  # Show browser windows during development
```

## 📋 Sample Scripts

### Login Automation Example

```python
"""
Sample login automation script
"""
from playwright.async_api import Page

async def run(page: Page) -> None:
    """Automated login flow."""
    # Navigate to login page
    await page.goto("https://example.com/login")
    
    # Fill credentials
    await page.fill("#email", "user@example.com")
    await page.fill("#password", "password123")
    
    # Submit form
    await page.click("#login-button")
    
    # Wait for redirect
    await page.wait_for_url("**/dashboard")
    
    print("Login successful!")
```

### Price Monitoring Example

```python
"""
Price monitoring script with CSV output
"""
import csv
from datetime import datetime
from playwright.async_api import Page

async def run(page: Page) -> None:
    """Monitor product price and save to CSV."""
    await page.goto("https://example-store.com/product/123")
    
    # Extract price
    price_element = await page.locator(".price").text_content()
    price = float(price_element.replace("$", "").replace(",", ""))
    
    # Save to CSV
    with open("price_history.csv", "a", newline="") as csvfile:
        writer = csv.writer(csvfile)
        writer.writerow([datetime.now().isoformat(), price])
    
    # Check threshold
    if price < 100.00:
        print(f"ALERT: Price dropped to ${price}")
```

## 🚨 Security Considerations

### Production Deployment

1. **Environment Variables**: Use secure key management
2. **HTTPS**: Always use HTTPS in production
3. **Database**: Consider PostgreSQL for production
4. **Backup**: Regular database and profile backups
5. **Monitoring**: Implement logging and monitoring
6. **Updates**: Keep dependencies updated

### Security Best Practices

1. **Key Rotation**: Regularly rotate encryption keys
2. **Access Control**: Implement least privilege access
3. **Audit Logging**: Monitor all user actions
4. **Input Validation**: Validate all user inputs
5. **Rate Limiting**: Implement API rate limiting

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Follow code style guidelines
4. Add tests for new features
5. Submit a pull request

### Code Style

- Use `ruff` for linting and formatting
- Follow Python type hints
- Document all public functions
- Write comprehensive tests

## 📄 License

MIT License - see LICENSE file for details.

## 🆘 Support

- **Documentation**: Check the `/docs` directory for detailed guides
- **Issues**: Report bugs via GitHub issues
- **Discussions**: Use GitHub discussions for questions

## ⚠️ Compliance Notice

This software is designed to be fully compliant with website terms of service:

- **No Fingerprint Spoofing**: Uses standard browser APIs only
- **No Stealth Mode**: All automation is transparent
- **Respectful Automation**: Follows robots.txt and rate limits
- **User Responsibility**: Users must comply with target site terms

Always review and comply with the terms of service of websites you interact with.