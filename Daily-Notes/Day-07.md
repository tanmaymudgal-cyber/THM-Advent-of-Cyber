# Day 07 — Web Fundamentals

### Objectives:
- Learn the building blocks of a web page: HTML, CSS, and JS
- Explore how the World Wide Web works behind the scenes
- Investigate the URL


---
### What I learned

- *The 3 pillars of every website*:
  1. **HTML:**
    - Hyper Text Markup Language
    - Defines the structure of web pages like buttons, images
    - Wraps content in tags like < h1 >, < p >, < img >
    - < head > -> for styles and JavaScript
    - < body > -> actual content on the page
    
  2. **CSS:**
     - Cascading Style Sheets
     - Defines the style of HTML elements:
       - colours
       - fonts
       - sizes
       - alignment
       - backgrounds
     - Syntax different from HTML -> instead of tags, there are rules:
       - h1 { color: red; } -> makes all headings red
      
     - CSS rules can be added to the <style> tag
  
  3. **JavaScript:**
     - Core of the modern websites -> animations, pop-ups, sounds, notifications, interactivity
       
#### How the website works:
1. When a link is clicked, the browser locates the website on the web:
  - DNS -> Translates human-readable domains into IP addresses
2. Once IP address of the site is located by the browser, it connects to it.
  - Both the browser and sites follow HTTP (Hyper Text Transfer Protocol)
    - Browser starts with a request -> eg. give me the /login page
    - The website finds the page on its server and creates a response
      
**Flow:**
1. The URL is opened, such as https://example.com/login
2. Browser resolves example.com to 10.10.87.42 IP
3. Browser connects to the resolved IP address
4. Browser gets the page from the URL: /login
5. Browser requests the page via the HTTP protocol
6. The website responds with the web page content


- *HTTPS works the same, just the traffic is encrypted.*

***Request Methods:***
1. **GET:** Used when a page is opened in the browser.
2. **POST:** Used to send a form, add a comment, login
3. **DELETE:** Used when you want to delete a comment, user, etc.

- Requested page + HTTP Method, the browser sends headers (specific lines that clarify the request) [Eg. User-Agent header describes the client browser and OS]
- Response: server sends data, its own headers & status codes
  - Eg: 200 -> OK, 404 -> Not found
  - Status codes are important to monitor for unusual activity and cyber attacks. 
-----
### Things to revisit
- Functions of HTML, CSS, JavaScript
- Request Methods
