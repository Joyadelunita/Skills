# Dialog Component Reference

## Overview

The Dialog component is a modal window that displays content above the page, with various configuration options and usage patterns.

## Key Features

- Inherits from Radix Dialog primitive
- Supports multiple sizes (1-6)
- Flexible content structure
- Accessible design
- Form integration capabilities

## API Reference

### Dialog.Root
Contains all the parts of a dialog.

**Props:**
- `open?: boolean` - Controlled open state
- `defaultOpen?: boolean` - Default open state for uncontrolled usage
- `onOpenChange?: (open: boolean) => void` - Callback when open state changes

### Dialog.Trigger
Wraps the control that will open the dialog.

**Props:**
- `asChild?: boolean` - Merge props onto direct child
- Standard button props when not using `asChild`

### Dialog.Content
Contains dialog content with configurable sizes.

**Props:**
- `size?: 1 | 2 | 3 | 4 | 5 | 6` - Size variant (default: 3)

**Size Specifications:**
| Size | Max Width |
|------|-----------|
| 1    | 430px     |
| 2    | 530px     |
| 3    | 600px     |
| 4    | 680px     |
| 5    | 780px     |
| 6    | 900px     |

### Dialog.Header
Header section with title, description, and error states.

**Props:**
- `title: string` - Dialog title (required)
- `description?: string` - Optional description text
- `error?: string` - Error message to display

### Dialog.Body
Contains the main content of the dialog with built-in scroll area.

**Features:**
- Automatic scroll area when content exceeds dialog height
- Proper spacing and padding
- Optimized for form content

### Dialog.Footer
Contains the action buttons for the dialog.

**Common Patterns:**
- Cancel + Primary action buttons
- Multiple action buttons
- Form submission controls

### Dialog.Close
Wraps elements that should close the dialog when activated.

**Props:**
- `asChild?: boolean` - Merge props onto direct child

## Usage Examples

### Basic Dialog
```jsx
<Dialog.Root>
  <Dialog.Trigger>
    <Button>Open Dialog</Button>
  </Dialog.Trigger>
  <Dialog.Content>
    <Dialog.Header
      title="Basic Dialog"
      description="This is a simple dialog example."
    />
    <Dialog.Body>
      <p>Dialog content goes here.</p>
    </Dialog.Body>
    <Dialog.Footer>
      <Dialog.Close>
        <Button variant="secondary">Cancel</Button>
      </Dialog.Close>
      <Dialog.Close>
        <Button color="purple">Confirm</Button>
      </Dialog.Close>
    </Dialog.Footer>
  </Dialog.Content>
</Dialog.Root>
```

### Form Dialog
```jsx
<Dialog.Root>
  <Dialog.Trigger>
    <Button>Edit Profile</Button>
  </Dialog.Trigger>
  <Dialog.Content size={4}>
    <Dialog.Header
      title="Edit Profile"
      description="Update your profile information."
    />
    <Dialog.Body>
      <form onSubmit={handleSubmit}>
        <div className="space-y-4">
          <div>
            <Label htmlFor="name">Name</Label>
            <Input id="name" name="name" defaultValue={user.name} />
          </div>
          <div>
            <Label htmlFor="email">Email</Label>
            <Input id="email" name="email" type="email" defaultValue={user.email} />
          </div>
        </div>
      </form>
    </Dialog.Body>
    <Dialog.Footer>
      <Dialog.Close>
        <Button variant="secondary">Cancel</Button>
      </Dialog.Close>
      <Button type="submit" color="purple">
        Save Changes
      </Button>
    </Dialog.Footer>
  </Dialog.Content>
</Dialog.Root>
```

### Error State Dialog
```jsx
<Dialog.Root>
  <Dialog.Trigger>
    <Button>Delete Item</Button>
  </Dialog.Trigger>
  <Dialog.Content size={2}>
    <Dialog.Header
      title="Delete Item"
      description="This action cannot be undone."
      error={deleteError ? "Failed to delete item. Please try again." : undefined}
    />
    <Dialog.Body>
      <p>Are you sure you want to delete this item?</p>
    </Dialog.Body>
    <Dialog.Footer>
      <Dialog.Close>
        <Button variant="secondary">Cancel</Button>
      </Dialog.Close>
      <Button 
        color="red" 
        onClick={handleDelete}
        disabled={isDeleting}
      >
        {isDeleting ? "Deleting..." : "Delete"}
      </Button>
    </Dialog.Footer>
  </Dialog.Content>
</Dialog.Root>
```

### Controlled Dialog
```jsx
function ControlledDialogExample() {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <Dialog.Root open={isOpen} onOpenChange={setIsOpen}>
      <Dialog.Trigger>
        <Button>Open Controlled Dialog</Button>
      </Dialog.Trigger>
      <Dialog.Content>
        <Dialog.Header title="Controlled Dialog" />
        <Dialog.Body>
          <p>This dialog's open state is controlled by React state.</p>
        </Dialog.Body>
        <Dialog.Footer>
          <Button onClick={() => setIsOpen(false)}>
            Close
          </Button>
        </Dialog.Footer>
      </Dialog.Content>
    </Dialog.Root>
  );
}
```

## Best Practices

### Sizing Guidelines
- **Size 1-2**: Simple confirmations, alerts
- **Size 3-4**: Forms with moderate content
- **Size 5-6**: Complex forms, detailed content

### Content Structure
- Always include a descriptive title
- Use descriptions to provide context
- Keep body content focused and scannable
- Provide clear action buttons in footer

### Accessibility
- Dialog automatically manages focus
- Supports keyboard navigation (Escape to close)
- Screen reader compatible
- Proper ARIA attributes applied

### Error Handling
- Display errors in the header for visibility
- Provide specific, actionable error messages
- Maintain form state when errors occur
- Allow users to retry failed actions

### Performance
- Use controlled state only when necessary
- Avoid heavy content in dialog body
- Consider lazy loading for complex dialogs
- Optimize images and media content

## Common Patterns

### Confirmation Dialogs
Use smaller sizes (1-2) with clear yes/no actions:
```jsx
<Dialog.Header
  title="Confirm Action"
  description="Are you sure you want to proceed?"
/>
<Dialog.Footer>
  <Dialog.Close>
    <Button variant="secondary">Cancel</Button>
  </Dialog.Close>
  <Dialog.Close>
    <Button color="red">Confirm</Button>
  </Dialog.Close>
</Dialog.Footer>
```

### Form Dialogs
Use medium sizes (3-4) with proper form structure:
```jsx
<Dialog.Header
  title="Add New Item"
  description="Fill out the form below."
/>
<Dialog.Body>
  <form>
    {/* Form fields */}
  </form>
</Dialog.Body>
<Dialog.Footer>
  <Dialog.Close>
    <Button variant="secondary">Cancel</Button>
  </Dialog.Close>
  <Button type="submit">Save</Button>
</Dialog.Footer>
```

### Multi-step Workflows
Use larger sizes (5-6) with step indicators:
```jsx
<Dialog.Header
  title="Setup Wizard"
  description={`Step ${currentStep} of ${totalSteps}`}
/>
<Dialog.Body>
  {/* Step content */}
</Dialog.Body>
<Dialog.Footer>
  {currentStep > 1 && (
    <Button variant="secondary" onClick={goToPreviousStep}>
      Previous
    </Button>
  )}
  <Button onClick={goToNextStep}>
    {currentStep === totalSteps ? "Finish" : "Next"}
  </Button>
</Dialog.Footer>
```

## Migration Notes

### Deprecated Components
- `Dialog.Title` → Use `title` prop on `Dialog.Header`
- `Dialog.Description` → Use `description` prop on `Dialog.Header`

### Breaking Changes
- Size prop is now required for consistent behavior
- Header component consolidates title and description
- Footer layout has been standardized