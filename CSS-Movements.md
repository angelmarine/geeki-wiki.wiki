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
1. hover pseudo class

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

2. class change (using JQuery)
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