💸 Save-Buddy
Secure Coupon Exchange Platform with Mediation

Save-Buddy is a serverless coupon exchange platform that allows users to buy, sell, and trade coupons securely. It uses a mediated transaction system to ensure trust between users and leverages AWS services for scalability and reliability.

🚀 Features
🔄 Coupon Marketplace
List, browse, and exchange coupons
🤝 Mediated Transactions
Ensures safe and verified exchanges
🔐 Secure Authentication
Powered by Amazon Cognito
⚡ Serverless Backend
APIs handled via AWS Lambda
🗄️ NoSQL Database
Fast and scalable storage using Amazon DynamoDB
☁️ Cloud-Native Architecture
Fully deployed on Amazon Web Services
🏗️ Architecture Overview
Client (React / Web App)
        ↓
API Gateway
        ↓
AWS Lambda (Business Logic)
        ↓
DynamoDB (Data Storage)

Authentication → Cognito
🛠️ Tech Stack
Frontend
React.js
HTML, CSS, JavaScript
Backend (Serverless)
AWS Lambda
Amazon API Gateway
Authentication
Amazon Cognito
Database
Amazon DynamoDB
Deployment
Amazon Web Services
📂 Project Structure
Save-Buddy/
│── client/              # Frontend (React)
│── lambda/              # AWS Lambda functions
│── infrastructure/      # AWS configs (optional: SAM / Serverless Framework)
│── docs/                # Documentation
│── README.md
⚙️ Setup & Deployment
1️⃣ Clone Repository
git clone https://github.com/your-username/Save-Buddy.git
cd Save-Buddy
2️⃣ Install Frontend
cd client
npm install
npm start
3️⃣ Backend Setup (AWS)
Configure Amazon Cognito for authentication
Create DynamoDB tables
Deploy Lambda functions
Connect via API Gateway

You can use tools like AWS SAM or Serverless Framework for deployment.

🔐 Authentication Flow
User signs up / logs in via Cognito
Cognito returns JWT token
Token is used to access secured APIs
Lambda validates and processes requests
🧠 How It Works
Users upload unused coupons
Buyers browse and request exchange
Mediator validates the deal
Transaction is completed securely
🔒 Security
JWT-based authentication (Cognito)
Role-based access (User / Mediator)
Secure API endpoints via API Gateway
Input validation and error handling
📈 Future Improvements
📱 Mobile App (React Native)
🤖 AI-based coupon recommendation
💳 Payment integration
⭐ Rating & review system
🤝 Contributing
Fork the repository
Create a feature branch
Commit changes
Submit a pull request
📜 License

MIT License
