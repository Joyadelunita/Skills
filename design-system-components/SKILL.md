---
name: design-system-components
description: Provides comprehensive context on WorkDS design system components including APIs, usage patterns, sizing, and implementation examples. Use when working with UI components, forms, modals, or any frontend development requiring design system consistency.
---

# WorkDS Design System Components

Complete reference for WorkDS design system components with implementation details, sizing specifications, and usage patterns.

## Core Capabilities

This skill provides detailed context for WorkDS components:

**1. Component APIs** - Complete component interfaces and props
- Required vs optional props
- Size variations and configurations
- State management (open/closed, error states, etc.)
- Accessibility features

**2. Usage Patterns** - Proven implementation examples
- Common component combinations
- Form integration patterns
- Error handling approaches
- Responsive behavior

**3. Design Specifications** - Precise sizing and styling
- Breakpoint-specific dimensions
- Color and theme variations
- Spacing and layout guidelines
- Typography specifications

**4. Code Examples** - Ready-to-use implementation snippets
- TypeScript interfaces
- React component usage
- Integration with forms and validation
- Accessibility implementations

## Available Components

### Dialog Component
Modal window component with flexible content structure and multiple size options.

**Sizes Available:**
- Size 1: 430px max width
- Size 2: 530px max width  
- Size 3: 600px max width
- Size 4: 680px max width
- Size 5: 780px max width
- Size 6: 900px max width

**Component Structure:**
```jsx
<Dialog.Root>
  <Dialog.Trigger>
    <Button>Open</Button>
  </Dialog.Trigger>
  <Dialog.Content size={3}>
    <Dialog.Header
      title="Dialog Title"
      description="Optional description"
      error="Optional error state"
    />
    <Dialog.Body>
      {/* Main content with built-in scroll area */}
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

**Key Features:**
- Inherits from Radix Dialog primitive for accessibility
- Built-in scroll area in Dialog.Body
- Supports form integration
- Error state management
- Responsive design

**Common Patterns:**
- Form dialogs for data entry
- Confirmation dialogs for destructive actions
- Information modals for displaying content
- Multi-step workflows

## When to Use This Skill

Use this skill when:
- Implementing WorkDS components in React applications
- Need sizing specifications for responsive design
- Creating forms with WorkDS components
- Implementing accessibility features
- Following design system patterns and conventions
- Troubleshooting component integration issues

## Implementation Guidelines

### Component Selection
- Choose appropriate sizes based on content and viewport
- Use semantic HTML structure with proper ARIA attributes
- Follow established patterns for similar use cases

### Accessibility
- Ensure keyboard navigation works correctly
- Provide proper focus management
- Include screen reader appropriate text
- Test with assistive technologies

### Performance
- Lazy load components when appropriate
- Optimize for mobile viewports
- Consider animation performance
- Minimize re-renders with proper state management

### Error Handling
- Display validation errors inline when possible
- Use error states for failed operations
- Provide clear recovery actions
- Maintain form state during errors

## Design System Principles

**Consistency**: Use established patterns and components rather than creating custom solutions

**Accessibility**: Ensure all implementations meet WCAG guidelines and work with assistive technologies

**Responsiveness**: Components should work across all supported device sizes and orientations

**Performance**: Optimize for fast loading and smooth interactions

**Maintainability**: Follow TypeScript best practices and component composition patterns

## Getting Started

When implementing WorkDS components:

1. **Review the component documentation** in this skill for APIs and patterns
2. **Choose the appropriate size/variant** based on your content requirements  
3. **Implement accessibility features** following the provided examples
4. **Test across viewports** to ensure responsive behavior
5. **Validate integration** with existing forms and state management

For the most current component specifications, refer to https://workds.workos.dev/ and cross-reference with the patterns documented in this skill.