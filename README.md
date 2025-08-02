# SecureChat - End-to-End Encrypted Messaging Application

A secure, private messaging platform inspired by WhatsApp's security architecture, built with React, Node.js, and implementing Signal Protocol principles for end-to-end encryption.

## 🔒 Security Features

- **End-to-End Encryption**: All messages are encrypted using AES-256-GCM
- **Signal Protocol**: Implements Double Ratchet algorithm for forward and backward secrecy
- **Curve25519**: Elliptic curve cryptography for key exchange
- **Private Key Storage**: Keys never leave the device, stored securely in browser storage
- **Automatic Key Rotation**: Keys are rotated automatically for enhanced security
- **Security Code Verification**: Users can verify security codes to confirm key integrity

## 🚀 Features

### Core Messaging
- Real-time encrypted messaging
- Message status indicators (sent, delivered, read)
- Typing indicators
- Message reactions
- File and media sharing
- Voice and video calls with encryption

### Security & Privacy
- End-to-end encryption for all communications
- Private keys stored securely on device
- No message content stored on servers
- Security code verification
- Two-factor authentication support
- Encrypted backup and restore

### User Experience
- Modern, responsive UI
- Real-time notifications
- Contact management
- Privacy settings
- Account verification
- Online status indicators

## 🛠️ Technology Stack

### Frontend
- **React 18** - Modern UI framework
- **React Router** - Client-side routing
- **Socket.IO Client** - Real-time communication
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library
- **React Hook Form** - Form handling
- **React Hot Toast** - Notifications

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Socket.IO** - Real-time communication
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **bcryptjs** - Password hashing

### Security Libraries
- **libsodium-wrappers** - Cryptography
- **node-forge** - Cryptographic utilities
- **crypto** - Node.js crypto module

## 📁 Project Structure

```
SecureChat/
├── client/                 # React frontend
│   ├── public/            # Static files
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── contexts/      # React contexts
│   │   ├── pages/         # Page components
│   │   └── utils/         # Utility functions
│   └── package.json
├── server/                # Node.js backend
│   ├── models/           # Database models
│   ├── routes/           # API routes
│   ├── middleware/       # Express middleware
│   ├── utils/            # Utility functions
│   └── index.js          # Server entry point
├── shared/               # Shared utilities
│   └── crypto.js         # Cryptographic functions
└── package.json          # Root package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- MongoDB
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd SecureChat
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install
   
   # Install client dependencies
   cd client && npm install
   
   # Install server dependencies
   cd ../server && npm install
   ```

3. **Environment Setup**
   ```bash
   # Copy environment example
   cp .env.example .env
   
   # Edit environment variables
   nano .env
   ```

4. **Database Setup**
   ```bash
   # Start MongoDB (if not running)
   mongod
   ```

5. **Start the application**
   ```bash
   # Development mode (starts both client and server)
   npm run dev
   
   # Or start separately:
   # Terminal 1 - Server
   npm run server
   
   # Terminal 2 - Client
   cd client && npm start
   ```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/securechat

# JWT
JWT_SECRET=your-super-secret-jwt-key

# Client URL
CLIENT_URL=http://localhost:3000
```

### Security Configuration

- **JWT Secret**: Use a strong, random string
- **Database**: Use MongoDB with authentication in production
- **HTTPS**: Enable SSL/TLS in production
- **Rate Limiting**: Configure based on your needs

## 🔐 Security Implementation

### Cryptographic Flow

1. **Key Generation**: Each user generates a Curve25519 key pair
2. **Key Exchange**: Users exchange public keys through the server
3. **Session Establishment**: Double Ratchet algorithm establishes secure sessions
4. **Message Encryption**: Messages encrypted with AES-256-GCM
5. **Key Rotation**: Keys rotated automatically for forward secrecy

### Security Measures

- **No Plain Text Storage**: Only encrypted messages stored on server
- **Private Key Protection**: Keys never transmitted to server
- **Session Management**: Automatic session key rotation
- **Replay Protection**: Sequence numbers prevent replay attacks
- **Authentication**: JWT-based authentication with secure storage

## 📱 Usage

### Registration
1. Visit the application
2. Click "Get Started"
3. Fill in username, phone number, and password
4. Cryptographic keys are generated automatically
5. Account is created with secure key storage

### Messaging
1. Log in to your account
2. Select a contact from the chat list
3. Start typing messages
4. Messages are automatically encrypted and sent
5. View message status and security indicators

### Security Verification
1. In any conversation, click the shield icon
2. Compare security codes with your contact
3. Verify the codes match to confirm secure communication

## 🧪 Testing

```bash
# Run client tests
cd client && npm test

# Run server tests
cd server && npm test

# Run all tests
npm test
```

## 🚀 Deployment

### Production Build

```bash
# Build client
cd client && npm run build

# Start production server
npm start
```

### Docker Deployment

```dockerfile
# Dockerfile example
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

## 🔧 Development

### Available Scripts

```bash
# Development
npm run dev          # Start both client and server
npm run server       # Start server only
npm run client       # Start client only

# Production
npm run build        # Build client
npm start           # Start production server

# Testing
npm test            # Run all tests
npm run test:watch  # Run tests in watch mode
```

### Code Style

- Use ESLint and Prettier
- Follow React best practices
- Implement proper error handling
- Write comprehensive tests

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new features
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔒 Security Considerations

### For Production Use

1. **Use HTTPS**: Always use SSL/TLS in production
2. **Secure Headers**: Implement proper security headers
3. **Rate Limiting**: Configure appropriate rate limits
4. **Database Security**: Use MongoDB with authentication
5. **Key Management**: Implement proper key rotation policies
6. **Audit Logging**: Log security events
7. **Regular Updates**: Keep dependencies updated

### Security Best Practices

- Never store private keys on the server
- Implement proper session management
- Use strong, unique passwords
- Enable two-factor authentication
- Regular security audits
- Monitor for suspicious activity

## 📞 Support

For support and questions:
- Create an issue on GitHub
- Check the documentation
- Review security guidelines

## 🙏 Acknowledgments

- Signal Protocol for cryptographic inspiration
- WhatsApp for security architecture reference
- Open source community for libraries and tools

---

**⚠️ Security Notice**: This is a demonstration application. For production use, ensure all security measures are properly implemented and tested. 