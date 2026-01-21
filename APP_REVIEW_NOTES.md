# App Review Notes for Apple Submission

Copy and paste this into the **"Notes"** section when submitting to App Store Connect:

---

## PRIVACY & DATA USAGE CLARIFICATION

**Bahiran Delivery** is a food delivery application serving Ethiopian restaurants and customers. All data collection is strictly for core app functionality, not for tracking purposes.

### DATA COLLECTION PURPOSES:

**1. LOCATION DATA (Precise Location)**
- **Purpose:** Display nearby restaurants based on user location
- **Purpose:** Calculate delivery distances and fees
- **Purpose:** Provide real-time delivery tracking on map
- **NOT used for:** Advertising, cross-app tracking, or third-party data sharing
- **Privacy Label:** App Functionality, Product Personalization

**2. PHYSICAL ADDRESS**
- **Purpose:** Deliver food orders to the correct delivery location
- **Purpose:** Save delivery addresses for user convenience
- **NOT used for:** Advertising, marketing to third parties, or data brokerage
- **Privacy Label:** App Functionality

**3. PHONE NUMBER**
- **Purpose:** User account creation and authentication
- **Purpose:** Order status communications
- **Purpose:** Delivery coordination
- **NOT used for:** Advertising or third-party sharing
- **Privacy Label:** App Functionality

**4. USER ID & ORDER DATA**
- **Purpose:** Manage user accounts and order history
- **Purpose:** Provide customer support
- **NOT used for:** Cross-app tracking or advertising
- **Privacy Label:** App Functionality

### FIREBASE INTEGRATION:

We use Firebase Realtime Database solely for:
- Real-time delivery tracking (showing delivery person location to customer)
- Order status updates

We do **NOT** use:
- Firebase Analytics for advertising
- Firebase Crashlytics for third-party data sharing
- Any advertising or attribution SDKs

### TRACKING & PRIVACY:

**We do NOT track users** according to Apple's definition:
- ❌ No linking of user data with third-party data for advertising
- ❌ No data broker partnerships
- ❌ No cross-app tracking
- ❌ No advertising attribution

**Therefore:**
- ✅ App Tracking Transparency (ATT) is not required
- ✅ All privacy labels updated to reflect "App Functionality"
- ✅ "Used for Tracking" set to NO for all data types

### GUEST BROWSING (Guideline 5.1.1 Compliance):

Users can browse restaurants and menus without creating an account. Registration is only required for account-based features:
- Placing food orders (checkout)
- Viewing order history
- Managing delivery addresses

### TEST ACCOUNT:

**Phone:** +251912345678  
**Password:** TestUser123!  
**Note:** Use any 6-digit OTP for testing (demo mode enabled)

### TESTING INSTRUCTIONS:

1. **Guest Browsing:** Tap "Continue as Guest" on welcome screen
2. **Browse Without Login:** View restaurants, menus, and food items
3. **Login Requirement:** Only required when attempting to checkout
4. **Delivery Tracking:** Place a test order to see real-time tracking feature

### REGIONAL VARIATIONS:

This app serves Ethiopian restaurants and operates primarily in Ethiopia. No behavioral differences across regions.

---

**App Complies With:**
- ✅ Guideline 5.1.1 (Account Sign-In) - Guest browsing enabled
- ✅ Guideline 5.1.2 (Data Use and Sharing) - No tracking, functional data only
- ✅ All location data used for app functionality (delivery service)
- ✅ Privacy labels accurately reflect data usage

Thank you for reviewing our submission!

---

**Developer Contact:**
- Available for questions via App Store Connect
- Response time: Within 24 hours

