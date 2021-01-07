# Browser Usage
Download the [latest package](https://github.com/thednp/spicr/archive/master.zip). unpack and inspect the contents. You need to copy the `spicr.js` and `spicr.css` or their minified variations to your app `assets` folders as follows.
Link the required CSS in your document `<head>` tag
```html
<link href="../assets/css/spicr.css" rel="stylesheet">
```

Link the required JS in your document  `<body>` tag, though it should work in the `<head>` as well
```html
<script src="../assets/js/spicr.js"></script>
```

Initiate the function for your elements at the end of your `<body>` tag
```javascript
<script>
var myMenu = new Spicr('selector');
</script>
```

A minimalistic markup example:

```markup
<div id="mySpicr" class="spicr spicr-slider">
  <!-- pages navigation -->
  <ol class="spicr-pages">
    <li data-slide-to="0" class="active"></li>
    <li data-slide-to="1"></li>
  </ol>
  <div class="spicr-inner">
    <div class="item active">
        <!-- item content, we talk about this in a sec -->
    </div>
    <div class="item">
      <div class="item-bg spicr-layer" data-duration="700" data-move="z:150" data-easing="cubicOut" style="background-image: url(../images/your-image.jpg);"></div>
      <div class="container">
        <!-- use any wrapper for your spicr-layer -->
        <div class="d-flex perspective">
          <div class="spicr-layer" data-move="z:250" data-delay="200" data-duration="800" data-rotate="z:15deg" data-easing="easingBackOut">
              <!-- valid HTML goes here -->                                  
          </div>
      </div>
      </div>
    </div>
  </div>  
</div>
```

Alternatively you can use a carousel-like markup:

```markup
<div id="mySpicr" class="spicr spicr-carousel" data-duration="700" data-move="x:150" data-easing="easingExponentialOut" data-interval="5000">
  <!-- pages navigation -->
  <ol class="spicr-pages">
    <li data-slide-to="0" class="active"></li>
    <li data-slide-to="1"></li>
  </ol>
  <div class="spicr-inner">
    <div class="item active">
        <!-- item content, we talk about this in a sec -->
    </div>
    <div class="item">
      <div class="container">
        <!-- use any wrapper -->
        <div class="perspective d-flex justify-content-center">
          <div class="spicr-layer">
              <!-- valid HTML goes here -->                                  
          </div>
      </div>
      </div>
    </div>
  </div>  
</div>
```

Other initialization and markup options apply, explained in [the demo](http://thednp.github.io/spicr/).