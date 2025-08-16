# POS (Point of Sale) System

A comprehensive Point of Sale system built with React.js frontend and Node.js backend with MySQL database.

## Features

- **User Management**: Employee registration, role-based access control
- **Branch Management**: Multi-branch support with individual stock tracking
- **Product Management**: Product catalog with categories, units, and pricing
- **Inventory Management**: Stock tracking, low stock alerts, expiry date management
- **Sales Management**: POS interface for sales transactions
- **Purchase Management**: Supplier management and purchase orders
- **Stock Transfers**: Inter-branch stock transfers
- **Reporting**: Sales history and inventory reports
- **Settings**: Company profile and system configuration

## Tech Stack

### Frontend
- React.js
- React Router for navigation
- CSS for styling
- Axios for API calls

### Backend
- Node.js
- Express.js
- MySQL database
- JWT for authentication
- bcrypt for password hashing

## Prerequisites

- Node.js (v14 or higher)
- MySQL (v8.0 or higher)
- npm or yarn

## Installation

### 1. Clone the repository
```bash
git clone <your-repository-url>
cd pos_app_git-main
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory:
```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=pos_online
JWT_SECRET=your_jwt_secret_key
```

### 3. Database Setup

Create the MySQL database:
```sql
CREATE DATABASE pos_online;
```

The application will create the necessary tables automatically when you first run it.

### 4. Frontend Setup

```bash
cd frontend
npm install
```

## Running the Application

### 1. Start the Backend Server
```bash
cd backend
npm run dev
```
The server will run on `http://localhost:5001`

### 2. Start the Frontend
```bash
cd frontend
npm start
```
The application will open in your browser at `http://localhost:3000`

## Default Login

After setting up the database, you can create an employee through the admin interface or use the default credentials if they exist:

- Email: `owuzucaleb@gmail.com`
- Password: `owuzucaleb` (default password based on email)

## Project Structure

```
pos_app_git-main/
├── backend/
│   ├── server.js          # Main server file
│   ├── db.js             # Database connection
│   ├── package.json      # Backend dependencies
│   └── .env              # Environment variables
├── frontend/
│   ├── src/
│   │   ├── components/   # React components
│   │   ├── pages/        # Page components
│   │   ├── apiConfig/    # API configuration
│   │   └── layouts/      # Layout components
│   ├── public/           # Static files
│   └── package.json      # Frontend dependencies
├── README.md
└── .gitignore
```

## API Endpoints

### Authentication
- `POST /api/login` - User login
- `POST /api/change-password` - Change password

### Employees
- `GET /api/employees` - Get all employees
- `POST /api/employees` - Create employee
- `PUT /api/employees/:id` - Update employee
- `DELETE /api/employees/:id` - Delete employee

### Branches
- `GET /api/branches` - Get all branches
- `POST /api/branches` - Create branch
- `PUT /api/branches/:id` - Update branch
- `DELETE /api/branches/:id` - Delete branch

### Products
- `GET /api/products` - Get all products
- `POST /api/products` - Create product
- `PUT /api/products/:id` - Update product
- `GET /api/products/:id` - Get single product

### Categories
- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create category
- `PUT /api/categories/:id` - Update category
- `DELETE /api/categories/:id` - Delete category

### Units
- `GET /api/units` - Get all units
- `POST /api/units` - Create unit
- `PUT /api/units/:id` - Update unit
- `DELETE /api/units/:id` - Delete unit

### Suppliers
- `GET /api/suppliers` - Get all suppliers
- `POST /api/suppliers` - Create supplier
- `PUT /api/suppliers/:id` - Update supplier
- `DELETE /api/suppliers/:id` - Delete supplier

### Purchases
- `GET /api/purchases` - Get all purchases
- `POST /api/purchases` - Create purchase
- `PUT /api/purchases/:receipt/status` - Update purchase status
- `DELETE /api/purchases/:receipt` - Delete purchase

### Stock Transfers
- `GET /api/stock-transfers` - Get all stock transfers
- `POST /api/stock-transfers` - Create stock transfer
- `PUT /api/stock-transfers/:reference/status` - Update transfer status
- `DELETE /api/stock-transfers/:reference` - Delete stock transfer

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support, email support@example.com or create an issue in the repository. 