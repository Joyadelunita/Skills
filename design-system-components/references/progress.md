# Progress Reference

## Overview
A visual indicator component that shows the completion progress of a task or process. Progress provides users with feedback about ongoing operations with customizable styling, animations, and accessibility features.

## Key Features
- Determinate and indeterminate progress states
- Multiple size variants for different contexts
- Color customization for different progress types
- High contrast mode for accessibility
- Smooth animations and transitions
- Custom duration and timing options
- Value and max value configuration
- Screen reader announcements

## API Reference

### Progress
The main progress indicator component with customizable styling and behavior.

**Props:**
- `value`: number - Current progress value (0 to max)
- `max`: number (default: 100) - Maximum progress value
- `size`: "1" | "2" | "3" (default: "2") - Progress bar size
- `variant`: "classic" | "soft" | "surface" (default: "classic") - Visual styling variant
- `color`: "gray" | "gold" | "bronze" | "brown" | "yellow" | "amber" | "orange" | "tomato" | "red" | "ruby" | "crimson" | "pink" | "plum" | "purple" | "violet" | "iris" | "indigo" | "blue" | "cyan" | "teal" | "jade" | "green" | "grass" | "lime" | "mint" | "sky" (default: "gray") - Progress bar color
- `highContrast`: boolean (default: false) - Increases contrast for better visibility
- `duration`: string - Animation duration for progress changes
- `getValueLabel`: (value: number, max: number) => string - Custom value labeling function
- Standard HTML div props

**Size Specifications:**
| Size | Height | Border Radius |
|------|--------|---------------|
| 1    | 4px    | 2px           |
| 2    | 8px    | 4px           |
| 3    | 12px   | 6px           |

## Usage Examples

### Basic Progress Bar
```jsx
<Progress value={50} />
<Progress value={75} color="blue" />
<Progress value={100} color="green" />
```

### Different Sizes
```jsx
<div className="space-y-4">
  <div>
    <Text size="2" weight="medium" className="block mb-2">
      Small Progress (Size 1)
    </Text>
    <Progress value={30} size="1" />
  </div>
  
  <div>
    <Text size="2" weight="medium" className="block mb-2">
      Medium Progress (Size 2)
    </Text>
    <Progress value={65} size="2" />
  </div>
  
  <div>
    <Text size="2" weight="medium" className="block mb-2">
      Large Progress (Size 3)
    </Text>
    <Progress value={85} size="3" />
  </div>
</div>
```

### Color Variants
```jsx
<div className="space-y-3">
  <Progress value={25} color="red" />
  <Progress value={50} color="orange" />
  <Progress value={75} color="blue" />
  <Progress value={100} color="green" />
</div>
```

### File Upload Progress
```jsx
function FileUploadProgress() {
  const [progress, setProgress] = useState(0);
  const [isUploading, setIsUploading] = useState(false);
  
  const simulateUpload = () => {
    setIsUploading(true);
    setProgress(0);
    
    const interval = setInterval(() => {
      setProgress(prev => {
        if (prev >= 100) {
          clearInterval(interval);
          setIsUploading(false);
          return 100;
        }
        return prev + Math.random() * 10;
      });
    }, 200);
  };
  
  return (
    <Card size="3">
      <div className="space-y-4">
        <div className="flex items-center justify-between">
          <Text weight="medium">Upload Progress</Text>
          <Text size="2" color="gray">
            {Math.round(progress)}%
          </Text>
        </div>
        
        <Progress 
          value={progress} 
          color={progress === 100 ? "green" : "blue"}
          size="2"
        />
        
        <div className="flex gap-2">
          <Button 
            onClick={simulateUpload}
            disabled={isUploading}
          >
            {isUploading ? "Uploading..." : "Start Upload"}
          </Button>
          
          {progress === 100 && (
            <Button 
              variant="soft" 
              color="green"
              onClick={() => setProgress(0)}
            >
              Reset
            </Button>
          )}
        </div>
      </div>
    </Card>
  );
}
```

### Form Completion Progress
```jsx
function FormProgress({ currentStep, totalSteps, completedFields, totalFields }) {
  const overallProgress = (currentStep / totalSteps) * 100;
  const stepProgress = (completedFields / totalFields) * 100;
  
  return (
    <div className="space-y-4">
      <div>
        <div className="flex justify-between items-center mb-2">
          <Text weight="medium">Overall Progress</Text>
          <Text size="2" color="gray">
            Step {currentStep} of {totalSteps}
          </Text>
        </div>
        <Progress value={overallProgress} color="purple" />
      </div>
      
      <div>
        <div className="flex justify-between items-center mb-2">
          <Text size="2">Current Step</Text>
          <Text size="2" color="gray">
            {completedFields}/{totalFields} fields
          </Text>
        </div>
        <Progress value={stepProgress} size="1" color="blue" />
      </div>
    </div>
  );
}
```

### Task Completion Dashboard
```jsx
function TaskProgressDashboard({ tasks }) {
  const completedTasks = tasks.filter(task => task.completed).length;
  const progressPercentage = (completedTasks / tasks.length) * 100;
  
  return (
    <Card size="3">
      <div className="space-y-4">
        <div className="flex justify-between items-start">
          <div>
            <Heading size="3">Project Progress</Heading>
            <Text color="gray">
              {completedTasks} of {tasks.length} tasks completed
            </Text>
          </div>
          <Badge 
            color={progressPercentage === 100 ? "green" : "blue"}
            size="2"
          >
            {Math.round(progressPercentage)}%
          </Badge>
        </div>
        
        <Progress 
          value={progressPercentage} 
          color={progressPercentage === 100 ? "green" : "blue"}
          size="3"
        />
        
        <div className="space-y-2">
          {tasks.map(task => (
            <div key={task.id} className="flex items-center gap-3">
              <Checkbox 
                checked={task.completed}
                size="1"
                color="green"
                readOnly
              />
              <Text 
                size="2" 
                className={task.completed ? "line-through text-gray-500" : ""}
              >
                {task.name}
              </Text>
            </div>
          ))}
        </div>
      </div>
    </Card>
  );
}
```

### Data Loading Progress
```jsx
function DataLoadingProgress() {
  const [loadingSteps, setLoadingSteps] = useState([
    { id: 1, name: "Connecting to server", completed: false, active: false },
    { id: 2, name: "Authenticating user", completed: false, active: false },
    { id: 3, name: "Fetching data", completed: false, active: false },
    { id: 4, name: "Processing results", completed: false, active: false }
  ]);
  
  const completedSteps = loadingSteps.filter(step => step.completed).length;
  const progress = (completedSteps / loadingSteps.length) * 100;
  
  return (
    <Card size="3">
      <div className="space-y-4">
        <div>
          <Text weight="medium" className="block mb-2">
            Loading Data...
          </Text>
          <Progress value={progress} color="blue" size="2" />
        </div>
        
        <div className="space-y-2">
          {loadingSteps.map(step => (
            <div key={step.id} className="flex items-center gap-3">
              {step.completed ? (
                <CheckCircledIcon className="text-green-500" />
              ) : step.active ? (
                <div className="animate-spin">
                  <UpdateIcon className="text-blue-500" />
                </div>
              ) : (
                <div className="w-4 h-4 rounded-full border-2 border-gray-300" />
              )}
              <Text 
                size="2"
                color={step.completed ? "gray" : step.active ? "default" : "gray"}
              >
                {step.name}
              </Text>
            </div>
          ))}
        </div>
      </div>
    </Card>
  );
}
```

### Skill Level Indicator
```jsx
function SkillLevelIndicator({ skill, level, maxLevel = 5 }) {
  const progress = (level / maxLevel) * 100;
  
  const getColor = (progress) => {
    if (progress >= 80) return "green";
    if (progress >= 60) return "blue";
    if (progress >= 40) return "orange";
    return "red";
  };
  
  return (
    <div className="space-y-2">
      <div className="flex justify-between items-center">
        <Text weight="medium">{skill}</Text>
        <Text size="2" color="gray">
          {level}/{maxLevel}
        </Text>
      </div>
      <Progress 
        value={progress} 
        color={getColor(progress)}
        size="1"
      />
    </div>
  );
}
```

### Indeterminate Progress
```jsx
function IndeterminateProgress() {
  return (
    <div className="space-y-4">
      <Text weight="medium">Processing...</Text>
      <Progress 
        value={null} // Indeterminate state
        color="blue"
        size="2"
        className="animate-pulse"
      />
      <Text size="2" color="gray">
        This may take a few moments
      </Text>
    </div>
  );
}
```

## Best Practices

### Progress Communication
- Always provide context about what is being measured
- Use appropriate colors to convey status (green for completion, red for errors)
- Include percentage or fractional values when helpful
- Provide time estimates when possible

### Visual Design
- Choose sizes appropriate to the context and importance
- Use consistent colors across similar progress types
- Ensure adequate contrast for accessibility
- Consider animation timing for smooth transitions

### User Experience
- Show progress immediately when operations begin
- Update progress frequently for long operations
- Provide cancellation options for lengthy processes
- Consider indeterminate states for unknown durations

### Performance
- Avoid excessive progress updates that could impact performance
- Use efficient rendering techniques for animated progress
- Consider debouncing rapid progress changes
- Implement proper cleanup for progress animations

## Common Patterns

### Multi-Step Process
```jsx
function MultiStepProgress({ currentStep, steps }) {
  const progress = ((currentStep - 1) / (steps.length - 1)) * 100;
  
  return (
    <div className="space-y-4">
      <div className="flex justify-between">
        {steps.map((step, index) => (
          <div 
            key={index} 
            className={`text-center ${
              index + 1 <= currentStep ? 'text-blue-600' : 'text-gray-400'
            }`}
          >
            <div className={`
              w-8 h-8 rounded-full border-2 flex items-center justify-center mb-2
              ${index + 1 <= currentStep 
                ? 'border-blue-600 bg-blue-600 text-white' 
                : 'border-gray-300'
              }
            `}>
              {index + 1}
            </div>
            <Text size="1">{step.name}</Text>
          </div>
        ))}
      </div>
      
      <Progress value={progress} color="blue" size="1" />
    </div>
  );
}
```

### Battery Level Indicator
```jsx
function BatteryLevel({ level }) {
  const getColor = (level) => {
    if (level > 50) return "green";
    if (level > 20) return "orange";
    return "red";
  };
  
  return (
    <div className="flex items-center gap-3">
      <div className="relative">
        <Progress 
          value={level} 
          color={getColor(level)}
          size="2"
          className="w-16"
        />
        <div className="absolute right-0 top-1/2 transform translate-x-1 -translate-y-1/2 w-1 h-3 bg-gray-400 rounded-r-sm" />
      </div>
      <Text size="2">{level}%</Text>
    </div>
  );
}
```

### Download Progress with Speed
```jsx
function DownloadProgress({ progress, speed, filename }) {
  return (
    <Card size="2">
      <div className="space-y-3">
        <div className="flex items-center gap-2">
          <DownloadIcon />
          <Text weight="medium" className="truncate">
            {filename}
          </Text>
        </div>
        
        <Progress value={progress} color="blue" size="2" />
        
        <div className="flex justify-between text-sm text-gray-600">
          <span>{progress}% complete</span>
          <span>{speed} MB/s</span>
        </div>
      </div>
    </Card>
  );
}
```

## Accessibility Considerations

### Screen Readers
- Progress elements are properly labeled with ARIA attributes
- Value changes are announced to screen readers
- Context about what is being measured is provided
- Completion states are clearly communicated

### Visual Accessibility
- High contrast mode available for better visibility
- Sufficient color contrast in all variants
- Progress is not communicated by color alone
- Clear visual indicators for different states

### Keyboard Navigation
- Progress bars are focusable when interactive
- Proper tab order maintained in progress interfaces
- Keyboard shortcuts available for progress control where appropriate
- Alternative text descriptions for complex progress displays

### Motion and Animation
- Respects user motion preferences (prefers-reduced-motion)
- Smooth transitions don't cause motion sickness
- Alternative static indicators for users who need them
- Animations can be paused or disabled

## Performance Considerations

### Animation Performance
- Use CSS transforms for smooth animations
- Avoid frequent DOM updates for progress changes
- Implement proper RAF (requestAnimationFrame) for custom animations
- Consider using CSS transitions over JavaScript animations

### Update Frequency
- Balance update frequency with performance
- Use debouncing for rapid progress changes
- Implement efficient diff algorithms for progress updates
- Consider batch updates for multiple progress indicators

### Memory Management
- Clean up progress timers and intervals
- Remove event listeners on component unmount
- Avoid memory leaks in long-running progress operations
- Use efficient data structures for progress tracking

### Large Datasets
- Consider virtualization for many progress indicators
- Implement lazy loading for progress-heavy interfaces
- Use efficient rendering techniques for progress lists
- Optimize re-renders with proper memoization