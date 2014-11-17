For now, most errors triggered by thrid party software and frameworks are not handled directly. For the most part, it is checked _if_ an error occurred and if so, I write my own, abstracted error. Like so:
```Objective-c
NSData *data = [NSURLConnection sendSynchronousRequest:uploadRequest returningResponse:&response error:&HTTPError];
                 // Check, if an error occurred during the HTTP-Request
                 if(HTTPError != nil) {
                     _screenshotURL = nil;
                     // The custom error
                     NSError *abstractedError = [NSError errorWithDomain:@"de.51seven.sssnap" code:404 userInfo:nil];
                     [self triggerNotification:abstractedError];
}
```