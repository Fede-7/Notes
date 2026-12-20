## WEB ACCESSIBILITY

Luigi Libero Lucio Starace, PhD 

luigiliberolucio.starace@unina. 

https://squids.unina.it; https://luistar.github.i 

https://www.docenti.unina.it/luigiliberolucio.stara 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/bedcc99c95815293da1fa63264aa5af34900d569a86a90b41e7b48741a6036c0.jpg)


## WEB ACCESSIBILITY

• Web accessibility means that websites, tools, and technologies a designed and developed so that people with disabilities can use the 

• Specifically, everyone should be able to 

• Perceive, understand, navigate, interact, and contributeto the We 

• Web Accessibility encompasses all disabilities that affect web access: 

Auditory 

Cognitive 

Neurological 

Physical 

Speech 

Visual 

## WEB ACCESSIBILITY: FOR EVERYONE

## Web Accessibility benefits also people withoutdisabilities

• People using mobile phones, smart watches, smart TVs and other devices with small screen/differentinput modes 

• People with «temporary disabilities» 

• E.g.: Broken arm or lost glasses 

• People with «situationallimitations» 

• E.g.: reading a screen in brightsunlight, or working in an environmentwhere theycan’t listen to audio 

## WEB ACCESSIBILITY

• Accessibility is essential for developers and organizations that want t create high-quality websites and web tools, and not exclude peopl from using their products and services 

• Not only about inclusion. There is a business case for accessibility. • Accessible design improves user experience and satisfaction 

• Accessibility is also required by lawin many situations 

• Italian Stanca Law 

• Web Accessibility Directive (WAD 

• European Accessibility Act (EAA) 

## ESSENTIAL COMPONENTS OF ACCESSIBILITY

## • Accessibility is a chain involving several components

• Content: the information in a we page (text, media, markup, … 

• User agents: browsers, media players otheruser agents 

• Assistive technology: screen readers, alternative keyboards, … 

• Authoring tools: software and technologies to create web app 

## • Evaluation tools: web accessibility assessment tools, validators, …

[![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/7efa0e50a6a03d76257f620b5b5b1e2dac63046f84c7508b9ec0b35a45042feb.jpg)]()



https://www.w3.org/WAI/fundamentals/componen


## GUIDELINES AND STANDARDS

• The W3C Web Accessibility Initiative (WAI) develops web accessibility standardsfor the different component 

• Authoring Tool Accessibility Guidelines (ATAG) 

• Web Content Accessibility Guidelines (WCAG 2) addresses web content, and i used by developers, authoring tools, and accessibility evaluation too 

User Agent Accessibility Guidelines (UAAG)addresses web browsers and media players, including some aspects of assistive technologie 

• W3C also developestechnical specifications related to accessibility: • ARIA, the Accessible Rich Internet Applications, which defines a way to mak web applications more accessible to people with disabilitie 

## CORE ACCESSIBILITY PRINCIPLES

The POURprinciples are the core foundationof the WCAG 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/84616cff55f2ad937626b1b37d23448978e62fd9b21a8acea624d479188a73d4.jpg)


Perceivable 

• Present information in ways that people can recognize and use, no matter what senses they rely on or ho they consume content. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/7a4cb9aad1a243f685d0b150030777c8e4817babed90f2b31b7917e36f42ef19.jpg)


Operable 

• Make controls and information easy to navigate and use, no matter how someon interacts with it. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/d7b12bb62503022f83471ecf515e0e2154dda7327fb6550e06bcfcea0993293d.jpg)


Understandabl 

Make it easy fo people to understan information and how to complete tasks. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/8b9f6525fde62433c6005964a994455907864c7630950a444a4e6fac69479fa2.jpg)


Robust 

Make web apps tha work with differen web browsers, assistive technologies, operating systems, and versions. 

## PERCEIVABILITY: TEXT ALTERNATIVES

• Text alternativesare equivalentsfor non-text content. E.g.: 

• Short equivalents for images, including icons, buttons, and graphi 

• Description of data represented on charts, diagrams, and illustratio 

• Brief descriptions of non-text content such as audio and video file 

• Labels for form controls, input, and other user interface compone 

• These alternatives should convey the purposeof media/functions to provide an equivalent user experienc 

• What would be a good text alternative for this search button ? • “Magnifying glass” is not a good alt text. “Search” is a good on 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/d1c2bf67ca88111052cf9fa113d05127d5dd975082353586a1e8af72843d53d1.jpg)


## TEXT ALTERNATIVES: EXAMPLES

• Text alternativescan be set using the alt attributeon images 

• ARIA attributeslike aria-label and aria-labelledbycan also be used • aria-label gives a name to UI elements(screen readers read this name aloud) 

• aria-labelledbygives a UI elementa text name by pointingto otherelementsin the page 

```txt
<button aria-label="Close">
    <svg focusable="false" width="17" height="17">
    <path d="m.96 (actual path omitted) 2.16Z"
    fill="black"/>
    </svg>
</button> 
```

```twig
<div role="img" aria-labelledby="star-id">
    <img src="fullstar.png" alt="">
    <img src="fullstar.png" alt="">
    <img src="fullstar.png" alt="">
    <img src="fullstar.png" alt="">
    <img src="emptystar.png" alt="">
</div>
<div id="star-id">4 stars out of 5</div> 
```

## CAPTIONS AND ALTERNATIVE FOR MULTIMEDIA

• People who cannot hear audio or see video need alternatives. E. 

• Text transcripts and captions for audio/video conte 

• Audio descriptions, i.e., narrations to describe important visual details in vide 

• Sign language interpretation of audio conte 

• Well-written text transcripts containing the correct sequence of a auditory or visual information provide a basic level of accessibility an facilitate the production of captions and audio description 

## CONTENT PRESENTABLE IN DIFFERENT WAYS

## Users should be able to change the presentation of conte

• Headings, lists, tables, input fields, and content are marked-up properl • Use semantic HTML tags where appropriat 

• Sequences of information or instructions are independent of any presentat 

• This generally allows content to be correctly read aloud, enlarged, adapted to meet the needs and preferences of different peo 

• Using custom color combinations, text size, or other styling to facilitate readin 

• Facilitates other forms of adaptation, including automatic generation of pa outlines and summarie 

## CONTENT IS EASIER TO SEE AND READ

## Distinguishable content is easier to see and hea

• Color not used as the only way of conveying information or identifying cont 

• Default color combinations provide sufficient contras 

• When users resize text up to 400% or change text spacing, no information is lo 

• Text reflows in small windows and when users make the text larg 

• Images of text are resizable, replaced with actual text, or avoided where possi 

• Users can pause, stop, or adjust the volume of audio that is played on a webs 

• Background audio is low or can be turned off, to avoid interference or distract 

## BAD CONTRAST/COLORS

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/5e08930f54aa121e17a6d25e2065a222d41aaae960c56f465f8bf16c22c3139f.jpg)


## Protanopia (red blindness)

## Badly designed web page

## Deuteranopia (green blindness)

## Loss of contrast

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/b40aac678b915a78b77505e9089f5ea9e7f82db85c774aef7e9d5e4ffbce78dd.jpg)


## Achromatopsia

## OPERABILITY: KEYBOARD ACCESSIBILITY

• Many people do not use the mouse and rely on the keyboa 

• This requires keyboard access to all functionality, including for controls, input, and other user interface componen 

• Keyboard accessibility includes: 

• All functionality that is available by mouse is also available by keyboar 

• Keyboard focus does not get “trapped” in any part of the conte 

• Web browsers, authoring tools, and other tools provide keyboard supp 

• Meeting this requirement helps keyboard users, including people usi alternative keyboards such as keyboards with ergonomic layouts, oscreen keyboards, or switch devices 

## KEYBOARD ACCESSIBILITY: BYPASS BLOCK

• Bypass blocks (or skip links) are a way to skip contentthat isrepeated in multiple web pages whenusing keyboardnavigation 

• Think of the navigationbar, for example 

• It’s tedious to TAB over the entiremenu everytime we get a visit page 

• A bypass block is generallya link, visible only whenfocused, thatpoints to the main contentof the web page 

## KEYBOARD NAVIGATION AND BYPASS BLOCKS

SQulDS Lab-Official Website × 

SQUIDS LAB 

SQUIDS – Software Quality and Intelligent Data-driven Systems 

Advancing Software Quality and Data-driven Intelligence 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/83f70b2a08a9f13f215e32696e9434ebd118a9e25cf1c383ac06c0bc814003b5.jpg)


We study dependable software engineering practices and the design of data-driven Al systems, combining quality assurance with adaptability. 

CHECK OUT WHAT WE'RE WORKING ON 

JOIN US: THESES AND COLLABORATIONS 

Latest News (see all) 

## OPERABILITY: GIVE ENOUGH TIME

• Some people need more time than others to read and use the conte 

• Some people require more time to type text, understand instructions, ope controls, or to otherwise complete tasks on a websit 

• Examples of providing enough time include providing mechanisms t 

• Stop, extend, or adjust time limits, except where necessa 

• Pause, stop, or hide moving, blinking, or scrolling conte 

• Postpone or suppress interruptions, except where necessa 

• Re-authenticate when a session expires without losing dat 

## OPERABILITY: DIFFERENT MODALITIES

• Input modalities beyond keyboard, such as touch activation, voi recognition (speech input), and gestures make content easier to u 

• Yet not everyone can use each of these modalities. Particular desig considerations maximize their benefit. E.g. 

• Gestures that require dexterity or fine movement have alternatives that do require high dexterit 

• Labels presented to users match corresponding entities in the code, to suppo activation by voice 

• Buttons, links, and other active elems are large enough to make them easier t activate by touch 

## UNDERSTANDABILITY: TEXT

• Content authors need to ensure that text content is readable a understandable to the broadest audience possible, including when it read aloud by text-to-speech. 

• Identify the primary language of a web pag 

• Identify the language of text passages, phrases, or other par 

• Provide definitions for any unusual words, phrases, idioms, and abbreviatio 

• Use the clearest and simplest language possible, or provide simplified versio 

• Meeting this requirement helps software, including assisti technology, to process text content correctl 

## UNDERSTANDABILITY: CONSISTENCY

• Many people rely on predictable user interfaces and are disoriented distracted by inconsistent appearance or behavior. 

• Examples of making content more predictable includ 

• Navigation mechanisms that are repeated on multiple pages appear in t same place each time 

• User interface components that are repeated on web pages have the sa labels each time 

• Meeting this requirement helps people to quickly learn the functiona and navigation mechanisms provided on a website, and to opera them according to their specific needs and preference 

## UNDERSTANDABILITY: ERRORS

• Forms and other interaction can be confusing or difficult to use f many people, and, as a result, they may be more likely to ma mistakes. 

• Examples of helping users to avoid and correct mistakes includ 

• Descriptive instructions, error messages, and suggestions for correctio 

• Context-sensitive help for more complex functionality and interacti 

• Opportunity to review, correct, or reverse submissions if necessa 

## ROBUSTNESS: COMPATIBILITY WITH TOOLS

• Robust content is compatible with different browsers, assisti technologies, and other user agent 

• Examples of how this can be achieved includ 

• Ensuring markup can be reliably interpreted, for instance by ensuring it is va 

• Use semantic markup correctly when appropria 

• Providing a name, role, and value for non-standard user interface component 

## • Meeting this requiremen

• Helps maximize compatibility with current and future user agents, includi assistive technologies. 

• Enables assistive technologies to process the content reliably, and to prese or to operate it in different way 

https://www.youtube.com/watch?v=3f31oufqFS 

## A NICE 7-MINUTE VIDEO TO WATCH

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/2fbf1ceafd9ee89e781f668be7e0fe8e12e10bbf76f28d7963352ce62080f8e6.jpg)



Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 34 - Web Accessibility


## WEB CONTENT ACCESSIBILITY GUIDELINES

• The Web Content Accessibility Guidelines(WCAG) 2.2 is a set of 13 guidelines, organized under the 4 POUR principles 

• For each guideline, manytestable success criteria are defined 

• Each success criteriais assigned one of threeconformancelevels: 

• A: Minimum standard. The most basic level. 

• AA: Strong accessibility. New software should target this level. 

• AAA: Highest standard. Hard to achieve for any typeof content. 

• Higher conformancelevels include the previousones. 

• The guidelines can be checked out here. 

## WCAG GUIDELINES: EXAMPLES

## • Guideline 1.4 Distinguishabl

• Success Criterion 1.4.1 Use of Color (Level A) Color is not used as the only visual means of conveying information, indicati an action, prompting a response, or distinguishing a visual elemen 

• Success Criterion 1.4.4 Resize Text (Level AA) Except for captions and images of text, text can be resized without assistive technologyup to 200 percent without loss of content or functionali 

## • Success Criterion 1.4.6 Contrast (Enhanced) (Level AAA) • Success Criterion 1.4.6 Contrast (Enhanced) (Level AAA)

The visual presentation of text and images of text has a contrast ratioof at least 7:1, with limited exceptions specified in the success criterio 

## TESTING ACCESSIBILITY

• Differenttools exist to check for accessibility issues and help devs build accessible web apps 

• Browser Dev Tools include an Accessibility tab with several useful features 

• Contrast checker tools can help measurethe constrast ratio (e.g.: WebAIM) 

• Dedicatedbrowser extensions like WAVE can help analyze web pages 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/658fe766423ee8ba0fd240880862bb0b254e2b7ad4161fcc12ea3bb043dbd26f.jpg)


web accessibility evaluation tool 

https://wave.webaim.org 

## BROWSER DEV TOOLS: ACCESSIBILITY

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/c147b7b72159f360e69d8dea3b5afe382ee621fa8ab3828a9d4eccd2d5f8fd25.jpg)


## WAVE: EXAMPLE

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/9f952e06-e17c-4915-ab76-5659a9031847/2b5b497e30469b27da33b250030cb1c6d9dc4a40272247fdefcf8abb0cd528ba.jpg)



https://squidslab.github.io/accessible_university/before_u.ht


## ASSIGNMENT

One last assignment, for old times’ sake. 

• In this assignment you will assess the accessibility of a deliberatel inaccessible (fictitious) universitywebsite 

• Repo forked here: https://github.com/squidslab/accessible_universi 

• Also deployedhere: https://squidslab.github.io/accessible_university/before_u.ht 

• After that, you should fix the issues and make the website accessible 

• A possible solution is providedin the repo in after_u.htm 

• List of accessibility issues is also available at: https://squidslab.github.io/accessible_university/issues.htm 

## REFERENCES

## • Introductionto Accessibility W3C – WAI https://www.w3.org/WAI/fundamentals/accessibility-intro/

## • Accessibility Principles

W3C – WAI https://www.w3.org/WAI/fundamentals/accessibility-principles/ 

## • Web Content Accessibility Guidelines(WCAG 2) W3C - WAI https://www.w3.org/WAI/standards-guidelines/wcag/

## • ARIA reference

MDN web docs https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Referenc 