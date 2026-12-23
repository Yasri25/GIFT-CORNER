# Gift Corner - Mobile App Design

## Overview
Gift Corner is a social networking app for college students with real-time messaging, group chats, file sharing, video calls, and role-based access control. The app uses a dark blue and green theme with a modern, iOS-first design approach.

## Design Principles
- **Mobile-First**: Optimized for portrait orientation (9:16) with one-handed usage
- **iOS-Aligned**: Follows Apple Human Interface Guidelines (HIG)
- **Accessibility**: Clear hierarchy, readable text, sufficient touch targets
- **Performance**: Smooth animations, efficient list rendering, responsive interactions

## Color Palette
- **Primary Blue**: `#1E3A8A` (Dark Blue) - Primary actions, headers
- **Accent Green**: `#10B981` (Emerald Green) - Highlights, success states, CTAs
- **Dark Background**: `#0F172A` (Near Black) - Main background
- **Surface**: `#1E293B` (Slate) - Cards, input fields
- **Text Primary**: `#F1F5F9` (Off White) - Main text
- **Text Secondary**: `#94A3B8` (Light Gray) - Secondary text
- **Border**: `#334155` (Dark Slate) - Dividers, borders
- **Success**: `#10B981` (Green)
- **Warning**: `#F59E0B` (Amber)
- **Error**: `#EF4444` (Red)

## Screen List

### Authentication Screens
1. **Splash Screen** - App logo, loading state
2. **Login Screen** - Email/password login with social options
3. **Register Screen** - Sign up with role selection (Student/Admin/Moderator)
4. **Role Selection Screen** - Choose user role during registration
5. **Forgot Password Screen** - Password recovery flow

### Main Navigation Screens
6. **Home Feed** - Main timeline with announcements and posts
7. **Messages** - Direct messages list and chat interface
8. **Groups** - Group list and group chat interface
9. **Profile** - User profile, settings, logout
10. **Admin Dashboard** - Admin/moderator controls (if applicable)

### Feature Screens
11. **Announcement Board** - Official college updates (read-only for students)
12. **Create Announcement** - Admin/moderator create announcements
13. **Group Creation** - Create new group with members
14. **Group Management** - Edit group, manage members, settings
15. **Direct Message Chat** - One-on-one messaging
16. **Group Chat** - Multi-person group messaging
17. **Media Viewer** - View images, documents, videos
18. **File Upload** - Upload media and documents
19. **Video Call Screen** - Video call interface
20. **User Search** - Search for students and groups
21. **Notifications** - Notification center and settings

## Primary Content and Functionality

### Home Feed Screen
- **Header**: App logo, notification bell, search icon
- **Content**: 
  - Announcements carousel (pinned)
  - Feed of posts/updates from groups and users
  - Pull-to-refresh functionality
  - Infinite scroll loading
- **Actions**: Create post, share, like, comment

### Messages Screen
- **Header**: "Messages" title, compose button
- **Content**: 
  - List of recent conversations (DMs and groups)
  - Last message preview, timestamp, unread badge
  - Search bar for conversations
- **Actions**: Start new message, delete conversation, mute notifications

### Groups Screen
- **Header**: "Groups" title, create group button
- **Content**:
  - List of joined groups with member count
  - Group avatar, name, last activity
  - Search bar for groups
- **Actions**: Create group, join group, leave group

### Direct Message Chat Screen
- **Header**: Contact name, online status, call/video icons
- **Content**:
  - Message list (bubbles, timestamps, read receipts)
  - Typing indicators
  - Media previews (images, documents)
- **Input Area**: Text input, attachment button, send button, emoji picker

### Group Chat Screen
- **Header**: Group name, member count, group info icon
- **Content**:
  - Message list with sender names
  - Media previews
  - Typing indicators
- **Input Area**: Text input, attachment button, send button, emoji picker

### Announcement Board Screen
- **Header**: "Announcements" title, filter options
- **Content**:
  - List of announcements with timestamps
  - Author name and role badge
  - Announcement content with images/media
  - Read/unread indicator
- **Actions**: View details, share, bookmark (students only)

### Admin Dashboard Screen
- **Header**: "Dashboard" title
- **Tabs/Sections**:
  - Users management (view, edit, delete, change roles)
  - Groups management (view, moderate, delete)
  - Announcements (create, edit, delete, schedule)
  - Reports and analytics
  - Settings

### Profile Screen
- **Header**: User avatar, name, role badge
- **Content**:
  - Bio/about section
  - Statistics (groups joined, messages sent)
  - Settings options
  - Account management
- **Actions**: Edit profile, change password, logout, delete account

## Key User Flows

### Authentication Flow
1. User opens app → Splash screen
2. User taps "Login" or "Register"
3. If register: Enter email → Set password → Select role → Confirm email
4. If login: Enter credentials → Dashboard
5. If forgot password: Enter email → Receive reset link → Set new password

### Direct Messaging Flow
1. User taps Messages tab
2. User taps "+" or existing conversation
3. If new: Search for user → Start chat
4. If existing: Open conversation
5. User types message → Attaches media (optional) → Sends
6. Recipient receives notification → Opens chat → Responds

### Group Chat Flow
1. User taps Groups tab
2. User taps "+" to create or existing group
3. If create: Enter group name → Select members → Create
4. If existing: Open group chat
5. User types message → Sends to all members
6. Members receive notification → See message in group

### Video Call Flow
1. User in direct message or group chat
2. User taps video call icon
3. Recipient receives call notification
4. Recipient accepts/declines
5. If accepted: Video call interface opens
6. Users can end call, mute, switch camera

### File Sharing Flow
1. User in chat (direct or group)
2. User taps attachment icon
3. User selects file type (image, document, video)
4. User picks file from device
5. File uploads and preview appears in chat
6. Recipient can view/download file

### Announcement Creation Flow (Admin/Moderator)
1. User taps Announcements tab
2. User taps "Create Announcement" button
3. User enters title, content, selects media
4. User sets visibility (all students, specific groups, etc.)
5. User schedules or publishes immediately
6. Announcement appears on home feed and announcement board

## Navigation Structure

### Tab Bar (Bottom Navigation)
- **Home** (House icon) - Feed and announcements
- **Messages** (Chat icon) - Direct messages
- **Groups** (People icon) - Group management
- **Profile** (User icon) - User profile and settings

### Admin Tab (Conditional)
- **Dashboard** (Settings icon) - Admin controls (only for Admin/Moderator roles)

## Interaction Patterns

### Press Feedback
- **Primary Buttons**: Scale 0.97 + haptic feedback
- **List Items**: Opacity 0.7 on press
- **Icons**: Opacity 0.6 on press

### Loading States
- Skeleton screens for content loading
- Spinner for actions
- Pull-to-refresh with animation

### Empty States
- Friendly message with illustration
- Call-to-action button

### Error Handling
- Toast notifications for errors
- Retry buttons for failed actions
- Clear error messages

## Responsive Considerations
- Portrait orientation (9:16) primary
- Landscape support for video calls
- Safe area handling for notch/home indicator
- Keyboard handling for text inputs

## Accessibility
- Minimum touch target size: 44x44pt
- Sufficient color contrast ratios
- Clear visual hierarchy
- Screen reader support for all interactive elements
