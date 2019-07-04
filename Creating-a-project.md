# Creating a project

Creating a project is very simple:

1. Copy __project-template__ into another folder in the same path, and rename it. That will be your project name.

2. Add your new project name to the __config.json__ file inside the root folder.

3. _(Optional)_ Add a field in __config.json__ called "_default_", containing the name of your project.

### Example: 

```json
{
    "default": "your-new-project",
    "projects": ["example", "another-example", "your-new-project"]
}
```

You are good to go! Try running it using 
```javascript
Projects.load("your-new-project");
```

You can now configure your project