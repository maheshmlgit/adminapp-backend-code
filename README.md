# DailyBox Admin Panel

A comprehensive web-based admin dashboard for managing the entire DailyBox food delivery platform. Built with React.js, Material-UI, and integrated with the DailyBox backend APIs.

## Features

### 🔐 Authentication
- **Mobile Number + OTP Login**: Secure authentication using OTP verification
- **JWT Token Management**: Automatic token refresh and expiration handling
- **Role-Based Access Control**: Support for different admin roles (Admin, Super Admin)
- **Session Management**: Secure session storage and management

### 📊 Dashboard
- **Real-time Metrics**: Display key platform statistics
  - Total Customers
  - Total Vendors
  - Total Delivery Partners
  - Total Orders
  - Total Revenue
- **Trend Analysis**: Month-over-month percentage changes
- **System Status Overview**: Quick platform health check

### 👥 User Management
- **View All Customers**: Display list of all registered customers
- **Search & Filter**: Advanced search by name, email, or status
- **Activate/Deactivate**: Control user account status
- **User Details**: View detailed customer information
- **Pagination**: Efficient data handling with pagination support

### 🏪 Vendor Management
- **Vendor Approval Workflow**: Approve/reject vendor registration requests
- **Status Tracking**: Monitor vendor status (pending, approved, rejected)
- **Vendor Details**: View complete restaurant information
- **Rejection Reasons**: Provide feedback for rejected applications
- **Activation/Deactivation**: Control vendor accounts

### 🚗 Delivery Partner Management
- **Partner Listing**: View all delivery agents
- **Status Control**: Activate/deactivate delivery partners
- **Availability Tracking**: Manage partner availability status
- **Performance Metrics**: View ratings and delivery statistics
- **Search & Filter**: Find partners by name, email, or status

### 📦 Order Management
- **Order Listing**: View all orders with detailed information
- **Status Filtering**: Filter by order status (New, Preparing, Ready, Delivered, Cancelled)
- **Order Details**: View complete order information
- **Export Orders**: Download order data as CSV or Excel
- **Search**: Find orders by ID or customer name

### 📈 Reports & Analytics

#### Orders Report
- Daily order trends
- Order status distribution
- Total and completed orders
- Average order value
- Revenue insights

#### Revenue Report
- Daily revenue trends
- Revenue distribution by category
- Top-performing vendors
- Commission tracking
- Vendor payouts analysis
- Export to CSV/Excel

## Tech Stack

### Frontend
- **React.js 18.2.0**: Modern UI library
- **React Router DOM 6.14.2**: Client-side routing
- **Material-UI 5.14.1**: Professional component library
- **MUI Data Grid**: Advanced data tables
- **Recharts**: Interactive charts and graphs
- **Axios**: HTTP client with interceptors
- **Zustand**: State management (optional)
- **Formik & Yup**: Form management and validation

### Backend Integration
- **REST APIs**: JSON-based communication
- **JWT Authentication**: Token-based security
- **API Interceptors**: Automatic token injection and refresh

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── CommonComponents.js    # Material-UI component wrappers
│   ├── Header.js              # App header/navbar
│   ├── Sidebar.js             # Navigation sidebar
│   ├── Layout.js              # Main layout wrapper
│   └── ProtectedRoute.js       # Route protection
├── pages/               # Page components
│   ├── LoginPage.js           # Authentication page
│   ├── DashboardPage.js       # Main dashboard
│   ├── UsersPage.js           # User management
│   ├── VendorsPage.js         # Vendor management
│   ├── DeliveryPartnersPage.js# Delivery partner management
│   ├── OrdersPage.js          # Order management
│   ├── OrdersReportPage.js    # Orders analytics
│   └── RevenueReportPage.js   # Revenue analytics
├── services/            # API services
│   └── apiService.js          # Centralized API client
├── context/             # React Context
│   └── AuthContext.js         # Authentication context
├── hooks/               # Custom React hooks
│   └── index.js               # useFetch, usePagination, etc.
├── utils/               # Utility functions
│   ├── tokenManager.js        # JWT token management
│   └── helpers.js             # Common helper functions
├── styles/              # Styling and theming
│   ├── theme.js               # Material-UI theme
│   └── global.js              # Global styles
├── config/              # Configuration
│   └── apiConfig.js           # API endpoints and config
├── App.js               # Root app component
└── index.js             # Entry point
```

## Installation

### Prerequisites
- Node.js 14 or higher
- npm or yarn

### Setup Steps

1. **Navigate to project directory:**
```bash
cd DailyBox_AdminApp
```

2. **Install dependencies:**
```bash
npm install
```

3. **Create .env file:**
```bash
cp .env.example .env
```

4. **Update environment variables:**
Edit `.env` with your configuration:
```
REACT_APP_API_BASE_URL=http://localhost:3000/api
REACT_APP_API_TIMEOUT=30000
REACT_APP_ENVIRONMENT=development
```

5. **Start development server:**
```bash
npm start
```

The app will run at `http://localhost:3000` by default.

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `REACT_APP_API_BASE_URL` | Backend API base URL | `http://localhost:3000/api` |
| `REACT_APP_API_TIMEOUT` | API request timeout (ms) | `30000` |
| `REACT_APP_ENVIRONMENT` | Environment (development/production) | `development` |
| `REACT_APP_JWT_SECRET` | JWT secret key | `your-secret-key` |

## API Integration

### Authentication Endpoints
- `POST /auth/send-otp` - Send OTP
- `POST /auth/verify-otp` - Verify OTP and login
- `POST /auth/logout` - Logout user
- `POST /auth/refresh-token` - Refresh JWT token

### Dashboard Endpoints
- `GET /admin/dashboard/metrics` - Get dashboard metrics
- `GET /admin/dashboard/stats` - Get platform statistics

### User Management
- `GET /admin/users` - List users with pagination
- `GET /admin/users/:id` - Get user details
- `PATCH /admin/users/:id/status` - Toggle user status
- `GET /admin/users/search` - Search users

### Vendor Management
- `GET /admin/vendors` - List vendors
- `GET /admin/vendors/:id` - Get vendor details
- `POST /admin/vendors/:id/approve` - Approve vendor
- `POST /admin/vendors/:id/reject` - Reject vendor
- `PATCH /admin/vendors/:id/status` - Toggle vendor status

### Delivery Partner Management
- `GET /admin/delivery-partners` - List delivery partners
- `GET /admin/delivery-partners/:id` - Get partner details
- `PATCH /admin/delivery-partners/:id/status` - Toggle status
- `PATCH /admin/delivery-partners/:id/availability` - Toggle availability

### Order Management
- `GET /admin/orders` - List orders with filters
- `GET /admin/orders/:id` - Get order details
- `POST /admin/orders/filter` - Filter orders
- `GET /admin/orders/export` - Export orders

### Reports & Analytics
- `GET /admin/reports/orders` - Get orders report
- `GET /admin/reports/revenue` - Get revenue report
- `GET /admin/reports/export/csv` - Export report as CSV
- `GET /admin/reports/export/excel` - Export report as Excel

## Available Scripts

### Development
```bash
npm start
```
Runs the app in development mode with hot reload.

### Build
```bash
npm build
```
Creates an optimized production build.

### Test
```bash
npm test
```
Runs the test suite in watch mode.

### Eject
```bash
npm eject
```
Ejects from Create React App (irreversible).

## Key Components

### CommonComponents.js
Reusable Material-UI wrapper components:
- `MetricCard` - Display metrics with icons and trends
- `StatusBadge` - Color-coded status indicators
- `LoadingSpinner` - Loading state component
- `EmptyState` - Empty state UI
- `ErrorAlert` / `SuccessAlert` - Alert notifications
- `ConfirmDialog` - Confirmation dialogs
- `DataCard` - Generic card wrapper
- `SectionHeader` - Page section headers

### Custom Hooks
Located in `hooks/index.js`:
- `useFetch` - Generic data fetching with loading/error states
- `usePagination` - Pagination state management
- `useFilter` - Filter state management
- `useDebounce` - Debounced value for search
- `useLocalStorage` - Local storage persistence

### Services
- **apiService.js** - Centralized API client with:
  - Request/response interceptors
  - Automatic token injection
  - Token refresh handling
  - All API endpoints

### Styling
- **Material-UI Theme**: Customizable theme colors and typography
- **Responsive Design**: Mobile-first approach with breakpoints
- **Global Styles**: Scrollbar, utility classes, animations

## Authentication Flow

1. User enters mobile number
2. System sends OTP to mobile
3. User enters 6-digit OTP
4. Backend verifies OTP and returns JWT token
5. Token stored in localStorage with user data
6. Automatic token refresh before expiration
7. Token cleared on logout

## Data Grid Features

- Server-side pagination
- Sorting and filtering
- Export functionality
- Responsive design
- Custom cell rendering
- Action buttons per row

## Styling & Theming

Material-UI theme provides:
- Consistent color palette
- Typography scale
- Component customizations
- Dark/Light mode support (configurable)
- Responsive breakpoints

## Best Practices

1. **Component Organization**: Features split into logical modules
2. **State Management**: Context API for auth, hooks for local state
3. **Error Handling**: Try-catch blocks with user feedback
4. **API Integration**: Centralized service with interceptors
5. **Responsive Design**: Mobile-first CSS with breakpoints
6. **Code Reusability**: Common components and hooks
7. **Security**: JWT tokens, protected routes, input validation
8. **Performance**: Lazy loading, memoization ready

## Future Enhancements

- [ ] User profile and settings page
- [ ] Change password functionality
- [ ] Admin audit logs
- [ ] Real-time notifications
- [ ] Advanced analytics and charts
- [ ] Bulk operations (approve multiple vendors)
- [ ] Customer support chat integration
- [ ] Multi-language support
- [ ] Dark mode support
- [ ] Unit and integration tests
- [ ] Performance optimization (code splitting)
- [ ] Error boundary implementation
- [ ] Accessibility improvements (A11y)
- [ ] PWA support for offline access

## Troubleshooting

### CORS Issues
Ensure backend API is configured with correct CORS headers.

### API Timeout
Increase `REACT_APP_API_TIMEOUT` in .env file if needed.

### Token Expiration
Check token expiration logic in `TokenManager` and API interceptors.

### Page Not Loading
Check console for errors and network tab for failed API calls.

## Support & Contribution

For issues or feature requests, contact the development team or create an issue in the project repository.

## License

This project is proprietary to DailyBox. All rights reserved.

## Version

**Version**: 1.0.0  
**Last Updated**: March 2026  
**Status**: Production Ready

---

**Note**: This admin panel is designed to work seamlessly with the DailyBox backend API and mobile applications. Ensure all backend endpoints are correctly configured before deploying to production.
