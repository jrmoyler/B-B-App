<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Airbnb Reservation Assistant

An intelligent, AI-powered property management dashboard that automates guest communication, cleaning crew coordination, and maintenance task management for Airbnb hosts.

View your app in AI Studio: https://ai.studio/apps/drive/1fg0spx7PM59Hjrl8FeUJDsbK9R-1rerH

## Features

### 🤖 AI-Powered Guest Communication
- Automatic message processing and intelligent responses using Google Gemini AI
- Google Search integration for local recommendations and real-time information
- Automated pre-arrival, mid-stay, and pre-departure messages
- Smart escalation system for maintenance issues and complex requests
- Support for common inquiries (check-in, WiFi, amenities, cancellations)

### 🏠 Property Management Dashboard
- Real-time tracking of active stays and upcoming check-ins
- Multi-property support with location-aware task assignment
- Interactive statistics with filtering capabilities
- Comprehensive activity logging
- Slack and email notifications for staff alerts

### 🧹 Cleaning Crew Management
- Property-specific cleaning checklists with photo verification
- Staff time clock system
- Task status tracking (Pending, In Progress, Completed)
- Progress monitoring with completion percentages
- Notes and incident reporting system

### 🔧 Maintenance Task System
- AI-generated maintenance tasks from guest messages
- Smart task assignment based on:
  - Staff specializations (plumbing, electrical, general)
  - Property location proximity
  - Current workload balancing
  - Round-robin distribution for tied candidates
- Task status management and tracking
- Direct linking between maintenance tasks and source messages

## Tech Stack

- **Frontend:** React 19.1 with TypeScript
- **Styling:** Tailwind CSS
- **AI:** Google Gemini 2.5 Flash with Search integration
- **Build Tool:** Vite 6.x
- **Date Management:** date-fns
- **State Management:** React Hooks

## Run Locally

**Prerequisites:** Node.js (v18 or higher recommended)

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd B-B-App
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment:**
   - Copy `.env.local` and add your Gemini API key:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```
   - Get your API key from: https://aistudio.google.com/apikey

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   The app will be available at http://localhost:5173/

5. **Build for production:**
   ```bash
   npm run build
   npm run preview
   ```

## Project Structure

```
B-B-App/
├── components/           # React components
│   ├── MessagesPanel.tsx    # Guest message interface
│   ├── CleaningPanel.tsx    # Cleaning crew dashboard
│   ├── MaintenancePanel.tsx # Maintenance task tracker
│   ├── DashboardStats.tsx   # Statistics cards
│   ├── SidePanel.tsx        # Reusable sidebar component
│   ├── LogPanel.tsx         # Activity log display
│   ├── Card.tsx             # Card wrapper component
│   └── Icons.tsx            # SVG icon components
├── data/
│   └── checklists.ts        # Property cleaning checklists
├── services/
│   └── geminiService.ts     # AI integration service
├── App.tsx              # Main application component
├── types.ts             # TypeScript type definitions
├── constants.ts         # Application constants and sample data
├── index.tsx            # Application entry point
├── index.html           # HTML template
├── vite.config.ts       # Vite configuration
└── tsconfig.json        # TypeScript configuration
```

## Configuration

### Adding Properties
Edit `constants.ts` to add new properties:
```typescript
export const PROPERTY_LOCATIONS: Record<string, string> = {
  'Property Name': 'Location',
  // Add more properties
};
```

### Adding Cleaning Checklists
Edit `data/checklists.ts`:
```typescript
export const PROPERTY_CHECKLISTS: Record<string, ChecklistItem[]> = {
  'Property Name': [
    { id: 'item1', text: 'Task description', photoRequired: true },
    // Add more checklist items
  ],
};
```

### Adding Maintenance Staff
Edit `constants.ts`:
```typescript
export const MAINTENANCE_STAFF: MaintenanceStaff[] = [
  {
    id: 'staff_id',
    name: 'Staff Name',
    specializations: ['plumbing', 'leak', 'sink'],
    location: 'Downtown'
  },
  // Add more staff
];
```

## AI Features

The application uses Google Gemini AI with several intelligent capabilities:

1. **Response Generation:** Handles common guest questions with context-aware responses
2. **Google Search Integration:** Automatically searches for local recommendations
3. **Task Creation:** Identifies maintenance issues and creates tasks automatically
4. **Escalation System:** Flags complex issues for human review
5. **Automated Messaging:** Sends timely messages at check-in, mid-stay, and checkout

## Contributing

This is a demonstration application for AI-powered property management. Feel free to fork and customize for your needs.

## License

MIT License - feel free to use this project for your own property management needs.
