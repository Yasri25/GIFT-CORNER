# Gift Corner - College Social Networking App

A full-stack Android social networking application for college students built with React Native (Expo), Firebase, and Zustand state management.

## Features

### Authentication & Authorization
- Email/password authentication with Firebase Auth
- Role-based access control (Student, Moderator, Admin)
- Secure session management with AsyncStorage persistence
- Password reset functionality

### Real-Time Messaging
- Direct one-on-one messaging
- Group chat support
- Real-time message synchronization via Firestore
- Message read receipts
- Typing indicators
- Media sharing in messages

### Group Management
- Create and manage groups
- Add/remove members
- Assign moderators
- Group settings and descriptions
- Public and private groups

### Announcements
- Official college announcements board
- Role-based visibility (all students, specific groups)
- Pinned announcements
- Read/unread tracking
- Announcement scheduling

### User Features
- User profiles with bio and avatar
- Search for students and groups
- Notification settings
- Privacy controls
- Account management

### Admin Dashboard
- User management
- Group moderation
- Announcement creation and scheduling
- Analytics and reporting

## Tech Stack

- **Frontend**: React Native with Expo SDK 54
- **UI Framework**: NativeWind (Tailwind CSS for React Native)
- **State Management**: Zustand
- **Backend**: Firebase (Auth, Firestore, Storage, Cloud Messaging)
- **Navigation**: Expo Router
- **Styling**: Dark blue (#1E3A8A) and emerald green (#10B981) theme

## Project Structure

```
gift-corner/
├── app/
│   ├── (auth)/              # Authentication screens
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   └── _layout.tsx
│   ├── (tabs)/              # Main app screens
│   │   ├── index.tsx        # Home feed
│   │   ├── messages.tsx     # Messages
│   │   ├── groups.tsx       # Groups
│   │   ├── profile.tsx      # User profile
│   │   └── _layout.tsx
│   └── _layout.tsx          # Root layout
├── lib/
│   ├── firebase.ts          # Firebase configuration
│   ├── types.ts             # TypeScript interfaces
│   ├── stores/              # Zustand stores
│   │   ├── auth-store.ts
│   │   ├── messaging-store.ts
│   │   ├── group-store.ts
│   │   └── announcement-store.ts
│   └── utils.ts
├── components/              # Reusable components
│   ├── screen-container.tsx
│   ├── themed-view.tsx
│   └── ui/
├── hooks/                   # Custom React hooks
├── constants/               # App constants
├── assets/                  # Images and icons
└── theme.config.js          # Theme configuration
```

## Getting Started

### Prerequisites
- Node.js 18+ and pnpm
- Firebase project with credentials
- Expo CLI installed globally

### Installation

1. **Clone the repository**
   ```bash
   cd gift-corner
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Configure Firebase**
   - Create a Firebase project at https://console.firebase.google.com
   - Enable Authentication (Email/Password)
   - Create a Firestore database
   - Enable Cloud Storage
   - Enable Cloud Messaging
   - Get your Firebase configuration

4. **Set environment variables**
   ```bash
   # Create .env file with Firebase credentials
   FIREBASE_API_KEY=your_api_key
   FIREBASE_AUTH_DOMAIN=your_auth_domain
   FIREBASE_PROJECT_ID=your_project_id
   FIREBASE_STORAGE_BUCKET=your_storage_bucket
   FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   FIREBASE_APP_ID=your_app_id
   ```

5. **Start the development server**
   ```bash
   pnpm dev
   ```

6. **Run on Android**
   ```bash
   pnpm android
   ```

## Firebase Security Rules

### Firestore Rules
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read: if request.auth.uid != null;
      allow write: if request.auth.uid == userId;
    }

    // Conversations collection
    match /conversations/{conversationId} {
      allow read, write: if request.auth.uid in resource.data.participants;
      match /messages/{messageId} {
        allow read: if request.auth.uid in get(/databases/$(database)/documents/conversations/$(conversationId)).data.participants;
        allow create: if request.auth.uid == request.resource.data.senderId;
      }
    }

    // Groups collection
    match /groups/{groupId} {
      allow read: if request.auth.uid in resource.data.members;
      allow write: if request.auth.uid in resource.data.admins;
    }

    // Announcements collection
    match /announcements/{announcementId} {
      allow read: if request.auth.uid != null;
      allow write: if get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role in ['admin', 'moderator'];
    }
  }
}
```

### Storage Rules
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /uploads/{userId}/{allPaths=**} {
      allow read: if request.auth.uid != null;
      allow write: if request.auth.uid == userId;
    }
  }
}
```

## Building for Android (APK)

### Using EAS Build (Recommended)

1. **Install EAS CLI**
   ```bash
   npm install -g eas-cli
   ```

2. **Login to Expo**
   ```bash
   eas login
   ```

3. **Configure EAS**
   ```bash
   eas build:configure
   ```

4. **Build APK**
   ```bash
   eas build --platform android --local
   ```

5. **Download APK**
   - The APK will be available for download after the build completes
   - Install on your Android device with `adb install app-release.apk`

### Manual Build (Advanced)

1. **Generate signing key**
   ```bash
   keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-key-alias
   ```

2. **Build APK**
   ```bash
   eas build --platform android --local
   ```

## Database Schema

### Users Collection
```typescript
{
  id: string;
  email: string;
  displayName: string;
  photoURL?: string;
  role: 'student' | 'moderator' | 'admin';
  createdAt: number;
  updatedAt: number;
  bio?: string;
}
```

### Conversations Collection
```typescript
{
  id: string;
  type: 'direct' | 'group';
  participants: string[];
  participantNames: { [userId]: string };
  lastMessage?: string;
  lastMessageTime?: number;
  createdAt: number;
  updatedAt: number;
}
```

### Messages Subcollection
```typescript
{
  id: string;
  conversationId: string;
  senderId: string;
  senderName: string;
  text?: string;
  mediaUrls?: string[];
  createdAt: number;
  readBy: string[];
}
```

### Groups Collection
```typescript
{
  id: string;
  name: string;
  description?: string;
  photoURL?: string;
  members: string[];
  admins: string[];
  moderators: string[];
  createdBy: string;
  createdAt: number;
  isPublic: boolean;
}
```

### Announcements Collection
```typescript
{
  id: string;
  title: string;
  content: string;
  authorId: string;
  authorName: string;
  authorRole: 'admin' | 'moderator';
  visibility: 'all' | 'students' | 'specific_groups';
  createdAt: number;
  isPinned: boolean;
  readBy: string[];
}
```

## Deployment

### Android App Store
1. Build signed APK using EAS Build
2. Create Google Play Developer account
3. Prepare app listing with screenshots and description
4. Upload APK and submit for review

### Web Deployment
```bash
pnpm build
# Deploy the dist folder to your hosting service
```

## Testing

### Run Tests
```bash
pnpm test
```

### Test Firebase Configuration
```bash
pnpm test lib/firebase.test.ts
```

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `FIREBASE_API_KEY` | Firebase API key | `AIzaSyD...` |
| `FIREBASE_AUTH_DOMAIN` | Firebase auth domain | `project.firebaseapp.com` |
| `FIREBASE_PROJECT_ID` | Firebase project ID | `my-project-123` |
| `FIREBASE_STORAGE_BUCKET` | Firebase storage bucket | `my-project.appspot.com` |
| `FIREBASE_MESSAGING_SENDER_ID` | FCM sender ID | `123456789` |
| `FIREBASE_APP_ID` | Firebase app ID | `1:123456789:web:abc123` |

## Troubleshooting

### Firebase Connection Issues
- Verify Firebase credentials in environment variables
- Check Firestore security rules
- Ensure Firebase project has Auth, Firestore, and Storage enabled

### Build Issues
- Clear node_modules: `rm -rf node_modules && pnpm install`
- Clear Expo cache: `expo prebuild --clean`
- Check Node.js version: `node --version` (should be 18+)

### Android Build Failures
- Ensure Java Development Kit (JDK) is installed
- Update Android SDK: `sdkmanager --update`
- Check available disk space (at least 5GB)

## Contributing

1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## License

MIT License - See LICENSE file for details

## Support

For issues and questions:
- Check existing GitHub issues
- Create a new issue with detailed description
- Contact the development team

## Roadmap

- [ ] Video call integration (WebRTC)
- [ ] File sharing improvements
- [ ] Advanced search functionality
- [ ] Push notifications
- [ ] Offline message queue
- [ ] Message encryption
- [ ] User blocking/reporting
- [ ] Analytics dashboard
- [ ] Multi-language support
- [ ] iOS app store release

## Credits

Built with ❤️ for college communities using React Native, Firebase, and Expo.
