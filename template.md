# template

A template is the basic structure of a certain type of webpage, with all design elements in place and with _placeholders_ that indicate where real content will be inserted at runtime.

Placeholders are added to a template in the form of `{{% name_of_placeholder %}}`

Every template has at least `{{% content %}}` (if this placeholder is not found, the template is invalid). 

One template can be used in several webpages on the website. 

_examples_

- a template for a blog post
- a template for a product page 

## structure of template

A template is composed of two main parts:

- **heading** with template settings
- **content** in Markdown

The heading and content are separated by three lines:

- an empty line
- a line with ===
- an empty line

In the header of the template, all possible settings must be listed, other settings are not permitted in a contentpage that uses this template; each setting has an indication of `required` or `optional`. Abbreviations (1 or 0) are permitted:

- required: 1
- optional: 0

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

## heading

The heading of a template contains template settings. For each setting, a new line is added. A setting is structured as follows: 

- name of the parameter
- a colon
- the value for that parameter

_example_

    title: blogging on an airplane

**IMPORTANT** do not type a space between the parameter and the colon

Some settings are **required**, some are **optional**. The list with required settings can be specific for a certain website and is defined as a comma delimited list in `config.yml - section v - template-required-params`.

_example_

    template-required-params: title,date,access

## content

Content is written in plain text, following the rules of [Markdown](http://daringfireball.net/projects/markdown/syntax) to format the text. 
