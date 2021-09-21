# Basic Limitations

When printing web content, we can only go so far in reproducing content. At print time the user can choose paper size, orientation, scaling, grayscale, and other attributes that affect the printed output. Exact print sizes, page breaks and an exact 1:1 copy of styling may be difficult to obtain. If exact reproduction of content is needed, a library like [jsPDF](https://parall.ax/products/jspdf) may be a better fit.

# CSS

## Styling
There are two methods for styling printed content with printThis. 
1. You can use the `loadCSS` option to include a special stylesheet for the printed content. This CSS file will only affect the rendered output of the print. 
2. You can add the media query `@media print {}` containing specific print styles to the current page CSS. This method has the added benefit of being able to set print styles for when users use `ctrl + P` instead of triggering printThis.

## @media queries
While you can't force a user to select a page size, you can add styles for specific print widths or ranges using media queries. Just as you might set a screen size media query, you can set them for print sizes:

```css
@media screen and (min-width: 1920px) { ... }
@media print and (min-width: 8.5in) { ... }
```

Keep in mind there are [many paper sizes](https://en.wikipedia.org/wiki/Paper_size) and you may need to consider multiple page sizes depending on your audience.

## Page Breaks

There are [several CSS attributes](https://developer.mozilla.org/en-US/docs/Web/CSS/break-after) focused on positioning page breaks. There are [some known limitations](https://caniuse.com/?search=break-after).
There is also a [working draft] for paged media, but as a draft, it is subject to change and [less support](https://caniuse.com/#feat=css-paged-media)

Pagination and page break CSS values are directly affected by CSS `float` properties. Floated content areas are common, and this can cause clipper or missing content or unusual page breaks.

From [How to Troubleshoot Print Style Sheets](https://zao.is/blog/2017/09/21/how-to-troubleshoot-print-style-sheets/):

> Any parent items that are floated won’t allow the page-break-* rules to work as desired. If you look again at the HTML, you’ll see the main and aside elements. There is a good chance that the main element is floated to the left and the asideto the right. Even though you are no longer displaying the aside in your print style sheet, the main element is still floated.

## Printing Backgrounds

By default, browsers do not print backgrounds to save on ink/toner, but they do not adjust foreground colors. As a result, you may lose the ability to read light-colored text or content. Many print stylesheet guides 

Chrome and Safari support a non-standard CSS property, [`-webkit-print-color-adjust`](https://developer.mozilla.org/en-US/docs/Web/CSS/-webkit-print-color-adjust) which allows you to override user print settings and force the background to print.

Backgrounds in tables seem to be less consistent. You may be successful adding a `<div>` to the table cell and styling backgrounds on the div, instead/as well.

## Removing Browser Headers & Footers

Most browsers will add a header and footer to printed pages with information such as the URL, page number, and perhaps date and time. There are no universal methods to hide these elements but [using the `@page` directive](https://caniuse.com/#feat=css-paged-media) to remove the margins currently works in Chrome and Firefox:

```css
@media print {
  @page {
    margin: 0; 
  }
}
```

You may need to add some margin or padding to the `<body>` tag so you do not print all the way to the edges.

# External Links

* [MDN Articles Tagged: Page Breaks](https://developer.mozilla.org/en-US/docs/tag/Page%20Breaks)
* [CSS Paged Media Module Level 3](https://drafts.csswg.org/css-page-3/)
* [How to Troubleshoot Print Style Sheets](https://zao.is/blog/2017/09/21/how-to-troubleshoot-print-style-sheets/)
* [I totally forgot about print style sheets](https://uxdesign.cc/i-totally-forgot-about-print-style-sheets-f1e6604cfd6)
* [How To Set Up A Print Style Sheet](https://www.smashingmagazine.com/2011/11/how-to-set-up-a-print-style-sheet/)
* [W3C CSS2 Paged Media Spec](https://www.w3.org/TR/1998/REC-CSS2-19980512/page.html)
* [W3C CSS Paged Media Module Level 3](https://drafts.csswg.org/css-page-3/)