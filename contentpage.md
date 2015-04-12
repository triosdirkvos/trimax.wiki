# content page

A content page contains the content and some settings in the header for a webpage. No design elements are allowed in a contentpage, only some formatting like bold, lists, titles.  Content is written in plain text, following the rules of [Markdown](http://daringfireball.net/projects/markdown/syntax) to format the text. 

_examples_

- a page with one blog post, using the template blogpost
- a page with details of a product, using the template for a product page 

## structure of content page

A content page is composed of two main parts:

- **header** with page settings for the template used
- **content** Markdown plain text with the content of the page, divided in **contentblocks**.

The header and content are separated by three lines:

- an empty line
- a line with ===
- an empty line

## header of a content page

The header of a content page contains page settings. For each setting, a new line is added. A setting is structured as follows: 

- name of the parameter
- a colon and a space
- the value for that parameter

_example_

    title: blogging on an airplane

**IMPORTANT** do not type a space between the parameter and the colon

Only those parameters listed in the header of the template, are permitted in the content page. All parameters in the header of the template with a value of 1 must be present in the header of content page; the optional parameters may be used or may be omitted. 

_example of the header and start of a content page_

    title: Blogging on an airplane  
    date: 2015-04-09  
    template: blogpost
    slug: 2015-04-09-blogging-on-an-airplane
    access: public  
    comments: yes  
    
    ===
    
    ===: content :===  
    Today at an altitude of 10000 feet, this blog started, between the airports of Brussels and Malaga ...

## content of a content page

The content of a content page is divided into **content blocks**. 

### content block

A content block is an piece of information that will be displayed on the website in a rectangular area that is defined in the template. The number of content blocks on a content page is unlimited.

A content block title is added at the top a content block on a separate line in the form of `===: name_of_placeholder :===`. Before and after a content block an empty line is added. 

A content block title looks like:

- starting with three equal signs and a space  
- the title
- ending with a space and three equal signs

Every content page has at least one content block with title `===: content :===` (if this is the only content block, then this title may be omitted). 