# 🏗️ E-com Application Architecture

Comprehensive guide to understanding the ShopNow e-commerce application architecture, deployment patterns, and technology stack.

## 🎯 Overview

ShopNow is a **full-stack MERN application** designed to demonstrate real-world Kubernetes deployment patterns. The architecture follows modern microservices principles with containerized components.

## 📊 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Internet/Users                           │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
                                       
                                                             
  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        
  │  Frontend   │  │    Admin    │  │   Backend   │        
  │   (React)   │  │   (React)   │  │ (Node.js)   │        
  │             │  │             │  │             │        
  │   nginx     │  │   nginx     │  │  Express    │        
  │   :3000     │  │   :3001     │  │   :5000     │        
  └─────────────┘  └─────────────┘  └─────────────┘        
         │                 │                 │              
         └─────────────────┼─────────────────┘              
                           │                                
                  ┌────────▼────────┐                       
                  │    MongoDB      │                       
                  │   (Database)    │                       
                  │     :27017      │                       
                  └─────────────────┘                       
```

## 🧩 Component Architecture

### 1. Frontend Application (Customer Interface)

**Technology Stack:**
- **Framework**: React 18 (Client-side JavaScript)
- **Build Tool**: Create React App
- **Runtime**: nginx (Static file server + Reverse proxy)
- **Port**: 3000

**Architecture Pattern:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend Container                       │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              Multi-Stage Docker Build                   ││
│  │                                                         ││
│  │  Stage 1: Builder (node:18-alpine)                     ││
│  │  ├── npm ci (install dependencies)                     ││
│  │  ├── npm run build (compile React → static files)     ││
│  │  └── Output: /app/build/ (HTML, CSS, JS bundles)      ││
│  │                                                         ││
│  │  Stage 2: Runtime (nginx:alpine)                       ││
│  │  ├── Copy static files from Stage 1                   ││
│  │  ├── Configure nginx for SPA routing                  ││
│  │  └── Proxy /api/* requests to backend                 ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                 nginx Configuration                     ││
│  │                                                         ││
│  │  server {                                               ││
│  │    listen 80;                                           ││
│  │    root /usr/share/nginx/html;                          ││
│  │                                                         ││
│  │    # Serve React static files                           ││
│  │    location / {                                         ││
│  │      try_files $uri $uri/ /index.html;                 ││
│  │    }                                                    ││
│  │                                                         ││
│  │    # Proxy API calls to backend                         ││
│  │    location /api/ {                                     ││
│  │      proxy_pass http://backend:5000/api/;              ││
│  │    }                                                    ││
│  │  }                                                      ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

**Execution Flow:**
1. **Build Time**: Node.js compiles React code into static files
2. **Runtime**: nginx serves static files to browsers
3. **Client-Side**: JavaScript executes in user's browser
4. **API Calls**: nginx proxies requests to backend service

### 2. Admin Dashboard (Administrative Interface)

**Technology Stack:**
- **Framework**: React 18 (Client-side JavaScript)
- **Build Tool**: Create React App
- **Runtime**: nginx (Static file server + Reverse proxy)
- **Port**: 3001

**Architecture Pattern:**
```
┌─────────────────────────────────────────────────────────────┐
│                     Admin Container                         │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              Multi-Stage Docker Build                   ││
│  │                                                         ││
│  │  Stage 1: Builder (node:18-alpine)                     ││
│  │  ├── npm ci (install dependencies)                     ││
│  │  ├── npm run build (compile React → static files)     ││
│  │  └── Output: /app/build/ (HTML, CSS, JS bundles)      ││
│  │                                                         ││
│  │  Stage 2: Runtime (nginx:alpine)                       ││
│  │  ├── Copy static files from Stage 1                   ││
│  │  ├── Configure nginx for admin SPA                    ││
│  │  └── Proxy /api/* requests to backend                 ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  Features:                                                  │
│  ├── Product Management (CRUD)                             │
│  ├── Order Processing                                      │
│  ├── User Management                                       │
│  ├── Analytics Dashboard                                   │
│  └── System Configuration                                  │
└─────────────────────────────────────────────────────────────┘
```

### 3. Backend API (Business Logic)

**Technology Stack:**
- **Runtime**: Node.js 18
- **Framework**: Express.js
- **Database ODM**: Mongoose
- **Authentication**: JWT
- **Port**: 5000

**Architecture Pattern:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Backend Container                        │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                 Express.js Server                       ││
│  │                                                         ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │                API Routes                           │││
│  │  │                                                     │││
│  │  │  /api/products    ← Product CRUD operations         │││
│  │  │  /api/users       ← User authentication             │││
│  │  │  /api/orders      ← Order management                │││
│  │  │  /api/cart        ← Shopping cart operations        │││
│  │  │  /api/admin       ← Admin-only endpoints            │││
│  │  │  /health          ← Health check endpoint           │││
│  │  └─────────────────────────────────────────────────────┘││
│  │                                                         ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │              Middleware Stack                       │││
│  │  │                                                     │││
│  │  │  ├── CORS (Cross-origin requests)                  │││
│  │  │  ├── Body Parser (JSON parsing)                    │││
│  │  │  ├── JWT Authentication                             │││
│  │  │  ├── Request Validation                             │││
│  │  │  └── Error Handling                                 │││
│  │  └─────────────────────────────────────────────────────┘││
│  │                                                         ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │              Database Layer                         │││
│  │  │                                                     │││
│  │  │  ├── Mongoose ODM                                   │││
│  │  │  ├── Connection Management                          │││
│  │  │  ├── Schema Definitions                             │││
│  │  │  └── Query Optimization                             │││
│  │  └─────────────────────────────────────────────────────┘││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

### 4. MongoDB Database (Data Persistence)

**Technology Stack:**
- **Database**: MongoDB 5.0
- **Deployment**: StatefulSet (for data persistence)
- **Storage**: Persistent Volumes
- **Port**: 27017

**Architecture Pattern:**
```
┌─────────────────────────────────────────────────────────────┐
│                   MongoDB Container                         │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                 Database Schema                         ││
│  │                                                         ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │                Collections                          │││
│  │  │                                                     │││
│  │  │  ├── products     ← Product catalog data            │││
│  │  │  ├── users        ← User accounts and profiles      │││
│  │  │  ├── orders       ← Order history and status       │││
│  │  │  ├── cart         ← Shopping cart items             │││
│  │  │  └── sessions     ← User session data               │││
│  │  └─────────────────────────────────────────────────────┘││
│  │                                                         ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │              Persistent Storage                     │││
│  │  │                                                     ││
│  │  │  ├── PersistentVolume (10Gi default)               │││
│  │  │  ├── Data Directory: /data/db                      │││
│  │  │  ├── Backup Strategy                               │││
│  │  │  └── Replication (for HA)                          │││
│  │  └─────────────────────────────────────────────────────┘││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

## 🔄 Request Flow Architecture

### Customer Shopping Flow
```
1. User visits http://frontend-service:3000
   ↓
2. nginx serves React app (index.html + JS bundles)
   ↓
3. React app loads in browser (CLIENT-SIDE)
   ↓
4. User browses products → React makes API call
   ↓
5. Browser: GET /api/products
   ↓
6. nginx proxy: forwards to http://backend:5000/api/products
   ↓
7. Express.js: handles request, queries MongoDB
   ↓
8. MongoDB: returns product data
   ↓
9. Express.js: sends JSON response
   ↓
10. nginx: forwards response to browser
    ↓
11. React: updates UI with product data (CLIENT-SIDE)
```

### Admin Management Flow
```
1. Admin visits http://admin-service:3001
   ↓
2. nginx serves React admin app
   ↓
3. Admin app loads in browser (CLIENT-SIDE)
   ↓
4. Admin logs in → React makes authentication API call
   ↓
5. Browser: POST /api/admin/login
   ↓
6. nginx proxy: forwards to http://backend:5000/api/admin/login
   ↓
7. Express.js: validates credentials, returns JWT token
   ↓
8. React: stores token, makes authenticated requests
   ↓
9. Admin manages products → CRUD operations via API
   ↓
10. All changes persist to MongoDB
```