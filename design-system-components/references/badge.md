# Badge Reference

## Overview
A compact component used to display status, categories, counts, or labels. Badges are designed to be visually distinct while remaining unobtrusive, perfect for indicating states, counts, or categorizing content.

## Key Features
- Multiple visual variants (solid, soft, surface, outline)
- Full color palette support with semantic meaning
- Two size options for different contexts
- High contrast mode for accessibility
- Radius customization options
- Optimal typography and spacing

## API Reference

### Badge
Displays a small piece of information with styled background and text.

**Props:**
- `variant`: "solid" | "soft" | "surface" | "outline" (default: "soft") - Visual styling variant
- `color`: "gray" | "gold" | "bronze" | "brown" | "yellow" | "amber" | "orange" | "tomato" | "red" | "ruby" | "crimson" | "pink" | "plum" | "purple" | "violet" | "iris" | "indigo" | "blue" | "cyan" | "teal" | "jade" | "green" | "grass" | "lime" | "mint" | "sky" (default: "gray") - Badge color theme
- `size`: "1" | "2" (default: "1") - Badge size
- `highContrast`: boolean (default: false) - Increases contrast for better visibility
- `radius`: "none" | "small" | "medium" | "large" | "full" - Border radius override

**Size Specifications:**
| Size | Height | Padding | Font Size | Font Weight |
|------|--------|---------|-----------|-------------|
| 1    | 20px   | 0 6px   | 11px      | 500         |
| 2    | 24px   | 0 8px   | 12px      | 500         |

## Usage Examples

### Basic Badges
```jsx
<Badge>Default</Badge>
<Badge variant="solid" color="blue">Active</Badge>
<Badge variant="soft" color="green">Success</Badge>
<Badge variant="outline" color="orange">Warning</Badge>
```

### Status Indicators
```jsx
<Badge color="green">Online</Badge>
<Badge color="yellow">Away</Badge>
<Badge color="red">Offline</Badge>
<Badge color="gray">Unknown</Badge>
```

### Sizes and Contrast
```jsx
<Badge size="1">Small Badge</Badge>
<Badge size="2">Large Badge</Badge>
<Badge highContrast color="purple">High Contrast</Badge>
```

### Count Badges
```jsx
<div className="relative inline-block">
  <Button variant="ghost">
    <BellIcon />
  </Button>
  <Badge 
    size="1" 
    variant="solid" 
    color="red"
    className="absolute -top-1 -right-1 min-w-[20px] text-center"
  >
    3
  </Badge>
</div>
```

### Category Labels
```jsx
<div className="flex gap-2">
  <Badge color="blue">Frontend</Badge>
  <Badge color="green">Backend</Badge>
  <Badge color="purple">Design</Badge>
  <Badge color="orange">DevOps</Badge>
</div>
```

### With Content
```jsx
<div className="flex items-center gap-2">
  <Text>User Status:</Text>
  <Badge variant="solid" color="green">
    <DotFilledIcon />
    Active
  </Badge>
</div>
```

## Best Practices

### Variant Selection
- **Solid**: High priority status, counts, critical information
- **Soft**: General status indicators, categories (most common)
- **Surface**: Subtle labels, blends with background
- **Outline**: Clear boundaries, alternative to soft

### Color Usage
- **Red**: Errors, critical alerts, urgent status
- **Green**: Success, active, approved status
- **Yellow/Orange**: Warnings, pending status
- **Blue**: Information, neutral status
- **Purple**: Brand-related status
- **Gray**: Inactive, disabled, default state

### Content Guidelines
- Keep text concise (1-3 words ideal)
- Use consistent terminology across the application
- Consider internationalization for longer languages
- Use sentence case rather than all caps

### Sizing Guidelines
- **Size 1**: Default for most use cases, inline with text
- **Size 2**: When badge needs more prominence or contains longer text

## Common Patterns

### Status with Dot Indicator
```jsx
<Badge variant="soft" color="green">
  <DotFilledIcon />
  Connected
</Badge>
```

### Priority Levels
```jsx
<Badge variant="solid" color="red">High</Badge>
<Badge variant="soft" color="orange">Medium</Badge>
<Badge variant="surface" color="gray">Low</Badge>
```

### Tag System
```jsx
<div className="flex flex-wrap gap-1">
  <Badge color="blue">React</Badge>
  <Badge color="green">TypeScript</Badge>
  <Badge color="purple">GraphQL</Badge>
  <Badge color="orange">AWS</Badge>
</div>
```

### Notification Count
```jsx
function NotificationBadge({ count }) {
  if (count === 0) return null;
  
  return (
    <Badge variant="solid" color="red" size="1">
      {count > 99 ? "99+" : count}
    </Badge>
  );
}
```

### Feature Flags
```jsx
<div className="flex items-center gap-2">
  <Text>Feature XYZ</Text>
  <Badge 
    variant={enabled ? "soft" : "surface"} 
    color={enabled ? "green" : "gray"}
  >
    {enabled ? "Enabled" : "Disabled"}
  </Badge>
</div>
```

### User Roles
```jsx
<div className="flex items-center gap-2">
  <Avatar src={user.avatar} />
  <div>
    <Text weight="medium">{user.name}</Text>
    <Badge size="1" color="purple">
      {user.role}
    </Badge>
  </div>
</div>
```

## Accessibility Considerations

### Screen Readers
- Ensure badge content is meaningful when read aloud
- Consider using `aria-label` for icon-only badges
- Use semantic colors that convey meaning beyond color alone

### Visual Accessibility
- High contrast mode available via `highContrast` prop
- Sufficient color contrast in all variants and colors
- Don't rely solely on color to convey information

### Context
- Provide sufficient context around badges
- Consider how badges read in screen readers
- Ensure badges enhance rather than replace clear text

## Integration Patterns

### With Tables
```jsx
<Table.Row>
  <Table.Cell>{user.name}</Table.Cell>
  <Table.Cell>
    <Badge 
      color={user.status === 'active' ? 'green' : 'gray'}
    >
      {user.status}
    </Badge>
  </Table.Cell>
</Table.Row>
```

### With Cards
```jsx
<Card>
  <div className="flex justify-between items-start">
    <Heading size="3">Project Title</Heading>
    <Badge color="blue">In Progress</Badge>
  </div>
  <Text>Project description...</Text>
</Card>
```

### With Lists
```jsx
<div className="space-y-2">
  {items.map(item => (
    <div key={item.id} className="flex justify-between items-center">
      <Text>{item.name}</Text>
      <Badge color="green">{item.count}</Badge>
    </div>
  ))}
</div>
```