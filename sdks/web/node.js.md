# Node.js

## Configuration

To add the bugsplat package to your application, run the following shell command at the root of your project’s directory:

```bash
npm i bugsplat --save
```

{% hint style="info" %}
Upgrading from `bugsplat-node`? Change the import to `bugsplat/node` and replace the `bugsplat-node` dependency with `bugsplat` 9.3.0 or newer; the API is unchanged.
{% endhint %}

Require bugsplat at the entry point of your application (usually main.js) by adding the following code snippet:

```typescript
const { BugSplatNode } = require('bugsplat/node');
```

Create a new instance of the BugSplat class being sure to replace the database, application, and version with the correct values for your application:

```typescript
const bugsplat = new BugSplatNode(database, application, version);
```

Set the bugsplat.post function as an event handler for uncaught exceptions:

```typescript
process.on('uncaughtException', async (error) => await bugsplat.postAndExit(error));
```

You will also want to listen for unhandled promise rejections:

```typescript
process.on('unhandledRejection', async (error) => await bugsplat.postAndExit(error))
```

Throw an exception after the event handler has been added:

```typescript
throw new Error('BugSplat!');
```

You can also use bugsplat to post errors from non-fatal promise rejections and errors that originate inside of try-catch blocks:

```typescript
Promise.reject(new Error('BugSplat!')).catch(async (error) => await bugsplat.post(error, options));
```

```typescript
try {
  throw new Error('BugSplat!');
} catch (error) {
  await bugsplat.post(error, options);
}
```

If the error has a `cause`, bugsplat captures the chain automatically (up to 100 linked errors), including Node.js system error properties such as `code`, `errno`, and `syscall`; see [Error Chains](javascript.md#error-chains) for details.

Wrap a low-level error and rethrow it; the `uncaughtException` handler above posts the wrapper and bugsplat captures the cause with it:

```typescript
function loadUserSettings() {
  try {
    JSON.parse('{ not valid json');
  } catch (error) {
    throw new Error('Failed to load user settings', { cause: error });
  }
}

loadUserSettings();
```

BugSplat shows `Error: Failed to load user settings` first, then a `Caused by: SyntaxError` row with its own stack frames.

After posting an error with bugsplat, navigate to the [Crashes](https://app.bugsplat.com/v2/crashes) page in BugSplat and you should see a new crash report for the application you just configured. Click the link in the ID column to see details about your crash on the Crash page:

![Node.js Crashes](../../.gitbook/assets/electron-node-js-crashes.png)

![Node.js Crash](../../.gitbook/assets/electron-node-js-crash.png)

That’s it! Your application is now configured to post crash reports to BugSplat.

### Source Maps

BugSplat has the ability to map uglified and minified JavaScript function names, file names, and line numbers back to their original values via source maps. For information on how to configure your application to upload source maps to BugSplat, please see the link below.

{% content-ref url="../../introduction/development/working-with-symbol-files/source-maps.md" %}
[source-maps.md](../../introduction/development/working-with-symbol-files/source-maps.md)
{% endcontent-ref %}

### API

In addition to the configuration demonstrated above, there are a few public methods that can be used to customize your BugSplat integration:

```typescript
bugsplat.setDefaultAppKey(appKey); // Additional metadata that can be queried via BugSplat's web application
bugsplat.setDefaultUser(user); // The name or id of your user
bugsplat.setDefaultEmail(email); // The email of your user 
bugsplat.setDefaultDescription(description); // A description placeholder that can be overridden at crash time
bugsplat.setDefaultAdditionalFilePaths([paths]); // Paths to files to be sent to BugSplat at post time (limit 10MB) 
bugsplat.postAndExit(error, options); // Wrapper for post that calls process.exit(1) after posting error to BugSplat
bugsplat.post(error, options); // Async function that posts an arbitrary Error object to BugSplat
// If the values options.appKey, options.user, options.email, options.description, options.additionalFilePaths are set the corresponding default values will be overwritten
// Returns a promise that resolves with properties: error (if there was an error posting to BugSplat), response (the response from the BugSplat crash post API), and original (the error passed by bugsplat.post)
```

### User Feedback

In addition to crash reporting, BugSplat supports collecting non-crashing user feedback such as bug reports and feature requests. Feedback reports appear in BugSplat with the "User Feedback" type, and reports with the same group are listed together as one crash group.

The first argument to `postFeedback` is the group: the category the report is filed under, such as `Bug`, `Friction`, `Configuration`, or `Idea`. A group can also be narrower, such as `UX (Menus)`. Put the specifics of one report in `description`.

```typescript
await bugsplat.postFeedback('Bug', {
  description: 'Nothing happens when I tap the login button',
  email: 'jane@example.com',
});
```

You can also include file attachments by passing `additionalFilePaths`. The SDK reads the files from disk and uploads them automatically:

```typescript
await bugsplat.postFeedback('UX (Menus)', {
  description: 'The sidebar overlaps the main content.',
  additionalFilePaths: ['/path/to/screenshot.png'],
});
```

### Additional Considerations

After an `uncaughtException` the process is in an undefined state, and the Node.js [documentation](https://nodejs.org/api/process.html#warning-using-uncaughtexception-correctly) recommends exiting rather than resuming. `postAndExit` posts the error to BugSplat and then calls `process.exit(1)`, so use it in your `uncaughtException` and `unhandledRejection` handlers and let a process manager or your container platform restart the application. [pm2](https://www.npmjs.com/package/pm2), a systemd service with `Restart=on-failure`, or a container restart policy all work.

For errors you can recover from, catch them where they happen and call `bugsplat.post(error)` without exiting, as shown above.

## Contributing

BugSplat loves open source software! Please check out our project on [GitHub](https://github.com/BugSplat-Git/bugsplat-js) and send us a pull request.
