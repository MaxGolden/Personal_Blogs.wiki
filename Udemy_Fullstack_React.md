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
#### `WARNING`
```
Fixing redirect URI wildcard issue
Section 3, Lecture 20
Google has made a number of changes to the OAuth credential's restrictions, and no longer allows wildcards in the redirect URI field. If you follow along with the upcoming video lecture you will get this error:
Invalid Redirect: cannot contain a wildcard (*)

Solution:

Since the main goal of using http://localhost:5000/* was to show the redirect error a few lectures later,  we can do one of two things here:

1. Leave the authorized URI Redirect blank, since we will be fixing this later.

2. Enter http://localhost:5000/auth/google/callback now, since that is what it will be changed to in a later lecture.
```

### [3]githu





