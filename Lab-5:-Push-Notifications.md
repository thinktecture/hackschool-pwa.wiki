Another powerful feature of Service Workers are [push notifications](https://developers.google.com/web/fundamentals/codelabs/push-notifications/). Notifications are handled by the `PushNotificationService` (`client/src/modules/shared/services/pushNotification.service.ts`).

# 1. Switch Branch

Please run the following commands on your command line, e.g. in the root `hackschool-pwa` root folder:

```
$ git reset --hard
$ git clean -df
$ git checkout workshop/lab5
```

# 2. The SwPush Service

The `@angular/service-worker` package provides a `SwPush` service which can be used for managing push notification subscriptions. In `pushNotification.service.ts` implement the following:
- [ ] Request a subscription from the `SwPush` instance
- [ ] Pass `environment.push.publicKey` as the `serverPublicKey`
- [ ] Register the subscription with the API (`ApiService` offers a `post` method)
- [ ] Use `push/register` as the request URL

_Don’t forget to subscribe to the `post` method._

# 3. Generate VAPID Keys

For sending push notifications, you need a valid pair of keys for the [_Voluntary Application Server Identification (VAPID) for Web Push_](https://tools.ietf.org/html/draft-ietf-webpush-vapid-04) standard.

- [ ] Go to `https://web-push-codelab.glitch.me/`
- [ ] Copy the private and public key and update the properties found in the API `PushController` (`api/src/controllers/push.ts`).
- [ ] Copy the public key and update the `serverPublicKey` property in the client applications's `environment.prod.json`.
- [ ] Update the `apiUrl` found in `environment.prod.json` to match your public `ngrok` URL for easier testing on desktop and device. It should look something like `https://1234567.eu.ngrok.io/api/`.

Start the prod build of the client application by running `npm run start-prod`.

# 4. Send Push Notifications

On the _Debug_ page of the demo application, click the _Send Push Notification_ button. You should see a native notification pop up.

# 5. Extend the Notification

The actual notification is sent in the `_notifyAll` method of the API's `PushController` (`api/src/controllers/push.ts`). Notifications can provide [more information](https://developer.mozilla.org/en-US/docs/Web/API/Notification/Notification) than only a title, body and icon. Please extend the notification by an `image` of your choice.

# 6. Test Push Notifications

In order to test push notifications, make sure to run a productive build in order to register the service worker. 

```
$ npm run start-prod
```
