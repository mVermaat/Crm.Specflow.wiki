# Introduction
You can extend this library with your own code if needed. Below are some parts that you can customize with your own project specific requirements

## Writing your own steps
Writing your own steps works the same way as any SpecFlow step. There are however 2 considerations to take into account.

### Use Commands
If you write your own steps, it is recommended to create your actions as commands. This way you don't have to worry about checking whether your action should run via the API or via the user interface. There are 3 types of commands (see table below). Each of the commands have two variations. One with and one without return value (like Action and Func). 

| Command | API Testing | UI Testing
| ------- | ------- | ------- |
| APIOnlyCommand | Runs via API | Runs via API |
| BrowserCommand | Runs via API | Runs via UI |
| BrowserOnlyCommand | Exception | Runs via UI | 

## Modifying the table at runtime

## Role based implementation

