<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Loanes Dashboard - Financial Management Hub

An elegant glassmorphic dashboard for comprehensive financial management, featuring real-time transaction tracking, loan management, and interactive data visualization.

## Features

✨ **Modern Dashboard UI**
- Glassmorphic design with smooth animations
- Real-time balance and loan tracking
- Interactive charts and analytics
- Responsive layout for all devices

💰 **Financial Management**
- Manage loans and credits
- Track transactions and payments
- Monitor cash flow and expenses
- Set and track savings targets

🔍 **Advanced Features**
- Fraud detection module
- Customer management
- Employee tracking
- Inbox notifications
- Search functionality
- Help center support

## Run Locally

**Prerequisites:** Node.js 16+

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set up environment variables:
   ```bash
   cp .env.example .env.local
   ```
   Add your `GEMINI_API_KEY` and `APP_URL` to `.env.local`

3. Run the development server:
   ```bash
   npm run dev
   ```

4. Build for production:
   ```bash
   npm run build
   ```

## Technology Stack

- **Frontend**: React 19, TypeScript
- **Styling**: Tailwind CSS 4, Glassmorphism effects
- **Animations**: Motion (Framer Motion)
- **Icons**: Lucide React
- **Build Tool**: Vite
- **AI Integration**: Google Gemini API

## Project Structure

```
src/
├── components/       # React components
├── App.tsx          # Main application
├── data.ts          # Mock data
├── types.ts         # TypeScript interfaces
└── index.css        # Global styles
```

## License

Built under premium glassmorphism architecture guidelines.

© 2026 LOANES Financial Hub
