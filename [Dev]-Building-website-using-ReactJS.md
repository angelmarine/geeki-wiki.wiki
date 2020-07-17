## Requirements
1. react-create-app: create files/settings for a basic React App
2. react-bootstrap: allow Bootstrap classes to be used as React Components
3. react-router-dom

## Steps
### 1. Load CSS styles for react-bootstrap in 'index.html'

```HTML
<!-- In index.html file-->

<!-- Latest compiled and minified CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">

<!-- Optional theme -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css" integrity="sha384-rHyoN1iRsVXV4nD0JutlnGaslCJuC7uwjduW9SVrLvRYooPp2bWYgmgJQIXwl/Sp" crossorigin="anonymous">
```


### 2. Create Webpages ('React Components')
- Create React Components, each React Component corresponds to a webpage.

```Javascript
// In About.js file

import React, { Component } from 'react'
import './About.css';

export default class About extends Component {
  render() {
    return (
      <div>
       //Contents
      </div>
    )
  }
}
```


### 3. Design webpages ('react-bootstrap')
- In each React Component, use components from 'react-bootstrap' package to design the webpage.
- Similar to using normal Bootstrap.

```Javascript
// In About.js file

import React, { Component } from 'react'
import { Grid, Col, Image } from 'react-bootstrap';
import './About.css';

export default class About extends Component {
  render() {
    return (
      <div>
        <Image src="assets/dog-people.jpg" className="header-image" />
        <Grid>
          <Col xs={12} sm={8} smOffset={2}>
            <Image src="assets/person-1.jpg" className="about-profile-pic" rounded />
            <h3>Frank The Tank</h3>
            <p>Paragraph 1.</p>
            <p>Paragraph 2.</p>
          </Col>
        </Grid>
      </div>
    )
  }
}
```


### 4. Create routers ('react-router-dom')
- 'App.js' is the starting point for rendering (used in 'index.js')
- In 'App.js', used Router components from 'react-router-dom' to appoint routes for each React component/webpage.

```Javascript
// In App.js file

import React, { Component } from 'react';
import { BrowserRouter as Router, Route } from 'react-router-dom';
//more imports...

class App extends Component {
  render() {
    return (
      <Router>
        <div>
          <Navbar />
          <Route exact path="/" component={Home} />
          <Route path="/about" component={About} />
          <Route path="/news" component={News} />
        </div>
      </Router>
    );
  }
}

export default App;
```

### Resource
- [Video](https://www.youtube.com/watch?v=jgVkR5EKI68&index=15&list=LLw12p-NEiLpNXzG2yiibZDg&t=1745s)
- [Code](https://github.com/MyNameIsURL/react-bootstrap-website)