# Nuôi Mi - iOS App Specification

## 1. Tổng Quan

**Tên ứng dụng:** Nuôi Mi  
**Platform:** iOS 15.0+  
**Ngôn ngữ:** Swift/SwiftUI  
**Architecture:** MVVM + Clean Architecture

---

## 2. App Architecture

### 2.1 Technology Stack

- **UI Framework**: SwiftUI
- **Networking**: URLSession + Combine / Alamofire
- **Local Storage**: CoreData / Realm
- **Image Caching**: Kingfisher / SDWebImage
- **Maps**: MapKit / Google Maps SDK
- **Authentication**: Keychain (token storage)
- **Push Notifications**: Firebase Cloud Messaging
- **Analytics**: Firebase Analytics
- **Image Picker**: PhotosUI / UIImagePickerController
- **Location**: CoreLocation

### 2.2 Project Structure

```
NuoiMi/
├── App/
│   ├── NuoiMiApp.swift
│   └── AppCoordinator.swift
├── Core/
│   ├── Network/
│   │   ├── APIClient.swift
│   │   ├── APIEndpoint.swift
│   │   └── APIError.swift
│   ├── Storage/
│   │   ├── KeychainManager.swift
│   │   ├── UserDefaultsManager.swift
│   │   └── CoreDataManager.swift
│   ├── Extensions/
│   └── Utils/
├── Models/
│   ├── User.swift
│   ├── Relationship.swift
│   ├── Checkin.swift
│   └── Invitation.swift
├── Modules/
│   ├── Authentication/
│   │   ├── Views/
│   │   ├── ViewModels/
│   │   └── Services/
│   ├── Home/
│   ├── Profile/
│   ├── Relationship/
│   ├── Checkin/
│   ├── Map/
│   └── Timeline/
├── Resources/
│   ├── Assets.xcassets
│   ├── Colors/
│   ├── Fonts/
│   └── Localization/
└── Info.plist
```

---

## 3. User Flow & Screens

### 3.1 Authentication Flow

#### 3.1.1 Splash Screen
- **Purpose**: Loading app, check auth status
- **Components**:
  - App logo/animation
  - Loading indicator

**Logic:**
```swift
onAppear {
    if hasValidToken {
        navigateTo(.home)
    } else {
        navigateTo(.onboarding)
    }
}
```

---

#### 3.1.2 Onboarding Screen (Optional)
- **Purpose**: Giới thiệu app features
- **Components**:
  - 3-4 slides with illustrations
  - Skip button
  - Next/Get Started button

---

#### 3.1.3 Login Screen
- **URL**: `/login`
- **Components**:
  - Email TextField
  - Password SecureField
  - "Forgot Password?" link (future)
  - Login Button
  - "Don't have an account? Sign Up" link

**Validation:**
- Email: valid format
- Password: required

**Actions:**
```swift
func login() {
    guard validateInputs() else { return }
    
    Task {
        do {
            let response = try await authService.login(
                email: email, 
                password: password
            )
            
            // Save token to Keychain
            keychainManager.saveToken(response.token)
            
            // Navigate to Home
            coordinator.navigateTo(.home)
        } catch {
            showError(error.localizedDescription)
        }
    }
}
```

---

#### 3.1.4 Registration Screen
- **URL**: `/register`
- **Components**:
  - Full Name TextField
  - Email TextField
  - Phone Number TextField (optional)
  - Date of Birth DatePicker (optional)
  - Password SecureField
  - Confirm Password SecureField
  - Register Button
  - "Already have an account? Login" link

**Validation:**
- Email: valid format, unique
- Password: min 8 characters
- Confirm Password: match với Password
- Phone: valid format (nếu có)

**UI/UX Notes:**
- Show password strength indicator
- Date picker với wheel/calendar style
- Phone number với country code selector

---

### 3.2 Main App Flow

#### 3.2.1 Home Screen (TabBar)
- **Tab Icon**: Heart icon
- **Purpose**: Dashboard showing relationship overview

**Components:**

1. **Header Section**:
   - User avatar (left)
   - App title "Nuôi Mi" (center)
   - Settings icon (right)

2. **Relationship Card** (If has partner):
   ```
   ┌─────────────────────────────┐
   │  [Avatar A]    ❤️   [Avatar B] │
   │                               │
   │    🗓️ Ngày 45 bên nhau        │
   │    Started: 01/01/2024        │
   │                               │
   │  📍 23 check-ins              │
   │  📸 67 photos                 │
   └─────────────────────────────┘
   ```

3. **No Relationship State**:
   ```
   ┌─────────────────────────────┐
   │     💕 Tìm người yêu của     │
   │         bạn thôi!            │
   │                               │
   │  [Invite Partner Button]     │
   └─────────────────────────────┘
   ```

4. **Recent Check-ins Section**:
   - Title: "Kỷ niệm gần đây"
   - Horizontal scrollable gallery (3-5 items)
   - Each item: thumbnail + location name + date

5. **Quick Actions**:
   - [Check-in Button] - Large, prominent
   - [View Map]
   - [View Timeline]

**State Management:**
```swift
@StateObject var viewModel = HomeViewModel()

struct HomeView: View {
    var body: some View {
        ScrollView {
            if viewModel.hasRelationship {
                RelationshipCard(relationship: viewModel.relationship)
                RecentCheckinsSection(checkins: viewModel.recentCheckins)
            } else {
                NoRelationshipView()
            }
            
            QuickActionsSection()
        }
        .onAppear {
            viewModel.loadData()
        }
    }
}
```

---

#### 3.2.2 Map Screen (TabBar)
- **Tab Icon**: Map pin icon
- **Purpose**: Hiển thị tất cả check-in trên map

**Components:**

1. **Map View** (Full screen):
   - MapKit / Google Maps
   - Custom markers (heart-shaped pins) 🤍
   - Cluster markers khi zoom out

2. **Marker Design**:
   ```
   Simple heart pin (not filled)
   Color: #FF4D6D (pink/red)
   Size: 30x30pt
   
   Khi tap vào marker → show callout
   ```

3. **Marker Callout/Popup**:
   ```
   ┌─────────────────────────────┐
   │  [Thumbnail Photo]          │
   │  Nhà thờ Đức Bà             │
   │  📍 01/01/2024              │
   │  [View Details Button]      │
   └─────────────────────────────┘
   ```

4. **Map Controls**:
   - Center to user location button
   - Zoom in/out buttons
   - Map type selector (Standard/Satellite)

5. **Bottom Sheet** (Draggable):
   - List of nearby check-ins
   - Swipe up to expand, swipe down to collapse

**Implementation:**
```swift
struct MapView: View {
    @StateObject var viewModel = MapViewModel()
    @State private var selectedCheckin: Checkin?
    
    var body: some View {
        ZStack {
            Map(coordinateRegion: $viewModel.region,
                annotationItems: viewModel.checkins) { checkin in
                MapAnnotation(coordinate: checkin.coordinate) {
                    HeartMarker(checkin: checkin)
                        .onTapGesture {
                            selectedCheckin = checkin
                        }
                }
            }
            
            if let checkin = selectedCheckin {
                CheckinCallout(checkin: checkin)
                    .transition(.scale)
            }
        }
    }
}

struct HeartMarker: View {
    let checkin: Checkin
    
    var body: some View {
        Image(systemName: "heart.fill")
            .font(.system(size: 30))
            .foregroundColor(.pink)
            .shadow(radius: 3)
    }
}
```

**Features:**
- Tap marker → Show popup with photo + details
- Tap "View Details" → Navigate to Check-in Detail Screen
- Long press on map → Create new check-in at that location (future)

---

#### 3.2.3 Timeline Screen (TabBar)
- **Tab Icon**: List/Timeline icon
- **Purpose**: Hiển thị check-in theo thứ tự thời gian

**Components:**

1. **Filter Bar**:
   - Month/Year picker
   - "All" / "This Month" / "This Year" segmented control

2. **Timeline List** (Grouped by date):
   ```
   📅 Thứ Năm, 15/01/2024
   ┌─────────────────────────────┐
   │ [Photo]  Café Apartment     │
   │          14:30 PM           │
   │          "Date thứ 5..." 💕 │
   └─────────────────────────────┘
   
   ┌─────────────────────────────┐
   │ [Photo]  Công viên Tao Đàn  │
   │          10:00 AM           │
   └─────────────────────────────┘
   
   📅 Chủ Nhật, 01/01/2024
   ┌─────────────────────────────┐
   │ [Photo]  Nhà thờ Đức Bá    │
   │          14:30 PM           │
   └─────────────────────────────┘
   ```

3. **Empty State**:
   ```
   📭
   Chưa có check-in nào
   Hãy tạo kỷ niệm đầu tiên!
   [Check-in Button]
   ```

**Implementation:**
```swift
struct TimelineView: View {
    @StateObject var viewModel = TimelineViewModel()
    
    var body: some View {
        List {
            FilterSection(
                selectedFilter: $viewModel.filter,
                onFilterChange: { viewModel.loadTimeline() }
            )
            
            ForEach(viewModel.groupedCheckins, id: \.date) { group in
                Section(header: DateHeader(date: group.date)) {
                    ForEach(group.checkins) { checkin in
                        CheckinRow(checkin: checkin)
                            .onTapGesture {
                                viewModel.showDetail(checkin)
                            }
                    }
                }
            }
        }
        .listStyle(.insetGrouped)
    }
}

struct CheckinRow: View {
    let checkin: Checkin
    
    var body: some View {
        HStack(spacing: 12) {
            AsyncImage(url: checkin.thumbnailURL) { image in
                image.resizable()
                     .aspectRatio(contentMode: .fill)
            } placeholder: {
                Color.gray.opacity(0.3)
            }
            .frame(width: 80, height: 80)
            .cornerRadius(8)
            
            VStack(alignment: .leading, spacing: 4) {
                Text(checkin.locationName)
                    .font(.headline)
                
                Text(checkin.time.formatted(date: .omitted, time: .shortened))
                    .font(.subheadline)
                    .foregroundColor(.secondary)
                
                if let notes = checkin.notes {
                    Text(notes)
                        .font(.caption)
                        .foregroundColor(.secondary)
                        .lineLimit(2)
                }
            }
        }
    }
}
```

---

#### 3.2.4 Profile Screen (TabBar)
- **Tab Icon**: Person icon
- **Purpose**: User settings & profile management

**Components:**

1. **Profile Header**:
   ```
   ┌─────────────────────────────┐
   │      [Avatar Image]         │
   │      Nguyễn Văn A           │
   │   user@example.com          │
   └─────────────────────────────┘
   ```

2. **Account Section**:
   - Edit Profile
   - Change Avatar
   - Change Password (future)

3. **Relationship Section** (if has partner):
   - Partner Info
   - Relationship Start Date
   - End Relationship (warning alert)

4. **Invitations Section**:
   - Pending Invitations (badge count)
   - Sent Invitations

5. **App Settings**:
   - Notifications
   - Language
   - Theme (Light/Dark)
   - Privacy Policy
   - Terms of Service

6. **Logout Button**

**Implementation:**
```swift
struct ProfileView: View {
    @StateObject var viewModel = ProfileViewModel()
    @State private var showEditProfile = false
    @State private var showInvitations = false
    
    var body: some View {
        List {
            Section {
                ProfileHeader(user: viewModel.user)
            }
            
            Section("Tài khoản") {
                Button("Chỉnh sửa thông tin") {
                    showEditProfile = true
                }
                Button("Thay đổi avatar") {
                    viewModel.changeAvatar()
                }
            }
            
            if viewModel.hasRelationship {
                Section("Mối quan hệ") {
                    PartnerInfo(partner: viewModel.partner)
                    Button("Kết thúc mối quan hệ", role: .destructive) {
                        viewModel.showEndRelationshipAlert()
                    }
                }
            }
            
            Section("Lời mời") {
                NavigationLink(destination: InvitationsView()) {
                    HStack {
                        Text("Lời mời đang chờ")
                        Spacer()
                        if viewModel.pendingInvitationsCount > 0 {
                            Text("\(viewModel.pendingInvitationsCount)")
                                .badge()
                        }
                    }
                }
            }
            
            Section {
                Button("Đăng xuất", role: .destructive) {
                    viewModel.logout()
                }
            }
        }
        .sheet(isPresented: $showEditProfile) {
            EditProfileView(user: viewModel.user)
        }
    }
}
```

---

### 3.3 Check-in Flow

#### 3.3.1 Create Check-in Screen
- **Access**: From Home screen "Check-in" button or Map screen
- **Type**: Full-screen sheet/modal

**Components:**

1. **Location Section**:
   ```
   📍 Vị trí hiện tại
   ┌─────────────────────────────┐
   │ Nhà thờ Đức Bà Sài Gòn      │
   │ 01 Công xã Paris, Quận 1... │
   │ [Change Location Button]    │
   └─────────────────────────────┘
   ```
   - Auto-fetch current location
   - Reverse geocode to get address
   - Allow manual location selection

2. **Photo Selection**:
   ```
   📸 Ảnh (tối đa 10)
   [+ Camera] [+ Library]
   
   [Photo 1] [Photo 2] [Photo 3]
   [Photo 4] [+]
   ```
   - Take photo with camera
   - Select from photo library
   - Support multiple selection
   - Show thumbnails
   - Delete/reorder photos

3. **Notes Section**:
   ```
   ✏️ Ghi chú
   ┌─────────────────────────────┐
   │ Viết gì đó về khoảnh khắc   │
   │ này...                       │
   │                              │
   └─────────────────────────────┘
   ```
   - Multi-line TextField
   - Character limit: 500
   - Emoji support

4. **Date/Time**:
   ```
   🕐 Thời gian
   [15/01/2024] [14:30]
   ```
   - Default: current date/time
   - Editable DatePicker

5. **Action Buttons**:
   - [Cancel]
   - [Check-in] (Primary button)

**Implementation:**
```swift
struct CreateCheckinView: View {
    @StateObject var viewModel = CreateCheckinViewModel()
    @Environment(\.dismiss) var dismiss
    @State private var showPhotoPicker = false
    @State private var showCamera = false
    
    var body: some View {
        NavigationView {
            Form {
                Section("Vị trí") {
                    LocationSection(
                        location: viewModel.location,
                        onChangeLocation: { viewModel.selectLocation() }
                    )
                }
                
                Section("Ảnh") {
                    PhotoGrid(photos: $viewModel.photos)
                    
                    HStack {
                        Button {
                            showCamera = true
                        } label: {
                            Label("Camera", systemImage: "camera")
                        }
                        
                        Button {
                            showPhotoPicker = true
                        } label: {
                            Label("Thư viện", systemImage: "photo.on.rectangle")
                        }
                    }
                }
                
                Section("Ghi chú") {
                    TextEditor(text: $viewModel.notes)
                        .frame(minHeight: 100)
                }
                
                Section("Thời gian") {
                    DatePicker("", selection: $viewModel.checkinTime)
                        .datePickerStyle(.graphical)
                }
            }
            .navigationTitle("Check-in")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("Hủy") { dismiss() }
                }
                
                ToolbarItem(placement: .confirmationAction) {
                    Button("Check-in") {
                        Task {
                            await viewModel.createCheckin()
                            dismiss()
                        }
                    }
                    .disabled(!viewModel.isValid)
                }
            }
            .sheet(isPresented: $showPhotoPicker) {
                PhotoPicker(selectedPhotos: $viewModel.photos)
            }
            .sheet(isPresented: $showCamera) {
                CameraView { image in
                    viewModel.photos.append(image)
                }
            }
        }
    }
}

@MainActor
class CreateCheckinViewModel: ObservableObject {
    @Published var location: Location?
    @Published var photos: [UIImage] = []
    @Published var notes: String = ""
    @Published var checkinTime = Date()
    
    private let locationManager = LocationManager()
    private let checkinService = CheckinService()
    
    var isValid: Bool {
        location != nil
    }
    
    init() {
        fetchCurrentLocation()
    }
    
    func fetchCurrentLocation() {
        Task {
            location = await locationManager.getCurrentLocation()
        }
    }
    
    func createCheckin() async {
        guard let location = location else { return }
        
        do {
            // Upload photos first
            let photoURLs = try await uploadPhotos()
            
            // Create check-in
            let request = CreateCheckinRequest(
                latitude: location.latitude,
                longitude: location.longitude,
                locationName: location.name,
                address: location.address,
                notes: notes.isEmpty ? nil : notes,
                checkinTime: checkinTime,
                photoURLs: photoURLs
            )
            
            try await checkinService.createCheckin(request)
            
            // Show success & dismiss
            NotificationCenter.default.post(name: .checkinCreated, object: nil)
        } catch {
            // Show error
            print("Error creating check-in: \(error)")
        }
    }
    
    private func uploadPhotos() async throws -> [String] {
        var urls: [String] = []
        
        for photo in photos {
            guard let data = photo.jpegData(compressionQuality: 0.8) else {
                continue
            }
            let url = try await checkinService.uploadPhoto(data)
            urls.append(url)
        }
        
        return urls
    }
}
```

**Permissions Required:**
- Location: "We need your location to mark where you are"
- Camera: "We need camera access to take photos"
- Photo Library: "We need photo library access to select photos"

---

#### 3.3.2 Check-in Detail Screen
- **Access**: Tap on check-in from Map/Timeline/Home
- **Type**: Push navigation

**Components:**

1. **Photo Gallery** (Top):
   - Horizontal scrollable
   - PageControl indicator
   - Pinch to zoom
   - Swipe to dismiss

2. **Location Info**:
   ```
   📍 Nhà thờ Đức Bà Sài Gòn
   01 Công xã Paris, Bến Nghé, Quận 1, TP.HCM
   
   🗓️ Thứ Năm, 15/01/2024 - 14:30
   ```

3. **Notes**:
   ```
   ✏️ Ghi chú
   "Date đầu tiên, thật đáng nhớ và 
   hạnh phúc. Mình sẽ nhớ mãi khoảnh 
   khắc này 💕"
   ```

4. **Created By**:
   ```
   Bởi: Nguyễn Văn A
   ```

5. **Map Preview** (Small):
   - Show location on mini map
   - Tap to open full map

6. **Action Buttons** (if created by current user):
   - [Edit] button
   - [Delete] button (with confirmation)

7. **Share Button**:
   - Share as image/story (future)

**Implementation:**
```swift
struct CheckinDetailView: View {
    let checkin: Checkin
    @StateObject var viewModel: CheckinDetailViewModel
    @State private var showDeleteAlert = false
    
    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 20) {
                // Photo Gallery
                if !checkin.photos.isEmpty {
                    PhotoCarousel(photos: checkin.photos)
                        .frame(height: 400)
                }
                
                VStack(alignment: .leading, spacing: 12) {
                    // Location
                    HStack {
                        Image(systemName: "mappin.circle.fill")
                            .foregroundColor(.red)
                        Text(checkin.locationName)
                            .font(.title2)
                            .bold()
                    }
                    
                    Text(checkin.address)
                        .font(.subheadline)
                        .foregroundColor(.secondary)
                    
                    // Date/Time
                    HStack {
                        Image(systemName: "calendar")
                        Text(checkin.checkinTime.formatted(date: .long, time: .shortened))
                    }
                    .font(.subheadline)
                    .foregroundColor(.secondary)
                    
                    // Notes
                    if let notes = checkin.notes {
                        VStack(alignment: .leading, spacing: 8) {
                            Text("Ghi chú")
                                .font(.headline)
                            Text(notes)
                                .font(.body)
                        }
                        .padding()
                        .background(Color(.systemGray6))
                        .cornerRadius(12)
                    }
                    
                    // Created by
                    HStack {
                        AsyncImage(url: checkin.createdBy.avatarURL) { image in
                            image.resizable()
                        } placeholder: {
                            Color.gray
                        }
                        .frame(width: 40, height: 40)
                        .clipShape(Circle())
                        
                        Text("Bởi \(checkin.createdBy.fullName)")
                            .font(.subheadline)
                    }
                    
                    // Map Preview
                    MiniMapView(coordinate: checkin.coordinate)
                        .frame(height: 200)
                        .cornerRadius(12)
                }
                .padding()
            }
        }
        .navigationTitle("Chi tiết")
        .navigationBarTitleDisplayMode(.inline)
        .toolbar {
            if checkin.isCreatedByCurrentUser {
                ToolbarItemGroup {
                    Button {
                        viewModel.editCheckin()
                    } label: {
                        Image(systemName: "pencil")
                    }
                    
                    Button(role: .destructive) {
                        showDeleteAlert = true
                    } label: {
                        Image(systemName: "trash")
                    }
                }
            }
        }
        .alert("Xóa check-in?", isPresented: $showDeleteAlert) {
            Button("Hủy", role: .cancel) { }
            Button("Xóa", role: .destructive) {
                Task {
                    await viewModel.deleteCheckin()
                }
            }
        } message: {
            Text("Bạn có chắc muốn xóa check-in này? Hành động này không thể hoàn tác.")
        }
    }
}
```

---

### 3.4 Relationship Management Flow

#### 3.4.1 Invite Partner Screen
- **Access**: From Home screen when no relationship
- **Type**: Sheet modal

**Components:**

1. **Email Input**:
   ```
   ✉️ Email của người yêu
   ┌─────────────────────────────┐
   │ partner@example.com         │
   └─────────────────────────────┘
   ```

2. **Personal Message** (Optional):
   ```
   💌 Lời nhắn
   ┌─────────────────────────────┐
   │ Em muốn mình cùng ghi lại   │
   │ những kỷ niệm đẹp nhé! 💕   │
   └─────────────────────────────┘
   ```

3. **Send Button**

**Implementation:**
```swift
struct InvitePartnerView: View {
    @StateObject var viewModel = InvitePartnerViewModel()
    @Environment(\.dismiss) var dismiss
    
    var body: some View {
        NavigationView {
            Form {
                Section("Email") {
                    TextField("partner@example.com", text: $viewModel.email)
                        .textContentType(.emailAddress)
                        .keyboardType(.emailAddress)
                        .autocapitalization(.none)
                }
                
                Section("Lời nhắn") {
                    TextEditor(text: $viewModel.message)
                        .frame(height: 100)
                }
                
                Section {
                    Button("Gửi lời mời") {
                        Task {
                            await viewModel.sendInvitation()
                            dismiss()
                        }
                    }
                    .disabled(!viewModel.isValid)
                }
            }
            .navigationTitle("Mời người yêu")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("Hủy") { dismiss() }
                }
            }
        }
    }
}

@MainActor
class InvitePartnerViewModel: ObservableObject {
    @Published var email: String = ""
    @Published var message: String = ""
    @Published var isLoading = false
    
    var isValid: Bool {
        email.isValidEmail() && !isLoading
    }
    
    func sendInvitation() async {
        isLoading = true
        
        do {
            try await RelationshipService.shared.sendInvitation(
                email: email,
                message: message
            )
            
            // Show success
            NotificationCenter.default.post(
                name: .invitationSent, 
                object: nil
            )
        } catch {
            // Show error
            print("Error sending invitation: \(error)")
        }
        
        isLoading = false
    }
}
```

---

#### 3.4.2 Invitations Screen
- **Access**: From Profile → "Lời mời đang chờ"
- **Type**: Push navigation

**Components:**

1. **Tabs**:
   - Received (Nhận được)
   - Sent (Đã gửi)

2. **Received Invitations List**:
   ```
   ┌─────────────────────────────┐
   │ [Avatar] Trần Văn C         │
   │ tran@example.com            │
   │ "Em muốn mình cùng..."      │
   │ 2 ngày trước                │
   │ [Từ chối] [Chấp nhận]       │
   └─────────────────────────────┘
   ```

3. **Sent Invitations List**:
   ```
   ┌─────────────────────────────┐
   │ ✉️ partner@example.com      │
   │ Đang chờ phản hồi           │
   │ Gửi 5 ngày trước            │
   │ [Hủy lời mời]               │
   └─────────────────────────────┘
   ```

4. **Empty State**:
   ```
   📭
   Không có lời mời nào
   ```

**Implementation:**
```swift
struct InvitationsView: View {
    @StateObject var viewModel = InvitationsViewModel()
    @State private var selectedTab = 0
    
    var body: some View {
        VStack {
            Picker("", selection: $selectedTab) {
                Text("Nhận được").tag(0)
                Text("Đã gửi").tag(1)
            }
            .pickerStyle(.segmented)
            .padding()
            
            if selectedTab == 0 {
                ReceivedInvitationsList(
                    invitations: viewModel.receivedInvitations,
                    onAccept: { invitation in
                        viewModel.acceptInvitation(invitation)
                    },
                    onReject: { invitation in
                        viewModel.rejectInvitation(invitation)
                    }
                )
            } else {
                SentInvitationsList(
                    invitations: viewModel.sentInvitations,
                    onCancel: { invitation in
                        viewModel.cancelInvitation(invitation)
                    }
                )
            }
        }
        .navigationTitle("Lời mời")
        .onAppear {
            viewModel.loadInvitations()
        }
    }
}

struct ReceivedInvitationRow: View {
    let invitation: Invitation
    let onAccept: () -> Void
    let onReject: () -> Void
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack {
                AsyncImage(url: invitation.inviter.avatarURL) { image in
                    image.resizable()
                } placeholder: {
                    Color.gray
                }
                .frame(width: 50, height: 50)
                .clipShape(Circle())
                
                VStack(alignment: .leading) {
                    Text(invitation.inviter.fullName)
                        .font(.headline)
                    Text(invitation.inviter.email)
                        .font(.subheadline)
                        .foregroundColor(.secondary)
                }
            }
            
            if let message = invitation.message {
                Text(message)
                    .font(.body)
                    .foregroundColor(.secondary)
            }
            
            Text(invitation.createdAt.timeAgoString())
                .font(.caption)
                .foregroundColor(.secondary)
            
            HStack {
                Button("Từ chối") {
                    onReject()
                }
                .buttonStyle(.bordered)
                .foregroundColor(.red)
                
                Spacer()
                
                Button("Chấp nhận") {
                    onAccept()
                }
                .buttonStyle(.borderedProminent)
            }
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(radius: 2)
    }
}
```

---

#### 3.4.3 Accept Invitation Flow

When user taps "Chấp nhận":

1. **Show Alert** (if user already has active relationship):
   ```
   ⚠️ Cảnh báo
   
   Bạn đang có mối quan hệ với [Partner Name].
   Nếu chấp nhận lời mời này, mối quan hệ 
   hiện tại sẽ bị kết thúc.
   
   Bạn có chắc chắn muốn tiếp tục?
   
   [Hủy] [Tiếp tục]
   ```

2. **Show Date Picker Sheet**:
   ```
   Ngày bắt đầu yêu nhau
   
   [Date Picker]
   
   [Hủy] [Xác nhận]
   ```

3. **API Call** → Create relationship

4. **Show Success**:
   - Toast/Alert: "Đã kết nối với [Partner Name]"
   - Navigate to Home screen
   - Show updated relationship card

---

### 3.5 Additional Screens

#### 3.5.1 Edit Profile Screen
- Full Name
- Email (disabled)
- Phone Number
- Date of Birth
- Save Button

#### 3.5.2 Edit Check-in Screen
- Similar to Create Check-in
- Pre-filled with existing data
- Can't change location
- Can add/remove photos
- Update notes

#### 3.5.3 Location Picker Screen
- Map view
- Search bar
- Current location button
- Confirm button

---

## 4. Data Models

### 4.1 User Model

```swift
struct User: Codable, Identifiable {
    let id: String
    let email: String
    let fullName: String
    let phoneNumber: String?
    let dateOfBirth: Date?
    let avatarURL: URL?
    let createdAt: Date
    let updatedAt: Date
}
```

---

### 4.2 Relationship Model

```swift
struct Relationship: Codable, Identifiable {
    let id: String
    let partner: User
    let startDate: Date
    let status: RelationshipStatus
    let totalCheckins: Int
    let createdAt: Date
    
    var daysTogether: Int {
        Calendar.current.dateComponents([.day], from: startDate, to: Date()).day ?? 0
    }
}

enum RelationshipStatus: String, Codable {
    case active
    case ended
}
```

---

### 4.3 Checkin Model

```swift
struct Checkin: Codable, Identifiable {
    let id: String
    let locationName: String
    let latitude: Double
    let longitude: Double
    let address: String
    let notes: String?
    let checkinTime: Date
    let photos: [CheckinPhoto]
    let createdBy: User
    let createdAt: Date
    let updatedAt: Date
    
    var coordinate: CLLocationCoordinate2D {
        CLLocationCoordinate2D(latitude: latitude, longitude: longitude)
    }
    
    var thumbnailURL: URL? {
        photos.first?.thumbnailURL
    }
    
    var isCreatedByCurrentUser: Bool {
        createdBy.id == UserSession.shared.currentUser?.id
    }
}

struct CheckinPhoto: Codable, Identifiable {
    let id: String
    let url: URL
    let thumbnailURL: URL
    let caption: String?
}
```

---

### 4.4 Invitation Model

```swift
struct Invitation: Codable, Identifiable {
    let id: String
    let inviter: User
    let inviteeEmail: String
    let message: String?
    let status: InvitationStatus
    let createdAt: Date
}

enum InvitationStatus: String, Codable {
    case pending
    case accepted
    case rejected
    case expired
}
```

---

## 5. Services & Networking

### 5.1 API Client

```swift
class APIClient {
    static let shared = APIClient()
    
    private let baseURL = "https://api.nuoimi.com/api/v1"
    private let session = URLSession.shared
    
    func request<T: Decodable>(
        endpoint: APIEndpoint,
        method: HTTPMethod = .get,
        body: Encodable? = nil
    ) async throws -> T {
        var request = URLRequest(url: endpoint.url)
        request.httpMethod = method.rawValue
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        
        // Add auth token
        if let token = KeychainManager.shared.getToken() {
            request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        }
        
        // Add body
        if let body = body {
            request.httpBody = try JSONEncoder().encode(body)
        }
        
        let (data, response) = try await session.data(for: request)
        
        guard let httpResponse = response as? HTTPURLResponse else {
            throw APIError.invalidResponse
        }
        
        guard (200...299).contains(httpResponse.statusCode) else {
            throw APIError.httpError(httpResponse.statusCode)
        }
        
        return try JSONDecoder().decode(T.self, from: data)
    }
}

enum HTTPMethod: String {
    case get = "GET"
    case post = "POST"
    case put = "PUT"
    case delete = "DELETE"
}

enum APIError: Error {
    case invalidURL
    case invalidResponse
    case httpError(Int)
    case decodingError
    case networkError(Error)
}
```

---

### 5.2 Auth Service

```swift
class AuthService {
    static let shared = AuthService()
    
    func register(
        email: String,
        password: String,
        fullName: String,
        phoneNumber: String?,
        dateOfBirth: Date?
    ) async throws -> AuthResponse {
        let request = RegisterRequest(
            email: email,
            password: password,
            fullName: fullName,
            phoneNumber: phoneNumber,
            dateOfBirth: dateOfBirth
        )
        
        let response: APIResponse<AuthResponse> = try await APIClient.shared.request(
            endpoint: .register,
            method: .post,
            body: request
        )
        
        return response.data
    }
    
    func login(email: String, password: String) async throws -> AuthResponse {
        let request = LoginRequest(email: email, password: password)
        
        let response: APIResponse<AuthResponse> = try await APIClient.shared.request(
            endpoint: .login,
            method: .post,
            body: request
        )
        
        return response.data
    }
}

struct AuthResponse: Codable {
    let user: User
    let token: String
}
```

---

### 5.3 Checkin Service

```swift
class CheckinService {
    static let shared = CheckinService()
    
    func createCheckin(_ request: CreateCheckinRequest) async throws -> Checkin {
        let response: APIResponse<Checkin> = try await APIClient.shared.request(
            endpoint: .createCheckin,
            method: .post,
            body: request
        )
        return response.data
    }
    
    func getCheckins(page: Int = 1, limit: Int = 20) async throws -> [Checkin] {
        let response: APIResponse<CheckinsResponse> = try await APIClient.shared.request(
            endpoint: .getCheckins(page: page, limit: limit)
        )
        return response.data.checkins
    }
    
    func uploadPhoto(_ data: Data) async throws -> String {
        // Multipart upload logic
        // Return photo URL
    }
}
```

---

## 6. Local Storage

### 6.1 Keychain Manager

```swift
class KeychainManager {
    static let shared = KeychainManager()
    
    private let service = "com.nuoimi.app"
    
    func saveToken(_ token: String) {
        let data = token.data(using: .utf8)!
        
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: "authToken",
            kSecValueData as String: data
        ]
        
        SecItemDelete(query as CFDictionary)
        SecItemAdd(query as CFDictionary, nil)
    }
    
    func getToken() -> String? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: "authToken",
            kSecReturnData as String: true
        ]
        
        var result: AnyObject?
        SecItemCopyMatching(query as CFDictionary, &result)
        
        guard let data = result as? Data else { return nil }
        return String(data: data, encoding: .utf8)
    }
    
    func deleteToken() {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: "authToken"
        ]
        
        SecItemDelete(query as CFDictionary)
    }
}
```

---

### 6.2 UserDefaults

```swift
class UserDefaultsManager {
    static let shared = UserDefaultsManager()
    
    private let defaults = UserDefaults.standard
    
    var hasCompletedOnboarding: Bool {
        get { defaults.bool(forKey: "hasCompletedOnboarding") }
        set { defaults.set(newValue, forKey: "hasCompletedOnboarding") }
    }
    
    var notificationsEnabled: Bool {
        get { defaults.bool(forKey: "notificationsEnabled") }
        set { defaults.set(newValue, forKey: "notificationsEnabled") }
    }
}
```

---

## 7. UI/UX Guidelines

### 7.1 Color Scheme

```swift
extension Color {
    static let primaryPink = Color(hex: "FF4D6D")
    static let secondaryPink = Color(hex: "FFC2D1")
    static let lightPink = Color(hex: "FFF0F3")
    static let textPrimary = Color(.label)
    static let textSecondary = Color(.secondaryLabel)
    static let background = Color(.systemBackground)
    static let secondaryBackground = Color(.secondarySystemBackground)
}
```

---

### 7.2 Typography

```swift
extension Font {
    static let largeTitle = Font.system(size: 34, weight: .bold)
    static let title = Font.system(size: 28, weight: .semibold)
    static let title2 = Font.system(size: 22, weight: .semibold)
    static let headline = Font.system(size: 17, weight: .semibold)
    static let body = Font.system(size: 17, weight: .regular)
    static let callout = Font.system(size: 16, weight: .regular)
    static let subheadline = Font.system(size: 15, weight: .regular)
    static let footnote = Font.system(size: 13, weight: .regular)
    static let caption = Font.system(size: 12, weight: .regular)
}
```

---

### 7.3 Spacing

```swift
enum Spacing {
    static let xs: CGFloat = 4
    static let sm: CGFloat = 8
    static let md: CGFloat = 16
    static let lg: CGFloat = 24
    static let xl: CGFloat = 32
    static let xxl: CGFloat = 48
}
```

---

### 7.4 Corner Radius

```swift
enum CornerRadius {
    static let small: CGFloat = 8
    static let medium: CGFloat = 12
    static let large: CGFloat = 16
    static let pill: CGFloat = 999
}
```

---

## 8. Animations

### 8.1 Common Animations

```swift
extension Animation {
    static let gentle = Animation.spring(response: 0.3, dampingFraction: 0.7)
    static let quick = Animation.easeInOut(duration: 0.2)
    static let smooth = Animation.easeInOut(duration: 0.3)
}
```

---

### 8.2 Example Usage

```swift
// Button scale animation
Button("Check-in") {
    // Action
}
.scaleEffect(isPressed ? 0.95 : 1.0)
.animation(.gentle, value: isPressed)

// Sheet presentation
.sheet(isPresented: $showSheet) {
    CheckinDetailView()
}
.transition(.move(edge: .bottom))
```

---

## 9. Push Notifications

### 9.1 Notification Types

```swift
enum NotificationType: String {
    case invitationReceived = "RELATIONSHIP_INVITATION_RECEIVED"
    case invitationAccepted = "RELATIONSHIP_INVITATION_ACCEPTED"
    case relationshipEnded = "RELATIONSHIP_ENDED"
    case partnerCheckin = "PARTNER_CHECKIN_CREATED"
}
```

---

### 9.2 Handling Notifications

```swift
class NotificationManager: NSObject, UNUserNotificationCenterDelegate {
    static let shared = NotificationManager()
    
    func registerForNotifications() {
        UNUserNotificationCenter.current().delegate = self
        
        UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { granted, error in
            if granted {
                DispatchQueue.main.async {
                    UIApplication.shared.registerForRemoteNotifications()
                }
            }
        }
    }
    
    // Handle notification when app is in foreground
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification,
        withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void
    ) {
        completionHandler([.banner, .sound, .badge])
    }
    
    // Handle notification tap
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse,
        withCompletionHandler completionHandler: @escaping () -> Void
    ) {
        let userInfo = response.notification.request.content.userInfo
        
        if let typeString = userInfo["type"] as? String,
           let type = NotificationType(rawValue: typeString) {
            handleNotification(type: type, userInfo: userInfo)
        }
        
        completionHandler()
    }
    
    private func handleNotification(type: NotificationType, userInfo: [AnyHashable: Any]) {
        switch type {
        case .invitationReceived:
            // Navigate to Invitations screen
            break
        case .invitationAccepted:
            // Refresh Home screen
            break
        case .relationshipEnded:
            // Show alert & refresh
            break
        case .partnerCheckin:
            if let checkinId = userInfo["checkin_id"] as? String {
                // Navigate to Check-in detail
            }
        }
    }
}
```

---

## 10. Error Handling

### 10.1 Error Display

```swift
struct ErrorBanner: View {
    let message: String
    
    var body: some View {
        HStack {
            Image(systemName: "exclamationmark.triangle.fill")
                .foregroundColor(.red)
            Text(message)
                .font(.subheadline)
        }
        .padding()
        .background(Color.red.opacity(0.1))
        .cornerRadius(8)
    }
}
```

---

### 10.2 Loading States

```swift
struct LoadingView: View {
    var body: some View {
        VStack {
            ProgressView()
            Text("Đang tải...")
                .font(.subheadline)
                .foregroundColor(.secondary)
        }
    }
}
```

---

## 11. Testing Strategy

### 11.1 Unit Tests
- ViewModels logic
- Service layer
- Utilities & extensions

### 11.2 UI Tests
- Key user flows
- Navigation
- Form validation

---

## 12. Accessibility

- VoiceOver support
- Dynamic Type support
- High contrast colors
- Button hit areas: minimum 44x44pt

---

## 13. Localization

Hỗ trợ ngôn ngữ:
- Tiếng Việt (default)
- English (future)

```swift
// Localizable.strings (vi)
"home.title" = "Trang chủ";
"checkin.create" = "Check-in";
"profile.logout" = "Đăng xuất";
```

---

## 14. Privacy & Permissions

### 14.1 Info.plist Keys

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Chúng tôi cần vị trí của bạn để đánh dấu nơi bạn đang ở</string>

<key>NSCameraUsageDescription</key>
<string>Chúng tôi cần truy cập camera để chụp ảnh check-in</string>

<key>NSPhotoLibraryUsageDescription</key>
<string>Chúng tôi cần truy cập thư viện ảnh để chọn ảnh</string>
```

---

## 15. Performance Optimization

### 15.1 Image Loading
- Use Kingfisher for caching
- Load thumbnails first
- Lazy loading in lists

### 15.2 Data Fetching
- Pagination for long lists
- Cache frequently accessed data
- Background refresh

---

## 16. Future Enhancements

1. **Memories/Stories**: Auto-generate yearly memories
2. **Widgets**: Home screen widget showing days together
3. **Apple Watch App**: Quick check-in
4. **Siri Shortcuts**: Voice check-in
5. **iCloud Backup**: Sync data across devices
6. **Export Data**: Export all check-ins as PDF/album
7. **Filters & Stickers**: Fun photo editing
8. **Collaborative Calendar**: Plan future dates
9. **Couple Challenges**: Gamification
10. **Anniversary Reminders**: Smart notifications

---

**Document Version:** 1.0  
**Last Updated:** 2024-01-01  
**Author:** Claude (Anthropic)
