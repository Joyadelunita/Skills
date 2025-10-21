# Avatar Reference

## Overview
A user profile image component that displays user photos with automatic fallbacks to initials or icons. Avatar provides consistent user representation across the application with multiple size options and accessibility features.

## Key Features
- Automatic fallback system (image → initials → icon)
- Multiple size variants for different contexts
- Custom radius options for different design styles
- High contrast mode for accessibility
- Loading states and error handling
- Support for custom fallback content
- Consistent sizing and aspect ratios
- Color customization for fallback states

## API Reference

### Avatar
The main avatar component with image loading and fallback capabilities.

**Props:**
- `src`: string - Image URL for the avatar
- `alt`: string - Alternative text for the image
- `size`: "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" (default: "3") - Avatar size
- `variant`: "solid" | "soft" (default: "soft") - Visual styling variant for fallback
- `color`: "gray" | "gold" | "bronze" | "brown" | "yellow" | "amber" | "orange" | "tomato" | "red" | "ruby" | "crimson" | "pink" | "plum" | "purple" | "violet" | "iris" | "indigo" | "blue" | "cyan" | "teal" | "jade" | "green" | "grass" | "lime" | "mint" | "sky" (default: "gray") - Fallback background color
- `highContrast`: boolean (default: false) - Increases contrast for better visibility
- `radius`: "none" | "small" | "medium" | "large" | "full" - Border radius override
- `fallback`: React.ReactNode - Custom fallback content when image fails to load
- `onLoadingStatusChange`: (status: "idle" | "loading" | "loaded" | "error") => void - Loading status callback
- Standard HTML img props when image is loaded

**Size Specifications:**
| Size | Dimensions | Font Size (Initials) |
|------|------------|----------------------|
| 1    | 24px       | 10px                 |
| 2    | 32px       | 12px                 |
| 3    | 40px       | 14px                 |
| 4    | 48px       | 16px                 |
| 5    | 56px       | 18px                 |
| 6    | 64px       | 20px                 |
| 7    | 80px       | 24px                 |
| 8    | 96px       | 28px                 |
| 9    | 128px      | 36px                 |

## Usage Examples

### Basic Avatar
```jsx
<Avatar src="/user-avatar.jpg" alt="John Doe" />
<Avatar src="/user-avatar.jpg" alt="John Doe" size="5" />
<Avatar fallback="JD" />
<Avatar fallback={<PersonIcon />} />
```

### Different Sizes
```jsx
<div className="flex items-center gap-4">
  <Avatar src="/avatar.jpg" size="1" />
  <Avatar src="/avatar.jpg" size="2" />
  <Avatar src="/avatar.jpg" size="3" />
  <Avatar src="/avatar.jpg" size="4" />
  <Avatar src="/avatar.jpg" size="5" />
  <Avatar src="/avatar.jpg" size="6" />
</div>
```

### Fallback Variants
```jsx
<div className="flex items-center gap-4">
  <Avatar fallback="AB" variant="solid" color="blue" />
  <Avatar fallback="CD" variant="soft" color="green" />
  <Avatar fallback="EF" variant="solid" color="purple" />
  <Avatar fallback="GH" variant="soft" color="orange" />
</div>
```

### User Profile Display
```jsx
function UserProfile({ user }) {
  const initials = user.name
    .split(' ')
    .map(name => name[0])
    .join('')
    .toUpperCase();
  
  return (
    <div className="flex items-center gap-3">
      <Avatar
        src={user.avatar}
        alt={user.name}
        fallback={initials}
        size="4"
        color="purple"
      />
      <div>
        <Text weight="medium">{user.name}</Text>
        <Text size="2" color="gray">{user.email}</Text>
      </div>
    </div>
  );
}
```

### Avatar Group
```jsx
function AvatarGroup({ users, max = 3 }) {
  const visibleUsers = users.slice(0, max);
  const remainingCount = users.length - max;
  
  return (
    <div className="flex -space-x-2">
      {visibleUsers.map(user => (
        <Avatar
          key={user.id}
          src={user.avatar}
          alt={user.name}
          size="2"
          className="ring-2 ring-white"
          fallback={user.name.split(' ').map(n => n[0]).join('')}
        />
      ))}
      {remainingCount > 0 && (
        <Avatar
          size="2"
          fallback={`+${remainingCount}`}
          color="gray"
          variant="solid"
          className="ring-2 ring-white"
        />
      )}
    </div>
  );
}
```

### Loading States
```jsx
function AvatarWithLoading() {
  const [loadingStatus, setLoadingStatus] = useState("loading");
  
  return (
    <div className="flex items-center gap-3">
      <div className="relative">
        <Avatar
          src="/slow-loading-avatar.jpg"
          fallback="JD"
          size="4"
          onLoadingStatusChange={setLoadingStatus}
        />
        {loadingStatus === "loading" && (
          <div className="absolute inset-0 flex items-center justify-center bg-white bg-opacity-75 rounded-full">
            <Spinner size="2" />
          </div>
        )}
      </div>
      <div>
        <Text>John Doe</Text>
        <Text size="2" color="gray">
          Status: {loadingStatus}
        </Text>
      </div>
    </div>
  );
}
```

### Interactive Avatar
```jsx
function InteractiveAvatar({ user, onClick }) {
  return (
    <button
      onClick={() => onClick(user)}
      className="flex items-center gap-2 p-2 hover:bg-gray-100 rounded-lg transition-colors"
    >
      <Avatar
        src={user.avatar}
        alt={user.name}
        size="3"
        fallback={user.initials}
        color="blue"
      />
      <div className="text-left">
        <Text weight="medium">{user.name}</Text>
        <Text size="2" color="gray">{user.role}</Text>
      </div>
    </button>
  );
}
```

### Team Member List
```jsx
function TeamMemberList({ members }) {
  return (
    <div className="space-y-3">
      {members.map(member => (
        <Card key={member.id} size="2">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-3">
              <Avatar
                src={member.avatar}
                alt={member.name}
                size="3"
                fallback={member.initials}
                color={member.isOnline ? "green" : "gray"}
              />
              <div>
                <div className="flex items-center gap-2">
                  <Text weight="medium">{member.name}</Text>
                  {member.isOnline && (
                    <Badge size="1" color="green">Online</Badge>
                  )}
                </div>
                <Text size="2" color="gray">{member.role}</Text>
              </div>
            </div>
            <DropdownMenu.Root>
              <DropdownMenu.Trigger>
                <Button variant="ghost" size="1">
                  <DotsHorizontalIcon />
                </Button>
              </DropdownMenu.Trigger>
              <DropdownMenu.Content>
                <DropdownMenu.Item>View Profile</DropdownMenu.Item>
                <DropdownMenu.Item>Send Message</DropdownMenu.Item>
                <DropdownMenu.Item>Remove</DropdownMenu.Item>
              </DropdownMenu.Content>
            </DropdownMenu.Root>
          </div>
        </Card>
      ))}
    </div>
  );
}
```

### Comment Thread
```jsx
function CommentThread({ comments }) {
  return (
    <div className="space-y-4">
      {comments.map(comment => (
        <div key={comment.id} className="flex gap-3">
          <Avatar
            src={comment.author.avatar}
            alt={comment.author.name}
            size="2"
            fallback={comment.author.initials}
            color="purple"
          />
          <div className="flex-1">
            <div className="flex items-center gap-2">
              <Text weight="medium">{comment.author.name}</Text>
              <Text size="2" color="gray">{comment.timestamp}</Text>
            </div>
            <Text size="2" className="mt-1">
              {comment.content}
            </Text>
          </div>
        </div>
      ))}
    </div>
  );
}
```

## Best Practices

### Image Handling
- Always provide meaningful alt text for accessibility
- Use appropriate image sizes to avoid unnecessary loading
- Implement proper error handling for failed image loads
- Consider lazy loading for large lists of avatars

### Fallback Content
- Use initials from the user's name when possible
- Ensure fallback colors are meaningful and consistent
- Provide generic icons as ultimate fallback
- Consider cultural differences in name structures

### Sizing Guidelines
- **Size 1-2**: Inline mentions, compact lists, navigation
- **Size 3-4**: Standard UI elements, cards, tables
- **Size 5-6**: Profile headers, detailed views
- **Size 7-9**: Large profile displays, onboarding

### Accessibility
- Always provide alt text for images
- Ensure sufficient contrast for fallback text
- Use semantic markup when avatars are interactive
- Test with screen readers and keyboard navigation

## Common Patterns

### User Selection Dropdown
```jsx
function UserSelector({ users, selectedUser, onSelect }) {
  return (
    <Select.Root value={selectedUser?.id} onValueChange={onSelect}>
      <Select.Trigger>
        <Select.Value>
          {selectedUser ? (
            <div className="flex items-center gap-2">
              <Avatar
                src={selectedUser.avatar}
                size="1"
                fallback={selectedUser.initials}
              />
              <span>{selectedUser.name}</span>
            </div>
          ) : (
            "Select user..."
          )}
        </Select.Value>
      </Select.Trigger>
      <Select.Content>
        <Select.Viewport>
          {users.map(user => (
            <Select.Item key={user.id} value={user.id}>
              <div className="flex items-center gap-2">
                <Avatar
                  src={user.avatar}
                  size="1"
                  fallback={user.initials}
                />
                <Select.ItemText>{user.name}</Select.ItemText>
              </div>
            </Select.Item>
          ))}
        </Select.Viewport>
      </Select.Content>
    </Select.Root>
  );
}
```

### Profile Card
```jsx
function ProfileCard({ user }) {
  return (
    <Card size="4">
      <div className="flex flex-col items-center text-center">
        <Avatar
          src={user.avatar}
          alt={user.name}
          size="7"
          fallback={user.initials}
          color="blue"
          className="mb-4"
        />
        <Heading size="4">{user.name}</Heading>
        <Text color="gray" className="mb-2">
          {user.title}
        </Text>
        <Text size="2" color="gray" className="mb-4">
          {user.bio}
        </Text>
        <div className="flex gap-2">
          <Button>Message</Button>
          <Button variant="soft">View Profile</Button>
        </div>
      </div>
    </Card>
  );
}
```

### Activity Feed
```jsx
function ActivityFeed({ activities }) {
  return (
    <div className="space-y-4">
      {activities.map(activity => (
        <div key={activity.id} className="flex gap-3">
          <Avatar
            src={activity.user.avatar}
            alt={activity.user.name}
            size="2"
            fallback={activity.user.initials}
          />
          <div className="flex-1 min-w-0">
            <Text size="2">
              <Text weight="medium">{activity.user.name}</Text>
              {' '}{activity.action}{' '}
              <Text weight="medium">{activity.target}</Text>
            </Text>
            <Text size="2" color="gray">{activity.timestamp}</Text>
          </div>
        </div>
      ))}
    </div>
  );
}
```

### Status Indicator
```jsx
function AvatarWithStatus({ user }) {
  const statusColor = {
    online: 'green',
    away: 'yellow',
    busy: 'red',
    offline: 'gray'
  }[user.status];
  
  return (
    <div className="relative inline-block">
      <Avatar
        src={user.avatar}
        alt={user.name}
        size="4"
        fallback={user.initials}
      />
      <div
        className={`
          absolute bottom-0 right-0 w-3 h-3 rounded-full border-2 border-white
          bg-${statusColor}-500
        `}
        aria-label={`Status: ${user.status}`}
      />
    </div>
  );
}
```

## Accessibility Considerations

### Image Accessibility
- Provide meaningful alt text that describes the person
- Use empty alt="" for decorative avatars
- Ensure fallback content is accessible to screen readers
- Consider announcing status changes for dynamic content

### Keyboard Navigation
- Make interactive avatars keyboard accessible
- Provide proper focus indicators
- Ensure logical tab order in avatar groups
- Support standard keyboard interactions

### Screen Readers
- Alt text is read appropriately
- Fallback content (initials/icons) is announced
- Status indicators are properly communicated
- Context is provided for avatar purpose

### Visual Accessibility
- High contrast mode for fallback content
- Sufficient color contrast for text and backgrounds
- Clear visual indicators for interactive states
- Appropriate sizing for touch targets

## Performance Considerations

### Image Optimization
- Use appropriate image sizes and formats
- Implement lazy loading for large avatar lists
- Provide proper caching headers for avatar images
- Consider using image CDNs for optimization

### Rendering Optimization
- Use proper React keys for dynamic avatar lists
- Implement virtualization for very long lists
- Memoize expensive avatar calculations
- Optimize re-renders with proper state management

### Loading Performance
- Show appropriate loading states
- Implement proper error boundaries
- Cache fallback calculations when possible
- Consider preloading critical user avatars