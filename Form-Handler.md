# FormHandler Wiki 📑

## Overview 🌐
The `FormHandler` class is designed to simplify the handling of form data in React applications, enabling both the creation and editing of resources through API interactions. It efficiently tracks form changes, manages loading states, and handles form submission for both creating new records and updating existing ones.

## Constructor 🏗️

```typescript
constructor(
  private setForm: React.SetStateAction<any>,
  private API_URL: string,
  private router: any
)
```

- **setForm:** A React state setter function, used to update the form data dynamically as the user interacts with the form fields.
- **API_URL:** The base URL of the API used to submit form data (for creating or updating records).
- **router:** A routing object (commonly `next/router` or `react-router`), used for page navigation and refreshing the current page.

## Methods 🛠️

### `trakeChange` (Track Form Changes) 📝
```typescript
trakeChange = (e: React.ChangeEvent<any>) => {
  const { name, value } = e.target;
  this.setForm((prevState: any) => ({
    ...prevState,
    [name]: value,
  }));
};
```
- **Purpose:** This function listens to input field changes and updates the form state. 
- **Parameters:**
  - `e`: The event object triggered by the form element change.
- **Key Features:** 
  - Updates form state for any input element (`name` attribute is critical here).
  - Supports multiple form fields dynamically.

### `submit` (Submit Form) 🚀
```typescript
async submit(
  e: React.FormEvent<HTMLFormElement>,
  formData: any,
  id?: string
)
```
- **Purpose:** Handles form submission, either creating a new resource or updating an existing one based on the presence of an `id`.
- **Parameters:**
  - `e`: The event object, used to prevent default form submission behavior.
  - `formData`: An object containing all form data to be submitted.
  - `id`: (Optional) The ID of the resource to update. If not provided or `"new"`, it triggers creation.
- **Steps Involved:**
  1. Prevent default form behavior.
  2. Determine if the form is in *edit mode* (if `id` is present and valid).
  3. Set loading to `true` (locks the form from multiple submissions).
  4. Send an API request (`POST` for create, `PUT` for update).
  5. Handle errors (throws an error if the request fails).
  6. Refresh the page and navigate back to the admin page.

- **Key Features:**
  - Dynamically switches between `POST` (for new records) and `PUT` (for updates).
  - Uses `router.refresh()` to reload the page data and `router.push("/admin")` to redirect the user to the admin panel.

### `isLoading` (Get Loading State) ⏳
```typescript
get isLoading(): boolean {
  return this.loading;
}
```
- **Purpose:** Provides read-only access to the current loading state.
- **Returns:** `true` if the form is submitting, `false` otherwise.

## Example Usage 🎯

```typescript
import { useState } from 'react';
import { useRouter } from 'next/router';
import FormHandler from './FormHandler';

const MyFormComponent = () => {
  const [formState, setFormState] = useState({});
  const router = useRouter();
  
  const formHandler = new FormHandler(setFormState, 'https://api.example.com/forms', router);
  
  return (
    <form onSubmit={(e) => formHandler.submit(e, formState)}>
      <input name="title" onChange={formHandler.trakeChange} />
      <button type="submit" disabled={formHandler.isLoading}>Submit</button>
    </form>
  );
};

export default MyFormComponent;
```

### Key Points 🔑
- The form handler is fully reusable across different forms by passing different API URLs and form states.
- Automatically handles form state changes and ensures only one submission at a time.
- Gracefully manages form submissions in both **create** and **edit** modes.

### Error Handling 🛑
- Throws an error if the API call fails, indicating whether it's related to creating or updating the resource. This can be captured and handled in the UI to show user-friendly error messages.

### Optimizations ⚡
- **Loading State Management:** Prevents duplicate form submissions by using a `loading` flag.
- **API Flexibility:** The URL and method are dynamically chosen based on whether it's a new resource or an update.

## Conclusion 💡
`FormHandler` is a flexible and reusable utility for managing forms in React applications. By abstracting away the complexities of tracking form state and submitting data, it streamlines form handling while offering robust error handling and loading state management.