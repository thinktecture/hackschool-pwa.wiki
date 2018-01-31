While we did use the simple Angular CLI starter app in the previous lab, let's now switch over to our **TODO demo application** for the remainder of the labs.

In a Progressive Web App, the JSON-based [Web App Manifest](https://w3c.github.io/manifest/) is used to define meta information such as the app’s title, logo or splash screen. In this lab, we’d like to create a manifest for our demo application.

# 1. Switch Branch

Please run the following commands on your command line, e.g. in the root `ngeurope-2018-pwa` root folder:

```
$ git reset --hard
$ git clean -df
$ git checkout workshop/lab2
```

# 2. Creating the Manifest File

The application manifest is typically called `manifest.json`. Create this file inside the `client/src` folder.

You can find more information on the content [here](https://developers.google.com/web/fundamentals/web-app-manifest/). Please define:
- [ ] a `short_name`
- [ ] a `name`
- [ ] a 144x144, 512x512 and 1024x1024 PNG icon (icons can be found in the `assets` subdirectory)
- [ ] a `theme_color` (suggested color `#ff584f`)
- [ ] a `background_color` (suggested color `#ffffff`)
- [ ] a `start_url` (resolving to the application)
- [ ] application should run in `standalone` display mode

# 3. Include in Build

The `manifest.json` file has to be distributed with the application itself. In order to do so, please extend the configuration found in `.angular-cli.json` by specifying the manifest file in the `assets` array of the first app.

# 4. Link Manifest

In order to have the browser load the `manifest.json` file, it has to be referenced in your `index.html`. To do so, add the following line to the `head` element of your index file.

```html
<link rel="manifest" href="manifest.json">
```

# 5. Test Your Web App Manifest

Now you’re ready to go! Let’s test your new Web App Manifest. You can either use a compatible device or test the metadata in Chrome’s developer tools.
Start the application by running `npm run start-prod`.

## Device
Remember: you can test the application on your device by using `ngrok` tunnels.
- [ ] Add the application to the home screen
- [ ] Open the application from the home screen — can you spot a difference now?

## Desktop
- [ ] Press `F12` (Windows/Linux) or `⌥⌘I` (macOS).
- [ ] Click the _Application_ tab
- [ ] Click _Manifest_