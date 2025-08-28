# Ridesharing - Advanced Ride-Hailing Application

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS%20%7C%20Web-lightgrey.svg)
![Framework](https://img.shields.io/badge/framework-React%20Native%20%7C%20Expo%20%7C%20Node.js-61DAFB.svg)

Ridesharing is a modern, full-featured ride-hailing platform consisting of three main components: a user app, a driver app, and a backend server with real-time communication capabilities. Built with cutting-edge technologies, Ridesharing provides a seamless booking experience for users and efficient ride management for drivers.

## 🚀 Features

### User App
- **Easy Registration**: Quick sign-up with phone number and email verification
- **Location Services**: Real-time location tracking and destination selection
- **Ride Booking**: Book rides with various vehicle options
- **Driver Tracking**: Track your driver's location in real-time
- **Payment Integration**: Secure and flexible payment options
- **Rating System**: Rate your ride experience and provide feedback
- **Ride History**: View your past rides and receipts
- **Notifications**: Real-time notifications for ride status updates

### Driver App
- **Driver Registration**: Comprehensive onboarding with document verification
- **Vehicle Management**: Add and manage multiple vehicles
- **Ride Requests**: Receive and accept ride requests
- **Navigation**: In-app navigation to pickup and drop-off locations
- **Earnings Tracking**: Monitor your earnings and ride statistics
- **Availability Status**: Toggle online/offline status
- **Ratings & Reviews**: View and respond to user ratings
- **Real-time Updates**: Instant notifications for ride updates

### Backend & Real-time Communication
- **RESTful API**: Robust and scalable server architecture
- **Authentication**: JWT-based authentication for secure access
- **Database**: MongoDB with Prisma ORM for efficient data management
- **Real-time Communication**: WebSocket server for instant updates
- **Geolocation Services**: Calculate distances and find nearby drivers
- **Notifications**: Push notification system for both users and drivers
- **Scalable Architecture**: Modular design for easy maintenance and expansion

## 🛠️ Technology Stack

### Frontend (User & Driver Apps)
- **Framework**: React Native with Expo
- **Navigation**: Expo Router
- **State Management**: React Hooks & Context API
- **Maps**: React Native Maps with Google Places Autocomplete
- **UI Components**: Custom components with React Native Reanimated
- **Storage**: AsyncStorage for local data persistence
- **Notifications**: Expo Notifications
- **Location**: Expo Location Services

### Backend Server
- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js
- **Database**: MongoDB with Prisma ORM
- **Authentication**: JWT (JSON Web Tokens)
- **Communication**: Nylas for email services, Twilio for SMS
- **Real-time**: WebSocket integration

### Socket Server
- **Runtime**: Node.js
- **Framework**: Express.js
- **WebSocket**: ws library
- **Geolocation**: Geolib for location calculations

## 📱 Screenshots

*(Add screenshots of your application here)*

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager
- MongoDB instance (local or cloud)
- Expo CLI (`npm install -g expo-cli`)
- Twilio account (for SMS verification)
- Nylas account (for email services)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/bouzayenilyes/Ridesharing.git
   cd Ridesharing
   ```

2. **Set up environment variables**

   Create a `.env` file in the `server` directory with the following variables:
   ```
   DATABASE_URL=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   TWILIO_ACCOUNT_SID=your_twilio_account_sid
   TWILIO_AUTH_TOKEN=your_twilio_auth_token
   TWILIO_PHONE_NUMBER=your_twilio_phone_number
   NYLAS_API_KEY=your_nylas_api_key
   ```

   Create a `.env` file in the `socket` directory with the following variables:
   ```
   PORT=your_socket_server_port
   ```

3. **Install dependencies**

   For the server:
   ```bash
   cd server
   npm install
   ```

   For the socket server:
   ```bash
   cd socket
   npm install
   ```

   For the user app:
   ```bash
   cd user
   npm install
   ```

   For the driver app:
   ```bash
   cd driver
   npm install
   ```

4. **Set up the database**

   Run Prisma migrations to set up the database schema:
   ```bash
   cd server
   npx prisma generate
   ```

5. **Run the applications**

   Start the backend server:
   ```bash
   cd server
   npm run dev
   ```

   Start the socket server:
   ```bash
   cd socket
   npm start
   ```

   Start the user app:
   ```bash
   cd user
   npm start
   ```

   Start the driver app:
   ```bash
   cd driver
   npm start
   ```

## 📊 Database Schema

The application uses MongoDB with the following main entities:

### User
- Personal information (name, phone, email)
- Ratings and total rides
- Notification token for push notifications

### Driver
- Personal and vehicle information
- Registration and license details
- Earnings, ratings, and ride statistics
- Availability status

### Rides
- Trip details (pickup, destination, distance)
- Pricing information
- Status tracking
- User and driver relationships

## 🔧 API Endpoints

### User Routes
- `POST /api/user/register` - Register a new user
- `POST /api/user/login` - User login
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update user profile
- `POST /api/user/ride/request` - Request a new ride
- `GET /api/user/ride/history` - Get user's ride history

### Driver Routes
- `POST /api/driver/register` - Register a new driver
- `POST /api/driver/login` - Driver login
- `GET /api/driver/profile` - Get driver profile
- `PUT /api/driver/profile` - Update driver profile
- `PUT /api/driver/status` - Update driver availability status
- `GET /api/driver/ride/requests` - Get ride requests
- `POST /api/driver/ride/accept` - Accept a ride request
- `POST /api/driver/ride/complete` - Complete a ride
- `GET /api/driver/earnings` - Get driver earnings

## 🌐 Real-time Communication

The WebSocket server handles real-time communication between users and drivers:

- **Ride Requests**: When a user requests a ride, it's broadcasted to nearby drivers
- **Ride Updates**: Drivers can update ride status, which is instantly communicated to users
- **Location Tracking**: Real-time location updates during active rides
- **Notifications**: Instant notifications for important events

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement". Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

## 👥 Authors

- **Ilyes Bouzayen** - *Initial work* - [bouzayenilyes](https://github.com/bouzayenilyes)

## 🙏 Acknowledgments

- Thanks to all the contributors who have helped shape this project
- Special thanks to the React Native, Expo, and Node.js communities for their excellent tools and documentation
- Map data and services provided by Google Maps API
- Icons and assets from various open-source design resources

## 📞 Contact

Your Name - [@your_twitter](https://twitter.com/bouzayenilyes) - email@example.com

Project Link: [https://github.com/bouzayenilyes/Ridesharing](https://github.com/bouzayenilyes/Ridesharing)
