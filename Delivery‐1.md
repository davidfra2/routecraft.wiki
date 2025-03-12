# 1.1 purpose 

RouteCraft is a mobile application designed to help tourists visiting Medellín discover personalized routes based on their location and interests. Using artificial intelligence, the app generates optimized real-time itineraries to enhance travelers' experiences.

## 1.2 

Product: Mobile application for generating personalized routes.
 Main Functions:
Real-time optimized itinerary creation.
Integration with geolocation systems.
Recommendations based on traffic and weather conditions.
Adaptable interface for different types of travelers.
User evaluations and feedback.
User calendar generation.
Estimated time alerts for visits.
Route history and suggestions based on previous trips.
Objectives:
Enhance the experience of tourists in Medellín.
Optimize travel time.
Support local business promotion.

 ## 1.3

1.3.1 Product Perspective
RouteCraft is a standalone application integrated with external mapping and traffic services.
1.3.2 Product Functions
Real-time route generation.
Route adaptation based on traffic conditions.
Place recommendations based on user preferences.
User evaluations and feedback.
1.3.3 User Characteristics
National and international tourists.
Solo travelers, families, and groups.
Users with different interests (adventure, culture, gastronomy).
1.3.4 Limitations
Dependence on internet connectivity.
Accuracy limited by the availability of traffic data.

## 1.4 Definitions
API: Application Programming Interface.
AI: Artificial Intelligence.
UI: User Interface.

# 2. References
ISO/IEC/IEEE 29148:2011 for requirements specification.

# 3. Specific Requirements

FRO1: If the user enables geolocation, the application shall suggest a route based on their current location.

FRO2: If the user specifies their budget, the system shall adjust recommendations to activities and places within the indicated range.

FRO3: After the user completes a route, the application shall request a review of the visited places.

FRO4: If the user indicates their interests (art, gastronomy, nature, etc.), the system shall prioritize related places and activities in the recommendations.

FRO5: When the user enters a specific travel date, the application shall consider temporary events and festivals in the suggested route.

FRO6: If the user has mobility restrictions, the application shall provide routes with guaranteed accessibility.

FRO7: When the user requests a new route, the application shall avoid repeating places they have already visited, unless the user indicates otherwise.

FRO8: If the user requests help, the application shall display relevant support information based on the request type.

FRO9: When the user uses advanced search, the system shall filter results based on selected criteria and display them within 2 seconds.

FRO10: When the user rates a place, the application shall store the review and use it to improve future recommendations.

FRO11: When the user accesses their travel history, the application shall display previously saved routes.

FRO12: If the user requests restaurant recommendations, the application shall suggest nearby restaurants based on user preferences and current location.

FRO13: If the user wants to make reservations, the application shall allow direct booking of restaurants and activities.

FRO14: When the user checks travel statistics, the application could display graphical insights about past trips and preferences.

FRO15: If the user wants personalized souvenirs, the application could recommend customized merchandise based on visited places.

FRO16: The application must allow users to create an account using an email and password.

FRO17: The app must allow you to sign-in and log-out

PRO1: If the internet connection is unstable, the application shall allow access to previously saved routes.

PRO2: If there is high user demand, the application shall optimize system performance to ensure response times remain below 3 seconds.

PRO3: When the user requests transportation options, the application shall display available transport methods with estimated costs and travel times.

PRO4: When the user checks travel statistics, the application shall display graphical insights about past trips and preferences.

PRO5: If the user wants to connect with other travelers, the application could suggest users with similar travel preferences.

UR01: If the user registers with social media, the application shall allow authentication using the chosen platform and synchronize account data.

UR02: If the user enables notifications, the application shall send personalized reminders about upcoming events and route changes.

UR03: If the user wants to share their route, the application shall generate a shareable link or QR code.

UR04: When the user engages in gamification, the application could grant rewards for completed activities.







## 3.1 
## -Must Have (M) –

FRO1: If the user enables geolocation, the application shall suggest a route based on their current location.

FRO2: If the user specifies their budget, the system shall adjust recommendations to activities and places within the indicated range.

FRO3: After the user completes a route, the application shall request a review of the visited places.

FRO4: If the user indicates their interests (art, gastronomy, nature, etc.), the system shall prioritize related places and activities in the recommendations.

FRO5: When the user enters a specific travel date, the application shall consider temporary events and festivals in the suggested route.

FRO6: If the user has mobility restrictions, the application shall provide routes with guaranteed accessibility.

FRO7: When the user requests a new route, the application shall avoid repeating places they have already visited, unless the user indicates otherwise.

PRO1: If the internet connection is unstable, the application shall allow access to previously saved routes.

PRO2: If there is high user demand, the application shall optimize system performance to ensure response times remain below 3 seconds.

UR01: If the user registers with social media, the application shall allow authentication using the chosen platform and synchronize account data.

FRO16: The application must allow users to create an account using an email and password.

FRO17: The app must allow you to sign-in and log-out


## -Should Have (S) –

FRO8: If the user requests help, the application shall display relevant support information based on the request type.

FRO9: When the user uses advanced search, the system shall filter results based on selected criteria and display them within 2 seconds.

FRO11: When the user accesses their travel history, the application shall display previously saved routes.

FRO12: If the user requests restaurant recommendations, the application shall suggest nearby restaurants based on user preferences and current location.

PRO3: When the user requests transportation options, the application shall display available transport methods with estimated costs and travel times.

FRO13: If the user wants to make reservations, the application shall allow direct booking of restaurants and activities.

UR02: If the user enables notifications, the application shall send personalized reminders about upcoming events and route changes.

UR03: If the user wants to share their route, the application shall generate a shareable link or QR code.
FRO10: When the user rates a place, the application shall store the review and use it to improve future recommendations.

## -Could Have (C) –

FRO14: When the user checks travel statistics, the application could display graphical insights about past trips and preferences.

FRO15: If the user wants personalized souvenirs, the application could recommend customized merchandise based on visited places.

PRO5: If the user wants to connect with other travelers, the application could suggest users with similar travel preferences.

UR04: When the user engages in gamification, the application could grant rewards for completed activities.


## 3.2 Functions
If the user enables geolocation, the app will suggest routes based on their current location.

If the user specifies a budget, the system will adjust recommendations to places within that budget range.

After completing a route, the app will request a review of the visited locations.

If the user indicates their interests (art, gastronomy, history), the app will prioritize related recommendations.

When the user enters a travel date, the system will consider available events and festivals on that date.

## 3.3 Usability Requirements:

Intuitive and easy-to-navigate interface.

Accessibility for people with disabilities.

Multilingual support.

User-based personalization.

Dark mode and adaptable display options.

## 3.4 Performance Requirements:

The application must generate routes in less than 3 seconds.

Recommendations must adjust in real-time based on traffic and weather data.

The interface must load in less than 2 seconds.

User data synchronization must not exceed 1 second.

The system must support up to 100,000 concurrent users.

## 3.5 Logical Database Requirements:

Storage of user profiles.

Database of historical routes.

Location rating records.

History of user preferences.

Data on user interactions with the app.

## 3.6 Design Constraints:

Compatible with iOS and Android.

Compliance with data privacy regulations.

Use of microservices-based architecture.

Encryption of sensitive data.

Scalability for future growth


