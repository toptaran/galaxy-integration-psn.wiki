1. Make sure you have the latest version of [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/), [Google Chrome](https://www.google.com/chrome/) or the new Chromium-based [Microsoft Edge](https://www.microsoft.com/en-us/edge) browser installed before continuing.

   > It has been reported that Google Chrome version 74 experiences this issue where Sony's authorisation fails due to a CORS bug. This is why it is STRONGLY recommended to update your browsers to the latest version.

2. Open up a new browser window
   
   ![new](https://github.com/toptaran/galaxy-integration-psn/raw/master/howto/img/new_browser.png)

3. Navigate to [https://store.playstation.com](https://store.playstation.com)

   ![store_sign](https://github.com/toptaran/galaxy-integration-psn/blob/master/howto/img/store-signin.png)

4. Sign in to the PlayStation Store

   ![store_sso](https://github.com/toptaran/galaxy-integration-psn/blob/master/howto/img/store-signin2.png)

   ![store_auth](https://github.com/toptaran/galaxy-integration-psn/blob/master/howto/img/store-signin3.png)

5. Open a new tab and navigate to [https://ca.account.sony.com/api/v1/ssocookie](https://ca.account.sony.com/api/v1/ssocookie)

   You should see the following:

   ![npsso](https://github.com/toptaran/galaxy-integration-psn/blob/master/howto/img/npsso.png)

   If you see this error instead:

   ![error](https://github.com/toptaran/galaxy-integration-psn/blob/master/howto/img/error.png)
   ```JSON
   {"error":"invalid_grant","error_description":"Invalid login","error_code":20,"docs":"https://auth.api.sonyentertainmentnetwork.com/docs/","parameters":[]}
   ```

   - Switch back to the Playstation Store tab (which you should still have open). 
   - Sign out.
   - Sign back in. 
   - Switch back to the [https://ca.account.sony.com/api/v1/ssocookie](https://ca.account.sony.com/api/v1/ssocookie) tab and refresh the page (`CTRL+R` or `CTRL+F5`)

6. Copy the 64-character _NPSSO_ token without the quotes.
