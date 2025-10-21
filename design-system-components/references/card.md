# Card Reference

## Overview
A flexible container component that groups related content and actions in a structured layout. Cards provide a clean, organized way to present information with consistent spacing, elevation, and interactive states.

## Key Features
- Clean, structured content container
- Multiple size variants for different contexts
- Interactive states (hover, focus, active)
- Flexible content composition
- Accessibility support for interactive cards
- Consistent spacing and elevation

## API Reference

### Card
A container component that wraps content with card styling.

**Props:**
- `size`: "1" | "2" | "3" | "4" | "5" (default: "1") - Controls padding and spacing
- `variant`: "surface" | "classic" | "ghost" (default: "surface") - Visual styling variant
- `asChild`: boolean (default: false) - Merge props onto direct child
- `hover`: boolean (default: false) - Enables hover state styling
- Standard HTML div props when not using `asChild`

**Size Specifications:**
| Size | Padding |
|------|---------|
| 1    | 12px    |
| 2    | 16px    |
| 3    | 20px    |
| 4    | 24px    |
| 5    | 32px    |

### Card Variants
- **Surface**: Default card with subtle background and border
- **Classic**: Traditional card with more pronounced border and shadow
- **Ghost**: Minimal styling, transparent background

## Usage Examples

### Basic Card
```jsx
<Card>
  <Heading size="3">Card Title</Heading>
  <Text>This is the card content area where you can place any components or text.</Text>
</Card>
```

### Different Sizes
```jsx
<Card size="1">Compact card with minimal padding</Card>
<Card size="3">Standard card with comfortable padding</Card>
<Card size="5">Spacious card with generous padding</Card>
```

### Interactive Card
```jsx
<Card asChild>
  <button 
    className="text-left w-full cursor-pointer hover:bg-gray-50"
    onClick={handleCardClick}
  >
    <div className="flex items-center gap-3">
      <Avatar src={user.avatar} />
      <div>
        <Text weight="medium">{user.name}</Text>
        <Text size="2" color="gray">{user.email}</Text>
      </div>
    </div>
  </button>
</Card>
```

### Card with Actions
```jsx
<Card size="3">
  <div className="flex justify-between items-start">
    <div>
      <Heading size="3">Project Alpha</Heading>
      <Text size="2" color="gray">Created 2 days ago</Text>
    </div>
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>
        <Button variant="ghost" size="1">
          <DotsHorizontalIcon />
        </Button>
      </DropdownMenu.Trigger>
      <DropdownMenu.Content>
        <DropdownMenu.Item>Edit</DropdownMenu.Item>
        <DropdownMenu.Item>Share</DropdownMenu.Item>
        <DropdownMenu.Item color="red">Delete</DropdownMenu.Item>
      </DropdownMenu.Content>
    </DropdownMenu.Root>
  </div>
  <Text>Project description and details go here.</Text>
  <div className="flex gap-2 mt-4">
    <Button size="2">View Details</Button>
    <Button size="2" variant="soft">Edit</Button>
  </div>
</Card>
```

### Information Card
```jsx
<Card size="2" variant="classic">
  <div className="flex items-start gap-3">
    <div className="p-2 bg-blue-100 rounded-lg">
      <InfoCircledIcon className="text-blue-600" />
    </div>
    <div>
      <Heading size="2">Important Notice</Heading>
      <Text size="2">
        Your account will be automatically upgraded on the next billing cycle.
      </Text>
    </div>
  </div>
</Card>
```

### Card Grid
```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {projects.map(project => (
    <Card key={project.id} size="3" hover>
      <div className="flex items-center gap-2 mb-3">
        <Badge color="blue">{project.status}</Badge>
        <Text size="1" color="gray">{project.updated}</Text>
      </div>
      <Heading size="3">{project.name}</Heading>
      <Text size="2" color="gray" className="line-clamp-2">
        {project.description}
      </Text>
      <div className="flex justify-between items-center mt-4">
        <div className="flex -space-x-2">
          {project.members.map(member => (
            <Avatar key={member.id} src={member.avatar} size="1" />
          ))}
        </div>
        <Button size="1" variant="soft">
          View Project
        </Button>
      </div>
    </Card>
  ))}
</div>
```

## Best Practices

### Content Organization
- Group related information logically within cards
- Use consistent spacing between elements
- Maintain clear visual hierarchy with headings and text sizes
- Limit content to what's essential for the card's purpose

### Sizing Guidelines
- **Size 1-2**: Compact information, list items, simple content
- **Size 3**: Standard cards with moderate content
- **Size 4-5**: Detailed content, forms, complex layouts

### Interactive Behavior
- Use `hover` prop for cards that are clickable but not buttons
- Use `asChild` with button/link elements for semantic correctness
- Provide clear visual feedback for interactive states
- Ensure adequate touch targets on mobile devices

### Visual Hierarchy
- Lead with the most important information
- Use typography scales appropriately (Heading for titles, Text for content)
- Group related actions together
- Maintain consistent spacing patterns

## Common Patterns

### Profile Card
```jsx
<Card size="4">
  <div className="flex items-start gap-4">
    <Avatar size="5" src={user.avatar} fallback={user.name} />
    <div className="flex-1">
      <div className="flex justify-between items-start">
        <div>
          <Heading size="4">{user.name}</Heading>
          <Text color="gray">{user.title}</Text>
        </div>
        <Badge color="green">Online</Badge>
      </div>
      <Text size="2" className="mt-2">
        {user.bio}
      </Text>
      <div className="flex gap-2 mt-4">
        <Button size="2">Message</Button>
        <Button size="2" variant="soft">View Profile</Button>
      </div>
    </div>
  </div>
</Card>
```

### Stats Card
```jsx
<Card size="3">
  <div className="text-center">
    <Text size="1" color="gray" weight="medium">
      TOTAL REVENUE
    </Text>
    <Heading size="6" className="my-2">
      $45,231.89
    </Heading>
    <div className="flex items-center justify-center gap-1">
      <TrendingUpIcon className="text-green-600" size={14} />
      <Text size="2" color="green">
        +20.1% from last month
      </Text>
    </div>
  </div>
</Card>
```

### Feature Card
```jsx
<Card size="3" className="text-center">
  <div className="p-3 bg-purple-100 rounded-full w-fit mx-auto mb-4">
    <RocketIcon className="text-purple-600" size={24} />
  </div>
  <Heading size="3">Fast Performance</Heading>
  <Text size="2" color="gray" className="mt-2">
    Lightning-fast loading times with optimized performance for the best user experience.
  </Text>
</Card>
```

### List Item Card
```jsx
<Card asChild>
  <a href={`/items/${item.id}`} className="block hover:bg-gray-50">
    <div className="flex items-center justify-between">
      <div className="flex items-center gap-3">
        <Avatar src={item.icon} size="2" />
        <div>
          <Text weight="medium">{item.title}</Text>
          <Text size="2" color="gray">{item.subtitle}</Text>
        </div>
      </div>
      <div className="flex items-center gap-2">
        <Badge color="gray">{item.status}</Badge>
        <ChevronRightIcon color="gray" />
      </div>
    </div>
  </a>
</Card>
```

### Form Card
```jsx
<Card size="4">
  <Heading size="4">Create Account</Heading>
  <Text color="gray" className="mb-6">
    Enter your information to get started.
  </Text>
  <form className="space-y-4">
    <div className="grid grid-cols-2 gap-4">
      <div>
        <Text as="label" size="2" weight="medium">
          First Name
        </Text>
        <TextField.Root className="mt-1">
          <TextField.Input />
        </TextField.Root>
      </div>
      <div>
        <Text as="label" size="2" weight="medium">
          Last Name
        </Text>
        <TextField.Root className="mt-1">
          <TextField.Input />
        </TextField.Root>
      </div>
    </div>
    <div className="flex gap-3">
      <Button variant="soft" className="flex-1">
        Cancel
      </Button>
      <Button type="submit" className="flex-1">
        Create Account
      </Button>
    </div>
  </form>
</Card>
```

## Accessibility Considerations

### Interactive Cards
- Use semantic HTML elements (button, a) with `asChild` for interactive cards
- Ensure adequate color contrast for all text
- Provide focus indicators for keyboard navigation
- Use appropriate ARIA attributes for complex interactions

### Screen Readers
- Structure content with proper heading hierarchy
- Provide meaningful text for icon-only actions
- Use descriptive link text for navigation cards
- Consider announcement text for dynamic content

### Keyboard Navigation
- Ensure all interactive elements within cards are keyboard accessible
- Maintain logical tab order through card content
- Provide keyboard shortcuts for common actions where appropriate

## Performance Considerations

### Rendering Optimization
- Use appropriate list keys when rendering card collections
- Consider virtualization for large sets of cards
- Optimize images and media within cards
- Lazy load non-critical card content

### Responsive Design
- Use appropriate grid systems for card layouts
- Consider card stacking on mobile devices
- Ensure touch targets meet minimum size requirements
- Test card interactions across different screen sizes