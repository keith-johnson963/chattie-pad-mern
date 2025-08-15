# MERN Stack Chat Application with Socket.io

[![React](/client/public/img/techstack/react.png)](https://facebook.github.io/react/)
[![ExpressJs](/client/public/img/techstack/express.png)](https://expressjs.com/)
[![React Router](/client/public/img/techstack/react-router.png)](https://github.com/ReactTraining/react-router)
[![Webpack](/client/public/img/techstack/webpack.png)](https://webpack.github.io/)
[![Bootstrap](/client/public/img/techstack/bootstrap.png)](http://getbootstrap.com/)
[![JWT](/client/public/img/techstack/jwt.PNG)](https://jwt.io/)
[![Socket-io](/client/public/img/techstack/socketio.png)](https://socket.io/)

## 🚀 Overview

A real-time chat application built with the MERN stack (MongoDB, Express.js, React.js, Node.js) featuring Socket.io for instant messaging capabilities. This project serves as a comprehensive boilerplate for building modern web applications with real-time communication features.

## ✨ Features

- **Real-time Chat**: One-to-one messaging using Socket.io
- **User Authentication**: JWT-based authentication system
- **Progressive Web App (PWA)**: Installable web application with offline capabilities
- **Push Notifications**: Firebase Cloud Messaging (FCM) integration
- **Responsive Design**: Bootstrap-powered mobile-first interface
- **Modern Frontend**: React with React Router for seamless navigation
- **RESTful API**: Express.js backend with Mongoose ODM

## 🛠️ Tech Stack

### Frontend

- [React](https://facebook.github.io/react/) - UI library
- [React Router](https://reacttraining.com/react-router/) - Client-side routing
- [Bootstrap](http://getbootstrap.com/) - CSS framework
- [Sass/SCSS](http://sass-lang.com/) - CSS preprocessor

### Backend

- [Node.js](https://nodejs.org/en/) - Runtime environment
- [Express.js](http://expressjs.com/) - Web framework
- [Mongoose](http://mongoosejs.com/) - MongoDB ODM
- [Socket.io](https://socket.io/) - Real-time communication
- [JWT](https://jwt.io/) - Authentication tokens

### Build Tools

- [Webpack](https://webpack.github.io/) - Module bundler
- [Babel](https://babeljs.io/) - JavaScript compiler

### Additional Features

- [PWA](https://developers.google.com/web/progressive-web-apps/) - Progressive Web App implementation
- [FCM](https://firebase.google.com/docs/cloud-messaging/) - Firebase Cloud Messaging for push notifications

## 📋 Prerequisites

- [Node.js](https://nodejs.org/en/) 6+ (Recommended: Node.js 14+)
- [MongoDB](https://www.mongodb.com/) (local installation or cloud service)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

## 🚀 Installation & Setup

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd MERN-socketio-chat-example
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configuration**

   - Create a `config.js` file in the `config` folder
   - See the example configuration file for required environment variables
   - Configure your MongoDB connection string
   - Set up Firebase credentials for push notifications

4. **Environment Variables**
   Create a `.env` file in the root directory:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   FIREBASE_SERVER_KEY=your_firebase_server_key
   ```

## 🏃‍♂️ Running the Application

### Development Mode

```bash
npm run start:dev
```

This starts the Webpack dev server with hot reloading for development.

### Production Mode

```bash
npm start
```

This runs the application in production mode.

### Build for Production

```bash
npm run build
```

This creates an optimized production build.

## 📱 Demo

- **Live Demo**: [Click here](https://share-and-connect.herokuapp.com/)

## 🖼️ Screenshots

### Landing Page (Unauthenticated)

![Landing Page](https://user-images.githubusercontent.com/1465967/38768241-fd93251c-400d-11e8-9b7d-d4e0558e9024.PNG)

### User Dashboard

![User Dashboard](https://user-images.githubusercontent.com/1465967/38768216-913d7944-400d-11e8-9a3e-12807b8ef86e.PNG)

## 📁 Project Structure

```
MERN-socketio-chat-example/
├── client/                 # React frontend
│   ├── public/            # Static assets
│   ├── src/               # Source code
│   └── package.json       # Frontend dependencies
├── config/                # Configuration files
├── models/                # Mongoose models
├── routes/                # API routes
├── server.js              # Express server
└── package.json           # Backend dependencies
```

## 🔧 Configuration

The application requires several configuration files:

- **Database**: MongoDB connection settings
- **JWT**: Secret key for token signing
- **Firebase**: FCM configuration for push notifications
- **Socket.io**: Real-time communication settings

## 🚀 Deployment

### Heroku

1. Connect your GitHub repository to Heroku
2. Set environment variables in Heroku dashboard
3. Deploy automatically on push to main branch

### Other Platforms

- **Vercel**: Frontend deployment
- **Railway**: Backend deployment
- **MongoDB Atlas**: Cloud database

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- React team for the amazing frontend library
- Socket.io for real-time communication capabilities
- Express.js community for the robust backend framework
- MongoDB team for the flexible database solution

## 📞 Support

If you have any questions or need help with the project:

- Create an issue in the GitHub repository
- Check the documentation in the `/docs` folder
- Review the example configuration files

## 🔮 Future Enhancements

- [ ] Group chat functionality
- [ ] File sharing capabilities
- [ ] Video calling integration
- [ ] Message encryption
- [ ] User presence indicators
- [ ] Message search functionality
- [ ] Multi-language support

---

## 👨‍💻 Credits

Created by [@keithjohnson](https://www.github.com/keithjohnson963/)

---

**⭐ Star this repository if you find it helpful!**
