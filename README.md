# Society Management Application

A comprehensive Android application for managing society/apartment complex operations, designed to work offline without network connectivity.

## Features

### 🏢 Multi-Role Support
- **Admin**: Complete system management
- **Security Guard**: Guest/delivery entry management
- **Tenant/Owner**: Request approval and history viewing

### 📱 Offline Functionality
- Complete offline operation using SQLite database
- No internet connection required
- All data stored locally on device

### 📸 Photo Capture
- Camera integration for visitor photos
- Secure photo storage
- Photo viewing in approval requests

### 🔒 Security Features
- Role-based access control
- Secure login system
- User session management

## User Roles & Functionality

### Security Guard
- **Guest Entry**: Register visitors with photo, mobile, and purpose
- **Delivery Entry**: Register delivery personnel
- **Entry History**: View all entries made by the guard

### Tenant/Owner
- **Pending Requests**: Review and approve/reject visitor requests
- **Notification Badge**: Shows count of pending requests
- **Entry History**: View approved and all entry records
- **Real-time Updates**: Immediate notification of new requests

### Admin
- **Complete Access**: View all system entries
- **User Management**: Manage residents and staff (expandable)
- **Reports**: System activity overview (expandable)

## Default Login Credentials

### Admin Access
- **Username**: `admin`
- **Password**: `admin123`
- **Role**: Admin

### Security Guard Access
- **Username**: `security`
- **Password**: `security123`
- **Role**: Security Guard

## Technical Architecture

### Database Schema
- **Users Table**: Store all user information with roles
- **Flats Table**: Manage apartment/flat information
- **Guest Entries Table**: Track all visitor entries with status

### Key Technologies
- **Language**: Java
- **Database**: SQLite with Room ORM
- **UI Framework**: Native Android Views
- **Photo Storage**: Local file system
- **Architecture**: MVVM pattern

## Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd Society_Management_APP
   ```

2. **Open in Android Studio**
   - Open Android Studio
   - Select "Open an Existing Project"
   - Navigate to the project folder

3. **Build and Run**
   - Connect Android device or start emulator
   - Click "Run" button or press Ctrl+R

## Application Flow

### Security Guard Workflow
1. Login with security credentials
2. Select "Guest Entry" or "Delivery Entry"
3. Fill visitor details and take photo
4. Select destination flat
5. Submit entry request

### Tenant/Owner Workflow
1. Login with tenant/owner credentials
2. View pending requests notification
3. Review visitor details and photo
4. Approve or reject the request
5. View entry history

### Admin Workflow
1. Login with admin credentials
2. Access all system entries
3. Generate reports (future enhancement)
4. Manage users and flats (future enhancement)

## Data Structure

### User Entity
- ID, Username, Password, Full Name
- Mobile Number, Role, Flat Number
- Active Status, Creation Time

### Flat Entity
- ID, Flat Number, Block, Floor
- Owner/Tenant Information
- Occupancy Status

### Guest Entry Entity
- ID, Visitor Name, Mobile Number
- Flat Number, Purpose, Entry Type
- Photo Path, Status, Timestamps
- Security Guard ID, Flat Owner ID

## Security Considerations

- **Local Storage**: All data stored securely on device
- **Role Validation**: Server-side role verification
- **Session Management**: Automatic session handling
- **Photo Security**: Photos stored in app-private directory

## Future Enhancements

### Phase 2 Features
- [ ] User management interface for admins
- [ ] Flat assignment system
- [ ] Advanced reporting with charts
- [ ] Export functionality for reports
- [ ] Backup and restore functionality

### Phase 3 Features
- [ ] Visitor pre-approval system
- [ ] SMS notifications (when network available)
- [ ] QR code generation for approved visitors
- [ ] Vehicle entry management
- [ ] Maintenance request system

## System Requirements

- **Android Version**: 7.0 (API level 24) or higher
- **Storage**: 50MB free space
- **Camera**: Required for photo capture
- **RAM**: 2GB minimum recommended

## Troubleshooting

### Common Issues

1. **Camera Permission Denied**
   - Go to Settings > Apps > Society Management > Permissions
   - Enable Camera permission

2. **Photo Not Displaying**
   - Check storage permissions
   - Ensure adequate storage space

3. **Login Issues**
   - Use default credentials provided above
   - Check role selection matches user type

### Data Reset
To reset all data:
1. Go to Settings > Apps > Society Management
2. Select "Storage & Cache"
3. Tap "Clear Data"

## Development Notes

- Built using Android Studio Arctic Fox
- Minimum SDK: 24 (Android 7.0)
- Target SDK: 34 (Android 14)
- Java 8 compatibility

## License

This project is developed for society management purposes. All rights reserved.

---

**Contact**: For technical support or feature requests, please contact the development team.
