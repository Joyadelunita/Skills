# Button Reference

## Overview
A versatile button component that provides consistent styling and behavior across the application. The Button component supports multiple variants, colors, sizes, and states to accommodate different use cases while maintaining accessibility standards.

## Key Features
- Multiple visual variants (solid, soft, surface, outline, ghost)
- Comprehensive color palette with semantic colors
- Four size options for different contexts
- Loading states with built-in spinner
- Icon support (leading and trailing)
- Full accessibility support
- Form integration capabilities

## API Reference

### Button
The main button component with extensive customization options.

**Props:**
- `variant`: "solid" | "soft" | "surface" | "outline" | "ghost" (default: "solid") - Visual styling variant
- `color`: "gray" | "gold" | "bronze" | "brown" | "yellow" | "amber" | "orange" | "tomato" | "red" | "ruby" | "crimson" | "pink" | "plum" | "purple" | "violet" | "iris" | "indigo" | "blue" | "cyan" | "teal" | "jade" | "green" | "grass" | "lime" | "mint" | "sky" (default: "gray") - Button color theme
- `size`: "1" | "2" | "3" | "4" (default: "2") - Button size
- `loading`: boolean (default: false) - Shows loading spinner and disables interaction
- `disabled`: boolean (default: false) - Disables button interaction
- `highContrast`: boolean (default: false) - Increases contrast for better visibility
- `radius`: "none" | "small" | "medium" | "large" | "full" - Border radius override

**Size Specifications:**
| Size | Height | Padding | Font Size |
|------|--------|---------|-----------|
| 1    | 24px   | 0 8px   | 12px      |
| 2    | 32px   | 0 12px  | 14px      |
| 3    | 40px   | 0 16px  | 16px      |
| 4    | 48px   | 0 20px  | 18px      |

## Usage Examples

### Basic Buttons
```jsx
<Button>Default Button</Button>
<Button variant="soft" color="blue">Soft Blue</Button>
<Button variant="outline" color="red">Outline Red</Button>
<Button variant="ghost">Ghost Button</Button>
```

### Sizes and States
```jsx
<Button size="1">Small</Button>
<Button size="2">Medium</Button>
<Button size="3">Large</Button>
<Button size="4">Extra Large</Button>

<Button disabled>Disabled</Button>
<Button loading>Loading...</Button>
<Button highContrast color="purple">High Contrast</Button>
```

### With Icons
```jsx
<Button>
  <PlusIcon />
  Add Item
</Button>

<Button variant="soft">
  Save Changes
  <CheckIcon />
</Button>

<Button variant="outline" size="1">
  <DownloadIcon />
</Button>
```

### Form Integration
```jsx
<form onSubmit={handleSubmit}>
  <Button type="submit" color="green" loading={isSubmitting}>
    {isSubmitting ? "Creating..." : "Create Account"}
  </Button>
  <Button type="button" variant="soft" onClick={handleCancel}>
    Cancel
  </Button>
</form>
```

### Color Variations
```jsx
{/* Semantic colors */}
<Button color="red">Delete</Button>
<Button color="green">Approve</Button>
<Button color="orange">Warning</Button>
<Button color="blue">Information</Button>

{/* Brand colors */}
<Button color="purple">Primary Action</Button>
<Button color="indigo">Secondary</Button>
```

## Best Practices

### Variant Selection
- **Solid**: Primary actions, most important buttons
- **Soft**: Secondary actions, less prominent than solid
- **Surface**: Subtle actions, blends with background
- **Outline**: Alternative secondary actions, clear boundaries
- **Ghost**: Minimal actions, text-like appearance

### Color Usage
- Use semantic colors (red for delete, green for approve)
- Stick to 1-2 colors per interface to maintain consistency
- Use `highContrast` for better accessibility when needed
- Purple is commonly used for primary brand actions

### Sizing Guidelines
- **Size 1**: Compact interfaces, toolbars, inline actions
- **Size 2**: Standard size for most interfaces
- **Size 3**: Prominent actions, hero sections
- **Size 4**: Large interfaces, accessibility considerations

### Accessibility
- Always provide descriptive button text or aria-labels
- Use proper contrast ratios (consider `highContrast` prop)
- Ensure buttons are keyboard navigable
- Provide loading states for async operations
- Use semantic HTML button types (`submit`, `button`, `reset`)

## Common Patterns

### Primary/Secondary Button Pairs
```jsx
<div className="flex gap-3">
  <Button variant="soft">Cancel</Button>
  <Button color="purple">Save Changes</Button>
</div>
```

### Action Buttons with Icons
```jsx
<div className="flex gap-2">
  <Button size="1" variant="soft">
    <EditIcon />
    Edit
  </Button>
  <Button size="1" variant="soft" color="red">
    <TrashIcon />
    Delete
  </Button>
</div>
```

### Loading Button
```jsx
function SaveButton({ onSave }) {
  const [loading, setLoading] = useState(false);
  
  const handleSave = async () => {
    setLoading(true);
    try {
      await onSave();
    } finally {
      setLoading(false);
    }
  };
  
  return (
    <Button 
      onClick={handleSave} 
      loading={loading}
      disabled={loading}
    >
      {loading ? "Saving..." : "Save"}
    </Button>
  );
}
```

### Responsive Button Groups
```jsx
<div className="flex flex-col sm:flex-row gap-2">
  <Button variant="soft" className="flex-1">
    Cancel
  </Button>
  <Button color="green" className="flex-1">
    Confirm
  </Button>
</div>
```

### Icon-Only Buttons
```jsx
<Button size="1" variant="ghost" aria-label="Close">
  <CrossIcon />
</Button>

<Button size="2" variant="soft" aria-label="Settings">
  <GearIcon />
</Button>
```

## Accessibility Considerations

### Screen Readers
- Use descriptive text or `aria-label` for icon-only buttons
- Announce loading states appropriately
- Ensure disabled buttons are properly communicated

### Keyboard Navigation
- All buttons are focusable and keyboard accessible
- Loading buttons remain focusable but non-interactive
- Proper tab order maintained in button groups

### Visual Accessibility
- High contrast mode available via `highContrast` prop
- Sufficient color contrast in all variants
- Focus indicators clearly visible
- Loading spinners respect prefers-reduced-motion