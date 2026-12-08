# milleedesigns
MTM1511 & MTM1544 Final Site
    Used as for submission for the Web Components and Web Styles courses. Has been updated from the midterm to better align with the personal branding project from another course. Features a new logo, new fonts, and updated content.

CHANGES FROM SITE MAP/INITIAL WIREFRAMES:
Only featuring 4 projects rather than 5. This is due to the limited available content (there isn't another project I am confident in showcasing yet). 
The 'Ramblings' page has been changed to 'Blog'. This is a more recognizable navigation item and is a common word for what the page is meant to feature. 

The layout now follows the PDF titled 'self-promo-site'. This mockup details my intentions with the site more accurately and is the groundwork for the entire final site. The content has been rearranged to follow this layout. The static image featuring the phone at the top is meant to be the demo reel that is added in the HTML.

HOMEPAGE:
    SKILLS LIST:
    Title element is hidden, only read by a screen reader.

    H2 PAIRED HEADING:
    I think this is the proper way to set this up, as the entire thing is technically one h2 tag, but I need to seperate in order to properly style using CSS. 

    CONTENT SECTION:
    Features a link to the blog page AND latest video on YouTube. There are currently no videos uploaded to YouTube (only the one featured on projects-3), so the card brings you directly to the channel. This wouldn't be an iFrame and is meant to direct people to watch on YouTube.

    FAQ (also on contact.html)
    Answers questions about booking a project and why a client should book with me.

    CONTACT FORM (also on contact.html):
    The method selected for the contact form is POST, as the data collected from the form is not intended to be visible in the URL and may contain sensitive information. It will be sent to the server to be processed.
    The 'action' brings you to the submission page, 'submit-form'. It is a copy of the 'contact.html' page, with the contact form removed. 

ABOUT:
    TABLE:
    Featured on the 'About' page instead of the footer.

PROJECTS:
    DIV ELEMENT:
    I used div instead of an article or section for the project cards, project images, and project links, as these items did not require a heading element. I need to be able to target these sections to properly format them using CSS. The cards are their own feature that is formatted without a heading, so the same logic applies here.

    IFRAME:
    Featured on 'project-3', as the relevant project was uploaded to YouTube. I had to use the specific embed code provided from YouTube to get the iframe to properly work.


DESIGN SYSTEM:
write designs tuff hereeeeeee