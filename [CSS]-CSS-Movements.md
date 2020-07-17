## Two ways to implement
1. Transition property
2. Animation property + Keyframes

## Transition
- Syntax
```CSS
.element{
  transition: [property] [duration] [ease] [delay];
}
```

### Animatable Properties
- font-size
- background-color
- width
- left (position)

### Performant Properties
- position
- scale
- rotation
- opacity

### Triggering Transitions
1. Hover pseudo class

```CSS
.trigger{
/* trigger element to prevent jittering */
}

.element{
/* 'transition' property is defined with no 'transform' property define at first */
  transition: transform 300ms ease-in-out
  pointer-events: none
}

.trigger:hover .element{
/* Put the destination of the style on the hover 
   Now, 'transform' property is defined and 'transition' property will use it for transition */
  transform: translate(200px, 150px) rotate(20deg)
}
```

2. Class change (using JQuery)
```CSS
/* CSS file */

.trigger{
/* trigger element to prevent jittering */
}

.element{
/* 'transition' property is defined with no 'transform' property define at first */
  transition: transform 300ms ease-in-out
  pointer-events: none
}

.trigger.clicked .element{
/* Put the destination of the style on the hover 
   Now, 'transform' property is defined and 'transition' property will use it for transition */
  transform: translate(200px, 150px) rotate(20deg)
}
```

```Javascript
// Javascript file

// This will create class 'clicked' for class 'trigger' on click.
$('.trigger').on('click', function(){
  $(this).toggleClass('clicked');
});
```


## Animation & Keyframes
### Keyframes
- Syntax
```CSS
/* Keyframes do not have any selectors on them. They are independent */

@keyframes [name] {
  from {
    [styles];
  }
  to {
    [styles];
  }
}

@keyframes myframes {
  from {
    height: 200px;
    background: orange;
  }
  to {
    height: 400px;
    background: pink;
  }
}
```

### Animation Property
- Syntax
```CSS
.element{
  animation: [name] [duration] [timing-function] [delay] [iteration-count] [direction] [fill-mode] [play-state];
}

.element{
  animation: myframes 2s ease-in-out 0s infinite normal forwards paused;
}
```

### Using animation and keyframes
```CSS
.element{
  animation: myframes 2s ease-in-out 0s infinite
}

@keyframes myframes{
  from{
    height:200px
  }
  to{
    height:600px
    background: orange
  }
}

@keyframes percentage{
  0% {
    height:200px
  }  
  30% {
    width: 400px
  }
  100% {
    height:600px
    background: orange
  }
}
```

### Resources
- [Video 1](https://youtu.be/8kK-cA99SA0)
- [Video 2](https://youtu.be/f1WMjDx4snI)