# TODO: Sync Cart with Firestore

## Steps to Complete

- [x] Add toJson and fromJson methods to CartItem class in lib/providers/cart_provider.dart
- [x] Add imports for async, firebase_auth, and cloud_firestore at the top of lib/providers/cart_provider.dart
- [x] Change _items to non-final and add new properties (_userId, _authSubscription, _auth, _firestore) to CartProvider class
- [x] Add constructor to CartProvider to listen to auth state changes and handle login/logout
- [x] Add _fetchCart method to load cart from Firestore
- [x] Add _saveCart method to save cart to Firestore
- [x] Update addItem method to call _saveCart after changes
- [x] Update removeItem method to call _saveCart after changes
- [x] Add dispose method to cancel auth subscription
- [x] Test the implementation: restart app, login, add/remove items, close/reopen, logout/login
