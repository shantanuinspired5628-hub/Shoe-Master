Shoe Master

Find Your Perfect Fit.

Shoe Master is an Android e-commerce app for buying shoes. Browse sneakers, running, formal, casual and kids' footwear, save favorites, and check out in a few taps.

Features
Splash screen with animated logo
Home screen with auto-scrolling offer banner, categories, featured and all-products grid
Real-time search and category filtering
Product details with size and color selection, quantity control and ratings
Wishlist (add/remove with heart icon)
Cart with live badge counter, quantity updates and order summary
Free shipping above the threshold amount
Checkout with shipping address form and payment method selection
Order success screen with order ID
Sale / New / Hot product badges and discount percentages
Tech Stack
Language: Java
IDE: Android Studio
UI: XML layouts, Material Design 3, CardView, RecyclerView, ViewPager2
Image loading: Glide
Min SDK: 21 (Android 5.0)
Target SDK: 34
Project Structure
app/src/main/java/com/shopease/app/
├── activities/   Splash, Main, ProductDetail, Cart, Checkout, OrderSuccess, Wishlist, Search
├── adapters/     Product, Category, Banner, Cart adapters
├── models/       Product, CartItem, Category
└── utils/        CartManager, WishlistManager, DataProvider (sample data)
Getting Started
Clone or extract the project.
Open Android Studio and choose Open, then select the project folder.
Wait for Gradle sync to finish.
Run on an emulator or a physical device.

An internet connection is required to load product images.

Customization
Products and categories: edit utils/DataProvider.java
Brand colors: edit res/values/colors.xml
App name: edit res/values/strings.xml
Notes
Product data is stored locally as sample data. There is no backend, login or real payment processing.
Cart and wishlist reset when the app is closed.
Future Improvements
User login and registration
Backend API (Firebase or REST)
Real payment gateway integration
Order history and tracking
Persistent cart and wishlist
License

This project is for learning and demonstration purposes.
