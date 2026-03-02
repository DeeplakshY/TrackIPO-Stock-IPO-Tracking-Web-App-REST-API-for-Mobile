TrackIPO is a full-stack stock IPO tracking and listing platform designed for both web and mobile users.

The web application provides analysts and administrators with a React-based dashboard to monitor IPO listings, 
track day-1 performance, view historical price charts, and generate daily reports. The backend is powered by 
Node.js/Express with a MySQL database, handling all business logic, authentication, and CRUD operations.

A separate REST API server is included, built specifically for mobile app consumption. It delivers paginated 
IPO listings, search, upcoming and active IPO feeds, price history, and market statistics — all through a 
clean, versioned JSON API (v1).

Key Features:
- Real-time IPO listings with status tracking (upcoming, active, closed, withdrawn)
- Day-1 performance analytics and historical price charts
- Daily automated report generation
- Dedicated REST API for mobile with pagination, filtering, and search
- JWT-based authentication with role-based access control (admin, editor, viewer)
- MySQL database with stored procedures and views
