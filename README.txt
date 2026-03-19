# Kindora Deployment Package
Generated: 2026-03-03 23.26.17

## Requirements
Node.js 18+ (https://nodejs.org)
PM2 (optional): npm install -g pm2

## Quick Start
1. Extract this zip to your server (e.g. /var/www/kindora)
2. Create a .env.local file with your secrets:
     NEXT_PUBLIC_SITE_URL=https://yourdomain.com
     MAILGUN_API_KEY=your_key
     STRIPE_SECRET_KEY=your_key
     PAYPAL_CLIENT_ID=your_id
     PAYPAL_CLIENT_SECRET=your_secret
     JWT_SECRET=your_secret
3. Start the server:
     node server.js
   Or with PM2:
     pm2 start server.js --name kindora

## Default Port: 3000
Use Nginx or Apache as a reverse proxy for port 80/443.

## Nginx Example Config
   location / {
       proxy_pass http://localhost:3000;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection 'upgrade';
       proxy_set_header Host $host;
       proxy_cache_bypass $http_upgrade;
   }
