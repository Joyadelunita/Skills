# Callout Reference

## Overview
An informational component that draws attention to important content with distinct styling. Callout provides a structured way to communicate messages, alerts, tips, and warnings while maintaining visual hierarchy and accessibility.

## Key Features
- Multiple semantic variants (info, success, warning, error)
- Customizable color themes and styling
- Multiple size options for different contexts
- Icon support for visual reinforcement
- Rich content support beyond plain text
- High contrast mode for accessibility
- Flexible layout and content structure
- Optional root element customization

## API Reference

### Callout.Root
Container component that wraps the entire callout structure.

**Props:**
- `size`: "1" | "2" | "3" (default: "2") - Controls padding and spacing
- `variant`: "surface" | "soft" | "outline" (default: "soft") - Visual styling variant
- `color`: "gray" | "gold" | "bronze" | "brown" | "yellow" | "amber" | "orange" | "tomato" | "red" | "ruby" | "crimson" | "pink" | "plum" | "purple" | "violet" | "iris" | "indigo" | "blue" | "cyan" | "teal" | "jade" | "green" | "grass" | "lime" | "mint" | "sky" (default: "gray") - Color theme
- `highContrast`: boolean (default: false) - Increases contrast for better visibility
- Standard HTML div props

### Callout.Icon
Icon container with proper sizing and positioning.

**Props:**
- Standard HTML span props
- Automatically sizes based on parent Callout size

### Callout.Text
Text content with appropriate styling and typography.

**Props:**
- Standard HTML div props
- Inherits typography from parent Callout size

**Size Specifications:**
| Size | Padding | Font Size | Icon Size |
|------|---------|-----------|-----------|
| 1    | 8px 12px| 12px      | 16px      |
| 2    | 12px 16px| 14px     | 18px      |
| 3    | 16px 20px| 16px     | 20px      |

## Usage Examples

### Basic Callouts
```jsx
<Callout.Root>
  <Callout.Text>
    This is a basic informational callout with default styling.
  </Callout.Text>
</Callout.Root>
```

### With Icons
```jsx
<Callout.Root color="blue">
  <Callout.Icon>
    <InfoCircledIcon />
  </Callout.Icon>
  <Callout.Text>
    This is an informational message with an icon.
  </Callout.Text>
</Callout.Root>

<Callout.Root color="green">
  <Callout.Icon>
    <CheckCircledIcon />
  </Callout.Icon>
  <Callout.Text>
    Your changes have been saved successfully.
  </Callout.Text>
</Callout.Root>

<Callout.Root color="red">
  <Callout.Icon>
    <ExclamationTriangleIcon />
  </Callout.Icon>
  <Callout.Text>
    There was an error processing your request.
  </Callout.Text>
</Callout.Root>
```

### Different Sizes and Variants
```jsx
<div className="space-y-4">
  <Callout.Root size="1" variant="soft" color="blue">
    <Callout.Text>Small callout with soft variant</Callout.Text>
  </Callout.Root>
  
  <Callout.Root size="2" variant="surface" color="green">
    <Callout.Icon>
      <CheckCircledIcon />
    </Callout.Icon>
    <Callout.Text>Medium callout with surface variant</Callout.Text>
  </Callout.Root>
  
  <Callout.Root size="3" variant="outline" color="orange">
    <Callout.Icon>
      <ExclamationTriangleIcon />
    </Callout.Icon>
    <Callout.Text>Large callout with outline variant</Callout.Text>
  </Callout.Root>
</div>
```

### Rich Content Callouts
```jsx
<Callout.Root color="purple" size="3">
  <Callout.Icon>
    <RocketIcon />
  </Callout.Icon>
  <Callout.Text>
    <div>
      <Text weight="medium" className="block mb-2">
        New Feature Available
      </Text>
      <Text size="2" color="gray" className="block mb-3">
        We've just released a powerful new dashboard feature. 
        Check it out and let us know what you think!
      </Text>
      <Button size="2">
        Learn More
      </Button>
    </div>
  </Callout.Text>
</Callout.Root>
```

### Status Messages
```jsx
function StatusCallouts() {
  return (
    <div className="space-y-3">
      <Callout.Root color="blue">
        <Callout.Icon>
          <InfoCircledIcon />
        </Callout.Icon>
        <Callout.Text>
          Your account verification is in progress. 
          You'll receive an email once it's complete.
        </Callout.Text>
      </Callout.Root>
      
      <Callout.Root color="green">
        <Callout.Icon>
          <CheckCircledIcon />
        </Callout.Icon>
        <Callout.Text>
          Payment processed successfully. Your subscription is now active.
        </Callout.Text>
      </Callout.Root>
      
      <Callout.Root color="orange">
        <Callout.Icon>
          <ExclamationTriangleIcon />
        </Callout.Icon>
        <Callout.Text>
          Your free trial expires in 3 days. 
          Upgrade now to continue using all features.
        </Callout.Text>
      </Callout.Root>
      
      <Callout.Root color="red">
        <Callout.Icon>
          <CrossCircledIcon />
        </Callout.Icon>
        <Callout.Text>
          Failed to sync your data. Please check your connection and try again.
        </Callout.Text>
      </Callout.Root>
    </div>
  );
}
```

### Form Validation Messages
```jsx
function FormWithCallouts() {
  const [errors, setErrors] = useState([]);
  
  return (
    <div className="space-y-4">
      {errors.length > 0 && (
        <Callout.Root color="red" variant="soft">
          <Callout.Icon>
            <ExclamationTriangleIcon />
          </Callout.Icon>
          <Callout.Text>
            <div>
              <Text weight="medium" className="block mb-2">
                Please fix the following errors:
              </Text>
              <ul className="list-disc list-inside space-y-1">
                {errors.map((error, index) => (
                  <li key={index}>
                    <Text size="2">{error}</Text>
                  </li>
                ))}
              </ul>
            </div>
          </Callout.Text>
        </Callout.Root>
      )}
      
      <form className="space-y-3">
        <TextField.Root>
          <TextField.Input placeholder="Email address" />
        </TextField.Root>
        <TextField.Root>
          <TextField.Input type="password" placeholder="Password" />
        </TextField.Root>
        <Button type="submit">Sign In</Button>
      </form>
    </div>
  );
}
```

### Dismissible Callout
```jsx
function DismissibleCallout({ message, type = "info", onDismiss }) {
  const [isVisible, setIsVisible] = useState(true);
  
  if (!isVisible) return null;
  
  const handleDismiss = () => {
    setIsVisible(false);
    onDismiss?.();
  };
  
  const config = {
    info: { color: "blue", icon: InfoCircledIcon },
    success: { color: "green", icon: CheckCircledIcon },
    warning: { color: "orange", icon: ExclamationTriangleIcon },
    error: { color: "red", icon: CrossCircledIcon }
  };
  
  const { color, icon: Icon } = config[type];
  
  return (
    <Callout.Root color={color}>
      <Callout.Icon>
        <Icon />
      </Callout.Icon>
      <Callout.Text className="flex-1">
        {message}
      </Callout.Text>
      <Button 
        variant="ghost" 
        size="1"
        onClick={handleDismiss}
        className="ml-2"
      >
        <Cross2Icon />
      </Button>
    </Callout.Root>
  );
}
```

### Feature Announcement
```jsx
<Callout.Root color="purple" size="3" variant="soft">
  <Callout.Icon>
    <MagicWandIcon />
  </Callout.Icon>
  <Callout.Text>
    <div className="flex items-start justify-between">
      <div>
        <Text weight="medium" className="block mb-1">
          ✨ Introducing Smart Analytics
        </Text>
        <Text size="2" color="gray" className="block mb-3">
          Get AI-powered insights about your data with our new analytics engine. 
          See patterns and trends you've never noticed before.
        </Text>
        <div className="flex gap-2">
          <Button size="2">
            Try Now
          </Button>
          <Button size="2" variant="soft">
            Learn More
          </Button>
        </div>
      </div>
      <Badge color="purple">New</Badge>
    </div>
  </Callout.Text>
</Callout.Root>
```

### Tips and Help
```jsx
<Callout.Root color="blue" variant="surface">
  <Callout.Icon>
    <LightbulbIcon />
  </Callout.Icon>
  <Callout.Text>
    <div>
      <Text weight="medium" className="block mb-1">
        Pro Tip
      </Text>
      <Text size="2">
        You can use keyboard shortcuts to navigate faster. 
        Press <kbd className="px-1 py-0.5 bg-gray-200 rounded text-xs">⌘K</kbd> to 
        open the command palette.
      </Text>
    </div>
  </Callout.Text>
</Callout.Root>
```

## Best Practices

### Content Guidelines
- Use clear, concise language that explains the situation
- Provide actionable information when possible
- Match the tone to the message type (urgent, informative, positive)
- Include next steps or resolution paths for errors

### Color Usage
- **Blue**: General information, tips, neutral notifications
- **Green**: Success states, confirmations, positive feedback
- **Orange**: Warnings, cautions, non-critical issues
- **Red**: Errors, failures, critical issues requiring attention
- **Purple**: New features, announcements, special content

### Variant Selection
- **Soft**: Default choice, good balance of visibility and subtlety
- **Surface**: More subtle, blends well with page background
- **Outline**: Clear boundaries, good for forms and defined sections

### Icon Guidelines
- Use icons that clearly represent the message type
- Maintain consistency in icon choices across the application
- Consider cultural differences in icon interpretation
- Ensure icons are not the sole method of conveying meaning

## Common Patterns

### Alert Banner
```jsx
function AlertBanner({ type, children, actions }) {
  const config = {
    info: { color: "blue", icon: InfoCircledIcon },
    success: { color: "green", icon: CheckCircledIcon },
    warning: { color: "orange", icon: ExclamationTriangleIcon },
    error: { color: "red", icon: CrossCircledIcon }
  };
  
  const { color, icon: Icon } = config[type];
  
  return (
    <Callout.Root color={color} size="2">
      <Callout.Icon>
        <Icon />
      </Callout.Icon>
      <Callout.Text className="flex-1">
        {children}
      </Callout.Text>
      {actions && (
        <div className="flex gap-2 ml-4">
          {actions}
        </div>
      )}
    </Callout.Root>
  );
}
```

### Maintenance Notice
```jsx
<Callout.Root color="orange" size="2">
  <Callout.Icon>
    <ClockIcon />
  </Callout.Icon>
  <Callout.Text>
    <div>
      <Text weight="medium" className="block mb-1">
        Scheduled Maintenance
      </Text>
      <Text size="2">
        We'll be performing system maintenance on Sunday, March 15th from 
        2:00 AM - 4:00 AM EST. Some services may be temporarily unavailable.
      </Text>
    </div>
  </Callout.Text>
</Callout.Root>
```

### Loading State Message
```jsx
function LoadingCallout({ message }) {
  return (
    <Callout.Root color="blue" variant="soft">
      <Callout.Icon>
        <div className="animate-spin">
          <UpdateIcon />
        </div>
      </Callout.Icon>
      <Callout.Text>
        {message || "Processing your request..."}
      </Callout.Text>
    </Callout.Root>
  );
}
```

### Security Notice
```jsx
<Callout.Root color="red" highContrast>
  <Callout.Icon>
    <ShieldIcon />
  </Callout.Icon>
  <Callout.Text>
    <div>
      <Text weight="medium" className="block mb-2">
        Security Alert
      </Text>
      <Text size="2" className="block mb-3">
        We detected a login from a new device. If this wasn't you, 
        please secure your account immediately.
      </Text>
      <div className="flex gap-2">
        <Button size="2" color="red">
          Secure Account
        </Button>
        <Button size="2" variant="soft">
          This Was Me
        </Button>
      </div>
    </div>
  </Callout.Text>
</Callout.Root>
```

## Accessibility Considerations

### Screen Readers
- Icons are complemented by descriptive text
- Important information is not conveyed by color alone
- Proper semantic markup for different message types
- Clear indication of urgency and required actions

### Visual Accessibility
- High contrast mode available for better visibility
- Sufficient color contrast in all variants and colors
- Icons and text work together to convey meaning
- Clear visual hierarchy within callout content

### Keyboard Navigation
- Interactive elements within callouts are keyboard accessible
- Proper focus management for dismiss buttons
- Logical tab order through callout content
- Support for standard keyboard interactions

### Content Structure
- Use proper heading hierarchy when needed
- Provide clear action paths for resolving issues
- Include alternative access methods for critical information
- Consider reading patterns and information priority

## Performance Considerations

### Rendering Optimization
- Use appropriate variants based on frequency of appearance
- Implement proper cleanup for dismissible callouts
- Consider lazy loading for callouts with rich content
- Optimize re-renders with proper memoization

### Content Loading
- Avoid heavy computations within callout content
- Consider caching for frequently displayed messages
- Use efficient data structures for callout state
- Implement proper error boundaries

### Animation and Transitions
- Use smooth transitions for dismissible callouts
- Respect user motion preferences
- Optimize animations for performance
- Provide immediate feedback for user actions

### State Management
- Properly manage callout visibility state
- Clean up event listeners and timers
- Use efficient patterns for multiple callouts
- Consider persistence needs for different callout types