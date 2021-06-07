<img src="https://github.com/FractionMari/micro/blob/version2/wiki/assets/micro1diagram.png" width="70%"></img> 

### More
* <a href="top_navigator">Top navigator</a>
* Help button
* Effect 1
* Effect 2
* Effect 3
* Synth on/off
* Inverse button
* Scale


<a id="top_navigator">

## Top Navigator

The menu is a top navigator to easily be able to switch between the apps. The active tab classed as "active" and will appear in a different colour. 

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