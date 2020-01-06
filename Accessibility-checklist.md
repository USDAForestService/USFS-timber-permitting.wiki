What we can see, hear, say, and touch affects how we interact with technology. And these abilities are not static; they can be impaired situationally, temporarily, or permanently. This diversity means there isn't a "normal" experience or user, and that technology needs to be accessible to people with varying levels of ability.

Everyone who works on government websites, including researchers, visual designers, content strategists, developers and project managers, has a hand in making public resources more accessible to the public. By law federal websites need to be [Section 508](https://www.section508.gov/) compliant, which follows the [W3C Web Content Accessibility Guidelines (WCAG) 2.0 Level AA)](https://www.w3.org/WAI/WCAG20/quickref/). 

## What to check for
### Critical
Failing one of these checks will cause serious problems and/or stop most users of assistive technology from using the site.

* [Site is keyboard accessible.](https://accessibility.18f.gov/keyboard/) All interactions should be accessed with a keyboard
* [Site is free of keyboard traps.](https://accessibility.18f.gov/keyboard/#keyboard-trap) The keyboard focus is never trapped in a loop
* [All `form` inputs have explicit labels.](https://accessibility.18f.gov/forms/)
* [All relevant images use an `img` tag.](https://accessibility.18f.gov/images/)
* [All images have `alt` attributes.](https://accessibility.18f.gov/images/)
* [Multimedia is tagged.](https://accessibility.18f.gov/multimedia/) All multimedia has appropriate captioning and audio description
* [Text has sufficient color contrast.](https://accessibility.18f.gov/color/) All text has a contrast ratio of 4.5:1 with the background

### Less critical
Failing one of these checks will cause problems or increased frustration for certain users.
* [Site never loses focus.](https://accessibility.18f.gov/keyboard/) Focus is always visible when moving through the page with the keyboard
* [Tab order is logical.](https://accessibility.18f.gov/keyboard/)
* [Form instructions are associated with inputs.](https://accessibility.18f.gov/forms/)
* [Site doesn’t timeout unexpectedly.](https://accessibility.18f.gov/timeouts/) Identify elements that may “timeout” and verify that the user can request more time
* [Tables are coded properly.](https://accessibility.18f.gov/tables/) Tables have proper headers and column attributes.
* [Headings are nested properly.](https://accessibility.18f.gov/headings/) Heading elements are nested in a logical way

### Minor
Failing one of these checks will cause problems or frustration for a small number of users.

* [Frames are named.](https://accessibility.18f.gov/iframes/) All frames have a name element.
* [Flashing elements are compliant.](https://accessibility.18f.gov/flashing/) Elements that flash on screen do so at a rate of less than 3 Hz
* [Language is set.](https://accessibility.18f.gov/language/) The language for the page is set, and the language for sections on the page that differ from the site language are set.
* [CSS is not required to use the page.](https://accessibility.18f.gov/css/) The page makes sense with or without CSS.
* [Links are unique and contextual.](https://accessibility.18f.gov/links/) All links can be understood taken alone, i.e ‘Read more - about 508’
* [Page titles are descriptive.](https://accessibility.18f.gov/page-titles/)
* [Required plugins are linked on the page.](https://accessibility.18f.gov/plugins/)

### Also consider
* [Are you testing regularly with a diverse set of users?](https://accessibility.digital.gov/ux/humanize-accessibility/)
* [Can you quickly understand the main points of the content?](https://accessibility.digital.gov/content-design/plain-language/)
* [Can you quickly understand the meaning of the page and complete your task?](https://accessibility.digital.gov/visual-design/layout-and-hierarchy/)
* [Can you easily read and comprehend textual information on the page?](https://accessibility.digital.gov/visual-design/typography/)
* [Are your touch targets large enough and easy to reach?](https://accessibility.digital.gov/ux/touch-targets/)
* [Can you understand key information and perform critical tasks on a mobile device?](https://accessibility.digital.gov/visual-design/mobile/)

### Automated testing
There are many tools that can be automated in your Continuous Integration setup to help test for accessibility.
[https://accessibility.18f.gov/tools/](https://accessibility.18f.gov/tools/) is a good place to start learning about these tools. [Pa11y](https://pa11y.org/) and [Lighthouse](https://developers.google.com/web/tools/lighthouse) are two common and useful tools. 

Evaluating and measuring accessibility can be difficult. Automated tools like Lighthouse and Pa11y can help, but they cannot replace talking to and working with people who experience disability. This, too, can be difficult – especially in government – where there are legal statutes that both require accessibility and place heavy restrictions on how agencies can recruit participants for usability testing of any kind, including testing for accessibility.

## Resources
* [18F Accessibility Guide](https://accessibility.18f.gov/)
* [Accessibility for Teams](https://accessibility.digital.gov/)
* [Microsoft Inclusive Design](https://www.microsoft.com/design/inclusive/), particularly the [Inclusive Design Toolkit](https://download.microsoft.com/download/b/0/d/b0d4bf87-09ce-4417-8f28-d60703d672ed/inclusive_toolkit_manual_final.pdf)
* [WebAIM color contrast checker](https://webaim.org/resources/contrastchecker/)