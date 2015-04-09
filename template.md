# template

A template is the basic structure of a certain type of webpage, with all design elements in place and with _placeholders_ that indicate the place where real content will be inserted at runtime.

Placeholders are added to a template in the form of `{{% name_of_placeholder %}}`

Every template has at least `{{% content %}}` (if this placeholder is not found, the template is invalid). 

One template can be used in several webpages on the website. 

_example_

- a template for a post in een blog

## structure of template

A template is composed of two main parts:

- **heading** with template settings
- **content** in Markdown

The heading and content are separated by three lines:

- an empty line
- a line with ===
- an empty line

_example_

    title: Blogging on an airplane  
    date: 2015-04-09  
    access: public  
    comments: yes  
    
    ===
    
    start of content in Markdown {{% title %}}

    {{% date %}}  
    {{% content %}}  

## heading



## content