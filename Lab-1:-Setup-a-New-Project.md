In this first lab, we’ll cover how to migrate an existing (non-Service Worker) Angular CLI project to a Service Worker-enabled project.

# 1. Switch Branch

Please run the following commands on your command line, e.g. in the root `hackschool-pwa` root folder:

```
$ git reset --hard
$ git clean -df
$ git checkout workshop/lab1
```

In this branch, we removed the entire implementation of the demo project. All that’s left is a blank Angular CLI project, just as you would see it after an `ng new`. 
Take some minutes to get familiar with the client application project.

# 2. Regular Build Output

Progressive Web Apps build on a concept called Service Worker. It’s important to note that Service Worker generation via the Angular CLI will only take place during production builds of your project. Before we’ll introduce Service Workers, let’s have a look at the regular build output of an Angular CLI project and run:

```
$ cd client
$ ng build
```

Which files are created in the `dist` folder? Remember what you see :wink:

# 3. Configure Angular Service Worker

Now, we want to configure our project to use the Angular Service Worker. In order to do so, you’ll first have to install the `@angular/pwa` package. This is _not_ a part of a standard Angular CLI installation.

```
$ ng add @angular/pwa
```

Which files have been added/changed?

# 4. Compare Build Outputs

On your terminal/command line, please execute:

```
$ ng build --prod --output-path dist-sw
```

Next, compare the build outputs found in the folders `dist-sw` and `dist` from the previous run. Can you spot any new files in `dist-sw`?

# 5. Verify
You can now start the sample application by running `npm run start-prod`.
After successfully compiling and running on a local web server, please open your browser and navigate to `http://localhost:4200`.

**Important**: In lab 0, we successfully ran the final stage of the demo application on `http://localhost:4200`. As this is a fully offline-capable PWA, this app is saved locally into your browser’s storage. You need to clear that storage now. In order to clear the storage for `http://localhost:4200` in Chrome, you can open the Dev Tools by pressing `F12` (Windows/Linux) or `⌥⌘I` (macOS), then switch to the _Application_ tab, scroll down and click the _Clear site data_ button.

[[lab_1_clear_storage.png]]

Reload the page and you should see standard 'Welcome to app!' Angular CLI starter app now.

To verify that the Angular Service Worker is working, please open Dev Tools, navigate to the _Application_ tab and have a look at the _Application - Service Workers_ entry. This should look like this:

[[lab_1_heroes_sw.png]]

# 6. The Easy Way
Of course, Angular CLI allows you to create _new_ Service Worker-enabled projects by simply running:

```
$ ng new NAME --service-worker
```

This method installs the `@angular/pwa` package and automatically enables Service Worker generation for the default app in `angular.json`.
