Assuming we have a class `Project` that extends `Entity(id:number)`

```TypeScript
class Project extends Entity {
    name: string;

    constructor(id: number, name: string) {
        super(id);
        this.name = name;
    }
}
```
We can generate the state and dispatch context. The factory then combines them into one `EntityContextProvider`

```TypeScript
export const [ProjectStateContext, ProjectDispatchContext, ProjectContextProvider] = new EntityContextFactory<Project>().createAll();
```

The objects can be used as follows:
```TypeScript
<ProjectContextProvider>
    <ProjectList />
</ProjectContextProvider>
```


```TypeScript
export const ProjectList = () => {
    const projectState = useContext(ProjectStateContext);
    const projectDispatch = useContext(ProjectDispatchContext);
    
    // This is how we dispatch calls. The Actions are CREATE, UPDATE, DELETE. The missing R in CRUD is realised by the state context.
    projectDispatch.dispatch({
        action: CUDReducerActions.CREATE,
        entity: new Project(1, "Project Alpha")
    });
    return (
        {projectState.entities.map(project => (<a key={project.id}>{project.name}</a>))}
    )
}
```