<!-- 1.Question: How to create a table in HTML? -->

<!DOCTYPE html>
<html lang="en">

<head>
    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design for mobile devices -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Webpage title -->
    <title>HTML Table Example</title>
</head>

<body>

    <!-- Table starts here -->
    <table border="1">

        <!-- First row for table headings -->
        <tr>

            <!-- Table heading for Name column -->
            <th>Name</th>

            <!-- Table heading for Age column -->
            <th>Age</th>

        </tr>

        <!-- Second row for table data -->
        <tr>

            <!-- Table data for Name -->
            <td>Giri</td>

            <!-- Table data for Age -->
            <td>22</td>

        </tr>

    </table>

</body>

</html>
<table> → Creates the table
<tr> → Defines a table row
<th> → Defines a table heading
<td> → Defines table data/cell
<!----------------
HTML tables are created using the <table> tag. Rows are created using <tr>, headings using <th>, and data cells using <td>. Tables are used to organize data in rows and columns.>
<!------------------------------------------------ Finish >

<!-- 
2.Question:
What is the difference between Radio Buttons and Select Elements in HTML?
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Makes the webpage responsive -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Title of the webpage -->
    <title>Radio Buttons and Select Elements</title>

</head>

<body>

    <!-- Radio Buttons Section -->
    <h3>Select Gender</h3>

    <!-- Radio button for Male -->
    <input type="radio" name="gender"> Male

    <!-- Radio button for Female -->
    <input type="radio" name="gender"> Female


    <!-- Select Element Section -->
    <h1>Select Country</h1>

    <!-- Select dropdown starts -->
    <select>

        <!-- Option for India -->
        <option>India</option>

        <!-- Option for USA -->
        <option>USA</option>

        <!-- Option for China -->
        <option>China</option>

    </select>

</body>

</html>

Radio buttons are used to select one option from visible choices, while select elements are used to create a dropdown list with multiple options

<!----------------Finish-----------!>

<!-- 
3.Question:
What is meta charset in HTML?

Answer:
Meta charset is used to define the character encoding of an HTML document.
UTF-8 helps display text and symbols correctly in the browser.
-->


<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Defines the character encoding -->
    <meta charset="UTF-8">

    <!-- Makes the webpage responsive -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Title of the webpage -->
    <title>Meta Charset Example</title>

</head>

<body>

    <!-- Heading displayed in browser -->
    <h1>Hello World</h1>

</body>

</html>
<!---------------FINISH--------------------->

<!-- 
4.Question:
What is the difference between HTML4 and HTML5?

Answer:
HTML4 is the older version of HTML with limited features, while HTML5 is the latest version that supports audio, video, semantic tags, local storage, and better mobile support.
-->

<!---------------FINISH--------------------->

<!-- 
5.Question:
Why are meta elements used in HTML?

Answer:
Meta elements are used to provide information about the HTML document, such as character encoding, page description, keywords, author name, and viewport settings. They help browsers and search engines understand the webpage properly.

--------------Finish>


<!-- 
Question:
6.Explain about inline elements in HTML.

Answer:
Inline elements are HTML elements that do not start on a new line.
They only take the width needed for their content.

Examples:
<span>, <a>, <strong>, <em>

Inline elements are mainly used for styling or formatting small parts of content inside a line.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Page title -->
    <title>Inline Elements Example</title>

</head>

<body>

    <!-- Span is an inline element -->
    <span>Hello</span>

    <!-- Anchor tag is an inline element -->
    <a href="#">Click Here</a>

    <!-- Strong tag is an inline element -->
    <strong>Important Text</strong>

    <!-- Em tag is an inline element -->
    <em>Italic Text</em>

</body>

</html>
<!-----------Finish>

<!-- 
Question:
7.Explain about block-level elements in HTML.

Answer:
Block-level elements are HTML elements that start on a new line
and take the full width available.

Examples:
<div>, <p>, <h1>, <section>

Block-level elements are mainly used to structure the webpage layout and content.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Page title -->
    <title>Block-Level Elements Example</title>

</head>

<body>

    <!-- h1 is a block-level element -->
    <h1>Welcome</h1>

    <!-- p is a block-level element -->
    <p>This is a paragraph.</p>

    <!-- div is a block-level element -->
    <div>This is a div element.</div>

    <!-- section is a block-level element -->
    <section>This is a section element.</section>

</body>

</html>

<!-----------------------Finish>

<!-- 
Question:
8.What is the HTML target attribute?

Answer:
The target attribute is used to specify where the linked document should open.

Common values:
_blank  -> Opens the link in a new tab
_self   -> Opens the link in the same tab

The target attribute is mainly used with the <a> tag.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Page title -->
    <title>Target Attribute Example</title>

</head>

<body>

    <!-- Opens link in a new tab -->
    <a href="https://www.google.com" target="_blank">
        Open Google
    </a>

</body>

</html>

<!---------------Finish>

<!-- 
Question:
9.What is the HTML head element and why do we use it?

Answer:
The <head> element contains information about the HTML document
that is not directly displayed on the webpage.

It is used to add:
- Title of the webpage
- Meta tags
- CSS links
- JavaScript files

The <head> element helps browsers and search engines understand the webpage properly.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Defines character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Webpage title -->
    <title>Head Element Example</title>

</head>

<body>

    <!-- Content visible on webpage -->
    <h1>Welcome to HTML</h1>

</body>

</html>

<!--------------- Finish>

<!-- 
Question:
What are the HTML elements that are commonly used?

Answer:
Commonly used HTML elements are used to structure webpages,
add text, links, images, tables, forms, and other content.

Some commonly used HTML elements:
<h1> to <h6>  -> Headings
<p>            -> Paragraph
<a>            -> Anchor link
<img>          -> Image
<div>          -> Division/container
<span>         -> Inline container
<ul>, <ol>, <li> -> Lists
<table>        -> Table
<form>         -> Form
<input>        -> Input field
<button>       -> Button
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Page title -->
    <title>Common HTML Elements</title>

</head>

<body>

    <!-- Heading element -->
    <h1>Welcome</h1>

    <!-- Paragraph element -->
    <p>This is a paragraph.</p>

    <!-- Anchor element -->
    <a href="#">Click Here</a>

    <br><br>

    <!-- Image element -->
    <img src="https://via.placeholder.com/150" alt="Sample Image">

    <!-- Div element -->
    <div>This is a div element.</div>

    <!-- Span element -->
    <span>This is a span element.</span>

    <!-- Unordered list -->
    <ul>
        <li>HTML</li>
        <li>CSS</li>
    </ul>

    <!-- Button element -->
    <button>Submit</button>

</body>

</html>
10.Question:
What are the HTML elements that are commonly used?

Answer:
Commonly used HTML elements are used to structure webpages,
add text, links, images, tables, forms, and other content.
<!---------------------Finish>



<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Page title -->
    <title>Types of Tags</title>

</head>

<body>

    <!-- Paired tag example -->
    <p>This is a paragraph tag.</p>

    <!-- Empty tag example -->
    <br>

    <!-- Empty tag example -->
    <hr>

    <!-- Empty tag example -->
    <img src="https://via.placeholder.com/150" alt="Sample Image">

</body>

</html>
<!-- 
Question:
11.What are the types of tags in HTML?

Answer:
There are two types of tags in HTML:

1. Paired Tags
   - Have opening and closing tags.
   - Example: <p></p>

2. Empty Tags
   - Do not have closing tags.
   - Example: <br>, <img>
-->
<!----------------------------------------------------------Finish>
<!-- 
Question:
12.Can we create dynamic web pages using only HTML?

Answer:
No, HTML alone cannot create dynamic web pages.
HTML is used only to structure the webpage.

To create dynamic web pages, we use:
- CSS for styling
- JavaScript for interactivity
- Backend technologies like Node.js, PHP, or Python for dynamic data handling.
-->
<!-------------------------------------Finish>

<!-- 
Question:
13.Can you explain briefly about lists in HTML?

Answer:
Lists in HTML are used to display items in an organized way.

14.There are three types of lists in HTML:

1. Ordered List (<ol>)
   - Displays items with numbers.

2. Unordered List (<ul>)
   - Displays items with bullet points.

3. Description List (<dl>)
   - Displays terms and descriptions.

Example:
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lists</title>
</head>

<body>

    <!-- Ordered List -->
    <ol>
        <li>HTML</li>
        <li>CSS</li>
    </ol>

    <!-- Unordered List -->
    <ul>
        <li>JavaScript</li>
        <li>React</li>
    </ul>

</body>

</html>
<!---------------------------------------------Finish>

<!-- 
Question:
15.What is the difference between HTML elements and HTML tags?

Answer:
HTML tags are keywords enclosed inside angle brackets.
Example: <p>, <h1>

HTML elements include the opening tag, content, and closing tag.
Example: <p>Hello</p>

A tag is part of an element, while an element is the complete structure.
-->
<!-------------------------------------------------------------------Finish>

<!-- 
Question:
16.What different types of input elements are available and their uses?

Answer:
HTML provides different input elements to collect user data in forms.

1. text
   - Used to enter normal text.

2. password
   - Used to enter hidden passwords.

3. email
   - Used to enter email addresses.

4. number
   - Used to enter numeric values.

5. radio
   - Used to select one option from multiple choices.

6. checkbox
   - Used to select multiple options.

7. date
   - Used to select a date.

8. file
   - Used to upload files.

9. submit
   - Used to submit the form.

10. reset
   - Used to reset form data.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Input Types</title>
</head>

<body>

    <!-- Text input -->
    <input type="text" placeholder="Enter Name">

    <br><br>

    <!-- Password input -->
    <input type="password" placeholder="Enter Password">

    <br><br>

    <!-- Email input -->
    <input type="email" placeholder="Enter Email">

    <br><br>

    <!-- Number input -->
    <input type="number" placeholder="Enter Age">

    <br><br>

    <!-- Radio button -->
    <input type="radio" name="gender"> Male

    <br><br>

    <!-- Checkbox -->
    <input type="checkbox"> HTML

    <br><br>

    <!-- Date input -->
    <input type="date">

    <br><br>

    <!-- File input -->
    <input type="file">

    <br><br>

    <!-- Submit button -->
    <input type="submit">

    <!-- Reset button -->
    <input type="reset">

</body>

</html>
<!-----------------------------------------------------Finish>

<!-- 
Question:
17.What is an HTML checked attribute?

Answer:
The checked attribute is used with radio buttons and checkboxes
to make them selected by default when the webpage loads.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Checked Attribute</title>
</head>

<body>

    <!-- Checkbox selected by default -->
    <input type="checkbox" checked> HTML

    <br><br>

    <!-- Radio button selected by default -->
    <input type="radio" name="gender" checked> Male

</body>

</html>
<!-----------------------------------------------------------Finish>

<!-- 
Question:
18.How to create a single-line text box for searching queries?

Answer:
A single-line text box for search queries is created using
the <input> element with type="search" or type="text".
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Search Box</title>
</head>

<body>

    <!-- Search input box -->
    <input type="search" placeholder="Search here">

</body>

</html>
<!---------------------------------------Finish>

<!-- 
Question:
19.What is the difference between HTML checkbox and radio input elements?

Answer:
Checkboxes are used to select multiple options,
while radio buttons are used to select only one option
from a group of choices.

Checkbox:
- Multiple selections allowed.

Radio Button:
- Only one selection allowed.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Checkbox and Radio Button</title>
</head>

<body>

    <!-- Checkbox example -->
    <h3>Select Skills</h3>

    <input type="checkbox"> HTML
    <input type="checkbox"> CSS

    <br><br>

    <!-- Radio button example -->
    <h3>Select Gender</h3>

    <input type="radio" name="gender"> Male
    <input type="radio" name="gender"> Female


</body>

</html>

<!-----------------------------------------Finish>

<!-- 
Question:
20.What is a checkbox and how do we use it?

Answer:
A checkbox is an input element used to select
one or multiple options from a list.

It is created using:
<input type="checkbox">

Checkboxes are commonly used in forms,
surveys, and selecting skills or interests.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Checkbox Example</title>
</head>

<body>

    <!-- Checkbox examples -->
    <h3>Select Skills</h3>

    <input type="checkbox"> HTML

    <br>

    <input type="checkbox"> CSS

    <br>

    <input type="checkbox"> JavaScript

</body>

</html>
<!-----------------------------------------Finish>

<!-- 
Question:
21.What are forms and how to create forms in HTML?

Answer:
Forms in HTML are used to collect user information,
such as name, email, password, and feedback.

Forms are created using the <form> tag.
Inside the form, input elements like text boxes,
radio buttons, checkboxes, and buttons are used.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Form</title>
</head>

<body>

    <!-- Form starts -->
    <form>

        <!-- Name input -->
        <label>Name:</label>
        <input type="text">

        <br><br>

        <!-- Email input -->
        <label>Email:</label>
        <input type="email">

        <br><br>

        <!-- Password input -->
        <label>Password:</label>
        <input type="password">

        <br><br>

        <!-- Submit button -->
        <input type="submit" value="Submit">

    </form>

</body>

</html>
<!-----------------------------------------------------Finish>

22.Question:
What is the difference between HTML and Python?

Answer:
HTML is a markup language used to create the structure of webpages,
while Python is a programming language used for logic, automation,
backend development, and data processing.

<!-------------------------------------------Finish>

Question:
23.What is the difference between HTML and JavaScript?

Answer:
HTML is a markup language used to create the structure of webpages,
while JavaScript is a programming language used to add interactivity
and dynamic behavior to webpages.

<!----------------------------------------------------Finish>

<!-- 
Question:
24.Can we write an HTML div element inside another HTML div element?

Answer:
Yes, we can write a <div> element inside another <div> element.
This is called nested div elements.

Nested divs are used to organize and structure webpage layouts.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nested Div Example</title>
</head>

<body>

    <!-- Parent div -->
    <div>

        <h1>Parent Div</h1>

        <!-- Child div inside parent div -->
        <div>

            <p>This is a child div element.</p>

        </div>

    </div>

</body>

</html>

<!------------------------------------------------------------Finish>

Question:
25.Can we use a <p> element inside an HTML <span> element?
No, we cannot use a <p> element inside a <span> element 
because <p> is a block-level element and <span> is an inline element.
<!---------------------------------------Finish>

<!-- 
Question:
26.Can multiple elements have the same id?

Answer:
No, multiple elements should not have the same id.

The id attribute must be unique for each element in an HTML document.
If multiple elements use the same id, it may cause issues in CSS and JavaScript.
-->
<!--------------------------------------------------Finish>

<!-- 
Question:
27.What are HTML attributes?

Answer:
HTML attributes provide additional information about HTML elements.

Attributes are written inside the opening tag.

Examples:
- id
- class
- href
- src
- alt
- style

Attributes help control the behavior, appearance,
and functionality of elements.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Attributes</title>
</head>

<body>

    <!-- href attribute -->
    <a href="https://www.google.com">Google</a>

    <br><br>

    <!-- src and alt attributes -->
    <img src="image.jpg" alt="Sample Image">

</body>

</html>

<!--------------------------------------Finish>
<!-- 
Question:
28.What are the uses of HTML?

Answer:
HTML is used to create and structure webpages.

Uses of HTML:
1. Creating webpage structure.
2. Adding text, images, links, and tables.
3. Creating forms for user input.
4. Embedding audio and video.
5. Building websites and web applications.
6. Organizing content using headings, lists, and sections.

HTML is the foundation of web development.
-->

<!----------------------------------------------------------Finish>

<!-- 
Question:
29.What value is assigned to the HTML href attribute?

Answer:
The href attribute is assigned a URL (Uniform Resource Locator).

It specifies the destination address of a link.

Example:
href="https://www.google.com"
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Href Attribute</title>
</head>

<body>

    <!-- href attribute with URL -->
    <a href="https://www.google.com">
        Open Google
    </a>

</body>

</html>

<!--------------------------------------------------Finish>

<!-- 
Question:
30.Name some of the attributes used in HTML.

Answer:
Some commonly used HTML attributes are:

1. id       -> Identifies a unique element.
2. class    -> Groups multiple elements.
3. href     -> Specifies the link address.
4. src      -> Specifies the image or file source.
5. alt      -> Provides alternative text for images.
6. style    -> Adds inline CSS styles.
7. title    -> Displays extra information as tooltip.
8. target   -> Specifies where to open the linked document.
9. value    -> Sets the value of an input element.
10. placeholder -> Displays hint text inside input fields.
-->

<!----------------------------------------------------------Finish>

<!-- 
Question:
31.What is meant by the HTML href attribute?

Answer:
The href attribute is used to specify the destination URL of a link.
It is mainly used with the <a> tag to navigate between webpages.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Responsive design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Page title -->
    <title>HTML href Attribute</title>

</head>

<body>

    <!-- Anchor tag with href attribute -->
    <a href="https://www.google.com">
        Visit Google
    </a>

</body>

</html>
<!--------------------------------------Finish>


<!-- 
Question:
32.Which HTML element is used to create a horizontal line?

Answer:
The <hr> element is used to create a horizontal line in HTML.
It is an empty tag and does not require a closing tag.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Horizontal Line</title>
</head>

<body>

    <h1>HTML</h1>

    <!-- Horizontal line -->
    <hr>

    <p>CSS</p>

</body>

</html>

<!--------------------------------------------------------------finish>

<!-- 
Question:
What is the difference between HTML <script> element and HTML <link> element?

Answer:
33.The <script> element is used to add JavaScript code or external JavaScript files,
while the <link> element is used to connect external resources like CSS files.

<script>:
- Used for JavaScript functionality.
- Adds interactivity to webpages.

<link>:
- Used for external stylesheets.
- Adds styling to webpages.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- link element for CSS -->
    <link rel="stylesheet" href="style.css">

    <title>Script and Link Element</title>

</head>

<body>

    <h1>Hello World</h1>

    <!-- script element for JavaScript -->
    <script src="script.js"></script>

</body>

</html>
<!---------------------------------------Finish>

<!-- 
Question:
34.What is the difference between HTML anchor element and link element?

Answer:
The <a> (anchor) element is used to create hyperlinks for navigation,
while the <link> element is used to connect external resources like CSS files.

<a> Element:
- Used inside the body section.
- Creates clickable links for users.

<link> Element:
- Used inside the head section.
- Connects external stylesheets or other resources.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- link element for external CSS -->
    <link rel="stylesheet" href="style.css">

    <title>Anchor and Link Element</title>

</head>

<body>

    <!-- anchor element -->
    <a href="https://www.google.com">
        Visit Google
    </a>

</body>

</html>

<!------------------Finish>
<!-- 
35.Question:
Does hyperlink only apply to text?

Answer:
No, hyperlinks are not applied only to text.

Hyperlinks can also be applied to:
- Images
- Buttons
- Icons
- Other HTML elements

The <a> tag is used to create hyperlinks.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hyperlink Example</title>
</head>

<body>

    <!-- Hyperlink applied to text -->
    <a href="https://www.google.com">
        Visit Google
    </a>

    <br><br>

    <!-- Hyperlink applied to image -->
    <a href="https://www.google.com">

        <img 
            src="https://via.placeholder.com/150"
            alt="Sample Image"
        >

    </a>

</body>

</html>

<!----------------------------------------Finish>
<!-- 
Question:
36.What is an HTML image element?

Answer:
The HTML image element is used to display images on a webpage.

It is created using the <img> tag.

The src attribute specifies the image path,
and the alt attribute provides alternative text for the image.

The <img> tag is an empty tag and does not require a closing tag.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Image Element</title>
</head>

<body>

    <!-- Image element -->
    <img 
        src="https://via.placeholder.com/150"
        alt="Sample Image"
    >

</body>

</html>

<!-------------------------------------Finish>

<!-- 
Question:
37.What are the attributes we can use with an HTML image element?

Answer:
Some commonly used attributes of the <img> element are:

1. src
   - Specifies the image path or URL.

2. alt
   - Provides alternative text for the image.

3. width
   - Sets the width of the image.

4. height
   - Sets the height of the image.

5. title
   - Displays extra information when hovering over the image.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Image Attributes</title>
</head>

<body>

    <!-- Image with attributes -->
    <img 
        src="https://via.placeholder.com/150"
        alt="Sample Image"
        width="200"
        height="150"
        title="Demo Image"
    >

</body>

</html>

<!-------------------------------------------Finish>

<!-- 
Question:
38.How to display images on the web page?

Answer:
Images are displayed on a webpage using the <img> element.

The src attribute specifies the image path,
and the alt attribute provides alternative text for the image.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Display Image</title>
</head>

<body>

    <!-- Displaying image on webpage -->
    <img 
        src="https://via.placeholder.com/150"
        alt="Sample Image"
    >

</body>

</html>

<!------------------------------------------Finish>

<!-- 
Question:
39.How many HTML <h1> elements can be used on a web page?

Answer:
We can use multiple <h1> elements on a webpage in HTML5.

However, it is recommended to use one main <h1> element
for better SEO and webpage structure.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>H1 Elements</title>
</head>

<body>

    <!-- Main heading -->
    <h1>Main Heading</h1>

    <!-- Another h1 element -->
    <h1>Second Heading</h1>

</body>

</html>

<!-------------------------------------------------Finish>

<!-- 
Question:
40.What is an HTML script element?

Answer:
The HTML <script> element is used to add JavaScript code
or connect external JavaScript files to a webpage.

It helps add interactivity and dynamic behavior to webpages.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Script Element</title>
</head>

<body>

    <h1>Hello World</h1>

    <!-- JavaScript inside script element -->
    <script>

        alert("Welcome to JavaScript");

    </script>

</body>

</html>
<!------------------------------------------------finish>

<!-- 
Question:
41.What are HTML tags?

Answer:
HTML tags are predefined keywords enclosed inside angle brackets.

They are used to create and structure webpages.

Examples:
<h1>, <p>, <a>, <img>, <div>

Most HTML tags have opening and closing tags.
-->

<!-----------------------------------Finish>

<!-- 
Question:
42.What is an HTML container element?

Answer:
An HTML container element is an element that contains
other HTML elements or content between opening and closing tags.

Container elements are used to organize and structure webpages.

Examples:
<div>, <span>, <p>

Container elements have both opening and closing tags.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Container Element</title>
</head>

<body>

    <!-- Container element -->
    <div>

        <h1>Hello</h1>

        <p>This content is inside the div container.</p>

    </div>

</body>

</html>

<!---------------------------------------------Finish>
<!-- 
Question:
43.What is an HTML heading element and paragraph element?

Answer:
HTML heading elements are used to define headings on a webpage.
They range from <h1> to <h6>.

The paragraph element is used to display text paragraphs
on a webpage using the <p> tag.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Heading and Paragraph</title>
</head>

<body>

    <!-- Heading element -->
    <h1>Main Heading</h1>

    <!-- Paragraph element -->
    <p>This is a paragraph element.</p>

</body>

</html>
<!--------------------------------------finish>

<!-- 
Question:
44.What is an HTML marquee tag?

Answer:
The <marquee> tag is used to create scrolling text or images
on a webpage.

Text can move from left to right, right to left,
top to bottom, or bottom to top.

Note:
The <marquee> tag is deprecated in HTML5
and is not recommended for modern web development.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marquee Tag</title>
</head>

<body>

    <!-- Scrolling text -->
    <marquee>
        Welcome to HTML
    </marquee>

</body>

</html>

<!---------------------------------------------Finish>

<!-- 
Question:
45.What are the different types of lists in HTML?

Answer:
There are three types of lists in HTML:

1. Ordered List (<ol>)
   - Displays items with numbers.

2. Unordered List (<ul>)
   - Displays items with bullet points.

3. Description List (<dl>)
   - Displays terms and descriptions.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lists</title>
</head>

<body>

    <!-- Ordered List -->
    <ol>
        <li>HTML</li>
        <li>CSS</li>
    </ol>

    <!-- Unordered List -->
    <ul>
        <li>JavaScript</li>
        <li>React</li>
    </ul>

    <!-- Description List -->
    <dl>

        <dt>HTML</dt>
        <dd>Used to create webpage structure.</dd>

    </dl>

</body>

</html>
<!----------------------------------------------Finish>

<!-- 
Question:
46.What is nested HTML?

Answer:
Nested HTML means placing one HTML element inside another HTML element.

It is used to organize and structure webpage content properly.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nested HTML</title>
</head>

<body>

    <!-- Parent element -->
    <div>

        <!-- Nested element inside div -->
        <p>
            This is a nested paragraph element.
        </p>

    </div>

</body>

</html>
<!------------------------------------------Finish>

<!-- 
Question:
47.What is the use of DOCTYPE in HTML?

Answer:
The <!DOCTYPE html> declaration is used to tell the browser
which version of HTML the document is using.

It helps the browser display the webpage correctly.
In HTML5, the DOCTYPE declaration is:
<!DOCTYPE html>
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DOCTYPE Example</title>
</head>

<body>

    <h1>Hello World</h1>

</body>

</html>
<!----------------------------------------------finish>
<!-- 
Question:
48.What is the difference between HTML tags and HTML elements?

Answer:
HTML tags are keywords enclosed inside angle brackets.
Examples: <p>, <h1>, <div>

HTML elements include the opening tag, content,
and closing tag.

Example:
<p>Hello</p>

Here:
- <p> is the tag
- <p>Hello</p> is the element

A tag is part of an element,
while an element is the complete structure.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tags and Elements</title>
</head>

<body>

    <!-- HTML element -->
    <p>Hello World</p>

</body>

</html>
<!---------------------------------Finish>
<!-- 
Question:
49.What is the structure of an HTML document?

Answer:
An HTML document structure contains:
1. <!DOCTYPE html> declaration
2. <html> element
3. <head> section
4. <body> section

The <head> contains information about the webpage,
and the <body> contains visible webpage content.
-->

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Character encoding -->
    <meta charset="UTF-8">

    <!-- Page title -->
    <title>HTML Structure</title>

</head>

<body>

    <!-- Visible webpage content -->
    <h1>Welcome to HTML</h1>

    <p>This is the structure of an HTML document.</p>

</body>

</html>
<!--------------------------------------------Finish>

<!-- 
Question:
50. What is the difference between HTML div and span element?

Answer:
The <div> element is a block-level element,
while the <span> element is an inline element.

<div>:
- Starts on a new line.
- Takes full width available.
- Used for webpage layout and grouping sections.

<span>:
- Does not start on a new line.
- Takes only required width.
- Used for styling small parts of text.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Div and Span</title>
</head>

<body>

    <!-- div element -->
    <div>
        This is a div element.
    </div>

    <!-- span element -->
    <span>
        This is a span element.
    </span>

</body>

</html>
<!-------------------------------------------Finish>

<!-- 
Question:
What is the use of HTML anchor element?

Answer:
51.The HTML anchor element <a> is used to create hyperlinks.

It helps users navigate from one webpage
to another webpage, website, or section of a webpage.

The href attribute is used to specify the link destination.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anchor Element</title>
</head>

<body>

    <!-- Anchor element -->
    <a href="https://www.google.com">
        Visit Google
    </a>

</body>

</html>
<!--------------------------------------------finish>

<!-- 
Question:
52.What are the differences between HTML id attribute and class attribute?

Answer:
The id attribute is used to identify a unique element,
while the class attribute is used to group multiple elements.

id:
- Must be unique.
- Used for a single element.
- Accessed using # in CSS.

class:
- Can be used for multiple elements.
- Used for grouping elements.
- Accessed using . in CSS.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ID and Class</title>

    <style>

        /* Styling using id */
        #heading {
            color: blue;
        }

        /* Styling using class */
        .text {
            color: green;
        }

    </style>

</head>

<body>

    <!-- id example -->
    <h1 id="heading">Main Heading</h1>

    <!-- class example -->
    <p class="text">Paragraph One</p>

    <p class="text">Paragraph Two</p>

</body>

</html>

<!-------------------------------------------------Finish>

<!-- 
53.Question:
What is the extension of an HTML file?

Answer:
The extension of an HTML file is:
.html

Example:
index.html

Sometimes .htm is also used.
-->

<!---------------------------------------------Finish>

45.What is a viewport?

Viewport is the visible area of a webpage.
It varies depending on the device type.

<!DOCTYPE html>
<html lang="en">

<head>

    <!-- Viewport meta tag -->
    <meta 
        name="viewport" 
        content="width=device-width, initial-scale=1.0"
    >

    <title>Viewport Example</title>

</head>

<body>

    <h1>Responsive Webpage</h1>

</body>

</html>
<!--------------------------------------------Finish>

<!-- 
Question:
46.Why do we use the id attribute in HTML?

Answer:
The id attribute is used to uniquely identify an HTML element.

It is mainly used for:
1. Applying CSS styles.
2. Accessing elements in JavaScript.
3. Creating internal webpage links.

Each id value must be unique in an HTML document.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ID Attribute</title>

    <style>

        /* Styling using id */
        #heading {
            color: blue;
        }

    </style>

</head>

<body>

    <!-- Element with id -->
    <h1 id="heading">
        Welcome
    </h1>

</body>

</html>

<!-----------------------------------------------------Finish>

<!-- 
Question:
56.What is an HTML class attribute?

Answer:
The class attribute is used to group multiple HTML elements.

It is mainly used for:
1. Applying the same CSS styles to multiple elements.
2. Accessing multiple elements in JavaScript.

Multiple elements can have the same class name.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Class Attribute</title>

    <style>

        /* Styling using class */
        .text {
            color: green;
        }

    </style>

</head>

<body>

    <!-- Elements with same class -->
    <p class="text">Paragraph One</p>

    <p class="text">Paragraph Two</p>

</body>

</html>

<!-------------------------------------Finish>

<!-- 
Question:
57.What is the difference between HTML ordered list and unordered list?

Answer:
An ordered list displays items with numbers or letters,
while an unordered list displays items with bullet points.

Ordered List:
- Created using <ol>
- Displays items in a specific order.

Unordered List:
- Created using <ul>
- Displays items without specific order.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ordered and Unordered List</title>
</head>

<body>

    <!-- Ordered List -->
    <ol>
        <li>HTML</li>
        <li>CSS</li>
    </ol>

    <!-- Unordered List -->
    <ul>
        <li>JavaScript</li>
        <li>React</li>
    </ul>

</body>

</html>

<!--------------------------------------------Finish>

<!-- 
Question:
58.What are the different levels of HTML heading elements?

Answer:
HTML provides six levels of heading elements:

<h1> to <h6>

<h1> is the largest and most important heading,
while <h6> is the smallest heading.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Heading Levels</title>
</head>

<body>

    <!-- Different heading levels -->
    <h1>Heading 1</h1>
    <h2>Heading 2</h2>
    <h3>Heading 3</h3>
    <h4>Heading 4</h4>
    <h5>Heading 5</h5>
    <h6>Heading 6</h6>

</body>

</html>
<!----------------------------------------------Finish>

<!-- 
Question:
59.What are HTML elements?

Answer:
HTML elements are the building blocks of a webpage.

An HTML element usually contains:
1. Opening tag
2. Content
3. Closing tag

Example:
<p>Hello</p>

HTML elements are used to create headings,
paragraphs, links, images, tables, forms, and more.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Elements</title>
</head>

<body>

    <!-- HTML elements -->
    <h1>Welcome</h1>

    <p>This is a paragraph.</p>

</body>

</html>

<!--------------------------------------------Finish>

<!-- 
Question:
What is HTML?

Answer:
HTML stands for HyperText Markup Language.

It is the standard markup language used
to create and structure webpages.

HTML is used to create:
- Headings
- Paragraphs
- Links
- Images
- Tables
- Forms

HTML is the foundation of web development.
-->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Example</title>
</head>

<body>

    <h1>Welcome to HTML</h1>

    <p>This is a simple HTML webpage.</p>

</body>

</html>

<!------------------------------------Finish>