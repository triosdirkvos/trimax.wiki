# contentpage

A contentpage contains the content and some settings in the header of a webpage. No design elements are allowed in a contentpage, only some formatting like bold, lists, titles.  Content is written in plain text, following the rules of [Markdown](http://daringfireball.net/projects/markdown/syntax) to format the text. 

_examples_

- a page with one blog post, using the template blogpost
- a page with details of a product, using the template for a product page 

## structure of contentpage

A contentpage is composed of two main parts:

- **header** with page settings for the template used
- **content** Markdown plain text with the content of the page, divided in **contentblocks**.

The header and content are separated by three lines:

- an empty line
- a line with ===
- an empty line

## header of a template

The header of a template contains template settings. For each setting, a new line is added. A setting is structured as follows: 

- name of the parameter
- a colon
- the value for that parameter

_example_

    title: blogging on an airplane

**IMPORTANT** do not type a space between the parameter and the colon

In the header of the template, all possible settings must be listed, other settings are not permitted in a contentpage that uses this template; each setting has an indication of `required` (1) or `optional` (0). 

_example of the header of a template_

    title: 1
    date: 1
    template: 1
    slug: 0
    access: 0
    comments: 0

_example of the header and start of a contentpage_

    title: Blogging on an airplane  
    date: 2015-04-09  
    template: blogpost
    slug: 2015-04-09-blogging-on-an-airplane
    access: public  
    comments: yes  
    
    ===
    
    # blog of TRImax

    {{% title %}} | {{% date %}}  

    ---

    {{% content %}}  

## content of template



Placeholders are added to a template in the form of `{{% name_of_placeholder %}}`

Every template has at least `{{% content %}}` (if this placeholder is not found, the template is invalid). 

