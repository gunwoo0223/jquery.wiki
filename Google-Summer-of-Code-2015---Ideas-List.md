This will host the public ideas list of GSoC 2015

## Proposal template

## [project]

Brief explanation:

Expected results:

Knowledge Prerequisite:

Mailing list or IRC channel: 

Mentor, with backup:

When adding an idea to this section, please try to include the following data:
* if the application is not widely known, a description of what it does and where its code lives
* a brief explanation
* the expected results
* pre-requisites for working on your project
* if applicable, links to more information or discussions
* mailing list or IRC channel for your application/library/module
* your name and email address for contact (if you're willing to be a mentor)

# Ideas

## [jQuery UI](http://jqueryui.com/) - interactions rewrite

Brief explanation: Since touch events were first introduced, jQuery UI users wanted to use interactions, like draggable or sortable, on touch screens. Due to patent and design issues around touch events, jQuery UI never directly supported those. In 2014, the jQuery Foundation adopted the PointerEvents Polyfill (PEP), sending a strong signal in support for PointerEvents. The next step is to update our interactions to use PointerEvents directly, while using PEP to provide the necessary support. There are also plans for improving the APIs of all interactions, making them simpler and more flexible. The [wiki page for interactions](http://wiki.jqueryui.com/w/page/50166448/Interaction) has more details.

Expected results: Tackle one of the several tasks available here: Update the interactions branch to use only PointerEvents (instead of mouse/touch/pointer), while loading PEP. Help improving PEP itself, e.g. to extend support to IE8. Implement the draggable API redesign. Help redesign the other interactions, along with their implementation.

Knowledge Prerequisite: JavaScript

Mailing list or IRC channel: #jqueryui-dev on Freenode

Mentor, with backup: Jörn Zaefferer, Alexander Schmitz


## [jQuery UI](http://jqueryui.com/) - new demo system

Brief explanation: Demonstrating how to use the widgets, interactions and effects of jQuery UI is an integral part of the library. While there are existing demos, there is huge potential for improving these. There are almost no real-world demos, which could be built. Instead of forcing users to copy code to somewhere else, in order to experiment with it, we'd like to integrate `jsbin.com`, to make it trivial to edit each demo. [jqueryui.com issue #96](https://github.com/jquery/jqueryui.com/issues/96) has more details.

Expected results: A new information architecture to organize and browse our demos, between real-world demos and technical demos that show each aspect of a widget's API. Or the implemented `jsbin.com` integration. The latter should be reusable for other projects inside (jQuery Mobile, Chassis) and outside of the jQuery Foundation.

Knowledge Prerequisite: JavaScript

Mailing list or IRC channel: #jqueryui-dev on Freenode

Mentor, with backup: Jörn Zaefferer, Alexander Schmitz


## [jQuery UI](http://jqueryui.com/) - slider rewrite

Brief explanation: The jQuery UI slider widget has accumulated a lot of technical debt over the years. Along with various bugs we also learned about design shortcomings, and we want to address all of that in a rewrite. We also want to merge this widget with the one in jQuery Mobile, replacing theirs. One idea is to split the widget into three parts: A slider widget with a single thumb, a rangeSlider widget (mirroring the range option in the current slider) and a multiSlider, supporting any number of thumbs.

Expected results: Come up with a proposal for a new API, involving just one widget as now, or multiple as suggested above. Start implementing that new API, addressing existing bugs and making sure it can also be used in jQuery Mobile.

Knowledge Prerequisite: JavaScript

Mailing list or IRC channel: #jqueryui-dev on Freenode

Mentor, with backup: Jörn Zaefferer, Alexander Schmitz


## [QUnit](http://qunitjs.com/) - Better diff output

Brief explanation: QUnit's HTML reporter (the user interface in the browser) can be super helpful when debugging test failures. It shows a diff between the actual and expected values of most assertions. Sometimes those diffs are too big or otherwise messed up. We want to improve this with a better diff implementation, along with some QUnit-specific optimizations. The [QUnit issue #364](https://github.com/jquery/qunit/issues/364) has more details.

Expected results: A new release of QUnit which includes one or more improvements to QUnit's diff implementation.

Knowledge Prerequisite: JavaScript

Mailing list or IRC channel: #jquery-dev on Freenode

Mentor, with backup: Jörn Zaefferer, Leonardo Balter


## [QUnit](http://qunitjs.com/) - Standard reporter interface

Brief explanation: We want to provide a reporter interface that we can share with other testing tools like Jasmine and Mocha, to make it easier for integration tools - like Karma, browserstack-runner, grunt plugins - to hook into QUnit and other tools. Anyone writing a new JavaScript testing tool should be encouraged to provide the same interface, making it more reasonable to support these tools. [QUnit issue #531](https://github.com/jquery/qunit/issues/531) has more details. The [js-reporters](https://github.com/js-reporters/js-reporters) repo contains some initial work in this area.

Expected results: A js-reporter specification with enough detail to be implemented by QUnit and at least one other framework, along with at least pull requests to use that interface in integration tools.

Knowledge Prerequisite: JavaScript

Mailing list or IRC channel: #jquery-dev on Freenode

Mentor, with backup: Jörn Zaefferer, James M. Greene


## [QUnit](http://qunitjs.com/) - Support for nested suites

Brief explanation: QUnit currently only supports flat hierachies for specifying tests, while other tools support nesting suites and modules on multiple levels. This nesting can help with structuring unit tests into logical chunks that are easier to understand, e.g., by more closely mirroring the structure of the program under test. [QUnit issue #543](https://github.com/jquery/qunit/issues/543) has more details.

Expected results: Progress on the API discussion and improvements to the [existing prototype implementation](https://github.com/jquery/qunit/pull/670), preferably finishing the feature and documenting it.

Knowledge Prerequisite: JavaScript

Mailing list or IRC channel: #jquery-dev on Freenode

Mentor, with backup: Jörn Zaefferer, James M. Greene


## [scijs](https://github.com/scijs)

Brief explanation: Building a collection of high-performance numerical computing tools for the browser. This will be achieved by transpiling appropriate C/C++ libraries via emscripten.

Expected results: To have a lean library of general-interest numerical computing functions to be used inside the Browser which can be used in areas such as statistics, data visualisation, image and audio processing. In particular, algorithms of the library will prove useful in improving speed of front-end displays, e.g. responsive interfaces and allowing novel web applications. The project hopes to advance the web by building a bridge between front-end development and the scientific community.

Knowledge Prerequisite: JavaScript, C/C++

Mailing list or IRC channel: #scijs on Freenode

Mentor: Mikola Lysenko

## [Chassis](https://github.com/jquery/css-chassis) - Create a theme for a CMS that implements Chassis

Brief explanation: In order to help expedite adoption of Chassis, we would like to have a few base themes for some major open source Content Management Systems that implement Chassis. This year we are hoping to target both Wordpress and Drupal. 

Expected results: A new base theme for either Drupal or Wordpress that is ready for use.

Knowledge Prerequisite: CSS, HTML, Javascript, PHP

Mailing list or IRC channel: #css-chassis on Freenode

Mentor, with backup: Sarah Frisk, Alexander Schmitz

## [Chassis](https://github.com/jquery/css-chassis) - Styling Components for JS Libraries

Brief explanation: Help style components for use of Javascript libraries. This includes tabs, menus, modal windows, etc.

Expected results: Styled commonly used components, preferably with an example of it working with a major JS framework (jQuery mobile, jQuery UI, Angular, Ember, etc) 

Knowledge Prerequisite: CSS, HTML, Javascript

Mailing list or IRC channel: #css-chassis on Freenode

Mentor, with backup: Sarah Frisk, Alexander Schmitz

## [Chassis](https://github.com/jquery/css-chassis) - Create a Pattern Library of Chassis components

Issue: https://github.com/jquery/css-chassis/issues/11

Brief explanation: Create a pattern library of all components for Chassis (including form elements, typography, and the css components for JS frameworks) all on one page.

Expected results: An organized, searchable page (or set of pages), of the Chassis components.

Knowledge Prerequisite: CSS, HTML, Javascript

Mailing list or IRC channel: #css-chassis on Freenode

Mentor, with backup: Sarah Frisk, Alexander Schmitz

## [Chassis](https://github.com/jquery/css-chassis) - Create a theme roller for Chassis 

Issue: https://github.com/jquery/css-chassis/issues/20

Brief explanation: Create a theme roller for Chassis, that is to replace the theme roller for both jQuery Mobile and jQuery UI. For an example of what we mean by "theme roller" see: http://themeroller.jquerymobile.com

Expected results: A theme roller for Chassis that allows you to customize existing Chassis components utilizing the existing scss variables.

Knowledge Prerequisite: CSS/SCSS, HTML, Javascript, PHP(?)

Mailing list or IRC channel: #css-chassis on Freenode

Mentor, with backup: Sarah Frisk, Alexander Schmitz

## [Chassis](https://github.com/jquery/css-chassis) - Work on the Chassis website, adding demos, tutorials, and API documentation

Brief explanation: Since Chassis is looking to not only set standards for CSS, but also be compatible with multiple JS frameworks, we need documentation, demos, and tutorials.  

Expected results: Documentation on existing Chassis components, including examples of how to use them with different Javascript frameworks.

Knowledge Prerequisite: CSS/SCSS, HTML, Javascript

Mailing list or IRC channel: #css-chassis on Freenode

Mentor, with backup: Sarah Frisk, Alexander Schmitz

## [Chassis](https://github.com/jquery/css-chassis) - Themes: Using the base classes for form elements/typography/components, come up with different implementation. 

Brief explanation: Create multiple themes using the Chassis framework using the existing base classes.

Expected results: At least one complete alternative theme for Chassis.

Knowledge Prerequisite: CSS/SCSS, HTML, Javascript, Design abilities

Mailing list or IRC channel: #css-chassis on Freenode

Mentor, with backup: Sarah Frisk, Alexander Schmitz

## [jQuery Mobile](http://jquerymobile.com) - Upgrade and cleanup test suite

Brief explanation: In order to ensure maximum test coverage, on all supported platforms, the test suite needs an overhaul. The code needs to be upgraded to the QUnit 2.0 API, and the tests need to be converted to use promises, replacing `setTimeout`. At the same time it needs to be ensured full test suite passage on all supported devices on BrowserStack, to allow integration with existing CI services.

Expected results: A new test suite using the 2.0 QUnit API and passing on all supported devices via BrowserStack.

Knowledge Prerequisite: HTML, Javascript, CSS

Mailing list or IRC channel: #jqueryui-dev

Mentor, with backup: Alexander Schmitz, Sarah Frisk

## [jQuery Mobile](http://jquerymobile.com) - Switch library to use pointerevents

Brief explanation: Currently the library abstracts mouse and touch events, with a plugin named vmouse. There is no direct support for PointerEvents. Implement pointer events throughout the library, to replace the vmouse plugin, and add [PEP (PointerEvents Polyfill)](https://github.com/jquery/pep/) to provide cross-browser coverage. 

Expected results: Update the library to use pointer events and PEP.

Knowledge Prerequisite: Javascript

Mailing list or IRC channel: #jqueryui-dev

Mentor, with backup: Alexander Schmitz, Sarah Frisk

## [jQuery Mobile](http://jquerymobile.com) - Prototype Javascript transition module

Brief explanation: Currently the library uses CSS transitions and animations. These have been found to be a less than ideal solution, compared to JavaScript based animations, for the libraries needs. Prototype a new transition module using JavaScript based animations, based on jQuery's animation module.

Expected results: A new JavaScript based transition module.

Knowledge Prerequisite: Javascript, CSS, HTML

Mailing list or IRC channel: #jqueryui-dev

Mentor, with backup: Alexander Schmitz, Sarah Frisk

## [jQuery Learning Center](http://learn.jquery.com/) - Interactive tutorials for learn and other sites

Brief explanation: We would like to develop a framework for the development and presentation of interactive tutorials. The system should contain some teaching material followed by a list of tasks that should be completed by the student to test their knowledge on the material presented. The teaching material could consist of videos and/or pdf slides. Each task that should be completed by the student will have hints that the student can reveal if they get stuck. The system should detect when the student has completed the task successfully, and offer the possibility to view the correct solution.

Expected results: A new information architecture to create, organize and interact with our tutorials. 

Knowledge Prerequisite: JavaScript

Mailing list or IRC channel: #jquery-content on Freenode

Mentor, with backup: Anne-Gaelle Colom, Arthur Verschaeve
