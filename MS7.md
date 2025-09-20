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

## Smart Feature Added Value

Our **"Recommended for You"** feature enhances the user experience by personalizing housing options on the homepage.  
It analyzes previous searches, applied filters, and roommate profile preferences to surface the most relevant listings.  

This creates value by:  
- **Saving time**: Students quickly find options aligned with their needs without reapplying filters.  
- **Reducing uncertainty**: Personalized suggestions minimize the risk of unsuitable matches.  
- **Improving decision-making**: Smarter recommendations increase confidence and satisfaction in the housing choice.  

## CAS Feature Added Value

Our **Map Search (CAS) feature** uses the student’s location and preferences to display nearby housing options in real time.  

This creates value by:  
- **Boosting accessibility**: Students can explore housing close to universities, transport, or key neighborhoods.  
- **Personalizing results**: Filters and preferences ensure the map shows only relevant options.  
- **Reducing stress**: Visualizing options geographically helps students make faster, more confident decisions.  

# Native Prototype

In the following section we will show the comparison between our figma prototype and the preview of the UI of our app as it is requested. Nevertheless, here are some considerations to take into account.

### Considerations
- Some images may differ from those shown in the Figma prototype.  
  This is because certain pictures (e.g., user-generated posts or profile pictures) are meant to represent dynamic content created by users.  
  Therefore, it is not necessary for these to exactly match the images used in the prototype.

- Regarding teamwork and project contributions: although commit statistics may appear unbalanced, this is due to the nature of the project setup.  
  - The initial creation of the project required a large amount of boilerplate code that could not be evenly distributed.  
  - The development of shared components (used across multiple views) also involved concentrated work by certain members.  

We want to emphasize that the workload was distributed fairly among the team. Each member contributed equally, and we collectively ensured an equitable collaboration throughout the project.

## Kotlin

### Release

You can access the following link to the release we made or if you wish to the repository you can see it as well:

- Release link to download in (.zip): [Release zip](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/WelHome_Kotlin-21-MS7.zip)
- Release link to download in (.tar): [Release tar](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/WelHome_Kotlin-21-MS7.tar.gz)
- Link to the Kotlin Repository: [Kotlin Repository](https://github.com/ISIS3510-Group21/WelHome_Kotlin-21)

### Justification of Aspects from the Design

In order to ensure that our design decisions are consistent throughout the application, we have encoded them directly in our Kotlin (Android Studio) codebase.  
This section explains how we addressed the following aspects:  
(i) **Colour palette and its rationale**, (ii) **Fonts**, (iii) **Icons**, (iv) **Images and illustrations**, (v) **UI prototype fidelity**, and (vi) **Navigational patterns**.

---

Centralized Design Tokens: Colours & Fonts

We created a dedicated package that defines the conventions for both **colors** and **typography**.  
This package acts as a *single source of truth*, ensuring that every component in the app can access the same styles, reducing duplication and guaranteeing consistency.

> **Screenshots from repository**  
> - ![Color Conventions](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Color%20Palette.png)  
> - ![Typography Conventions](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Font%20.png)  

- **Colour Palette:**  
  The palette defines primary, secondary, neutral, and feedback colors (success, error, warning). These choices were guided by our prototype in Figma and ensure both **brand alignment** and **accessibility** (contrast ratios).  

- **Fonts:**  
  All text styles (titles, subtitles, body, labels) are defined in one typography file.  
  Sizes, weights, and line heights match the Figma text styles, ensuring **visual consistency** and **readability** across screens.

By centralizing these resources, any future change in brand identity or accessibility improvements can be made in a single place and propagate throughout the app.

---

Reusable Components for Consistency

For the rest of the design elements—**icons, images, illustrations, and UI patterns**—we created reusable components.  
These components replicate the Figma design as closely as possible and are used across views to guarantee consistency and maintainability.

> **Screenshot of shared components**  
> - ![Shared Components](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Components.png)

Benefits of this Approach

- **Maintainability:**  
  Shared components reduce duplicated code. Updating one component updates all its instances across the app.
- **Figma Fidelity:**  
  Components follow the spacing, corner radii, and typography set in Figma, ensuring the final UI looks as designed.
- **Scalability:**  
  As new screens are developed, they can be quickly assembled from these predefined components.
- **Team Collaboration:**  
  Standardized components simplify teamwork since everyone uses the same building blocks.

### Home View (Juan Pablo)
In Figma, we designed the view as follows:  
![Home View Figma Design](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/HomeViewFigma.png)

And in Android Studio, our implemented view resulted in the following: 

<img src="https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/HomeViewImplementation.png" alt="Map Search View Implementation" width="350"/>

### Filter View (Eric Alarcon)

In Figma, we designed the view as follows:  
![Figma Design](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Figma%20Filter%20View.png)

And in Android Studio, our implemented view resulted in the following:  
![Implemented View](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Kotlin%20Filter%20View.png)

Note that the **fonts** and **colors** have been preserved as described in the previous section.

### Map Search View (Juan Pablo)
In Figma, we designed the view as follows:  
![Map Search View Figma Design](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/MapSearchViewFigma.png?raw=true)

And in Android Studio, our implemented view resulted in the following: 

<img src="https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/mapsearchViewImplementation.png?raw=true" alt="Map Search View Implementation" width="350"/>


### Detail View (Eric Alarcon)

In Figma, we designed the view as follows (there are 2 images just because the user needs to scroll down to see the other information:  
![Figma Design Part 1](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Figma%20Design%20View%20Part%201.png)
![Figma Design Part 2](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Figma%20Design%20View%20Part%202.png)

And in Android Studio, our implemented view resulted in the following:  
![Implemented View Part 1](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Kotlin%20Design%20View%20Part%201.png)
![Implemented View Part 1](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Kotlin%20Design%20View%20Part%202.png)

Note that the **fonts** and **colors** have been preserved as described in the previous section.

### Sign Up View (Maria José Amorocho)
For creating an account, three views had been prototyped, which were also implemented in Android Studio. Below each of them is shown along with their comparison to the originally planned design.

| Figma | Android Studio | Comparison |
|----------|----------|----------|
| ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Account%20Section%201%20-%20Figma.png)  | ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Account%20Section%201%20-%20Kotlin.png)  | In general, the implemented design closely resembles what was prototyped. There are a couple of differences regarding the spaces and font size (especially in the progress bar). However, it meets what was planned to a great extent.  |
| ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Account%20Section%2022%20-%20Figma.png)   | ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Account%20Section%202%20-%20Kotlin.png)   | Although in general the views are similar, there are noticeable differences such as the alignment of the paragraph after the verification code and the underlined text after the verification code. This will be improved for the next delivery.  |
| ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Account%20Section%203v2%20-%20Figma.png)   |![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Account%20Section%203.1%20-%20Kotlin.png) |It can be seen that these screens are highly similar. Although there are some discrepancies regarding the spacing of the objects and color border of switches, they are not that significant, so it can be said that it is a faithful implementation of the prototype. Note: in the image of Android Studio the buttons at the bottom cannot be seen, but they can be seen in [this image](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Account%20Section%203.2%20-%20Kotlin.png).  |

### Create Post View (Maria José Amorocho)
The screen for uploading a post was designed for a homeowner; for someone looking to publish their property. The following will explore this view by comparing the prototype in Figma and Android Studio Code.
| Figma | Android Studio | Comparison |
|----------|----------|------|
| ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Post%20-%20Figma.png)   | ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Post%20-%20Kotlin.png) ![alt](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Create%20Post%202%20-%20Kotlin.png)  | In general, consistency is maintained between the designs. There are differences regarding the colors within some buttons, which need to be corrected. However, it can be said that both designs are similar. An important note is that while the screen for this prototype was being created in Figma, not much thought was really given to the icons, so in this version they are not very coherent. Nevertheless, much more appropriate icons were placed in Android Studio. |

## Flutter

### Release

You can access the following link to the release we made or if you wish to the repository you can see it as well:

- Release link to download in (.zip): [Release zip](https://github.com/ISIS3510-Group21/Welhome_Flutter-21/archive/refs/tags/S2-MS7.zip)
- Release link to download in (.tar): [Release tar](https://github.com/ISIS3510-Group21/Welhome_Flutter-21/archive/refs/tags/S2-MS7.tar.gz)
- Link to the Flutter Repository: [Kotlin Repository](https://github.com/ISIS3510-Group21/Welhome_Flutter-21)


### Justification of Aspects from the Design

In order to ensure that our design decisions are consistent throughout the application, we have encoded them directly in our VisualStudio (Android Studio) codebase.
This section explains how we addressed the following aspects:
(i) Colour palette and its rationale, (ii) Fonts, (iii) Icons, (iv) Images and illustrations, (v) UI prototype fidelity, and (vi) Navigational patterns.

![Screenshot Flutter Structure](https://github.com/ISIS3510-Group21/Wiki/blob/f9e43c544321c18278184520c1716ff272ff85b2/Sprint%202/MS7/Structure%20Flutter.png)

* Centralized Design Tokens: Colours & Fonts

We created a dedicated package that defines the conventions for both colors and typography.
This package acts as a single source of truth, ensuring that every component in the app can access the same styles, reducing duplication and guaranteeing consistency.

* Colour Palette:
The palette defines primary, secondary, neutral, and feedback colors (success, error, warning). These choices were guided by our prototype in Figma and ensure both brand alignment and accessibility (contrast ratios).

* Fonts:
All text styles (titles, subtitles, body, labels) are defined in one typography file.
Sizes, weights, and line heights match the Figma text styles, ensuring visual consistency and readability across screens.

By centralizing these resources, any future change in brand identity or accessibility improvements can be made in a single place and propagate throughout the app.

* Reusable Components for Consistency:
For the rest of the design elements—icons, images, illustrations, and UI patterns—we created reusable components.
These components replicate the Figma design as closely as possible and are used across views to guarantee consistency and maintainability. Those widgets are saved in core due they can be used in multiple features.

Benefits of this approach: 

* Maintainability:
Shared components reduce duplicated code. Updating one component updates all its instances across the app.
* Figma Fidelity:
Components follow the spacing, corner radii, and typography set in Figma, ensuring the final UI looks as designed.
* Scalability:
As new screens are developed, they can be quickly assembled from these predefined components.
* Team Collaboration:
Standardized components simplify teamwork since everyone uses the same building blocks.

### Home View - Camilo Inoue

| Figma | Android Studio | Comparison |
|----------|----------|----------|
| ![Home View Figma Design](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/HomeViewFigma.png) | ![Home View Flutter](https://github.com/ISIS3510-Group21/Wiki/blob/f9e43c544321c18278184520c1716ff272ff85b2/Sprint%202/MS7/HomePage%20-%20Flutter.jpeg)  | In general, the implemented design closely resembles what was prototyped included fonts, colors and sizes |

### Filter View - Camilo Inoue

| Figma | Android Studio | Comparison |
|----------|----------|----------|
| ![Filter View Figma Design](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/Figma%20Filter%20View.png) | ![Filter View Flutter](https://github.com/ISIS3510-Group21/Wiki/blob/f9e43c544321c18278184520c1716ff272ff85b2/Sprint%202/MS7/FilterPage%20-%20Flutter.jpeg)  | In general, the implemented design closely resembles what was prototyped included fonts, colors and sizes. |

### Map Search View - Jhoan Sanchez

| Figma | Android Studio | Comparison |
|----------|----------|----------|
| ![Map Search View Figma Design](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/MS7/MapSearchViewFigma.png?raw=true) | ![MapSearch Flutter](https://github.com/ISIS3510-Group21/Wiki/blob/f9e43c544321c18278184520c1716ff272ff85b2/Sprint%202/MS7/MapSearchPage%20-%20Flutter.jpeg)  | In general, the implemented design closely resembles what was prototyped included fonts, colors and sizes. |

### Saved View - Jhoan Sanchez

| Figma | Android Studio | Comparison |
|----------|----------|----------|
| ![Saved View Figma Design](https://github.com/ISIS3510-Group21/Wiki/blob/98b051ce6406819f84e53815081f1e51febf6214/Sprint%202/MS7/SavedPost%20-%20Figma.png) | ![Saved View Flutter](https://github.com/ISIS3510-Group21/Wiki/blob/98b051ce6406819f84e53815081f1e51febf6214/Sprint%202/MS7/SavedPostPage%20-%20Flutter.jpeg)  | In general, the implemented design closely resembles what was prototyped included fonts, colors and sizes. |