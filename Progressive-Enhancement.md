## Progressive Enhancement Research
_Mike Hovenier | Tech-4_

## Progressive Enhancement
Progressive Enhancement is if something goes wrong, there is a solution that will work, see it as a plan-B. A good example is a elevator, a elevator is basically useless if its not working, but you can always take the stairs. So if you are for example on a website in your browser, but the JavaScript stopped working. The Progressive Enhancement method will try to keep the website working. The goal is to make it accesiable to everyone. This is important cause everyone uses different browsers and applications with different connections. Sometimes people don't have a good connection to the internet, some people are using your website on a really small and old device. If you apply the Progressive Enhancement method correctly, almost everyone should be able to use your website without problems. A good example of Progressive Enhancement are Web fonts. If the font isn't loading, you can have back-up fonts that will also work to support your styling.  You start from the start, so from the bottom to the top and not the opposite. 

All with all, Progressive Enhancements is a web method to make information still accesibale to everyone no matter what the condition of your browser or connection is. 

## Chapter 13
If there were no web-browsers there would be no JavaScript. A computer uses internet to connect with a other computer. Through this network they can send bits to eachother, with other words, chunks of information. 

HTTP (Hypertext Transfer Protocol). This is a protocol between the client and the server. So you want something and you get something back, whats why they call it a server. 
TCP (Transmission Control Protocol) or IP for short.
SMTP (Simple Mail Transfer Protocol). Being used to send emails.  
WWW (World Wide Web). This allows us to visit websites in your browser, so not the Internet as a whole. 
URL (Uniform Resource Locator). The URL is the link, every part of this link has a meaning. 
HTML (Hypertext Markup Languague)

```
  http://eloquentjavascript.net/13_browser.html
 |      |                      |               |
 protocol       server               path
 ```

Protocol is the connection, Server who is gonna serve it, Path is where on the sever. 
Machines are also connected to a IP adress, that's the adress to talk to a specific machine. Every website has one but gets protected by a domain name. 

The tag below in the HTML represents its a HTML. 
```
<!doctype html>
```

HTML, CSS and JS all have there own structure and type of coding. All works and connects differently.

## Code 

The following code has been added:
```
let tagname = node.querySelectorAll(tagName);
return tagName;
```
In the exercise you want to count every element-tag. The easiest way to that is to use the querySelector to select all element-tags that exist on the page. The return will return this answer to the function. 

```
<h1>Heading with a <span>span</span> element.</h1>
<p>A paragraph with <span>one</span>, <span>two</span>
  spans.</p>

<script>
  function byTagName(node, tagName) {
    let item = document.getElementsByTagName('body');
    return tagName;
  }

  console.log(byTagName(document.body, "h1").length);
  // → 1
  console.log(byTagName(document.body, "span").length);
  // → 3
  let para = document.querySelector("p");
  console.log(byTagName(para, "span").length);
  // → 2
</script>
```

## Chapter 14

## Sources

Haverbeke, M. (n.d.-b). JavaScript and the Browser :: Eloquent JavaScript. Retrieved May 11, 2020, from https://eloquentjavascript.net/13_browser.html

Haverbeke, M. (n.d.-c). The Document Object Model :: Eloquent JavaScript. Retrieved May 11, 2020, from https://eloquentjavascript.net/14_dom.html

Haverbeke, M. (n.d.). Eloquent JavaScript. Retrieved May 11, 2020, from https://eloquentjavascript.net/

video2brain. (n.d.). Progressive Enhancement. Retrieved May 11, 2020, from https://www.youtube.com/watch?v=U38dyJhpUnA

