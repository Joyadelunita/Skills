# Tabs Reference

## Overview
A tab component that allows users to switch between different panels of content. Tabs provide an organized way to group related information while keeping the interface clean and navigable. The component supports keyboard navigation and accessibility features.

## Key Features
- Keyboard navigation support (arrow keys, Home, End)
- Automatic activation or manual activation modes
- Flexible content panels with lazy loading support
- Multiple size variants for different contexts
- Full accessibility compliance with ARIA patterns
- Orientation support (horizontal/vertical)
- Customizable styling and spacing

## API Reference

### Tabs.Root
Container component that manages tab state and keyboard navigation.

**Props:**
- `value`: string - Controlled active tab value
- `defaultValue`: string - Default active tab for uncontrolled usage
- `onValueChange`: (value: string) => void - Callback when active tab changes
- `activationMode`: "automatic" | "manual" (default: "automatic") - How tabs activate on focus
- `orientation`: "horizontal" | "vertical" (default: "horizontal") - Tab arrangement
- `dir`: "ltr" | "rtl" - Reading direction
- `size`: "1" | "2" (default: "2") - Controls tab size and spacing

### Tabs.List
Container for tab triggers with proper ARIA roles.

**Props:**
- `loop`: boolean (default: true) - Whether arrow key navigation loops
- Standard HTML div props

### Tabs.Trigger
Individual tab button that activates content panels.

**Props:**
- `value`: string (required) - Unique identifier for the tab
- `disabled`: boolean - Disables the tab trigger
- `asChild`: boolean - Merge props onto direct child
- Standard HTML button props

### Tabs.Content
Content panel associated with a specific tab trigger.

**Props:**
- `value`: string (required) - Must match corresponding trigger value
- `forceMount`: boolean - Keep content mounted when inactive
- Standard HTML div props

**Size Specifications:**
| Size | Tab Height | Font Size | Padding |
|------|------------|-----------|---------|
| 1    | 32px       | 13px      | 0 12px  |
| 2    | 36px       | 14px      | 0 16px  |

## Usage Examples

### Basic Tabs
```jsx
<Tabs.Root defaultValue="account">
  <Tabs.List>
    <Tabs.Trigger value="account">Account</Tabs.Trigger>
    <Tabs.Trigger value="password">Password</Tabs.Trigger>
    <Tabs.Trigger value="billing">Billing</Tabs.Trigger>
  </Tabs.List>
  
  <Tabs.Content value="account">
    <Card size="3">
      <Heading size="3">Account Settings</Heading>
      <Text>Manage your account information and preferences.</Text>
    </Card>
  </Tabs.Content>
  
  <Tabs.Content value="password">
    <Card size="3">
      <Heading size="3">Change Password</Heading>
      <Text>Update your password and security settings.</Text>
    </Card>
  </Tabs.Content>
  
  <Tabs.Content value="billing">
    <Card size="3">
      <Heading size="3">Billing Information</Heading>
      <Text>View and manage your billing details.</Text>
    </Card>
  </Tabs.Content>
</Tabs.Root>
```

### Controlled Tabs
```jsx
function ControlledTabs() {
  const [activeTab, setActiveTab] = useState("overview");
  
  return (
    <Tabs.Root value={activeTab} onValueChange={setActiveTab}>
      <Tabs.List>
        <Tabs.Trigger value="overview">Overview</Tabs.Trigger>
        <Tabs.Trigger value="analytics">Analytics</Tabs.Trigger>
        <Tabs.Trigger value="reports">Reports</Tabs.Trigger>
        <Tabs.Trigger value="settings">Settings</Tabs.Trigger>
      </Tabs.List>
      
      <Tabs.Content value="overview">
        <DashboardOverview />
      </Tabs.Content>
      
      <Tabs.Content value="analytics">
        <AnalyticsDashboard />
      </Tabs.Content>
      
      <Tabs.Content value="reports">
        <ReportsPanel />
      </Tabs.Content>
      
      <Tabs.Content value="settings">
        <SettingsPanel />
      </Tabs.Content>
    </Tabs.Root>
  );
}
```

### With Icons and Badges
```jsx
<Tabs.Root defaultValue="messages" size="1">
  <Tabs.List>
    <Tabs.Trigger value="messages">
      <div className="flex items-center gap-2">
        <ChatBubbleIcon />
        Messages
        <Badge size="1" color="red">3</Badge>
      </div>
    </Tabs.Trigger>
    <Tabs.Trigger value="notifications">
      <div className="flex items-center gap-2">
        <BellIcon />
        Notifications
        <Badge size="1" color="blue">12</Badge>
      </div>
    </Tabs.Trigger>
    <Tabs.Trigger value="tasks">
      <div className="flex items-center gap-2">
        <CheckCircledIcon />
        Tasks
      </div>
    </Tabs.Trigger>
  </Tabs.List>
  
  <Tabs.Content value="messages">
    <MessagesList />
  </Tabs.Content>
  
  <Tabs.Content value="notifications">
    <NotificationsList />
  </Tabs.Content>
  
  <Tabs.Content value="tasks">
    <TasksList />
  </Tabs.Content>
</Tabs.Root>
```

### Lazy Loading Content
```jsx
function LazyTabs() {
  const [activeTab, setActiveTab] = useState("tab1");
  const [loadedTabs, setLoadedTabs] = useState(new Set(["tab1"]));
  
  const handleTabChange = (value) => {
    setActiveTab(value);
    setLoadedTabs(prev => new Set([...prev, value]));
  };
  
  return (
    <Tabs.Root value={activeTab} onValueChange={handleTabChange}>
      <Tabs.List>
        <Tabs.Trigger value="tab1">Dashboard</Tabs.Trigger>
        <Tabs.Trigger value="tab2">Users</Tabs.Trigger>
        <Tabs.Trigger value="tab3">Analytics</Tabs.Trigger>
      </Tabs.List>
      
      <Tabs.Content value="tab1">
        <Dashboard />
      </Tabs.Content>
      
      <Tabs.Content value="tab2">
        {loadedTabs.has("tab2") ? <UsersTable /> : <Spinner />}
      </Tabs.Content>
      
      <Tabs.Content value="tab3">
        {loadedTabs.has("tab3") ? <AnalyticsCharts /> : <Spinner />}
      </Tabs.Content>
    </Tabs.Root>
  );
}
```

### Vertical Tabs
```jsx
<Tabs.Root defaultValue="general" orientation="vertical">
  <div className="flex gap-6">
    <Tabs.List className="flex-col w-48">
      <Tabs.Trigger value="general" className="justify-start">
        <GearIcon />
        General
      </Tabs.Trigger>
      <Tabs.Trigger value="security" className="justify-start">
        <LockClosedIcon />
        Security
      </Tabs.Trigger>
      <Tabs.Trigger value="notifications" className="justify-start">
        <BellIcon />
        Notifications
      </Tabs.Trigger>
      <Tabs.Trigger value="advanced" className="justify-start">
        <MixerHorizontalIcon />
        Advanced
      </Tabs.Trigger>
    </Tabs.List>
    
    <div className="flex-1">
      <Tabs.Content value="general">
        <GeneralSettings />
      </Tabs.Content>
      
      <Tabs.Content value="security">
        <SecuritySettings />
      </Tabs.Content>
      
      <Tabs.Content value="notifications">
        <NotificationSettings />
      </Tabs.Content>
      
      <Tabs.Content value="advanced">
        <AdvancedSettings />
      </Tabs.Content>
    </div>
  </div>
</Tabs.Root>
```

### Form Wizard with Tabs
```jsx
function FormWizard() {
  const [currentStep, setCurrentStep] = useState("personal");
  const [formData, setFormData] = useState({});
  
  const steps = [
    { value: "personal", label: "Personal Info" },
    { value: "company", label: "Company Details" },
    { value: "preferences", label: "Preferences" },
    { value: "review", label: "Review" }
  ];
  
  const currentStepIndex = steps.findIndex(step => step.value === currentStep);
  
  return (
    <Card size="4">
      <Tabs.Root value={currentStep} onValueChange={setCurrentStep}>
        <Tabs.List>
          {steps.map((step, index) => (
            <Tabs.Trigger 
              key={step.value} 
              value={step.value}
              disabled={index > currentStepIndex + 1}
            >
              <div className="flex items-center gap-2">
                <div className={`
                  w-6 h-6 rounded-full flex items-center justify-center text-sm
                  ${index <= currentStepIndex ? 'bg-blue-500 text-white' : 'bg-gray-200'}
                `}>
                  {index + 1}
                </div>
                {step.label}
              </div>
            </Tabs.Trigger>
          ))}
        </Tabs.List>
        
        <div className="mt-6">
          <Tabs.Content value="personal">
            <PersonalInfoForm 
              data={formData.personal}
              onChange={(data) => setFormData(prev => ({ ...prev, personal: data }))}
            />
          </Tabs.Content>
          
          <Tabs.Content value="company">
            <CompanyDetailsForm 
              data={formData.company}
              onChange={(data) => setFormData(prev => ({ ...prev, company: data }))}
            />
          </Tabs.Content>
          
          <Tabs.Content value="preferences">
            <PreferencesForm 
              data={formData.preferences}
              onChange={(data) => setFormData(prev => ({ ...prev, preferences: data }))}
            />
          </Tabs.Content>
          
          <Tabs.Content value="review">
            <ReviewStep data={formData} />
          </Tabs.Content>
        </div>
      </Tabs.Root>
    </Card>
  );
}
```

## Best Practices

### Content Organization
- Group logically related content within tabs
- Keep tab labels short and descriptive
- Limit the number of tabs (5-7 maximum for horizontal, more for vertical)
- Order tabs by importance or logical flow

### Navigation Patterns
- Use automatic activation for quick browsing
- Use manual activation for forms or destructive content
- Provide clear visual indication of the active tab
- Consider using icons for better recognition

### Content Loading
- Implement lazy loading for heavy content
- Show loading states when switching tabs
- Preserve form state when switching tabs
- Consider preloading critical content

### Accessibility
- Ensure proper keyboard navigation works
- Use descriptive tab labels for screen readers
- Maintain proper focus management
- Test with assistive technologies

## Common Patterns

### Settings Interface
```jsx
<Tabs.Root defaultValue="profile">
  <Tabs.List>
    <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
    <Tabs.Trigger value="account">Account</Tabs.Trigger>
    <Tabs.Trigger value="security">Security</Tabs.Trigger>
    <Tabs.Trigger value="billing">Billing</Tabs.Trigger>
  </Tabs.List>
  
  <div className="mt-6">
    <Tabs.Content value="profile">
      <ProfileSettingsForm />
    </Tabs.Content>
    <Tabs.Content value="account">
      <AccountSettingsForm />
    </Tabs.Content>
    <Tabs.Content value="security">
      <SecuritySettingsForm />
    </Tabs.Content>
    <Tabs.Content value="billing">
      <BillingSettingsForm />
    </Tabs.Content>
  </div>
</Tabs.Root>
```

### Data Dashboard
```jsx
<Tabs.Root defaultValue="overview">
  <div className="flex justify-between items-center mb-4">
    <Tabs.List>
      <Tabs.Trigger value="overview">Overview</Tabs.Trigger>
      <Tabs.Trigger value="traffic">Traffic</Tabs.Trigger>
      <Tabs.Trigger value="conversions">Conversions</Tabs.Trigger>
      <Tabs.Trigger value="revenue">Revenue</Tabs.Trigger>
    </Tabs.List>
    
    <div className="flex gap-2">
      <Select.Root defaultValue="7days">
        <Select.Trigger>
          <Select.Value />
        </Select.Trigger>
        <Select.Content>
          <Select.Item value="7days">Last 7 days</Select.Item>
          <Select.Item value="30days">Last 30 days</Select.Item>
          <Select.Item value="90days">Last 90 days</Select.Item>
        </Select.Content>
      </Select.Root>
      
      <Button variant="soft">
        <DownloadIcon />
        Export
      </Button>
    </div>
  </div>
  
  <Tabs.Content value="overview">
    <OverviewDashboard />
  </Tabs.Content>
  
  <Tabs.Content value="traffic">
    <TrafficAnalytics />
  </Tabs.Content>
  
  <Tabs.Content value="conversions">
    <ConversionMetrics />
  </Tabs.Content>
  
  <Tabs.Content value="revenue">
    <RevenueAnalytics />
  </Tabs.Content>
</Tabs.Root>
```

### Product Details
```jsx
<Tabs.Root defaultValue="description">
  <Tabs.List>
    <Tabs.Trigger value="description">Description</Tabs.Trigger>
    <Tabs.Trigger value="specifications">Specifications</Tabs.Trigger>
    <Tabs.Trigger value="reviews">
      Reviews ({product.reviewCount})
    </Tabs.Trigger>
    <Tabs.Trigger value="shipping">Shipping</Tabs.Trigger>
  </Tabs.List>
  
  <div className="mt-6">
    <Tabs.Content value="description">
      <div className="prose max-w-none">
        {product.description}
      </div>
    </Tabs.Content>
    
    <Tabs.Content value="specifications">
      <SpecificationsTable specs={product.specifications} />
    </Tabs.Content>
    
    <Tabs.Content value="reviews">
      <ReviewsList reviews={product.reviews} />
    </Tabs.Content>
    
    <Tabs.Content value="shipping">
      <ShippingInformation product={product} />
    </Tabs.Content>
  </div>
</Tabs.Root>
```

## Accessibility Considerations

### Keyboard Navigation
- Arrow keys move between tabs
- Home/End keys jump to first/last tab
- Space/Enter activates focused tab (in manual mode)
- Tab key moves focus to content area

### Screen Readers
- Proper ARIA roles and relationships are automatically applied
- Active tab state is announced correctly
- Content panels are properly associated with their triggers
- Tab count and position information is available

### Focus Management
- Focus moves to newly activated tab content when appropriate
- Focus is maintained properly when switching between tabs
- Visual focus indicators are clear and consistent
- Focus is trapped appropriately within tab content when needed

## Performance Considerations

### Content Optimization
- Use lazy loading for expensive content
- Implement proper cleanup for tabs with timers or subscriptions
- Consider virtualization for tabs with large datasets
- Optimize re-renders with proper memoization

### Memory Management
- Use `forceMount={false}` (default) to unmount inactive content
- Clean up event listeners and subscriptions in inactive tabs
- Implement proper state management for complex tab content
- Consider using `React.memo` for tab content components