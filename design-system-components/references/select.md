# Select Reference

## Overview
A dropdown selection component that allows users to choose one option from a list. Select provides a clean, accessible interface for option selection with keyboard navigation, search capabilities, and comprehensive styling options.

## Key Features
- Single and multi-select capabilities
- Keyboard navigation and search
- Custom trigger styling and content
- Grouping and categorization support
- Loading and error states
- Form integration with validation
- Placeholder and default value support
- Comprehensive accessibility features

## API Reference

### Select.Root
Container component that manages selection state and dropdown behavior.

**Props:**
- `value`: string - Controlled selected value
- `defaultValue`: string - Default selected value for uncontrolled usage
- `onValueChange`: (value: string) => void - Callback when selection changes
- `open`: boolean - Controlled open state
- `defaultOpen`: boolean - Default open state
- `onOpenChange`: (open: boolean) => void - Callback when dropdown opens/closes
- `disabled`: boolean - Disables the entire select
- `required`: boolean - Marks select as required for forms
- `name`: string - Form field name
- `dir`: "ltr" | "rtl" - Reading direction

### Select.Trigger
The button that opens the dropdown when clicked.

**Props:**
- `placeholder`: string - Text shown when no value is selected
- `size`: "1" | "2" | "3" (default: "2") - Controls trigger size
- `variant`: "surface" | "classic" | "soft" | "ghost" (default: "surface") - Visual styling
- `color`: Color value - Border and focus color theme
- Standard HTML button props

### Select.Value
Displays the currently selected value with optional placeholder.

**Props:**
- `placeholder`: string - Text shown when no value is selected
- `asChild`: boolean - Merge props onto direct child

### Select.Icon
Icon displayed in the trigger (typically a chevron).

**Props:**
- Standard HTML span props

### Select.Portal
Portal component for rendering content outside the DOM tree.

**Props:**
- `container`: HTMLElement - Custom container for portal

### Select.Content
Dropdown content container with positioning and styling.

**Props:**
- `position`: "item-aligned" | "popper" (default: "item-aligned") - Positioning strategy
- `side`: "top" | "right" | "bottom" | "left" - Preferred side for popper positioning
- `sideOffset`: number - Distance from trigger
- `align`: "start" | "center" | "end" - Alignment relative to trigger
- `alignOffset`: number - Alignment offset
- `avoidCollisions`: boolean (default: true) - Avoid viewport collisions
- `collisionBoundary`: Element | Element[] - Collision boundary elements
- `collisionPadding`: number - Padding for collision detection
- `sticky`: "partial" | "always" - Sticky positioning behavior

### Select.Viewport
Scrollable area containing select items.

**Props:**
- Standard HTML div props

### Select.Item
Individual selectable option.

**Props:**
- `value`: string (required) - Unique value for the item
- `disabled`: boolean - Disables the item
- `textValue`: string - Text representation for search/accessibility
- Standard HTML div props

### Select.ItemText
Text content of a select item.

**Props:**
- Standard HTML span props

### Select.ItemIndicator
Visual indicator shown for selected items.

**Props:**
- `forceMount`: boolean - Always render the indicator
- Standard HTML span props

### Select.Group
Groups related select items with optional label.

**Props:**
- Standard HTML div props

### Select.Label
Label for a group of select items.

**Props:**
- Standard HTML div props

### Select.Separator
Visual separator between groups or items.

**Props:**
- Standard HTML div props

**Size Specifications:**
| Size | Height | Padding | Font Size |
|------|--------|---------|-----------|
| 1    | 28px   | 0 8px   | 12px      |
| 2    | 36px   | 0 12px  | 14px      |
| 3    | 44px   | 0 16px  | 16px      |

## Usage Examples

### Basic Select
```jsx
<Select.Root>
  <Select.Trigger>
    <Select.Value placeholder="Select a fruit" />
    <Select.Icon>
      <ChevronDownIcon />
    </Select.Icon>
  </Select.Trigger>
  <Select.Portal>
    <Select.Content>
      <Select.Viewport>
        <Select.Item value="apple">
          <Select.ItemText>Apple</Select.ItemText>
        </Select.Item>
        <Select.Item value="banana">
          <Select.ItemText>Banana</Select.ItemText>
        </Select.Item>
        <Select.Item value="orange">
          <Select.ItemText>Orange</Select.ItemText>
        </Select.Item>
      </Select.Viewport>
    </Select.Content>
  </Select.Portal>
</Select.Root>
```

### With Groups and Labels
```jsx
<Select.Root>
  <Select.Trigger>
    <Select.Value placeholder="Choose a role" />
    <Select.Icon>
      <ChevronDownIcon />
    </Select.Icon>
  </Select.Trigger>
  <Select.Portal>
    <Select.Content>
      <Select.Viewport>
        <Select.Group>
          <Select.Label>Administrative</Select.Label>
          <Select.Item value="admin">
            <Select.ItemText>Administrator</Select.ItemText>
            <Select.ItemIndicator>
              <CheckIcon />
            </Select.ItemIndicator>
          </Select.Item>
          <Select.Item value="moderator">
            <Select.ItemText>Moderator</Select.ItemText>
            <Select.ItemIndicator>
              <CheckIcon />
            </Select.ItemIndicator>
          </Select.Item>
        </Select.Group>
        
        <Select.Separator />
        
        <Select.Group>
          <Select.Label>Regular Users</Select.Label>
          <Select.Item value="user">
            <Select.ItemText>User</Select.ItemText>
            <Select.ItemIndicator>
              <CheckIcon />
            </Select.ItemIndicator>
          </Select.Item>
          <Select.Item value="guest">
            <Select.ItemText>Guest</Select.ItemText>
            <Select.ItemIndicator>
              <CheckIcon />
            </Select.ItemIndicator>
          </Select.Item>
        </Select.Group>
      </Select.Viewport>
    </Select.Content>
  </Select.Portal>
</Select.Root>
```

### Controlled Select
```jsx
function ControlledSelect() {
  const [selectedValue, setSelectedValue] = useState("");
  
  return (
    <div className="space-y-4">
      <Select.Root value={selectedValue} onValueChange={setSelectedValue}>
        <Select.Trigger>
          <Select.Value placeholder="Select priority" />
          <Select.Icon>
            <ChevronDownIcon />
          </Select.Icon>
        </Select.Trigger>
        <Select.Portal>
          <Select.Content>
            <Select.Viewport>
              <Select.Item value="low">
                <Select.ItemText>Low Priority</Select.ItemText>
              </Select.Item>
              <Select.Item value="medium">
                <Select.ItemText>Medium Priority</Select.ItemText>
              </Select.Item>
              <Select.Item value="high">
                <Select.ItemText>High Priority</Select.ItemText>
              </Select.Item>
              <Select.Item value="urgent">
                <Select.ItemText>Urgent</Select.ItemText>
              </Select.Item>
            </Select.Viewport>
          </Select.Content>
        </Select.Portal>
      </Select.Root>
      
      {selectedValue && (
        <Text>Selected: {selectedValue}</Text>
      )}
    </div>
  );
}
```

### With Custom Item Content
```jsx
<Select.Root>
  <Select.Trigger size="2">
    <Select.Value placeholder="Choose team member" />
    <Select.Icon>
      <ChevronDownIcon />
    </Select.Icon>
  </Select.Trigger>
  <Select.Portal>
    <Select.Content>
      <Select.Viewport>
        {teamMembers.map(member => (
          <Select.Item key={member.id} value={member.id}>
            <div className="flex items-center gap-3">
              <Avatar src={member.avatar} size="2" />
              <div>
                <Select.ItemText>{member.name}</Select.ItemText>
                <Text size="2" color="gray">{member.role}</Text>
              </div>
            </div>
            <Select.ItemIndicator>
              <CheckIcon />
            </Select.ItemIndicator>
          </Select.Item>
        ))}
      </Select.Viewport>
    </Select.Content>
  </Select.Portal>
</Select.Root>
```

### Form Integration
```jsx
function ProjectForm() {
  const { register, handleSubmit, control, formState: { errors } } = useForm();
  
  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <Text as="label" size="2" weight="medium">
          Project Type
        </Text>
        <Controller
          name="projectType"
          control={control}
          rules={{ required: "Please select a project type" }}
          render={({ field }) => (
            <Select.Root 
              value={field.value} 
              onValueChange={field.onChange}
            >
              <Select.Trigger 
                className="mt-1"
                color={errors.projectType ? "red" : "gray"}
              >
                <Select.Value placeholder="Select project type" />
                <Select.Icon>
                  <ChevronDownIcon />
                </Select.Icon>
              </Select.Trigger>
              <Select.Portal>
                <Select.Content>
                  <Select.Viewport>
                    <Select.Item value="web">
                      <Select.ItemText>Web Application</Select.ItemText>
                    </Select.Item>
                    <Select.Item value="mobile">
                      <Select.ItemText>Mobile Application</Select.ItemText>
                    </Select.Item>
                    <Select.Item value="desktop">
                      <Select.ItemText>Desktop Application</Select.ItemText>
                    </Select.Item>
                    <Select.Item value="api">
                      <Select.ItemText>API/Backend</Select.ItemText>
                    </Select.Item>
                  </Select.Viewport>
                </Select.Content>
              </Select.Portal>
            </Select.Root>
          )}
        />
        {errors.projectType && (
          <Text size="2" color="red" className="mt-1">
            {errors.projectType.message}
          </Text>
        )}
      </div>
      
      <Button type="submit">Create Project</Button>
    </form>
  );
}
```

### Size Variants
```jsx
<div className="space-y-4">
  <Select.Root>
    <Select.Trigger size="1">
      <Select.Value placeholder="Small select" />
      <Select.Icon>
        <ChevronDownIcon />
      </Select.Icon>
    </Select.Trigger>
    <Select.Portal>
      <Select.Content>
        <Select.Viewport>
          <Select.Item value="option1">
            <Select.ItemText>Option 1</Select.ItemText>
          </Select.Item>
        </Select.Viewport>
      </Select.Content>
    </Select.Portal>
  </Select.Root>
  
  <Select.Root>
    <Select.Trigger size="2">
      <Select.Value placeholder="Medium select" />
      <Select.Icon>
        <ChevronDownIcon />
      </Select.Icon>
    </Select.Trigger>
    <Select.Portal>
      <Select.Content>
        <Select.Viewport>
          <Select.Item value="option1">
            <Select.ItemText>Option 1</Select.ItemText>
          </Select.Item>
        </Select.Viewport>
      </Select.Content>
    </Select.Portal>
  </Select.Root>
  
  <Select.Root>
    <Select.Trigger size="3">
      <Select.Value placeholder="Large select" />
      <Select.Icon>
        <ChevronDownIcon />
      </Select.Icon>
    </Select.Trigger>
    <Select.Portal>
      <Select.Content>
        <Select.Viewport>
          <Select.Item value="option1">
            <Select.ItemText>Option 1</Select.ItemText>
          </Select.Item>
        </Select.Viewport>
      </Select.Content>
    </Select.Portal>
  </Select.Root>
</div>
```

## Best Practices

### Option Organization
- Group related options with labels and separators
- Order options logically (alphabetical, by frequency, by importance)
- Use clear, descriptive text for options
- Limit the number of options when possible (consider search for large lists)

### Content Guidelines
- Keep option text concise but descriptive
- Use consistent capitalization (sentence case recommended)
- Provide meaningful placeholder text
- Consider internationalization for longer option texts

### Accessibility
- Ensure all options have unique, descriptive text
- Use proper grouping and labeling
- Test with keyboard navigation
- Verify screen reader compatibility

### Performance
- Consider virtualization for very large option lists
- Implement search/filtering for lists with many options
- Use proper React keys for dynamic options
- Optimize re-renders with proper state management

## Common Patterns

### Settings Dropdown
```jsx
<Select.Root>
  <Select.Trigger>
    <Select.Value placeholder="Theme" />
    <Select.Icon>
      <ChevronDownIcon />
    </Select.Icon>
  </Select.Trigger>
  <Select.Portal>
    <Select.Content>
      <Select.Viewport>
        <Select.Item value="light">
          <div className="flex items-center gap-2">
            <SunIcon />
            <Select.ItemText>Light</Select.ItemText>
          </div>
        </Select.Item>
        <Select.Item value="dark">
          <div className="flex items-center gap-2">
            <MoonIcon />
            <Select.ItemText>Dark</Select.ItemText>
          </div>
        </Select.Item>
        <Select.Item value="system">
          <div className="flex items-center gap-2">
            <DesktopIcon />
            <Select.ItemText>System</Select.ItemText>
          </div>
        </Select.Item>
      </Select.Viewport>
    </Select.Content>
  </Select.Portal>
</Select.Root>
```

### Country/Region Selector
```jsx
<Select.Root>
  <Select.Trigger>
    <Select.Value placeholder="Select country" />
    <Select.Icon>
      <ChevronDownIcon />
    </Select.Icon>
  </Select.Trigger>
  <Select.Portal>
    <Select.Content>
      <Select.Viewport>
        <Select.Group>
          <Select.Label>Popular</Select.Label>
          <Select.Item value="us">
            <div className="flex items-center gap-2">
              <span className="text-lg">🇺🇸</span>
              <Select.ItemText>United States</Select.ItemText>
            </div>
          </Select.Item>
          <Select.Item value="ca">
            <div className="flex items-center gap-2">
              <span className="text-lg">🇨🇦</span>
              <Select.ItemText>Canada</Select.ItemText>
            </div>
          </Select.Item>
          <Select.Item value="uk">
            <div className="flex items-center gap-2">
              <span className="text-lg">🇬🇧</span>
              <Select.ItemText>United Kingdom</Select.ItemText>
            </div>
          </Select.Item>
        </Select.Group>
        <Select.Separator />
        <Select.Group>
          <Select.Label>All Countries</Select.Label>
          {/* More countries... */}
        </Select.Group>
      </Select.Viewport>
    </Select.Content>
  </Select.Portal>
</Select.Root>
```

### Status Selector
```jsx
<Select.Root>
  <Select.Trigger>
    <Select.Value placeholder="Status" />
    <Select.Icon>
      <ChevronDownIcon />
    </Select.Icon>
  </Select.Trigger>
  <Select.Portal>
    <Select.Content>
      <Select.Viewport>
        <Select.Item value="active">
          <div className="flex items-center gap-2">
            <Badge variant="soft" color="green">Active</Badge>
            <Select.ItemText>Active</Select.ItemText>
          </div>
        </Select.Item>
        <Select.Item value="inactive">
          <div className="flex items-center gap-2">
            <Badge variant="soft" color="gray">Inactive</Badge>
            <Select.ItemText>Inactive</Select.ItemText>
          </div>
        </Select.Item>
        <Select.Item value="pending">
          <div className="flex items-center gap-2">
            <Badge variant="soft" color="orange">Pending</Badge>
            <Select.ItemText>Pending</Select.ItemText>
          </div>
        </Select.Item>
        <Select.Item value="suspended">
          <div className="flex items-center gap-2">
            <Badge variant="soft" color="red">Suspended</Badge>
            <Select.ItemText>Suspended</Select.ItemText>
          </div>
        </Select.Item>
      </Select.Viewport>
    </Select.Content>
  </Select.Portal>
</Select.Root>
```

### Filter Select
```jsx
function FilterSelect({ label, options, value, onChange }) {
  return (
    <div>
      <Text size="2" weight="medium" className="mb-2">
        {label}
      </Text>
      <Select.Root value={value} onValueChange={onChange}>
        <Select.Trigger size="1">
          <Select.Value placeholder={`All ${label.toLowerCase()}`} />
          <Select.Icon>
            <ChevronDownIcon />
          </Select.Icon>
        </Select.Trigger>
        <Select.Portal>
          <Select.Content>
            <Select.Viewport>
              <Select.Item value="">
                <Select.ItemText>All {label.toLowerCase()}</Select.ItemText>
              </Select.Item>
              <Select.Separator />
              {options.map(option => (
                <Select.Item key={option.value} value={option.value}>
                  <Select.ItemText>{option.label}</Select.ItemText>
                </Select.Item>
              ))}
            </Select.Viewport>
          </Select.Content>
        </Select.Portal>
      </Select.Root>
    </div>
  );
}
```

## Accessibility Considerations

### Keyboard Navigation
- Arrow keys navigate through options
- Enter/Space selects the focused option
- Escape closes the dropdown
- Home/End jump to first/last option
- Type-ahead search for quick selection

### Screen Readers
- Proper ARIA roles and relationships
- Selected state is announced correctly
- Group labels provide context
- Option count and position information
- Changes are announced appropriately

### Visual Accessibility
- Sufficient color contrast for all states
- Clear focus indicators on all interactive elements
- Consistent visual hierarchy
- Support for high contrast modes

## Performance Considerations

### Large Option Lists
- Consider virtualization for 100+ options
- Implement search/filtering functionality
- Use proper React keys for dynamic options
- Consider lazy loading for very large datasets

### Optimization Techniques
- Memoize expensive option calculations
- Use useCallback for event handlers
- Avoid unnecessary re-renders in option components
- Consider using uncontrolled components when appropriate