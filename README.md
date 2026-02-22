# SMS Interceptor Server

Complete server setup for Android SMS Interceptor Lsposed Module.

## Features

- **Real-time SMS interception** via Socket.IO
- **Device registration** and authentication
- **REST API** for SMS data management
- **Health monitoring** and device status
- **Auto-cleanup** of old data
- **Railway.app** ready deployment

## Quick Start

### Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Or production
npm start
```

### Railway Deployment

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login to Railway
railway login

# Deploy to Railway
npm run deploy
# or
railway up
```

## API Endpoints

### POST `/register`
Register a new device
```json
{
  "key": "your_api_key"
}
```

### POST `/send`
Receive SMS data from Android app
```json
{
  "deviceId": "device_123",
  "phoneNumber": "+1234567890",
  "message": "Hello World",
  "sender": "Bank",
  "timestamp": "2024-01-01T12:00:00Z"
}
```

### GET `/sms-data`
Get all SMS data (optional: filter by deviceId)
```
GET /sms-data?deviceId=device_123
```

### GET `/devices`
Get list of all registered devices

### GET `/health`
Server health check

## Socket.IO Events

### Client to Server
- `authenticate` - Device authentication
- `heartbeat` - Keep-alive signal

### Server to Client
- `connected` - Connection confirmation
- `authenticated` - Authentication result
- `heartbeat_response` - Heartbeat reply
- `sms_received` - New SMS notification

## Environment Variables

- `PORT` - Server port (default: 3000)

## Railway Setup

1. **Create Railway Account**: [railway.app](https://railway.app)
2. **Install CLI**: `npm install -g @railway/cli`
3. **Login**: `railway login`
4. **Initialize Project**: `railway init`
5. **Deploy**: `railway up`

Your server will be available at: `https://your-project-name.up.railway.app`

## Android App Configuration

After deployment, update the server URL in your Android app:

```java
// In HttpServerService.smali
String serverUrl = "https://your-project-name.up.railway.app";
```

## Monitoring

- **Health Check**: `https://your-domain.up.railway.app/health`
- **SMS Data**: `https://your-domain.up.railway.app/sms-data`
- **Devices**: `https://your-domain.up.railway.app/devices`

## Security Notes

- Use HTTPS in production (Railway provides this automatically)
- Implement proper API key validation
- Consider rate limiting for production
- Use database instead of in-memory storage for production

## License

MIT License
