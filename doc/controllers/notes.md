# Notes

Manage notes

```ts
const notesApi = new NotesApi(client);
```

## Class Name

`NotesApi`

## Methods

* [Create-Note](../../doc/controllers/notes.md#create-note)
* [Get-Note-by-Id](../../doc/controllers/notes.md#get-note-by-id)


# Create-Note

Create a new note for a payment.

```ts
async createNote(
  body?: NoteRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Note>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`NoteRequest \| undefined`](../../doc/models/note-request.md) | Body, Optional | Request body containing the note details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`notes:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Note`](../../doc/models/note.md).

## Example Usage

```ts
const body: NoteRequest = {
  entityId: 'ord_1234567890',
  entityType: 'TRANSACTION_EVENT',
  text: 'This is a note about the transaction.',
};

try {
  const response = await notesApi.createNote(body);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# Get-Note-by-Id

Retrieve a specific note by its ID.

```ts
async getNoteById(
  noteId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Note>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `noteId` | `string` | Template, Required | Unique identifier of the note.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^not_[a-zA-Z0-9]{22}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`notes:read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Note`](../../doc/models/note.md).

## Example Usage

```ts
const noteId = 'not_s5raFzPCU3yqlVJiTcI7FN';

try {
  const response = await notesApi.getNoteById(noteId);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |
| 401 | Authorization Required | `ApiError` |
| 404 | Resource Not Found | `ApiError` |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |

