## Approaches
1. Using inline Javascript in HTML
2. Using <scripts> tag + 'onclick' property in HTML
3. Using <scripts> tag + using 'document.querySelector(selector)' in Javascript

### 1. Using inline Javascript in HTML

```HTML
<head>
    <!--Some declaration-->
</head>
<body>
    <!--Some contents-->
    <button id="btn" onclick="alert('This is a website!')"> This is a button </button>
</body>
```


### 2.Using \<scripts\> tag + 'onclick' property in HTML
- Use 'onclick' property in HTML element to call Javascript function

```HTML
<!-- In index.html file-->

<head>
    <!--Some declaration-->
    <script src="scripts/click.js"></script>
</head>
<body>
    <!--Some contents-->
    <button id="btn" onclick="buttonClick()"> This is a button </button>
</body>
```

```Javascript
// In click.js file

const buttonClick = () => {
    alert('This is an event!')
};
```


### 3. Using \<scripts\> tag + using 'document.querySelector(selector)' in Javascript
- Use document.querySelector to select element in HTML
- Define 'element.onclick' function in Javascript

```HTML
<!-- In index.html file-->

<head>
    <!--Some declaration-->
    <script src="scripts/click.js"></script>
</head>
<body>
    <!--Some contents-->
    <button id="btn"> This is a button </button>
</body>
```

```Javascript
// In click.js file

const button = document.querySelector('#btn');
button.onclick = () => {
    alert('This is an event!')
};
```