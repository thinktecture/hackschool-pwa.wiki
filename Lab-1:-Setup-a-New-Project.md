In this first lab, we’ll cover how to migrate an existing (non-Service Worker) Angular CLI project to a Service Worker-enabled project.

# 1. Switch Branch

Please run the following commands on your command line:

```
$ git reset --hard
$ git clean -df
$ git checkout -b workshop/lab1
```

In this branch, we removed the entire implementation of the demo project. All that’s left is a blank Angular CLI project, just as you would see it after an `ng new`.

# 2. Regular Build Output

It’s important to note that the Service Worker generation will only take place during production builds of your project. Before we’ll introduce Service Workers, let’s have a look at the regular build output of an Angular CLI project and run:

```
$ ng build --prod
```

Which files are created in the `dist` folder?

**Note:** Take a screenshot or copy the result of your `ls`/`dir` commands, as the dist folder will be overridden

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

This command sets the `serviceWorker` property of the first (= default) app configured in `.angular-cli.json` to `true`. This enables the Service Worker generation buried in Angular CLI’s build scripts.

**Did you know…** that Angular CLI supports [multiple apps](https://github.com/angular/angular-cli/wiki/stories-multiple-apps) per project?

# 4. Introduce ngsw-config.json

If you try to run `ng build --prod` now, this will fail. Service Worker generation is controlled by a configuration file called `ngsw-config.json` which is currently missing.

Press `Ctrl`/`⌘` and click [here](https://github.com/angular/devkit/blob/23bcc9886b6b443e5c7f450cb08cda25579b316c/packages/schematics/angular/application/files/__sourcedir__/ngsw-config.json) to open a standard `ngsw-config.json`.

- [x] Copy the contents of this file
- [x] Create a new file called `ngsw-config.json` inside the `client/src` subdirectory of the repository
- [x] Paste the JSON to the freshly created file

# 5. Compare Build Outputs

On your terminal/command line, please execute:

```
ng build --prod --output-path dist-sw
```

Next, compare the build outputs found in the folders `dist-sw` and `dist` from the previous run. Can you spot any new files in `dist-sw`?

# 6. Configure
One of the new files found in the build output is `ngsw-worker.js`. This script contains the Service Worker implementation. It has to be registered by the application. In order to register this Service Worker during runtime, you have to add the following line to the `imports` section of your `app.module.ts`:

```ts
imports: [
  // …
  ServiceWorkerModule.register('ngsw-worker.js', { enabled: environment.production })
]
```

# 7. The Easy Way
Angular CLI allows you to create _new_ Service Worker-enabled projects by simply running:

```
ng new NAME --service-worker
```

This method installs the `@angular/service-worker` package and automatically enables Service Worker generation for the default app in `.angular-cli.json`.