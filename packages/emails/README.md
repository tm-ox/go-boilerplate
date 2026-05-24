# @boilerplate/emails

React Email templates. Dev server previews templates in the browser; export compiles them to HTML for the Go backend.

## Dev

```sh
bun dev     # preview at http://localhost:3001
```

## Export

```sh
bun run export
```

Outputs compiled HTML to `apps/backend/templates/emails/`.

## Structure

```
src/
  templates/
    welcome.tsx     welcome email template
```
