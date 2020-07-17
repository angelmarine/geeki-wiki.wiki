## Selectors
1. Element selector
```CSS
h1 {
  font-family: Georgia, serif;
}
```

2. Class selector
```CSS
.header {
  color: #ffffff; 
}
```

3. ID selector
```CSS
#learn-code {
  color: #2e69a3;  
}
```


## Boundaries and Spaces
### Box Model
1. content

2. padding: space between content and border

3. border: outline of an HTML page element

4. margin: space between HTML page element and next nearest element

### Display
1. block: each element appear on its own line

2. inline: elements appear on the same line as their neighboring elements

3. float: fill(float on) the empty spaces

4. flex: align multiple page elements horizontally or vertically

5. position: could be relative or absolute

### Bootstrap
- CSS framework with prewritten CSS rules
- Bootstrap grid system:
  - 12 equal-sized columns

### Bootstrap classes
1) row
    - arranges HTML elements in rows

2) container
    - container to divide the webpage into different sections
```HTML
<header class="container">
  <div class="row">
   <h1 class="col-sm-4">Heading</h1>
   <nav class="col-sm-8 text-right">
    <p>nav item 1</p>
    <p>nav item 2</p>
    <p>nav item 3</p>
   </nav> 
 </div>
</header>
```

3) jumbotron
    - used to create large showcase sections featuring important contents
```HTML
<section class="jumbotron">
  <div class="container">
  ... 
  </div>
</section>
```

3) col-sm-x
    - used to span specified number of columns on the Bootstrap grid
```HTML
<footer class="container">
  <div class="row">
    <p class="col-sm-4">...</p>
    <ul class="col-sm-8">
    ...
    </ul>
  </div>
</footer>
```

### Resources
- Codeacademy