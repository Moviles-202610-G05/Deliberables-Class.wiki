# Value proposition

We propose a comprehensive mobile application designed specifically for the Uniandes community to streamline the decision-making process of what to eat and where to eat. By centralizing the university's fragmented gastronomic offer, the app makes diverse food options visible, searchable, and easy to compare in real-time.

The application will feature:

- Real-Time Campus Gastronomic Map: A dynamic interface displaying all food establishments on and around campus. This includes not just permanent restaurants but also smaller stalls and hidden spots that students often overlook. The map will account for the university's specific geography (for example, proximity to the SD building vs. the ML or W buildings).
- Digital Menus and Live Availability: Users can browse updated menus, prices, and dish availability without physically visiting the location. This prevents the frustration of arriving at a restaurant only to find a dish is sold out or the prices have changed.
- Smart Contextual Filters: Beyond standard dietary restrictions (allergies, vegetarian, calorie intake), the app will offer Contextual Filters. For example, a student with only 15 minutes before their next class can filter for Fastest Options (based on average service time) or Shortest Lines to ensure they aren't late to their lecture.
- Personalized Balance Recommendations: To help students avoid gastronomic fatigue, the app’s algorithm will suggest meals based on the user's recent history. If a student had a high-calorie meal yesterday, the app might suggest a Healthier Option or a fresh bowl today to help maintain the dietary balance mentioned by students in our research.
- Social & Community Integration: Recognizing that students rarely eat alone, the app will allow users to add friends and share their locations. Features include Favorite Spots, user-generated photos of dishes, and the ability to see where friends are currently having lunch, fostering a more connected campus culture.
- Seasonal & Promotional Updates: The app will solve the inter-semestral information gap by providing an updated list of which establishments remain active during breaks. It will also serve as a hub for daily offers and student discounts that are currently only visible on fragmented social media pages like Instagram.
- AI-Powered Dietary Tools: To support health-conscious students, the app will include a feature to estimate calories from a photo, helping users keep a digital log of their nutritional intake throughout the 16-week semester.

This solution aims to significantly reduce the cognitive load and time students spend choosing their meals. By replacing random choices with data-driven decisions, we reduce the stress of uncertainty, improve academic punctuality, and ensure that the 64 to 80 lunch decisions a student makes each semester are aligned with their personal tastes, time constraints, and health goals.

## How do the smart features help me to generate value?

* Reduced cognitive load and decision time: Personalized recommendations based on history, preferences, budget, and schedules reduce the time students spend thinking about what to eat each day. 

* Support in health and wellness goals: Estimating calories per photo and displaying nutritional information helps students maintain a balance between indulgent and healthy meals throughout the semester.

## How do the CAS features help me to generate value?

* Suggestion depending on the hour: If it is 10 a.m., a notification will pop up telling the user that it is time for a coffee. If it is 1 p.m. and the user usually has lunch at that time, another notification recommending a restaurant nearby could pop up, telling the user that it is time to have lunch.

* Telling where the friends are: If some friends are in a specific restaurant, the application can trigger a notification that tells the user where their friends are.



# Important aspects of UI/UX

## (i) Colour palette and its rationale

<img width="657" height="790" alt="image" src="https://github.com/user-attachments/assets/b34328d1-c066-4f15-a455-b8ef8fbdd7aa" />

| Color | Hex Code | Psychological Association |
| :--- | :--- | :--- |
| Vibrant Orange | `#FF6933` | **Appetite stimulant.** Orange is known to increase oxygen supply to the brain and stimulate mental activity, making people feel hungry and impulsive. It is the perfect color to use on buttons and icons in which the user makes actions. It is also the icon color. |
| Terracotta/Rose | `#A15D45` | **Earthiness & Cooked Food.** This tone mimics grilled meats, spices, or baked goods. It provides a grounded, organic feel to the UI. This color is perfect for secondary icons and elements such as footer bars. It also gives a noticeable contrast with the main color without being disruptive. |
| Leaf Green | `#16A34A` | **Availability.** Using the color on the bars of occupation to show availability is a great choice. It gives the user the sense that the restaurant is available for him and that he must go there.|
| Deep Forest Green | `#15803D` | **Trust & Nature.** Provides contrast to the brighter green and suggests sustainability, as it is darker, it goes along with text and bars of Availability on restaurants|
| Neutral Base | `#FFFFFF` & `#000000` | **Clarity.** White provides breathing room (negative space) for food photography, while black provides sharp legibility for text. |

### The Appetite Appeal
In the food industry, warm colors (reds and oranges) are dominant because they literally make us hungry. By using a bold orange (#FF6933) as the primary action color (for buttons or notifications), you tap into that physiological response.


### Photography First
Social media apps are visual. The use of a clean white (#FFFFFF) background is essential because:

It doesn't clash with the varying colors of user-uploaded food photos.

It mimics the look of a clean white plate, which is the standard for professional food presentation.

## (ii) Fonts

For the prototype, we selected Plus Jakarta Sans as the primary typography across the entire application.

### Why Plus Jakarta Sans?

1. **Readability in mobile environments**  
   The app is designed for quick decision-making between classes, so readability is critical. Plus Jakarta Sans is a modern sans-serif typeface with clean letterforms, balanced spacing, and high legibility at small sizes, which makes it suitable for dense mobile interfaces such as restaurant lists and menu descriptions.

2. **Consistency across UI hierarchy**  
   The typeface supports multiple weights, which allows us to create a clear visual hierarchy:
   - **Bold / SemiBold** → Restaurant names and section titles
   - **Medium** → Ratings, price indicators, labels
   - **Regular** → Descriptions and secondary information
   - **Light (when needed)** → Supporting metadata

3. **Accessibility considerations**  
   The font maintains good clarity when combined with our orange accent color and neutral backgrounds. We ensured sufficient contrast between text and background to improve accessibility and reduce eye strain during short breaks between classes.

### Typography System in the Prototype

- Section titles (e.g., *Recommended for You*, *Personal Info*) use a heavier weight to establish structure.
- Restaurant names use SemiBold to attract attention.
- Descriptions use Regular weight to maintain readability without visual overload.
- Buttons (e.g., *View Menu*, *Update Profile*) use Medium/Bold to reinforce action hierarchy.

This typography system supports fast scanning, clear hierarchy, and a consistent user experience throughout the application.

## (iii) Icons and Images

### Icons 
For the icons, we decided to make them simple and easy to understand so that anyone who sees them instinctively knows what each icon does. This makes it easier for users to navigate the application. For example, the heart icon is the universal symbol on social media for indicating that you like something, and the bell icon is another well-known icon associated with notifications. Similarly, the food icons represent them without any possibility of confusion, since the symbol for a pizza or a hamburger cannot be mistaken for any other food. The icons also follow the selected color palette to maintain brand consistency and visual hierarchy across the app.

![Like and notifications](https://github.com/user-attachments/assets/40941cb2-3de4-4adf-b7f7-60ffb031e35f)

Additionally, most of the icons in our app are accompanied by a short text that briefly describes them, further simplifying navigation. For instance, our main navigation bar displays icons that experienced social-media users can use easily, such as a magnifying glass to represent search, while someone new to social media can use the text labels for guidance. In general, the icons are designed to closely resemble what they represent, and the text is added to avoid any confusion.

![Navigation bar](https://github.com/user-attachments/assets/519cf11b-2d64-42d7-a515-9630621d7960)

### Images

Images primarily feature food, which is the app’s main appeal. They represent dishes that potential users would eat and want to share with friends, and they can also show the actual items a restaurant is selling, helping users distinguish between user-posted photos and menu offerings. Images also indicate types of cuisine, since we will have filters for different food categories (e.g., Italian, Mexican, Indian).

![Food](https://github.com/user-attachments/assets/4030449b-7a70-4970-9023-19531cf6f16b)

Besides food, users can upload a profile picture to represent themselves, further emphasizing the social aspect of our app. This allows users to connect with one another by seeing other users’ faces, recognize friends, build trust, and make interactions feel more personal and engaging.

![Profile](https://github.com/user-attachments/assets/77beb4b8-84cd-4b13-bd30-ac3b8fab673a)


## (iv) UI prototype and (v) Navigational Patterns

https://www.figma.com/design/XsJCBJHUZGuruvNWpQrVBg/Prototipo?node-id=204-1619&p=f&t=Hnsb6C0oR7M1uzio-0

# Implemented views Flutter 

## Flutter (Miguel Castillo and Sebastian Palma)

### Login view
<img width="386" height="865" alt="image" src="https://github.com/user-attachments/assets/797e9faf-62d4-44f5-91c3-fd46fce64b22" />


### Sign up
<img width="386" height="864" alt="image" src="https://github.com/user-attachments/assets/c759df54-6e6e-46ea-a9e5-301383cc9547" />

### Sign up Student
<img width="387" height="860" alt="image" src="https://github.com/user-attachments/assets/9991a553-38c8-4af6-8a6b-a4e532190b55" />


### Sign up restaurants
<img width="381" height="846" alt="image" src="https://github.com/user-attachments/assets/feeaa665-7562-4143-a953-de6a494e737e" />

<img width="383" height="846" alt="image" src="https://github.com/user-attachments/assets/64793158-4a6d-45b8-8fdb-2f06a5abb788" />

### Feed view

<img width="381" height="843" alt="image" src="https://github.com/user-attachments/assets/20cf1e7c-c35d-423a-bc14-9e36f320e537" />

### New Post

<img width="382" height="887" alt="image" src="https://github.com/user-attachments/assets/c89522e4-18c4-4b49-ab31-3fa90a71cc7c" />

### Restaurant search view

<img width="382" height="865" alt="image" src="https://github.com/user-attachments/assets/01a9c29c-547c-440a-9c1f-80689f241ad2" />

### Ditel restaurant 

<img width="385" height="858" alt="image" src="https://github.com/user-attachments/assets/37c27674-c5b4-434f-9718-ad32cce7961b" />

### User profile

<img width="384" height="840" alt="image" src="https://github.com/user-attachments/assets/c10fb46c-d279-439c-999e-9cac9602d474" />
<img width="388" height="840" alt="image" src="https://github.com/user-attachments/assets/59698460-9949-4eb3-b9a3-e98f39a6fdc5" />
<img width="383" height="840" alt="image" src="https://github.com/user-attachments/assets/a67ca07b-f806-4f6e-8d61-82da9c6645e1" />


### Nutrition Goals

<img width="386" height="869" alt="image" src="https://github.com/user-attachments/assets/13c78df6-35db-44a5-941e-6074269f80ff" />



