### Sass project Setup tutorial by Paulius Kazokas
-------------------------------------------------------------------------------------------------------
0. Download Ruby from [RubyInstaller](https://rubyinstaller.org/downloads/) (_Ruby+Devkit 2.5.3-1 (x64)_).
1. Download Node.js from [Node](https://nodejs.org/en/) (_8.12.0 LTS_).

(if don't have download Atom from [Atom](https://atom.io/) (_1.31.2_) for faster HTML5, CSS3, SASS web-page development and autocomplete.)

2. Inside **.html** file and inse **<html>** tag type `xmlns:th="http://www.thymeleaf.org"`.

**Since it's Spring project we have to play by its rules!**
**After you created web-page design, always save** .css/.min.css **files inside** _'static'_ **folder, so it can reach it via thymeleaf!** Sadly, when you adjust changes, you have to copy/paste generated **style.min.css** file to _static/css folder_.

2.1. Inside _<head>_ tags create _<link>_ tag and set _.css/.min.css_ path (in this case I added additional _'css'_ folder) `<link rel="stylesheet" href="../static/css/style.min.css" th:href="@{/css/style.min.css}">` (first _href_ is for **HTML** syntax, second _href_ for **thymeleaf** syntax).

**NOTE.** Whenever you made changes in some **.scss** files, make sure to save the files that has additional **.min.css** files and at the end save main **style.scss** file.

**NOTE.** Eclipse **can't see other software code changes, created new files**, etc. so make sure to comeback to Eclipse, click on **project repository** and choose **Refresh** (_terminate all connections and reconnect it again_).

-------------------------------------------------------------------------------------------------------
### Here is some few tips before sassing
-------------------------------------------------------------------------------------------------------

**apsirasymas** - `$geltona-spalva: yellow;`  
**priskirimas** - `button { color: $geltona-spalva; }`  _<- syntax_

`:hover :nth-child() :after`  _<- selectors_

`@import '_button.css' @import '_fonts'`  _<- partials_

@mixin **funkcijos-pavadinimas**(**$atributas1**, **$atributas2**){  _<- mixin funkcijos syntax_
  
_atributas1_: **$atributas1**; 
_atributas2_: **$atributas2**;
}

`.elementas {  (_<- elemento klase_)`
     `&.tipas-vienas {  (_<- elemento subklase_)`
    `@include **funkcijos-pavadinimas**(**atributas1**, **atributas2**)  (_<- mixin funkcijos parametru priskyrimas elemento subklasej_)`
  `}`
`}`

`@mixin make-button($padding, $bg-color, $txt-color, $hover-color, $border-radius) {  _<- mixin exmpl_`
  `padding: $padding;`
  `background-color: $bg-color;`
  `color: $txt-color;`
  `border-radius: $border-radius;`
  `&:hover {`
    `background-color: $hover-color;`
  `}`
`}`
`.button {`
  `&.button-red {`
    `@include make-button(10px(padding), red(bg-color), white(txt-color), blue(hover-color), 0(border-radius)); `
  `}`
  `&.button-blue {`
    `@include make-button(10px, blue, white, red, 0);`
  `}`
  
  `&.button-green {`
     `@include make-button(20px, green, '', '', 0);`
  `}`
`}`

Mixin exmpl overview

1. Sukuriamas **make-button** mixino _funkcija_, kuri tures visus parametrus butono **sukurimui**.
2. Sukuriama .button buttono _klase_, kuri **reprezentuos** butono mixino funkcija.
3. Sukuriamos _sub-klases_ ivairiems butono **tipams**.
4. Mixino **funkcijos** _parametru_ priskyrimas _butono subklasei_.

-------------------------------------------------------------------------------------------------------