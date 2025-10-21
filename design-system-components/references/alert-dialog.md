# Alert Dialog Reference

## Overview
A confirmation modal window that displays critical information and requires user interaction, typically for destructive or important actions. Alert Dialog provides a structured way to present critical decisions to users with proper accessibility and semantic meaning.

## Key Features
- Inherits from Radix UI Alert Dialog primitive for accessibility
- Different semantic meaning from regular Dialog component
- Structured approach for confirmation dialogs
- Built-in error state handling
- Two size variations for different content needs
- Proper focus management and keyboard navigation

## API Reference

### AlertDialog.Root
Container component that manages dialog state and interactions.

**Props:**
- Standard Radix UI Alert Dialog root props
- Controls open/closed state and dialog behavior

### AlertDialog.Trigger
Wraps the control element that opens the alert dialog.

**Props:**
- `asChild`: boolean - Compose with child element
- Standard trigger element props

### AlertDialog.Content
Main content container for the dialog.

**Props:**
- `size`: "1" | "2" - Controls dialog width (430px vs 530px max width)
- `maxWidth`: string - Custom max width override
- Standard content container props

### AlertDialog.Header
Header section containing title, description, and optional error state.

**Props:**
- `title`: React.ReactNode (required) - Dialog title
- `description`: React.ReactNode (optional) - Explanatory description
- `error`: React.ReactNode (optional) - Error state content

### AlertDialog.Footer
Footer section containing action buttons.

**Props:**
- Standard footer container props
- Typically contains Cancel and Action components

### AlertDialog.Cancel
Cancel button wrapper component.

**Props:**
- `asChild`: boolean - Compose with child element
- Standard button wrapper props

### AlertDialog.Action
Action button wrapper component for the primary action.

**Props:**
- `asChild`: boolean - Compose with child element
- Standard button wrapper props

## Usage Examples

### Basic Confirmation Dialog
```jsx
<AlertDialog.Root>
  <AlertDialog.Trigger>
    <Button color="red">Delete Item</Button>
  </AlertDialog.Trigger>
  <AlertDialog.Content>
    <AlertDialog.Header
      title="Delete Item"
      description="This action cannot be undone. The item will be permanently removed."
    />
    <AlertDialog.Footer>
      <AlertDialog.Cancel>
        <Button variant="soft">Cancel</Button>
      </AlertDialog.Cancel>
      <AlertDialog.Action>
        <Button color="red">Delete</Button>
      </AlertDialog.Action>
    </AlertDialog.Footer>
  </AlertDialog.Content>
</AlertDialog.Root>
```

### Dialog with Error State
```jsx
<AlertDialog.Root>
  <AlertDialog.Trigger>
    <Button>Revoke Access</Button>
  </AlertDialog.Trigger>
  <AlertDialog.Content size="2">
    <AlertDialog.Header
      title="Revoke setup link"
      description="The setup link will no longer be accessible."
      error={error && <Callout.Root color="red">{error.message}</Callout.Root>}
    />
    <AlertDialog.Footer>
      <AlertDialog.Cancel>
        <Button variant="soft">Cancel</Button>
      </AlertDialog.Cancel>
      <AlertDialog.Action>
        <Button color="red">Revoke link</Button>
      </AlertDialog.Action>
    </AlertDialog.Footer>
  </AlertDialog.Content>
</AlertDialog.Root>
```

### Custom Sized Dialog
```jsx
<AlertDialog.Root>
  <AlertDialog.Trigger>
    <Button>Open Large Dialog</Button>
  </AlertDialog.Trigger>
  <AlertDialog.Content maxWidth="600px">
    <AlertDialog.Header
      title="Custom Width Dialog"
      description="This dialog uses a custom maximum width."
    />
    <Inset>
      {/* Additional content with inset styling */}
    </Inset>
    <AlertDialog.Footer>
      <AlertDialog.Cancel>
        <Button variant="soft">Cancel</Button>
      </AlertDialog.Cancel>
      <AlertDialog.Action>
        <Button>Confirm</Button>
      </AlertDialog.Action>
    </AlertDialog.Footer>
  </AlertDialog.Content>
</AlertDialog.Root>
```

## Best Practices

### Sizing
- Use size "1" (430px) for simple confirmations with minimal content
- Use size "2" (530px) for dialogs with more detailed descriptions or forms
- Use custom `maxWidth` for special cases requiring specific dimensions

### Accessibility
- Always provide descriptive `title` for screen readers
- Use `description` to give context about the action consequences
- Ensure action buttons have clear, distinct labels
- Consider the semantic difference from regular Dialog component

### Patterns
- Use Alert Dialog for destructive actions (delete, revoke, etc.)
- Use regular Dialog for non-critical interactions (settings, info)
- Always provide both cancel and action options
- Handle loading and error states appropriately

## Common Patterns

### Destructive Action Confirmation
```jsx
<AlertDialog.Header
  title="Delete Organization"
  description="This will permanently delete the organization and all associated data. This action cannot be undone."
/>
<AlertDialog.Footer>
  <AlertDialog.Cancel>
    <Button variant="soft">Cancel</Button>
  </AlertDialog.Cancel>
  <AlertDialog.Action>
    <Button color="red">Delete Organization</Button>
  </AlertDialog.Action>
</AlertDialog.Footer>
```

### Warning with Additional Context
```jsx
<AlertDialog.Header
  title="Unsaved Changes"
  description="You have unsaved changes that will be lost if you continue."
/>
<AlertDialog.Footer>
  <AlertDialog.Cancel>
    <Button variant="soft">Keep Editing</Button>
  </AlertDialog.Cancel>
  <AlertDialog.Action>
    <Button>Discard Changes</Button>
  </AlertDialog.Action>
</AlertDialog.Footer>
```