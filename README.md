# Devraj Enterprises

A full-stack e-commerce platform for hardware and home appliances, built with React (frontend) and Node.js (backend).

## Features

- User authentication and authorization
- Product catalog with categories (Home Appliances, Lighting, Sanitary Items, Tools, Wiring Items)
- Shopping cart and checkout functionality
- Order management and tracking
- Contact us and about us pages
- Responsive design

## Tech Stack

### Frontend
- React
- Vite
- CSS Modules
- React Router (assumed from structure)

### Backend
- Node.js
- Express.js (assumed)
- PostgreSQL (from package.json pg dependency)
- Razorpay for payments
- Email integration

## Installation

### Prerequisites
- Node.js (version 20.x)
- PostgreSQL
- Git

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/devraj-enterprises.git
   cd devraj-enterprises
   ```

2. Install frontend dependencies:
   ```bash
   npm install
   ```

3. Set up backend (if separate package.json exists):
   ```bash
   cd backend
   npm install
   ```

4. Configure environment variables:
   - Create `.env` file in backend directory
   - Add database connection, Razorpay keys, email config, etc.

5. Run the application:
   - Frontend: `npm run dev`
   - Backend: `npm start` (adjust as per scripts)

## Usage

- Register/Login as a user
- Browse products by category
- Add items to cart
- Proceed to checkout
- View orders

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For any inquiries, please contact us through the Contact Us page.
