In this first lab, we’ll cover how to migrate an existing (non-Service Worker) Angular CLI project to a Service Worker-enabled project.

# 1. Switch Branch

Please run the following commands on your command line, e.g. in the root `ngeurope-2018-pwa` root folder:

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

Now, we want to configure our project to use the Angular Service Worker. In order to do so, you’ll first have to install the `@angular/service-worker` package. This is _not_ a part of a standard Angular CLI installation.

**Note:** You can leave this step out, as we’ve included the package in the master branch’s `package.json` already.

```
$ npm i --save-dev @angular/service-worker
```

Next, enable Service Worker generation by running the following command:

```
$ ng set apps.0.serviceWorker=true
```

This command sets the `serviceWorker` property of the first (= default) app configured in `.angular-cli.json` to `true`. This enables the Service Worker generation buried in Angular CLI’s build scripts. Please note that the Service Worker generation will only take place in production builds.

BTW: did you know… that Angular CLI supports [multiple apps](https://github.com/angular/angular-cli/wiki/stories-multiple-apps) per project?

# 4. Introduce ngsw-config.json

If you try to run `ng build --prod` now, this will fail. Service Worker generation is controlled by a configuration file called `ngsw-config.json` which is currently missing.

Press `Ctrl`/`⌘` and click [here](https://github.com/angular/devkit/blob/23bcc9886b6b443e5c7f450cb08cda25579b316c/packages/schematics/angular/application/files/__sourcedir__/ngsw-config.json) to open a standard `ngsw-config.json`.

- [ ] Copy the contents of this file
- [ ] Create a new file called `ngsw-config.json` inside the `client/src` subdirectory of the repository
- [ ] Paste the JSON to the freshly created file

# 5. Compare Build Outputs

On your terminal/command line, please execute:

```
ng build --prod --output-path dist-sw
```

Next, compare the build outputs found in the folders `dist-sw` and `dist` from the previous run. Can you spot any new files in `dist-sw`?

# 6. Configure
One of the new files found in the build output is `ngsw-worker.js`. This script contains the Service Worker implementation. It has to be registered by the application. In order to register this Service Worker during runtime, you have to add the following line to the `imports` section of your `app.module.ts` (from `environment.ts`):

```ts
imports: [
  // …
  ServiceWorkerModule.register('ngsw-worker.js', { enabled: environment.production })
]
```
Import `ServiceWorkerModule` from `@angular/service-worker`.

# 7. Verify
You can now start the sample application by running `npm run start-prod`.
After successfully compiling and running on a local web server, please open your browser and navigate to `http://localhost:4200`.

**Important**: In lab 0, we successfully ran the final stage of the demo application on `http://localhost:4200`. As this is  fully offline-capable PWA, this app is saved locally into your browsers storage. You need to clear that storage now. In order to clear the storage for `http://localhost:4200` in Chrome you can open the Dev Tools and switch to the _Application_ tab. Scroll down an click the _Clear site data_ button.

[[lab_1_clear_storage.png]]

Reload the page and you should see standard 'Welcome to app!' Angular CLI starter app now.

To verify that the Angular Service Worker is working, please open Dev Tools, navigate to the _Application_ tab and have a look at the _Application - Service Workers_ entry. This should look like this:

[[lab_1_heroes_sw.png]]

# 8. The Easy Way
Of course, Angular CLI allows you to create _new_ Service Worker-enabled projects by simply running:

```
ng new NAME --service-worker
```

This method installs the `@angular/service-worker` package and automatically enables Service Worker generation for the default app in `.angular-cli.json`.