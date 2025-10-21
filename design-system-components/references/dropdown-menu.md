# Dropdown Menu Reference

## Overview
A context menu component that displays a list of actions or options when triggered. Dropdown Menu provides a clean, accessible interface for secondary actions with keyboard navigation, submenus, and comprehensive customization options.

## Key Features
- Comprehensive menu system with nested submenus
- Keyboard navigation and accessibility support
- Flexible positioning and collision detection
- Rich content support (icons, labels, shortcuts)
- Separators and grouping capabilities
- Checkbox and radio menu items
- Customizable triggers and content
- Portal rendering for proper layering

## API Reference

### DropdownMenu.Root
Container component that manages menu state and interactions.

**Props:**
- `open`: boolean - Controlled open state
- `defaultOpen`: boolean - Default open state for uncontrolled usage
- `onOpenChange`: (open: boolean) => void - Callback when menu opens/closes
- `modal`: boolean (default: true) - Whether menu should be modal
- `dir`: "ltr" | "rtl" - Reading direction

### DropdownMenu.Trigger
Element that opens the dropdown menu when activated.

**Props:**
- `asChild`: boolean (default: false) - Merge props onto direct child
- Standard HTML button props when not using `asChild`

### DropdownMenu.Portal
Portal component for rendering menu outside DOM tree.

**Props:**
- `container`: HTMLElement - Custom container for portal

### DropdownMenu.Content
Main menu content container with positioning and styling.

**Props:**
- `side`: "top" | "right" | "bottom" | "left" (default: "bottom") - Preferred side
- `sideOffset`: number (default: 0) - Distance from trigger
- `align`: "start" | "center" | "end" (default: "start") - Alignment relative to trigger
- `alignOffset`: number (default: 0) - Alignment offset
- `avoidCollisions`: boolean (default: true) - Avoid viewport collisions
- `collisionBoundary`: Element | Element[] - Collision boundary elements
- `collisionPadding`: number - Padding for collision detection
- `sticky`: "partial" | "always" - Sticky positioning behavior
- `hideWhenDetached`: boolean (default: false) - Hide when trigger is not visible
- `loop`: boolean (default: false) - Loop keyboard navigation
- `forceMount`: boolean - Always render content

### DropdownMenu.Item
Individual menu item that can be selected.

**Props:**
- `disabled`: boolean - Disables the menu item
- `onSelect`: (event: Event) => void - Callback when item is selected
- `textValue`: string - Text representation for keyboard navigation
- `asChild`: boolean - Merge props onto direct child
- Standard HTML div props

### DropdownMenu.CheckboxItem
Menu item with checkbox functionality.

**Props:**
- `checked`: boolean | "indeterminate" - Checkbox state
- `onCheckedChange`: (checked: boolean) => void - Callback when checked state changes
- `disabled`: boolean - Disables the checkbox item
- `onSelect`: (event: Event) => void - Callback when item is selected
- `textValue`: string - Text representation
- `asChild`: boolean - Merge props onto direct child

### DropdownMenu.RadioGroup
Groups radio menu items together.

**Props:**
- `value`: string - Current selected value
- `onValueChange`: (value: string) => void - Callback when selection changes

### DropdownMenu.RadioItem
Radio button menu item within a radio group.

**Props:**
- `value`: string (required) - Unique value for the radio item
- `disabled`: boolean - Disables the radio item
- `onSelect`: (event: Event) => void - Callback when item is selected
- `textValue`: string - Text representation
- `asChild`: boolean - Merge props onto direct child

### DropdownMenu.ItemIndicator
Visual indicator for checked/selected items.

**Props:**
- `forceMount`: boolean - Always render the indicator

### DropdownMenu.Separator
Visual separator between menu items or groups.

**Props:**
- Standard HTML div props

### DropdownMenu.Label
Label for grouping related menu items.

**Props:**
- `asChild`: boolean - Merge props onto direct child
- Standard HTML div props

### DropdownMenu.Sub
Container for submenu functionality.

**Props:**
- `open`: boolean - Controlled open state for submenu
- `defaultOpen`: boolean - Default open state
- `onOpenChange`: (open: boolean) => void - Callback when submenu opens/closes

### DropdownMenu.SubTrigger
Trigger that opens a submenu.

**Props:**
- `disabled`: boolean - Disables the sub trigger
- `textValue`: string - Text representation
- `asChild`: boolean - Merge props onto direct child

### DropdownMenu.SubContent
Content container for submenu items.

**Props:**
- Similar positioning props to `DropdownMenu.Content`
- `forceMount`: boolean - Always render submenu content

## Usage Examples

### Basic Dropdown Menu
```jsx
<DropdownMenu.Root>
  <DropdownMenu.Trigger>
    <Button variant="soft">
      Actions
      <ChevronDownIcon />
    </Button>
  </DropdownMenu.Trigger>
  
  <DropdownMenu.Portal>
    <DropdownMenu.Content>
      <DropdownMenu.Item>
        <PencilIcon />
        Edit
      </DropdownMenu.Item>
      <DropdownMenu.Item>
        <CopyIcon />
        Duplicate
      </DropdownMenu.Item>
      <DropdownMenu.Separator />
      <DropdownMenu.Item color="red">
        <TrashIcon />
        Delete
      </DropdownMenu.Item>
    </DropdownMenu.Content>
  </DropdownMenu.Portal>
</DropdownMenu.Root>
```

### With Keyboard Shortcuts
```jsx
<DropdownMenu.Root>
  <DropdownMenu.Trigger>
    <Button variant="ghost" size="1">
      <DotsHorizontalIcon />
    </Button>
  </DropdownMenu.Trigger>
  
  <DropdownMenu.Portal>
    <DropdownMenu.Content>
      <DropdownMenu.Item>
        <div className="flex items-center justify-between w-full">
          <div className="flex items-center gap-2">
            <PencilIcon />
            Edit
          </div>
          <Text size="2" color="gray">⌘E</Text>
        </div>
      </DropdownMenu.Item>
      
      <DropdownMenu.Item>
        <div className="flex items-center justify-between w-full">
          <div className="flex items-center gap-2">
            <CopyIcon />
            Copy
          </div>
          <Text size="2" color="gray">⌘C</Text>
        </div>
      </DropdownMenu.Item>
      
      <DropdownMenu.Item>
        <div className="flex items-center justify-between w-full">
          <div className="flex items-center gap-2">
            <ScissorsIcon />
            Cut
          </div>
          <Text size="2" color="gray">⌘X</Text>
        </div>
      </DropdownMenu.Item>
      
      <DropdownMenu.Separator />
      
      <DropdownMenu.Item color="red">
        <div className="flex items-center justify-between w-full">
          <div className="flex items-center gap-2">
            <TrashIcon />
            Delete
          </div>
          <Text size="2" color="gray">⌘⌫</Text>
        </div>
      </DropdownMenu.Item>
    </DropdownMenu.Content>
  </DropdownMenu.Portal>
</DropdownMenu.Root>
```

### With Checkbox Items
```jsx
function ViewOptionsMenu() {
  const [showGrid, setShowGrid] = useState(true);
  const [showRuler, setShowRuler] = useState(false);
  const [showGuides, setShowGuides] = useState(true);
  
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>
        <Button variant="soft">
          <EyeOpenIcon />
          View
        </Button>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          <DropdownMenu.Label>View Options</DropdownMenu.Label>
          
          <DropdownMenu.CheckboxItem
            checked={showGrid}
            onCheckedChange={setShowGrid}
          >
            <DropdownMenu.ItemIndicator>
              <CheckIcon />
            </DropdownMenu.ItemIndicator>
            Show Grid
          </DropdownMenu.CheckboxItem>
          
          <DropdownMenu.CheckboxItem
            checked={showRuler}
            onCheckedChange={setShowRuler}
          >
            <DropdownMenu.ItemIndicator>
              <CheckIcon />
            </DropdownMenu.ItemIndicator>
            Show Ruler
          </DropdownMenu.CheckboxItem>
          
          <DropdownMenu.CheckboxItem
            checked={showGuides}
            onCheckedChange={setShowGuides}
          >
            <DropdownMenu.ItemIndicator>
              <CheckIcon />
            </DropdownMenu.ItemIndicator>
            Show Guides
          </DropdownMenu.CheckboxItem>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

### With Radio Items
```jsx
function ThemeSelector() {
  const [theme, setTheme] = useState("light");
  
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>
        <Button variant="soft">
          <GearIcon />
          Theme: {theme}
        </Button>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          <DropdownMenu.Label>Choose Theme</DropdownMenu.Label>
          
          <DropdownMenu.RadioGroup value={theme} onValueChange={setTheme}>
            <DropdownMenu.RadioItem value="light">
              <DropdownMenu.ItemIndicator>
                <DotFilledIcon />
              </DropdownMenu.ItemIndicator>
              <SunIcon />
              Light
            </DropdownMenu.RadioItem>
            
            <DropdownMenu.RadioItem value="dark">
              <DropdownMenu.ItemIndicator>
                <DotFilledIcon />
              </DropdownMenu.ItemIndicator>
              <MoonIcon />
              Dark
            </DropdownMenu.RadioItem>
            
            <DropdownMenu.RadioItem value="system">
              <DropdownMenu.ItemIndicator>
                <DotFilledIcon />
              </DropdownMenu.ItemIndicator>
              <DesktopIcon />
              System
            </DropdownMenu.RadioItem>
          </DropdownMenu.RadioGroup>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

### With Submenus
```jsx
<DropdownMenu.Root>
  <DropdownMenu.Trigger>
    <Button variant="soft">
      File
    </Button>
  </DropdownMenu.Trigger>
  
  <DropdownMenu.Portal>
    <DropdownMenu.Content>
      <DropdownMenu.Item>
        <FileIcon />
        New File
      </DropdownMenu.Item>
      
      <DropdownMenu.Item>
        <FolderIcon />
        New Folder
      </DropdownMenu.Item>
      
      <DropdownMenu.Separator />
      
      <DropdownMenu.Sub>
        <DropdownMenu.SubTrigger>
          <Share1Icon />
          Export
          <ChevronRightIcon />
        </DropdownMenu.SubTrigger>
        
        <DropdownMenu.Portal>
          <DropdownMenu.SubContent>
            <DropdownMenu.Item>
              <FileTextIcon />
              Export as PDF
            </DropdownMenu.Item>
            <DropdownMenu.Item>
              <ImageIcon />
              Export as PNG
            </DropdownMenu.Item>
            <DropdownMenu.Item>
              <CodeIcon />
              Export as SVG
            </DropdownMenu.Item>
          </DropdownMenu.SubContent>
        </DropdownMenu.Portal>
      </DropdownMenu.Sub>
      
      <DropdownMenu.Separator />
      
      <DropdownMenu.Item>
        <UploadIcon />
        Import
      </DropdownMenu.Item>
    </DropdownMenu.Content>
  </DropdownMenu.Portal>
</DropdownMenu.Root>
```

### Table Row Actions
```jsx
function TableRowActions({ item }) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>
        <Button variant="ghost" size="1">
          <DotsHorizontalIcon />
        </Button>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content align="end">
          <DropdownMenu.Item>
            <EyeOpenIcon />
            View Details
          </DropdownMenu.Item>
          
          <DropdownMenu.Item>
            <Pencil1Icon />
            Edit Item
          </DropdownMenu.Item>
          
          <DropdownMenu.Item>
            <CopyIcon />
            Duplicate
          </DropdownMenu.Item>
          
          <DropdownMenu.Separator />
          
          <DropdownMenu.Item>
            <Share1Icon />
            Share
          </DropdownMenu.Item>
          
          <DropdownMenu.Item>
            <DownloadIcon />
            Export
          </DropdownMenu.Item>
          
          <DropdownMenu.Separator />
          
          <DropdownMenu.Item color="red">
            <TrashIcon />
            Delete
          </DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

### User Profile Menu
```jsx
function UserProfileMenu({ user }) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <button className="flex items-center gap-2 p-2 hover:bg-gray-100 rounded-lg">
          <Avatar
            src={user.avatar}
            alt={user.name}
            size="2"
            fallback={user.initials}
          />
          <Text>{user.name}</Text>
          <ChevronDownIcon />
        </button>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content align="end">
          <DropdownMenu.Label>
            <div>
              <Text weight="medium">{user.name}</Text>
              <Text size="2" color="gray">{user.email}</Text>
            </div>
          </DropdownMenu.Label>
          
          <DropdownMenu.Separator />
          
          <DropdownMenu.Item>
            <PersonIcon />
            Profile
          </DropdownMenu.Item>
          
          <DropdownMenu.Item>
            <GearIcon />
            Settings
          </DropdownMenu.Item>
          
          <DropdownMenu.Item>
            <QuestionMarkCircledIcon />
            Help & Support
          </DropdownMenu.Item>
          
          <DropdownMenu.Separator />
          
          <DropdownMenu.Item color="red">
            <ExitIcon />
            Sign Out
          </DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

## Best Practices

### Menu Organization
- Group related actions logically with separators
- Order items by importance and frequency of use
- Use consistent iconography across similar actions
- Limit menu depth to avoid complex nested navigation

### Content Guidelines
- Use clear, concise action words (Edit, Delete, Share)
- Maintain consistent capitalization (sentence case)
- Include keyboard shortcuts for power users
- Use colors meaningfully (red for destructive actions)

### Positioning
- Choose appropriate alignment based on trigger position
- Consider collision boundaries for edge cases
- Test positioning across different screen sizes
- Ensure menus remain accessible on mobile devices

### Accessibility
- Provide proper labeling for screen readers
- Support full keyboard navigation
- Use semantic HTML structure
- Test with assistive technologies

## Common Patterns

### Context Menu
```jsx
function ContextMenuExample({ children }) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <div onContextMenu={(e) => e.preventDefault()}>
          {children}
        </div>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          <DropdownMenu.Item>Cut</DropdownMenu.Item>
          <DropdownMenu.Item>Copy</DropdownMenu.Item>
          <DropdownMenu.Item>Paste</DropdownMenu.Item>
          <DropdownMenu.Separator />
          <DropdownMenu.Item>Select All</DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

### Status Change Menu
```jsx
function StatusMenu({ currentStatus, onStatusChange }) {
  const statuses = [
    { value: 'active', label: 'Active', color: 'green', icon: CheckCircledIcon },
    { value: 'pending', label: 'Pending', color: 'orange', icon: ClockIcon },
    { value: 'inactive', label: 'Inactive', color: 'gray', icon: CrossCircledIcon }
  ];
  
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>
        <Button variant="soft" size="1">
          <Badge color={currentStatus.color}>
            {currentStatus.label}
          </Badge>
          <ChevronDownIcon />
        </Button>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          <DropdownMenu.Label>Change Status</DropdownMenu.Label>
          
          <DropdownMenu.RadioGroup 
            value={currentStatus.value} 
            onValueChange={onStatusChange}
          >
            {statuses.map(status => {
              const Icon = status.icon;
              return (
                <DropdownMenu.RadioItem key={status.value} value={status.value}>
                  <DropdownMenu.ItemIndicator>
                    <DotFilledIcon />
                  </DropdownMenu.ItemIndicator>
                  <Icon />
                  {status.label}
                </DropdownMenu.RadioItem>
              );
            })}
          </DropdownMenu.RadioGroup>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

### Bulk Actions Menu
```jsx
function BulkActionsMenu({ selectedCount, onAction }) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>
        <Button>
          {selectedCount} selected
          <ChevronDownIcon />
        </Button>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          <DropdownMenu.Label>
            Bulk Actions ({selectedCount} items)
          </DropdownMenu.Label>
          
          <DropdownMenu.Item onSelect={() => onAction('export')}>
            <DownloadIcon />
            Export All
          </DropdownMenu.Item>
          
          <DropdownMenu.Item onSelect={() => onAction('archive')}>
            <ArchiveIcon />
            Archive All
          </DropdownMenu.Item>
          
          <DropdownMenu.Separator />
          
          <DropdownMenu.Item 
            color="red" 
            onSelect={() => onAction('delete')}
          >
            <TrashIcon />
            Delete All
          </DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

## Accessibility Considerations

### Keyboard Navigation
- Arrow keys navigate between menu items
- Enter/Space activates focused item
- Escape closes the menu
- Tab moves focus outside the menu
- Submenu navigation with arrow keys

### Screen Readers
- Proper ARIA roles and relationships
- Menu state changes are announced
- Item count and position information
- Submenu relationships are communicated
- Disabled items are properly announced

### Focus Management
- Focus returns to trigger when menu closes
- Proper focus trapping within menu
- Visual focus indicators are clear
- Focus moves appropriately in submenus

### Mobile Considerations
- Touch-friendly item sizing
- Proper gesture support
- Collision detection for viewport edges
- Accessible close mechanisms

## Performance Considerations

### Rendering Optimization
- Use portal rendering to avoid stacking context issues
- Implement proper cleanup on unmount
- Consider lazy loading for large menu structures
- Optimize re-renders with proper memoization

### Event Handling
- Use event delegation where appropriate
- Optimize menu item selection handlers
- Implement proper debouncing for rapid interactions
- Handle edge cases in event propagation

### Large Menus
- Consider virtualization for very long menus
- Implement search functionality when appropriate
- Use proper React keys for dynamic items
- Consider pagination for extensive menu systems