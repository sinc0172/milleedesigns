# milleedesigns
MTM1511 & MTM1544 Final Site
    Used as for submission for the Web Components and Web Styles courses. Has been updated from the midterm to better align with the personal branding project from another course. Features a new logo, new fonts, and updated content.

## CHANGES FROM SITE MAP/INITIAL WIREFRAMES:
Only featuring 4 projects rather than 5. This is due to the limited available content (there isn't another project I am confident in showcasing yet). 

The 'Ramblings' page has been changed to 'Blog'. This is a more recognizable navigation item and is a common word for what the page is meant to feature. 

The layout now follows the PDF titled 'self-promo-site'. This mockup details my intentions with the site more accurately and is the groundwork for the entire final site. The content has been rearranged to follow this layout. The static image featuring the phone at the top is meant to be the demo reel that is added in the HTML.

I chose a large hero video to demonstrate some of my work in a quick manner. I think this would likely be changed before a final working product, as it doesn't immediately showcase who I am. Changing this to a still image like the thumbnail might be more effective for the uzer experience. 

The blog content sections are very minimal as of now, since I don't have the relevant content to share. I wanted to demonstrate how these sections would look once I do have that content. The video currently links out to my YouTube page, while in practice it would link to the relevant video. 

## Homepage:
    H2 PAIRED HEADING:
    I think this is the proper way to set this up, as the entire thing is technically one h2 tag, but I need to seperate in order to properly style using CSS. 

    CONTENT SECTION:
    Features a link to the blog page AND latest video on YouTube. There are currently no videos uploaded to YouTube (only the one featured on projects-3), so the card brings you directly to the channel. This wouldn't be an iFrame and is meant to direct people to watch on YouTube.

    FAQ (also on contact.html)
    Answers questions about booking a project and why a client should book with me.

    CONTACT FORM (also on contact.html):
    The method selected for the contact form is POST, as the data collected from the form is not intended to be visible in the URL and may contain sensitive information. It will be sent to the server to be processed.
    The 'action' brings you to the submission page, 'submit-form'. It is a copy of the 'contact.html' page, with the contact form removed. 

## About:
    TABLE:
    Featured on the 'About' page instead of the footer.

## Projects:
    DIV ELEMENT:
    I used div instead of an article or section for the project cards, project images, and project links, as these items did not require a heading element. I need to be able to target these sections to properly format them using CSS. The cards are their own feature that is formatted without a heading, so the same logic applies here.

    IFRAME:
    Featured on 'project-3', as the relevant project was uploaded to YouTube. I had to use the specific embed code provided from YouTube to get the iframe to properly work.

## DESIGN SYSTEM
## Palette
| Token | Hex | Used For |
| primary colour | #c24325 | Header and footer backgrounds. Interactive elements background. h2 'second-title' colour. Border colour in contact form. 
| neutral | #f5f2ef | Page background. Light text on dark backgrounds. 
| surface | #FFFFFF | Card backgrounds.
| accent | #caf2e1 | Navigation hover. h2 'second-title' colour on dark backgrounds. FAQ interactive elements.
| dark | #3e2b23 | Dark backgrounds. Dark text on light backgrounds. Card border colours. h2 'first-title' colour. h3 colour.  
| muted | #a8a8a8 | Supporting text (contact form). 

## Typography
| Role | Size | Line height | Weight |
|---|---|---|---|---|
Molle
| h2 'second-title' | 64 | 48 | Regular 400 |

Lato
| h2 'first-title' | 32 | 38 | Black 900 |
| h3 | 24 | 28 | Bold 700 |
| design-skills ul | 20 | 24 | Regular 400 |
| p | 16 | 19.2 | Regular 400 |


## Spacing scale

Everything is a multiple of 4.

| Step | Value | rem |
|---|---|---|
| 2 | 8px | 0.5rem
| 3 | 12px | 0.75rem
| 4 | 16px | 1rem
| 6 | 24px | 1.5rem
| 8 | 32px | 2rem
| 12 | 48px | 3rem
| 16 | 64px | 4rem