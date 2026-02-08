# ResQConnect – Emergency Care System
## System Design Document
> This design document was generated and refined using Kiro AI based on the ResQConnect project concept.

---

## 1. System Architecture Overview

ResQConnect follows a microservices-based architecture with real-time communication capabilities. The system consists of three client applications (Patient Mobile App, Driver Mobile App, Hospital Web Portal) communicating with a centralized backend server infrastructure.

### 1.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Client Layer                                │
├─────────────────┬─────────────────┬─────────────────────────────────┤
│  Patient App    │   Driver App    │    Hospital Portal              │
│   (Flutter)     │   (Flutter)     │     (React.js)                  │
└────────┬────────┴────────┬────────┴────────┬────────────────────────┘
         │                 │                 │
         │                 │                 │
         └─────────────────┼─────────────────┘
                           │
                    HTTPS/WSS (Socket.io)
                           │
┌──────────────────────────┴──────────────────────────────────────────┐
│                      API Gateway Layer                              │
│                    (Load Balancer + SSL)                            │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
┌──────────────────────────┴──────────────────────────────────────────┐
│                    Backend Server Layer                             │
│                   (Node.js + Express.js)                            │
├──────────────┬──────────────┬──────────────┬────────────────────────┤
│ Auth Service │ Emergency    │ Routing      │ Notification           │
│              │ Service      │ Service      │ Service                │
└──────┬───────┴──────┬───────┴──────┬───────┴──────┬─────────────────┘
       │              │              │              │
       └──────────────┼──────────────┼──────────────┘
                      │              │
┌─────────────────────┴──────────────┴────────────────────────────────┐
│                      Data Layer                                     │
├─────────────────┬─────────────────┬─────────────────────────────────┤
│   MongoDB       │  Redis Cache    │   File Storage (S3/Cloud)       │
│   (Primary DB)  │  (Sessions)     │   (Medical Documents)           │
└─────────────────┴─────────────────┴─────────────────────────────────┘
                           │
┌──────────────────────────┴──────────────────────────────────────────┐
│                   External Services Layer                           │
├─────────────────┬─────────────────┬─────────────────────────────────┤
│ Google Maps API │  SMS Gateway    │   Push Notification Service     │
│ (Routing/Maps)  │  (Twilio)       │   (FCM/APNS)                    │
└─────────────────┴─────────────────┴─────────────────────────────────┘
```

### 1.2 Architecture Principles

- **Microservices**: Modular services for scalability and maintainability
- **Real-time Communication**: Socket.io for instant updates
- **RESTful APIs**: Standard HTTP methods for CRUD operations
- **Event-Driven**: Asynchronous processing for non-blocking operations
- **Cloud-Native**: Designed for cloud deployment and auto-scaling

---

## 2. High-Level Workflow

### 2.1 Emergency Request Flow

```
1. Patient presses SOS button in mobile app
2. App captures GPS location and patient medical profile
3. Emergency request sent to backend server via HTTPS
4. Server validates request and stores in MongoDB
5. AI routing service calculates nearest available ambulance
6. Emergency request dispatched to selected driver via Socket.io
7. Driver receives notification and accepts request
8. Real-time location tracking begins (both patient and driver)
9. Optimized route calculated using Google Maps API with traffic data
10. Hospital portal receives patient details and ETA
11. Continuous location updates via Socket.io to all parties
12. Driver arrives, updates status, and transports patient
13. Hospital receives final ETA updates and prepares resources
14. Trip completion and data archival
```

### 2.2 Real-Time Tracking Flow

```
Driver Location Update → Backend Server → Socket.io Broadcast
                              ↓
                    ┌─────────┼─────────┐
                    ↓         ↓         ↓
              Patient App  Hospital  Database
                          Portal    (History)
```

---

## 3. Component Design

### 3.1 Patient Mobile Application (Flutter)

#### 3.1.1 Architecture Pattern
- **Pattern**: BLoC (Business Logic Component)
- **State Management**: flutter_bloc
- **Navigation**: go_router

#### 3.1.2 Key Modules

**Authentication Module**
- Login/Registration screens
- Biometric authentication support
- JWT token management
- Session persistence

**Emergency Module**
- SOS button widget (always accessible)
- Emergency request creation
- Location services integration
- Medical profile quick access

**Tracking Module**
- Real-time map display (Google Maps Flutter)
- Ambulance location marker
- ETA calculation and display
- Route visualization

**Profile Module**
- Medical information management
- Emergency contacts
- Document upload/viewing
- Settings and preferences

**Communication Module**
- In-app calling (flutter_phone_direct_caller)
- Chat interface
- Push notifications (firebase_messaging)

#### 3.1.3 Key Dependencies
```yaml
dependencies:
  flutter_bloc: ^8.1.3
  google_maps_flutter: ^2.5.0
  geolocator: ^10.1.0
  socket_io_client: ^2.0.3
  dio: ^5.4.0
  firebase_messaging: ^14.7.9
  shared_preferences: ^2.2.2
  flutter_secure_storage: ^9.0.0
```


#### 3.1.4 Folder Structure
```
lib/
├── main.dart
├── app.dart
├── core/
│   ├── constants/
│   ├── utils/
│   ├── network/
│   └── theme/
├── data/
│   ├── models/
│   ├── repositories/
│   └── data_sources/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── use_cases/
├── presentation/
│   ├── blocs/
│   ├── screens/
│   └── widgets/
└── services/
    ├── location_service.dart
    ├── socket_service.dart
    └── notification_service.dart
```

### 3.2 Driver Mobile Application (Flutter)

#### 3.2.1 Architecture Pattern
- **Pattern**: BLoC (Business Logic Component)
- **State Management**: flutter_bloc
- **Background Services**: flutter_background_service

#### 3.2.2 Key Modules

**Request Management Module**
- Incoming request notifications
- Request acceptance/decline
- Queue management
- Patient information display

**Navigation Module**
- Turn-by-turn navigation
- Voice guidance
- Real-time traffic updates
- Alternative route suggestions
- Offline map support

**Location Tracking Module**
- Continuous GPS tracking
- Background location updates
- Battery optimization
- Location history

**Communication Module**
- Patient communication
- Hospital communication
- Status updates
- Emergency alerts

#### 3.2.3 Key Dependencies
```yaml
dependencies:
  flutter_bloc: ^8.1.3
  google_maps_flutter: ^2.5.0
  flutter_polyline_points: ^2.0.0
  geolocator: ^10.1.0
  socket_io_client: ^2.0.3
  flutter_background_service: ^5.0.5
  flutter_tts: ^3.8.3
  dio: ^5.4.0
  firebase_messaging: ^14.7.9
```


### 3.3 Hospital Web Portal (React.js)

#### 3.3.1 Architecture Pattern
- **Pattern**: Component-Based Architecture
- **State Management**: Redux Toolkit
- **Routing**: React Router v6

#### 3.3.2 Key Modules

**Dashboard Module**
- Real-time incoming ambulances display
- Patient information cards
- ETA tracking
- Critical alerts

**Patient Management Module**
- Patient details view
- Medical history access
- Document viewer
- Notes and annotations

**Resource Management Module**
- Bed availability tracking
- Equipment status
- Staff assignment
- Capacity management

**Analytics Module**
- Response time metrics
- Patient outcome statistics
- Performance dashboards
- Custom reports

**Communication Module**
- Driver chat interface
- Internal notifications
- Alert system
- Broadcast messages

#### 3.3.3 Key Dependencies
```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0",
    "@reduxjs/toolkit": "^2.0.1",
    "react-redux": "^9.0.4",
    "socket.io-client": "^4.6.1",
    "axios": "^1.6.2",
    "@mui/material": "^5.15.0",
    "@mui/x-data-grid": "^6.18.5",
    "react-google-maps": "^2.0.0",
    "recharts": "^2.10.3",
    "date-fns": "^3.0.6"
  }
}
```

#### 3.3.4 Folder Structure
```
src/
├── index.js
├── App.js
├── components/
│   ├── common/
│   ├── dashboard/
│   ├── patients/
│   └── resources/
├── features/
│   ├── auth/
│   ├── emergency/
│   ├── analytics/
│   └── communication/
├── store/
│   ├── slices/
│   └── store.js
├── services/
│   ├── api.js
│   ├── socket.js
│   └── auth.js
├── utils/
├── hooks/
└── assets/
```


### 3.4 Backend Server (Node.js + Express)

#### 3.4.1 Architecture Pattern
- **Pattern**: Microservices with API Gateway
- **Structure**: Layered Architecture (Controller → Service → Repository)
- **Communication**: REST APIs + WebSocket (Socket.io)

#### 3.4.2 Core Services

**Authentication Service**
```javascript
// Responsibilities:
- User registration and login
- JWT token generation and validation
- Password hashing (bcrypt)
- Role-based access control
- Session management
- Multi-factor authentication
```

**Emergency Service**
```javascript
// Responsibilities:
- Emergency request creation
- Request validation
- Ambulance assignment algorithm
- Status tracking
- Request history
- Emergency analytics
```

**Routing Service**
```javascript
// Responsibilities:
- Google Maps API integration
- Route optimization algorithm
- Real-time traffic data processing
- ETA calculation
- Alternative route generation
- Distance matrix computation
```

**Location Service**
```javascript
// Responsibilities:
- Real-time location tracking
- Geospatial queries (MongoDB)
- Location history storage
- Proximity calculations
- Geofencing
```

**Notification Service**
```javascript
// Responsibilities:
- Push notifications (FCM/APNS)
- SMS notifications (Twilio)
- Email notifications
- In-app notifications
- Notification templates
- Delivery tracking
```

**User Service**
```javascript
// Responsibilities:
- User profile management
- Medical information CRUD
- Emergency contacts management
- Document upload/retrieval
- User preferences
```

**Hospital Service**
```javascript
// Responsibilities:
- Hospital registration
- Resource management
- Capacity tracking
- Staff management
- Hospital analytics
```


#### 3.4.3 Folder Structure
```
backend/
├── src/
│   ├── config/
│   │   ├── database.js
│   │   ├── redis.js
│   │   └── socket.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── emergency.controller.js
│   │   ├── user.controller.js
│   │   └── hospital.controller.js
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── emergency.service.js
│   │   ├── routing.service.js
│   │   ├── location.service.js
│   │   └── notification.service.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Emergency.js
│   │   ├── Hospital.js
│   │   └── Location.js
│   ├── middleware/
│   │   ├── auth.middleware.js
│   │   ├── validation.middleware.js
│   │   └── error.middleware.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── emergency.routes.js
│   │   ├── user.routes.js
│   │   └── hospital.routes.js
│   ├── utils/
│   │   ├── logger.js
│   │   ├── helpers.js
│   │   └── constants.js
│   ├── validators/
│   └── socket/
│       ├── handlers/
│       └── events.js
├── tests/
├── package.json
└── server.js
```

#### 3.4.4 Key Dependencies
```json
{
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.3",
    "socket.io": "^4.6.1",
    "jsonwebtoken": "^9.0.2",
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.3.1",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "express-rate-limit": "^7.1.5",
    "joi": "^17.11.0",
    "axios": "^1.6.2",
    "redis": "^4.6.11",
    "winston": "^3.11.0",
    "multer": "^1.4.5-lts.1",
    "nodemailer": "^6.9.7",
    "twilio": "^4.19.3",
    "firebase-admin": "^12.0.0"
  }
}
```

---

## 4. Technology Stack

### 4.1 Frontend Technologies

**Patient & Driver Mobile Apps**
- **Framework**: Flutter 3.16+
- **Language**: Dart 3.2+
- **State Management**: flutter_bloc
- **Maps**: Google Maps Flutter SDK
- **Real-time**: Socket.io Client
- **HTTP Client**: Dio
- **Local Storage**: Shared Preferences, Secure Storage
- **Push Notifications**: Firebase Cloud Messaging

**Hospital Web Portal**
- **Framework**: React.js 18+
- **Language**: JavaScript (ES6+) / TypeScript
- **State Management**: Redux Toolkit
- **UI Library**: Material-UI (MUI)
- **Maps**: React Google Maps
- **Charts**: Recharts
- **HTTP Client**: Axios
- **Real-time**: Socket.io Client


### 4.2 Backend Technologies

**Server**
- **Runtime**: Node.js 20 LTS
- **Framework**: Express.js 4.18+
- **Language**: JavaScript (ES6+) / TypeScript
- **Real-time**: Socket.io 4.6+
- **API Documentation**: Swagger/OpenAPI

**Database**
- **Primary Database**: MongoDB 7.0+
- **ODM**: Mongoose 8.0+
- **Caching**: Redis 7.2+
- **Search**: MongoDB Atlas Search (optional)

**External Services**
- **Maps & Routing**: Google Maps API
  - Directions API
  - Distance Matrix API
  - Geocoding API
  - Places API
- **Push Notifications**: Firebase Cloud Messaging (FCM) / Apple Push Notification Service (APNS)
- **SMS**: Twilio
- **Email**: SendGrid / AWS SES
- **File Storage**: AWS S3 / Google Cloud Storage

### 4.3 DevOps & Infrastructure

**Cloud Platform**
- **Primary**: AWS / Google Cloud Platform / Azure
- **Container**: Docker
- **Orchestration**: Kubernetes (optional for large scale)
- **CI/CD**: GitHub Actions / GitLab CI

**Monitoring & Logging**
- **Application Monitoring**: New Relic / Datadog
- **Logging**: Winston + ELK Stack (Elasticsearch, Logstash, Kibana)
- **Error Tracking**: Sentry
- **Uptime Monitoring**: Pingdom / UptimeRobot

**Security**
- **SSL/TLS**: Let's Encrypt / AWS Certificate Manager
- **WAF**: AWS WAF / Cloudflare
- **DDoS Protection**: Cloudflare
- **Secrets Management**: AWS Secrets Manager / HashiCorp Vault

---

## 5. Data Flow

### 5.1 Emergency Request Data Flow

```
┌─────────────┐
│ Patient App │
└──────┬──────┘
       │ 1. SOS Button Press
       │ POST /api/emergency/create
       │ {location, patientId, medicalProfile}
       ↓
┌──────────────────┐
│  API Gateway     │
└──────┬───────────┘
       │ 2. Authenticate & Validate
       ↓
┌──────────────────┐
│ Emergency Service│
└──────┬───────────┘
       │ 3. Create Emergency Record
       ↓
┌──────────────────┐
│    MongoDB       │
└──────┬───────────┘
       │ 4. Find Nearest Ambulance
       ↓
┌──────────────────┐
│ Location Service │
└──────┬───────────┘
       │ 5. Calculate Route
       ↓
┌──────────────────┐
│ Routing Service  │
└──────┬───────────┘
       │ 6. Dispatch to Driver
       ↓
┌──────────────────┐
│   Socket.io      │
└──────┬───────────┘
       │ 7. Real-time Notification
       ↓
┌──────────────────┐
│   Driver App     │
└──────────────────┘
```


### 5.2 Real-Time Location Tracking Data Flow

```
┌──────────────┐
│  Driver App  │
└──────┬───────┘
       │ Every 5 seconds
       │ Socket.emit('location-update', {lat, lng, emergencyId})
       ↓
┌──────────────────┐
│   Socket.io      │
│   Server         │
└──────┬───────────┘
       │ Broadcast to subscribed clients
       ├─────────────┬─────────────┐
       ↓             ↓             ↓
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Patient  │  │ Hospital │  │ Database │
│   App    │  │  Portal  │  │ (History)│
└──────────┘  └──────────┘  └──────────┘
```

### 5.3 Hospital Notification Data Flow

```
┌──────────────┐
│  Driver App  │
└──────┬───────┘
       │ Accept Emergency Request
       │ POST /api/emergency/accept
       ↓
┌──────────────────┐
│ Emergency Service│
└──────┬───────────┘
       │ Update Status & Calculate ETA
       ├─────────────┬─────────────┐
       ↓             ↓             ↓
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Socket.io│  │ Push     │  │ Database │
│ (Portal) │  │ Notif.   │  │          │
└──────────┘  └──────────┘  └──────────┘
```

---

## 6. Database Design

### 6.1 MongoDB Collections

#### Users Collection
```javascript
{
  _id: ObjectId,
  email: String,
  password: String (hashed),
  role: String, // 'patient', 'driver', 'hospital_staff', 'admin'
  profile: {
    firstName: String,
    lastName: String,
    phone: String,
    dateOfBirth: Date,
    gender: String,
    profilePicture: String
  },
  medicalInfo: {
    bloodType: String,
    allergies: [String],
    chronicConditions: [String],
    medications: [String],
    emergencyContacts: [{
      name: String,
      relationship: String,
      phone: String,
      priority: Number
    }]
  },
  driverInfo: {
    licenseNumber: String,
    ambulanceId: ObjectId,
    status: String, // 'available', 'busy', 'offline'
    currentLocation: {
      type: {type: String, default: 'Point'},
      coordinates: [Number] // [longitude, latitude]
    }
  },
  createdAt: Date,
  updatedAt: Date
}
```

#### Emergencies Collection
```javascript
{
  _id: ObjectId,
  patientId: ObjectId,
  driverId: ObjectId,
  hospitalId: ObjectId,
  status: String, // 'pending', 'accepted', 'in_progress', 'completed', 'cancelled'
  priority: String, // 'critical', 'high', 'medium', 'low'
  location: {
    type: {type: String, default: 'Point'},
    coordinates: [Number],
    address: String
  },
  patientCondition: String,
  symptoms: [String],
  assignedAt: Date,
  acceptedAt: Date,
  arrivedAt: Date,
  completedAt: Date,
  estimatedArrival: Date,
  route: {
    distance: Number,
    duration: Number,
    polyline: String
  },
  notes: String,
  createdAt: Date,
  updatedAt: Date
}
```


#### Hospitals Collection
```javascript
{
  _id: ObjectId,
  name: String,
  location: {
    type: {type: String, default: 'Point'},
    coordinates: [Number],
    address: String,
    city: String,
    state: String,
    zipCode: String
  },
  contact: {
    phone: String,
    email: String,
    emergencyLine: String
  },
  resources: {
    totalBeds: Number,
    availableBeds: Number,
    icuBeds: Number,
    availableIcuBeds: Number,
    ventilators: Number,
    availableVentilators: Number
  },
  departments: [String],
  specializations: [String],
  status: String, // 'accepting', 'full', 'emergency_only'
  rating: Number,
  createdAt: Date,
  updatedAt: Date
}
```

#### LocationHistory Collection
```javascript
{
  _id: ObjectId,
  emergencyId: ObjectId,
  driverId: ObjectId,
  location: {
    type: {type: String, default: 'Point'},
    coordinates: [Number]
  },
  speed: Number,
  heading: Number,
  accuracy: Number,
  timestamp: Date
}
```

#### Notifications Collection
```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  type: String, // 'emergency', 'status_update', 'message', 'alert'
  title: String,
  message: String,
  data: Object,
  read: Boolean,
  sentAt: Date,
  readAt: Date
}
```

### 6.2 Indexes

```javascript
// Users Collection
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ role: 1 });
db.users.createIndex({ "driverInfo.currentLocation": "2dsphere" });

// Emergencies Collection
db.emergencies.createIndex({ patientId: 1 });
db.emergencies.createIndex({ driverId: 1 });
db.emergencies.createIndex({ hospitalId: 1 });
db.emergencies.createIndex({ status: 1 });
db.emergencies.createIndex({ createdAt: -1 });
db.emergencies.createIndex({ location: "2dsphere" });

// Hospitals Collection
db.hospitals.createIndex({ location: "2dsphere" });
db.hospitals.createIndex({ status: 1 });

// LocationHistory Collection
db.locationHistory.createIndex({ emergencyId: 1, timestamp: -1 });
db.locationHistory.createIndex({ location: "2dsphere" });
db.locationHistory.createIndex({ timestamp: 1 }, { expireAfterSeconds: 2592000 }); // 30 days TTL
```

---

## 7. API Design

### 7.1 RESTful API Endpoints

#### Authentication APIs
```
POST   /api/auth/register          - User registration
POST   /api/auth/login             - User login
POST   /api/auth/logout            - User logout
POST   /api/auth/refresh-token     - Refresh JWT token
POST   /api/auth/forgot-password   - Password reset request
POST   /api/auth/reset-password    - Reset password
```


#### Emergency APIs
```
POST   /api/emergency/create       - Create emergency request
GET    /api/emergency/:id          - Get emergency details
PUT    /api/emergency/:id/accept   - Driver accepts request
PUT    /api/emergency/:id/status   - Update emergency status
PUT    /api/emergency/:id/cancel   - Cancel emergency request
GET    /api/emergency/active       - Get active emergencies
GET    /api/emergency/history      - Get emergency history
POST   /api/emergency/:id/notes    - Add notes to emergency
```

#### User APIs
```
GET    /api/users/profile          - Get user profile
PUT    /api/users/profile          - Update user profile
PUT    /api/users/medical-info     - Update medical information
POST   /api/users/emergency-contact - Add emergency contact
DELETE /api/users/emergency-contact/:id - Remove emergency contact
POST   /api/users/upload-document  - Upload medical document
GET    /api/users/documents        - Get user documents
```

#### Driver APIs
```
PUT    /api/drivers/status         - Update driver status
PUT    /api/drivers/location       - Update driver location
GET    /api/drivers/nearby         - Get nearby drivers
GET    /api/drivers/requests       - Get pending requests
GET    /api/drivers/active-trip    - Get active trip details
POST   /api/drivers/complete-trip  - Complete trip
```

#### Hospital APIs
```
GET    /api/hospitals              - Get all hospitals
GET    /api/hospitals/:id          - Get hospital details
GET    /api/hospitals/nearby       - Get nearby hospitals
PUT    /api/hospitals/:id/resources - Update hospital resources
GET    /api/hospitals/:id/incoming - Get incoming ambulances
POST   /api/hospitals/:id/redirect - Redirect ambulance
```

#### Routing APIs
```
POST   /api/routing/calculate      - Calculate optimal route
POST   /api/routing/alternative    - Get alternative routes
GET    /api/routing/traffic        - Get traffic information
POST   /api/routing/eta            - Calculate ETA
```

### 7.2 WebSocket Events (Socket.io)

#### Client → Server Events
```javascript
// Driver events
'driver:connect'           - Driver connects
'driver:location-update'   - Driver location update
'driver:status-change'     - Driver status change

// Patient events
'patient:connect'          - Patient connects
'patient:track-ambulance'  - Subscribe to ambulance tracking

// Hospital events
'hospital:connect'         - Hospital connects
'hospital:subscribe'       - Subscribe to incoming ambulances
```

#### Server → Client Events
```javascript
// To Driver
'emergency:new-request'    - New emergency request
'emergency:cancelled'      - Emergency cancelled
'route:updated'            - Route updated

// To Patient
'ambulance:assigned'       - Ambulance assigned
'ambulance:location'       - Ambulance location update
'ambulance:eta-update'     - ETA updated
'ambulance:arrived'        - Ambulance arrived

// To Hospital
'ambulance:incoming'       - New incoming ambulance
'ambulance:eta-update'     - ETA updated
'ambulance:arrived'        - Ambulance arrived at hospital

// To All
'notification:new'         - New notification
'message:received'         - New message
```


---

## 8. Security Considerations

### 8.1 Authentication & Authorization

**JWT-Based Authentication**
```javascript
// Token Structure
{
  header: {
    alg: "HS256",
    typ: "JWT"
  },
  payload: {
    userId: "...",
    role: "patient|driver|hospital_staff|admin",
    iat: 1234567890,
    exp: 1234571490
  }
}

// Token Expiry
- Access Token: 15 minutes
- Refresh Token: 7 days
```

**Role-Based Access Control (RBAC)**
```javascript
const permissions = {
  patient: ['read:own-profile', 'create:emergency', 'read:own-emergency'],
  driver: ['read:own-profile', 'read:emergency-requests', 'update:emergency-status'],
  hospital_staff: ['read:hospital-data', 'read:incoming-ambulances', 'update:resources'],
  admin: ['*'] // All permissions
};
```

### 8.2 Data Security

**Encryption**
- **In Transit**: TLS 1.3 for all API communications
- **At Rest**: AES-256 encryption for sensitive data in MongoDB
- **Password Hashing**: bcrypt with salt rounds = 12

**Sensitive Data Protection**
```javascript
// Medical information encryption
const encryptedData = encrypt(medicalInfo, process.env.ENCRYPTION_KEY);

// PII (Personally Identifiable Information) masking in logs
logger.info(`User ${maskEmail(email)} logged in`);
```

### 8.3 API Security

**Rate Limiting**
```javascript
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP'
});

// Emergency endpoint - higher limit
const emergencyLimiter = rateLimit({
  windowMs: 1 * 60 * 1000,
  max: 10
});
```

**Input Validation**
```javascript
// Using Joi for request validation
const emergencySchema = Joi.object({
  location: Joi.object({
    latitude: Joi.number().min(-90).max(90).required(),
    longitude: Joi.number().min(-180).max(180).required()
  }).required(),
  patientId: Joi.string().required(),
  symptoms: Joi.array().items(Joi.string())
});
```

**CORS Configuration**
```javascript
const corsOptions = {
  origin: [
    'https://patient-app.resqconnect.com',
    'https://driver-app.resqconnect.com',
    'https://hospital.resqconnect.com'
  ],
  credentials: true,
  optionsSuccessStatus: 200
};
```

### 8.4 Security Headers

```javascript
// Using Helmet.js
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"]
    }
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
}));
```

### 8.5 Compliance

**HIPAA Compliance**
- Encrypted data transmission and storage
- Access logging and audit trails
- User authentication and authorization
- Data backup and disaster recovery
- Business Associate Agreements (BAA) with third parties

**GDPR Compliance**
- User consent management
- Right to access personal data
- Right to data portability
- Right to be forgotten
- Data breach notification procedures


---

## 9. Scalability and Reliability

### 9.1 Horizontal Scaling

**Load Balancing**
```
                    ┌─────────────┐
                    │   Nginx     │
                    │ Load Balancer│
                    └──────┬──────┘
                           │
        ┏━━━━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━━━━━┓
        ↓                  ↓                  ↓
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│  Node.js      │  │  Node.js      │  │  Node.js      │
│  Instance 1   │  │  Instance 2   │  │  Instance 3   │
└───────────────┘  └───────────────┘  └───────────────┘
```

**Auto-Scaling Configuration**
```yaml
# Kubernetes HPA (Horizontal Pod Autoscaler)
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: resqconnect-backend
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: resqconnect-backend
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 9.2 Database Scaling

**MongoDB Replica Set**
```
┌─────────────┐
│   Primary   │ ←─── Write Operations
└──────┬──────┘
       │ Replication
   ┌───┴───┐
   ↓       ↓
┌────────┐ ┌────────┐
│Secondary│ │Secondary│ ←─── Read Operations
└────────┘ └────────┘
```

**Sharding Strategy**
```javascript
// Shard by geographic region
sh.shardCollection("resqconnect.emergencies", {
  "location.coordinates": "2dsphere",
  "createdAt": 1
});

// Shard by user ID for user data
sh.shardCollection("resqconnect.users", {
  "_id": "hashed"
});
```

### 9.3 Caching Strategy

**Redis Caching Layers**
```javascript
// 1. Session Cache
const sessionCache = {
  key: `session:${userId}`,
  ttl: 900 // 15 minutes
};

// 2. User Profile Cache
const profileCache = {
  key: `profile:${userId}`,
  ttl: 3600 // 1 hour
};

// 3. Hospital Resources Cache
const hospitalCache = {
  key: `hospital:${hospitalId}:resources`,
  ttl: 300 // 5 minutes
};

// 4. Route Cache
const routeCache = {
  key: `route:${origin}:${destination}`,
  ttl: 600 // 10 minutes
};
```

**Cache Invalidation**
```javascript
// Invalidate on update
async function updateHospitalResources(hospitalId, resources) {
  await Hospital.updateOne({ _id: hospitalId }, { resources });
  await redis.del(`hospital:${hospitalId}:resources`);
  
  // Notify via Socket.io
  io.to(`hospital:${hospitalId}`).emit('resources:updated', resources);
}
```


### 9.4 High Availability

**Multi-Region Deployment**
```
Region 1 (US-East)          Region 2 (US-West)
┌─────────────────┐         ┌─────────────────┐
│  App Servers    │         │  App Servers    │
│  MongoDB        │ ←──────→│  MongoDB        │
│  Redis          │  Sync   │  Redis          │
└─────────────────┘         └─────────────────┘
```

**Failover Strategy**
```javascript
// Health check endpoint
app.get('/health', async (req, res) => {
  const checks = {
    database: await checkDatabase(),
    redis: await checkRedis(),
    externalAPIs: await checkExternalAPIs()
  };
  
  const isHealthy = Object.values(checks).every(check => check.status === 'ok');
  
  res.status(isHealthy ? 200 : 503).json({
    status: isHealthy ? 'healthy' : 'unhealthy',
    checks,
    timestamp: new Date()
  });
});
```

### 9.5 Message Queue for Async Processing

**Bull Queue (Redis-based)**
```javascript
const Queue = require('bull');

// Notification Queue
const notificationQueue = new Queue('notifications', {
  redis: { host: 'localhost', port: 6379 }
});

// Add job to queue
notificationQueue.add('send-push', {
  userId: '123',
  title: 'Ambulance Assigned',
  message: 'Your ambulance is on the way'
}, {
  attempts: 3,
  backoff: {
    type: 'exponential',
    delay: 2000
  }
});

// Process jobs
notificationQueue.process('send-push', async (job) => {
  await sendPushNotification(job.data);
});
```

### 9.6 Circuit Breaker Pattern

```javascript
const CircuitBreaker = require('opossum');

// Google Maps API circuit breaker
const options = {
  timeout: 3000,
  errorThresholdPercentage: 50,
  resetTimeout: 30000
};

const breaker = new CircuitBreaker(googleMapsAPI.getDirections, options);

breaker.fallback(() => ({
  error: 'Service temporarily unavailable',
  useCache: true
}));

breaker.on('open', () => {
  logger.error('Circuit breaker opened for Google Maps API');
});
```

### 9.7 Database Connection Pooling

```javascript
const mongoose = require('mongoose');

mongoose.connect(process.env.MONGODB_URI, {
  maxPoolSize: 50,
  minPoolSize: 10,
  socketTimeoutMS: 45000,
  serverSelectionTimeoutMS: 5000,
  family: 4
});
```

### 9.8 Monitoring and Alerting

**Application Metrics**
```javascript
const prometheus = require('prom-client');

// Custom metrics
const emergencyRequestCounter = new prometheus.Counter({
  name: 'emergency_requests_total',
  help: 'Total number of emergency requests'
});

const responseTimeHistogram = new prometheus.Histogram({
  name: 'emergency_response_time_seconds',
  help: 'Emergency response time in seconds',
  buckets: [60, 120, 180, 300, 600]
});

// Track metrics
emergencyRequestCounter.inc();
responseTimeHistogram.observe(responseTime);
```

**Alert Configuration**
```yaml
# Prometheus Alert Rules
groups:
  - name: resqconnect_alerts
    rules:
      - alert: HighResponseTime
        expr: emergency_response_time_seconds > 300
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High emergency response time"
          
      - alert: DatabaseDown
        expr: up{job="mongodb"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "MongoDB is down"
```


---

## 10. Performance Optimization

### 10.1 Frontend Optimization

**Mobile Apps (Flutter)**
```dart
// Lazy loading
class EmergencyHistoryScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: emergencies.length,
      itemBuilder: (context, index) {
        return EmergencyCard(emergency: emergencies[index]);
      },
    );
  }
}

// Image caching
CachedNetworkImage(
  imageUrl: profilePictureUrl,
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
  cacheManager: CustomCacheManager(),
);

// State management optimization
@override
bool shouldRebuild(EmergencyState old, EmergencyState current) {
  return old.status != current.status;
}
```

**Web Portal (React)**
```javascript
// Code splitting
const Dashboard = lazy(() => import('./components/Dashboard'));
const Analytics = lazy(() => import('./components/Analytics'));

// Memoization
const MemoizedPatientCard = React.memo(PatientCard, (prev, next) => {
  return prev.patient.id === next.patient.id && 
         prev.patient.eta === next.patient.eta;
});

// Virtual scrolling for large lists
import { FixedSizeList } from 'react-window';

<FixedSizeList
  height={600}
  itemCount={incomingAmbulances.length}
  itemSize={120}
  width="100%"
>
  {({ index, style }) => (
    <div style={style}>
      <AmbulanceCard ambulance={incomingAmbulances[index]} />
    </div>
  )}
</FixedSizeList>
```

### 10.2 Backend Optimization

**Database Query Optimization**
```javascript
// Use projection to limit fields
const user = await User.findById(userId)
  .select('profile medicalInfo')
  .lean(); // Convert to plain JavaScript object

// Aggregation pipeline for complex queries
const stats = await Emergency.aggregate([
  { $match: { status: 'completed', createdAt: { $gte: startDate } } },
  { $group: {
      _id: '$hospitalId',
      avgResponseTime: { $avg: '$responseTime' },
      totalEmergencies: { $sum: 1 }
    }
  },
  { $sort: { avgResponseTime: 1 } }
]);

// Batch operations
const bulkOps = locations.map(loc => ({
  insertOne: { document: loc }
}));
await LocationHistory.bulkWrite(bulkOps);
```

**API Response Compression**
```javascript
const compression = require('compression');

app.use(compression({
  filter: (req, res) => {
    if (req.headers['x-no-compression']) {
      return false;
    }
    return compression.filter(req, res);
  },
  level: 6
}));
```

### 10.3 Network Optimization

**WebSocket Connection Management**
```javascript
// Connection pooling
const io = require('socket.io')(server, {
  pingTimeout: 60000,
  pingInterval: 25000,
  transports: ['websocket', 'polling'],
  allowUpgrades: true
});

// Room-based broadcasting (more efficient)
io.to(`emergency:${emergencyId}`).emit('location-update', data);

// Binary data for location updates
socket.emit('location-update', Buffer.from([lat, lng, speed]));
```

**CDN for Static Assets**
```javascript
// Serve static files from CDN
const cdnUrl = 'https://cdn.resqconnect.com';

// In React
<img src={`${cdnUrl}/images/ambulance-icon.png`} alt="Ambulance" />
```

---

## 11. Disaster Recovery

### 11.1 Backup Strategy

**Automated Backups**
```bash
# MongoDB backup script (daily)
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
mongodump --uri="mongodb://..." --out="/backups/mongodb_$DATE"
aws s3 cp "/backups/mongodb_$DATE" "s3://resqconnect-backups/mongodb/$DATE" --recursive
```

**Backup Schedule**
- Full backup: Daily at 2 AM UTC
- Incremental backup: Every 6 hours
- Retention: 30 days for daily, 7 days for incremental
- Geographic replication: Backups stored in multiple regions

### 11.2 Recovery Procedures

**Recovery Time Objective (RTO)**: 15 minutes
**Recovery Point Objective (RPO)**: 1 hour

```javascript
// Automated recovery script
async function recoverFromBackup(backupTimestamp) {
  // 1. Stop application servers
  await stopApplicationServers();
  
  // 2. Restore database
  await restoreMongoDBBackup(backupTimestamp);
  
  // 3. Verify data integrity
  await verifyDataIntegrity();
  
  // 4. Restart services
  await startApplicationServers();
  
  // 5. Run health checks
  await runHealthChecks();
}
```


---

## 12. Testing Strategy

### 12.1 Unit Testing

**Backend (Jest)**
```javascript
// emergency.service.test.js
describe('EmergencyService', () => {
  describe('createEmergency', () => {
    it('should create emergency request with valid data', async () => {
      const emergencyData = {
        patientId: '123',
        location: { latitude: 40.7128, longitude: -74.0060 }
      };
      
      const result = await emergencyService.createEmergency(emergencyData);
      
      expect(result).toHaveProperty('_id');
      expect(result.status).toBe('pending');
    });
    
    it('should throw error with invalid location', async () => {
      const emergencyData = {
        patientId: '123',
        location: { latitude: 200, longitude: -74.0060 }
      };
      
      await expect(emergencyService.createEmergency(emergencyData))
        .rejects.toThrow('Invalid location coordinates');
    });
  });
});
```

**Frontend (Flutter)**
```dart
// emergency_bloc_test.dart
void main() {
  group('EmergencyBloc', () {
    late EmergencyBloc emergencyBloc;
    
    setUp(() {
      emergencyBloc = EmergencyBloc();
    });
    
    test('initial state is EmergencyInitial', () {
      expect(emergencyBloc.state, EmergencyInitial());
    });
    
    blocTest<EmergencyBloc, EmergencyState>(
      'emits [EmergencyLoading, EmergencyCreated] when CreateEmergency is added',
      build: () => emergencyBloc,
      act: (bloc) => bloc.add(CreateEmergency(location: testLocation)),
      expect: () => [
        EmergencyLoading(),
        EmergencyCreated(emergency: testEmergency),
      ],
    );
  });
}
```

### 12.2 Integration Testing

```javascript
// emergency.integration.test.js
describe('Emergency API Integration', () => {
  let authToken;
  
  beforeAll(async () => {
    // Setup test database
    await setupTestDatabase();
    // Login and get token
    authToken = await loginTestUser();
  });
  
  it('should create and retrieve emergency', async () => {
    // Create emergency
    const createResponse = await request(app)
      .post('/api/emergency/create')
      .set('Authorization', `Bearer ${authToken}`)
      .send(emergencyData)
      .expect(201);
    
    const emergencyId = createResponse.body._id;
    
    // Retrieve emergency
    const getResponse = await request(app)
      .get(`/api/emergency/${emergencyId}`)
      .set('Authorization', `Bearer ${authToken}`)
      .expect(200);
    
    expect(getResponse.body.patientId).toBe(emergencyData.patientId);
  });
});
```

### 12.3 End-to-End Testing

```javascript
// e2e/emergency-flow.spec.js (Cypress)
describe('Emergency Request Flow', () => {
  it('should complete full emergency flow', () => {
    // Patient creates emergency
    cy.visit('/patient-app');
    cy.get('[data-testid="sos-button"]').click();
    cy.get('[data-testid="confirm-emergency"]').click();
    
    // Verify emergency created
    cy.contains('Emergency request sent').should('be.visible');
    
    // Driver accepts emergency
    cy.visit('/driver-app');
    cy.get('[data-testid="accept-request"]').first().click();
    
    // Verify tracking started
    cy.get('[data-testid="navigation-map"]').should('be.visible');
    
    // Hospital receives notification
    cy.visit('/hospital-portal');
    cy.get('[data-testid="incoming-ambulances"]')
      .should('contain', 'Incoming Patient');
  });
});
```

### 12.4 Load Testing

```javascript
// load-test.js (Artillery)
config:
  target: 'https://api.resqconnect.com'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up"
    - duration: 300
      arrivalRate: 50
      name: "Sustained load"
    - duration: 120
      arrivalRate: 100
      name: "Peak load"
      
scenarios:
  - name: "Create Emergency"
    flow:
      - post:
          url: "/api/emergency/create"
          headers:
            Authorization: "Bearer {{ token }}"
          json:
            patientId: "{{ patientId }}"
            location:
              latitude: 40.7128
              longitude: -74.0060
```

---

## 13. Deployment Architecture

### 13.1 CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy ResQConnect

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: |
          npm install
          npm run test
          npm run test:integration
          
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker images
        run: |
          docker build -t resqconnect-backend:${{ github.sha }} ./backend
          docker push resqconnect-backend:${{ github.sha }}
          
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/backend \
            backend=resqconnect-backend:${{ github.sha }}
          kubectl rollout status deployment/backend
```


### 13.2 Docker Configuration

**Backend Dockerfile**
```dockerfile
FROM node:20-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s \
  CMD node healthcheck.js

# Start application
CMD ["node", "server.js"]
```

**Docker Compose (Development)**
```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongo:27017/resqconnect
      - REDIS_URL=redis://redis:6379
    depends_on:
      - mongo
      - redis
    volumes:
      - ./backend:/app
      - /app/node_modules
      
  mongo:
    image: mongo:7.0
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
      
  redis:
    image: redis:7.2-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
      
volumes:
  mongo-data:
  redis-data:
```

### 13.3 Kubernetes Deployment

**Backend Deployment**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resqconnect-backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: resqconnect-backend
  template:
    metadata:
      labels:
        app: resqconnect-backend
    spec:
      containers:
      - name: backend
        image: resqconnect-backend:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: resqconnect-secrets
              key: mongodb-uri
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: resqconnect-secrets
              key: jwt-secret
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: resqconnect-backend-service
spec:
  selector:
    app: resqconnect-backend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

---

## 14. Environment Configuration

### 14.1 Environment Variables

```bash
# .env.example

# Application
NODE_ENV=production
PORT=3000
API_VERSION=v1

# Database
MONGODB_URI=mongodb://localhost:27017/resqconnect
MONGODB_TEST_URI=mongodb://localhost:27017/resqconnect_test

# Redis
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=

# JWT
JWT_SECRET=your-secret-key-here
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Google Maps
GOOGLE_MAPS_API_KEY=your-google-maps-api-key

# Firebase
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_PRIVATE_KEY=your-private-key
FIREBASE_CLIENT_EMAIL=your-client-email

# Twilio
TWILIO_ACCOUNT_SID=your-account-sid
TWILIO_AUTH_TOKEN=your-auth-token
TWILIO_PHONE_NUMBER=+1234567890

# AWS S3
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_REGION=us-east-1
AWS_S3_BUCKET=resqconnect-documents

# Email
SENDGRID_API_KEY=your-sendgrid-api-key
FROM_EMAIL=noreply@resqconnect.com

# Monitoring
SENTRY_DSN=your-sentry-dsn
NEW_RELIC_LICENSE_KEY=your-new-relic-key

# CORS
ALLOWED_ORIGINS=https://patient-app.resqconnect.com,https://driver-app.resqconnect.com,https://hospital.resqconnect.com
```

---

## 15. Future Enhancements

### 15.1 AI/ML Improvements

**Predictive Ambulance Positioning**
```python
# ML model for predicting emergency hotspots
import tensorflow as tf

model = tf.keras.Sequential([
    tf.keras.layers.Dense(128, activation='relu'),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(64, activation='relu'),
    tf.keras.layers.Dense(3, activation='softmax')  # High/Medium/Low risk
])

# Features: time, location, historical data, events
predictions = model.predict(features)
```

**Smart Route Learning**
- Learn from historical traffic patterns
- Predict accident-prone areas
- Optimize based on time of day and weather

### 15.2 IoT Integration

**Ambulance Sensors**
- Real-time patient vitals monitoring
- Equipment status tracking
- Fuel and maintenance alerts

**Wearable Device Integration**
- Automatic fall detection
- Heart rate monitoring
- Emergency auto-trigger

### 15.3 Advanced Features

**Telemedicine**
- Video consultation during transport
- Remote doctor guidance
- Pre-diagnosis capabilities

**Drone Integration**
- Emergency medicine delivery
- Defibrillator deployment
- Aerial traffic monitoring

**Blockchain for Medical Records**
- Immutable medical history
- Cross-hospital data sharing
- Patient data ownership

---

## 16. Conclusion

The ResQConnect system architecture is designed with scalability, reliability, and performance as core principles. The microservices-based approach allows for independent scaling of components, while real-time communication ensures instant updates across all stakeholders.

Key architectural strengths:
- **Modular Design**: Easy to maintain and extend
- **Real-time Capabilities**: Socket.io for instant updates
- **Scalable Infrastructure**: Horizontal scaling with load balancing
- **High Availability**: Multi-region deployment with failover
- **Security First**: End-to-end encryption and HIPAA compliance
- **Performance Optimized**: Caching, CDN, and database optimization

The system is built to handle the critical nature of emergency medical services while maintaining the flexibility to adapt to future requirements and technological advancements.

---

**Document Version**: 1.0  
**Last Updated**: February 8, 2026  
**Status**: Final  
**Prepared By**: ResQConnect Architecture Team
