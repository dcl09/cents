# Cents

Mobile supermarket price comparison application, developed in React Native with Expo and Firebase. It allows the user to manage a price-optimized shopping list, search for nearby supermarkets and track purchases in real time through an interactive checklist.

---

### Project Preview

<p align="center">
  <a href="assets/demo.mp4"><b>Watch Video Demo</b></a>
</p>

---

## Table of Contents

- [How to Run the Application](#how-to-run-the-application)
- [Business Modeling](#business-modeling)
  - [Product Vision](#product-vision)
  - [Features and Assumptions](#features-and-assumptions)
- [Requirements](#requirements)
  - [User Stories](#user-stories)
  - [Domain Model](#domain-model)
- [Architecture and Design](#architecture-and-design)
  - [Logical Architecture](#logical-architecture)
  - [Physical Architecture](#physical-architecture)
  - [Vertical Prototype](#vertical-prototype)
- [Requirements Validation](#requirements-validation)
- [Project Management](#project-management)
  - [Sprint 0](#sprint-0)
  - [Sprint 1](#sprint-1)
  - [Sprint 2](#sprint-2)
  - [Sprint 3](#sprint-3)
  - [Final Delivery](#final-delivery)
  - [Final Application Validation](#final-application-validation)
- [Team](#team)

Contributions are expected exclusively from the initial team, but we may open them to the community after the course, in all areas and topics: requirements, technologies, development, experimentation, testing, etc...

Get in touch with us!

## Thank you!

## How to Run the Application

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS version recommended)
- [Expo Go](https://expo.dev/go) installed on the mobile device (iOS or Android)

### Installation

```bash
git clone <repository-url>
cd <project-folder>
npm install
```

### Execution

```bash
# Start in Expo Go mode
npx expo start --go

# Clear cache (recommended in case of unexpected errors)
npx expo start --go -c
```

After starting, open the **Expo Go** application on the device and scan the QR code displayed in the terminal.

### Local Build with EAS

1. Install the EAS CLI globally:

```bash
npm install -g eas-cli
```

2. Log in to the Expo account:

```bash
eas login
```

3. Run the build locally:

```bash
# Android (generates .apk file)
eas build --profile development --platform android --local

# iOS (requires macOS with Xcode; generates build for Simulator)
eas build --profile development --platform ios --local
```

> Building local builds requires the respective mobile development environment (e.g. Android Studio for Android).

---

## Business Modeling

### Product Vision

Cents is an application focused on simplifying, organizing and optimizing supermarket shopping. The central goal is to allow the user to search for products intuitively, add them to a list and quickly identify the most economical options.

The application adapts to each user's consumption profile: those who prefer maximum savings can combine products from several stores; those who prefer convenience can restrict the results to a single supermarket. The interactive checklist feature supports the user while moving around the store, reducing forgetfulness and speeding up the shopping process.

### Features and Assumptions

**Features**

- **Product Search by Category:** exploration and addition of products to the shopping list, organized by their respective categories.
- **Price Optimization (Mix/Single Store Toggle):** switching between calculating the best absolute price (combining products from different stores) and restricting to a single store.
- **Interactive Shopping Checklist:** viewing mode oriented to the moment of purchase, in which clicked products become marked, turn grey and move to the end of the list.
- **Supermarket and Opening Hours Search:** locating nearby supermarkets based on the device's GPS or a manually entered location (via the Photon API), with display of opening hours.
- **User System (Account vs. Guest):** access to the application as a guest or through a registered account, with additional features for authenticated users.
- **Cloud Synchronization:** automatic, real-time synchronization of the shopping list with Firestore, for users with a registered account.
- **Secure Account Management:** password recovery and email change with verification via confirmation message.
- **Interface Customization (Dark/Light Mode):** support for light and dark mode, adapted to the user's preferences.

**Assumptions**

- The application uses Firebase as the main infrastructure for authentication (Auth) and real-time database (Firestore).
- The products, supermarkets and opening hours present in Firestore are simulated data (mocks) for proof-of-concept purposes.
- The search and conversion of manual locations depend on the external Photon API.
- An active internet connection is required for cloud synchronization, supermarket search and authentication operations.

---

## Requirements

### User Stories

The user stories were created and managed in [GitHub Projects](https://github.com/orgs/FEUP-LEIC-ES-2025-26/projects).

**Authentication and Account Management**

- As a user, I want to be greeted by an initial screen with clear options to log in with an account or access as a guest.
- As an unregistered user, I want to create an account in the application, in order to save and synchronize my shopping list.
- As a registered user, I want to log in to the application, in order to access my saved information.
- As a registered user, I want to have access to an account tab to view my profile (name and generic photo).
- As a registered user, I want to be able to recover my password and change my email securely, to guarantee access and the security of my account.

**Supermarkets and Location**

- As a user, I want to search for supermarkets near me using my current location or a location I define manually.
- As a user, I want to filter the list of supermarkets by distance and check whether they are open.
- As a user, I want to consult the opening hours of supermarkets to plan my shopping.

**Products and Shopping List**

- As a user, I want to search and explore products organized by category.
- As a user, I want to add products to my shopping list and manage their quantities on a dedicated screen.
- As a user, I want to view the basic product data and compare its prices across different supermarkets.
- As a user, I want to choose between the best absolute price option (mix of supermarkets) or restrict the products to a specific store.
- As a user, I want an interactive checklist of the products to buy, in which clicked items become marked, turn grey and move to the bottom of the list, to organize myself during shopping.

**Customization**

- As a user, I want to choose the application theme (light or dark mode) so that the interface adjusts to my preferences.

### Domain Model

<p align="center">
  <img src="docs/domain/domain_model.png"/>
</p>

The domain model is composed of 13 classes that represent the central concepts of the system. The main entity is the `RegisteredUser`, which owns a `Cart` with `CartItems` and `Products`, a list of `Favorites`, `FavoriteCarts` and `CartHistory`. The `Supermarkets` have `Location`, `OpeningHours` and practice prices via `ProductPrice`. The `AnonymousUser` can use the `Cart`, without access to the exclusive features of registered users.

For more details: [Domain Model PDF](docs/domain/domain_model.pdf)

---

## Architecture and Design

The application architecture follows a layered organization, separating the user interface from the business logic. The presentation layer is composed of screens and reusable components; the application logic is managed by hooks and shared utilities. This separation facilitates the maintenance and evolution of the code throughout the project.

### Logical Architecture

<p align="center">
  <img src="docs/architecture/package_diagram.png"/>
</p>

The logical architecture organizes the system into four layers:

- **Presentation:** Navigation, Screens, Components
- **Logic:** Hooks, Utils
- **Data:** Firebase Config, Constants
- **External Services:** Firebase Firestore, expo-location, Firebase Auth

The screens use the components and hooks; the hooks use utilities and access Firebase and the GPS.

For more details: [Package Diagram PDF](docs/architecture/package_diagram.pdf)

### Physical Architecture

<p align="center">
  <img src="docs/architecture/deployment_diagram.png"/>
</p>

The application runs on a mobile device (iOS/Android) in React Native with Expo, communicating with Firebase Cloud (Firestore, Auth, Storage) via HTTPS/REST. The GPS is accessed natively via `expo-location` and the data is persisted locally via `AsyncStorage`. Distribution is done through the App Store (iOS) and Google Play (Android).

For more details: [Deployment Diagram PDF](docs/architecture/deployment_diagram.pdf)

### Vertical Prototype

The vertical prototype implemented in Sprint 0 focuses on the central functionality of supermarket search and location, validating the feasibility of native integrations with React Native and Expo.

Through integration with the device's GPS and Firestore, the system reads the user's coordinates, extracts the active stores, calculates the distance via the Haversine formula and checks whether each store is within its opening hours. The results are presented in a list searchable by name.

**Screenshots**

<p align="center">
  <img src="https://github.com/user-attachments/assets/41349838-7a1d-4079-bcb0-981c1112f3ce" alt="Supermarkets screen" width="220"/>
  &nbsp;&nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/207221c1-1f40-4ebb-8c87-7c5362ef20f1" alt="Login screen" width="220"/>
  &nbsp;&nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/39ace270-a021-454c-9985-77a25ffe72a2" alt="Registration screen" width="220"/>
</p>

> In this iteration, some interactive elements were not yet fully operational. These are part of the features implemented in the following sprints.

---

## Requirements Validation

At the beginning of the project, a questionnaire was carried out with the target audience (21 responses) to validate the usefulness of the application and identify the priority features. This process informed the composition of the Product Backlog based on quantitative data.

Form: [https://tally.so/r/pbWPjV](https://tally.so/r/pbWPjV)

### Results

<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/e03d1339-175f-4b4d-b103-bc9f4ff6653f" alt="Feature Ranking and Feedback" width="100%" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/a657fe3e-bca8-477f-9e18-9df8b4705da4" alt="Consumption Habits and Idea Adoption" width="100%" />
    </td>
  </tr>
</table>

### Main Conclusions and Impact on the PBL

- **Checklist Prioritization:** 95.2% of users consider it important to plan their shopping (38.1% always make a list; 57.1% do so occasionally). This result led to the prioritization of the interactive checklist (Issue #117) as a substitute for the traditional paper list flow.
- **Guest Mode Implementation:** 95.2% of respondents rated the main idea with a score equal to or greater than 4 out of 5. To reduce friction on first access and preserve this user base, the mandatory registration was removed, adopting an asynchronous guest mode via Firebase.
- **Savings vs. Convenience Toggle:** 47.6% of respondents actively look for the supermarket with the best promotions and 28.6% go to several stores in the same week, while 23.8% prioritize the convenience of a single store. This distribution validated the development of the bifunctional optimization algorithm in the cart.
- **Feature Cut:** list sharing obtained the lowest rating in the priority ranking (average of 5.0, isolated last place). Given the pronounced rejection or indifference ratio, the feature was removed from the operational backlog to ensure the timely delivery of the critical components.

---

## Project Management

Project management is done through GitHub Projects, where all user stories, tasks and the progress of each sprint are recorded and tracked. The project board is not included in this repository.

**Definition of Ready**

- The user story has an associated mockup.
- The user story was estimated by the team.
- The user story has defined acceptance tests.
- The user story is in the Sprint Backlog on the project board.

**Definition of Done**

- The pull request was reviewed and approved.
- The acceptance tests and unit tests passed.
- The feature was tested on a real mobile device.

---

### Sprint 0

#### Project Board

Start of Sprint 0

<img src="https://github.com/user-attachments/assets/c9895e69-902e-4f84-b09b-e9cce8d15fd0" width="500"/>

End of Sprint 0

<img src="https://github.com/user-attachments/assets/af3f3cbb-e863-42df-bf2a-97560e450794" width="500"/>

#### Implemented Features

- Supermarket search by @dcl674: search page for supermarkets, showing the name and the status of the supermarket
- Login page by @JoseSantos56: complete login page connected to Firebase Auth
- Registration page by @JoseSantos56: complete registration page connected to Firebase Auth
- DependaBot and DevOps scripts by @bcdtrak

#### Retrospective

**What went well**

- Prototype Design: the team implemented a functional prototype centered on the main functionality of the application, demonstrating the purpose of the product.

**What to do differently**

- Work Distribution: the distribution of tasks was unbalanced, with some members implementing significantly more than others. This point was addressed in the following sprint.

**Open questions**

- Strategy to populate the product database (manually or via API), necessary for the correct functioning of the search feature.

---

### Sprint 1

#### Project Board

Start of Sprint 1

<img src="https://github.com/user-attachments/assets/1f17db93-e08f-4519-a364-1f81d29f621b" width="700"/>

End of Sprint 1

<img src="https://github.com/user-attachments/assets/d3cb314f-12b0-4548-a220-ba8aba578d28" width="700"/>

#### Implemented Features

- Product search by @dcl674
- Location selection by @bcdtrak
- Filters by distance and store status (open/closed) by @dcl674
- Personal profile page by @lluissampaio
- Login page by @JoseSantos56
- Registration page by @JoseSantos56

#### Retrospective

**What went well**

- Parallel Implementation: three features were implemented simultaneously and integrated without significant conflicts.
- Work Distribution: the workload was distributed more evenly compared to the previous sprint.

**What to do differently**

- Communication: communication between team members was scarce, making the implementation of some planned features difficult. More regular check-ins were established for the following sprint.

**Open questions**

- Definition of the connection strategy between the user's cart and the database, to access the metadata needed in the price calculations.

---

### Sprint 2

#### Project Board

Before

<img width="892" height="854" alt="image" src="https://github.com/user-attachments/assets/44579dcd-3539-4cb7-9998-4eb65aabc20b" />

After

<img width="539" height="877" alt="image" src="https://github.com/user-attachments/assets/7fecc664-1554-4190-9f52-6e16f7edfa26" />

#### Implemented Features

- **Initial Screen** by @lluissampaio: landing page with login, registration and guest entry options.
- **Products Page** by @dcl674: display of prices in several supermarkets, with additional data (Nutriscore, Ecoscore, quantity) and addition to the cart.
- **Supermarket Opening Hours Page** by @bcdtrak: consultation of the full opening hours of the selected supermarket.
- **Shopping Cart** by @lluissampaio: management of the shopping list with a toggle between the best absolute price (mix of supermarkets) and restriction to a single store; integration with Firestore.
- **Account Recovery and Management** by @JoseSantos56: password recovery screen and email verification logic when changing user data.
- **Dark/Light Mode** by @bcdtrak: support for switching between light and dark mode throughout the application.

#### Retrospective

**What went well**

- Parallel Implementation: six features implemented simultaneously and integrated without relevant conflicts.
- Work Distribution: workload distributed evenly, with increased productivity compared to the previous sprint.

**What to do differently**

- Organization: the team could have planned the task scheduling better to complete the features earlier in the sprint period.

**Open questions**

- Strategy to strengthen the security of the application.

#### AI Tools Used

Gemini, GLM, Claude, Deepseek.

#### Relevant Prompts

1. How to resolve the project dependencies?
2. The application is not opening in Expo Go; how to resolve it?
3. The GitHub Actions workflow is not uploading the build artifacts; how to fix it?
4. How does Zustand work? Explanation of the installation and specific syntax.
5. What to do to synchronize Firestore with `users/{uid}/cart/default` through a hook?

#### AI-Generated Code

- `package.json`
- `firebaseConfig.js`
- Part of `/store/useCartStore.js`

> AI was used as an implementation and debugging assistant. No PBI was entirely generated by AI.

---

### Sprint 3

#### Project Board

Before

<img width="540" height="874" alt="image" src="https://github.com/user-attachments/assets/a25e0025-34a5-4fe0-b737-f4b8a8e0cf3a" />


After

<img width="541" height="900" alt="image" src="https://github.com/user-attachments/assets/9b626410-e32a-4c76-a14f-1dd3c3129de8" />



#### Implemented Features

- **Product Search by Category** by @dcl674: filtering products by category to optimize the selection process.
- **Profile Editing** by @lluissampaio: customization of the user's account data.
- **Account Management** by @lluissampaio: section for changing security information and maintaining the account.
- **Help Page** by @lluissampaio: guidance page for the user on how to use the application.
- **Interactive Checklist** by @bcdtrak: in-store usage mode in which clicked products become marked, turn grey and move to the end of the list.
- **"About Us" Page** by @noloseiiird: credits to the application authors.
- **Text Clear Button** by @noloseiiird: shortcut in the search bars to quickly erase the entered text.
- **Promotions Highlight** by @JoseSantos56: display of the products with the best price per supermarket, showing the current price and the original price for comparison.
- **Eco-Friendly Products** by @JoseSantos56: dedicated section for sustainable products with a visual indicator (icon/green) for easy identification.

#### Retrospective

**What went well**

- Parallel Implementation: seven features implemented and integrated simultaneously without conflicts.
- Organization: the team used the available management frameworks more effectively, accelerating the integration of the features.

**What to do differently**

- Task Delegation: the work distribution was slightly unbalanced, which conditioned the pace of development of new features.
- Communication: despite the improvement compared to the beginning of the project, communication proved to be occasionally insufficient, generating unnecessary repetition of tasks.

**Open questions**

- Structuring the demo and preparing the final pitch.

#### AI Tools Used

Gemini, GLM, Claude, Deepseek.

#### Relevant Prompts

- "Detox is taking too long to complete the tests; can you analyze the configuration file and propose changes to improve performance?"
- "I'm getting a build error in Detox; can you help identify the cause?"

#### AI-Generated Code

- `.detoxrc.js`

> AI was used as an implementation and debugging assistant. No PBI was entirely generated by AI.

---

#### Final Application Validation

In the final phase of the project, a questionnaire focused on the interface and usability was carried out (with the participation of 5 respondents) to validate the final result of the application, the clarity of the developed features and the intention of adoption by users. This process was fundamental to confirm whether the needs identified at the beginning of the project were effectively resolved in the final version.

Form: [https://tally.so/r/68MNXJ](https://tally.so/r/68MNXJ)

### Results

<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/deec04c1-8c24-47db-b6ba-e5cb98c0c88d" alt="Feature Ranking and Feedback" width="100%" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/05979774-f2fb-4b25-be8c-438042d174dd" alt="Consumption Habits and Idea Adoption" width="100%" />
    </td>
  </tr>
</table>

**Main Conclusions and Final Feedback:**

  Design and Onboarding Approval: 80% of users (4 out of 5) consider the initial design to be polished, modern and trustworthy, with the remaining 20% stating that it looks good. The implementation of the quick "Guest" entry alongside account creation obtained an absolute approval rate, with 100% of respondents rating the intuition and usefulness of this approach with the maximum score of 5 stars.

  Cart Optimization Success: The "Best Price" vs. "Single Store" Toggle consolidated itself as the central element of the application, being considered by 100% of respondents as the most valuable feature of Cents. For 80% of respondents, the understanding of this mechanic through the interface is completely clear. In practical day-to-day use, 60% would mostly use the "Store Mix" to maximize savings, while 40% would alternate between the two options depending on the week's needs.

  In-Store Experience and Information Effectiveness: The Interactive Checklist, developed to support the user in person at the supermarket, registered strong acceptance, with an average of 4.8 out of 5 stars regarding its usefulness and ease of use (80% of respondents gave 5 stars). Simultaneously, 100% of the sample considered that the information presented on the product detail page is complete and easy to read.

  High Adoption Intention: The final balance reveals excellent receptivity to the product: if Cents were available today in the app stores, 100% of respondents would use the tool in their shopping (with 60% saying they would definitely use it and 40% probably use it). The qualitative feedback described the experience in three words with adjectives such as "fast", "easy", "effective" and "innovative", with the suggestion arising to integrate the operation with points systems (such as those of Pingo Doce) for future iterations.

### Final Delivery

#### Perceived Business Value

The application implements all the features needed to fulfill its central purpose: identifying the most economical shopping combination based on the prices practiced by the available supermarkets. Additionally, it includes the consultation of opening hours for prior planning and the interactive checklist for real-time tracking during shopping. The integration between features is cohesive and results in a fluid user experience with a low learning curve.

#### External Quality (Usability)

The interface follows modern design standards and meets usage expectations. The interactions are intuitive and well integrated, without hidden features. The degree of discoverability is high, allowing the user to internalize the application flow quickly.

#### Internal Quality (Code Quality)

The code follows the standard structure of React Native projects, organized in folders by library type. This structure produces modular, extensible and self-documenting code. The quality evolved gradually throughout the sprints, as the team incorporated good development practices in React Native. The DevOps pipeline includes a formatting and style verification workflow, which increased the readability and consistency of the codebase. The test coverage is extensive, including five acceptance tests that cover the main user interaction flows.

---

### Pitch

"Imagine you're at the supermarket with a paper shopping list, not knowing if you're paying more than you should. Or worse, getting home and realizing that the same product was 30% cheaper somewhere else.
This is exactly the problem that Cents solves.
Cents is a mobile application that helps you do your supermarket shopping more intelligently and economically. Developed by Software Engineering students from FEUP, the app allows you to search for products, compare prices between supermarkets and build an optimized shopping list, all in one place.
How does it work?
You search for a product, see the prices in all available supermarkets and add it to your list. The algorithm automatically calculates the cheapest combination, whether in a single supermarket for convenience, or in several to maximize savings. You choose.
When you're in the store, you use the interactive checklist to tick off the products as you put them in the cart. No paper, no confusion.
What sets us apart?
We're not just a price comparator. We're a shopping tool from start to finish,from searching at home to the moment you're in the supermarket aisle.
The app works with an account or as a guest, has dark mode, location of nearby supermarkets with real-time opening hours, and cloud list synchronization so you never lose your data.
The numbers say it al. In our initial questionnaire, 95% of users considered the idea useful, and almost half admit to actively looking for supermarkets with better promotions.
Cents doesn't promise miracles. It promises that you will never pay more than you should again.
Buy cheaper, always."

---

## Team

| Name                                      |  Github  |
| ----------------------------------------- | ----------- |
| Pedro Melo                                | [noloseiiird](https://github.com/noloseiiird)|
| Daniel Lobo                               | [dcl09](https://github.com/dcl09) |
| Luís Sampaio                              | [lluissampaio](https://github.com/lluissampaio) |
| José Santos                               | [JoseSantos56](https://github.com/JoseSantos56) |
| Contributor                               | |
