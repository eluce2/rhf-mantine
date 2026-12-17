---
"rhf-mantine": minor
---

`createFormProvider` takes an optional second type for the submitted values, matching react-hook-form's `TTransformedValues`. A form whose resolver transforms its values, such as a Zod schema with defaults or coercion, can now pass `useForm<Input, unknown, Output>` to `<Form>`, and `onSubmit` receives `Output`.
