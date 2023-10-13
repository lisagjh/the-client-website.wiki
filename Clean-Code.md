## Code Conventies
Van Krijn kregen we als opdracht om 5 code conventies uit de [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html#HTML_Style_Rules)te kiezen en toe te passen in onze eigen code.

Ik heb de volgende 5 gekozen: 

[1. Block Content Indentation](https://google.github.io/styleguide/htmlcssguide.html#Block_Content_Indentation)

_Indent all [block content](https://www.w3.org/TR/CSS21/syndata.html#block), that is rules within rules as well as declarations, so to reflect hierarchy and improve understanding._

Dit heb ik toegepast in mijn media query.

```css
@media only screen and (min-width: 1024px) {
  .lijst-container {
    flex-direction: row;
  }

  .dienst-overzicht li {
    display: flex;
    flex-direction: row;
    text-align: left;
  }

  .product-overzicht li {
    display: flex;
    flex-direction: row;
    text-align: left;
  }
}
```


[2. Selector and Declaration Indentation](https://google.github.io/styleguide/htmlcssguide.html#Selector_and_Declaration_Separation)

_Separate selectors and declarations by new lines. Always start a new line for each selector and declaration._

[3. Section Comments](https://google.github.io/styleguide/htmlcssguide.html#Section_Comments)

_Group sections by a section comment (optional). If possible, group style sheet sections together by using comments. Separate sections with new lines._

Ik heb in mijn CSS bij vrijwel elk deel een comment gezet met wat het is en vanaf waar het mijn code is, zoals buttons, overzicht lijst diensten en product, en de media query.

[4. Multimedia Fallback](https://google.github.io/styleguide/htmlcssguide.html#Multimedia_Fallback)

_Provide alternative contents for multimedia. For multimedia, such as images, videos, animated objects via canvas, make sure to offer alternative access. For images that means use of meaningful alternative text (alt) and for video and audio transcripts and captions, if available. Providing alternative contents is important for accessibility reasons: A blind user has few cues to tell what an image is about without @alt, and other users may have no way of understanding what video or audio contents are about either. (For images whose alt attributes would introduce redundancy, and for images whose purpose is purely decorative which you cannot immediately use CSS for, use no alternative text, as in alt="".)_

Ik heb bij alle images een alt toegevoegd.

[5. Declaration Order](https://google.github.io/styleguide/htmlcssguide.html#Declaration_Order)

_Sort declarations consistently within a project. In the absence of tooling to automate and enforce a consistent sort order, consider putting declarations in alphabetical order in order to achieve consistent code in a way that is easy to learn, remember, and manually maintain._

Ik probeer al overal dezelfde volgorde aan te houden, maar dit lukt niet altijd. Hier wil ik vanaf nu meer op gaan letten en zoveel mogelijk aanpassen.
Ik probeer me te houden aan deze volgorde:
- display flex/grid, positioning
- tekst styling
- element styling, grootte, border enz.
- padding & margin
- overige


