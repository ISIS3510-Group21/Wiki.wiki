# Value Proposition

The value proposition of our app is to **make student housing in Bogotá more personalized, accessible, and reliable**, especially for exchange students. 

Unlike other platforms, our app:
- Offers cheaper and more flexible options compared to competitors like AirBnB, which require full upfront payments.  
- Provides tailored support for international students, allowing them to **book visits and schedule appointments** before traveling, reducing uncertainty and stress.  
- Enhances decision-making with roommate compatibility tools, reviews, and detailed listings that help prevent conflicts and blind choices.  

Now some competitors of our app are:

- **AirBnB**: Expensive for long-term stays and requires upfront payment without monthly installments.  
- **MetroCuadrado**: Offers extensive listings but lacks personalized tools for students (e.g., visit scheduling, roommate compatibility).  
- **Amber Student**: Focuses mostly on North America and Europe, providing limited coverage in Colombia.  

This positions our app as the **student-focused, affordable, and internationally friendly alternative**, designed specifically for Bogotá and adaptable to exchange students’ needs.

# Colour Palette


This is our color palette:  

![Color Palette](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS5/Colour%20Palette.png)  

## Rationale  

Our app’s visual identity reflects its core value proposition: **personalized, accessible, and reliable housing for students in Bogotá**. Now consider the following analysis of each color.

- **Primary Blue – #3B429F**  
  Used for call-to-action buttons and interactive elements. This deep shade of blue conveys **calm, trust, and confidence**, encouraging students to engage with the platform without hesitation. By projecting reliability, it supports one of our main promises: making housing searches **secure and stress-free**.  

- **Neutral White – #FCFCFC**  
  Serving as the main background, this light tone represents **clarity and simplicity**. It provides an uncluttered interface that makes information easy to scan, aligning with our goal of offering an **accessible, student-friendly experience**.  

- **Contrast Black – #191716**  
  Applied to text and key details, this nearly black shade ensures **legibility and focus**. It anchors the design with a sense of **seriousness and transparency**, reinforcing the app’s mission of helping students make **informed, conflict-free housing choices**.  

Together, this palette balances **trust and clarity with usability and focus**, visually embodying our app’s mission to be the **most reliable and student-oriented housing solution in Bogotá**.  

# Fonts

We use **Poppins** as our primary typeface.  

![Typography Sample](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS5/Font.jpg)  

## Rationale  

The choice of Poppins reflects our value proposition of making student housing in Bogotá **personalized, accessible, and reliable** because: 

- **Approachable & Friendly**  
  With its rounded edges, Poppins has a modern and welcoming character. This makes the app feel **personalized and student-friendly**, reducing the sense of formality or intimidation often present in traditional housing platforms.  

- **Clarity & Accessibility**  
  Poppins is a geometric sans-serif with clean lines that ensure excellent readability across digital screens. This supports **accessibility**, allowing both local and international students to navigate the platform with ease.  

- **Consistency & Reliability**  
  The font’s balanced proportions and versatile weights give the interface a sense of **structure and stability**. This reinforces the idea of **reliability**, showing students they can trust the information presented.  

Overall, Poppins helps communicate a **clear, approachable, and trustworthy experience**, aligning directly with our promise of housing that is **affordable, stress-free, and tailored to student needs**.  

# Icons

We use **outline (hollow) icons** as the foundation of our visual language.  

![App Icons](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS5/Icons.jpg)  

## Rationale  

The decision to use outline is due to the following factors:

- **Simplicity & Clarity**  
  Outline icons provide a **minimal and clean look** that avoids visual clutter. This ensures students can navigate the app effortlessly, supporting our goal of making housing searches **accessible and stress-free**.  

- **Consistency with Design Language**  
  Their geometric and balanced appearance resonates with the **modern, approachable feel** of our typography (Poppins) and color palette. Together, these elements create a cohesive interface that feels both **friendly and trustworthy**.  

- **Focus on Functionality**  
  The contrast between **filled icons (active state)** and **outline icons (inactive state)** makes it immediately clear which section the student is on.

- **Universality**  
  Outline icons are widely recognized and intuitive across cultures, which is particularly important for **international students** who may not be familiar with local housing apps.  

Overall, using outline icons strengthens the app’s **simplicity, clarity, and inclusivity**.

# Images

We will use only the images uploaded directly by property owners.  

![Listing Example](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS5/Images.jpg)  

## Rationale  

Our decision to rely exclusively on owner-provided images is intentional:  

- Adding extra visuals, graphics, or decorative elements could create **visual noise** and distract users.  
- Keeping the focus strictly on the property ensures that students can **concentrate on what really matters — the housing itself**.  
- This approach provides a **cleaner, more transparent experience**, helping users make informed decisions without unnecessary clutter.  

# Figma Prototype
Below is the link to test the prototype of the application from the perspective of a user searching for a property: [Figma prototype](https://www.figma.com/proto/huICFPOeVq5CGs5Q3CvdB7/Prototype?node-id=2215-2919&p=f&t=rKqg6r1RgCtnDDLM-1&scaling=min-zoom&content-scaling=fixed&page-id=2167%3A1208&starting-point-node-id=2215%3A2919)



# Navigational Patterns

The following image shows the main screens that users interact with in the app (Home, Saved, Filters, Map Search, Visits, Forum, Property Details, Reviews, Amenities, Roommate/Host Profile, and Booking) and the principal navigation flows between these views.

![Figma Navigation](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS5/Figma%20Navigation.png)

To structure the flow, we use a bottom navigation bar (tab bar) with five main options. This pattern is appropriate for mobile devices because it concentrates the most frequent actions within easy reach of the thumb and maintains direct access to the critical sections of the app.

In forward navigation, we apply forward components:

- **Cards** that display the apartments (image, title, rating, price/location) and lead to the details.
- **Buttons** to perform immediate actions (e.g., “View details,” apply filters, open the map).

To return to the flow, we use the Reverse component -chronological navigation- using “back” arrows on the detail screens; this allows the user to return to the exact preview from which they arrived.

Furthermore, although we did not add it in Figma, the intention is to incorporate a reverse component - upward navigation to reduce scrolling when the user wants to return to a higher level within the same section (for example, in Property Details or Amenities). This could be solved with a floating “back to top” button or a breadcrumb anchored to the header.

Finally, to reinforce the clarity of actions, the main call-to-action buttons are displayed in purple; secondary interactive elements appear in a lighter purple or are underlined, so that users can quickly identify them and understand their visual hierarchy. This convention is repeated consistently throughout the flow to improve the experience and findability of features
