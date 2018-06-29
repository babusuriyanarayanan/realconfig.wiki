'use strict';

const express = require('express');
const router = express.Router();

const simpleOauthModule = require('simple-oauth2');

const app = express();
const oauth2 = simpleOauthModule.create({
  client: {
    id: 'mce-gems-secured',
    secret: 'passw0rd',
  },
  auth: {
    tokenHost: 'http://internal-g2-dev-ge-ecselast-xeqdpam50346-1397164183.ap-southeast-1.elb.amazonaws.com',
    tokenPath: '/oauth/token',
    authorizePath: '/oauth/authorize',
  },
});

// Authorization uri definition
const authorizationUri = oauth2.authorizationCode.authorizeURL({
  redirect_uri: 'http://localhost:3000/callback',
  scope: 'write'
});

// Initial page redirecting to OAUTH URL
app.get('/auth', (req, res) => {
  console.log(authorizationUri);
  res.redirect(authorizationUri);
});

// Callback service parsing the authorization token and asking for the access token
app.get('/callback', (req, res) => {
  const code = req.query.code;
  console.log("code is :" + code );
  const options = {
    code,
  };

  oauth2.authorizationCode.getToken(options, (error, result) => {
    if (error) {
      console.error('Access Token Error', error.message);
      return res.json('Authentication failed');
    }

    console.log('The resulting token: ', result);
    const token = oauth2.accessToken.create(result);

    return res
      .status(200)
      .json(token);
  });
});

app.get('/success', (req, res) => {
    console.log("oauth success");
  res.send('');
});

// app.get('/', (req, res) => {
//   res.send('Hello<br><a href="/auth">Log in with Github</a>');
// });

// app.listen(3000, () => {
//   console.log('Express server started on port 3000'); // eslint-disable-line
// });

/* GET api listing. */
router.get('/', (req, res) => {
  res.send('oauth placeholder');
});

module.exports = router;