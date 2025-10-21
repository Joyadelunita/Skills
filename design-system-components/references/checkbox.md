# Checkbox Reference

## Overview
A binary input component that allows users to select or deselect options. Checkbox provides a consistent interface for boolean choices with proper accessibility support, indeterminate states, and form integration capabilities.

## Key Features
- Three states: checked, unchecked, and indeterminate
- Multiple size variants for different contexts
- High contrast mode for accessibility
- Form integration with React Hook Form
- Proper keyboard navigation and focus management
- Color customization options
- Disabled state support

## API Reference

### Checkbox
The main checkbox input component with extensive customization options.

**Props:**
- `size`: "1" | "2" | "3" (default: "2") - Controls checkbox size
- `variant`: "classic" | "surface" | "soft" (default: "surface") - Visual styling variant
- `color`: "gray" | "gold" | "bronze" | "brown" | "yellow" | "amber" | "orange" | "tomato" | "red" | "ruby" | "crimson" | "pink" | "plum" | "purple" | "violet" | "iris" | "indigo" | "blue" | "cyan" | "teal" | "jade" | "green" | "grass" | "lime" | "mint" | "sky" (default: "gray") - Checkbox accent color
- `highContrast`: boolean (default: false) - Increases contrast for better visibility
- `checked`: boolean - Controlled checked state
- `defaultChecked`: boolean - Default checked state for uncontrolled usage
- `indeterminate`: boolean - Shows indeterminate state (partially checked)
- `disabled`: boolean - Disables the checkbox
- `required`: boolean - Marks checkbox as required for forms
- `onCheckedChange`: (checked: boolean | "indeterminate") => void - Callback when state changes
- `name`: string - Form field name
- `value`: string - Form field value
- Standard HTML input props

**Size Specifications:**
| Size | Dimensions | Icon Size |
|------|------------|-----------|
| 1    | 16x16px    | 12px      |
| 2    | 20x20px    | 14px      |
| 3    | 24x24px    | 16px      |

## Usage Examples

### Basic Checkbox
```jsx
<Checkbox />
<Checkbox defaultChecked />
<Checkbox disabled />
<Checkbox disabled checked />
```

### With Labels
```jsx
<div className="flex items-center gap-2">
  <Checkbox id="terms" />
  <Text as="label" htmlFor="terms">
    I agree to the terms and conditions
  </Text>
</div>

<div className="flex items-center gap-2">
  <Checkbox id="newsletter" defaultChecked />
  <Text as="label" htmlFor="newsletter">
    Subscribe to newsletter
  </Text>
</div>
```

### Sizes and Variants
```jsx
<div className="flex items-center gap-4">
  <Checkbox size="1" />
  <Checkbox size="2" />
  <Checkbox size="3" />
</div>

<div className="flex items-center gap-4">
  <Checkbox variant="surface" />
  <Checkbox variant="classic" />
  <Checkbox variant="soft" />
</div>
```

### Colors and Contrast
```jsx
<div className="flex items-center gap-2">
  <Checkbox color="blue" defaultChecked />
  <Checkbox color="green" defaultChecked />
  <Checkbox color="red" defaultChecked />
  <Checkbox color="purple" defaultChecked />
</div>

<Checkbox highContrast color="blue" defaultChecked />
```

### Indeterminate State
```jsx
function ParentCheckbox({ children }) {
  const [checkedItems, setCheckedItems] = useState({});
  const checkedCount = Object.values(checkedItems).filter(Boolean).length;
  const isIndeterminate = checkedCount > 0 && checkedCount < children.length;
  const isAllChecked = checkedCount === children.length;
  
  return (
    <div>
      <div className="flex items-center gap-2 mb-3">
        <Checkbox
          checked={isAllChecked}
          indeterminate={isIndeterminate}
          onCheckedChange={(checked) => {
            const newState = checked === true;
            const newCheckedItems = {};
            children.forEach(child => {
              newCheckedItems[child.id] = newState;
            });
            setCheckedItems(newCheckedItems);
          }}
        />
        <Text weight="medium">Select All</Text>
      </div>
      
      <div className="ml-6 space-y-2">
        {children.map(child => (
          <div key={child.id} className="flex items-center gap-2">
            <Checkbox
              checked={checkedItems[child.id] || false}
              onCheckedChange={(checked) => 
                setCheckedItems(prev => ({ ...prev, [child.id]: checked }))
              }
            />
            <Text>{child.label}</Text>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Form Integration
```jsx
function PreferencesForm() {
  const { register, handleSubmit, watch, setValue } = useForm();
  const watchedValues = watch();
  
  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <fieldset>
        <legend>
          <Text weight="medium">Notification Preferences</Text>
        </legend>
        
        <div className="mt-3 space-y-3">
          <div className="flex items-center gap-2">
            <Checkbox 
              {...register("emailNotifications")}
              id="email-notifications"
            />
            <Text as="label" htmlFor="email-notifications">
              Email notifications
            </Text>
          </div>
          
          <div className="flex items-center gap-2">
            <Checkbox 
              {...register("pushNotifications")}
              id="push-notifications"
            />
            <Text as="label" htmlFor="push-notifications">
              Push notifications
            </Text>
          </div>
          
          <div className="flex items-center gap-2">
            <Checkbox 
              {...register("smsNotifications")}
              id="sms-notifications"
            />
            <Text as="label" htmlFor="sms-notifications">
              SMS notifications
            </Text>
          </div>
        </div>
      </fieldset>
      
      <Button type="submit">Save Preferences</Button>
    </form>
  );
}
```

### Controlled Checkbox Group
```jsx
function FeatureSelection() {
  const [selectedFeatures, setSelectedFeatures] = useState([]);
  
  const features = [
    { id: 'sso', name: 'Single Sign-On', description: 'SAML and OIDC support' },
    { id: 'mfa', name: 'Multi-Factor Auth', description: 'Additional security layer' },
    { id: 'audit', name: 'Audit Logs', description: 'Activity tracking' },
    { id: 'directory', name: 'Directory Sync', description: 'User provisioning' }
  ];
  
  const handleFeatureToggle = (featureId, checked) => {
    setSelectedFeatures(prev => 
      checked 
        ? [...prev, featureId]
        : prev.filter(id => id !== featureId)
    );
  };
  
  return (
    <div className="space-y-4">
      <Text weight="medium">Select Features</Text>
      
      {features.map(feature => (
        <Card key={feature.id} size="2">
          <div className="flex items-start gap-3">
            <Checkbox
              checked={selectedFeatures.includes(feature.id)}
              onCheckedChange={(checked) => handleFeatureToggle(feature.id, checked)}
              color="purple"
            />
            <div className="flex-1">
              <Text weight="medium">{feature.name}</Text>
              <Text size="2" color="gray">{feature.description}</Text>
            </div>
          </div>
        </Card>
      ))}
      
      <Text size="2" color="gray">
        {selectedFeatures.length} of {features.length} features selected
      </Text>
    </div>
  );
}
```

## Best Practices

### Labeling
- Always provide clear, descriptive labels
- Use `htmlFor` attribute to associate labels with checkboxes
- Place labels consistently (typically to the right)
- Keep labels concise but descriptive

### Grouping
- Use fieldsets and legends for related checkbox groups
- Implement "select all" functionality for groups when appropriate
- Maintain consistent spacing within groups
- Consider visual hierarchy for nested options

### States and Feedback
- Use indeterminate state for partial selections
- Provide clear visual feedback for different states
- Handle disabled states appropriately
- Consider loading states for async operations

### Accessibility
- Ensure adequate touch targets (minimum 44px)
- Use proper ARIA attributes for complex interactions
- Test with keyboard navigation
- Verify color contrast meets accessibility standards

## Common Patterns

### Settings Panel
```jsx
<Card size="3">
  <Heading size="3">Privacy Settings</Heading>
  <div className="mt-4 space-y-4">
    <div className="flex items-start gap-3">
      <Checkbox id="profile-public" />
      <div>
        <Text as="label" htmlFor="profile-public" weight="medium">
          Public profile
        </Text>
        <Text size="2" color="gray" className="block mt-1">
          Allow others to see your profile information
        </Text>
      </div>
    </div>
    
    <div className="flex items-start gap-3">
      <Checkbox id="activity-visible" />
      <div>
        <Text as="label" htmlFor="activity-visible" weight="medium">
          Show activity status
        </Text>
        <Text size="2" color="gray" className="block mt-1">
          Let others know when you're active
        </Text>
      </div>
    </div>
  </div>
</Card>
```

### Data Table Selection
```jsx
function SelectableTable({ data }) {
  const [selectedRows, setSelectedRows] = useState([]);
  const isAllSelected = selectedRows.length === data.length;
  const isPartialSelection = selectedRows.length > 0 && !isAllSelected;
  
  return (
    <Table.Root>
      <Table.Header>
        <Table.Row>
          <Table.ColumnHeaderCell width="50px">
            <Checkbox
              checked={isAllSelected}
              indeterminate={isPartialSelection}
              onCheckedChange={(checked) => {
                setSelectedRows(checked ? data.map(item => item.id) : []);
              }}
            />
          </Table.ColumnHeaderCell>
          <Table.ColumnHeaderCell>Name</Table.ColumnHeaderCell>
          <Table.ColumnHeaderCell>Email</Table.ColumnHeaderCell>
        </Table.Row>
      </Table.Header>
      <Table.Body>
        {data.map(item => (
          <Table.Row key={item.id}>
            <Table.Cell>
              <Checkbox
                checked={selectedRows.includes(item.id)}
                onCheckedChange={(checked) => {
                  setSelectedRows(prev => 
                    checked 
                      ? [...prev, item.id]
                      : prev.filter(id => id !== item.id)
                  );
                }}
              />
            </Table.Cell>
            <Table.Cell>{item.name}</Table.Cell>
            <Table.Cell>{item.email}</Table.Cell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table.Root>
  );
}
```

### Terms and Conditions
```jsx
<Card size="3">
  <div className="space-y-4">
    <div className="flex items-start gap-3">
      <Checkbox 
        id="terms" 
        required
        color="purple"
      />
      <Text as="label" htmlFor="terms">
        I agree to the{' '}
        <Text asChild color="purple">
          <a href="/terms">Terms of Service</a>
        </Text>
        {' '}and{' '}
        <Text asChild color="purple">
          <a href="/privacy">Privacy Policy</a>
        </Text>
      </Text>
    </div>
    
    <div className="flex items-start gap-3">
      <Checkbox id="marketing" color="blue" />
      <Text as="label" htmlFor="marketing">
        I would like to receive marketing communications
      </Text>
    </div>
    
    <Button disabled={!termsAccepted}>
      Create Account
    </Button>
  </div>
</Card>
```

### Filter Interface
```jsx
function FilterPanel({ filters, onFilterChange }) {
  return (
    <Card size="2">
      <Text weight="medium">Filters</Text>
      
      <div className="mt-3 space-y-3">
        <div>
          <Text size="2" weight="medium" color="gray">
            Status
          </Text>
          <div className="mt-2 space-y-2">
            {['Active', 'Inactive', 'Pending'].map(status => (
              <div key={status} className="flex items-center gap-2">
                <Checkbox
                  size="1"
                  checked={filters.status.includes(status)}
                  onCheckedChange={(checked) => 
                    onFilterChange('status', status, checked)
                  }
                />
                <Text size="2">{status}</Text>
              </div>
            ))}
          </div>
        </div>
        
        <div>
          <Text size="2" weight="medium" color="gray">
            Type
          </Text>
          <div className="mt-2 space-y-2">
            {['Admin', 'User', 'Guest'].map(type => (
              <div key={type} className="flex items-center gap-2">
                <Checkbox
                  size="1"
                  checked={filters.type.includes(type)}
                  onCheckedChange={(checked) => 
                    onFilterChange('type', type, checked)
                  }
                />
                <Text size="2">{type}</Text>
              </div>
            ))}
          </div>
        </div>
      </div>
    </Card>
  );
}
```

## Accessibility Considerations

### Keyboard Navigation
- Checkbox is focusable with Tab key
- Space key toggles the checkbox state
- Focus indicators are clear and visible
- Proper tab order in checkbox groups

### Screen Readers
- State changes are announced appropriately
- Indeterminate state is communicated clearly
- Associated labels are read with the checkbox
- Fieldset legends provide context for groups

### Visual Accessibility
- High contrast mode available for better visibility
- Sufficient color contrast in all states
- Focus indicators meet accessibility standards
- Size variants accommodate different accessibility needs

## Performance Considerations

### Large Lists
- Consider virtualization for very long checkbox lists
- Implement proper key handling for React rendering
- Use controlled components judiciously
- Optimize re-renders with useCallback for change handlers

### Form Integration
- Avoid unnecessary re-renders in form contexts
- Use proper form state management
- Consider debouncing for search/filter checkboxes
- Implement proper cleanup for unmounted components