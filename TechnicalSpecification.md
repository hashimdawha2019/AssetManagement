# Asset Management System - Technical Specification

## 1. System Architecture

### 1.1 Overview
The Asset Management System will follow a modern three-tier architecture:
- **Presentation Layer**: React.js single-page application
- **Application Layer**: Node.js/Express RESTful API
- **Data Layer**: MongoDB database

### 1.2 Architecture Diagram
```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│                 │      │                 │      │                 │
│  Presentation   │◄────►│   Application   │◄────►│      Data       │
│     Layer       │      │     Layer       │      │     Layer       │
│  (React.js SPA) │      │  (Node.js API)  │      │   (MongoDB)     │
│                 │      │                 │      │                 │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

### 1.3 Component Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│ Frontend (React.js)                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ Components  │  │   Redux     │  │   Router    │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└───────────────────────────────┬─────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Backend (Node.js/Express)                                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  API Routes │  │ Controllers │  │  Services   │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ Middleware  │  │   Models    │  │  Utilities  │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└───────────────────────────────┬─────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Database (MongoDB)                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ Collections │  │   Indexes   │  │ Aggregation │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

## 2. Database Design

### 2.1 MongoDB Schema

#### Asset Collection
```javascript
{
  _id: ObjectId,
  assetTag: String,          // Unique identifier for the asset
  name: String,              // Name of the asset
  description: String,       // Detailed description
  category: ObjectId,        // Reference to category collection
  status: String,            // Active, Maintenance, Retired, etc.
  condition: String,         // New, Good, Fair, Poor
  location: ObjectId,        // Reference to location collection
  purchaseDate: Date,        // Date of purchase
  purchasePrice: Number,     // Original purchase price
  currentValue: Number,      // Current value after depreciation
  supplier: String,          // Supplier/vendor information
  warrantyExpiration: Date,  // Warranty expiration date
  serialNumber: String,      // Manufacturer serial number
  model: String,             // Model information
  manufacturer: String,      // Manufacturer name
  notes: String,             // Additional notes
  attachments: [             // Array of attached documents
    {
      name: String,
      fileType: String,
      url: String,
      uploadDate: Date
    }
  ],
  maintenanceSchedule: [     // Array of scheduled maintenance
    {
      type: String,
      frequency: String,
      lastPerformed: Date,
      nextDue: Date
    }
  ],
  assignedTo: ObjectId,      // Reference to user collection
  createdBy: ObjectId,       // Reference to user collection
  createdAt: Date,
  updatedAt: Date
}
```

#### Category Collection
```javascript
{
  _id: ObjectId,
  name: String,              // Category name
  description: String,       // Category description
  parentCategory: ObjectId,  // Reference to parent category (for hierarchical structure)
  depreciationMethod: String, // Straight-line, Double-declining, etc.
  depreciationRate: Number,  // Annual depreciation rate
  usefulLife: Number,        // Expected useful life in years
  createdAt: Date,
  updatedAt: Date
}
```

#### Location Collection
```javascript
{
  _id: ObjectId,
  name: String,              // Location name
  description: String,       // Location description
  address: String,           // Physical address
  building: String,          // Building name/number
  floor: String,             // Floor number
  room: String,              // Room number
  parentLocation: ObjectId,  // Reference to parent location (for hierarchical structure)
  createdAt: Date,
  updatedAt: Date
}
```

#### User Collection
```javascript
{
  _id: ObjectId,
  username: String,          // Username for login
  email: String,             // Email address
  passwordHash: String,      // Hashed password
  firstName: String,         // First name
  lastName: String,          // Last name
  role: ObjectId,            // Reference to role collection
  department: String,        // Department
  phone: String,             // Contact phone number
  isActive: Boolean,         // Account status
  lastLogin: Date,           // Last login timestamp
  createdAt: Date,
  updatedAt: Date
}
```

#### Role Collection
```javascript
{
  _id: ObjectId,
  name: String,              // Role name
  description: String,       // Role description
  permissions: [String],     // Array of permission codes
  createdAt: Date,
  updatedAt: Date
}
```

#### Maintenance Record Collection
```javascript
{
  _id: ObjectId,
  asset: ObjectId,           // Reference to asset collection
  maintenanceType: String,   // Preventive, Corrective, etc.
  description: String,       // Description of maintenance performed
  performedBy: ObjectId,     // Reference to user collection
  performedDate: Date,       // Date maintenance was performed
  cost: Number,              // Cost of maintenance
  parts: [                   // Parts used in maintenance
    {
      name: String,
      quantity: Number,
      cost: Number
    }
  ],
  notes: String,             // Additional notes
  attachments: [             // Array of attached documents
    {
      name: String,
      fileType: String,
      url: String,
      uploadDate: Date
    }
  ],
  createdBy: ObjectId,       // Reference to user collection
  createdAt: Date,
  updatedAt: Date
}
```

#### Depreciation Record Collection
```javascript
{
  _id: ObjectId,
  asset: ObjectId,           // Reference to asset collection
  fiscalYear: String,        // Fiscal year
  startValue: Number,        // Value at start of period
  depreciationAmount: Number, // Amount depreciated in this period
  endValue: Number,          // Value at end of period
  method: String,            // Depreciation method used
  notes: String,             // Additional notes
  createdBy: ObjectId,       // Reference to user collection
  createdAt: Date,
  updatedAt: Date
}
```

#### Notification Collection
```javascript
{
  _id: ObjectId,
  type: String,              // Maintenance due, warranty expiring, etc.
  message: String,           // Notification message
  relatedTo: {               // Reference to related entity
    type: String,            // Asset, Maintenance, etc.
    id: ObjectId             // ID of the related entity
  },
  recipients: [ObjectId],    // Array of user IDs to notify
  isRead: [ObjectId],        // Array of user IDs who have read the notification
  createdAt: Date,
  expiresAt: Date            // When the notification expires
}
```

### 2.2 Indexes

```javascript
// Asset Collection Indexes
db.assets.createIndex({ "assetTag": 1 }, { unique: true });
db.assets.createIndex({ "category": 1 });
db.assets.createIndex({ "location": 1 });
db.assets.createIndex({ "status": 1 });
db.assets.createIndex({ "assignedTo": 1 });

// User Collection Indexes
db.users.createIndex({ "username": 1 }, { unique: true });
db.users.createIndex({ "email": 1 }, { unique: true });

// Maintenance Record Collection Indexes
db.maintenanceRecords.createIndex({ "asset": 1 });
db.maintenanceRecords.createIndex({ "performedDate": 1 });

// Other collection indexes as needed
```

## 3. API Endpoints

### 3.1 Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | User login |
| POST | /api/auth/logout | User logout |
| GET | /api/auth/me | Get current user info |
| POST | /api/auth/refresh-token | Refresh authentication token |
| POST | /api/auth/forgot-password | Initiate password reset |
| POST | /api/auth/reset-password | Complete password reset |

### 3.2 Asset Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/assets | Get all assets (with filtering, pagination) |
| GET | /api/assets/:id | Get asset by ID |
| POST | /api/assets | Create a new asset |
| PUT | /api/assets/:id | Update an asset |
| DELETE | /api/assets/:id | Delete an asset |
| GET | /api/assets/:id/maintenance | Get maintenance history for an asset |
| GET | /api/assets/:id/depreciation | Get depreciation history for an asset |
| POST | /api/assets/:id/attachments | Add attachment to an asset |
| DELETE | /api/assets/:id/attachments/:attachmentId | Remove attachment from an asset |

### 3.3 Category Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/categories | Get all categories |
| GET | /api/categories/:id | Get category by ID |
| POST | /api/categories | Create a new category |
| PUT | /api/categories/:id | Update a category |
| DELETE | /api/categories/:id | Delete a category |
| GET | /api/categories/:id/assets | Get assets in a category |

### 3.4 Location Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/locations | Get all locations |
| GET | /api/locations/:id | Get location by ID |
| POST | /api/locations | Create a new location |
| PUT | /api/locations/:id | Update a location |
| DELETE | /api/locations/:id | Delete a location |
| GET | /api/locations/:id/assets | Get assets at a location |

### 3.5 User Management Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/users | Get all users |
| GET | /api/users/:id | Get user by ID |
| POST | /api/users | Create a new user |
| PUT | /api/users/:id | Update a user |
| DELETE | /api/users/:id | Delete a user |
| GET | /api/users/:id/assets | Get assets assigned to a user |

### 3.6 Role Management Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/roles | Get all roles |
| GET | /api/roles/:id | Get role by ID |
| POST | /api/roles | Create a new role |
| PUT | /api/roles/:id | Update a role |
| DELETE | /api/roles/:id | Delete a role |

### 3.7 Maintenance Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/maintenance | Get all maintenance records |
| GET | /api/maintenance/:id | Get maintenance record by ID |
| POST | /api/maintenance | Create a new maintenance record |
| PUT | /api/maintenance/:id | Update a maintenance record |
| DELETE | /api/maintenance/:id | Delete a maintenance record |
| GET | /api/maintenance/scheduled | Get scheduled maintenance |

### 3.8 Reporting Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/reports/assets | Generate asset inventory report |
| GET | /api/reports/maintenance | Generate maintenance report |
| GET | /api/reports/depreciation | Generate depreciation report |
| GET | /api/reports/custom | Generate custom report |
| POST | /api/reports/export | Export report to CSV/PDF |

## 4. Frontend Structure

### 4.1 Component Hierarchy

```
App
├── Layout
│   ├── Header
│   │   ├── Logo
│   │   ├── Navigation
│   │   └── UserMenu
│   ├── Sidebar
│   │   ├── MainMenu
│   │   └── QuickActions
│   └── Footer
├── Pages
│   ├── Dashboard
│   │   ├── AssetSummary
│   │   ├── MaintenanceAlerts
│   │   ├── RecentActivity
│   │   └── QuickStats
│   ├── AssetManagement
│   │   ├── AssetList
│   │   ├── AssetDetail
│   │   ├── AssetForm
│   │   └── AssetFilters
│   ├── MaintenanceManagement
│   │   ├── MaintenanceList
│   │   ├── MaintenanceDetail
│   │   ├── MaintenanceForm
│   │   └── MaintenanceCalendar
│   ├── UserManagement
│   │   ├── UserList
│   │   ├── UserDetail
│   │   ├── UserForm
│   │   └── RoleManagement
│   └── Reports
│       ├── StandardReports
│       ├── CustomReportBuilder
│       └── ReportViewer
└── Common
    ├── Forms
    │   ├── FormFields
    │   ├── Validation
    │   └── FormActions
    ├── Tables
    │   ├── DataTable
    │   ├── Pagination
    │   └── Sorting
    ├── Modals
    │   ├── ConfirmationModal
    │   └── FormModal
    └── UI
        ├── Buttons
        ├── Cards
        ├── Alerts
        └── Loaders
```

### 4.2 State Management

Redux store structure:

```javascript
{
  auth: {
    user: { ... },
    token: "...",
    isAuthenticated: true,
    loading: false,
    error: null
  },
  assets: {
    items: [ ... ],
    current: { ... },
    loading: false,
    error: null,
    filters: { ... },
    pagination: { ... }
  },
  categories: {
    items: [ ... ],
    loading: false,
    error: null
  },
  locations: {
    items: [ ... ],
    loading: false,
    error: null
  },
  maintenance: {
    items: [ ... ],
    current: { ... },
    loading: false,
    error: null,
    filters: { ... },
    pagination: { ... }
  },
  users: {
    items: [ ... ],
    current: { ... },
    loading: false,
    error: null
  },
  roles: {
    items: [ ... ],
    loading: false,
    error: null
  },
  notifications: {
    items: [ ... ],
    unread: 0,
    loading: false,
    error: null
  },
  ui: {
    sidebarOpen: true,
    currentTheme: "light",
    modalOpen: false,
    currentModal: null,
    modalData: null
  }
}
```

## 5. Security Considerations

### 5.1 Authentication and Authorization

- JWT-based authentication with refresh tokens
- Password hashing using bcrypt with appropriate salt rounds
- Role-based access control (RBAC) for authorization
- API rate limiting to prevent brute force attacks
- HTTPS for all communications

### 5.2 Data Protection

- Input validation on all API endpoints
- Sanitization of user inputs to prevent XSS attacks
- Protection against SQL injection (though using MongoDB)
- CSRF protection
- Secure handling of file uploads

### 5.3 API Security

- Helmet.js for setting security-related HTTP headers
- CORS configuration to restrict access to trusted domains
- Request size limiting to prevent DoS attacks
- Proper error handling to avoid leaking sensitive information

## 6. Performance Considerations

### 6.1 Database Optimization

- Proper indexing as outlined in section 2.2
- Data pagination for large collections
- Aggregation pipeline optimization
- Caching frequently accessed data

### 6.2 API Optimization

- Response compression
- Conditional requests (ETag, If-Modified-Since)
- Projection to limit fields returned
- Batch operations where appropriate

### 6.3 Frontend Optimization

- Code splitting and lazy loading
- Memoization of expensive computations
- Virtual scrolling for long lists
- Image optimization
- Bundle size optimization

## 7. Testing Strategy

### 7.1 Backend Testing

- Unit tests for services and utilities
- Integration tests for API endpoints
- Database query testing
- Authentication and authorization testing

### 7.2 Frontend Testing

- Component unit tests
- Redux store testing
- Integration tests for complex workflows
- End-to-end testing for critical paths

### 7.3 Performance Testing

- Load testing for API endpoints
- Stress testing for concurrent users
- Memory leak detection
- Database query performance

## 8. Deployment Strategy

### 8.1 Environment Setup

- Development environment
- Staging environment
- Production environment

### 8.2 CI/CD Pipeline

- Automated testing on pull requests
- Automated builds on merge to main branch
- Deployment to staging for QA
- Production deployment with approval

### 8.3 Monitoring and Logging

- Application performance monitoring
- Error tracking and alerting
- User activity logging
- Security event monitoring

## 9. Maintenance and Support

### 9.1 Backup Strategy

- Regular database backups
- Backup verification and testing
- Disaster recovery plan

### 9.2 Update Strategy

- Regular dependency updates
- Security patch management
- Feature update schedule

### 9.3 Support Procedures

- Issue tracking and prioritization
- User support workflow
- Documentation maintenance

## 10. Development Guidelines

### 10.1 Coding Standards

- JavaScript/TypeScript style guide
- React component patterns
- API design principles
- Documentation requirements

### 10.2 Git Workflow

- Branch naming convention
- Commit message format
- Pull request process
- Code review guidelines

### 10.3 Documentation

- API documentation (Swagger/OpenAPI)
- Code documentation
- User documentation
- Architectural documentation