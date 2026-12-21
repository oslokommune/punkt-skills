# File Upload

Drop zone and file dialog. Picked files appear in a queue where they can be removed, renamed and commented on before the form is submitted.

**React:** `PktFileUpload` · **Elements:** `<pkt-fileupload>` · **Dark mode:** yes

## Contents

- Upload strategies
- Props / Attributes
- Events
- Shapes
- Examples

## Upload strategies

`uploadStrategy` decides when files leave the browser. Pick it first: it changes which other props you need.

| Strategy          | Behaviour                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------- |
| `"form"` (default) | Files go with the normal form submit through a native `<input type="file">`. No upload code |
| `"custom"`        | Files upload as soon as they are added. You start the upload and report progress in `transfers` |

`"custom"` needs `id`, `transfers` and `onFileUploadRequested`.

## Props / Attributes

Unlike the other form fields, **every Elements attribute here is kebab-case**, including the label props (`required-tag`, `helptext-dropdown`, `has-error`). Thumbnail previews need `blob:` in the CSP `img-src` ([csp.md](csp.md)).

| Prop (React)          | Attribute (Elements)     | Type                                       | Default      | Description                                                         |
| --------------------- | ------------------------ | ------------------------------------------ | ------------ | ------------------------------------------------------------------- |
| `name`                | `name`                   | string                                     | **required** (Elements: `"files"`) | Form field name                               |
| `id`                  | `id`                     | string                                     | generated    | Required with `uploadStrategy="custom"`                             |
| `label`               | `label`                  | string                                     | —            | Label; keep it set so the field has a name                          |
| `form`                | `form`                   | string                                     | —            | `id` of the `<form>` the field belongs to, when it sits outside it  |
| `uploadStrategy`      | `upload-strategy`        | `"form"` \| `"custom"`                     | `"form"`     | When files are uploaded                                             |
| `multiple`            | `multiple`               | boolean                                    | `false`      | More than one file                                                  |
| `value`               | `.value` (property only) | `FileItem[]`                               | —            | Controlled file list. Uncontrolled, it stays `undefined`: read the list from `files-changed` |
| `defaultValue`        | `.defaultValue` (property only) | `FileItem[]`                        | —            | Uncontrolled initial list. Use this or `value`, not both            |
| `accept`              | `accept`                 | string                                     | `""`         | Filters the native file dialog only. Not validation                 |
| `allowedFormats`      | `allowed-formats`        | `string[]`                                 | —            | Validated formats: extensions (`pdf`) or MIME patterns (`image/*`). The attribute is comma-separated |
| `formatErrorMessage`  | `format-error-message`   | string                                     | —            | Message for a wrong format. `{formats}` is replaced                 |
| `maxFileSize`         | `max-file-size`          | string \| number                           | —            | For example `"5MB"`, or bytes                                       |
| `sizeErrorMessage`    | `size-error-message`     | string                                     | —            | Message for a too-large file. `{maxSize}` is replaced               |
| `itemRenderer`        | `item-renderer`          | `"filename"` \| `"thumbnail"` \| function  | `"filename"` | How queued files are shown                                          |
| `enableImagePreview`  | `enable-image-preview`   | boolean                                    | `false`      | Image preview modal, thumbnail view only                            |
| `addCommentsEnabled`  | `add-comments-enabled`   | boolean                                    | `false`      | Comments on queued files (not in thumbnail view)                    |
| `renameFilesEnabled`  | `rename-files-enabled`   | boolean                                    | `false`      | Renaming queued files (not in thumbnail view)                       |
| `truncateTail`        | `truncate-tail`          | number                                     | `4`          | Characters kept at the end of long file names                       |
| `extraOperations`     | `.extraOperations` (property only) | `TQueueItemOperation[]`          | `[]`         | Extra per-file actions after the built-in ones                      |
| `transfers`           | `.transfers` (property only) | `FileTransfer[]`                       | `[]`         | Upload progress for `"custom"`                                      |
| `required`            | `required`               | boolean                                    | `false`      | A file is required                                                  |
| `disabled`            | `disabled`               | boolean                                    | `false`      | Disables the whole component                                        |
| `fullwidth`           | `fullwidth`              | boolean                                    | `false`      | Full container width                                                |
| `hasError`            | `has-error`              | boolean                                    | `false`      | External error, combined with the built-in validation               |
| `errorMessage`        | `error-message`          | string                                     | —            | External error message                                              |
| `helptext`            | `helptext`               | string                                     | —            | Help text                                                           |
| `helptextDropdown`    | `helptext-dropdown`      | string                                     | —            | Expandable help text                                                |
| `requiredTag` / `optionalTag` | `required-tag` / `optional-tag` | boolean                  | `false`      | Tag next to the label                                               |
| `tagText`             | `tag-text`               | string                                     | —            | Custom tag next to the label                                        |

## Events

| Event (React)           | Event (Elements)        | Description                                                         |
| ----------------------- | ----------------------- | ------------------------------------------------------------------- |
| `onFilesChanged`        | `files-changed`         | Files were added, removed, renamed or commented                     |
| `onFileUploadRequested` | `file-upload-requested` | A file is ready to upload. Only with `"custom"`                     |
| `onTransferCancelled`   | `transfer-cancelled`    | The user cancelled an upload in progress                            |
| `onFileValidation`      | `.onFileValidation` (property) | Your own check after the format and size checks. Return a message to reject the file |
| `onFileValidate`        | `file-validate`         | Low-level validation. Set `errorMessage` on the detail to reject    |

## Shapes

```ts
interface FileItem {
  fileId: string
  file?: File
  attributes: { targetFilename: string } & Record<string, unknown>
}

interface FileTransfer {
  fileId: string
  progress: number | 'queued' | 'done' | 'error' | 'canceled'
  errorMessage?: string
  showProgress?: boolean
}
```

## Examples

```jsx
import { PktFileUpload } from '@oslokommune/punkt-react'

<PktFileUpload
  name="attachments"
  label="Vedlegg"
  helptext="PDF eller bilder, maks 5 MB per fil"
  multiple
  allowedFormats={['pdf', 'image/*']}
  maxFileSize="5MB"
/>

<PktFileUpload
  id="receipts"
  name="receipts"
  label="Kvitteringer"
  uploadStrategy="custom"
  transfers={transfers}
  onFileUploadRequested={(fileItem) => startUpload(fileItem)}
  onTransferCancelled={(fileId) => abortUpload(fileId)}
/>
```

```html
<pkt-fileupload
  name="attachments"
  label="Vedlegg"
  multiple
  required-tag
  allowed-formats="pdf,image/*"
  max-file-size="5MB"
></pkt-fileupload>
<script>
  document.querySelector('pkt-fileupload').addEventListener('files-changed', (e) => showFiles(e.detail))
</script>
```
