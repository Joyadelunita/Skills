# Switch Reference

## Overview
A toggle component that allows users to switch between two states (on/off, enabled/disabled). Switch provides a clear visual representation of binary choices with smooth animations and comprehensive accessibility support.

## Key Features
- Binary on/off state with smooth transitions
- Multiple size variants for different contexts
- Color customization options
- High contrast mode for accessibility
- Form integration capabilities
- Keyboard navigation support
- Loading and disabled states
- Customizable radius options

## API Reference

### Switch
The main switch toggle component with extensive customization options.

**Props:**
- `size`: "1" | "2" | "3" (default: "2") - Controls switch dimensions
- `variant`: "classic" | "surface" | "soft" (default: "surface") - Visual styling variant
- `color`: "gray" | "gold" | "bronze" | "brown" | "yellow" | "amber" | "orange" | "tomato" | "red" | "ruby" | "crimson" | "pink" | "plum" | "purple" | "violet" | "iris" | "indigo" | "blue" | "cyan" | "teal" | "jade" | "green" | "grass" | "lime" | "mint" | "sky" (default: "gray") - Switch accent color
- `highContrast`: boolean (default: false) - Increases contrast for better visibility
- `radius`: "none" | "small" | "medium" | "large" | "full" - Border radius override
- `checked`: boolean - Controlled checked state
- `defaultChecked`: boolean - Default checked state for uncontrolled usage
- `disabled`: boolean - Disables the switch
- `required`: boolean - Marks switch as required for forms
- `onCheckedChange`: (checked: boolean) => void - Callback when state changes
- `name`: string - Form field name
- `value`: string - Form field value
- Standard HTML button props

**Size Specifications:**
| Size | Track Width | Track Height | Thumb Size |
|------|-------------|--------------|------------|
| 1    | 32px        | 18px         | 14px       |
| 2    | 40px        | 22px         | 18px       |
| 3    | 48px        | 26px         | 22px       |

## Usage Examples

### Basic Switch
```jsx
<Switch />
<Switch defaultChecked />
<Switch disabled />
<Switch disabled checked />
```

### With Labels
```jsx
<div className="flex items-center gap-2">
  <Switch id="notifications" />
  <Text as="label" htmlFor="notifications">
    Enable notifications
  </Text>
</div>

<div className="flex items-center gap-2">
  <Switch id="auto-save" defaultChecked />
  <Text as="label" htmlFor="auto-save">
    Auto-save changes
  </Text>
</div>
```

### Sizes and Variants
```jsx
<div className="flex items-center gap-4">
  <Switch size="1" />
  <Switch size="2" />
  <Switch size="3" />
</div>

<div className="flex items-center gap-4">
  <Switch variant="surface" defaultChecked />
  <Switch variant="classic" defaultChecked />
  <Switch variant="soft" defaultChecked />
</div>
```

### Colors and Contrast
```jsx
<div className="flex items-center gap-2">
  <Switch color="blue" defaultChecked />
  <Switch color="green" defaultChecked />
  <Switch color="red" defaultChecked />
  <Switch color="purple" defaultChecked />
</div>

<Switch highContrast color="blue" defaultChecked />
```

### Controlled Switch
```jsx
function ControlledSwitch() {
  const [enabled, setEnabled] = useState(false);
  
  return (
    <div className="space-y-4">
      <div className="flex items-center gap-2">
        <Switch 
          checked={enabled} 
          onCheckedChange={setEnabled}
          color="green"
        />
        <Text>Feature is {enabled ? 'enabled' : 'disabled'}</Text>
      </div>
      
      <Button onClick={() => setEnabled(!enabled)}>
        Toggle Feature
      </Button>
    </div>
  );
}
```

### Form Integration
```jsx
function SettingsForm() {
  const { register, handleSubmit, watch } = useForm({
    defaultValues: {
      notifications: true,
      autoSave: false,
      darkMode: false
    }
  });
  
  const watchedValues = watch();
  
  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-6">
      <div>
        <Text weight="medium" size="3">Account Settings</Text>
        
        <div className="mt-4 space-y-4">
          <div className="flex items-center justify-between">
            <div>
              <Text weight="medium">Email Notifications</Text>
              <Text size="2" color="gray">
                Receive updates about your account
              </Text>
            </div>
            <Switch 
              {...register("notifications")}
              color="blue"
            />
          </div>
          
          <div className="flex items-center justify-between">
            <div>
              <Text weight="medium">Auto-save</Text>
              <Text size="2" color="gray">
                Automatically save your work
              </Text>
            </div>
            <Switch 
              {...register("autoSave")}
              color="green"
            />
          </div>
          
          <div className="flex items-center justify-between">
            <div>
              <Text weight="medium">Dark Mode</Text>
              <Text size="2" color="gray">
                Use dark theme interface
              </Text>
            </div>
            <Switch 
              {...register("darkMode")}
              color="purple"
            />
          </div>
        </div>
      </div>
      
      <Button type="submit">Save Settings</Button>
    </form>
  );
}
```

### Settings Panel
```jsx
function NotificationSettings() {
  const [settings, setSettings] = useState({
    emailNotifications: true,
    pushNotifications: false,
    smsNotifications: false,
    marketingEmails: true
  });
  
  const updateSetting = (key, value) => {
    setSettings(prev => ({ ...prev, [key]: value }));
  };
  
  return (
    <Card size="3">
      <Heading size="3">Notification Preferences</Heading>
      <Text color="gray" className="mt-2">
        Choose how you'd like to be notified about updates.
      </Text>
      
      <div className="mt-6 space-y-4">
        <div className="flex items-center justify-between">
          <div>
            <Text weight="medium">Email Notifications</Text>
            <Text size="2" color="gray">
              Important updates and security alerts
            </Text>
          </div>
          <Switch
            checked={settings.emailNotifications}
            onCheckedChange={(checked) => updateSetting('emailNotifications', checked)}
            color="blue"
          />
        </div>
        
        <div className="flex items-center justify-between">
          <div>
            <Text weight="medium">Push Notifications</Text>
            <Text size="2" color="gray">
              Real-time alerts on your devices
            </Text>
          </div>
          <Switch
            checked={settings.pushNotifications}
            onCheckedChange={(checked) => updateSetting('pushNotifications', checked)}
            color="green"
          />
        </div>
        
        <div className="flex items-center justify-between">
          <div>
            <Text weight="medium">SMS Notifications</Text>
            <Text size="2" color="gray">
              Text messages for critical updates
            </Text>
          </div>
          <Switch
            checked={settings.smsNotifications}
            onCheckedChange={(checked) => updateSetting('smsNotifications', checked)}
            color="orange"
          />
        </div>
        
        <Separator />
        
        <div className="flex items-center justify-between">
          <div>
            <Text weight="medium">Marketing Emails</Text>
            <Text size="2" color="gray">
              Product updates and special offers
            </Text>
          </div>
          <Switch
            checked={settings.marketingEmails}
            onCheckedChange={(checked) => updateSetting('marketingEmails', checked)}
            color="purple"
          />
        </div>
      </div>
    </Card>
  );
}
```

### Feature Toggles
```jsx
function FeatureToggles() {
  const [features, setFeatures] = useState({
    betaFeatures: false,
    advancedMode: false,
    analyticsTracking: true,
    experimentalUI: false
  });
  
  const toggleFeature = (feature) => {
    setFeatures(prev => ({
      ...prev,
      [feature]: !prev[feature]
    }));
  };
  
  return (
    <div className="space-y-4">
      <Text weight="medium">Feature Settings</Text>
      
      <div className="grid gap-4">
        <Card size="2">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-3">
              <div className="p-2 bg-blue-100 rounded">
                <RocketIcon className="text-blue-600" />
              </div>
              <div>
                <Text weight="medium">Beta Features</Text>
                <Text size="2" color="gray">Try experimental features</Text>
              </div>
            </div>
            <Switch
              checked={features.betaFeatures}
              onCheckedChange={() => toggleFeature('betaFeatures')}
              color="blue"
            />
          </div>
        </Card>
        
        <Card size="2">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-3">
              <div className="p-2 bg-green-100 rounded">
                <GearIcon className="text-green-600" />
              </div>
              <div>
                <Text weight="medium">Advanced Mode</Text>
                <Text size="2" color="gray">Show advanced options</Text>
              </div>
            </div>
            <Switch
              checked={features.advancedMode}
              onCheckedChange={() => toggleFeature('advancedMode')}
              color="green"
            />
          </div>
        </Card>
      </div>
    </div>
  );
}
```

## Best Practices

### Labeling
- Provide clear, descriptive labels that explain what the switch controls
- Use positive language (e.g., "Enable notifications" vs "Disable notifications")
- Place labels consistently (typically to the left or right of the switch)
- Include helper text when the action needs clarification

### State Management
- Use immediate feedback - switches should respond instantly
- Provide loading states for actions that take time to process
- Consider confirmation dialogs for destructive or critical toggles
- Maintain state persistence across page refreshes when appropriate

### Visual Design
- Use appropriate colors that match the semantic meaning
- Ensure sufficient contrast in all states
- Group related switches logically
- Provide clear visual hierarchy with proper spacing

### Accessibility
- Ensure adequate touch targets (minimum 44px)
- Use proper ARIA attributes for screen readers
- Support keyboard navigation (Space/Enter to toggle)
- Test with assistive technologies

## Common Patterns

### Privacy Settings
```jsx
<Card size="3">
  <Heading size="3">Privacy Controls</Heading>
  <div className="mt-4 space-y-4">
    <div className="flex items-center justify-between">
      <div>
        <Text weight="medium">Public Profile</Text>
        <Text size="2" color="gray">
          Allow others to find and view your profile
        </Text>
      </div>
      <Switch color="purple" />
    </div>
    
    <div className="flex items-center justify-between">
      <div>
        <Text weight="medium">Activity Status</Text>
        <Text size="2" color="gray">
          Show when you're online and active
        </Text>
      </div>
      <Switch color="green" defaultChecked />
    </div>
    
    <div className="flex items-center justify-between">
      <div>
        <Text weight="medium">Data Analytics</Text>
        <Text size="2" color="gray">
          Help improve our service with usage data
        </Text>
      </div>
      <Switch color="blue" defaultChecked />
    </div>
  </div>
</Card>
```

### Compact Settings Row
```jsx
function SettingsRow({ icon, title, description, checked, onChange, color = "gray" }) {
  return (
    <div className="flex items-center gap-3 p-3 hover:bg-gray-50 rounded-lg">
      <div className={`p-2 rounded bg-${color}-100`}>
        {icon}
      </div>
      <div className="flex-1">
        <Text weight="medium">{title}</Text>
        <Text size="2" color="gray">{description}</Text>
      </div>
      <Switch
        size="1"
        checked={checked}
        onCheckedChange={onChange}
        color={color}
      />
    </div>
  );
}
```

### Permission Controls
```jsx
function PermissionSettings() {
  const [permissions, setPermissions] = useState({
    canEdit: true,
    canDelete: false,
    canShare: true,
    canExport: false
  });
  
  return (
    <div className="space-y-1">
      <Text weight="medium">User Permissions</Text>
      
      <div className="mt-3 space-y-2">
        <div className="flex items-center justify-between py-2">
          <Text>Can edit content</Text>
          <Switch
            size="1"
            checked={permissions.canEdit}
            onCheckedChange={(checked) => 
              setPermissions(prev => ({ ...prev, canEdit: checked }))
            }
            color="green"
          />
        </div>
        
        <div className="flex items-center justify-between py-2">
          <Text>Can delete items</Text>
          <Switch
            size="1"
            checked={permissions.canDelete}
            onCheckedChange={(checked) => 
              setPermissions(prev => ({ ...prev, canDelete: checked }))
            }
            color="red"
          />
        </div>
        
        <div className="flex items-center justify-between py-2">
          <Text>Can share content</Text>
          <Switch
            size="1"
            checked={permissions.canShare}
            onCheckedChange={(checked) => 
              setPermissions(prev => ({ ...prev, canShare: checked }))
            }
            color="blue"
          />
        </div>
      </div>
    </div>
  );
}
```

### Table Row Toggle
```jsx
<Table.Root>
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell>Feature</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Description</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Status</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Enabled</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {features.map(feature => (
      <Table.Row key={feature.id}>
        <Table.Cell>
          <Text weight="medium">{feature.name}</Text>
        </Table.Cell>
        <Table.Cell>
          <Text color="gray">{feature.description}</Text>
        </Table.Cell>
        <Table.Cell>
          <Badge 
            color={feature.enabled ? 'green' : 'gray'}
            variant="soft"
          >
            {feature.enabled ? 'Active' : 'Inactive'}
          </Badge>
        </Table.Cell>
        <Table.Cell>
          <Switch
            size="1"
            checked={feature.enabled}
            onCheckedChange={(checked) => updateFeature(feature.id, checked)}
            color="purple"
          />
        </Table.Cell>
      </Table.Row>
    ))}
  </Table.Body>
</Table.Root>
```

## Accessibility Considerations

### Keyboard Navigation
- Switch is focusable with Tab key
- Space or Enter key toggles the switch state
- Focus indicators are clear and visible
- Proper tab order in switch groups

### Screen Readers
- State changes are announced appropriately ("on"/"off" or "checked"/"unchecked")
- Associated labels are read with the switch
- Context is provided for what the switch controls
- Changes are announced when they occur

### Visual Accessibility
- High contrast mode available for better visibility
- Sufficient color contrast in all states and variants
- Focus indicators meet accessibility standards
- Motion respects prefers-reduced-motion settings

### Touch Accessibility
- Adequate touch targets (44px minimum)
- Works well with assistive touch technologies
- Provides haptic feedback on supported devices
- Handles accidental touches gracefully

## Performance Considerations

### Animation Performance
- Smooth transitions that respect user preferences
- Optimized animations that don't block the main thread
- Proper handling of prefers-reduced-motion
- Efficient re-rendering during state changes

### Form Integration
- Avoid unnecessary re-renders in form contexts
- Use proper form state management techniques
- Consider debouncing for switches that trigger expensive operations
- Implement proper cleanup for unmounted components

### Large Lists
- Use proper React keys for dynamic switch lists
- Consider virtualization for very long lists of switches
- Optimize change handlers with useCallback
- Implement proper memoization strategies