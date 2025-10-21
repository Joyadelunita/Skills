# Accordion Reference

## Overview
A vertically stacked set of interactive headings that each reveal an associated section of content. The accordion component follows WAI-ARIA patterns for accessibility and provides a clean way to organize content in collapsible sections.

## Key Features
- Accessible design following WAI-ARIA patterns
- Supports keyboard interactions
- Responsive across different screen sizes
- Customizable styling with size variants
- Multiple configuration options for behavior
- Semantic HTML heading support

## API Reference

### Accordion.Root
Container for all accordion items.

**Props:**
- `size`: "1" | "2" (default: "2") - Controls overall component sizing
- `value`: string[] (default: []) - Controlled value for expanded items
- `defaultValue`: string[] (default: []) - Default expanded items
- `onValueChange`: (value: string[]) => void - Callback for value changes

### Accordion.Item
Individual collapsible section within the accordion.

**Props:**
- `value`: string (required) - Unique identifier for each accordion item

### Accordion.Header
Trigger element for expanding/collapsing content.

**Props:**
- `as`: "h1" | "h2" | "h3" | "h4" | "h5" | "h6" (default: "h3") - Semantic heading level

### Accordion.Content
Content area that is revealed when item is expanded.

**Props:**
- `hiddenUntilFound`: boolean (default: true) - Controls content visibility behavior

## Usage Examples

### Basic Accordion
```jsx
<Accordion.Root>
  <Accordion.Item value="item-1">
    <Accordion.Header>Question 1</Accordion.Header>
    <Accordion.Content>
      Answer details for the first question.
    </Accordion.Content>
  </Accordion.Item>
  <Accordion.Item value="item-2">
    <Accordion.Header>Question 2</Accordion.Header>
    <Accordion.Content>
      Answer details for the second question.
    </Accordion.Content>
  </Accordion.Item>
</Accordion.Root>
```

### Controlled Accordion
```jsx
const [expandedItems, setExpandedItems] = useState(['item-1']);

<Accordion.Root 
  value={expandedItems} 
  onValueChange={setExpandedItems}
>
  <Accordion.Item value="item-1">
    <Accordion.Header>Always expanded initially</Accordion.Header>
    <Accordion.Content>This content is expanded by default.</Accordion.Content>
  </Accordion.Item>
</Accordion.Root>
```

## Best Practices

### Sizing
- Use size "1" for compact layouts where space is limited
- Use size "2" (default) for standard content areas
- Consider the content density when choosing size variants

### Accessibility
- Choose appropriate heading levels (`as` prop) that fit your document structure
- Ensure heading levels follow logical hierarchy (don't skip levels)
- Use descriptive header text that clearly indicates the content

### Patterns
- Use unique `value` props for each accordion item
- Leverage built-in accessibility features rather than custom implementations
- Consider using controlled state when you need to programmatically manage expansion

## Common Patterns

### FAQ Section
```jsx
<Accordion.Root size="2">
  <Accordion.Item value="faq-1">
    <Accordion.Header as="h3">How do I get started?</Accordion.Header>
    <Accordion.Content>
      Getting started is easy. Simply follow our quick start guide...
    </Accordion.Content>
  </Accordion.Item>
</Accordion.Root>
```

### Settings Panels
```jsx
<Accordion.Root size="1">
  <Accordion.Item value="general">
    <Accordion.Header as="h4">General Settings</Accordion.Header>
    <Accordion.Content>
      {/* Settings form components */}
    </Accordion.Content>
  </Accordion.Item>
</Accordion.Root>
```