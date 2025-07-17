### Project Overview
This document contains all necessary information about the technology stack, features, database schema, and implementation details. Future development should reference this document to maintain consistency.
### Technology Stack
- **Frontend**: Vue.js 3, TypeScript, Vue Router, Vuex/Pinia
- **Backend**: Firebase
- **Authentication**: Firebase
### Core Features
1. **Event Management**
	- Create and publish events
	- Event list display
	- Event details viewing
	- Search for events
	- Categorize events
2. **User System**
	- User registration and login
	- Profile management
	- Achievements
3. **Interface Display**
	- Mobile and Desktop web separate design
	- Modern UI interface
	- User-friendly navigation system
### Project Structure
- **Frontend/**
	- `src/components/`: Reusable components
	- `src/components/mobile`: Mobile components
	- `src/views/`: Page views
	- `src/router/`: Route configuration (Firebase)
	- `src/store/`: State management
	- `src/assets/`: Static assets (CSS)
	- `src/types/`: Declaration of Event interface
### Deployment Requirements
- NPM install
- Environment variables configuration (Github Secrets)
### Development Guidelines
- Remember to "npm install"
- Download a .env, into Frontend/