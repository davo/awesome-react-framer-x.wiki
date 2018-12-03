## Framer X is not loading components from the store.

- **Potential issues**:
	- Your internet connectivity could be preventing ``yarn`` to reach Framer private repositories. This might be occurring for multiple reasons (Corporate connectivity policies, firewalls, proxies, etc)
- **Troubleshoot**:
	- Checkout the yarn-error.log file. Look for the following line:

		``Error: self signed certificate in certificate chain``

- **Solution**:
	- Open a new terminal window on your Mac.
	- Set ``yarn`` strict-ssl to false by running:
		``yarn config set strict-ssl false --global``

	- **If** you want to enable the SSL configuration on ``yarn``, simply run:

		``yarn config set strict-ssl true --global``

### Debugging a Framer X project with the [React Developer Tools Extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en).

- **Installing React Developers Tools on Chrome**:

	- 1. Go to [https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en](React Developers Tools) Chrome Extension page and install. This will add React debugging tools to the [https://developers.google.com/web/tools/chrome-devtools/](Chrome Dev Tools).

![React Developer Tools for Chrome](https://lh3.googleusercontent.com/GjX6Q3_FVJfc0DqE2wiPKkgOfth6otzV-D7GV-wB6sH5_t1oodMaHOBLsYOLeydb85bKWu6X=w480-h300)

	- 2. Generate and load the Live Preview URL on Framer X.


	- 3. Alternatively you can load the URL from the Framer X Preview Window by using [http://0.0.0.0:4567/_app/resources/Vekter/preview.html](http://0.0.0.0:4567/_app/resources/Vekter/preview.html)
