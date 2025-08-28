# Blinkit for Clothes - Quick Commerce App

## 1. Project Overview

This document outlines the development of a Flutter-based quick commerce application for clothing, designed for both Android and iOS platforms. The app aims to provide a user experience similar to Blinkit, focusing on ultra-fast delivery (within 20 minutes) of clothing items globally.

**Target Audience:**
*   **Customers:** Users looking for quick and convenient clothing purchases.
*   **Merchants:** Clothing businesses and individuals who want to sell their products through the platform.
*   **Delivery Agents:** Individuals who will pick up and deliver clothing orders.

**Key Selling Proposition:**
*   **20-Minute Delivery:** Unmatched speed in clothing delivery.
*   **Blinkit-like UI/UX:** Familiar and intuitive interface for a seamless shopping experience.
*   **Diverse Clothing Options:** A wide range of clothing items from various merchants.

## 2. Style, Design, and Features Implemented

### 2.1 Visual Design & Aesthetics

The application will adhere to modern Material Design 3 principles, prioritizing a clean, intuitive, and visually appealing interface.

*   **Modern Components:** Utilize Flutter's rich set of Material widgets.
*   **Balanced Layout:** Emphasis on clean spacing, clear typography, and a visually harmonious arrangement of elements.
*   **Mobile Responsiveness:** The UI will adapt seamlessly to different screen sizes (mobile and web).
*   **Theming:** Comprehensive light and dark theme support using `ColorScheme.fromSeed` for Material 3.
*   **Typography:** Custom fonts (via `google_fonts`) for expressive and relevant typography, with varied font sizes for emphasis (hero text, headlines, body text).
*   **Color Palette:** A vibrant and energetic color scheme with a wide range of hues, derived from a primary seed color.
*   **Texture:** Subtle noise texture on backgrounds to add a premium, tactile feel.
*   **Visual Effects:** Multi-layered drop shadows for depth, especially for cards and interactive elements, creating a "lifted" or "glowing" effect.
*   **Iconography:** Modern, interactive icons to enhance user understanding and navigation.
*   **Interactivity:** Buttons, checkboxes, sliders, lists, etc., will have elegant shadows and color use for a "glow" effect, providing clear feedback.

### 2.2 Core Features

#### 2.2.1 Customer Facing Features
*   **Product Browsing:**
    *   Categorized product listings (e.g., Men, Women, Kids, Accessories).
    *   Search functionality for specific items.
    *   Product detail pages with images, descriptions, sizes, prices, and reviews.
*   **Shopping Cart:** Add, remove, and update quantities of items.
*   **Checkout Process:** Secure payment gateway integration.
*   **Order Tracking:** Real-time updates on delivery status.
*   **User Authentication:** Secure login/registration.
*   **Profile Management:** User settings, order history, saved addresses.

#### 2.2.2 Merchant Facing Features
*   **Merchant Registration/Login:** Secure account creation and management.
*   **Product Upload:** Interface to add new products, including:
    *   Product name, description.
    *   Category, sub-category.
    *   Sizes, colors, available stock.
    *   Multiple high-quality images.
    *   Pricing.
*   **Inventory Management:** View and update product stock.
*   **Order Management:** View incoming orders, update order status.
*   **Sales Analytics (Basic):** Overview of sales performance.

#### 2.2.3 Delivery Agent Facing Features
*   **Delivery Agent Registration/Login:** Secure account creation and management.
*   **Available Orders List:** View nearby orders awaiting pickup.
*   **Order Acceptance/Rejection:** Agents can accept or reject delivery requests.
*   **Navigation & Route Optimization:** Integration with mapping services for efficient delivery.
*   **Delivery Status Updates:** Mark orders as picked up, delivered, etc.
*   **Earnings Dashboard:** Track delivery earnings and history.

## 3. Current Plan and Steps

### 3.1 Step 1: Initial Project Setup and Theming

This step focuses on establishing the foundational structure of the Flutter application, including dependency management, basic routing, and robust theming.

**Actions:**
1.  **Add Dependencies:** Add `firebase_core`, `firebase_ai`, `provider`, `go_router`, and `google_fonts` to `pubspec.yaml`.
2.  **Initialize Firebase:** Configure Firebase in `lib/main.dart` with `DefaultFirebaseOptions`.
3.  **Implement ThemeProvider:** Create a `ThemeProvider` using `ChangeNotifier` and `provider` to manage light/dark/system themes.
4.  **Define App-wide ThemeData:** Create `lightTheme` and `darkTheme` using `ThemeData.fromSeed` and `GoogleFonts` for typography, including `AppBarTheme` and `ElevatedButtonThemeData`.
5.  **Configure GoRouter:** Set up initial `go_router` configuration in `lib/main.dart` with routes for:
    *   `/` (Home Screen)
    *   `/merchant_login` (Merchant Login Screen)
    *   `/delivery_agent_login` (Delivery Agent Login Screen)
6.  **Create Placeholder Screens:** Implement basic `StatelessWidget`s for `HomeScreen`, `MerchantLoginScreen`, and `DeliveryAgentLoginScreen`.
7.  **Integrate Theme Toggles:** Add theme toggle buttons (light/dark/system) to the `AppBar` of the `MyHomePage` (which will be the `HomeScreen`).
8.  **Run `flutter pub get` and `flutter format .`**: Ensure dependencies are installed and code is formatted correctly.
9.  **Add Firebase MCP server configuration**: Add the Firebase MCP server configuration to `.idx/mcp.json`.
