## Font Optimization

#### Challenge

Prior to optimization, the website experienced significant font flickering issues when tested under throttled network conditions (Fast 3G). This resulted in a poor user experience where text elements would shift and change appearance during page load, affecting the overall layout and readability.

#### Solution

1.  **Font Format Conversion**
    -   Identified that local font files exceeded 1000kB with load times of approximately 13 seconds
    -   Converted OTF fonts to more efficient WOFF and WOFF2 formats
    -   Listed multiple formats in the `src` attribute to ensure cross-browser compatibility
2.  **Selective Font Loading**
    -   Implemented selective loading of only the necessary font weights and styles for each page
    -   Reduced total font size from 1118kB to approximately 398kB
    -   Decreased load time from 13 seconds to approximately 3 seconds
3.  **Progressive Font Loading Strategy**
    -   Implemented Fontfaceobserver library to detect when custom fonts were fully loaded
    -   Displayed skeleton UI components during the font loading process
    -   Rendered text with local fonts only after confirming successful font loading
    -   Created a seamless transition without layout shifts or flickering

## Accessibility Improvements

#### Challenge

The website initially used brand colors (beige and pink tones) for both background and text elements. However, Lighthouse accessibility audits flagged contrast ratio issues that did not meet WCAG standards (4.5:1 for small text).

#### Solution

1.  **Color Contrast Analysis**
    -   Conducted color contrast analysis against WCAG 2.1 guidelines
    -   Identified specific text elements that failed to meet minimum contrast requirements
2.  **Design vs. Accessibility Trade-off**
    -   Made the conscious decision to prioritize accessibility over strict brand color adherence
    -   Modified the main font color to improve contrast while maintaining visual harmony with brand identity
    -   Preserved brand colors for non-text design elements and larger heading text (where lower contrast ratios are acceptable)
3.  **Results**
    -   Achieved successful Lighthouse accessibility scores
    -   Maintained visual cohesion with brand identity
    -   Only remaining issues were related to third-party carousel library limitations

