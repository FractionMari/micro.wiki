<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/micro1diagram.png" width="70%"></img> 

### More
* <a href="#top_navigator">Top navigator</a>
* <a href="#help_button">Help button</a> 
* Effect 1
* Effect 2
* Effect 3
* Synth on/off
* Inverse button
* Scale


<a id="top_navigator">

## Top Navigator

The top navigator menu to easily be able to switch between the apps. The active tab is classed as "active" and will appear in a different colour. 

``` html
 <div class="topnav">
    <a class="active" href="./index.html">App 1</a>
    <a href="./prototype2.html"> App 2</a>
    <a href="./prototype3.html">App 3</a>
    <a href="./feedback.html">Feedback?</a>
  </div>

```

CSS:
``` css
.topnav {
overflow: hidden;
background-color: #333;
}

.topnav a {
float: center;
color: #f2f2f2;
text-align: center;
padding: 10px 3px;
text-decoration: none;
font-size: 10px;
}

.topnav a:hover {
background-color: #ddd;
color: black;
}

.topnav a.active {
background-color: rgb(197, 95, 184);
color: white;
}

```
</a>


<a id="help_button">

## Help button

The help button includes the information that the user needs to understand how to use the app. The button is formed as a collapsible, that opens and closes when it is pressed. The code for the collapsible was borrowed from [w3scools.com.](https://www.w3schools.com/howto/howto_js_collapsible.asp)

``` html
<button type="button" class="collapsible" id="helpButton">?</button>

    <div class="content">
      <p>How to use this app:
          <div class="dots">
    
        <li> This app must be used on a phone/tablet</li>
        <li> Tap the SYNTH button to start </li>
        <li> Inverted mapping makes the volume decrease when you move your phone </li>
        <li> Control pitch by moving your phone on the X axis </li> 
        <li> Activate effects from the right menu, and control them by tilting the phone</li>
      </div>
      </p>
    </div> 
```

This snippet of javascript code is included to make the collapsible work:

```html
      <script>
          var coll = document.getElementsByClassName("collapsible");
          var i;
          
          for (i = 0; i < coll.length; i++) {
            coll[i].addEventListener("click", function() {
              this.classList.toggle("active");
              var content = this.nextElementSibling;
              if (content.style.display === "block") {
                content.style.display = "none";
              } else {
                content.style.display = "block";
              }
            });
          }
          </script>
```
</a>
