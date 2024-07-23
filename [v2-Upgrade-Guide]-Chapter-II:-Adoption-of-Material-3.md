![material-components-selection](https://github.com/user-attachments/assets/1ae41631-d7f0-476c-bb64-d12f62699dd8)

# Introduction to Material 3

One of the largest visible changes to the CSXL website is its design. Previously, we have used the Material 2 design framework. Material is Google's official design system. Google uses Material throughout the Android OS and all of Google's services and products, creating a cohesive design across all platforms. Google has done a significant amount of UX (user experience) research to design the styling, colors, and typography of Material for the best user experience.

In 2021, Google launched Material 3, which is Google's latest iteration of Material. Material 3 is the current design language used in Android 14, Android's latest release version. Until now, Angular Material has used the Material 2 design language. In Angular's latest update, Angular Material has finally adopted Google's Material 3!

Given this transformational upgrade, we decided to revisit the design of the CSXL site entirely and redesign it from the ground up. To design in Material 3 effectively, it is extremely important to understand the intricacies of Material 3 and how it *intends* developers to design using its components.

Google has developed a [great website for Material 3](https://m3.material.io) that discusses the components within Material design, how color schemes and themes work, typography, layout, and more. **If you are developing on the CSXL site or are a rising TA, I *highly* recommend that you spend time looking at this website!** In the upcoming semester, COMP 423 will place a greater emphasis on user interface design. CSS can be annoying at times, but good user interface design is *extremely* important for software engineers to appreciate. When non-developers (users) go to a website or use a web application, they may not appreciate the intricacies of the website's backend or dev ops setup, but *everyone* appreciates a good design. In fact, design can make or break an application. Developers must pay close attention to design decisions. It is not something to be rushed or brushed aside, as user interface design makes up a significant part of the overall user experience.

Developers might be concerned that they do not know anything about design or have a good eye with colors. However, you do not have to be. The point of a cohesive design system such as Angular is to provide all of these tools, rules, and conventions for you. The job of the developer is just to understand how they work, and apply the design system according to its conventions.

When you are developing your own apps in the future, you will have to choose a design system to conform to. If you are experienced in UI/UX design, you may choose to design your own - however, it is far more likely that you adopt an existing design system. If you are developing for Android, you will likely choose Material. Apple has their own design system for Apple platforms, and there are many design systems for web. Angular works best with Angular Material, which is why our site uses Material. 

## Components

The Material Design system has many UI elements, known as components, that are the building blocks for a UI made with Material design. There are many components, all of which are catalogued [here](https://m3.material.io/components). There are many components, all of which are best by the official docs. I recommend scrolling through all of these just to be aware of the different components that Material offers!

In addition, a terrific resource is the [Official Material 3 Design Kit](https://www.figma.com/community/file/1035203688168086460) on Figma. This kit contains all of the different Material components and is a great resource for designing UI layouts.

To redesign the new CSXL site, I am maintaining a [CSXL Design Figma](https://www.figma.com/design/xut8BFf3pvZv27LlSpBCAo/CSXL-Design?node-id=54801-26505&t=ItNp4YH67s3EC6ET-1), will which be made more widely available in preparation for COMP 423. Feel free to check it out!

Most components from Material 3 are available in Angular Material, but to find out more about specific implementation details, check out the [official documentation](https://material.angular.io/components/categories). 

# Material Theme for the CSXL Site

The styling of an application using Material 3 (M3) depends on the selected *theme*. M3 themes contain the color palette and fonts that enable developers to customize M3 to their site's brand while still following all M3 guidelines and be able to effectively use M3 components. The M3 color system has been thoroughly researched by UI/UX engineers at Google and define the framework for how components and elements in an app should be colored to maximize usability and accessibility (for those with sensory or visual disabilities). In order to effectively utilize M3, it is very important to familiarize yourself with the M3 color system and the terminology used. 

## The Color System

### Color Palette

The M3 color system is defined through a *color palette*. M3 algorithmically generates color palettes based on a single source color.

Please read [the following explanation on Material 3's website](https://m3.material.io/styles/color/system/how-the-system-works#10dccd89-5358-410d-9198-3a6bd0ace2c0), as their explanation explains the process the best. In short, this process generates *five key colors:*

- Primary
- Secondary
- Tertiary
- Neutral
- Neutral Variant

You will see these terms thrown around a lot in the new CSXL site upgrade, both in the names of CSS classes and options as parameters to Material components.

Palettes of different hues are then created from each of these generated colors, and these colors are assigned to **roles**. These roles define the basis for the entire M3 color scheme. See the [official diagram](https://m3.material.io/styles/color/system/how-the-system-works#7e1088b5-2667-4bf1-b731-cb7eb290babe) to see how different hues of the five key colors creates different colors for many roles.

In the CSXL site, we use Material's purple as our primary color instead of the green shown here. This is the same color scheme used on the official documentation page. 

**Below** are the color palettes and roles used in the new CSXL site:

<img width="1263" alt="Screenshot 2024-07-23 at 11 41 20 AM" src="https://github.com/user-attachments/assets/8c67a284-994d-4965-804b-e91989a88971">

These colors were generated by Material 3's algorithms. You can access the **theme generator [here](https://material-foundation.github.io/material-theme-builder/)**, which was used to generate the theme for the CSXL site. Try out different options to play around with how colors are generated!

### Color Roles

You will notice some common phrasing amongst the generated color roles. Here are the descriptions of each color role according to M3:

* **Surface** – A role used for backgrounds and large, low-emphasis areas of the screen.
* **Primary, Secondary, Tertiary** – Accent color roles used to emphasize or de-emphasize foreground elements.
* **Container** – Roles used as a fill color for foreground elements like buttons. They should not be used for text or icons.
* **On** – Roles starting with this term indicate a color for text or icons on top of its paired parent color. For example, on primary is used for text and icons against the primary fill color.
* **Variant** – Roles ending with this term offer a lower emphasis alternative to its non-variant pair. For example, outline variant is a less emphasized version of the outline color.

I *highly* recommend checking out the [official documentation on color roles and how to use them](https://m3.material.io/styles/color/roles#19e75989-7485-4f5b-a769-940c4e4364bc). There are a lot of do-s and don't-s with how to use color roles and how to combine them. To design in accordance with M3, it is important to learn the rules behind using and combining colors so that you can take full advantage of the design system M3 has created for us.

## The Typography System

Material themes also include a typography system, which bundles together fonts. Vanilla M3 uses Google's **[Roboto](https://fonts.google.com/specimen/Roboto)** font, which is what the CSXL site uses also.

### Type Scales

You might be wondering about font sizes and weights, and M3 has us covered for this too. M3 includes what are known as *type scales*, which are essentially "font roles" that contain varying font parameters (including size and weight). Learn more about the different type scales [here](https://m3.material.io/styles/typography/type-scale-tokens#425022ff-21dd-4fbe-9eca-9690d0fc8b16).

Each type scale, just like its color role counterpart, have their own intended purposes and use cases. M3 provides guidelines for how these type scales should be used. Sometimes, M3 automatically sets the most appropriate type scales for their own components (such as in `<mat-card-title>`, however other times, further customization is needed.

I recommend checking out the [official type scale usage guide](https://m3.material.io/styles/typography/applying-type) on M3's website, as the website provides many great examples and an in-depth explanation for each category of type scale.

# Adopting Material 3 Theme

##

# Implementation of Global Styling through SCSS Files

# Material 3 Conventions

## The `Pane` Widget
