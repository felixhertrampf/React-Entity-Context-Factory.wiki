Assuming we have a class `Project` that extends `Entity(id:number)`
```TypeScript
export const [ProjectStateContext, ProjectDispatchContext, ProjectContextProvider] = new EntityContextFactory<Project>().createAll();
```

The objects can be used as follows:

```TypeScript
const projectState = useContext(ProjectStateContext);
const projectDispatch = useContext(ProjectDispatchContext);

projectDispatch.dispatch({
    action: CUDReducerActions.ADD,
    entity: new Project(1, "Project Alpha")
});
```

```TypeScript
render() {
    {projectState.entities.map(project => <p>{project.name}</p>)
}
```