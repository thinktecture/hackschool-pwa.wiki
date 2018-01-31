In the previous lab, we had a look at static caching techniques. The Angular Service Worker also allows dynamic caching by specifying `dataGroups` in `ngsw-manifest.json`. The Service Worker uses this configuration to cache API responses so the application can be run offline. Currently, this feature has limitations: The Angular Service Worker can only cache request responses based on their URL. Implementing a custom-tailored logic, which the Service Worker can use to respond on behalf of the web server, is currently not possible.

Hence, we are using a different approach to implement offline availability in our demo application: All of your to-do items will be stored in an IndexedDB database. We are using [Dexie.js](http://dexie.org/), a minimalistic wrapper, for accessing IndexedDB. This way, our application can also keep its to-do list state even if the connection drops after loading the page in browsers that currently don’t support Service Workers.

# 1. Switch Branch

Please run the following commands on your command line, e.g. in the root `ngeurope-2018-pwa` root folder:

```
$ git reset --hard
$ git clean -df
$ git checkout workshop/lab4
```

# 2. Extend the Database Service
Navigate to `client/src/modules/shared/services/base/todo.service.ts`. This service requires an instance of `DatabaseService`, which is our wrapper for Dexie. It’s the interface which the application uses to access to-do list data from the database and store entries from the API.

Please implement the following functions of the `TodoService`. You can refer to the [Dexie.js Table documentation](http://dexie.org/docs/Table/Table) where necessary.

- [ ] Implement the `getAll` method
- [ ] Implement the `add` method
- [ ] Implement the `update` method
- [ ] Implement the `delete` method

# 3. Have the API Running
Before we can actually synchronize our data between server and client, make sure your API is still running. If it isn’t, please open a new terminal/command line in the `api` directory and enter the following:

```
$ npm start
```

Now, the API is listening on port 9090. The client is already set up to use this URL for the development environment. Hence, stop the previous test server and run the following command in the `client directory`:

```
$ npm start
```

- [ ] In the application, you should now be able to add, update, delete and list your to-do items.
- [ ] Press `F12` (Windows/Linux) or `⌥⌘I` (macOS).
- [ ] Click the _Application_ tab
- [ ] Expand _IndexedDB_ and have a look at your to-do list database

# 4. Synchronize Your Data

Next, we want to synchronize our local dataset with the remote server. In order to do so, please implement the `sync` method in the application’s `HomeComponent` (`client/src/modules/app/components/home/home.component.ts`).

- [ ] Fetch the to-do list items from the `TodoService`
- [ ] Pass the items to the `sync` method of the `SyncService`
- [ ] Retrieve the synchronized result and pass it to the `overwrite` method of `TodoService`
- [ ] Assign the result to the `items` property of `HomeComponent`

_Hint_: you will need [pipeables](https://github.com/ReactiveX/rxjs/blob/master/doc/pipeable-operators.md), [switchMap](https://www.learnrxjs.io/operators/transformation/switchmap.html), [fromPromise](https://www.learnrxjs.io/operators/creation/frompromise.html) and [tap](https://github.com/ReactiveX/rxjs/blob/5.5.2/src/operators/tap.ts#L14).
Have fun with RxJS and don’t forget to subscribe!

Now, the _Sync_ button should work as well. Try it:

- [ ] In the Developer Tools, delete all IndexedDB databases.
- [ ] Reload the application and add click the _Sync_ button.
- [ ] Verify that your previous state has been synchronized.
