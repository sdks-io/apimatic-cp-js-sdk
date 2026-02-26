## Callbacks Handler



## Events

Events available in this group. Subscribe to receive webhook notifications when these events occur.

| Name | Description |
|  --- | --- |
| [completion](../../../doc/events/callbacks/callbacks/completion.md) | Called upon completion of the Hosted Payment Page (HPP).<br><br>Will send a server-to-server response with the ultimate result and information about the payments that happened. |

## SDK Usage Example

```ts
import {
  CallbacksHandler,
  CallbacksParsingResult,
  convertExpressRequest,
} from 'apimatic-cp-sdk';
import express, { Request, Response } from 'express';

const app = express();
app.use(express.json());

const handler = new CallbacksHandler();

app.post('/callbacks', (req: Request, res: Response) => {
  // Use the provided handler to parse the incoming event
  const result = handler.parseEvent(convertExpressRequest(req));

  if (CallbacksParsingResult.isCompletionEvent(result)) {
    // Result narrowed down to type Completion
    res.status(200).send(result);
  } else if (CallbacksParsingResult.isEventTypeUnknown(result)) {
    // Result narrowed down to type UnknownEvent
    res.status(400).send(result);
  }
});
```

