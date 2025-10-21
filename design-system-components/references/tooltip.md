# Tooltip Reference

## Overview
A floating information component that displays helpful text when users hover or focus on an element. Tooltip provides contextual information without cluttering the interface, with smart positioning and accessibility features.

## Key Features
- Smart positioning with collision detection
- Keyboard navigation and accessibility support
- Customizable delays and timing
- Rich content support beyond plain text
- Multiple size variants
- Portal rendering for proper layering
- Responsive behavior across devices
- Optional arrow indicator

## API Reference

### Tooltip.Root
Container component that manages tooltip state and interactions.

**Props:**
- `open`: boolean - Controlled open state
- `defaultOpen`: boolean - Default open state for uncontrolled usage
- `onOpenChange`: (open: boolean) => void - Callback when tooltip opens/closes
- `delayDuration`: number (default: 700) - Delay before tooltip appears (ms)
- `skipDelayDuration`: number (default: 300) - Skip delay when moving between tooltips (ms)
- `disableHoverableContent`: boolean (default: false) - Prevent tooltip from staying open when hovered

### Tooltip.Trigger
Element that triggers the tooltip when hovered or focused.

**Props:**
- `asChild`: boolean (default: false) - Merge props onto direct child
- Standard HTML element props when not using `asChild`

### Tooltip.Portal
Portal component for rendering tooltip outside DOM tree.

**Props:**
- `container`: HTMLElement - Custom container for portal

### Tooltip.Content
Main tooltip content with positioning and styling.

**Props:**
- `side`: "top" | "right" | "bottom" | "left" (default: "top") - Preferred side
- `sideOffset`: number (default: 0) - Distance from trigger
- `align`: "start" | "center" | "end" (default: "center") - Alignment relative to trigger
- `alignOffset`: number (default: 0) - Alignment offset
- `avoidCollisions`: boolean (default: true) - Avoid viewport collisions
- `collisionBoundary`: Element | Element[] - Collision boundary elements
- `collisionPadding`: number (default: 0) - Padding for collision detection
- `sticky`: "partial" | "always" - Sticky positioning behavior
- `hideWhenDetached`: boolean (default: false) - Hide when trigger is not visible
- `forceMount`: boolean - Always render content
- `size`: "1" | "2" (default: "1") - Tooltip size variant

### Tooltip.Arrow
Optional arrow pointing to the trigger element.

**Props:**
- `width`: number (default: 10) - Arrow width
- `height`: number (default: 5) - Arrow height

**Size Specifications:**
| Size | Max Width | Padding | Font Size |
|------|-----------|---------|-----------|
| 1    | 200px     | 8px 12px| 12px      |
| 2    | 300px     | 12px 16px| 14px     |

## Usage Examples

### Basic Tooltip
```jsx
<Tooltip.Root>
  <Tooltip.Trigger>
    <Button variant="ghost">
      <QuestionMarkCircledIcon />
    </Button>
  </Tooltip.Trigger>
  <Tooltip.Portal>
    <Tooltip.Content>
      This is a helpful tooltip
      <Tooltip.Arrow />
    </Tooltip.Content>
  </Tooltip.Portal>
</Tooltip.Root>
```

### Icon with Tooltip
```jsx
<Tooltip.Root>
  <Tooltip.Trigger>
    <Button variant="ghost" size="1">
      <InfoCircledIcon />
    </Button>
  </Tooltip.Trigger>
  <Tooltip.Portal>
    <Tooltip.Content side="bottom">
      Additional information about this feature
    </Tooltip.Content>
  </Tooltip.Portal>
</Tooltip.Root>
```

### Tooltip with Rich Content
```jsx
<Tooltip.Root>
  <Tooltip.Trigger>
    <Badge color="blue">Pro Feature</Badge>
  </Tooltip.Trigger>
  <Tooltip.Portal>
    <Tooltip.Content size="2">
      <div className="space-y-2">
        <Text weight="medium">Pro Feature</Text>
        <Text size="2" color="gray">
          This feature is available in the Pro plan. 
          Upgrade to unlock advanced functionality.
        </Text>
        <div className="flex gap-2 mt-3">
          <Button size="1">Learn More</Button>
          <Button size="1" variant="soft">Upgrade</Button>
        </div>
      </div>
    </Tooltip.Content>
  </Tooltip.Portal>
</Tooltip.Root>
```

### Form Field Help
```jsx
function FormFieldWithHelp({ label, children, helpText }) {
  return (
    <div>
      <div className="flex items-center gap-2 mb-1">
        <Text as="label" size="2" weight="medium">
          {label}
        </Text>
        <Tooltip.Root>
          <Tooltip.Trigger>
            <Button variant="ghost" size="1">
              <QuestionMarkCircledIcon />
            </Button>
          </Tooltip.Trigger>
          <Tooltip.Portal>
            <Tooltip.Content>
              {helpText}
            </Tooltip.Content>
          </Tooltip.Portal>
        </Tooltip.Root>
      </div>
      {children}
    </div>
  );
}
```

### Truncated Text Tooltip
```jsx
function TruncatedText({ children, maxLength = 50 }) {
  const shouldTruncate = children.length > maxLength;
  const displayText = shouldTruncate 
    ? `${children.substring(0, maxLength)}...` 
    : children;
  
  if (!shouldTruncate) {
    return <Text>{children}</Text>;
  }
  
  return (
    <Tooltip.Root>
      <Tooltip.Trigger asChild>
        <Text className="cursor-help">{displayText}</Text>
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content>
          {children}
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  );
}
```

### Status Indicator Tooltip
```jsx
function StatusIndicator({ status, timestamp, details }) {
  const statusConfig = {
    online: { color: 'green', icon: CheckCircledIcon, text: 'Online' },
    away: { color: 'yellow', icon: ClockIcon, text: 'Away' },
    offline: { color: 'gray', icon: CrossCircledIcon, text: 'Offline' }
  };
  
  const config = statusConfig[status];
  const Icon = config.icon;
  
  return (
    <Tooltip.Root>
      <Tooltip.Trigger>
        <div className="flex items-center gap-2 cursor-help">
          <Icon className={`text-${config.color}-500`} />
          <Text size="2">{config.text}</Text>
        </div>
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content>
          <div className="space-y-1">
            <Text weight="medium">{config.text}</Text>
            <Text size="2" color="gray">
              Last seen: {timestamp}
            </Text>
            {details && (
              <Text size="2" color="gray">
                {details}
              </Text>
            )}
          </div>
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  );
}
```

### Interactive Tooltip
```jsx
<Tooltip.Root delayDuration={200}>
  <Tooltip.Trigger>
    <Button variant="soft">
      <Share1Icon />
      Share
    </Button>
  </Tooltip.Trigger>
  <Tooltip.Portal>
    <Tooltip.Content size="2" sideOffset={8}>
      <div className="space-y-3">
        <Text weight="medium">Share this item</Text>
        <div className="flex gap-2">
          <Button size="1" variant="soft">
            <LinkIcon />
            Copy Link
          </Button>
          <Button size="1" variant="soft">
            <EnvelopeClosedIcon />
            Email
          </Button>
        </div>
      </div>
    </Tooltip.Content>
  </Tooltip.Portal>
</Tooltip.Root>
```

### Keyboard Shortcut Tooltip
```jsx
<Tooltip.Root>
  <Tooltip.Trigger>
    <Button>
      <MagnifyingGlassIcon />
      Search
    </Button>
  </Tooltip.Trigger>
  <Tooltip.Portal>
    <Tooltip.Content>
      <div className="flex items-center gap-2">
        <span>Search</span>
        <Badge variant="soft" size="1">⌘K</Badge>
      </div>
    </Tooltip.Content>
  </Tooltip.Portal>
</Tooltip.Root>
```

## Best Practices

### Content Guidelines
- Keep tooltip content concise and helpful
- Use clear, actionable language
- Avoid redundant information already visible
- Provide context that enhances understanding

### Timing and Behavior
- Use appropriate delay durations for the context
- Shorter delays for frequently used tooltips
- Longer delays for less critical information
- Consider skipDelayDuration for tooltip groups

### Positioning
- Choose sides that don't obscure important content
- Test positioning across different screen sizes
- Use collision detection to prevent clipping
- Consider reading direction and layout flow

### Accessibility
- Ensure tooltips don't interfere with keyboard navigation
- Provide alternative ways to access tooltip information
- Test with screen readers and assistive technologies
- Use semantic markup for rich tooltip content

## Common Patterns

### Help Icon Pattern
```jsx
function HelpTooltip({ children }) {
  return (
    <Tooltip.Root>
      <Tooltip.Trigger>
        <Button variant="ghost" size="1" className="text-gray-400 hover:text-gray-600">
          <QuestionMarkCircledIcon />
        </Button>
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content>
          {children}
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  );
}
```

### Disabled Button Explanation
```jsx
function DisabledButtonWithTooltip({ disabled, disabledReason, children, ...props }) {
  const button = (
    <Button disabled={disabled} {...props}>
      {children}
    </Button>
  );
  
  if (!disabled || !disabledReason) {
    return button;
  }
  
  return (
    <Tooltip.Root>
      <Tooltip.Trigger asChild>
        {button}
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content>
          {disabledReason}
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  );
}
```

### Feature Preview Tooltip
```jsx
function FeaturePreviewTooltip({ feature, children }) {
  return (
    <Tooltip.Root delayDuration={300}>
      <Tooltip.Trigger asChild>
        {children}
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content size="2">
          <div className="space-y-2">
            <Text weight="medium">{feature.name}</Text>
            <Text size="2" color="gray">
              {feature.description}
            </Text>
            {feature.isNew && (
              <Badge size="1" color="purple">New</Badge>
            )}
          </div>
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  );
}
```

### Data Visualization Tooltip
```jsx
function ChartTooltip({ data, children }) {
  return (
    <Tooltip.Root delayDuration={100}>
      <Tooltip.Trigger asChild>
        {children}
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content>
          <div className="space-y-1">
            <Text weight="medium">{data.label}</Text>
            <Text size="2">Value: {data.value}</Text>
            <Text size="2" color="gray">
              {data.date}
            </Text>
          </div>
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  );
}
```

### Navigation Item Tooltip
```jsx
function NavItemWithTooltip({ icon: Icon, label, collapsed }) {
  const content = (
    <div className="flex items-center gap-3 p-2 hover:bg-gray-100 rounded-lg">
      <Icon />
      {!collapsed && <Text>{label}</Text>}
    </div>
  );
  
  if (!collapsed) {
    return content;
  }
  
  return (
    <Tooltip.Root>
      <Tooltip.Trigger asChild>
        {content}
      </Tooltip.Trigger>
      <Tooltip.Portal>
        <Tooltip.Content side="right">
          {label}
        </Tooltip.Content>
      </Tooltip.Portal>
    </Tooltip.Root>
  );
}
```

## Accessibility Considerations

### Keyboard Navigation
- Tooltips appear on focus for keyboard users
- Escape key closes tooltips
- Focus remains on trigger element
- Tab key moves to next focusable element

### Screen Readers
- Tooltip content is properly associated with trigger
- ARIA attributes provide semantic relationships
- Content is announced when tooltip appears
- Alternative access methods for critical information

### Touch Devices
- Consider tap behavior for mobile devices
- Provide alternative ways to access information
- Avoid relying solely on hover states
- Test touch interactions thoroughly

### Visual Accessibility
- Sufficient contrast between tooltip and background
- Clear visual separation from surrounding content
- Readable text sizes and spacing
- Consider motion sensitivity settings

## Performance Considerations

### Rendering Optimization
- Use portal rendering to avoid stacking issues
- Implement proper cleanup on component unmount
- Consider lazy loading for complex tooltip content
- Optimize re-renders with proper memoization

### Timing Management
- Use appropriate delays to balance UX and performance
- Implement proper debouncing for rapid interactions
- Clean up timers and event listeners
- Handle edge cases in timing logic

### Content Loading
- Avoid heavy computations in tooltip content
- Consider caching for frequently accessed tooltips
- Use efficient data structures for tooltip data
- Implement proper error boundaries for tooltip content

### Memory Management
- Properly clean up event listeners
- Avoid memory leaks in tooltip state management
- Use weak references where appropriate
- Monitor memory usage in tooltip-heavy applications