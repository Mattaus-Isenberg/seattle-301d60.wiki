Handlebars as a library provides the ability to include it as a file or CDN linked on your HTML. Based on the mustache template language it allows for cleaner code by separating the generation of HTML from the javascript file.

Expressions - Data printed within expressions gets automatically escaped, provide more security and with support for nested values one can get access data from any javascript object.

Context- Object where properties included within curly braces are looked up.

Helpers - Since you cannot write javascript directly within handlebars one must make use of helpers which are functions you can call from your templates and help with code reusability.

Block Helpers - Just like regular helpers but have the ability to modify HTML and the content they are wrapped around.