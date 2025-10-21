# Design System Components Skill - Setup Guide

This skill provides Claude Code with comprehensive knowledge about WorkOS design system components, automatically triggering when you ask component-related questions.

## Quick Setup

To enable automatic skill triggering for component questions, add the following configuration to your `.claude/settings.json` file:

```json
{
  "skills": {
    "autoTriggers": [
      {
        "skillName": "design-system-components",
        "patterns": [
          "component",
          "dialog",
          "modal",
          "button",
          "form",
          "input",
          "field",
          "dropdown",
          "select",
          "checkbox",
          "radio",
          "switch",
          "tooltip",
          "accordion",
          "card",
          "badge",
          "alert",
          "table",
          "tabs",
          "progress",
          "avatar",
          "callout",
          "text field",
          "design system",
          "UI component",
          "user interface"
        ]
      }
    ]
  }
}
```

## Configuration Steps

1. **Locate your settings file**: Your `.claude/settings.json` should be in your project root at `.claude/settings.json`

2. **Add skills configuration**: If you already have a settings.json file, merge the `skills` section with your existing configuration. If you don't have one, create the file with the above content.

3. **Restart Claude Code**: The configuration takes effect on restart or when starting a new session.

## How It Works

Once configured, whenever you ask questions containing any of the trigger patterns (like "dialog", "component", "form", etc.), Claude Code will automatically:

- Load the design-system-components skill
- Reference the component documentation in the `references/` folder
- Provide contextually aware answers about WorkOS design system components

## Example Triggers

These questions will automatically activate the skill:

- "How do I use the dialog component?"
- "What props does the button component accept?"
- "Show me form validation patterns"
- "Help me implement a dropdown menu"
- "What's the correct way to use tooltips?"

## Troubleshooting

**Skill not triggering?**
- Check that your `.claude/settings.json` syntax is valid JSON
- Restart Claude Code after making changes
- Ensure the skill name matches exactly: `design-system-components`

**Want to add more trigger patterns?**
Add additional keywords to the `patterns` array in your settings.json.

## Manual Activation

You can also manually activate this skill anytime by using:
```
@design-system-components
```

## Contributing

To add new component documentation:
1. Create a new `.md` file in the `references/` folder
2. Follow the existing format and structure
3. The skill will automatically include new reference files