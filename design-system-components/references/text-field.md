# Text Field Reference

## Overview
A comprehensive input component for collecting text-based user input. The Text Field component provides a consistent interface for various input types with built-in validation states, accessibility features, and extensive customization options.

## Key Features
- Multiple input variants (surface, classic, soft, ghost)
- Comprehensive validation and error states
- Icon support (leading and trailing slots)
- Loading states with built-in spinner
- Multiple sizes for different contexts
- Full accessibility support with proper labeling
- Form integration with React Hook Form
- Auto-sizing for textarea elements

## API Reference

### TextField.Root
Container component that wraps the entire text field structure.

**Props:**
- `size`: "1" | "2" | "3" (default: "2") - Controls input size and spacing
- `variant`: "surface" | "classic" | "soft" | "ghost" (default: "surface") - Visual styling variant
- `color`: "gray" | "blue" | "green" | "yellow" | "orange" | "red" | "purple" | "brown" | "pink" | "plum" | "violet" | "iris" | "indigo" | "cyan" | "teal" | "jade" | "grass" | "lime" | "mint" | "sky" | "amber" | "bronze" | "gold" | "tomato" | "ruby" | "crimson" (default: "gray") - Border and focus color

### TextField.Input
The main input element with extensive configuration options.

**Props:**
- `type`: "text" | "email" | "password" | "number" | "tel" | "url" | "search" | "date" | "time" | "datetime-local" | "month" | "week" - Input type
- `placeholder`: string - Placeholder text
- `disabled`: boolean - Disables the input
- `readOnly`: boolean - Makes input read-only
- `required`: boolean - Marks input as required
- `autoFocus`: boolean - Auto-focus on mount
- `autoComplete`: string - Browser autocomplete behavior
- Standard HTML input props

### TextField.TextArea
Multi-line text input with auto-sizing capabilities.

**Props:**
- `placeholder`: string - Placeholder text
- `disabled`: boolean - Disables the textarea
- `readOnly`: boolean - Makes textarea read-only
- `required`: boolean - Marks textarea as required
- `rows`: number - Initial number of rows
- `resize`: "none" | "both" | "horizontal" | "vertical" - Resize behavior
- Standard HTML textarea props

### TextField.Slot
Container for icons or other elements within the input.

**Props:**
- `side`: "left" | "right" - Position of the slot content
- `gap`: "1" | "2" | "3" - Spacing between slot and input
- `px`: "1" | "2" | "3" - Horizontal padding of slot
- `color`: Color value - Icon color

**Size Specifications:**
| Size | Height | Padding | Font Size |
|------|--------|---------|-----------|
| 1    | 28px   | 0 8px   | 12px      |
| 2    | 36px   | 0 12px  | 14px      |
| 3    | 44px   | 0 16px  | 16px      |

## Usage Examples

### Basic Text Fields
```jsx
<TextField.Root>
  <TextField.Input placeholder="Enter your name" />
</TextField.Root>

<TextField.Root>
  <TextField.Input type="email" placeholder="Enter email address" />
</TextField.Root>

<TextField.Root>
  <TextField.Input type="password" placeholder="Enter password" />
</TextField.Root>
```

### With Icons
```jsx
<TextField.Root>
  <TextField.Slot side="left">
    <MagnifyingGlassIcon />
  </TextField.Slot>
  <TextField.Input placeholder="Search..." />
</TextField.Root>

<TextField.Root>
  <TextField.Input placeholder="Enter email" />
  <TextField.Slot side="right">
    <CheckIcon color="green" />
  </TextField.Slot>
</TextField.Root>
```

### Sizes and Variants
```jsx
<TextField.Root size="1" variant="soft">
  <TextField.Input placeholder="Small input" />
</TextField.Root>

<TextField.Root size="2" variant="surface">
  <TextField.Input placeholder="Medium input" />
</TextField.Root>

<TextField.Root size="3" variant="classic">
  <TextField.Input placeholder="Large input" />
</TextField.Root>
```

### Validation States
```jsx
{/* Success state */}
<TextField.Root color="green">
  <TextField.Input value="valid@example.com" />
  <TextField.Slot side="right">
    <CheckIcon color="green" />
  </TextField.Slot>
</TextField.Root>

{/* Error state */}
<TextField.Root color="red">
  <TextField.Input value="invalid-email" />
  <TextField.Slot side="right">
    <CrossCircledIcon color="red" />
  </TextField.Slot>
</TextField.Root>
```

### Text Area
```jsx
<TextField.Root>
  <TextField.TextArea 
    placeholder="Enter your message"
    rows={4}
    resize="vertical"
  />
</TextField.Root>
```

### Form Integration
```jsx
function ContactForm() {
  const { register, handleSubmit, formState: { errors } } = useForm();
  
  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <Text as="label" size="2" weight="medium">
          Full Name
        </Text>
        <TextField.Root 
          color={errors.name ? "red" : "gray"}
          className="mt-1"
        >
          <TextField.Input 
            {...register("name", { required: "Name is required" })}
            placeholder="Enter your full name"
          />
          {errors.name && (
            <TextField.Slot side="right">
              <CrossCircledIcon color="red" />
            </TextField.Slot>
          )}
        </TextField.Root>
        {errors.name && (
          <Text size="2" color="red" className="mt-1">
            {errors.name.message}
          </Text>
        )}
      </div>
      
      <div>
        <Text as="label" size="2" weight="medium">
          Message
        </Text>
        <TextField.Root className="mt-1">
          <TextField.TextArea 
            {...register("message", { required: "Message is required" })}
            placeholder="Enter your message"
            rows={4}
          />
        </TextField.Root>
      </div>
      
      <Button type="submit">Send Message</Button>
    </form>
  );
}
```

### Search Input
```jsx
function SearchInput({ onSearch }) {
  const [query, setQuery] = useState("");
  
  return (
    <TextField.Root size="2">
      <TextField.Slot side="left">
        <MagnifyingGlassIcon />
      </TextField.Slot>
      <TextField.Input 
        type="search"
        placeholder="Search projects..."
        value={query}
        onChange={(e) => {
          setQuery(e.target.value);
          onSearch(e.target.value);
        }}
      />
      {query && (
        <TextField.Slot side="right">
          <Button 
            variant="ghost" 
            size="1"
            onClick={() => {
              setQuery("");
              onSearch("");
            }}
          >
            <CrossIcon />
          </Button>
        </TextField.Slot>
      )}
    </TextField.Root>
  );
}
```

## Best Practices

### Input Types
- Use appropriate input types (`email`, `tel`, `url`) to trigger correct mobile keyboards
- Use `search` type for search inputs to get native search styling
- Consider `password` type security implications in your application

### Validation
- Provide real-time validation feedback when possible
- Use color coding (green for success, red for error) consistently
- Display clear, actionable error messages
- Validate on blur for better user experience

### Accessibility
- Always associate inputs with labels using `htmlFor` or wrapping
- Use appropriate `autocomplete` values for better UX
- Provide descriptive placeholder text
- Ensure adequate color contrast for all states

### Form Design
- Group related inputs logically
- Use consistent spacing between form fields
- Provide clear visual hierarchy with labels and helper text
- Consider field width based on expected input length

## Common Patterns

### Login Form
```jsx
<form className="space-y-4">
  <div>
    <Text as="label" size="2" weight="medium">
      Email
    </Text>
    <TextField.Root className="mt-1">
      <TextField.Input 
        type="email"
        autoComplete="email"
        placeholder="Enter your email"
        required
      />
    </TextField.Root>
  </div>
  
  <div>
    <Text as="label" size="2" weight="medium">
      Password
    </Text>
    <TextField.Root className="mt-1">
      <TextField.Input 
        type="password"
        autoComplete="current-password"
        placeholder="Enter your password"
        required
      />
    </TextField.Root>
  </div>
  
  <Button type="submit" className="w-full">
    Sign In
  </Button>
</form>
```

### Settings Form
```jsx
<div className="space-y-6">
  <div>
    <Heading size="3">Profile Settings</Heading>
    <Text color="gray">Update your personal information.</Text>
  </div>
  
  <div className="grid grid-cols-2 gap-4">
    <div>
      <Text as="label" size="2" weight="medium">
        First Name
      </Text>
      <TextField.Root className="mt-1">
        <TextField.Input defaultValue="John" />
      </TextField.Root>
    </div>
    <div>
      <Text as="label" size="2" weight="medium">
        Last Name
      </Text>
      <TextField.Root className="mt-1">
        <TextField.Input defaultValue="Doe" />
      </TextField.Root>
    </div>
  </div>
  
  <div>
    <Text as="label" size="2" weight="medium">
      Bio
    </Text>
    <TextField.Root className="mt-1">
      <TextField.TextArea 
        placeholder="Tell us about yourself"
        rows={3}
      />
    </TextField.Root>
  </div>
</div>
```

### Contact Information
```jsx
<div className="space-y-4">
  <TextField.Root>
    <TextField.Slot side="left">
      <PersonIcon />
    </TextField.Slot>
    <TextField.Input placeholder="Full Name" autoComplete="name" />
  </TextField.Root>
  
  <TextField.Root>
    <TextField.Slot side="left">
      <EnvelopeClosedIcon />
    </TextField.Slot>
    <TextField.Input 
      type="email" 
      placeholder="Email Address" 
      autoComplete="email"
    />
  </TextField.Root>
  
  <TextField.Root>
    <TextField.Slot side="left">
      <MobileIcon />
    </TextField.Slot>
    <TextField.Input 
      type="tel" 
      placeholder="Phone Number" 
      autoComplete="tel"
    />
  </TextField.Root>
</div>
```

### Inline Editing
```jsx
function InlineEdit({ value, onSave }) {
  const [isEditing, setIsEditing] = useState(false);
  const [inputValue, setInputValue] = useState(value);
  
  if (isEditing) {
    return (
      <TextField.Root size="1">
        <TextField.Input 
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          onBlur={() => {
            onSave(inputValue);
            setIsEditing(false);
          }}
          onKeyDown={(e) => {
            if (e.key === 'Enter') {
              onSave(inputValue);
              setIsEditing(false);
            }
          }}
          autoFocus
        />
      </TextField.Root>
    );
  }
  
  return (
    <Text 
      className="cursor-pointer hover:bg-gray-100 px-2 py-1 rounded"
      onClick={() => setIsEditing(true)}
    >
      {value}
    </Text>
  );
}
```

## Accessibility Considerations

### Labels and Descriptions
- Always provide visible labels for inputs
- Use `aria-describedby` to associate help text with inputs
- Provide clear error messages that explain how to fix issues
- Consider using `aria-invalid` for invalid inputs

### Keyboard Navigation
- Ensure all inputs are keyboard accessible
- Provide logical tab order through forms
- Support common keyboard shortcuts (Escape to cancel, Enter to submit)
- Consider focus management in dynamic forms

### Screen Readers
- Use semantic HTML elements and proper labeling
- Announce validation states clearly
- Provide context for required fields
- Consider how placeholder text is announced

## Performance Considerations

### Large Forms
- Consider breaking long forms into steps
- Use controlled components judiciously (prefer uncontrolled when possible)
- Implement proper debouncing for search inputs
- Optimize validation logic to avoid unnecessary re-renders

### Auto-sizing TextArea
- Set appropriate initial `rows` to prevent layout shifts
- Consider maximum height constraints for very long content
- Test performance with large amounts of text