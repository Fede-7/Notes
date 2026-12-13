## FRONTEND TOOLING

Luigi Libero Lucio Starace, PhD 

luigiliberolucio.starace@unina. 

https://luistar.github.io; https://www.squids.unina. 

https://www.docenti.unina.it/luigiliberolucio.stara 

## THE ROAD SO FAR

• Westartedourjourneywith foundationaltechnologies: HTML, CSS, JS. 

• Webuilt static web pages 

• Wemovedto server-side programming 

• Still, the web pages we dynamicallybuiltweresimple 

• A single stylesheet 

• Very little (if any) client-side JS 

• No externallibraries/modules 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/5628b5bb5f0836f93d35fb8f289e483d21586b6d886933a4ed38f71dbf0c56b6.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/bd95dbae0f0f679137d6f28058a7e79a781fd146ac72fcbe4521b470bb69ac59.jpg)


## THE ROAD AHEAD

Modernfrontendscan be much more complex! 

• Client-side JavaScript code is becomingincreasingly complex 

• Manylibraries/modulesare used 

• Transpiling, Downlevelingcode 

• Optimizingserved files 

• Often, stylesheet pre-/postprocessors such as SASS are used 

## Tooling is required to support devs and automatethese steps!

## FRONTEND TOOLING

Today, we will go over the mai challenges and tools to develo complex modern frontend Agenda: 

• CSS Pre -/Post-processors • SASS 

• CSS Frameworks 

• Bundlingand Minification 

• Development/Build server 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/aefa19a61dfb626176b763acfd5362e0c4fd001ce44b1b53bb8770034c6b26cb.jpg)


## CSS PRE-/POST-PROCESSORS

## CSS PRE-/POST-PROCESSORS

• CSS on its own can be fun, but stylesheets soon get large, complex, and hard to maintain. 

• CSS Pre -/Post-Processing tools are essential in modern we development, and allow devs to efficiently creating robust, scalable, optimizedstylesheets. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/9ff59be4b2a432b293b4bb2dbecbb0151044cab9e64e90d8587a9d80b8c87aff.jpg)


## CSS PRE-PROCESSORS

CSS Pre-processors are special «compilers» thatcan generate CSS code starting from files writtenin their ownspecific syntax 

• Pre-processor-specific syntax can be seen as an extesionof base CSS, introducingnew features (e.g.: variables) to help writemaintablestylesheets more efficiently 

• Widely-used CSS processors include: Sass , LESS , Stylus… 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/aab52d9d86e0e786239adf9ffd56d8f262020504b6aa6f2f56db925125488701.jpg)


## CSS POST-PROCESSORS

Post-processors can automaticallyprocess and transform existing stylesheets, typically used for: 

• Downleveling(see https://preset-env.cssdb.org/) 

body { color: oklch(61% 0.2 29); } 

body { color: rgb(225, 65, 52); } 

• Autoprefixing(see https://autoprefixer.github.io) 

.example { transition: all .5s; } 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/b730b9a3351ee8d03d8e320f7ec998cc5d5da9baabc7695787954ee1d32b4e27.jpg)


.example { -webkit-transition: all .5s; -o-transition: all .5s; transition: all .5s; } 

• Optimizations(e.g.: minificationor delete unused parts) 

• Enforce conventions and detecterrors 

• One of the most popularpost-processors is PostCSS 

## Existing Stylesheets

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/a21d770ccd53455a0166b153d315ccdc62f5c7b8378cc8e85a67f18a7dc40e36.jpg)


## CSS PRE-/POST-PROCESSORS: ADOPTION

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/e6b50ced44318914485df48e240cf01be3ef9f24508ccbb5436c0d676704141f.jpg)



State of CSS Survey 2023


## SASS

• Self-defines as «CSS with superpowers» 

• Currentlythe most popularpre-processor for CSS 

• Been aroundsince 2006 (that’salmost 20 years ago!) 

• Otherpreprocessors offer roughlythe same features, with a slightly different syntax 

## Sass

## INSTALLING SASS

• Install options are documentedon the official website 

• The easiest way to install SASS is to install it via npm 

@luigi ➜ D/O/T/W/2/e/tooling $ npm install -g sass 

added 17 packages in 5s 

• This makes the sass binary available in the system pat 

@luigi ➜ D/O/T/W/2/e/tooling $ sass --help Compile Sass to CSS. 

Usage: sass <input.scss> [output.css] sass <input.scss>:<output.css> <input/>:<output/> <dir/> 

## SASS: TWO SYNTAXES

## Sass supports twodifferentsyntaxes: SCSS and the IndentedSyntax

## SCSS Syntax

• Uses the .scss file extension 

• It’s a superset of CSS 

• Most popularsyntax 

$font-stack: Helvetica, sans-serif;$ $primary-color: #333;$ body {
    font: 100% $font-stack;$ color: $primary-color;$ } 

## IndentedSyntax

• Uses the .sass file extension 

• Indentation-based, like Python 

• Was the original syntax 

$font-stack: Helvetica, sans-serif$ $primary-color: #333$ body
    font: 100% $font-stack$ ;
    color: $primary-color$ ; 

## SASS: VARIABLES

## • Sass supports variables

• They are ways to re-use values throughoutour stylesheets 

• Whenwe compile a Sass file, variables are substitutedby theirvalue 

$font-stack: Helvetica, sans-serif;$ $primary-color: #333;$ body {
    font: $font-stack;$ color: $primary-color;$ } 

```css
body {
    font: Helvetica, sans-serif;
    color: #333;
} 
```

@luigi ➜ D/O/T/W/2/e/tooling/sass $ sass file.scss file.css 

## SASS: NESTING

• In HTML, we have a clear nested elementhierarchy 

• In plain CSS, we cannot have nested rules 

• Sass introducessupport for nesting. It can make code more readable 

• Too much nesting is a bad practice though! Leads to over-specific CSS! 

```scss
.elem {
    color: red;
    span {
    color: blue;
    a {
    color: green; // applies to <a>s contained
    }
    }
}
.
.elem {
    color: red;
}
.elem span {
    color: blue;
}
.elem span a {
    color: green;
} 
```

## SASS: NESTING

```scss
/* nesting.scss */

nav {
    ul {
    margin: 0;
    padding: 0;
    list-style: none;
    }

    li { display: inline-block; }

    a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
    }
} 
```

```css
/* nesting.css */

nav ul {
    margin: 0;
    padding: 0;
    list-style: none;
}

nav li {
    display: inline-block;
}

nav a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
} 
```

## SASS: MIXINS

• Mixins are a way to re-use a group of CSS/Sass declarations 

• Can be declaredusing the at-rule @mixinfollowedby an identifier 

• Can thenbe includedusing the @includerule 

```scss
@mixin clear-list {
list-style-type: none;
padding: 0; margin: 0;
li {
display: inline-block;
}
}
nav ul {
background-color: aliceblue;
@include clear-list;
} 
```

```css
nav ul {
    background-color: aliceblue;
    list-style-type: none;
    padding: 0;
    margin: 0;
}
nav ul li {
    display: inline-block;
} 
```

## SASS: MIXINS

## • Mixins can also optionallyinclude one or more parameters

```scss
@mixin theme($color: DarkBlue) {
    background: $color;
    color: #fff;
}
.info {
    @include theme;
}
.danger {
    @include theme($color: DarkRed);
} 
```

```css
.info {
    background: DarkBlue;
    color: #fff;
}

.danger {
    background: DarkRed;
    color: #fff;
} 
```

## SASS: MODULES

```scss
/* base.scss */
$font-stack: Helvetica, sans-serif;
$primary-color: #333;

body {
    font: $font-stack;
    color: $primary-color;
} 
```

```scss
/* example.scss */
@use 'base';
.inverse {
    background: base.$primary-color;
    color: white;
} 
```

```css
/* example.css */
body {
    font: Helvetica, sans-serif;
    color: #333;
}
.inverse {
    background-color: #333;
    color: white;
} 
```

## SASS: PARTIALS

• Sass files starting with an underscore are called partials 

• These files are meantto only be includedby otherfiles 

• Sass will not generate a stand-alone CSS files for partials 

• A Sass file including all variables could be a good exampleof a partial 

```scss
/* _variables.scss */
$primary-color: purple;
$accent-color: orange;
$background-color: beige; 
```

## SASS: LISTS AND MAPS

• Lists are sequences of values separatedby commas, spaces , or slashes as long as it is consistent across the list. 

• Mapsare sequences of key-value pairs. 

• Each pair has the form <key>:<value>. 

• Keys must be uniquewithina map. 

$list: (120px, 240px, 480px, 800px);$ $map: ("xs": 480px, "md": 768px, "lg": 1024px);$ 

## SASS: CONTROL FLOW RULES

• Sass provides rules to control whetherstyles get emitted, or to emit themmultiple times with small variations 

• Think of it as a template engine for generatingCSS files! 

• Same idea as control flow constructs in template engines 

• @if/@elsecan be used to conditionallyemit styles 

• @eachcan be used to iterate over all elementsin a list/map 

• @forand @whilehave the usual semantics 

## SASS: @IF/@ELSE

```scss
@use "sass:math";

@mixin avatar($size, $circle: false) {
    width: $size;
    height: $size;

    @if $circle {
    border-radius: math.div($size, 2);
    }
}

.square-av {
    @include avatar(100px, $circle: false);
}
.circle-av {
    @include avatar(100px, $circle: true);
} 
```

```css
.square-av {
    width: 100px;
    height: 100px;
}
.circle-av {
    width: 100px;
    height: 100px;
    border-radius: 50px;
} 
```

## SASS: @EACH

```css
\(sizes: ("xs": 480px, "md": 768px, "lg": 1024px);@each \(sizeName\), \(sizeMaxWidth\) in \(sizes \) { @media screen and (max-width: \(sizeMaxWidth\)) { .hidden-#{\(sizeName\) } { display: none; } } } @media screen and (max-width: 480px) { .hidden-xs { display: none; }} @media screen and (max-width: 768px) { .hidden-md { display: none; }} /*.hidden-lg omitted for the sake of brevity*/ 
```

## CSS FRAMEWORKS

Well, these are notreally«Frameworks» as in «Software Frameworks 

## CSS FRAMEWORKS

• Also whenwriting CSS code for ourfront-end, we might find ourselves solving the same problemsover and over again 

• Create a layout system 

• Create a consistent typograph 

• Style our tables, list, UI-components 

• Reset user agent styles to get a consistent appearenceon any browser 

• Luckily, thereis no need to start from scrach everytime! 

• ManyCSS frameworks exist, providinga set of general-purposestyles • Wecan use the providedstyles as-is, or we can do some fine-tuning on top! 

## CSS FRAMEWORKS

Widely-used CSS frameworks include: 

• Bootstrap(the most popular framework, originally from Twitter) 

• Tailwind (knownfor its utility-first approach) 

Materialize, Foundation, Bulma, PureCSS, … 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/59c669b612f4cb69475ffef647431b88f25512b1a04119fae5cad7de5dc6acbc.jpg)


## USING CSS FRAMEWORKS

• Frameworks are a set of one or more CSS file 

• We just need to import these CSS files in our pages, and use th classes provided by the framework (as described in the doc 

• We can download the CSS files and serve them from our own serv 

• Or we can use CDNs (Content Delivery Networks) that host the C files for us. 

• Quick and convenient for prototyping, but raises some privacy concern 

• Let’s look at a page featuring Bootstrap 5. 

• Live demo time! 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/b347193570c567d02f7a8253dcc208820d2b1770ab37da56bb6946cf9cc7331c.jpg)


Web Technologies Course 

$0/mo 

5 hello-world examples included Learn about HTML4. CSS2, CGI Email support 

Free 

Sign up for free 

## Pricing

Discover our competitive plans and master Web Technologies 

Pro 

$15/mo 

20 hello-world examples included Learn about server-side frameworks Priority email support 

Get started 

Enterprise 

$29/mo 

100+ hello-world examples included Full content up-to Angular 17 and Vite Email and Teams support 

Contact us 

## Compare plans

<table><tr><td></td><td>Free</td><td>Pro</td><td>Enterprise</td></tr><tr><td>Hello World Examples</td><td>5</td><td>20</td><td>100+</td></tr><tr><td>Modern Web Technologies included</td><td></td><td>√</td><td>√</td></tr><tr><td>Animated Gifs of Cats on a Computer</td><td></td><td></td><td>√</td></tr></table>

## CUSTOMIZING CSS FRAMEWORKS

• Wemightnot wantourwebsite to look the same as a numberof other websites builtusing the same framework 

• The pre-definedstyles in the framework mightnot meetourneeds for some particularaspects 

• Most CSS frameworks are built using Sass or a similar tool. One way t customize a CSS framework is to change the build variables (e.g.: colors, fonts, sizes, etc…) according to our need, and thenbuild the framework again. 

• Anotherapproachis to definecustom CSS styles thatoverridesome of the framework’sstyles. 

//overriding Bootstrap variables $primary: #00647a;$ $secondary: rgb(254, 203, 110);$ @import "../node_modules/bootstrap/scss/bootstrap.scss"; 

## CUSTOMIZING BOOTSTRAP WITH SASS

• Wecan import the main bootstrap Sass file (or only some of its modules such as the grid system, the typography, etc…), and overri some variables 

• After compiling with Sass, we will get our own, custom Bootstrap flavor 

• Let’s compile a custom version of Bootstrap 

• Live demo time! 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/305335fe027de7be0fef4a99aeb90bbe120510dbe794fedde30b26a3e68fdac0.jpg)


Web Technologies Course 

$0/mo 

5 hello-world examples included Learn about HTML4, CSS2, CGI Email support 

Free 

Sign up for free 

## Pricing

Discover our competitive plans and master Web Technologies. 

Pro 

$15/mo 

20 hello-world examples included Learn about server-side frameworks Priority email support 

Get started 

Enterprise 

$29/mo 

100+ hello-world examples included Full content up-to Angular 17 and Vite Email and Teams support 

Contact us 

## Compare plans

<table><tr><td></td><td>Free</td><td>Pro</td><td>Enterprise</td></tr><tr><td>Hello World Examples</td><td>5</td><td>20</td><td>100+</td></tr><tr><td>Modern Web Technologies included</td><td></td><td>✓</td><td>✓</td></tr><tr><td>Animated Gifs of Cats on a Computer</td><td></td><td></td><td>✓</td></tr></table>

## BUNDLING AND MINIFICATION

## BUNDLING

• Bundling combines multiple css or js files into a single one 

• This way, browsers performfewerHTTP requests to load a page 

```html
<!DOCTYPE html>
<html lang="en">
<head>
<title>Page</title>
<link rel="stylesheet" href="a.css">
<link rel="stylesheet" href="b.css">
<!-- other stylesheets -->
<script type="javascript" src="a.js"></script>
<script type="javascript" src="b.js"></script>
<script type="javascript" src="c.js"></script>
<!-- other scripts -->
</head>
</html> 
```

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/2c8ca02cf6e5e40e7204b023b3343cb0a0cc78f2610ca469ffc821fba6520357.jpg)


## BUNDLING

• Bundling combines multiple css or js files into a single one 

• This way, browsers performfewerHTTP requests to load a page 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/efba2174b16f3819c352de1db6f4154b5563d2f72da46b4a735c3af1af2cc55d.jpg)


## BUNDLING

• AdditionalHTTP requests introduce latency 

• Caching strategies can help on subsequentpage loads 

• Still, including many stylesheet/scripts has an impact on the first pag load 

• Bundling is a widely-adoptedperformance optimizationstrategy 

• Beware: the orderin whichthe single files are appendedin the bundl matters! 

## BUNDLING: ‘HISTORICAL’ NOTE

• BeforeES modules wereavailable in browsers, therewas no way of writing modular JS code for browser 

• Bundlers (e.g.: tools like Webpack, Rollup, or Parcel) took care of concatenatingall source modules in a way thatbrowsers could understand 

## TREE SHAKING

Bundlersoftenperformalso Tree Shaking (i.e., dead code elimination) 

• Weoftenneedonly some of the functionalityof the moduleswe import 

• Modulescan be quitelarge. Including an entirelarge modulein the JavaScript code we distributewith ourweb pages, whenwe onlyuse one of its functions, is ineffecient. 

• Tree Shaking analyzes imports and export to prune out all unusedcode from the final bundle 

• This can have a significant impact on bundle size (and thus on page load performance) 

## TREE SHAKING

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/3002d389b39b6b92614dd46fd07af183594d899a08780b6ee692813b01b8a653.jpg)



Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 25 - Frontend Toolin


## TREE SHAKING

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/899c620b578cbe6cb8defc89a2a1b59ca1437fd25f262ba906dcba7ab5e6f1c1.jpg)



Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 25 - Frontend Toolin


## TREE SHAKING

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/3adaeb42ce9a34662dbf3f4bdac1078f688d7027b4c784480b7aa1c0b1de6df7.jpg)



Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 25 - Frontend Toolin


## MINIFICATION

• Whenhumanswritecode, indentationand propervariablenames are crucial • readability, understandability, maintainability… 

• Browsers don’treallyneedreadablecode 

• Wecould optimizefile transfer by removing «unnecessary» whitespaces and shortening our source code withoutimpacting its functionality 

• This process is called minification, and the resulting compressed files are referredto as minified 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/ffbbd4307d03018fb2c36fa1cbde8fcafcba594f713712c32f4a3a42cc1c677d.jpg)



A Steamroller«minifying» code. Image generatedby DALL-E 3


## MINIFICATION: EXAMPLE

```javascript
let msg = "Hello";
let name = "Web Technologies";
let str = cargo, cargo!;
let b = true;
if (b === true)
    document.getElementById('msg').innerHTML = str;

let msg = "Hello", name = "Web Technologies", str = cargo, cargo!`, b = !0; !0 === b && (document.getElementById("msg").innerHTML = str);

• 188 Bytes
• 123 Bytes
• 34.57% compression
• Saved 65 Bytes 
```

## MINIFICATION: EXAMPLES

## The effects of minificationare greaterthe larger the source files

• React 18.2.0 weights ~85kB 

• The minifiedReact library weights ~25kB 

• Compression rate: ~70%, saving ~60kB in file transfer size 

• Moment.js2.29.4 weights ~151kB 

• The minifiedversion weights ~75kB 

• Compression rate: ~50%, saving ~76kB in file transfer size 

## DEVELOPMENT AND BUILD WITH VITE

## VITE

• Pronounced/vit/ (like «veet») 

• A tool to support web developers i developing and deploying their projec 

• Two key components 

• A development serverwith a number ofadvanced features to streamline developmen 

• A build toolto create highly optimized stati assets, ready for productio 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/3fea98a2b018d32f53c19180f68815249426a73b38169c12c60870cda2ff8c07.jpg)


## CREATING A VITE PROJECT

@luigi ➜ D/O/T/W/2/e/tooling/vite $ npm create vite@latest 

Project name: ... hello-vite Select a framework: » - Use aVanill VanillaSelect a variant: » - Use arroTypeScript 

ReactJavaScriptScaffolding roject in D/O/T/W/2/e/tooling/vite... 

LitDone. Now run: 

Solidcd hello-vite Qwiknpm nstall Othersnpm run dev 

In newerversions, the wizard is slightly different(but asks the same things nonetheless) 

## LET’S TAKE A LOOK AT THE SCAFFOLDING

```json
{
    "name": "vite-new",
    "private": true,
    "version": "0.0.0",
    "type": "module",
    "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
    },
    "devDependencies": {
    "typescript": "~6.0.2",
    "vite": "^8.0.10"
    }
} 
```

Note: you may see newerreleases of vite and ts 

## • dev starts the dev server.

Vite watches for changes to the source files, and automatically reloads the web app when necessary (live reload). 

• buildgeneratesan optimized bundle, ready for productio 

• previewis a simple static server, serving the files generatedduringthe build phase. 

## LET’S TAKE A LOOK AT THE SCAFFOLDING

• Let’s take a look at the rest of the scaffolding code 

• Live demo time! 

• Will the lecturerbe able to actually start the dev server, make a meaningfulimprovementto the web app, and build the wholeapp again? 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/d9878c176d4ab6ed84d96c8f6ece90d00c5d1fd31d470f50b9d76df29cc84bbc.jpg)


## STARTING THE DEV SERVER

@luigi ➜ D/O/T/W/2/e/tooling/vite $ cd .\hello-vite\ @luigi ➜ D/O/T/W/2/e/t/v/hello-vite $ npm install 

added 14 packages, and audited 15 packages in 4s 

@luigi ➜ D/O/T/W/2/e/t/v/hello-vite $ npm run dev 

> hello-vite@0.0.0 dev 

> vite 

VITE v6.3.5 ready in 808 ms 

➜ Local: http://localhost:5173/ 

➜ Network: use --host to expose 

➜ press h + enter to show help 

## STARTING THE DEV SERVER

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/a680c4217af1dcea71bc83bdaa8ce5bf4517146414ac2181d3460a09ccb43d07.jpg)


## ADDING SASS TO THE MIX

• Suppose we wantto include an additionalSass stylesheet 

• First, we needto install sass in this project dev dependencies • > npm install –D sass 

• Then, we create a sass stylesheet fil 

• We let Vite know that that file needs to b included in the ap 

• We can do that by importing it our main.ts file 

• Vite automatically will detect a Sass file, compile it using sass, and bundle it after th original CSS file. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/8abfee5a-491e-48e8-b3ef-7acc588ffacf/029929d4b9744b1dc987d6beb5fc473ed97a660c05ed301e7bbb97629b670f94.jpg)


## BUILDING OUR PROJECT

@luigi ➜ D/O/T/W/2/e/t/v/hello-vite $ npm run build 

> hello-vite@0.0.0 build > tsc && vite build 

vite v8.0.10 building client environment for production.. 10 modules transformed. Computing gzip size dist/index.html 0.46 kB gzip: 0.29 kB dist/assets/vite-BF8QNONU.svg 8.70 kB gzip: 1.60 kB dist/assets/hero-CLDdwZDr.png 13.05 kB dist/assets/index-v5kLGx6_.css 1.21 kB gzip: 0.63 kB dist/assets/index-DiAK_ebR.js 3.05 kB gzip: 1.62 kB 

✓ built in 173ms 

## BUILDING OUR PROJECT

Duringthe build phase, Vite did quitea lot of work for us 

• Analyzed whatare the static resources we actually use in our app 

• Compiled Sass (resp. TypeScript) files to CSS (resp. JavaScript) files 

• BundledSass and CSS files in a single file 

• BundledJavaScript files in a single file 

• Minifiedthe bundle file 

• Performedfilenamefingerprintingon the final bundles 

• Movedall resources to the /dist directory, and updatedthe index.htm file with correct imports for the bundle 

## FILENAME FINGERPRINTING

• The final bundles producedby Vite have a peculiarname: • index-v5kLGx6_.css, index-DiAK_ebR.js 

• The last part of the filename is an hash of their current content 

• This way, when we build a new version of the app, with some chang to the css or js files, the filename will chang 

• This techniques can be used to avoid cache staleness issues 

• Suppose the files were called simply index.css and index.js 

• A browser visits our page one minute before we roll out a new versi 

• That browser might keep using the old index.css and index.js files it stored in its cache for some time 

## REFERENCES

## • Client-side Tooling Overview

MDN web docs https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Understanding_client-side_tools/Overvie 

## • Sass: Guide

https://sass-lang.com/guide/ 

• Bootstrap: GettingStarted https://getbootstrap.com/docs/5.3/getting-started/introduction 

## • Getstartedwith TailwindCSS

https://tailwindcss.com/docs/installatio 

## • Vite: Official Guide

https://vitejs.dev/guide 