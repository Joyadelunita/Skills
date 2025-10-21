# Table Reference

## Overview
A comprehensive data table component designed for displaying structured information with consistent styling, sorting capabilities, and responsive behavior. The Table component provides a flexible foundation for building data-rich interfaces while maintaining accessibility standards.

## Key Features
- Structured table layout with semantic HTML
- Multiple size variants for different data densities
- Built-in sorting capabilities
- Responsive design with mobile considerations
- Accessibility features (ARIA labels, keyboard navigation)
- Consistent styling across all table elements
- Support for complex cell content (badges, buttons, avatars)

## API Reference

### Table.Root
Main container component that wraps the entire table structure.

**Props:**
- `size`: "1" | "2" | "3" (default: "2") - Controls row height and padding
- `variant`: "surface" | "ghost" (default: "surface") - Visual styling variant
- Standard HTML table props

### Table.Header
Contains table header rows and cells.

**Props:**
- Standard HTML thead props

### Table.Body
Contains table data rows and cells.

**Props:**
- Standard HTML tbody props

### Table.Row
Individual row within header or body.

**Props:**
- Standard HTML tr props
- `onClick`: function - Makes row interactive/clickable

### Table.RowHeaderCell
Header cell component with proper semantic meaning.

**Props:**
- `justify`: "start" | "center" | "end" (default: "start") - Content alignment
- `width`: string - Column width (e.g., "100px", "20%")
- Standard HTML th props

### Table.ColumnHeaderCell
Column header cell with sorting capabilities.

**Props:**
- `justify`: "start" | "center" | "end" (default: "start") - Content alignment
- `width`: string - Column width
- `onClick`: function - Click handler for sorting
- Standard HTML th props

### Table.Cell
Data cell component for table body.

**Props:**
- `justify`: "start" | "center" | "end" (default: "start") - Content alignment
- `width`: string - Column width
- Standard HTML td props

**Size Specifications:**
| Size | Row Height | Cell Padding |
|------|------------|--------------|
| 1    | 32px       | 4px 8px      |
| 2    | 40px       | 8px 12px     |
| 3    | 48px       | 12px 16px    |

## Usage Examples

### Basic Table
```jsx
<Table.Root>
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell>Name</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Email</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Status</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    <Table.Row>
      <Table.Cell>John Doe</Table.Cell>
      <Table.Cell>john@example.com</Table.Cell>
      <Table.Cell>Active</Table.Cell>
    </Table.Row>
    <Table.Row>
      <Table.Cell>Jane Smith</Table.Cell>
      <Table.Cell>jane@example.com</Table.Cell>
      <Table.Cell>Inactive</Table.Cell>
    </Table.Row>
  </Table.Body>
</Table.Root>
```

### With Status Badges
```jsx
<Table.Root size="2">
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell>User</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Role</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Status</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Actions</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {users.map(user => (
      <Table.Row key={user.id}>
        <Table.Cell>
          <div className="flex items-center gap-2">
            <Avatar src={user.avatar} size="2" />
            <Text weight="medium">{user.name}</Text>
          </div>
        </Table.Cell>
        <Table.Cell>
          <Badge variant="soft" color="blue">
            {user.role}
          </Badge>
        </Table.Cell>
        <Table.Cell>
          <Badge 
            variant="soft" 
            color={user.status === 'active' ? 'green' : 'gray'}
          >
            {user.status}
          </Badge>
        </Table.Cell>
        <Table.Cell>
          <Button size="1" variant="soft">Edit</Button>
        </Table.Cell>
      </Table.Row>
    ))}
  </Table.Body>
</Table.Root>
```

### Sortable Table
```jsx
function SortableTable({ data }) {
  const [sortConfig, setSortConfig] = useState({ key: null, direction: 'asc' });
  
  const sortedData = useMemo(() => {
    if (!sortConfig.key) return data;
    
    return [...data].sort((a, b) => {
      if (a[sortConfig.key] < b[sortConfig.key]) {
        return sortConfig.direction === 'asc' ? -1 : 1;
      }
      if (a[sortConfig.key] > b[sortConfig.key]) {
        return sortConfig.direction === 'asc' ? 1 : -1;
      }
      return 0;
    });
  }, [data, sortConfig]);
  
  const handleSort = (key) => {
    setSortConfig({
      key,
      direction: sortConfig.key === key && sortConfig.direction === 'asc' ? 'desc' : 'asc'
    });
  };
  
  return (
    <Table.Root>
      <Table.Header>
        <Table.Row>
          <Table.ColumnHeaderCell 
            onClick={() => handleSort('name')}
            className="cursor-pointer hover:bg-gray-50"
          >
            <div className="flex items-center gap-1">
              Name
              {sortConfig.key === 'name' && (
                <ChevronUpIcon 
                  className={sortConfig.direction === 'desc' ? 'rotate-180' : ''} 
                />
              )}
            </div>
          </Table.ColumnHeaderCell>
          <Table.ColumnHeaderCell 
            onClick={() => handleSort('email')}
            className="cursor-pointer hover:bg-gray-50"
          >
            <div className="flex items-center gap-1">
              Email
              {sortConfig.key === 'email' && (
                <ChevronUpIcon 
                  className={sortConfig.direction === 'desc' ? 'rotate-180' : ''} 
                />
              )}
            </div>
          </Table.ColumnHeaderCell>
        </Table.Row>
      </Table.Header>
      <Table.Body>
        {sortedData.map(item => (
          <Table.Row key={item.id}>
            <Table.Cell>{item.name}</Table.Cell>
            <Table.Cell>{item.email}</Table.Cell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table.Root>
  );
}
```

### Clickable Rows
```jsx
<Table.Root>
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell>Project</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Status</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Updated</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {projects.map(project => (
      <Table.Row 
        key={project.id}
        onClick={() => navigate(`/projects/${project.id}`)}
        className="cursor-pointer hover:bg-gray-50"
      >
        <Table.Cell>
          <Text weight="medium">{project.name}</Text>
        </Table.Cell>
        <Table.Cell>
          <Badge color="green">{project.status}</Badge>
        </Table.Cell>
        <Table.Cell>
          <Text color="gray">{project.updatedAt}</Text>
        </Table.Cell>
      </Table.Row>
    ))}
  </Table.Body>
</Table.Root>
```

### With Column Alignment
```jsx
<Table.Root size="3">
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell width="40%">Product</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell justify="center" width="20%">Quantity</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell justify="end" width="20%">Price</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell justify="end" width="20%">Total</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    <Table.Row>
      <Table.Cell>
        <div className="flex items-center gap-3">
          <img src="/product.jpg" alt="" className="w-8 h-8 rounded" />
          <Text weight="medium">Product Name</Text>
        </div>
      </Table.Cell>
      <Table.Cell justify="center">
        <Text>2</Text>
      </Table.Cell>
      <Table.Cell justify="end">
        <Text>$29.99</Text>
      </Table.Cell>
      <Table.Cell justify="end">
        <Text weight="medium">$59.98</Text>
      </Table.Cell>
    </Table.Row>
  </Table.Body>
</Table.Root>
```

## Best Practices

### Data Organization
- Use consistent data types within columns
- Sort data logically (alphabetical for names, chronological for dates)
- Group related information in adjacent columns
- Consider the most important information for column order

### Column Sizing
- Use percentage widths for responsive behavior
- Allocate more space to content-heavy columns
- Consider minimum widths for readability
- Test across different screen sizes

### Content Guidelines
- Keep cell content concise and scannable
- Use consistent formatting within columns
- Align numbers to the right for easier comparison
- Use status indicators (badges, icons) for quick recognition

### Accessibility
- Provide descriptive column headers
- Use proper table markup for screen readers
- Ensure adequate color contrast in all states
- Support keyboard navigation for interactive elements

## Common Patterns

### User Management Table
```jsx
<Table.Root>
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell width="30%">User</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="20%">Role</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Status</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="20%">Last Active</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Actions</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {users.map(user => (
      <Table.Row key={user.id}>
        <Table.Cell>
          <div className="flex items-center gap-3">
            <Avatar src={user.avatar} size="2" fallback={user.name} />
            <div>
              <Text weight="medium">{user.name}</Text>
              <Text size="2" color="gray">{user.email}</Text>
            </div>
          </div>
        </Table.Cell>
        <Table.Cell>
          <Badge variant="soft" color="purple">{user.role}</Badge>
        </Table.Cell>
        <Table.Cell>
          <Badge 
            variant="soft" 
            color={user.status === 'active' ? 'green' : 'gray'}
          >
            <DotFilledIcon />
            {user.status}
          </Badge>
        </Table.Cell>
        <Table.Cell>
          <Text color="gray">{user.lastActive}</Text>
        </Table.Cell>
        <Table.Cell>
          <DropdownMenu.Root>
            <DropdownMenu.Trigger>
              <Button variant="ghost" size="1">
                <DotsHorizontalIcon />
              </Button>
            </DropdownMenu.Trigger>
            <DropdownMenu.Content>
              <DropdownMenu.Item>Edit</DropdownMenu.Item>
              <DropdownMenu.Item>View Profile</DropdownMenu.Item>
              <DropdownMenu.Item color="red">Remove</DropdownMenu.Item>
            </DropdownMenu.Content>
          </DropdownMenu.Root>
        </Table.Cell>
      </Table.Row>
    ))}
  </Table.Body>
</Table.Root>
```

### Financial Data Table
```jsx
<Table.Root size="1">
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell width="25%">Transaction</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Date</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Category</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell justify="end" width="15%">Amount</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Status</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Receipt</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {transactions.map(tx => (
      <Table.Row key={tx.id}>
        <Table.Cell>
          <Text weight="medium">{tx.description}</Text>
        </Table.Cell>
        <Table.Cell>
          <Text color="gray">{tx.date}</Text>
        </Table.Cell>
        <Table.Cell>
          <Badge variant="soft" color="blue">{tx.category}</Badge>
        </Table.Cell>
        <Table.Cell justify="end">
          <Text 
            weight="medium"
            color={tx.amount > 0 ? 'green' : 'red'}
          >
            {tx.amount > 0 ? '+' : ''}${Math.abs(tx.amount)}
          </Text>
        </Table.Cell>
        <Table.Cell>
          <Badge 
            variant="soft"
            color={tx.status === 'completed' ? 'green' : 'orange'}
          >
            {tx.status}
          </Badge>
        </Table.Cell>
        <Table.Cell>
          {tx.receiptUrl && (
            <Button size="1" variant="soft">
              <FileIcon />
              View
            </Button>
          )}
        </Table.Cell>
      </Table.Row>
    ))}
  </Table.Body>
</Table.Root>
```

### Project Dashboard Table
```jsx
<Table.Root size="2">
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell width="35%">Project</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="20%">Team</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Progress</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Due Date</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell width="15%">Priority</Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {projects.map(project => (
      <Table.Row key={project.id}>
        <Table.Cell>
          <div>
            <Text weight="medium">{project.name}</Text>
            <Text size="2" color="gray" className="line-clamp-1">
              {project.description}
            </Text>
          </div>
        </Table.Cell>
        <Table.Cell>
          <div className="flex -space-x-1">
            {project.team.slice(0, 3).map(member => (
              <Avatar 
                key={member.id} 
                src={member.avatar} 
                size="1"
                className="ring-2 ring-white"
              />
            ))}
            {project.team.length > 3 && (
              <div className="w-6 h-6 rounded-full bg-gray-200 flex items-center justify-center text-xs">
                +{project.team.length - 3}
              </div>
            )}
          </div>
        </Table.Cell>
        <Table.Cell>
          <div className="flex items-center gap-2">
            <div className="flex-1 bg-gray-200 rounded-full h-2">
              <div 
                className="bg-blue-500 rounded-full h-2"
                style={{ width: `${project.progress}%` }}
              />
            </div>
            <Text size="2" color="gray">{project.progress}%</Text>
          </div>
        </Table.Cell>
        <Table.Cell>
          <Text 
            color={new Date(project.dueDate) < new Date() ? 'red' : 'gray'}
          >
            {project.dueDate}
          </Text>
        </Table.Cell>
        <Table.Cell>
          <Badge 
            variant="soft"
            color={
              project.priority === 'high' ? 'red' :
              project.priority === 'medium' ? 'orange' : 'gray'
            }
          >
            {project.priority}
          </Badge>
        </Table.Cell>
      </Table.Row>
    ))}
  </Table.Body>
</Table.Root>
```

## Responsive Considerations

### Mobile Optimization
- Consider stacking table data on small screens
- Hide non-essential columns on mobile
- Use horizontal scrolling for wide tables
- Provide alternative mobile layouts when appropriate

### Breakpoint Handling
```jsx
// Example of responsive table with hidden columns
<Table.Root>
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeaderCell>Name</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell className="hidden md:table-cell">
        Email
      </Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell>Status</Table.ColumnHeaderCell>
      <Table.ColumnHeaderCell className="hidden lg:table-cell">
        Created
      </Table.ColumnHeaderCell>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {/* Similar pattern for body rows */}
  </Table.Body>
</Table.Root>
```

## Performance Considerations

### Large Datasets
- Implement pagination or virtualization for large datasets
- Consider lazy loading for images and heavy content
- Optimize sorting algorithms for better performance
- Use proper React keys for row identification

### Rendering Optimization
- Memoize expensive calculations in table cells
- Use `useCallback` for event handlers in large tables
- Consider virtualization libraries for very large datasets
- Optimize re-renders by proper state management