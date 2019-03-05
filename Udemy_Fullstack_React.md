## Google OAuth

### [1] passport.JS install

#### `install --save passport passport-google-oauth20`

### [2] setup passport-1

```javascript
const express = require("express");
const passport = require("passport");
const GoogleStrategy = require("passport-google-oauth20").Strategy;

const app = express();

passport.use(new GoogleStrategy());
```

### [3]githu





